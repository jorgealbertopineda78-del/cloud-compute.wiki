# LAB-03 · Kubernetes en una VM de Azure, administrado desde tu computadora

**Curso:** Cómputo en la nube
**Caso de estudio:** MediSur, S.A. de C.V.
**Distribución:** MicroK8s sobre Ubuntu 24.04 LTS
**Duración estimada:** 90 minutos
**Prerrequisito:** Una VM Ubuntu corriendo en Azure, con acceso por SSH

---

## Índice

1. [Qué vas a construir](#1-qué-vas-a-construir)
2. [Los elementos de Kubernetes](#2-los-elementos-de-kubernetes)
3. [Datos que debes anotar](#3-datos-que-debes-anotar)
4. [Fase 0 · Preparar tu computadora](#fase-0--preparar-tu-computadora)
5. [Fase 1 · Corregir el certificado del clúster](#fase-1--corregir-el-certificado-del-clúster)
6. [Fase 2 · Abrir los puertos en Azure](#fase-2--abrir-los-puertos-en-azure)
7. [Fase 3 · Conectar kubectl desde tu computadora](#fase-3--conectar-kubectl-desde-tu-computadora)
8. [Fase 4 · Desplegar una aplicación](#fase-4--desplegar-una-aplicación)
9. [Qué pasa si apagas el servidor](#qué-pasa-si-apagas-el-servidor)
10. [Errores comunes](#errores-comunes)

---

## 1. Qué vas a construir

Kubernetes funciona como **cliente y servidor**. El clúster completo vive en la VM; en tu computadora solo corre `kubectl`, que es un cliente que envía peticiones por HTTPS. Tu máquina no ejecuta ni un contenedor.

Eso no es un arreglo del laboratorio: **así se opera Kubernetes en producción.** Nadie entra por SSH a los nodos para desplegar. El ingeniero trabaja desde su laptop, `kubectl` manda la intención al servidor de API, y el clúster se encarga del resto. Entrar por SSH a un nodo suele ser señal de que algo salió mal.

```
   TU COMPUTADORA                                  INTERNET            VM EN AZURE
 ┌─────────────────────┐                              │          ┌──────────────────────────────────┐
 │                     │                              │          │                                  │
 │   kubectl           │   HTTPS                      │          │   ┌──────────────────────────┐   │
 │   (solo cliente)    │ ──────── puerto 16443 ───────┼─────────▶│   │   PLANO DE CONTROL       │   │
 │                     │                              │          │   │                          │   │
 │   ~/.kube/config    │                              │          │   │  API server   ◀── puerta │   │
 │   (credenciales)    │                              │   NSG    │   │  Scheduler    ── coloca  │   │
 │                     │                              │ (firewall│   │  Controller   ── vigila  │   │
 └─────────────────────┘                              │  de      │   │  dqlite       ── guarda  │   │
                                                      │  Azure)  │   └────────────┬─────────────┘   │
 ┌─────────────────────┐                              │          │                │                 │
 │                     │   HTTP                       │          │   ┌────────────▼─────────────┐   │
 │   Navegador         │ ──────── puerto 31245 ───────┼─────────▶│   │   NODO TRABAJADOR        │   │
 │                     │                              │          │   │                          │   │
 └─────────────────────┘                              │          │   │  kubelet   ── ejecuta    │   │
                                                      │          │   │  kube-proxy ── enruta    │   │
                                                      │          │   │  containerd ── contiene  │   │
                                                      │          │   │                          │   │
                                                      │          │   │  ┌────────┐  ┌────────┐  │   │
                                                      │          │   │  │ Pod 1  │  │ Pod 2  │  │   │
                                                      │          │   │  │ nginx  │  │ nginx  │  │   │
                                                      │          │   │  └────────┘  └────────┘  │   │
                                                      │          │   └──────────────────────────┘   │
                                                      │          └──────────────────────────────────┘
```

---

## 2. Los elementos de Kubernetes

Antes de ejecutar nada, conviene saber qué pieza hace qué. Durante el laboratorio vas a ver a todas en acción.

### La idea que sostiene todo

Kubernetes trabaja por **estado deseado**, no por órdenes. Tú no dices "arranca dos servidores". Dices "quiero que siempre existan dos copias de nginx corriendo". Kubernetes compara sin descanso lo que pediste contra lo que hay, y corrige la diferencia. A ese ciclo se le llama **bucle de reconciliación**.

Esa es la diferencia con administrar servidores: aquí no se ejecutan acciones, se declaran intenciones.

### El plano de control — el cerebro

Decide qué debe pasar. No ejecuta tus aplicaciones.

| Elemento | Qué hace | Analogía |
|---|---|---|
| **API server** | Única puerta de entrada. Todo pasa por aquí: tu `kubectl`, los demás componentes, todo. | La recepción del edificio |
| **Almacén de estado** | Guarda el estado deseado y el actual. En MicroK8s es **dqlite**; en Kubernetes estándar, **etcd**. | El expediente maestro |
| **Scheduler** | Decide en qué nodo va cada Pod nuevo, según memoria, CPU y reglas. | Quien asigna las habitaciones |
| **Controller Manager** | Ejecuta los bucles de reconciliación. Nota que falta una copia y pide crearla. | El supervisor de turno |

### El nodo trabajador — los músculos

Aquí corren de verdad los contenedores.

| Elemento | Qué hace |
|---|---|
| **kubelet** | El agente del nodo. Recibe órdenes del API server y se asegura de que los contenedores corran |
| **kube-proxy** | Mantiene las reglas de red para que el tráfico llegue al Pod correcto |
| **Container runtime** | Quien ejecuta el contenedor. Aquí es **containerd** |

### Los objetos que tú declaras

| Objeto | Definición | En este laboratorio |
|---|---|---|
| **Pod** | La unidad mínima: uno o más contenedores que comparten red y almacenamiento. **Es desechable**: si muere, no revive; se crea otro con otro nombre y otra IP | Cada copia de nginx |
| **ReplicaSet** | Cuenta las copias y repone las que faltan. Casi nunca lo creas tú | Lo crea el Deployment |
| **Deployment** | Declara cuántas copias quieres y cómo actualizarlas sin cortar el servicio | `mi-nginx`, con 2 réplicas |
| **Service** | Nombre e IP **estables** que reparten tráfico entre los Pods. Existe porque las IPs de los Pods cambian todo el tiempo | `mi-nginx`, tipo NodePort |
| **Namespace** | División lógica del clúster | Trabajaremos en `default` |
| **Labels** | Etiquetas `clave: valor`. Son el pegamento: así el Service encuentra sus Pods sin conocerlos de antemano | `app: mi-nginx` |

### Los tres tipos de Service

| Tipo | Alcance | Cuándo usarlo |
|---|---|---|
| **ClusterIP** | Solo dentro del clúster | El predeterminado. Comunicación entre servicios |
| **NodePort** | Abre un puerto alto (30000–32767) en el nodo | Pruebas y laboratorios. **El que usaremos** |
| **LoadBalancer** | Pide un balanceador real al proveedor de nube | Producción en nube. En una VM suelta queda en `<pending>` para siempre, porque no hay quien le asigne la IP |

---

## 3. Datos que debes anotar

Llena esta tabla durante el laboratorio. Los vas a necesitar varias veces.

| Dato | Cómo lo obtienes | Tu valor |
|---|---|---|
| IP pública de la VM | Fase 1, paso 1.1 | |
| IP pública de tu computadora | Fase 2, paso 2.3 | |
| Grupo de recursos | Fase 2, paso 2.1 | |
| Nombre del NSG | Fase 2, paso 2.2 | |
| Nombre de la VM | Lo definiste al crearla | |
| Usuario de la VM | Lo definiste al crearla | |

> En los comandos, lo que aparece entre `<` y `>` **debes sustituirlo** por tu valor. No dejes los símbolos: el shell interpreta `<` como redirección y el comando falla.

---

## Fase 0 · Preparar tu computadora

> Todos los comandos de esta fase se ejecutan en **tu computadora local**, no en la VM.

### Paso 0.1 · Instalar Azure CLI

**macOS**

```bash
brew update && brew install azure-cli
```

Si no tienes Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**Windows (PowerShell como administrador)**

```powershell
winget install -e --id Microsoft.AzureCLI
```

**Ubuntu / Debian**

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

### Paso 0.2 · Verificar la instalación

```bash
az version
```

Debe responder con un JSON que incluya `azure-cli`. Si dice *command not found*, cierra y vuelve a abrir la terminal: el PATH solo se recarga en sesiones nuevas.

### Paso 0.3 · Iniciar sesión en Azure

```bash
az login
```

Se abre el navegador. Al terminar, la terminal te muestra tus suscripciones y te pide elegir una. Escribe el número y presiona Enter.

Si estás en una máquina sin navegador:

```bash
az login --use-device-code
```

### Paso 0.4 · Confirmar la suscripción activa

```bash
az account show --output table
```

Si tienes varias suscripciones y la activa no es la correcta:

```bash
az account list --output table
az account set --subscription "<nombre-o-id-de-tu-suscripción>"
```

> **Error frecuente:** `SubscriptionNotFound`. Significa que tu CLI tiene guardada una suscripción vieja o a la que ya no tienes acceso. Se arregla con `az login` y eligiendo la correcta.

### Paso 0.5 · Instalar kubectl

**macOS**

```bash
brew install kubectl
```

**Windows (PowerShell)**

```powershell
winget install -e --id Kubernetes.kubectl
```

**Ubuntu / Debian**

```bash
sudo snap install kubectl --classic
```

### Paso 0.6 · Verificar kubectl

```bash
kubectl version --client
```

### Paso 0.7 · Conectarte a la VM

```bash
ssh <usuario>@<IP_PUBLICA_VM>
```

> **Si aún no tienes MicroK8s instalado en la VM**, estos son los comandos, ya dentro de ella:
>
> ```bash
> sudo snap install microk8s --classic
> sudo usermod -a -G microk8s $USER
> newgrp microk8s
> microk8s status --wait-ready
> microk8s enable dns dashboard ingress
> ```

---

## Fase 1 · Corregir el certificado del clúster

> Todos los comandos de esta fase se ejecutan **dentro de la VM**, por SSH.

**El problema que vamos a resolver:** el certificado del servidor de API que genera MicroK8s solo cubre las direcciones internas de la máquina. Si intentas conectarte desde fuera, `kubectl` rechaza la conexión con un error de certificado. Hay que agregar la IP pública y reemitirlo.

### Paso 1.1 · Obtener la IP pública de la VM

```bash
curl -s ifconfig.me; echo
```

**Anótala en la tabla de la sección 3.**

### Paso 1.2 · Ver qué direcciones cubre hoy el certificado

```bash
sudo grep -A 10 "alt_names" /var/snap/microk8s/current/certs/csr.conf.template
```

Verás una lista con `DNS.1` a `DNS.5` y `IP.1`, `IP.2`. **Fíjate en cuál es el último número `IP.x`**: el siguiente es el que vas a usar.

### Paso 1.3 · Agregar tu IP pública

```bash
sudo nano /var/snap/microk8s/current/certs/csr.conf.template
```

Dentro de la sección `[ alt_names ]`, debajo de la última línea `IP.x`, agrega una nueva con el número siguiente y la IP del paso 1.1:

```
IP.4 = <IP_PUBLICA_VM>
```

Guarda con `Ctrl+O`, Enter, y sal con `Ctrl+X`.

### Paso 1.4 · Reemitir el certificado

```bash
sudo microk8s refresh-certs --cert server.crt
```

Toma un respaldo de los certificados actuales, genera los nuevos y reinicia los servicios del clúster. Tarda alrededor de medio minuto.

### Paso 1.5 · Verificar — PUNTO DE CONTROL

```bash
sudo openssl x509 -in /var/snap/microk8s/current/certs/server.crt -noout -text | grep -A1 "Subject Alternative Name"
```

**Tu IP pública debe aparecer en la lista.** Si no está, el paso 1.3 no se guardó correctamente; repítelo.

No avances sin ver tu IP aquí.

---

## Fase 2 · Abrir los puertos en Azure

> Todos los comandos de esta fase se ejecutan en **tu computadora local**. Azure CLI no necesita estar instalado en la VM.

**Por qué:** la VM está detrás de un grupo de seguridad de red (NSG), el cortafuegos de Azure. Por omisión solo deja entrar SSH. Hay que permitir explícitamente el puerto del servidor de API y el de tu aplicación.

### Paso 2.1 · Encontrar el grupo de recursos

```bash
az vm list --query "[?name=='<NOMBRE_VM>'].{VM:name, RG:resourceGroup, Region:location}" -o table
```

**Anota el valor de `RG`.**

Si sale vacío, la VM está en otra suscripción. Revisa con `az vm list --output table`.

### Paso 2.2 · Encontrar el NSG

```bash
az network nsg list --resource-group <RG> --query "[].name" -o tsv
```

Suele llamarse `<nombre-vm>-nsg`. **Anótalo.**

### Paso 2.3 · Obtener la IP pública de tu computadora

```bash
curl -s ifconfig.me; echo
```

**Anótala.** Es distinta de la IP de la VM.

### Paso 2.4 · Ver qué prioridades ya están ocupadas

```bash
az network nsg rule list --resource-group <RG> --nsg-name <NSG> --query "[].{Nombre:name, Prioridad:priority, Puerto:destinationPortRange}" -o table
```

Cada regla necesita una prioridad única dentro de su dirección. Las de entrada y las de salida se numeran por separado, así que puede haber una regla de salida con prioridad 110 y aun así crear una de entrada con ese mismo número.

### Paso 2.5 · Abrir el puerto del servidor de API

```bash
az network nsg rule create \
  --resource-group <RG> \
  --nsg-name <NSG> \
  --name PermitirAPIKubernetes \
  --priority 110 \
  --protocol Tcp \
  --destination-port-ranges 16443 \
  --source-address-prefixes <IP_TU_COMPUTADORA>/32 \
  --access Allow
```

Debe responder `"provisioningState": "Succeeded"`. Si reclama que la prioridad ya existe, usa otro número libre según el paso 2.4.

| Parámetro | Qué hace |
|---|---|
| `--destination-port-ranges 16443` | El puerto del servidor de API de MicroK8s. **Ojo:** en k3s y Kubernetes estándar es el 6443 |
| `--source-address-prefixes` | Solo tu IP puede entrar |
| `--priority` | Orden de evaluación. Menor número, se evalúa antes |

> **Nunca pongas `*` como origen en el 16443.** Un servidor de API de Kubernetes expuesto a todo internet lo encuentran los escáneres automáticos en cuestión de horas.

### Paso 2.6 · Abrir el puerto de la aplicación

```bash
az network nsg rule create \
  --resource-group <RG> \
  --nsg-name <NSG> \
  --name PermitirNginx \
  --priority 160 \
  --protocol Tcp \
  --destination-port-ranges 31245 \
  --source-address-prefixes <IP_TU_COMPUTADORA>/32 \
  --access Allow
```

El 31245 está dentro del rango que Kubernetes reserva para NodePort (30000–32767). En la Fase 4 fijaremos ese número exacto para que esta regla sirva siempre.

### Paso 2.7 · Verificar que ambas reglas existen

```bash
az network nsg rule list --resource-group <RG> --nsg-name <NSG> --query "[?direction=='Inbound'].{Nombre:name, Prioridad:priority, Puerto:destinationPortRange, Origen:sourceAddressPrefix}" -o table
```

---

## Fase 3 · Conectar kubectl desde tu computadora

> Todos los comandos de esta fase se ejecutan en **tu computadora local**.

### Paso 3.1 · Crear la carpeta de configuración

```bash
mkdir -p ~/.kube
```

### Paso 3.2 · Traer el archivo de configuración desde la VM

```bash
ssh <usuario>@<IP_PUBLICA_VM> 'microk8s config' > ~/.kube/config-clase
```

Este comando ejecuta `microk8s config` **dentro de la VM** y guarda la salida directamente en tu computadora.

> **Importante:** este paso va después de la Fase 1. Si generas el archivo antes de reemitir el certificado, se queda con el viejo y la conexión falla.

### Paso 3.3 · Apuntar la configuración a la IP pública

El archivo viene apuntando a la IP **interna** de Azure, que desde tu computadora no existe.

**macOS**

```bash
sed -i '' "s|<IP_INTERNA>|<IP_PUBLICA_VM>|" ~/.kube/config-clase
```

**Linux**

```bash
sed -i "s|<IP_INTERNA>|<IP_PUBLICA_VM>|" ~/.kube/config-clase
```

> En macOS el `-i` lleva un par de comillas vacías después. En Linux no. Es la diferencia que más tiempo hace perder al copiar comandos entre sistemas.

Para saber cuál es tu IP interna:

```bash
grep server: ~/.kube/config-clase
```

### Paso 3.4 · Proteger el archivo

```bash
chmod 600 ~/.kube/config-clase
```

> Este archivo **contiene las credenciales de administrador del clúster**. No va al repositorio de Git nunca. Agrega a tu `.gitignore`:
> ```
> .kube/
> *kubeconfig*
> config-clase
> ```

### Paso 3.5 · Verificar que apunta bien

```bash
grep server: ~/.kube/config-clase
```

Debe mostrar `server: https://<IP_PUBLICA_VM>:16443`.

### Paso 3.6 · Activar la configuración

```bash
export KUBECONFIG=~/.kube/config-clase
```

### Paso 3.7 · Probar la conexión — PUNTO DE CONTROL

```bash
kubectl get nodes
```

Debe listar tu VM en estado `Ready`.

| Si falla con... | Es porque... |
|---|---|
| `x509: certificate is valid for ...` | La Fase 1 no quedó. Repite y verifica el paso 1.5 |
| Se queda colgado y expira | Falta la regla del NSG, o tu IP cambió |
| `dial tcp <IP interna>` | El paso 3.3 no se aplicó |

### Paso 3.8 · Hacerlo permanente

El `export` del paso 3.6 solo vive en esa terminal. Para no repetirlo:

**macOS y Linux con zsh**

```bash
echo 'export KUBECONFIG=~/.kube/config-clase' >> ~/.zshrc && source ~/.zshrc
```

**Linux con bash**

```bash
echo 'export KUBECONFIG=~/.kube/config-clase' >> ~/.bashrc && source ~/.bashrc
```

---

## Fase 4 · Desplegar una aplicación

> Todos los comandos de esta fase se ejecutan en **tu computadora local**. Es el punto del laboratorio: administrar el clúster sin entrar a la VM.

### Paso 4.1 · Crear el Deployment

```bash
kubectl create deployment mi-nginx --image=nginx:1.27 --replicas=2
```

| Parte | Por qué |
|---|---|
| `nginx:1.27` | Versión explícita. Sin etiqueta equivale a `latest`, que hace imposible saber qué versión está corriendo |
| `--replicas=2` | Dos copias. Con una sola, cada actualización sería una caída visible |

### Paso 4.2 · Ver cómo nacen los Pods

```bash
kubectl get pods -w
```

Verás pasar `ContainerCreating` → `Running`. Sal con `Ctrl+C`.

### Paso 4.3 · Exponer el Deployment con un Service

```bash
kubectl expose deployment mi-nginx --type=NodePort --port=80 --target-port=80
```

| Parámetro | Qué significa |
|---|---|
| `--port=80` | El puerto donde escucha **el Service** |
| `--target-port=80` | El puerto donde escucha **el contenedor** |

> **Este es el error número uno del laboratorio.** Si omites `--target-port`, Kubernetes asume que el contenedor escucha en el mismo puerto que declaraste en `--port`. Si pusiste `--port=8080` sin `--target-port=80`, el Service manda el tráfico al puerto 8080 del Pod, donde nginx no está escuchando. El Service se crea sin quejarse y simplemente no funciona.

### Paso 4.4 · Fijar el NodePort

```bash
kubectl patch svc mi-nginx -p '{"spec":{"ports":[{"port":80,"targetPort":80,"nodePort":31245}]}}'
```

Por omisión Kubernetes asigna un NodePort aleatorio, y cambiaría cada vez que recrearas el Service, dejando inservible la regla del NSG. Al fijarlo en 31245 coincide con lo que abrimos en el paso 2.6.

### Paso 4.5 · Verificar que el Service enruta — PUNTO DE CONTROL

```bash
kubectl get endpoints mi-nginx
```

**Debe mostrar dos direcciones IP**, una por Pod. Si dice `<none>`, el Service no encontró sus Pods: las etiquetas no coinciden y el tráfico no llega a ningún lado.

Este comando es el que diagnostica en un segundo el error del paso 4.3.

### Paso 4.6 · Ver todo junto

```bash
kubectl get all -l app=mi-nginx
```

Aparecen las cuatro piezas: los Pods, el Service, el Deployment y el ReplicaSet que el Deployment creó por su cuenta.

### Paso 4.7 · Abrir en el navegador

```
http://<IP_PUBLICA_VM>:31245
```

Debe salir la página de bienvenida de nginx.

**Ese es el recorrido completo:** tu navegador → internet → NSG de Azure → NodePort del nodo → kube-proxy → Service → uno de los dos Pods.

### Paso 4.8 · Comprobar que el balanceo funciona

```bash
kubectl delete pod $(kubectl get pods -l app=mi-nginx -o jsonpath='{.items[0].metadata.name}')
```

Recarga el navegador de inmediato: **el sitio sigue respondiendo**, porque el otro Pod atiende mientras el Deployment repone el que borraste.

```bash
kubectl get pods -l app=mi-nginx
```

Verás un Pod nuevo, con otro nombre, creado solo. Nadie se lo pidió: el Controller Manager notó que faltaba una copia respecto del estado deseado y la repuso. **Ese es el bucle de reconciliación, en vivo.**

---

## Qué pasa si apagas el servidor

Esta es la duda más común, y la respuesta corta es: **casi nunca hay que reinstalar nada**.

### En la VM — no hay que hacer nada

MicroK8s está instalado como servicio del sistema. Al encender la VM arranca solo, recrea los Pods y recupera los datos. No se reinstala, no se reconfigura, no se pierde el trabajo.

Solo hay que tener paciencia: el clúster tarda entre uno y tres minutos en estabilizarse.

```bash
# Desde tu computadora, tras encender la VM
kubectl get nodes
kubectl get pods -A
```

Si algún Pod aparece en `CrashLoopBackOff` recién encendido, suele ser que arrancó antes que su dependencia. Dale unos minutos. Si persiste:

```bash
kubectl rollout restart deployment/<nombre>
```

### En tu computadora — solo una cosa

El `export KUBECONFIG` **se pierde al cerrar la terminal**. Si no lo dejaste fijo en el paso 3.8, vuelve a ejecutarlo:

```bash
export KUBECONFIG=~/.kube/config-clase
```

Eso es todo, **siempre que la IP pública de la VM no haya cambiado**.

### El caso que sí rompe todo: la IP cambió

Si la IP pública de la VM es **dinámica**, cambia cada vez que la desasignas y la vuelves a encender. Cuando eso pasa fallan dos cosas a la vez: el certificado ya no cubre la nueva IP, y tu kubeconfig apunta a una dirección que ya no es la tuya.

**Verifica qué tipo de IP tienes** (desde tu computadora):

```bash
az network public-ip list --resource-group <RG> --query "[].{Nombre:name, IP:ipAddress, Asignacion:publicIPAllocationMethod, SKU:sku.name}" -o table
```

Si la columna `Asignacion` dice `Static`, no tienes nada de qué preocuparte.

**Si dice `Dynamic`, conviértela ahora** y te ahorras el problema para siempre:

```bash
az network public-ip update \
  --resource-group <RG> \
  --name <nombre-de-la-ip> \
  --allocation-method Static
```

La IP que tengas en ese momento queda reservada. No tiene costo adicional mientras esté asociada a una VM encendida.

**Si la IP ya cambió**, hay que rehacer dos cosas:

1. La Fase 1 completa, con la IP nueva: agregarla al `csr.conf.template` y reemitir el certificado.
2. El paso 3.2 y 3.3: regenerar el kubeconfig y apuntarlo a la IP nueva.

### El otro caso: tu IP cambió

Si trabajas desde casa, tu proveedor de internet probablemente te asigna una IP dinámica. Cuando cambia, el NSG deja de reconocerte y `kubectl` se queda colgado sin explicación.

```bash
# Ver tu IP actual
curl -s ifconfig.me; echo

# Actualizar la regla con la nueva
az network nsg rule update \
  --resource-group <RG> \
  --nsg-name <NSG> \
  --name PermitirAPIKubernetes \
  --source-address-prefixes <IP_NUEVA>/32
```

Para un equipo de cuatro, se listan las cuatro IPs separadas por espacios:

```bash
az network nsg rule update \
  --resource-group <RG> \
  --nsg-name <NSG> \
  --name PermitirAPIKubernetes \
  --source-address-prefixes <IP_1>/32 <IP_2>/32 <IP_3>/32 <IP_4>/32
```

### Resumen de qué se pierde y qué no

| Al apagar la VM | ¿Sobrevive? |
|---|---|
| MicroK8s instalado | Sí |
| Deployments y Services | Sí |
| Datos en volúmenes | Sí |
| Certificado corregido | Sí |
| Reglas del NSG | Sí, viven en Azure, no en la VM |
| Tu kubeconfig local | Sí, es un archivo en tu disco |
| `export KUBECONFIG` | **No.** Se repite o se deja fijo en el perfil del shell |
| La IP pública, si es dinámica | **No.** Hazla estática |

### Apagar correctamente, si pagas por la VM

```bash
# Detiene el cobro de cómputo
az vm deallocate --resource-group <RG> --name <NOMBRE_VM>

# Al retomar
az vm start --resource-group <RG> --name <NOMBRE_VM>
```

> Apagar desde dentro con `sudo poweroff` detiene el sistema operativo pero **Azure te sigue cobrando** el cómputo reservado. Solo `az vm deallocate` libera el cargo.

---

## Errores comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `az: command not found` | Azure CLI no instalado, o PATH sin recargar | Fase 0, o reabrir la terminal |
| `SubscriptionNotFound` | La CLI tiene guardada una suscripción vieja | `az login` y elegir la correcta |
| `x509: certificate is valid for 127.0.0.1, ... not <IP>` | Falta la IP pública en el certificado | Repetir la Fase 1 |
| `kubectl` se queda colgado | Puerto 16443 cerrado, o tu IP cambió | Verificar la regla del NSG |
| `dial tcp <IP interna>:16443` | El kubeconfig no se corrigió | Paso 3.3 |
| `Unable to connect: localhost:8080` | `KUBECONFIG` no está exportado | Paso 3.6 |
| `ENDPOINTS: <none>` | Las etiquetas del Service no coinciden con las de los Pods | Revisar el `--target-port` del paso 4.3 |
| La página no carga en el navegador | El NodePort no está abierto en el NSG | Paso 2.6 |
| `sed: 1: "...": invalid command code` | Sintaxis de Linux usada en macOS | `sed -i ''` con comillas vacías |
| Un Service `LoadBalancer` en `<pending>` eterno | No hay proveedor de nube que asigne la IP | Normal en una VM. Usa NodePort, o instala `metallb` |
| `error: the server doesn't have a resource type` | Versión de `kubectl` muy distinta de la del clúster | Mantener una diferencia máxima de una versión menor |

---

## Para tu reporte

Documenta y justifica:

- Por qué el certificado no servía y qué hiciste para corregirlo.
- Qué puertos abriste, a quién, y por qué el servidor de API no está expuesto a todo internet.
- Dónde vive el clúster y dónde vive `kubectl`, y por qué esa separación es la forma normal de operar Kubernetes.
- Qué pasó al borrar un Pod en el paso 4.8, y qué componente lo repuso.
- Cómo protegiste el archivo de configuración, que es una credencial de administrador.
- Tu procedimiento de encendido y apagado, y quién del equipo es responsable de ejecutarlo.

---

**Documentación oficial**

- MicroK8s: `https://microk8s.io/docs`
- Puertos de MicroK8s: `https://canonical.com/microk8s/docs/services-and-ports`
- Azure CLI para redes: `https://learn.microsoft.com/cli/azure/network/nsg`
- Conceptos de Kubernetes: `https://kubernetes.io/es/docs/concepts/`

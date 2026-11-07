# Práctica  — Gitea en Docker y flujo completo de colaboración

**Cómputo en la Nube** · Individual o en parejas · Una sesión de laboratorio

---

## 1. Objetivo

Levantar un servidor Git propio con **Gitea sobre Docker** y ejecutar el ciclo completo de trabajo colaborativo: clonar, subir cambios, trabajar en una rama, abrir un *pull request*, revisarlo con otro usuario, aprobarlo y fusionarlo.

**Lo que se evalúa no es que Gitea arranque.** Se evalúa que entiendan por qué cada pieza de la configuración está ahí y que completen el flujo hasta la aprobación.

---

## 2. Qué van a aprender

- Definir un servicio con Docker Compose y entender la diferencia entre un contenedor con volumen y uno sin él.
- Por qué un servidor Git necesita persistencia, y qué pasa exactamente cuando no la tiene.
- El flujo de colaboración real: rama, push, pull request, revisión, aprobación, fusión.
- Para qué sirve proteger una rama y por qué sin esa protección el pull request es decorativo.

---

## 3. Requisitos previos

- Docker y Docker Compose instalados y funcionando.
- Git instalado en la máquina local.
- Una carpeta de trabajo vacía para esta práctica.

Verifiquen antes de empezar que Docker responde y que pueden ejecutar un contenedor de prueba. Si eso no funciona, nada de lo demás va a funcionar.

---

## 4. Lo que deben implementar

Esta es la parte que resuelven ustedes. No hay archivo que copiar.

### 4.1 Diseñar el archivo de Docker Compose

Escriban un `docker-compose.yml` que levante Gitea. Debe contemplar, como mínimo:

| Elemento | Qué deben decidir y por qué |
|---|---|
| Imagen | La imagen oficial de Gitea. Fijen una versión, no usen `latest` |
| Volumen de datos | Dónde se guardan los repositorios y la configuración para que sobrevivan a un reinicio |
| Puerto web | Cuál publican hacia el host para entrar por navegador |
| Puerto SSH | El contenedor usa el 22 internamente; decidan a cuál lo mapean en el host y por qué no puede ser el 22 |
| Base de datos | SQLite incluida, o un segundo servicio de PostgreSQL. Justifiquen su elección |
| Variables de entorno | Al menos las de identidad de usuario del contenedor y la URL base del servidor |
| Red | Una red propia para el proyecto |
| Política de reinicio | Qué debe pasar si el contenedor muere o si reinician la máquina |

> **Pista sobre la URL base:** si la configuran mal, Gitea va a mostrar direcciones de clonado que no funcionan desde su máquina. Es el error más común de esta práctica.

### 4.2 Levantar y configurar

1. Levanten los servicios y verifiquen que el contenedor está corriendo y saludable.
2. Entren por navegador y completen la instalación inicial de Gitea.
3. Creen la cuenta de administrador.

### 4.3 Crear dos usuarios

Creen **dos cuentas distintas**: una será el autor del cambio y otra el revisor.

Esto no es un capricho. En el paso del pull request van a necesitar que una persona distinta a la que escribió el código sea quien apruebe. Con un solo usuario, la aprobación no demuestra nada.

### 4.4 Crear el repositorio

1. Creen un repositorio (público o privado, ustedes deciden y lo justifican).
2. Configuren el acceso: llave SSH o token de acceso personal. Documenten cuál eligieron y por qué.

### 4.5 El ciclo de trabajo

Ejecuten en este orden, desde la terminal de su máquina:

| # | Acción | Qué demuestra |
|---|---|---|
| 1 | `clone` del repositorio vacío | El acceso funciona |
| 2 | Crear un archivo, hacer commit y `push` a la rama principal | Pueden escribir |
| 3 | **Proteger la rama principal** desde la configuración del repositorio, exigiendo al menos una aprobación | Sin esto, el pull request es un trámite vacío |
| 4 | Crear una rama nueva, hacer un cambio y hacer `push` de esa rama | Flujo de trabajo por ramas |
| 5 | Abrir un **pull request** desde la interfaz web | — |
| 6 | Intentar fusionarlo con el mismo usuario | **Debe rechazarlo.** Capturen ese momento |
| 7 | Entrar con el segundo usuario, revisar, comentar y **aprobar** | Revisión entre pares |
| 8 | Fusionar el pull request | — |
| 9 | `pull` en la máquina local para traer el cambio fusionado | Cierra el ciclo |

### 4.6 Probar la persistencia

Bajen los contenedores y vuélvanlos a levantar. Entren de nuevo: el repositorio, los usuarios y el historial deben seguir ahí.

Si desaparecieron, el volumen está mal configurado. Arréglenlo y repitan. **Este paso es obligatorio en la entrega.**

---

## 5. Dónde se van a atorar

| Síntoma | Qué está pasando |
|---|---|
| Al reiniciar se pierde todo | No hay volumen, o está montado en la ruta equivocada dentro del contenedor |
| Las URL de clonado no funcionan | La URL base del servidor está mal configurada |
| No pueden clonar por SSH | El puerto SSH del contenedor no está mapeado, o la llave no está cargada en la cuenta |
| Error de permisos en el volumen | El identificador de usuario del contenedor no coincide con el dueño de la carpeta en el host |
| El mismo usuario puede fusionar su propio pull request | La rama no está protegida, o no exigieron aprobación |
| El puerto ya está en uso | Algo más ocupa ese puerto en el host; cámbienlo y documéntenlo |

---

## 6. Entregables

**Un documento en Word** con todo lo siguiente, más los archivos de configuración.

### 6.1 Archivos

- `docker-compose.yml` completo, comentado línea por línea explicando qué hace cada bloque.

### 6.2 Capturas de pantalla

Numeradas y con un pie que explique qué se está viendo. Una captura sin explicación no cuenta.

| # | Captura |
|---|---|
| 1 | Terminal mostrando los contenedores corriendo |
| 2 | Pantalla de Gitea después de la instalación inicial |
| 3 | Los dos usuarios creados, vistos desde el panel de administración |
| 4 | El repositorio creado |
| 5 | Terminal con el `clone` exitoso |
| 6 | Terminal con el primer `push` |
| 7 | La configuración de protección de la rama principal |
| 8 | El pull request abierto |
| 9 | **El intento de fusión rechazado por falta de aprobación** |
| 10 | La aprobación hecha por el segundo usuario |
| 11 | El pull request fusionado y el historial del repositorio |
| 12 | Terminal con el `pull` que trae el cambio fusionado |
| 13 | **Prueba de persistencia**: contenedores bajados, vueltos a levantar, y el repositorio intacto |

### 6.3 Explicación escrita

Media página respondiendo:

- ¿Qué pasaría si quitan el volumen del archivo de Compose?
- ¿Por qué el puerto SSH del contenedor no se puede mapear al 22 del host en la mayoría de las máquinas?
- ¿Qué aporta realmente la protección de rama en un equipo de trabajo?

### 6.4 Declaración de uso de inteligencia artificial

**Obligatoria, incluso si la respuesta es que no la usaron.**

Usar IA está permitido. Lo que no está permitido es entregar algo que no puedan explicar.

| Dónde la usé | Herramienta | Qué le pedí | Qué corregí | Por qué tenía sentido usarla ahí |
|---|---|---|---|---|
| | | | | |

Si no la usaron, escríbanlo explícitamente. Una sección vacía se interpreta como omisión.

> En la revisión se les puede preguntar por **cualquier línea** de su archivo de Compose. Haberla generado con IA no resta puntos; no poder explicarla, sí.

---

## 7. Rúbrica

| Criterio | Peso |
|---|---|
| El archivo de Compose funciona y está correctamente comentado | 25 % |
| Persistencia demostrada con la prueba de bajar y levantar | 15 % |
| Flujo completo hasta el pull request fusionado | 30 % |
| Protección de rama configurada y rechazo demostrado | 15 % |
| Explicación escrita y declaración de IA | 15 % |

---

## 8. Criterio de aceptación

La práctica se da por cumplida cuando, con las capturas en la mano, se puede seguir la historia completa: **el servidor se levantó, dos personas distintas colaboraron, una propuso un cambio, la otra lo aprobó, el cambio se fusionó, y nada se perdió al reiniciar.**

Si falta cualquiera de esos cinco hechos, la práctica está incompleta.

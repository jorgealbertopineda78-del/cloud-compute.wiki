# Trabajo final: automatización de entrega continua sobre Kubernetes

**Cómputo en la Nube** · Equipos de 3 a 4 personas · 6 a 8 semanas
Caso MediSur, S.A. de C.V.

> **Entrega:** un documento en **Microsoft Word** más el repositorio.
> **Demostración:** presentación en clase ante el grupo, con demo en vivo.

---

## 1. Problemática

MediSur migró a la nube hace catorce meses y la infraestructura funciona. La forma de llevar software a producción, no.

**Cómo se despliega hoy:**

- El desarrollador termina su cambio, avisa por chat y manda un archivo comprimido al área de infraestructura.
- Alguien se conecta por SSH al servidor, copia los archivos y reinicia el servicio. El despliegue dura entre dos y tres horas y se hace en sábado.
- No hay pruebas automáticas. Lo que se prueba, se prueba a mano y solo si hay tiempo.
- Nadie revisa la calidad del código antes de que llegue a producción. En el último año aparecieron tres credenciales escritas directamente en el código.
- De cada cuatro despliegues, uno se revierte. Revertir significa volver a conectarse por SSH y restaurar la carpeta anterior, si alguien se acordó de respaldarla.
- Cuando el proceso se cae de madrugada, nadie lo levanta hasta que un usuario reporta que el sistema no responde.
- **Nadie está mirando nada.** No hay métricas, no hay tableros y no hay alertas. El monitoreo son las quejas de los usuarios.
- El 41 % de los cambios se clasifica como *emergencia* para saltarse la revisión del comité, porque el proceso normal tarda demasiado.

**Lo que esto le cuesta al negocio:** las funcionalidades tardan semanas en llegar al usuario, los sábados se van en despliegues, y cada incidente de producción empieza con la pregunta *"¿qué versión está corriendo?"* sin que nadie sepa responderla.

### El encargo

La dirección aprobó modernizar la entrega de software, pero **no quiere empezar por el sistema crítico**. Quiere un piloto: un servicio nuevo y pequeño, con el proceso completo automatizado de principio a fin, para demostrar que funciona antes de migrar el resto.

**Tu equipo es el contratado para construir ese piloto.** El servicio en sí es secundario y deliberadamente simple. Lo que se evalúa es la automatización: que un cambio en el código llegue solo a producción, que no llegue si está mal hecho, que el sistema se recupere sin intervención humana cuando algo falla, y que alguien pueda verlo todo en un tablero.

> **Por qué importa esta distinción:** no te van a calificar por la aplicación. Una API de cuarenta líneas bien automatizada y bien monitoreada vale más en este proyecto que un sistema completo desplegado a mano.

---

## 2. La aplicación piloto

Construyan un servicio deliberadamente mínimo. El lenguaje es libre (Python, Node.js, Java, Go, lo que dominen).

**Endpoints obligatorios:**

| Endpoint | Qué devuelve | Para qué sirve |
|---|---|---|
| `GET /health` | `200 OK` si el proceso vive | Sonda de vitalidad de Kubernetes |
| `GET /ready` | `200 OK` solo si ya puede atender tráfico | Sonda de disponibilidad |
| `GET /version` | Versión, SHA del commit y fecha de construcción | **Clave para la demo**: prueba qué versión está corriendo |
| `GET /metrics` | Métricas en formato Prometheus | **Clave para el monitoreo**: alimenta el tablero |
| `GET /api/items` | Lista de registros | Función de negocio |
| `POST /api/items` | Crea un registro | Función de negocio |

**Requisitos del código:**

- Mínimo cinco pruebas unitarias reales. Una prueba que solo verifica `assert True` no cuenta.
- Cobertura mínima del 60 %.
- `Dockerfile` de varias etapas, imagen final sin herramientas de compilación, ejecutando como usuario sin privilegios.
- Configuración por variables de entorno. Ningún valor fijo en el código.
- Ningún secreto en el repositorio. Ninguno.

El valor que devuelve `/version` debe venir de una variable de entorno inyectada durante la construcción de la imagen. Es lo que les permitirá demostrar, en vivo, que la versión nueva llegó sola.

En `/metrics` deben exponer al menos: total de peticiones por endpoint y código de respuesta, y la duración de las peticiones. Casi todos los lenguajes tienen una biblioteca cliente de Prometheus que lo resuelve en pocas líneas.

---

## 3. Arquitectura del entorno

**Dos máquinas virtuales en Azure, separadas y obligatorias.** No se acepta todo en una sola.

| | **VM-TOOLS** | **VM-K8S** |
|---|---|---|
| Propósito | Construir, analizar y vigilar | Ejecutar la aplicación |
| Tamaño | B4ms — 4 vCPU, 16 GB | B2ms — 2 vCPU, 8 GB |
| Sistema | Ubuntu Server 22.04 LTS | Ubuntu Server 22.04 LTS |
| Disco | SSD estándar 64 GB | SSD estándar 64 GB |
| Qué corre | **Jenkins**, **SonarQube**, Docker, **Prometheus**, **Grafana**, node_exporter | **MicroK8s o k3s**, kube-state-metrics, node_exporter |
| Puertos | 22, 8080 (Jenkins), 9000 (Sonar), 3000 (Grafana), 9090 (Prometheus) | 22, 80, 443, 16443, 9100, 8080 (métricas) |

### Por qué están separadas

- **Aislamiento del radio de impacto.** Si SonarQube agota la memoria de su VM, el clúster que atiende a los usuarios no se entera.
- **El monitoreo no vive dentro de lo que vigila.** Si Prometheus corriera en el clúster y el clúster se cayera, perderían justo la información que necesitan para entender por qué se cayó.
- **Perfiles de recurso distintos.** Las herramientas piden mucha memoria y poca disponibilidad; el clúster pide lo contrario.
- **Es lo que se hace en la realidad.** El servidor de construcción nunca comparte máquina con producción.

### Diagrama

```
   Laptop del equipo
         |
         | git push
         v
   +----------------------+      webhook      +--------------------------------+
   |  Repositorio         | ----------------> |  VM-TOOLS                      |
   |  GitHub o GitLab     |                   |                                |
   |                      |                   |  Jenkins ....... CI/CD         |
   |  + Container         | <---------------- |  SonarQube ..... calidad       |
   |    Registry          |    docker push    |  Docker ........ build         |
   +----------------------+                   |  Prometheus .... metricas      |
                                              |  Grafana ....... tableros      |
                                              |  node_exporter . metricas SO   |
                                              +--------------------------------+
                                                   |                    ^
                                        kubectl apply              scrape
                                                   v                    |
                                              +--------------------------------+
                                              |  VM-K8S                        |
                                              |                                |
                                              |  MicroK8s / k3s                |
                                              |   +--------------------------+ |
                                              |   | Deployment (2 replicas)  | |
                                              |   |  app:1.4.2-a3f9c1b       | |
                                              |   |  /health /ready /metrics | |
                                              |   +--------------------------+ |
                                              |   Service + Ingress            |
                                              |   kube-state-metrics           |
                                              |   node_exporter                |
                                              +--------------------------------+
```

El diagrama de este documento es una referencia. **Ustedes deben entregar el suyo**, hecho en una herramienta de diagramación, con leyenda y con los nombres reales de sus recursos.

---

## 4. Herramientas mínimas

Esto es el piso. Sin alguna de estas, el proyecto está incompleto.

| Proceso | Herramienta mínima | Dónde corre | Por qué esta |
|---|---|---|---|
| Control de versiones | GitHub o GitLab (eligen ustedes) | Nube | Gratuito, privado, con webhooks |
| Estrategia de ramas | `main` protegida + rama por funcionalidad + Pull/Merge Request | — | Fuerza la revisión entre pares |
| Orquestador de CI/CD | **Jenkins** | VM-TOOLS | Requisito del proyecto |
| Definición del pipeline | `Jenkinsfile` versionado | Repositorio | El pipeline es código, no clics |
| Disparo automático | Webhook del repositorio | — | Nadie oprime "construir" |
| Construcción y pruebas | La herramienta del lenguaje | VM-TOOLS | — |
| Cobertura | coverage.py, JaCoCo o equivalente | VM-TOOLS | Alimenta el reporte de Sonar |
| Análisis estático | **SonarQube Community** | VM-TOOLS | Requisito del proyecto |
| Puerta de calidad | Quality Gate que **rompe el build** | VM-TOOLS | Si no detiene nada, no es una puerta |
| Imagen de contenedor | Docker, `Dockerfile` multietapa | VM-TOOLS | — |
| Registro de imágenes | GitLab Container Registry o GHCR | Nube | Gratuito y privado |
| Etiquetado de imagen | SHA corto del commit: `1.4.2-a3f9c1b` | — | **Nunca `latest`** |
| Secretos del pipeline | Jenkins Credentials | VM-TOOLS | Fuera del código |
| Orquestación | **MicroK8s o k3s** | VM-K8S | Kubernetes real, ligero |
| Manifiestos | Deployment, Service, ConfigMap, Secret | Repositorio | Versionados |
| Autocuración | Sondas, `replicas: 2` | VM-K8S | Es lo que se demuestra en vivo |
| Despliegue | `kubectl` desde Jenkins con kubeconfig | — | — |
| Reversión | `kubectl rollout undo` | VM-K8S | Debe funcionar y demostrarse |
| **Métricas del sistema** | **node_exporter** | **Ambas VMs** | CPU, memoria, disco, red |
| **Métricas del clúster** | **kube-state-metrics** | **VM-K8S** | Estado de pods, réplicas, reinicios |
| **Recolección** | **Prometheus** | **VM-TOOLS** | Guarda la serie de tiempo |
| **Visualización** | **Grafana** | **VM-TOOLS** | Tableros de infraestructura y aplicación |
| **Alertas** | **Alertmanager** o alertas de Grafana | **VM-TOOLS** | Avisan antes de que lo note el usuario |

---

## 5. Flujo mínimo

### Integración continua — se dispara con cada push

| # | Etapa | Qué pasa | Cuándo falla |
|---|---|---|---|
| 1 | Disparo | El webhook avisa a Jenkins. Nadie oprime nada. | — |
| 2 | Checkout | Jenkins clona el commit exacto y guarda el SHA. | — |
| 3 | Dependencias | Instalación con versiones fijadas. | — |
| 4 | Pruebas unitarias | Se ejecutan todas y se genera el reporte de cobertura. | Si una prueba falla |
| 5 | Análisis SonarQube | Se envía el código y la cobertura al servidor. | — |
| 6 | **Puerta de calidad** | Jenkins espera el veredicto de Sonar. | Si hay bugs críticos, vulnerabilidades o cobertura bajo el umbral |
| 7 | Construcción de imagen | `docker build` con el SHA inyectado en `/version`. | Si el Dockerfile falla |
| 8 | Publicación | `docker push` al registro, con etiqueta de SHA y de versión. | Si las credenciales no funcionan |

**Si cualquier etapa falla, el pipeline se detiene y nada llega a Kubernetes.** Ese es el punto completo del ejercicio.

### Entrega continua — solo si la integración pasó

| # | Etapa | Qué pasa |
|---|---|---|
| 9 | Despliegue | Jenkins actualiza el Deployment con la etiqueta nueva |
| 10 | Verificación | `kubectl rollout status` con tiempo límite. Si los pods no quedan listos, falla |
| 11 | Prueba de humo | `curl` a `/health` y a `/version` contra el servicio desplegado |
| 12 | Resultado | Pipeline en verde, o reversión automática y pipeline en rojo |

### Lo que Kubernetes hace solo

- **Dos réplicas como mínimo.** Un pod puede morir sin que el servicio se caiga.
- **Sonda de vitalidad.** Si el proceso se cuelga, Kubernetes reinicia el contenedor.
- **Sonda de disponibilidad.** Un pod que arrancó pero no está listo no recibe tráfico.
- **Actualización gradual.** Los pods se reemplazan por lotes, sin interrupción.
- **`kubectl rollout undo`.** Vuelve a la versión anterior en segundos.

---

## 6. Monitoreo (requisito, no extra)

Automatizar el despliegue sin monitorear el resultado solo sirve para equivocarse más rápido. Este bloque es obligatorio y pesa en la calificación.

### 6.1 Monitoreo de la infraestructura

Lo que vigilan de las **dos máquinas virtuales**:

| Métrica | Por qué importa |
|---|---|
| Uso de CPU | Un SonarQube saturado hace que el pipeline parezca "colgado" |
| Memoria disponible | Es lo que tumba a SonarQube y al clúster |
| **Espacio en disco** | La causa número uno de caídas de Jenkins: los artefactos e imágenes llenan el disco |
| Tráfico de red | Detecta transferencias inesperadas |
| Estado de los servicios | Jenkins, SonarQube, Prometheus y Grafana arriba o abajo |
| Tiempo encendido | Les sirve también para controlar el crédito de Azure |

### 6.2 Monitoreo de la solución

Lo que vigilan de **la aplicación en Kubernetes**:

| Métrica | De dónde sale | Qué les dice |
|---|---|---|
| Réplicas listas contra deseadas | kube-state-metrics | Si el despliegue quedó a medias |
| Reinicios de contenedor | kube-state-metrics | Si hay un pod en ciclo de reinicio |
| Peticiones por segundo | `/metrics` de la app | Carga real del servicio |
| Tasa de error (respuestas 5xx) | `/metrics` de la app | Si la versión nueva rompió algo |
| Latencia de respuesta | `/metrics` de la app | Experiencia del usuario |
| CPU y memoria por pod | kube-state-metrics | Si los límites están mal dimensionados |
| Versión desplegada | Etiqueta de la métrica | Permite correlacionar un pico de error con un despliegue |

### 6.3 Entregables de monitoreo

**Dos tableros en Grafana, como mínimo:**

1. **Tablero de infraestructura:** las dos VMs lado a lado, con CPU, memoria y disco.
2. **Tablero de la aplicación:** réplicas, reinicios, peticiones por segundo, tasa de error y latencia.

**Tres alertas, como mínimo:**

| Alerta | Condición sugerida | Por qué |
|---|---|---|
| Disco por llenarse | Uso > 80 % en cualquier VM | Salva a Jenkins antes de que muera |
| Pod en ciclo de reinicio | Más de 3 reinicios en 10 minutos | Detecta la versión rota |
| Servicio degradado | Réplicas listas < réplicas deseadas por más de 5 minutos | El despliegue falló a medias |

Las alertas pueden llegar a correo, Slack, Teams o Discord. Lo que importa es que lleguen a algún lado y que lo demuestren.

### 6.4 Lo que deben mostrar en la demo

Con el tablero proyectado, eliminan un pod y **explican lo que ocurre en la gráfica**: el conteo de réplicas listas baja, el de reinicios sube, y ambos vuelven a su valor normal sin que nadie intervenga. Ese momento es el que conecta todo el proyecto.

---

## 7. Herramientas opcionales

Suman puntos. Elijan dos o tres según el tiempo que les quede, no todas.

| Herramienta | Qué agrega | Esfuerzo |
|---|---|---|
| **Trivy** | Escanea la imagen y falla si hay vulnerabilidades críticas | Bajo |
| **gitleaks** | Detecta secretos filtrados en el historial de Git | Bajo |
| **Hadolint** | Analiza el `Dockerfile` en busca de malas prácticas | Muy bajo |
| **Loki + Promtail** | Centraliza los registros junto a las métricas en Grafana | Medio |
| **Helm** | Empaqueta los manifiestos y permite valores por entorno | Medio |
| **Ingress NGINX + cert-manager** | Expone el servicio por HTTPS con certificado gratuito | Medio |
| **Horizontal Pod Autoscaler** | Agrega réplicas según el consumo de CPU | Bajo |
| **Argo CD** | GitOps: el clúster se sincroniza solo contra el repositorio | Alto |
| **Terraform** | Las dos VMs provisionadas por código | Medio |
| **Ansible** | Instalación de Jenkins, Sonar, Prometheus y k3s automatizada | Medio |
| **Sealed Secrets** | Secretos cifrados que sí pueden vivir en el repositorio | Medio |
| **k6 o Locust** | Prueba de carga como etapa del pipeline | Medio |
| **Azure Monitor** | Métricas de plataforma de las VMs, complementando a Prometheus | Bajo |
| **Dependabot o Renovate** | Propuestas automáticas de actualización de dependencias | Bajo |

---

## 8. Flujos opcionales

| Flujo | En qué consiste | Qué demuestra |
|---|---|---|
| **GitOps con Argo CD** | Jenkins solo construye, publica y actualiza un repositorio de manifiestos. Argo CD sincroniza el clúster. Jenkins pierde el acceso de escritura a Kubernetes. | El repositorio como única fuente de verdad |
| **Múltiples entornos** | Namespaces `dev`, `staging` y `prod`. A `dev` se despliega solo; a `prod` hace falta aprobación manual. | Promoción controlada |
| **Pipeline multirrama** | Cada Pull Request despliega en un namespace temporal que se borra al cerrarlo. | Entornos efímeros de revisión |
| **Despliegue canario** | El 10 % del tráfico va a la versión nueva; sube si las métricas aguantan. | Liberación progresiva |
| **Reversión automática por métricas** | Si la tasa de error supera el umbral tras desplegar, el pipeline revierte solo. | Recuperación sin humanos |
| **Interruptores de funcionalidad** | Un flag en ConfigMap enciende o apaga una funcionalidad sin desplegar. | Desplegar ≠ liberar |
| **Experimento de caos** | Un trabajo programado elimina un pod al azar cada hora. | El sistema aguanta solo |

---

## 9. Entregable escrito: documento en Word

**Un solo documento en formato Microsoft Word (.docx).** No se aceptan PDF sueltos, ni capturas por separado, ni enlaces a Google Docs.

El documento debe contener las trece secciones siguientes, en este orden:

| # | Sección | Qué debe incluir |
|---|---|---|
| 1 | **Portada** | Nombre del proyecto, integrantes con su rol en el equipo, materia, fecha |
| 2 | **Problemática y objetivo** | El problema de MediSur en sus palabras y qué resuelve su solución |
| 3 | **Diagrama de arquitectura** | Diagrama propio, legible, con leyenda, con las dos VMs, el repositorio, el registro, el clúster y el monitoreo. Acompañado de una explicación en prosa |
| 4 | **Inventario de aplicaciones y herramientas** | Tabla completa. Ver 9.1 |
| 5 | **CMDB de la solución** | Elementos de configuración y sus relaciones. Ver 9.2 |
| 6 | **Diseño del pipeline** | Etapas de integración y entrega, qué detiene cada una, con el `Jenkinsfile` comentado |
| 7 | **Monitoreo** | Qué se vigila de la infraestructura y de la aplicación, capturas de los dos tableros, las tres alertas configuradas |
| 8 | **Uso de inteligencia artificial** | Declaración obligatoria. Ver 9.3 |
| 9 | **Evidencias** | Capturas del pipeline fallando por Sonar, del pipeline en verde, de la imagen en el registro, de los pods corriendo |
| 10 | **Decisiones de diseño** | Qué eligieron, por qué, y qué alternativas descartaron |
| 11 | **Control de costos** | Consumo real del crédito de Azure y qué hicieron para contenerlo |
| 12 | **Conclusiones y lecciones aprendidas** | Qué funcionó, qué no, qué harían distinto |
| 13 | **Anexos** | Enlace al repositorio, enlace al video de respaldo, referencias |

Extensión sugerida: de 15 a 25 páginas incluyendo capturas.

### 9.1 Inventario de aplicaciones y herramientas

Una fila por cada aplicación, herramienta o servicio que usaron. Sin excepciones: si lo instalaron, va en la tabla.

| Columna | Qué poner |
|---|---|
| Nombre | Jenkins, SonarQube, Prometheus, Grafana, MicroK8s, Docker, node_exporter… |
| Versión | La exacta que instalaron |
| Categoría | CI/CD, calidad, contenedores, orquestación, monitoreo, repositorio, registro |
| Dónde corre | VM-TOOLS, VM-K8S, nube, laptop |
| Para qué la usaron | Una o dos frases, concretas, no la descripción del fabricante |
| Por qué esa y no otra | La alternativa que descartaron y el criterio |
| Licencia o costo | Community, gratuita, incluida en el crédito |

La columna **"por qué esa y no otra"** es la que se califica. "Porque es la más usada" no es una justificación; "porque Grafana se conecta nativamente a Prometheus y ya teníamos Prometheus" sí lo es.

### 9.2 CMDB de la solución

Usen el mismo formato visto en clase. Mínimo **ocho elementos de configuración** con sus atributos y **sus relaciones**.

Lo que debe aparecer, como mínimo:

- Las dos máquinas virtuales
- El clúster de Kubernetes
- El Deployment de la aplicación
- La imagen de contenedor en el registro
- El repositorio de código
- El servidor de Jenkins y el de SonarQube
- El servidor de Prometheus y el tablero de Grafana

Con sus relaciones correspondientes: *se ejecuta en*, *depende de*, *construye a*, *monitorea a*, *almacena a*.

La relación **"monitorea a"** es nueva respecto a lo visto en clase y conviene que la razonen: ¿qué pasa con la vigilancia si cae la VM que contiene a Prometheus?

### 9.3 Declaración de uso de inteligencia artificial

**Usar herramientas de IA está permitido y se espera que lo hagan.** Lo que no está permitido es entregar algo que no puedan explicar.

Si usaron IA en cualquier parte del proyecto, documenten cada uso en esta tabla:

| Columna | Qué poner |
|---|---|
| Dónde se usó | Dockerfile, Jenkinsfile, manifiestos, pruebas, consultas de Prometheus, redacción del documento |
| Herramienta | Claude, ChatGPT, Copilot, Gemini, la que haya sido |
| Qué le pidieron | La esencia de la petición, no la conversación completa |
| Qué devolvió | Resumen de la respuesta |
| Qué corrigieron | Qué estaba mal, qué ajustaron y por qué |
| Justificación | Por qué tenía sentido usarla ahí y no resolverlo a mano |

Además, **expliquen en prosa esa parte del proceso**: cómo encaja lo que la IA generó dentro de la solución completa, y qué entendieron de ello.

**Si no la usaron, dígalo explícitamente.** Una sección vacía se interpreta como omisión, no como ausencia de uso.

> **Regla de la defensa:** durante la presentación se les puede preguntar por **cualquier línea** del código o de la configuración, sea de autoría propia o generada por IA. No poder explicarla cuesta puntos; haberla generado con IA y poder explicarla, no cuesta ninguno.

---

## 10. Presentación en clase

**Veinte minutos de exposición más cinco de preguntas.** Ante el grupo completo.

### Estructura sugerida

| Tiempo | Parte | Contenido |
|---|---|---|
| 2 min | Problema y solución | Qué resolvieron y para quién |
| 3 min | Arquitectura | Su diagrama proyectado, explicado |
| 2 min | Herramientas | Las que eligieron y por qué |
| **10 min** | **Demostración en vivo** | Ver abajo |
| 2 min | Uso de IA y lecciones aprendidas | Dónde la usaron y qué aprendieron |
| 1 min | Costos | Cuánto consumieron del crédito |
| 5 min | Preguntas | Del grupo y del instructor |

**Todos los integrantes deben hablar.** El reparto es decisión del equipo, pero un integrante que no expone no recibe la calificación de presentación.

### La demostración en vivo

| # | Lo que tienen que mostrar |
|---|---|
| 1 | `curl /version` contra el servicio corriendo. Anoten el SHA que aparece. |
| 2 | Hacen un cambio visible en el código y lo suben a una rama. Abren el Pull Request. |
| 3 | Jenkins arranca **solo**. Nadie toca la interfaz. |
| 4 | **Muestran el pipeline fallando a propósito**: suben código con un bug crítico o con la cobertura por debajo del umbral y Sonar detiene el build. La imagen no se construye. |
| 5 | Corrigen, fusionan a `main`, y el pipeline completo pasa en verde. |
| 6 | Muestran la imagen nueva en el registro, con la etiqueta del SHA. |
| 7 | `kubectl get pods -w` mientras ocurre la actualización gradual. |
| 8 | `curl /version` otra vez: el SHA cambió. **Nadie se conectó por SSH a ningún lado.** |
| 9 | **Con el tablero de Grafana proyectado**, ejecutan `kubectl delete pod <uno>` y explican lo que ven en la gráfica mientras el pod vuelve solo. |
| 10 | `kubectl rollout undo` y `curl /version` muestra la versión anterior. |

Los pasos 4, 8, 9 y 10 son los que definen la calificación. Un pipeline que nunca falla no demuestra que haya una puerta de calidad.

**Plan de respaldo:** entreguen también un video de 10 a 15 minutos con la demostración completa. Si algo se cae durante la clase, el video evita que pierdan la calificación, pero no sustituye a la presentación en vivo.

---

## 11. Reglas que no se negocian

- **Dos máquinas virtuales separadas.** Todo en una sola no cumple el requisito de arquitectura.
- **Ninguna etiqueta `latest`.** Kubernetes no puede saber si la imagen cambió, el rollback no funciona y nadie puede responder qué versión está corriendo.
- **Ningún secreto en el repositorio.** Ni en el `Jenkinsfile`, ni en los manifiestos, ni en el historial. Si se filtra uno, rótenlo y documéntenlo: eso suma, ocultarlo resta.
- **El pipeline vive en el repositorio.** Un pipeline configurado a clics no se puede revisar ni reconstruir.
- **Mínimo dos réplicas.** Con una sola no hay nada que demostrar en el paso 9.
- **Sondas declaradas.** Sin ellas Kubernetes no sabe cuándo reiniciar ni cuándo mandar tráfico.
- **Los tableros deben tener datos reales.** Un Grafana recién instalado y vacío no cuenta como monitoreo.
- **Nada de despliegues manuales.** Si durante la demo alguien se conecta por SSH al clúster para arreglar algo, esa parte se da por no cumplida.
- **La declaración de uso de IA es obligatoria**, incluso si la respuesta es que no la usaron.

---

## 12. Control de costos

Azure for Students otorga **100 USD de crédito** y no admite tarjeta. Dos VMs lo consumen sin problema si las dejan encendidas.

**Estimación para ocho semanas, aproximadamente 10 horas de uso por semana:**

| Concepto | Cálculo aproximado | Costo estimado |
|---|---|---|
| VM-TOOLS (B4ms) | 80 h × ~0.17 USD/h | ~14 USD |
| VM-K8S (B2ms) | 80 h × ~0.08 USD/h | ~7 USD |
| Discos, 2 meses | 2 × 64 GB SSD estándar | ~20 USD |
| Direcciones IP y red | — | ~5 USD |
| **Total estimado** | | **~46 USD** |

Son cifras de orden de magnitud. Verifiquen en la calculadora de precios de Azure antes de crear las VMs, porque varían por región.

**Lo que hay que hacer sí o sí:**

- **Apagar las VMs desde el portal de Azure** (no con `shutdown` dentro del sistema operativo). Solo detenidas desde el portal quedan liberadas y dejan de cobrar cómputo.
- **Configurar apagado automático** diario en ambas VMs. Es una casilla en el portal y es el ahorro más grande.
- **Los discos se cobran aunque la VM esté apagada.** Es el gasto que nadie anticipa. Por eso 64 GB y no 128.
- **Prometheus crece.** Fijen una retención de 15 días como máximo o el disco se llena y tumban a Jenkins.
- **Alerta de presupuesto en 50 USD.** Configúrenla el primer día, no el último.
- **Al terminar, borren el grupo de recursos completo.** No las VMs una por una: quedan discos, IPs y tarjetas de red huérfanas cobrando.

---

## 13. Calendario sugerido

| Semana | Objetivo | Cómo saben que terminaron |
|---|---|---|
| 1 | Equipo, repositorio, las dos VMs creadas, aplicación mínima en local | `curl localhost/health` responde |
| 2 | Docker: imagen construida y publicada a mano en el registro | La imagen aparece en el registro |
| 3 | Jenkins instalado, primer pipeline que clona y ejecuta pruebas | El pipeline corre al hacer push |
| 4 | SonarQube integrado y quality gate rompiendo el build | Logran que falle a propósito |
| 5 | Kubernetes instalado, despliegue manual con dos réplicas y sondas | `kubectl delete pod` y el pod vuelve |
| 6 | Jenkins despliega a Kubernetes de forma automática | Push en `main` cambia `/version` solo |
| 7 | **Prometheus, Grafana, los dos tableros y las tres alertas** | El tablero muestra datos reales |
| 8 | Documento en Word, extras, ensayo de la presentación | Checklist de la sección 10 completo |

**Las semanas 4 y 7 son donde se traba la mayoría.** Si llegan a la semana 5 sin el quality gate funcionando, pidan asesoría en lugar de seguir avanzando.

---

## 14. Rúbrica

| Criterio | Peso | Qué se evalúa |
|---|---|---|
| Pipeline de integración continua | 15 % | Se dispara solo, ejecuta pruebas, el quality gate detiene el build de verdad |
| Contenedores y registro | 10 % | Dockerfile correcto, imagen sin privilegios, etiquetado por SHA, publicación automática |
| Despliegue en Kubernetes | 15 % | Despliegue automático, manifiestos versionados, actualización sin interrupción |
| Autocuración y reversión | 10 % | Sondas correctas, el pod se recupera en vivo, `rollout undo` funciona |
| **Monitoreo** | **15 %** | Dos tableros con datos reales, tres alertas funcionando, saben leer sus propias gráficas |
| Seguridad del proceso | 5 % | Sin secretos en el repositorio, credenciales gestionadas, permisos mínimos |
| **Documento en Word** | **15 %** | Diagrama propio, inventario justificado, CMDB con relaciones, decisiones argumentadas |
| **Declaración y defensa del uso de IA** | **5 %** | Documentada con honestidad y pueden explicar lo que entregaron |
| Presentación en clase | 10 % | Todos exponen, muestran el fallo a propósito, responden preguntas |
| **Extras** | **+10 %** | Hasta tres herramientas o flujos opcionales, bien integrados |

**El criterio de mayor peso combinado es la automatización observable.** Un proyecto con una aplicación sofisticada desplegada a mano y sin monitoreo obtiene menos que una aplicación trivial con el flujo completo funcionando y un tablero que lo demuestre.

---

## 15. Errores típicos

| Error | Consecuencia | Cómo evitarlo |
|---|---|---|
| Usar `latest` como etiqueta | Kubernetes no detecta el cambio; el rollback no sirve | Etiqueten con el SHA del commit |
| Montar todo en una sola VM | Incumple el requisito y SonarQube asfixia al clúster | Dos VMs, como se indica en la sección 3 |
| SonarQube en una VM pequeña | Se cae sin mensaje claro | 16 GB en la VM de herramientas |
| Quality gate configurado pero no bloqueante | El pipeline pasa aunque Sonar repruebe | `waitForQualityGate abortPipeline: true` |
| Instalar Grafana y no configurar nada | El monitoreo cuenta como no entregado | Dos tableros con datos reales y tres alertas |
| Poner Prometheus dentro del clúster | Si el clúster cae, pierden la vista justo cuando la necesitan | Prometheus en VM-TOOLS |
| Prometheus sin límite de retención | Llena el disco y tumba a Jenkins | Retención de 15 días |
| Dejar el kubeconfig en el repositorio | Credencial expuesta; resta puntos | Jenkins Credentials |
| Una sola réplica | No hay nada que demostrar en el paso 9 | `replicas: 2` como mínimo |
| Sin sonda de disponibilidad | Errores durante cada despliegue | Declaren `readinessProbe` |
| Jenkins expuesto en 8080 a todo internet | Objetivo de ataque real | Restrinjan el NSG a los rangos del webhook, o usen sondeo cada 2 minutos |
| Copiar configuración generada por IA sin entenderla | No pueden defenderla en la presentación | Documéntenla y revísenla línea por línea |
| Dejar las VMs encendidas | El crédito se agota antes de terminar | Apagado automático desde el día uno |
| Empezar la presentación sin ensayar | Se les va el tiempo en el paso 3 | Ensáyenla completa dos veces |

---

## 16. Decisiones que debe tomar el equipo

Documéntenlas en la sección 10 del documento. No hay respuestas correctas, pero sí justificaciones malas.

- ¿GitHub o GitLab? ¿Qué pesó en la decisión?
- ¿MicroK8s o k3s? ¿Por qué no el otro?
- ¿El pipeline despliega directo con `kubectl` o adoptan GitOps?
- ¿Qué umbral de cobertura fijan y por qué ese número?
- ¿Qué métricas eligieron vigilar y cuáles descartaron?
- ¿A quién le llegan las alertas y en cuánto tiempo debería responder?
- ¿Qué pasa si el quality gate falla en un hotfix urgente de producción? ¿Se salta, se baja el umbral, o se espera?
- ¿Cuántos entornos manejan y quién aprueba el paso a producción?

Las dos últimas son las que más discusión generan y las que más se parecen a la vida real.

---

*Trabajo final · Cómputo en la Nube · Los datos de MediSur son ficticios y se usan con fines didácticos.*

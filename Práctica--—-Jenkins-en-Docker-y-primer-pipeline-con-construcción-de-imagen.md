# Práctica  — Jenkins en Docker y primer pipeline con construcción de imagen

**Cómputo en la Nube** · Individual o en parejas · Una o dos sesiones de laboratorio

---

## 1. Objetivo

Levantar **Jenkins sobre Docker**, conectarlo a un repositorio Git y construir un pipeline que haga tres cosas sin intervención humana:

1. Traer el código del repositorio.
2. Construir una imagen de Docker a partir de ese código.
3. Verificar que la imagen generada **funciona de verdad**.

La aplicación es un "hola mundo". La aplicación no importa. Lo que importa es que, al terminar, puedan tomar la imagen que produjo Jenkins, ejecutarla con `docker run` en su máquina, y que responda correctamente.

> **Continuidad con la práctica 01:** si ya tienen Gitea funcionando, úsenlo como repositorio. Si prefieren GitHub o GitLab, también es válido, pero entonces no van a enfrentar el problema de red del paso 5.4, que es uno de los más instructivos.

---

## 2. Qué van a aprender

- Por qué un Jenkins recién instalado **no puede construir imágenes de Docker**, y cuáles son las dos formas de resolverlo.
- La diferencia entre configurar un trabajo a clics y definirlo como código en un `Jenkinsfile`.
- Por qué dos contenedores en la misma máquina no se alcanzan entre sí usando `localhost`.
- Qué significa que una imagen esté correctamente etiquetada.

---

## 3. Requisitos previos

- Docker y Docker Compose funcionando.
- Un repositorio Git accesible (el Gitea de la práctica 01, o GitHub/GitLab).
- Haber completado la práctica 01 o tener experiencia equivalente con Git.

---

## 4. La aplicación

Escriban un "hola mundo" que **sirva por HTTP**. El lenguaje es libre: Python, Node.js, Java, Go, el que dominen.

**Requisitos:**

- Escucha en un puerto configurable por variable de entorno.
- Al consultarla, devuelve un texto que incluya: el saludo, **el nombre de su equipo o matrícula**, y el número de versión.
- Un `Dockerfile` que la empaquete.

El identificador del equipo en la respuesta es lo que permite verificar que la imagen que están ejecutando es la suya y no una de ejemplo.

**Antes de automatizar nada**, construyan la imagen a mano y ejecútenla. Si no funciona a mano, no va a funcionar desde Jenkins, y van a perder horas buscando el error en el lugar equivocado.

---

## 5. Lo que deben implementar

### 5.1 Jenkins en Docker con persistencia

Diseñen el archivo de Compose o el comando de ejecución para Jenkins. Debe contemplar:

| Elemento | Qué deben decidir |
|---|---|
| Imagen base | La oficial de Jenkins LTS. Fijen la versión |
| Volumen | Dónde vive el directorio de datos de Jenkins para no perder la configuración |
| Puertos | El de la interfaz web y el de los agentes |
| Red | Cómo va a alcanzar al repositorio |
| Acceso a Docker | **El punto central de esta práctica.** Ver 5.2 |

Si no montan el volumen, cada reinicio les borra los trabajos, los plugins y las credenciales. Lo van a descubrir solos, pero mejor que lo sepan antes.

### 5.2 El problema central: Jenkins no tiene Docker

Un contenedor de Jenkins recién levantado **no trae el cliente de Docker ni puede hablar con el motor de Docker del host**. Su pipeline va a fallar con un mensaje de que `docker` no existe.

Tienen dos caminos. **Elijan uno, impleméntenlo y justifíquenlo en la entrega:**

| Opción | En qué consiste | A favor | En contra |
|---|---|---|---|
| **A. Docker del host** | Construir una imagen propia a partir de la de Jenkins, instalando dentro el cliente de Docker, y montar el socket del motor de Docker del host | Simple, rápido, no duplica el motor | Jenkins obtiene control sobre el Docker del host; implicación de seguridad que deben comentar |
| **B. Docker dentro de Docker** | Levantar un segundo contenedor que corre su propio motor de Docker y apuntar Jenkins hacia él por red | Aislado del host | Más piezas, más configuración, certificados de por medio |

La opción A es la más común en entornos de aprendizaje. La B es más limpia conceptualmente. Ambas son respuestas válidas si pueden explicar la que eligieron.

> Si eligen la opción A, van a toparse con un error de permisos sobre el socket. Investiguen por qué ocurre y resuélvanlo. Esa investigación es parte de la práctica.

### 5.3 Puesta en marcha de Jenkins

1. Recuperen la contraseña inicial de desbloqueo. Está en el log del contenedor y también dentro del volumen.
2. Instalen los plugins sugeridos, más los que necesiten para trabajar con Docker y con pipelines.
3. Creen el usuario administrador.

### 5.4 Conectar Jenkins con el repositorio

Si su repositorio corre en otro contenedor (el Gitea de la práctica 01), **Jenkins no lo va a encontrar en `localhost`**. Desde dentro del contenedor de Jenkins, `localhost` es el propio Jenkins.

Investiguen y resuelvan. Hay al menos tres caminos: una red de Docker compartida entre ambos, la dirección IP del host, o el nombre especial que Docker expone para alcanzar al host. **Documenten cuál usaron y por qué.**

Después:

1. Creen en Jenkins una credencial con el usuario y el token de acceso del repositorio. Nunca la contraseña de la cuenta.
2. Verifiquen la conexión antes de seguir.

### 5.5 Escribir el Jenkinsfile

El pipeline se define en un archivo `Jenkinsfile` **versionado dentro del repositorio**, no a clics en la interfaz.

Etapas mínimas:

| # | Etapa | Qué debe hacer |
|---|---|---|
| 1 | Checkout | Traer el código y capturar el identificador del commit |
| 2 | Construcción | `docker build` de la imagen |
| 3 | Etiquetado | Dos etiquetas: una con el número de build o el SHA del commit, y otra legible. **Nunca solo `latest`** |
| 4 | Prueba de humo | Levantar un contenedor con la imagen recién construida, consultarla, verificar la respuesta y apagarlo |
| 5 | Limpieza | Eliminar el contenedor de prueba, pase lo que pase |

La etapa 4 es la que convierte esto en un pipeline útil. Sin ella solo están construyendo un archivo que nadie comprobó.

### 5.6 Crear el trabajo en Jenkins

Creen un trabajo de tipo **Pipeline**, configurado para leer el `Jenkinsfile` desde el repositorio. No peguen el script en la interfaz de Jenkins: si lo hacen, el pipeline deja de estar versionado y no se puede revisar.

Ejecútenlo. Va a fallar. Lean el log de consola, corrijan, vuelvan a ejecutar. Ese ciclo es el trabajo real.

### 5.7 Verificación final

Desde la terminal de su máquina, **fuera de Jenkins**:

1. Listen las imágenes de Docker y confirmen que la imagen construida por Jenkins está ahí, con su etiqueta.
2. Ejecuten un contenedor a partir de esa imagen, publicando el puerto.
3. Consulten el servicio y confirmen que devuelve el saludo con el identificador de su equipo y la versión correcta.

**Si este paso no funciona, la práctica no está cumplida**, por más verde que se vea el pipeline.

---

## 6. Dónde se van a atorar

| Síntoma | Qué está pasando |
|---|---|
| `docker: not found` dentro del pipeline | El cliente de Docker no está instalado en la imagen de Jenkins |
| Permiso denegado al socket de Docker | El usuario de Jenkins dentro del contenedor no pertenece al grupo dueño del socket |
| Jenkins no alcanza el repositorio | Está usando `localhost`, que dentro del contenedor apunta a sí mismo |
| Al reiniciar se pierde todo | Falta el volumen del directorio de datos de Jenkins |
| El pipeline pasa pero la imagen no sirve | No hicieron la prueba de humo; la imagen nunca se ejecutó |
| No distinguen qué imagen es cuál | Etiquetaron todo como `latest` |
| El puerto de prueba choca | Algo ya lo ocupa; usen un puerto distinto en la etapa de prueba |
| Autenticación rechazada | Están usando la contraseña de la cuenta en lugar de un token |

---

## 7. Entregables

**Un documento en Word** con todo lo siguiente, más los archivos.

### 7.1 Archivos

- El archivo de Compose o el Dockerfile con el que levantaron Jenkins.
- El `Dockerfile` de la aplicación.
- El `Jenkinsfile`, comentado etapa por etapa.
- El código de la aplicación.

### 7.2 Comandos

Una sección con **todos los comandos que ejecutaron**, en orden, con una línea explicando qué hace cada uno. Desde la creación del entorno hasta la verificación final.

No peguen el historial completo de la terminal. Curen la lista: solo los comandos que forman parte de la solución.

### 7.3 Capturas de pantalla

Numeradas y con pie explicativo.

| # | Captura |
|---|---|
| 1 | Jenkins corriendo en Docker, visto desde la terminal |
| 2 | Pantalla de desbloqueo o de inicio de sesión de Jenkins |
| 3 | La configuración del trabajo: tipo Pipeline, leyendo el `Jenkinsfile` desde el repositorio |
| 4 | Las credenciales configuradas, **sin mostrar el valor del secreto** |
| 5 | **Un build fallido**, con el error visible en el log |
| 6 | El mismo build ya corregido y en verde |
| 7 | La vista de etapas del pipeline, todas completadas |
| 8 | El log de consola mostrando la construcción de la imagen |
| 9 | El log de consola mostrando la prueba de humo exitosa |
| 10 | Terminal del host listando las imágenes, con la suya y su etiqueta |
| 11 | Terminal ejecutando la imagen con `docker run` |
| 12 | Navegador o terminal mostrando el "hola mundo" con el identificador de su equipo |

La captura 5 es obligatoria. Un pipeline que nunca falló no demuestra que entiendan el ciclo de corrección.

### 7.4 Explicación escrita

Una página respondiendo:

- ¿Qué opción eligieron para darle acceso a Docker a Jenkins y por qué? ¿Qué riesgo de seguridad implica?
- ¿Cómo resolvieron que Jenkins alcanzara el repositorio? ¿Por qué `localhost` no servía?
- ¿Por qué etiquetar la imagen con el número de build o el SHA del commit, y no solo con `latest`?
- ¿Qué pasaría si quitan la etapa de prueba de humo?

### 7.5 Declaración de uso de inteligencia artificial

**Obligatoria, incluso si la respuesta es que no la usaron.**

| Dónde la usé | Herramienta | Qué le pedí | Qué corregí | Por qué tenía sentido usarla ahí |
|---|---|---|---|---|
| | | | | |

Si no la usaron, escríbanlo explícitamente.

> En la revisión se les puede preguntar por **cualquier línea** de su `Jenkinsfile` o de su `Dockerfile`. Haberla generado con IA no resta puntos; no poder explicarla, sí.

---

## 8. Rúbrica

| Criterio | Peso |
|---|---|
| Jenkins levantado en Docker con persistencia | 15 % |
| Acceso a Docker resuelto y justificado | 20 % |
| `Jenkinsfile` versionado en el repositorio, con las cinco etapas | 25 % |
| **La imagen generada funciona con `docker run` fuera de Jenkins** | 20 % |
| Comandos documentados y capturas completas | 10 % |
| Explicación escrita y declaración de IA | 10 % |

---

## 9. Criterio de aceptación

La práctica se da por cumplida cuando se puede seguir esta historia en las capturas:

**Jenkins corre en un contenedor, lee su pipeline desde el repositorio, construye una imagen sin que nadie se lo pida dos veces, la prueba antes de darla por buena, y esa imagen ejecutada a mano en otra terminal responde con el nombre de su equipo.**

Si la imagen no corre fuera de Jenkins, la práctica está incompleta aunque el pipeline esté en verde.

---

## 10. Extensión opcional

Si terminan antes, cualquiera de estas suma puntos:

| Extensión | Qué agrega |
|---|---|
| Disparo por webhook | Que el pipeline arranque solo al hacer push, sin oprimir "construir" |
| Publicar la imagen | Subirla al registro de Gitea, de GitHub o de GitLab |
| Análisis del Dockerfile | Agregar una etapa que revise malas prácticas en el `Dockerfile` |
| Escaneo de vulnerabilidades | Una etapa que analice la imagen y falle si encuentra problemas críticos |
| Notificación | Que el resultado del pipeline llegue a un canal de chat |

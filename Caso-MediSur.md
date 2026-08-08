# Caso de estudio: MediSur, S.A. de C.V.

**Fundamentos de Cloud Computing — actividad integradora**

Cubre los bloques 01 Fundamentos · 02 Infraestructura y bloques de construcción · 03 Proveedores, seguridad y arquitectura · 04 Adopción, costos y futuro.

> **Nota sobre el cuarto bloque.** El caso incluye deliberadamente el bloque 04. Sin él, el alumno describe una arquitectura pero nunca decide *cómo llegar a ella* ni *cuánto cuesta*, que es justo donde se cae la mayoría de los proyectos reales. Si tu sesión es corta, puedes trabajar las preguntas 1 a 5 y dejar las últimas dos como tarea.

---

## 1. La empresa

**MediSur** es una cadena regional de farmacias con laboratorio clínico. Tiene **140 sucursales** en Nuevo León, Coahuila y Tamaulipas, 1,900 empleados y factura alrededor de 2,400 millones de pesos al año.

Tres líneas de negocio:

| Línea | Peso en ventas | Crecimiento anual |
|---|---|---|
| Mostrador en sucursal | 79 % | 4 % |
| Laboratorio clínico (toma de muestra y resultados en línea) | 13 % | 11 % |
| Tienda en línea y app móvil | 8 % | 40 % |

La demanda es fuertemente estacional: entre **noviembre y febrero** (temporada de influenza, más El Buen Fin y Navidad) el tráfico del sitio y las transacciones del punto de venta llegan a **3.2 veces** el promedio del resto del año.

---

## 2. Situación actual de la tecnología

Toda la infraestructura vive en un **cuarto de servidores en el corporativo de Monterrey**, adaptado a partir de una bodega.

**Hardware y almacenamiento**

- 18 servidores físicos, la mitad con 6 años de antigüedad.
- Uso promedio de CPU: **12 %**. Pico histórico en diciembre: **78 %**.
- 40 TB de almacenamiento en una SAN. De esos, **31 TB son estudios de laboratorio con más de dos años**, que por ley deben conservarse pero casi nadie consulta.
- Respaldos en cinta, una vez al día a las 23:00 horas. Las cintas se guardan **en un gabinete del mismo cuarto de servidores**.

**Aplicaciones**

| Aplicación | Tipo | Notas |
|---|---|---|
| ERP comercial (inventario, compras, finanzas) | Comprada, corre sobre Windows Server + SQL Server | El fabricante solo la soporta sobre máquinas virtuales, no en contenedores |
| Portal de tienda en línea | Desarrollo propio, PHP monolítico | 11 años de antigüedad, sin pruebas automatizadas |
| Sistema de resultados de laboratorio | Desarrollo propio, .NET | Contiene resultados clínicos de pacientes |
| Punto de venta en sucursal | Cliente instalado en cada caja | Debe seguir cobrando aunque se caiga el internet de la sucursal |
| Nómina y recursos humanos | Servicio contratado en línea, se paga por empleado al mes | Nadie en TI lo administra |
| Correo y ofimática | Microsoft 365 | Contratado hace tres años |

**Equipo de TI:** 6 personas. Ninguna tiene experiencia previa en nube pública. Dos administran el ERP a tiempo completo.

**Conectividad:** cada sucursal tiene un enlace de internet comercial. En 22 sucursales rurales el enlace es inestable. El punto de venta debe responder en menos de 300 ms para no hacer fila.

---

## 3. El detonante

El **14 de septiembre** una falla eléctrica en el corporativo dejó sin servicio el cuarto de servidores durante **9 horas**. El respaldo de emergencia no arrancó porque las baterías no se habían probado en año y medio.

Consecuencias:

- Las 140 sucursales operaron en papel. Pérdida estimada en ventas: **2.1 millones de pesos**.
- La tienda en línea estuvo caída todo el día.
- Al restaurar, se recuperó el respaldo de las 23:00 del día anterior: se **perdieron 14 horas de operaciones**, incluidos 380 resultados de laboratorio que hubo que volver a procesar.
- Dos clientes presentaron quejas formales por el manejo de sus datos clínicos.

Tres semanas después, durante la revisión del incidente, un consultor externo encontró que un desarrollador había subido a un repositorio público de GitHub un archivo de configuración con **las credenciales del servidor de base de datos**. Llevaban ahí siete meses.

---

## 4. Lo que pide la dirección

El director general convocó al área de TI y planteó cuatro cosas:

1. **"Esto no puede volver a pasar."** Quiere un objetivo formal de disponibilidad y un plan de recuperación que se pruebe, no que se archive.
2. **"Me llegó la cotización de renovación de servidores: 4.8 millones de pesos, más 600 mil al año de soporte. Antes de firmar, quiero saber si la nube es mejor opción."**
3. **"Quiero lanzar la app móvil en marzo y, más adelante, un modelo que prediga la demanda de medicamentos por sucursal."**
4. **"Y quiero saber qué riesgos me estoy comprando. No quiero enterarme en un año de que ya no me puedo salir."**

Un proveedor ya les ofreció **"mover todo tal cual a la nube en ocho semanas"** por un precio cerrado.

**Tu rol:** eres el arquitecto de nube contratado para asesorar a MediSur.

---

## 5. Preguntas para resolver el caso

Siete preguntas. Cada una construye una pieza del entregable final.

**1. Diagnóstico del estado actual.**
Evalúa el cuarto de servidores de MediSur contra las **cinco características esenciales del NIST**: cuáles cumple, cuáles no, y cómo esa ausencia explica tanto el 12 % de uso promedio como el colapso de diciembre. Cierra con los tres problemas de fondo ordenados por riesgo para el negocio.

**2. Qué es cada aplicación y a dónde va.**
Clasifica las seis aplicaciones de la tabla y asigna a cada una un **modelo de servicio destino**: IaaS, PaaS, SaaS, serverless o "no migra". Justifica cada decisión con una razón tomada del caso, no genérica. Dos de las seis ya son nube hoy: identifícalas. Una tiene una restricción explícita que te impide elegir libremente: respétala.

**3. Dónde vive la infraestructura.**
Elige **modelo de despliegue** (pública, privada, híbrida o multicloud), **región** y número de **zonas de disponibilidad**. Los resultados clínicos son datos personales sensibles bajo la legislación mexicana: explica qué condiciones deben cumplirse para que tu elección sea legalmente defendible. Aclara qué escenario de falla cubre tu diseño y cuál no.

**4. Diseña la arquitectura.**
Entrega un **diagrama** con red virtual, subredes públicas y privadas, y la ubicación de cada componente. Decide qué corre en máquina virtual, qué en contenedor y qué en funciones serverless; si la base de datos es gestionada o autoadministrada (con seis personas en TI); y qué tipo de almacenamiento corresponde a cada bloque de datos, incluidos los 31 TB de estudios antiguos y su regla de ciclo de vida. Resuelve explícitamente el punto de venta: debe cobrar sin internet y responder en menos de 300 ms.

**5. Seguridad, identidad y proveedor.**
Aplica el **modelo de responsabilidad compartida** a los dos incidentes del caso —la caída del 14 de septiembre y las credenciales en GitHub— e indica de quién fue la falla en cada uno. Propón **cinco controles de identidad y acceso** para el día uno, cada uno ligado al incidente concreto que habría evitado. Recomienda un proveedor y nombra el criterio que pesó más.

**6. Continuidad: traduce "esto no puede volver a pasar" a números.**
Define **RTO y RPO por aplicación** —no el mismo para todas— y el nivel de disponibilidad objetivo. Asigna a cada aplicación una de las cuatro estrategias de recuperación (copia y restauración, luz piloto, espera templada, activo/activo) y justifícala por costo. Termina con el RPO real que MediSur tenía el 14 de septiembre frente al que creía tener.

**7. Cómo se llega y cuánto cuesta.**
Clasifica cada aplicación según las **siete erres** y señala **por cuál empezarías**, con tres criterios que sustenten esa elección. Arma la comparación económica contra los 4.8 millones de CapEx incluyendo lo que la cotización de hardware no dice. Propón la combinación de **modelos de precio** para el pico de noviembre a febrero y tres **fugas de costo** que aparecerán en los primeros seis meses con su práctica de FinOps correspondiente. Cierra indicando qué debe existir antes de que el modelo predictivo de demanda sea siquiera posible.

---

## 6. Preguntas de discusión

Sin respuesta única. Para debate en clase, 10 a 15 minutos cada una.

**A. Ocho semanas y precio cerrado.**
El proveedor ofrece mover todo tal cual. Es rápido, es barato de decidir y el director quiere resultados. ¿Lo aceptarían? ¿En qué condiciones sí? ¿Qué se está comprando además del traslado, y quién pagará esa cuenta y cuándo?

**B. ¿Los datos clínicos pueden vivir en nube pública?**
Un miembro del consejo sostiene que los resultados de laboratorio "por seguridad" deben quedarse en un servidor propio. ¿Tiene razón? Separen lo que es requisito legal de lo que es percepción, y discutan qué significa realmente "soberanía de datos".

**C. Ya pagamos Microsoft 365, entonces Azure.**
¿Es un buen argumento o es pereza disfrazada de estrategia? Construyan el caso a favor y el caso en contra. ¿Cambiaría la respuesta si el equipo de TI fueran veinte personas en lugar de seis?

**D. ¿De quién fue la culpa?**
La falla eléctrica y las credenciales en GitHub ocurrieron en un centro de datos propio. ¿Habría evitado la nube alguno de los dos incidentes? ¿Qué parte de este caso es un problema de tecnología y qué parte es de procesos y de cultura?

---

## 7. Entregable

Documento de 4 a 6 páginas, o presentación de 10 a 12 diapositivas:

1. **Diagnóstico** en una página: problemas de fondo ordenados por riesgo *(pregunta 1)*.
2. **Tabla de decisión por aplicación**: modelo de servicio, tipo de cómputo, estrategia de las siete erres, RTO y RPO *(preguntas 2, 6 y 7)*.
3. **Diagrama de arquitectura destino**: región, zonas, red virtual, subredes y servicios por capa *(preguntas 3 y 4)*.
4. **Plan de seguridad**: responsabilidad compartida aplicada y controles de identidad *(pregunta 5)*.
5. **Hoja de costos y ruta de migración por fases**, con la primera carga de trabajo señalada *(pregunta 7)*.
6. **Registro de riesgos**: cinco riesgos con su mitigación *(preguntas de discusión)*.

---

## 8. Rúbrica sugerida

| Criterio | Peso | Qué se busca |
|---|---|---|
| Uso correcto del vocabulario técnico | 15 % | Los términos se usan bien, no como adorno |
| Justificación de decisiones | 25 % | Cada elección tiene una razón ligada al caso, no una razón genérica |
| Diseño de disponibilidad y recuperación | 20 % | RTO y RPO diferenciados y coherentes con el costo |
| Seguridad e identidad | 15 % | Responsabilidad compartida bien aplicada, controles concretos |
| Realismo económico y de adopción | 15 % | Reconoce restricciones de presupuesto, tiempo y equipo |
| Claridad del entregable | 10 % | Diagrama legible, tablas ordenadas, sin relleno |

---

## 9. Guía de discusión para el instructor

*No repartir junto con el caso.*

### Preguntas de resolución

**1. Diagnóstico.** Falla el autoservicio (todo pasa por dos personas), la elasticidad (capacidad fija) y el servicio medido (nadie sabe el costo por aplicación). Cumple parcialmente el acceso por red; la agrupación de recursos existe solo si hay virtualización. La falta de elasticidad es exactamente lo que produce 12 % de uso promedio y 78 % en diciembre: se compró para el pico y se paga todo el año. Los tres problemas de fondo esperados: punto único de falla, ausencia de plan de recuperación probado, y gobierno de identidades inexistente.

**2. Aplicaciones.** El hallazgo clave es que **Microsoft 365 y el sistema de nómina ya son SaaS**: MediSur "ya está en la nube" sin haberlo decidido, así que la discusión no es *si* migrar sino *qué* y *cómo*. ERP: máquina virtual en IaaS, porque el fabricante no soporta contenedores —es la restricción explícita—. Portal de tienda en línea: candidato natural a PaaS o contenedores, pero es un monolito de 11 años sin pruebas, así que lo realista es rehospedar primero y replataformar después. Resultados de laboratorio: PaaS con base de datos gestionada. Punto de venta: no migra, es cliente local.

**3. Despliegue y región.** La respuesta esperada es **nube pública con controles**, no nube privada por reflejo. Condiciones: región con residencia de datos aceptable, cifrado en reposo y en tránsito, control de accesos auditable, certificaciones del proveedor y aviso de privacidad correcto. Sobre zonas: dos zonas de disponibilidad resuelven exactamente lo que pasó el 14 de septiembre —la falla de un centro de datos—, pero no un desastre regional. Multi-región sería la respuesta a eso, y es prematura: MediSur ni siquiera tiene multi-zona.

**4. Arquitectura.** Los 31 TB de estudios antiguos van a almacenamiento de objetos con ciclo de vida hacia nivel frío y luego archivo; el ahorro es de un orden de magnitud frente a discos de bloque. Bases de datos y discos de VM, a bloque. Serverless encaja claramente en notificaciones de resultados y procesamiento de reportes: intermitente y por evento. Base de datos gestionada, sin discusión, con seis personas en TI. El punto de venta suele generar el mejor debate: **no todo puede vivir en la nube**; necesita operación local con sincronización posterior, y es la puerta natural al cómputo en el borde.

**5. Seguridad.** En ambos incidentes la falla fue del cliente, y migrar a la nube no habría evitado ninguno: solo cambia quién opera el hardware. Es el corazón del modelo de responsabilidad compartida. Controles esperados: autenticación multifactor obligatoria, prohibición de la cuenta raíz para trabajo diario, credenciales temporales por rol en lugar de llaves estáticas, gestor de secretos, y separación de entornos en cuentas distintas. Sobre el proveedor: la afinidad con Microsoft es un argumento fuerte con este equipo, pero el buen alumno argumenta ambos lados en lugar de casarse con una marca.

**6. Continuidad.** Punto de venta y ERP: RTO de minutos, porque la tienda física para. Portal de tienda en línea: tolera más. Resultados de laboratorio: RPO cercano a cero, porque un resultado perdido es un paciente que vuelve a pincharse. La lección es que los objetivos se diferencian por impacto de negocio. El RPO real era de hasta 24 horas y el equipo creía tener uno mucho menor; falló el proceso, no la tecnología: respaldos sin prueba de restauración, cintas en el mismo edificio, baterías sin verificar.

**7. Adopción y costos.** Rehospedar todo es rápido pero traslada la ineficiencia con factura mensual. Retirar: seguramente hay servidores heredados sin uso. Recomprar: ya ocurrió con nómina. Replataformar: base de datos a servicio gestionado. Refactorizar el portal, pero después de migrar, no durante. Empezar por el portal o por un entorno de pruebas —bajo riesgo, valor visible, aprendizaje para el equipo—; empezar por el ERP es el error clásico. A la comparación económica le faltan energía y climatización, espacio, licencias, horas del equipo dedicadas a mantener hardware, el costo de la caída (2.1 millones en un día), el capital inmovilizado y el riesgo de sobredimensionar. Sobre el modelo predictivo: antes hacen falta datos de venta por sucursal consolidados y confiables en un almacén analítico separado del transaccional. La inteligencia artificial es la última capa, no la primera.

### Preguntas de discusión

**A.** Lo que se compra además del traslado es deuda técnica y una factura mensual que sustituye a un activo depreciable sin haber corregido nada. Puede ser aceptable como puente si hay fecha de salida y presupuesto comprometido para replataformar. La trampa que hay que sacar a la superficie: el precio cerrado cubre la migración, no la operación.

**B.** Separar requisito legal de percepción es el objetivo. La legislación exige controles y trazabilidad, no un servidor propio. Si alguien defiende la nube privada, pregunta quién probará las baterías esta vez. Buen momento para introducir soberanía y regiones soberanas sin caer en el mito.

**C.** Con seis personas, reducir la curva de aprendizaje tiene valor económico real y el argumento es legítimo. Con veinte personas y capacidad de evaluar, el criterio se desplaza hacia servicios específicos, cumplimiento y precio negociado. El punto pedagógico: el mejor proveedor depende del contexto, no del ranking.

**D.** Es la pregunta de cierre. Ninguno de los dos incidentes es un problema de tecnología: uno es mantenimiento no ejecutado y otro es ausencia de gestión de secretos. La nube habría reducido el impacto del primero —multi-zona—, pero no lo habría evitado como decisión, y no toca el segundo en absoluto. Sirve para desmontar la idea de que migrar arregla la operación.

---

### Variantes rápidas

- **Sesión de 90 minutos:** preguntas 1 a 5, más la discusión D. Entregable: diagrama y tabla de decisión.
- **Trabajo por equipos:** dos preguntas por equipo y cierre con sesión de integración donde cada uno defienda su parte.
- **Versión por proveedor:** repite el ejercicio pidiendo la solución en AWS, Azure y Google Cloud, y compara los nombres de servicio contra la tabla de equivalencias de la presentación.


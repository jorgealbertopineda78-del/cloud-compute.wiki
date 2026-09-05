# Caso de estudio 2: El costo del éxito

**MediSur, S.A. de C.V. — dieciocho meses después**

Gestión y gobierno de TI en la nube · Actividad de investigación y consultoría

---

> **Continuidad con el caso 1.** En el primer caso decidiste *si* MediSur debía migrar y *cómo* diseñar la arquitectura destino. Aquello era un problema de ingeniería. Este segundo caso ocurre después: la migración salió bien, la tecnología funciona y el problema ahora es de otra naturaleza. Nadie está administrando lo que se construyó.
>
> No necesitas haber resuelto el caso 1 para trabajar este, pero si lo hiciste, revisa tus recomendaciones de entonces: parte de lo que ocurrió aquí estaba en tu registro de riesgos.

---

## 1. Qué pasó desde entonces

MediSur completó su migración hace catorce meses. Los resultados fueron buenos y la dirección los celebró:

- El Portal de Resultados de Laboratorio corre en dos zonas de disponibilidad. No ha vuelto a haber una caída total.
- La base de datos es gestionada, con RPO de cinco minutos.
- La app móvil salió a tiempo y ya representa el 14 % de las ventas.
- El cuarto de servidores del corporativo se desmanteló.

El director general considera el proyecto un éxito y así lo reportó al consejo.

**El área de TI no piensa lo mismo.** Y hace tres semanas llegaron dos documentos que cambiaron la conversación: la factura de agosto y el informe preliminar del auditor externo.

---

## 2. Situación actual

**El equipo.** Pasó de 6 a 11 personas. Dos tienen certificación de nivel asociado. No existe un área formal de arquitectura ni de gobierno de nube; las decisiones las toma quien esté disponible.

**Las cuentas.** El diseño original contemplaba tres suscripciones: producción, desarrollo y datos. Hoy hay catorce. Nadie recuerda quién creó cuatro de ellas, y dos tienen recursos corriendo sin responsable identificado.

**El gasto.**

| Periodo | Facturación mensual | Transacciones procesadas |
|---|---|---|
| Mes 1 después de migrar | 310,000 MXN | Referencia (100 %) |
| Mes 14 (agosto) | 868,000 MXN | 140 % |

El gasto creció 180 % mientras la carga real creció 40 %. El 62 % de los recursos no tiene etiquetas, así que no se puede repartir el costo por área ni identificar qué se puede apagar. Nadie ha revisado la factura línea por línea desde febrero.

**La CMDB.** Se construyó durante el proyecto de migración y se alimentó a mano. Se dejó de actualizar en el cuarto mes. Hoy contiene 89 elementos de configuración; un inventario automático del proveedor detecta 412 recursos activos.

**Los cambios.** En los últimos doce meses se registraron 340 solicitudes de cambio. El 41 % se clasificó como *emergencia*, lo que permite saltarse la revisión del comité. El calendario de cambios existe pero nadie lo consulta.

**Los incidentes.** Se abrieron 1,240 tickets. El tiempo medio de resolución subió de 3.2 a 5.8 horas. Seis incidentes distintos tuvieron la misma causa raíz —agotamiento de espacio por registros no rotados— y en ninguno se abrió un registro de problema.

**La disponibilidad.** TI comprometió 99.9 % con el área de laboratorio. La disponibilidad medida del último trimestre fue de 99.2 %. Nadie calculó nunca la disponibilidad compuesta de la cadena de servicios antes de comprometer esa cifra.

**El monitoreo.** Conviven tres herramientas: la nativa del proveedor, una plataforma contratada por el equipo de desarrollo y un conjunto de scripts que mantiene una sola persona. Se generan alrededor de 400 alertas diarias; el equipo actúa sobre unas doce. El resto se silenció.

**Los accesos.** Hay 47 identidades con permisos de administrador sobre producción, para un equipo de 11 personas. Incluye cuentas de dos personas que ya no trabajan en MediSur.

**Fuera del radar.** El área de marketing contrató por su cuenta una plataforma de encuestas de satisfacción. Para segmentar a los encuestados, subió un archivo con nombres, teléfonos y tipo de estudio realizado de 40,000 pacientes. TI se enteró cuando el auditor lo encontró.

---

## 3. Los tres detonantes

**Uno.** El director de finanzas frenó el presupuesto de TI del próximo trimestre hasta que alguien le explique por qué la factura casi se triplicó sin que la operación creciera en la misma proporción.

**Dos.** El informe preliminar del auditor externo levanta tres hallazgos: ausencia de revisiones periódicas de acceso, inventario de activos incompleto, y tratamiento de datos personales en una plataforma no evaluada.

**Tres.** La jefa del laboratorio clínico escaló formalmente que el compromiso de disponibilidad no se cumple y pide que se revise o se retire del acuerdo de servicio.

En la última reunión, el director general lo resumió así:

> *"Migramos bien y ahora estamos peor administrados que cuando teníamos los servidores aquí abajo. Antes por lo menos sabía dónde estaba todo."*

**Tu rol:** consultor en gestión y gobierno de TI en la nube. Tienes tres semanas para entregar un diagnóstico con recomendaciones al comité directivo.

---

## 4. Investigación obligatoria

Este caso no se resuelve solo con lo visto en clase. Antes de responder, investiga los siguientes marcos y prácticas, y **cita tus fuentes** en el entregable.

| Tema | Qué debes averiguar |
|---|---|
| **ITIL 4** | Qué son las prácticas de gestión de cambios, incidentes, problemas, activos y configuración. Diferencia entre incidente y problema. |
| **Marco de adopción de nube** | Cloud Adoption Framework de Microsoft o AWS: qué etapas propone y qué es una *landing zone*. |
| **Centro de excelencia de nube (CCoE)** | Qué es, quién lo integra y qué problemas resuelve en organizaciones como MediSur. |
| **FinOps Framework** | Las tres fases (informar, optimizar, operar) y qué prácticas incluye cada una. |
| **SLI, SLO y presupuesto de error** | Cómo la práctica de ingeniería de confiabilidad define objetivos de servicio, y en qué se diferencia de un SLA contractual. |
| **Disponibilidad compuesta** | Cómo se calcula la disponibilidad de una cadena de servicios dependientes. |
| **Políticas como código** | Cómo se imponen reglas automáticas (regiones permitidas, etiquetas obligatorias, cifrado forzado) sin depender de la disciplina del equipo. |
| **Shadow IT** | Por qué aparece, qué riesgos introduce y cómo se gestiona sin bloquear al negocio. |
| **ISO/IEC 27001 y CIS Benchmarks** | Qué exigen respecto a inventario de activos y revisión de accesos. |

Se valorará que identifiques **dónde los marcos se contradicen o se solapan** y que tomes postura, en lugar de recomendarlos todos.

---

## 5. Preguntas para resolver el caso

**1. Diagnóstico: ¿qué falló realmente?**
La tecnología funciona y aun así la organización está peor administrada. Clasifica los síntomas de la sección 2 en categorías de gobierno (por ejemplo: gestión financiera, gestión de configuración, gestión de cambios, gestión de accesos, gestión de servicio). Identifica las **tres causas raíz** de las que se desprenden los demás síntomas, y distingue explícitamente qué es un problema de proceso, qué de herramienta y qué de cultura.

**2. La factura: de la sorpresa al control.**
El gasto creció 180 % con 40 % más carga. Propón un método para averiguar a dónde se fue el dinero cuando el 62 % de los recursos no tiene etiquetas. Diseña el modelo de etiquetado obligatorio (qué claves, qué valores permitidos, cómo se impone) y la práctica de FinOps que evita la reincidencia. Estima qué porcentaje del gasto es razonable recuperar y en qué plazo, con el razonamiento que sustente la cifra.

**3. Recuperar el inventario.**
La CMDB tiene 89 elementos y existen 412 recursos. Propón cómo reconstruirla y, sobre todo, cómo mantenerla actualizada sin depender de que alguien la llene a mano. Define qué elementos **no** deben incluirse y por qué una CMDB incompleta pero confiable es mejor que una completa y obsoleta. Explica cómo se vincula con la gestión de cambios e incidentes para que deje de ser un documento muerto.

**4. El 41 % de cambios de emergencia.**
Ese número no describe una organización con muchas emergencias, sino un proceso que la gente está evitando. Diagnostica por qué ocurre y rediseña el proceso: tipos de cambio, quién aprueba qué, qué se puede preaprobar como cambio estándar y qué debe pasar por comité. Propón dos indicadores para saber si la corrección funcionó.

**5. Del SLA incumplido al objetivo medible.**
Calcula por qué comprometer 99.9 % era inviable desde el diseño, usando disponibilidad compuesta sobre la cadena del Portal de Resultados. Después propón el esquema completo: qué se mide (SLI), qué objetivo interno se fija (SLO), qué se compromete contractualmente (SLA) y cómo se usa el presupuesto de error para decidir cuándo se puede innovar y cuándo hay que estabilizar.

**6. Ruido de alertas y ceguera operativa.**
Con 400 alertas diarias y 12 atendidas, el monitoreo no está funcionando. Propón cómo consolidar las tres herramientas, qué criterio usar para decidir qué merece alerta y qué solo tablero, y cómo conectar las alertas con la gestión de incidentes y de problemas para que seis incidentes con la misma causa no vuelvan a ocurrir.

**7. Accesos, auditoría y datos fuera del perímetro.**
Atiende los tres hallazgos del auditor. Para los 47 administradores, propón un esquema de acceso con privilegio mínimo y revisión periódica que sea sostenible con 11 personas. Para el caso de marketing, propón una respuesta que resuelva el riesgo sin limitarse a prohibir: qué debió existir para que esa contratación pasara por un cauce correcto.

**8. El plan.**
Convierte todo lo anterior en una **hoja de ruta de doce meses** con tres horizontes: qué se hace en los primeros 30 días, qué en el trimestre y qué en el año. Prioriza por relación entre esfuerzo e impacto, no por orden temático. Incluye qué estructura organizativa recomiendas (¿centro de excelencia?, ¿quién lo integra?, ¿a quién reporta?) y qué necesita el equipo en formación y en personas.

---

## 6. Preguntas de discusión

**A. ¿Fue realmente un éxito la migración?**
El director la reporta al consejo como un éxito. El área de TI está desbordada, la factura se triplicó y el auditor levantó tres hallazgos. ¿Quién tiene razón? ¿Con qué indicadores se debería haber medido el éxito de un proyecto así desde el principio, y quién debió definirlos?

**B. Gobernar sin frenar.**
Cada control que propongan —aprobaciones, etiquetas obligatorias, revisiones de acceso— añade fricción. La nube se vendió internamente como agilidad. ¿Dónde está el punto de equilibrio? Discutan un caso concreto: ¿debería un desarrollador poder crear una máquina virtual en producción sin pedir permiso a nadie?

**C. El archivo de marketing.**
Marketing subió datos de 40,000 pacientes a una plataforma no evaluada. ¿Es una falta de marketing, una falla de TI o un problema de diseño organizacional? ¿Qué habría pasado si TI simplemente hubiera dicho que no cuando se lo pidieron? Distingan la responsabilidad legal de la responsabilidad práctica.

**D. Marcos: ¿herramienta o burocracia?**
Han investigado ITIL, FinOps, marcos de adopción, ISO. Una organización de 11 personas en TI no puede implementarlos todos. ¿Se adopta un marco completo o se toman piezas sueltas? ¿Qué se pierde al hacer lo segundo? Defiendan una postura y anticipen la objeción contraria.

---

## 7. Entregable

**Informe de consultoría** de 8 a 12 páginas, o presentación de 15 a 20 diapositivas, dirigido al comité directivo de MediSur. No al área de TI: el lenguaje y la estructura deben funcionar para un director de finanzas.

1. **Resumen ejecutivo** de una página: el diagnóstico en tres frases, las tres recomendaciones prioritarias y el orden de magnitud del beneficio esperado.
2. **Diagnóstico por dominio de gobierno**, con las causas raíz identificadas *(pregunta 1)*.
3. **Plan financiero**: modelo de etiquetado, método de recuperación de gasto y práctica de FinOps *(pregunta 2)*.
4. **Modelo de gestión de configuración y de cambios**, con el flujo propuesto *(preguntas 3 y 4)*.
5. **Esquema de niveles de servicio**: cálculo de disponibilidad compuesta, SLI, SLO y SLA propuestos *(pregunta 5)*.
6. **Modelo operativo**: observabilidad, gestión de incidentes y problemas *(pregunta 6)*.
7. **Plan de seguridad y cumplimiento**, con respuesta a los tres hallazgos del auditor *(pregunta 7)*.
8. **Hoja de ruta de doce meses** con horizontes de 30 días, 90 días y un año, y la estructura organizativa recomendada *(pregunta 8)*.
9. **Bibliografía**: fuentes consultadas en la investigación, con referencia verificable.

---

## 8. Rúbrica de evaluación

| Criterio | Peso | Qué se evalúa |
|---|---|---|
| Calidad de la investigación | 20 % | Fuentes reales y verificables, correctamente entendidas y citadas. Se penaliza describir un marco sin haberlo consultado. |
| Diagnóstico y causas raíz | 20 % | Distingue síntoma de causa. No se queda en la lista de problemas evidentes. |
| Aplicabilidad de las recomendaciones | 25 % | Las propuestas caben en una organización de 11 personas con presupuesto congelado. Se penaliza el marco copiado sin adaptar. |
| Rigor cuantitativo | 15 % | El cálculo de disponibilidad compuesta es correcto y las estimaciones de ahorro están sustentadas. |
| Hoja de ruta y priorización | 10 % | El orden responde a esfuerzo e impacto, no a comodidad temática. |
| Comunicación al comité directivo | 10 % | El resumen ejecutivo se entiende sin ser de TI. Sin jerga innecesaria. |

**El criterio de mayor peso es la aplicabilidad.** Un informe que recomiende implantar ITIL completo, contratar un centro de excelencia de ocho personas y migrar a otra plataforma es técnicamente defendible y prácticamente inútil para MediSur.

---

## 9. Condiciones de entrega

- Trabajo en equipos de tres a cuatro personas.
- 2 semana de plazo. Se sugiere una entrega intermedia al final de la primera semana con el diagnóstico y la bibliografía preliminar.
- Presentación de 10 minutos max ante el grupo, seguida de 2 minutos de preguntas en el rol de comité directivo.
- Las fuentes deben ser verificables. La documentación oficial de los proveedores y de las organizaciones que publican los marcos cuenta como fuente primaria; los blogs y resúmenes de terceros, solo como complemento.

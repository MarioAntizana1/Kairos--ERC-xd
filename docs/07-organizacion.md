# 07 · Organización, roles y gestión del proyecto

[Índice](README.md) · Propuesta interna para la candidatura presencial al **European Rover Challenge 2027**. Complementa el [plan de trabajo](05-plan.md) y la [matriz de requisitos](03-requisitos.md). El [organigrama](08-organigrama.md) distingue la vista de equipos de la vista de roles y sus relevos.

**Estado:** borrador para discusión · **Fecha:** 2026-12-21 · **Ámbito:** equipo Kairos (rover principal, dron, ciencia y operaciones) · **Fase:** planificación e investigación.

Este documento no introduce requisitos técnicos nuevos: las cifras del ERC se heredan de [04-final.md](04-final.md) y [03-requisitos.md](03-requisitos.md). Las propuestas internas se marcan como tales.

> **Referencia 2026, no reglamento 2027.** Las puntuaciones, masas y requisitos citados provienen de la guía interna basada en el ERC 2026. Las bases de 2027 aún no están publicadas; hay que verificarlas antes de comprometer compras o fechas.
>
> **Fase documental.** Este documento no declara pruebas, calibraciones ni cumplimiento. Todo lo que dependa de ejecución queda en estado `Pendiente` hasta que se abra la fase correspondiente.

> **Supuestos de este documento**
>
> - La candidatura es presencial (*on-site*) y la competición incluye rover y dron.
> - El equipo todavía no ha fijado tamaño, presupuesto ni sede de pruebas.
> - La contingencia del 10–20 %, el equipo mínimo y el umbral de compras son propuestas internas, no reglas del ERC.
> - El alcance del dron y el protocolo científico están pendientes de decisión (ver §7).

## 1. Punto de partida

La lista actual de subsistemas —chasis, brazo, suspensión, tren motriz, cámaras/navegación, módulo de extracción, análisis de muestras y alimentación— es una buena descomposición **del vehículo**. Para construirlo y competir faltan dos capas:

1. **Ingeniería de sistema:** requisitos, interfaces, presupuestos de masa, energía y datos, configuración y pruebas. Es lo que hace que los módulos funcionen juntos.
2. **Gestión:** alcance, costes, cronograma, compras, trámites, personas, riesgos y comunicación. Es lo que hace que el proyecto llegue a la competición.

El ERC no evalúa solo el hardware. En la referencia 2026, la final repartía 3000 puntos y el informe final pedía árbol de producto, desglose del trabajo y estructura de responsables. **La organización también puntúa.**

### 1.1 Prioridades que impone el ERC (referencia 2026)

| Bloque | Máximo | Qué exige | Área responsable propuesta |
|---|---:|---|---|
| Science | 1000 | Exploración, muestreo superficial y profundo, Astro-Bio e informe | Ciencia + brazo + perforadora + navegación |
| Navigation | 600 | Traverse del rover (300) y Droning (300) | Navegación + dron + RF |
| Maintenance | 300 | Operar el panel humano con el brazo | Brazo + operaciones |
| Probing | 200 | Localizar y recoger tres sondas | Brazo + operaciones |
| Presentation | 300 | Exposición y defensa ante el jurado | Dirección + comunicación |
| Documentación | 400 | Informe preliminar, vídeo y final | Sistemas + documentación |
| Masa y configuración | 200 | Pesaje y cambio de configuraciones | Sistemas + operaciones |
| **Total** | **3000** | | |

> Cifras de [04-final.md](04-final.md), que cita el reglamento y las hojas de puntuación de 2026. No son condiciones de 2027.

**Lectura práctica:** Ciencia y Navegación concentran más de la mitad de la puntuación. Un rover que solo “se mueve” no compite; la ciencia, el dron y la documentación necesitan dueño desde el diseño.

### 1.2 Lo que ya está cubierto y lo que no

| Subsistema actual | Disciplinas incluidas | Hueco principal |
|---|---|---|
| Chasis | Mecánica, electrónica | Estructura, materiales, fabricación y análisis |
| Brazo | Mecánica, electrónica, programación | Integración con mantenimiento, sondas y ciencia |
| Suspensión | Mecánica, electrónica | Ensayos de tracción, estabilidad y masa |
| Tren motriz | Mecánica, electrónica, programación | Presupuesto energético y control de deslizamiento |
| Cámaras / navegación | Mecánica, electrónica, programación | Comunicaciones, GCS y operaciones |
| Perforadora | Mecánica, electrónica, programación | Deep Sampling, contención y masa de muestra |
| Análisis de muestras | Química, mecánica, electrónica, programación | Protocolo científico, geología y Astro-Bio |
| Alimentación | Electrónica, mecánica | Distribución, BMS, protecciones y térmica |

## 2. Funciones que deben cubrir los equipos

Estas funciones se distribuyen entre los diez equipos de la sección 4. No son equipos adicionales.

| Área | Qué incluye | Por qué es crítica |
|---|---|---|
| Ingeniería de sistemas y requisitos | Matriz de 71 requisitos, interfaces, presupuestos de masa/energía/datos, configuración | Sin dueño, los módulos no encajan y no hay evidencia trazable |
| Comunicaciones y RF | Enlace, vídeo, telemetría, antenas, latencia, interferencia, declaración RF | El rover se opera sin visión directa; requisito REQ-DES-010/110 |
| Estación base y operaciones | GCS, consola, roles de campo, turnos, entrenamiento | Es el puesto de competición; no es la cámara embarcada |
| Software de misión y autonomía | Arquitectura ROS 2, Nav2, telemetría, logs, simulación, CI | La programación por subsistema no garantiza la integración |
| Seguridad y failsafes | E-stop físico y remoto, watchdog, límites, baterías, análisis de riesgos | Requisito y causa posible de descalificación |
| Pruebas, verificación y validación | Plan, banco, campo, réplicas, evidencias | El informe final puntúa el plan; sin datos no se declara cumplimiento |
| Potencia y distribución | BMS, protecciones, cableado, conectores, EMI, cambio de batería | La energía es crítica y afecta a todos los módulos |
| Térmico y ambiental | 0–30 °C, lluvia, polvo, baja luz, sellado | REQ-ENV-010 a 040 |
| Ciencia y geología | Exploración, muestreo, Astro-Bio, contención, pesaje, informe | 1000 puntos; no es solo pH |
| Dron completo | Airframe, propulsión, vuelo, piloto, preflight, geocerca, informe | 300 puntos; el subproyecto actual es payload de visión |
| Presentación y comunicación | Guion, datos, ensayos, preguntas y vídeo | 300 puntos; el vídeo de clasificación (100, dentro de documentación) depende de esta área |
| Documentación y configuración | CAD, BOM, versiones, decisiones, inglés | 400 puntos y trazabilidad de todo el proyecto |
| Taller, compras y logística | Fabricación, proveedores, lead time, aduana, viajes | Cuellos de botella típicos de un equipo estudiantil |

### 2.1 Aclaraciones de alcance

- **Ciencia no es solo pH.** El bloque Science incluye Exploration, Surface Sampling, Deep Sampling y Astro-Bio. El protocolo científico define qué instrumentos hacen falta; no se compran sensores antes de fijar la pregunta y el criterio de la rúbrica. Ver [04-final.md](04-final.md).
- **El dron no es solo el payload de visión.** El subproyecto `drone/` actual cubre la visión estéreo y el ToF. La plataforma aérea completa —airframe, propulsión, control de vuelo, pilotaje, preflight y geocerca— necesita dueño propio. En 2026 se exigía montaje por el equipo y un máximo de 5 kg; verificar 2027.
- **Probing no es perforación.** Probing es localizar, agarrar y depositar tres sondas (200 puntos). Deep Sampling es extraer muestra a más de 30 cm y recuperar al menos 100 g. Son mecanismos, pruebas y riesgos distintos.
- **La masa es una restricción de diseño, no un trámite.** La referencia 2026 fijaba 75 kg para el rover y 5 kg para el dron, con pesaje por configuración. Cada cambio de módulo altera la masa y la estabilidad; sistemas debe mantener el presupuesto y la configuración pesada.

### 2.2 Líneas de investigación con dueño

Cada línea debe producir una nota técnica con fuentes, supuestos, alternativas y criterio de aceptación. En esta fase, el producto es documental; las pruebas quedan `Pendiente`.

| Línea | Pregunta guía | Producto esperado |
|---|---|---|
| Estructura y materiales | ¿Qué masa y rigidez resisten el terreno, las cargas del brazo y el transporte? | Nota técnica, análisis y plan de ensayo |
| Locomoción y suspensión | ¿Qué tracción y estabilidad hay en pendientes, arena y roca? | Protocolo de ensayo y criterios |
| Manipulación y perforación | ¿Qué alcance y fuerza se necesitan para panel, sondas y muestra profunda? | Análisis de esfuerzos y réplica de prueba |
| Navegación y autonomía | ¿Qué percepción y localización bastan para cuatro objetivos y retorno? | Arquitectura y plan de simulación |
| Comunicaciones | ¿Qué alcance, latencia e interferencia tolera la operación? | Inventario RF y plan de pruebas |
| Energía | ¿Qué consumo hay por modo y cuánta autonomía queda? | Presupuesto energético y análisis térmico |
| Ciencia | ¿Qué protocolo responde a la rúbrica y qué instrumentos requiere? | Plan científico y calibración |
| Dron | ¿Qué plataforma, visión y seguridad cumplen la tarea? | Diseño, preflight y geocerca |

## 3. Modelo de gestión

### 3.1 Principios

- **Un responsable por entregable.** Cada equipo designa un referente y un suplente. Cuando colaboran varios equipos, acuerdan quién responde por el resultado.
- **Dirección general** reúne al líder del equipo y cinco líderes de área. En las tablas de gestión, «Dirección» identifica al líder del equipo como firmante y «PM» al líder de administración de proyectos. Este último coordina plazos, dependencias, presupuesto y riesgos con el equipo operativo PROJECT MANAGEMENT.
- **Ingeniería coordina el diseño; Sistemas vela por la integración.** El líder de sistemas, abreviado «Sistemas» en las tablas, revisa requisitos, interfaces y configuración con los equipos afectados.
- **Seguridad y calidad con autoridad propia.** Ninguna fecha justifica una operación insegura; la evidencia insuficiente no se aprueba.
- **Sin BOM y cotización no se compra.** Sin evidencia de prueba no se declara cumplimiento.
- **Las decisiones se escriben.** El repositorio es la fuente única de verdad; los cambios de alcance o diseño pasan por el registro de decisiones.

### 3.2 Roles y responsabilidades

**Dirección general (propuesta).** Estos seis cargos forman el equipo directivo; no implican nombramientos. En la matriz de costes, «líder de área» identifica al referente del equipo operativo responsable del entregable.

| Cargo | Responsabilidad principal | Decide | Entregables |
|---|---|---|---|
| Líder del equipo | Representación ante la universidad, el ERC y los patrocinadores | Alcance, recursos y compromisos externos; respeta el veto de seguridad y calidad | Acta de constitución, informes y formularios firmados |
| Líder de ingeniería | Coordinación del diseño de los seis equipos de Ingeniería | Reparto del trabajo técnico y resolución de discrepancias de diseño dentro de las interfaces acordadas | Plan de diseño y acuerdos de revisión técnica |
| Líder de sistemas | Requisitos, arquitectura, interfaces y configuración global | Bloqueo de cambios incompatibles | Matriz de requisitos, acuerdos de interfaz y presupuestos de masa, energía y datos |
| Líder de seguridad y calidad | Prevención de riesgos de taller, laboratorio y campo; criterios de aceptación y revisión de evidencias | Veto de seguridad; rechazo de evidencia insuficiente; solicita revisión independiente si participó en el diseño | Plan de seguridad, listas de comprobación, registro de incidentes, plan de pruebas e informes de revisión |
| Líder de administración de proyectos | Dirección de PROJECT MANAGEMENT: cronograma, presupuesto, riesgos y entregas | Prioridades dentro de la línea base; escala lo que la exceda | Plan, seguimiento presupuestario, registro de riesgos y actas |
| Líder de educación y comunicaciones | Coordinación de STEAM y SOCIAL MEDIA DEPARTMENT | Prioridades de talleres, formación, redes, vídeo y materiales de patrocinio dentro del alcance aprobado | Plan educativo, calendario editorial y guion de vídeo |

#### Relevo y descanso

Se propone una pareja de personas distintas para cada uno de los seis cargos directivos y para el referente de cada uno de los diez equipos. El [diagrama de roles](08-organigrama.md#2-vista-de-roles-por-función) identifica los dieciséis pares. El vice no es un segundo aprobador: durante el relevo es el contacto y responde por las decisiones delegadas.

1. **Antes del descanso:** titular y vice acuerdan inicio y fin del turno. En la ficha anotan entregas pendientes, próximas fechas, riesgos, decisiones que el vice puede tomar y a quién escalar las demás. El vice confirma la recepción y PM comunica al equipo quién queda a cargo. Si nadie puede cubrir el turno, PM reprograma las entregas; no cuenta al titular como disponible.
2. **Durante el turno:** el titular descansa sin reuniones, mensajes ni obligación de aprobar. El vice coordina el trabajo ordinario dentro del alcance acordado. El relevo no autoriza gastos, firmas, compromisos externos ni cambios de línea base. Lo que exceda la delegación pasa a la autoridad competente disponible o queda pendiente; no se interrumpe el descanso para obtener una firma. El vice de Seguridad y Calidad conserva el veto y puede rechazar evidencia insuficiente; nadie revisa en solitario su propio diseño.
3. **Al regreso:** el vice entrega las decisiones tomadas, los bloqueos y la siguiente acción con responsable y fecha. El titular confirma la recepción; PM comunica el cierre del turno. Ambos acuerdan la próxima rotación para que el vice también descanse.

**Funciones de apoyo.** No añaden jefaturas al equipo directivo.

| Función | Responsabilidad principal | Decide | Entregables |
|---|---|---|---|
| Finanzas / tesorería | Presupuesto consolidado, flujo de caja, contingencia y rendición | Recomienda; Dirección autoriza | Presupuesto, informes, recibos y rendición |
| Compras | Cotizaciones, proveedores, órdenes y lead times | Proveedor dentro del presupuesto aprobado; PM valida | BOM maestro, comparativa de cotizaciones, registro de compras |
| RRHH / coordinación | Altas, disponibilidad, suplentes, formación y clima del equipo | Asignaciones junto con el PM | Plantilla, onboarding, plan de suplentes |
| Cumplimiento / trámites | Universidad, ERC, GDPR, RF, seguros, aduana y visados | Verifica y escala; Dirección firma | Calendario de cumplimiento y expedientes |
| Comunicación / patrocinio | Informes, vídeo, redes, dossier de sponsors y difusión | Mensajes junto con Dirección | Plan de comunicación, vídeo, dossier de patrocinio |
| Logística | Transporte, cajas, viajes, seguros y aduana | Coordina; PM aprueba | Plan logístico, lista de empaque, libro de viaje |

### 3.3 Quién determina los costes

El coste no lo fija una sola persona: se construye en cadena y se aprueba con umbrales.

1. **Líder de área:** define el BOM de su subsistema con componente, cantidad, especificación, proveedor, precio unitario, envío, impuestos, lead time y alternativa.
2. **Compras:** pide dos o tres cotizaciones, valida stock y negocia.
3. **Finanzas:** consolida el presupuesto maestro, añade contingencia del 10–20 %, separa CAPEX, consumibles, viajes y envío, y proyecta el flujo de caja.
4. **PM:** prioriza dentro de la línea base y aplica control de cambios.
5. **Dirección:** autoriza el gasto, firma y reporta a universidad y patrocinadores.

**RACI del coste.** R lo hace, A aprueba y responde, C es consultado, I es informado. Una sola A por fila.

| Actividad | R | A | C | I |
|---|---|---|---|---|
| Estimar BOM y alternativas | Líder de área | Líder de área | Sistemas, Compras | PM, Finanzas |
| Cotizar y comparar proveedores | Compras | PM | Líder de área, Finanzas | Dirección |
| Consolidar presupuesto y contingencia | Finanzas | Dirección | PM, Compras | Líderes de área |
| Autorizar compra | Compras | Dirección | Finanzas, Líder de área | PM |
| Aprobar cambio de alcance o desvío | PM | Dirección | Sistemas, Finanzas | Todo el equipo |
| Rendir y reportar a sponsors | Finanzas | Dirección | PM | Patrocinadores |

**Reglas de control:**

- Sin BOM y cotización no se compromete gasto; sin recibo no se rinde.
- Un desvío superior al 10 % o una partida nueva pasa por PM y Dirección.
- El umbral de aprobación del PM está pendiente (D-ORG-05); se propone que las compras menores las apruebe el PM por delegación de Dirección y las mayores, Dirección.
- Las aportaciones en especie no se contabilizan como dinero disponible.

### 3.4 Tiempos, hitos y planificación

- **WBS** por subsistema y por entregable del ERC.
- **Planificación hacia atrás** desde registro, informe preliminar, vídeo, informe final y competición.
- **Ruta crítica:** piezas de fabricación especial, baterías, cámaras, instrumentos científicos y transporte.
- **Cadencia:** reunión semanal de 30 minutos, revisión quincenal de riesgos y presupuesto, informe mensual.
- **Congelación:** contenido cerrado siete días antes de cada entrega; revisión tres días antes; envío con 48 horas de margen cuando el plazo lo permita.

**Puertas internas.** En esta fase las puertas se documentan; la evidencia queda `Pendiente`. G3 y G4 se abren solo cuando el usuario autorice la ejecución.

| Puerta | Pregunta que responde | Evidencia mínima | Responsable |
|---|---|---|---|
| G0 · Equipo y alcance | ¿Quiénes somos, qué competimos y con cuánto? | Elegibilidad, acta, presupuesto inicial | Dirección + PM |
| G1 · Requisitos | ¿Qué exige el ERC y quién responde por cada requisito? | Matriz de 71 requisitos con dueños, arquitectura e interfaces | Sistemas |
| G2 · Diseño | ¿El diseño es fabricable, medible y cabe en masa/energía? | CAD, BOM, análisis, plan de pruebas | Sistemas + líderes |
| G3 · Implementación | ¿Los módulos existen y se integran? | Módulos ensamblados, configuración pesada, build de software | Líderes de área |
| G4 · Verificación | ¿Cumple los criterios con evidencia? | Pruebas completas, evidencias, desviaciones cerradas | Calidad / V&V |
| G5 · Envío | ¿Todo está documentado, empacado y autorizado? | Informe final, RF, logística, seguros | PM + Logística |

### 3.5 Trámites, cumplimiento y seguridad

| Ámbito | Trámite u obligación | Responsable | Nota |
|---|---|---|---|
| Universidad | Afiliación, seguro, acceso a laboratorios, reglas de compra y comité de seguridad | Cumplimiento | Antes del registro y de cualquier compra |
| ERC | Registro, consentimientos/GDPR, formulario RF, informes y carta de invitación | Dirección + Cumplimiento | Verificar calendario 2027 |
| Viaje | Visa Schengen, seguro médico y de responsabilidad, aduana, baterías y cajas | Logística | Verificar nacionalidad, aerolínea y normativa IATA |
| Perú | Permisos de radio para pruebas, vuelo del dron y exportación temporal | Cumplimiento | MTC/DGAC según corresponda; antes de probar o viajar |
| Química | Fichas de seguridad (SDS), ventilación, residuos y manejo de muestras | Seguridad + Ciencia | Antes de los ensayos de laboratorio |
| Datos e imagen | Consentimiento, protección de datos y derechos de imagen | Cumplimiento + Comunicación | Antes del vídeo y de los informes |

> Los trámites son una causa típica de pérdida de puntos o de exclusión. Se planifican con suplente y con margen; no se improvisan en la semana de la entrega.

### 3.6 Riesgos iniciales de organización

| ID | Riesgo | Efecto | Mitigación | Dueño |
|---|---|---|---|---|
| RSK-ORG-01 | Ningún responsable por subsistema | Integración tardía y sin evidencia | Asignar dueños en G1 y seguimiento semanal | PM |
| RSK-ORG-02 | Presupuesto sin BOM | Sobrecoste o compras detenidas | BOM, cotizaciones y contingencia | Finanzas |
| RSK-ORG-03 | Compra tardía o lead time largo | Se pierde el vídeo o la competición | Compra temprana, alternativas y stock local | Compras |
| RSK-ORG-04 | Dependencia de una sola persona | Pérdida de conocimiento y retrasos | Suplente, documentación y entrenamiento cruzado | RRHH |
| RSK-ORG-05 | RF y comunicaciones sin dueño | No se puede operar ni declarar RF | Líder nombrado, inventario y pruebas tempranas | Sistemas |
| RSK-ORG-06 | Alcance del dron sin definir | Se pierden 300 puntos y hay riesgo de masa | Decidir D-ORG-02 y nombrar dueño de plataforma | Dirección |
| RSK-ORG-07 | Plazo de cumplimiento incumplido | Exclusión o penalización | Calendario, 48 h de margen y suplente | Cumplimiento |
| RSK-ORG-08 | Protocolo científico sin definir | Instrumentos equivocados y baja puntuación | Plan científico antes de comprar | Ciencia |
| RSK-ORG-09 | Crecimiento de masa sin control | Penalización y configuraciones inválidas | Presupuesto de masa y pesaje en G2/G3 | Sistemas |

### 3.7 Calidad y control de configuración

- **Una sola fuente de verdad:** el repositorio. CAD, BOM, software, firmware, pesos y decisiones viven ahí.
- **Trazabilidad:** cada uno de los 71 requisitos tiene dueño, estado de diseño, método de verificación y enlace a evidencia en [03-requisitos.md](03-requisitos.md).
- **Revisiones:** G1 para requisitos, G2 para diseño y G4 para readiness de pruebas; revisión externa para el informe y el vídeo.
- **Línea base de configuración:** la configuración que se pesa es la que se prueba y la que se documenta. Cualquier cambio pasa por el registro de decisiones o un ADR.
- **Evidencia:** estados `Pendiente`, `Ejecutada`, `Aprobada`, `Fallida` u `Obsoleta`. Nada se declara probado sin evidencia.
- **Idioma:** documentación interna en español; entregables del ERC en inglés, con revisión de un editor técnico.

## 4. Equipos de Kairos

**Equipo directivo: Dirección general.** Reúne al líder del equipo, al líder de ingeniería, al líder de sistemas, al líder de administración de proyectos, al líder de seguridad y calidad y al líder de educación y comunicaciones. El [organigrama propuesto](08-organigrama.md#2-vista-de-roles-por-función) muestra su relación con los equipos operativos. La estructura y los nombramientos están pendientes de aprobación.

**Diez equipos operativos.** Se conservan sus nombres y especialidades. Los subsistemas son productos compartidos, no equipos independientes. SECURITY AND QUALITY TEAM es el equipo operativo nuevo de esta propuesta.

| Equipo | Responsabilidad propuesta |
|---|---|
| STEAM | Educación: diseñar talleres y apoyar la formación de nuevos integrantes. |
| SOCIAL MEDIA DEPARTMENT | Comunicación pública, redes, vídeo y materiales de patrocinio. |
| ELECTRONIC TEAM | Alimentación, protecciones, electrónica de control y conexión de sensores. |
| MECHANICAL TEAM | Chasis, suspensión, tren motriz, brazo y mecanismos de muestreo. |
| SOFTWARE TEAM | Percepción, autonomía, software de misión y estación de control. |
| RF COMMUNICATIONS | Enlaces de mando, vídeo y telemetría, inventario y declaración RF. |
| BIO SCIENCE | Pregunta científica, protocolo de muestreo, análisis e informe. |
| DRONING TEAM | Propuesta de plataforma aérea, integración de la carga útil y seguridad de vuelo, según D-ORG-02. |
| PROJECT MANAGEMENT | Coordinar a los diez equipos, consolidar el plan y dar seguimiento a costes, riesgos y entregas. |
| SECURITY AND QUALITY TEAM | Prevención de riesgos, seguridad de campo y taller, criterios de aceptación, verificación y evidencias. |

### Organigrama por subsistemas

Las flechas indican qué equipo consolida cada entrega, no una jerarquía de mando.

```mermaid
flowchart LR
    M[MECHANICAL TEAM] --> A[Chasis, brazo y perforadora]
    E[ELECTRONIC TEAM] --> B[Potencia y control embebido]
    S[SOFTWARE TEAM] --> C[Autonomía y estación de tierra]
    R[RF COMMUNICATIONS] --> D[Enlaces de ambos vehículos]
    BIO[BIO SCIENCE] --> F[Plan e informe científico]
    DR[DRONING TEAM] --> G[Plataforma y misión aérea]
    ST[STEAM] --> H[Formación y talleres]
    SM[SOCIAL MEDIA DEPARTMENT] --> I[Vídeo y difusión]
    PM[PROJECT MANAGEMENT] --> J[Plan, presupuesto y expediente]
    SQ[SECURITY AND QUALITY TEAM] --> K[Seguridad, pruebas y evidencias]
```

Por ejemplo, para el muestreo profundo, BIO SCIENCE define la muestra necesaria, MECHANICAL TEAM diseña la perforadora, ELECTRONIC TEAM especifica su alimentación y SOFTWARE TEAM define los comandos. El líder de sistemas revisa las interfaces y el líder de administración de proyectos coordina los plazos. Dirección General resuelve los cambios de alcance.

## 5. Cobertura mínima y combinación de roles

Como propuesta de arranque, 4–6 personas podrían cubrir varias funciones de planificación. Los perfiles siguientes no modifican los diez equipos ni implican plazas cubiertas. El PM debe contrastar la carga con las horas disponibles y evitar contar dos veces a quienes asuman varios roles.

| Perfil mínimo | Puede cubrir | Nota |
|---|---|---|
| Coordinación | Dirección + PM + finanzas | No conviene que la misma persona negocie y apruebe |
| Mecánica | Chasis, suspensión, tren motriz, brazo y perforadora | Con apoyo de fabricación |
| Electrónica | Energía, distribución, seguridad y RF | La RF necesita prueba dedicada |
| Software | Autonomía, GCS, visión y logs | Una arquitectura única, no parches por módulo |
| Ciencia | Protocolo, muestreo e informe | Con química o geología según el protocolo |
| Dron | Plataforma, piloto y preflight | El payload de visión ya tiene subproyecto |
| Transversal | Calidad, seguridad y documentación | Seguridad puede vetar una actividad; Calidad puede rechazar evidencia insuficiente |

Para la final, cada rol de campo necesita suplente: piloto, operador de brazo, ciencia, seguridad y enlace con jueces. Dos observadores deben poder transportar el rover, según la operación de 2026.

## 6. Primeros pasos

| # | Acción | Responsable | Plazo | Salida |
|---|---|---|---|---|
| 1 | Identificar referentes y vices de los diez equipos y proponer titulares y vices para los seis cargos de Dirección general | Dirección y PM | Semana 1 | Acta y fichas de equipo |
| 2 | Decidir el alcance del dron (D-ORG-02) | Dirección | Semana 1 | Decisión registrada |
| 3 | Asignar dueño a los 71 requisitos | Sistemas | Semana 2 | Matriz con responsables |
| 4 | Construir BOM y presupuesto base | Líderes + Compras + Finanzas | Semana 2 | BOM y presupuesto |
| 5 | Nombrar responsable de seguridad y plan de riesgos | Dirección | Semana 2 | Plan de seguridad |
| 6 | Fijar calendario de puertas y entregas | PM | Semana 2 | Calendario |
| 7 | Definir protocolo científico e instrumentos | Ciencia | Semana 3 | Plan científico |
| 8 | Levantar inventario RF y borrador del formulario | RF | Semana 3 | Inventario y borrador |

Estas acciones se coordinan con las cuatro semanas de [05-plan.md](05-plan.md).

## 7. Decisiones pendientes

| ID | Decisión | Impacto | Responsable | Estado |
|---|---|---|---|---|
| D-ORG-01 | Tamaño del equipo y horas semanales disponibles | Roles, suplentes y plazos | Dirección / PM | Pendiente |
| D-ORG-02 | ¿Dron completo en el alcance 2027? | 300 puntos, 5 kg y piloto | Dirección | Pendiente |
| D-ORG-03 | Presupuesto y fuente de financiación | Compras, viaje y contingencia | Dirección / Finanzas | Pendiente |
| D-ORG-04 | Sede y permisos para pruebas de campo | Plan de V&V | Operaciones / Cumplimiento | Pendiente |
| D-ORG-05 | Umbral de aprobación de compras del PM | Agilidad frente a control | Dirección / Finanzas | Pendiente |
| D-ORG-06 | Designar referentes y vices de los diez equipos y proponer titulares y vices para los seis cargos de Dirección general | Responsabilidad e interfaces | Dirección y PM | Pendiente |
| D-ORG-07 | Protocolo científico y análisis (pH, composición, Astro-Bio) | Instrumentos, masa y puntuación | Ciencia | Pendiente |
| D-ORG-08 | ¿Se autoriza compra de hardware? | Lead time y compromiso de gasto | Dirección | Pendiente |

## 8. Referencias internas

- [Registro, elegibilidad y viaje](01-registro.md)
- [Clasificación: RF y vídeo](02-clasificacion.md)
- [Matriz de 71 requisitos](03-requisitos.md)
- [Final: tareas, puntuación y operación](04-final.md)
- [Plan de trabajo y plantillas](05-plan.md)
- [Fuentes y actualización a 2027](06-fuentes.md)
- En el repositorio Kairos: `cotizaciones/bom-consolidado.md`, `rover-principal/docs/00-gobierno/registro-decisiones.md`, `drone/README.md` y `AGENTS.md`.

Las fuentes externas están en [06-fuentes.md](06-fuentes.md); los IDs `F-xx` y la trazabilidad de hardware, en los documentos de cada subproyecto. Este documento no duplica citas.

## Anexo A · Ficha de equipo

Cada uno de los diez equipos completa una ficha y la revisa en cada puerta. Para los entregables compartidos, identifica al responsable y a los colaboradores.

| Campo | Contenido |
|---|---|
| Referente / vicerreferente | Designaciones en el registro privado. |
| Turno de relevo | Inicio, fin, contacto de turno y confirmación de recepción. |
| Autoridad delegada | Decisiones permitidas, límites y contacto para escalar. |
| Traspaso y devolución | Pendientes, riesgos, decisiones tomadas, siguiente acción, responsable y fecha. |
| Alcance | |
| Interfaces | |
| BOM y presupuesto | |
| Hitos | |
| Pruebas y evidencia | |
| Riesgos | |

# 08 · Organigrama de Kairos: Dirección general y nueve equipos operativos

[Índice](README.md) · [Roles, costes y decisiones](07-organizacion.md) · [Plan de trabajo](05-plan.md)

**2026-12-21 · Planificación ERC 2027.** Los nueve nombres proceden de la definición interna de Kairos. El reparto de funciones es una propuesta, no una exigencia del ERC ni una asignación de personas.

<a id="1-organigrama-funcional"></a>

## 1. Vista de equipos

En la estructura propuesta, los nueve equipos operativos dependen directamente de **Dirección General**. Ninguno está por encima de otro.

```mermaid
flowchart TD
    DG[Dirección General] --> PM[PROJECT MANAGEMENT]
    DG --> ST[STEAM]
    DG --> SM[SOCIAL MEDIA DEPARTMENT]
    DG --> E[ELECTRONIC TEAM]
    DG --> M[MECHANICAL TEAM]
    DG --> S[SOFTWARE TEAM]
    DG --> R[RF COMMUNICATIONS]
    DG --> BIO[BIO SCIENCE]
    DG --> D[DRONING TEAM]
```

## Propuesta de dirección y roles transversales

**Vista de roles por función · propuesta pendiente de aprobación y nombramientos.** Cada recuadro muestra quién ejerce la función y quién le da el relevo. Las flechas indican coordinación, no dos mandos simultáneos. Sistemas, Seguridad y Calidad intervienen en los nueve equipos sin sustituir a sus referentes.

```mermaid
flowchart TD
    subgraph DG[Dirección General]
        TL["Líder del equipo<br/>Vicelíder del equipo"] --> ING["Jefe de ingeniería<br/>Vicejefe de ingeniería"]
        TL --> SIS["Jefe de sistemas<br/>Vicejefe de sistemas"]
        TL --> SEG["Jefe de seguridad<br/>Vicejefe de seguridad"]
        TL --> CAL["Jefe de calidad<br/>Vicejefe de calidad"]
        TL --> ADM["Jefe de administración de proyecto<br/>Vicejefe de administración de proyecto"]
    end
    TL --> ST["STEAM<br/>Referente y vicerreferente"]
    TL --> SM["SOCIAL MEDIA DEPARTMENT<br/>Referente y vicerreferente"]
    ADM --> PM["PROJECT MANAGEMENT<br/>Referente y vicerreferente"]
    ING --> E["ELECTRONIC TEAM<br/>Referente y vicerreferente"]
    ING --> M["MECHANICAL TEAM<br/>Referente y vicerreferente"]
    ING --> S["SOFTWARE TEAM<br/>Referente y vicerreferente"]
    ING --> R["RF COMMUNICATIONS<br/>Referente y vicerreferente"]
    ING --> BIO["BIO SCIENCE<br/>Referente y vicerreferente"]
    ING --> DR["DRONING TEAM<br/>Referente y vicerreferente"]
```

| Cargo en Dirección general | Responsabilidad y límites |
|---|---|
| Líder del equipo | Representa a Kairos y decide sobre alcance, recursos y compromisos externos. No puede anular un veto de seguridad. |
| Jefe de ingeniería | Coordina el diseño entre equipos técnicos y de misión. Cada referente conserva las decisiones de su especialidad dentro de las interfaces acordadas. |
| Jefe de sistemas | Mantiene requisitos, arquitectura, interfaces y configuración global. Puede bloquear un cambio incompatible hasta que se resuelva. |
| Jefe de seguridad | Revisa los riesgos y puede detener una actividad insegura. Eleva los riesgos directamente al líder del equipo. |
| Jefe de calidad | Define criterios de aceptación, revisa las evidencias y puede rechazarlas si no bastan. Solicita revisión independiente si participó en el diseño. |
| Jefe de administración de proyecto | Dirige PROJECT MANAGEMENT, que consolida el calendario, los costes, las dependencias y los riesgos de los nueve equipos. Escala los cambios que exceden la línea base. |

Por ejemplo, si cambia la masa de la carga útil, Ingeniería coordina el rediseño con DRONING TEAM y Sistemas comprueba el presupuesto de masa y las interfaces. Seguridad revisa el riesgo de vuelo; Calidad determina qué evidencia haría falta. Administración de proyecto estima el impacto en fechas y costes, y el líder del equipo decide si se modifica el alcance.

Antes de adoptar la propuesta, acordar con los nueve equipos los límites de decisión y registrar en acta el acuerdo. Los nombres de titulares y vices se guardan en privado. El [protocolo de relevo y descanso](07-organizacion.md#relevo-y-descanso) establece cuándo cambia el mando, qué se puede decidir y cómo devolver los pendientes.

## 2. Funciones y entregables

| Equipo | De qué responde | Primera entrega documental |
|---|---|---|
| STEAM | Diseñar actividades educativas y formar a nuevos integrantes con apoyo técnico | Ficha de taller con público, objetivo, materiales y criterio de aprendizaje |
| SOCIAL MEDIA DEPARTMENT | Gestionar redes, identidad, vídeo de candidatura y materiales para patrocinadores | Calendario editorial y guion con fuentes, permisos y responsables de revisión |
| PROJECT MANAGEMENT | Coordinar plazos, presupuesto, cotizaciones, logística, trámites, disponibilidad y versiones | Tablero con responsables, suplentes, dependencias y fechas; presupuesto consolidado |
| ELECTRONIC TEAM | Diseñar alimentación, protecciones, parada de emergencia, sensórica, control embebido y cableado | Diagrama eléctrico, presupuesto de potencia y tabla de conectores |
| MECHANICAL TEAM | Diseñar chasis, suspensión, transmisión, brazo, perforadora y soportes del dron | CAD, presupuesto de masa, límites de movimiento y BOM mecánica |
| SOFTWARE TEAM | Diseñar ROS 2, navegación, percepción, control de alto nivel, estación de tierra y registro de datos | Arquitectura de software, contratos de mensajes y plan de pruebas |
| RF COMMUNICATIONS | Diseñar enlaces rover–base y dron–base, antenas, vídeo y telemetría | Inventario y declaración RF, presupuesto de enlace y criterios ante pérdida de señal |
| BIO SCIENCE | Definir objetivos científicos, geología, muestreo, Astro-Bio e interpretación de datos | Plan científico, requisitos de instrumentos y ficha de trazabilidad de muestras |
| DRONING TEAM | Planificar la carga útil y proponer plataforma, propulsión, piloto y contingencias; el dron completo queda sujeto a D-ORG-02 | Concepto de operación, límites de masa y energía, geocerca y lista previa al vuelo |

> Supuesto: STEAM lidera educación y formación. ¿Incluye también divulgación en colegios y captación? Hasta confirmarlo, SOCIAL MEDIA DEPARTMENT gestiona los canales y PROJECT MANAGEMENT registra disponibilidad y altas.

## 3. Cómo coordinar entregas compartidas

| Entrega | Equipo que consolida | Acuerdo que debe quedar escrito |
|---|---|---|
| Movilidad y manipulación | MECHANICAL TEAM | Electrónica define consumo, conectores y protecciones; Software acuerda límites, comandos y estados. |
| Enlace de misión | RF COMMUNICATIONS | Electrónica acuerda alimentación y ubicación con Mecánica; Software especifica caudal, latencia y respuesta a cortes; Droning define contingencias aéreas. |
| Datos científicos | BIO SCIENCE | Mecánica documenta manipulación y limpieza; Electrónica, instrumentos; Software, identificación, unidades y registro. |
| Misión aérea | DRONING TEAM | Mecánica entrega masa y anclajes; Electrónica, potencia; Software, percepción; RF, cobertura y pérdida de enlace. Droning consolida los límites. |
| Taller público | STEAM | El equipo técnico revisa el contenido. Social Media prepara la convocatoria y verifica permisos de imagen. |
| Vídeo de candidatura | SOCIAL MEDIA DEPARTMENT | Cada equipo identifica qué puede demostrar. Calidad revisa el respaldo de cada afirmación y PROJECT MANAGEMENT controla la versión de envío. |
| Expediente y presupuesto | PROJECT MANAGEMENT | Cada equipo mantiene su documentación y BOM. Finanzas consolida la cifra final en PROJECT MANAGEMENT; el jefe de administración de proyecto prioriza y coordina fechas. El líder del equipo decide los compromisos externos. |

## 4. Autoridad y seguimiento

- **Sistemas e integración** mantiene los requisitos e interfaces con los líderes afectados. Puede bloquear incompatibilidades. Registra cambios de configuración mediante decisión o ADR. No corresponde automáticamente a Software.
- **Operaciones** reúne los procedimientos de misión, turnos, operadores y suplentes. **Seguridad/EHS** conserva el veto por riesgos de campo, baterías, herramientas o química.
- **Calidad y V&V** define criterios y puede rechazar evidencia insuficiente. En esta fase la evidencia queda **Pendiente**.
- **Dirección** decide alcance, alianzas y gasto. El reparto no autoriza compras ni ejecución. Véase el [RACI de costes](07-organizacion.md).

En cada revisión semanal, PROJECT MANAGEMENT registra por entrega: **equipo, titular, suplente, fecha, dependencia, criterio de aceptación y enlace**. Las designaciones personales quedan pendientes en el registro privado. Si dos equipos discrepan, Ingeniería coordina las alternativas, Sistemas documenta su efecto en las interfaces y el jefe de administración de proyecto eleva al líder del equipo los cambios de plazo, alcance o presupuesto que excedan la línea base.

[Requisitos](03-requisitos.md) · [Misiones](04-final.md) · [Fuentes externas](06-fuentes.md) · [Planificación por sprints](09-plan-kairos-2027/README.md)

# 08 · Organigrama de Kairos: Dirección General y diez equipos operativos

[Índice](README.md) · [Roles, costes y decisiones](07-organizacion.md) · [Plan de trabajo](05-plan.md)

**2026-12-21 · Planificación ERC 2027.** La estructura y los nombres de los cargos son una propuesta interna, no una exigencia del ERC ni una asignación de personas.

## 1. Vista de equipos

En la estructura propuesta, **Dirección General** está arriba y los **diez equipos operativos** dependen de ella, sin jerarquía entre equipos. Esta vista no muestra los cargos: solo las unidades que ejecutan el trabajo.

```mermaid
flowchart TD
    DG[Dirección General] --> PM[PROJECT MANAGEMENT]
    DG --> SQ[SECURITY AND QUALITY TEAM]
    DG --> ST[STEAM]
    DG --> SM[SOCIAL MEDIA DEPARTMENT]
    DG --> E[ELECTRONIC TEAM]
    DG --> M[MECHANICAL TEAM]
    DG --> S[SOFTWARE TEAM]
    DG --> R[RF COMMUNICATIONS]
    DG --> BIO[BIO SCIENCE]
    DG --> D[DRONING TEAM]
```

## 2. Vista de roles por función

Esta es la vista de **funciones y áreas que administra cada liderazgo**. Cada líder tiene un vice para el relevo y el descanso. Los recuadros agrupan áreas; las flechas indican qué área coordina cada líder, no dos órdenes simultáneas.

**Propuesta pendiente de aprobación y nombramientos.** Ingeniería y Sistemas apuntan al mismo bloque de seis equipos: Ingeniería coordina el diseño y Sistemas asegura que las interfaces y los requisitos encajen. Seguridad y Calidad comparten liderazgo, pero conservan el veto y la revisión independiente de evidencias.

```mermaid
flowchart TD
    subgraph DG["Dirección General"]
        TL["Líder del equipo<br/>Vice: Vicelíder del equipo"]
        ING["Líder de ingeniería<br/>Vice: Vicelíder de ingeniería"]
        SIS["Líder de sistemas<br/>Vice: Vicelíder de sistemas"]
        ADM["Líder de administración de proyectos<br/>Vice: Vicelíder de administración de proyectos"]
        SYQ["Líder de seguridad y calidad<br/>Vice: Vicelíder de seguridad y calidad"]
        EDU["Líder de educación y comunicaciones<br/>Vice: Vicelíder de educación y comunicaciones"]
        TL --> ING
        TL --> SIS
        TL --> ADM
        TL --> SYQ
        TL --> EDU
    end

    subgraph ENG["Ingeniería"]
        E["ELECTRONIC TEAM<br/>Referente y vice"]
        M["MECHANICAL TEAM<br/>Referente y vice"]
        S["SOFTWARE TEAM<br/>Referente y vice"]
        R["RF COMMUNICATIONS<br/>Referente y vice"]
        BIO["BIO SCIENCE<br/>Referente y vice"]
        D["DRONING TEAM<br/>Referente y vice"]
    end

    subgraph EDUCOM["Educación y Comunicaciones"]
        ST["STEAM<br/>Referente y vice"]
        SM["SOCIAL MEDIA DEPARTMENT<br/>Referente y vice"]
    end

    ING --> ENG
    SIS --> ENG
    ADM --> PM["PROJECT MANAGEMENT<br/>Referente y vice"]
    SYQ --> SQ["SECURITY AND QUALITY TEAM<br/>Referente y vice"]
    EDU --> EDUCOM
```

### Cargos y límites

| Cargo en Dirección General | Responsabilidad y límites |
|---|---|
| Líder del equipo | Representa a Kairos y decide sobre alcance, recursos y compromisos externos. No puede anular el veto de seguridad y calidad. |
| Líder de ingeniería | Coordina el diseño de los seis equipos de Ingeniería: ELECTRONIC, MECHANICAL, SOFTWARE, RF COMMUNICATIONS, BIO SCIENCE y DRONING. Cada referente conserva las decisiones de su especialidad dentro de las interfaces acordadas. |
| Líder de sistemas | Mantiene requisitos, arquitectura, interfaces y configuración global del bloque de Ingeniería. Puede bloquear un cambio incompatible hasta que se resuelva. |
| Líder de administración de proyectos | Dirige PROJECT MANAGEMENT: calendario, presupuesto, dependencias y riesgos de los diez equipos. Escala a Dirección los cambios que exceden la línea base. |
| Líder de seguridad y calidad | Coordina SECURITY AND QUALITY TEAM. Revisa riesgos y puede detener una actividad insegura; define criterios de aceptación y puede rechazar evidencia insuficiente. Si participó en el diseño, pide revisión independiente. Eleva los riesgos directamente al líder del equipo. |
| Líder de educación y comunicaciones | Coordina el bloque Educación y Comunicaciones: STEAM y SOCIAL MEDIA DEPARTMENT. Alinea talleres, formación, redes, vídeo y materiales de patrocinio con el alcance aprobado. |

Por ejemplo, si cambia la masa de la carga útil, Ingeniería coordina el rediseño con DRONING TEAM y Sistemas comprueba el presupuesto de masa y las interfaces. Seguridad y Calidad revisa el riesgo de vuelo y define qué evidencia haría falta. Administración de proyectos estima el impacto en fechas y costes, y el líder del equipo decide si se modifica el alcance.

Antes de adoptar la propuesta, acordar con los diez equipos los límites de decisión y registrar en acta el acuerdo. Los nombres de titulares y vices se guardan en privado. El [protocolo de relevo y descanso](07-organizacion.md#relevo-y-descanso) establece cuándo cambia el mando, qué se puede decidir y cómo devolver los pendientes.

## 3. Funciones y entregables

| Equipo | De qué responde | Primera entrega documental |
|---|---|---|
| PROJECT MANAGEMENT | Coordinar plazos, presupuesto, cotizaciones, logística, trámites, disponibilidad y versiones | Tablero con responsables, suplentes, dependencias y fechas; presupuesto consolidado |
| SECURITY AND QUALITY TEAM | Prevención de riesgos, seguridad de campo y taller, criterios de aceptación, verificación y evidencias | Plan de seguridad, plan de pruebas, registro de evidencias e informes de revisión |
| STEAM | Diseñar actividades educativas y formar a nuevos integrantes con apoyo técnico | Ficha de taller con público, objetivo, materiales y criterio de aprendizaje |
| SOCIAL MEDIA DEPARTMENT | Gestionar redes, identidad, vídeo de candidatura y materiales para patrocinadores | Calendario editorial y guion con fuentes, permisos y responsables de revisión |
| ELECTRONIC TEAM | Diseñar alimentación, protecciones, parada de emergencia, sensórica, control embebido y cableado | Diagrama eléctrico, presupuesto de potencia y tabla de conectores |
| MECHANICAL TEAM | Diseñar chasis, suspensión, transmisión, brazo, perforadora y soportes del dron | CAD, presupuesto de masa, límites de movimiento y BOM mecánica |
| SOFTWARE TEAM | Diseñar ROS 2, navegación, percepción, control de alto nivel, estación de tierra y registro de datos | Arquitectura de software, contratos de mensajes y plan de pruebas |
| RF COMMUNICATIONS | Diseñar enlaces rover–base y dron–base, antenas, vídeo y telemetría | Inventario y declaración RF, presupuesto de enlace y criterios ante pérdida de señal |
| BIO SCIENCE | Definir objetivos científicos, geología, muestreo, Astro-Bio e interpretación de datos | Plan científico, requisitos de instrumentos y ficha de trazabilidad de muestras |
| DRONING TEAM | Planificar la carga útil y proponer plataforma, propulsión, piloto y contingencias; el dron completo queda sujeto a D-ORG-02 | Concepto de operación, límites de masa y energía, geocerca y lista previa al vuelo |

> Supuesto: STEAM lidera educación y formación. ¿Incluye también divulgación en colegios y captación? Hasta confirmarlo, SOCIAL MEDIA DEPARTMENT gestiona los canales y PROJECT MANAGEMENT registra disponibilidad y altas.

## 4. Cómo coordinar entregas compartidas

| Entrega | Equipo que consolida | Acuerdo que debe quedar escrito |
|---|---|---|
| Movilidad y manipulación | MECHANICAL TEAM | Electrónica define consumo, conectores y protecciones; Software acuerda límites, comandos y estados. |
| Enlace de misión | RF COMMUNICATIONS | Electrónica acuerda alimentación y ubicación con Mecánica; Software especifica caudal, latencia y respuesta a cortes; Droning define contingencias aéreas. |
| Datos científicos | BIO SCIENCE | Mecánica documenta manipulación y limpieza; Electrónica, instrumentos; Software, identificación, unidades y registro. |
| Misión aérea | DRONING TEAM | Mecánica entrega masa y anclajes; Electrónica, potencia; Software, percepción; RF, cobertura y pérdida de enlace. Droning consolida los límites. |
| Taller público | STEAM | El equipo técnico revisa el contenido. Social Media prepara la convocatoria y verifica permisos de imagen. |
| Vídeo de candidatura | SOCIAL MEDIA DEPARTMENT | Cada equipo identifica qué puede demostrar. SECURITY AND QUALITY TEAM revisa el respaldo de cada afirmación y PROJECT MANAGEMENT controla la versión de envío. |
| Expediente y presupuesto | PROJECT MANAGEMENT | Cada equipo mantiene su documentación y BOM. Finanzas consolida la cifra final en PROJECT MANAGEMENT; el líder de administración de proyectos prioriza y coordina fechas. El líder del equipo decide los compromisos externos. |

## 5. Autoridad y seguimiento

- **Ingeniería coordina el diseño; Sistemas vela por la integración.** El líder de sistemas mantiene requisitos e interfaces con los referentes de los diez equipos y puede bloquear incompatibilidades. Los cambios de configuración se registran mediante decisión o ADR. No corresponde automáticamente a SOFTWARE TEAM.
- **Operaciones** reúne los procedimientos de misión, turnos, operadores y suplentes. **SECURITY AND QUALITY TEAM** conserva el veto por riesgos de campo, baterías, herramientas o química.
- **Calidad y V&V** define criterios y puede rechazar evidencia insuficiente. En esta fase la evidencia queda **Pendiente**.
- **Dirección General** decide alcance, alianzas y gasto. El reparto no autoriza compras ni ejecución. Véase el [RACI de costes](07-organizacion.md).

En cada revisión semanal, PROJECT MANAGEMENT registra por entrega: **equipo, titular, vice, fecha, dependencia, criterio de aceptación y enlace**. Las designaciones personales quedan pendientes en el registro privado. Si dos equipos discrepan, Ingeniería coordina las alternativas, Sistemas documenta su efecto en las interfaces y el líder de administración de proyectos eleva al líder del equipo los cambios de plazo, alcance o presupuesto que excedan la línea base.

[Requisitos](03-requisitos.md) · [Misiones](04-final.md) · [Fuentes externas](06-fuentes.md) · [Planificación por sprints](09-plan-kairos-2027/README.md)

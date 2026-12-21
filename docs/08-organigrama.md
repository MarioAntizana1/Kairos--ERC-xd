# 08 · Organigrama de Kairos: nueve equipos

[Índice](README.md) · [Roles, costes y decisiones](07-organizacion.md) · [Plan de trabajo](05-plan.md)

**2026-12-21 · Planificación ERC 2027.** Los nueve nombres proceden de la definición interna de Kairos. El reparto de funciones es una propuesta, no una exigencia del ERC ni una asignación de personas.

## 1. Organigrama funcional

Las líneas agrupan equipos por tipo de trabajo, no indican subordinación. PROJECT MANAGEMENT coordina a los nueve. Dirección representa a Kairos y resuelve conflictos de alcance; es un rol, no otro equipo.

```mermaid
flowchart LR
    K[Kairos] --> A[Coordinación y vínculo público]
    K --> B[Ingeniería compartida]
    K --> C[Misiones especializadas]
    A --> PM[PROJECT MANAGEMENT]
    A --> ST[STEAM]
    A --> SM[SOCIAL MEDIA DEPARTMENT]
    B --> E[ELECTRONIC TEAM]
    B --> M[MECHANICAL TEAM]
    B --> S[SOFTWARE TEAM]
    B --> R[RF COMMUNICATIONS]
    C --> BIO[BIO SCIENCE]
    C --> D[DRONING TEAM]
```

## Propuesta de dirección y roles transversales

**Estado: pendiente de discusión y aprobación por Kairos.** A diferencia de la vista funcional anterior, las flechas muestran una posible jerarquía de coordinación. Los tres roles no crean equipos ni implican nombramientos. Educación y Comunicación solo agrupa a STEAM y SOCIAL MEDIA DEPARTMENT.

```mermaid
flowchart TD
    A[Team Leader]
    A --> B[PROJECT MANAGEMENT]
    A --> C[Chief Engineer / Systems Engineer]
    A --> D["Safety & Quality Lead"]
    A --> E[Educación y Comunicación]
    E --> F[STEAM]
    E --> G[SOCIAL MEDIA DEPARTMENT]
    C --> H[ELECTRONIC TEAM]
    C --> I[MECHANICAL TEAM]
    C --> J[SOFTWARE TEAM]
    C --> K[RF COMMUNICATIONS]
    C --> L[BIO SCIENCE]
    C --> M[DRONING TEAM]
```

| Rol propuesto | Responsabilidad y límites |
|---|---|
| **Team Leader** · Dirección | Representa a Kairos, fija prioridades estratégicas y resuelve conflictos de alcance y recursos. No puede anular un veto de seguridad. |
| **Chief Engineer / Systems Engineer** · Sistemas e integración | Mantiene la arquitectura global, acuerda interfaces con los seis equipos técnicos y de misión y bloquea cambios incompatibles. Los líderes de equipo conservan las decisiones propias de su especialidad. |
| **Safety & Quality Lead** · Seguridad y calidad | Reporta directamente a Dirección. Coordina prevención, criterios de aceptación y revisión de evidencias. Puede detener una actividad insegura o rechazar evidencia insuficiente. Si participó en el diseño, solicita una revisión independiente. |

**PROJECT MANAGEMENT** coordina plazos, costes y dependencias de los nueve equipos. Por ejemplo, si cambia la masa de la carga útil, el Chief Engineer revisa la compatibilidad con DRONING TEAM, PM estima el impacto en el calendario y el Team Leader decide si hace falta ajustar el alcance. Seguridad conserva el veto.

Antes de adoptar la propuesta, acordar con los nueve líderes los límites de decisión, designar titulares y suplentes en privado y registrar la decisión en acta.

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
| Vídeo de candidatura | SOCIAL MEDIA DEPARTMENT | Cada equipo identifica qué puede demostrar. Calidad revisa el respaldo de cada afirmación y PM controla la versión de envío. |
| Expediente y presupuesto | PROJECT MANAGEMENT | Cada equipo mantiene su documentación y BOM. Dentro de PROJECT MANAGEMENT, Finanzas consolida la cifra final y el PM prioriza y coordina fechas; Dirección decide compromisos externos. |

## 4. Autoridad y seguimiento

- **Sistemas e integración** mantiene los requisitos e interfaces con los líderes afectados. Puede bloquear incompatibilidades. Registra cambios de configuración mediante decisión o ADR. No corresponde automáticamente a Software.
- **Operaciones** reúne los procedimientos de misión, turnos, operadores y suplentes. **Seguridad/EHS** conserva el veto por riesgos de campo, baterías, herramientas o química.
- **Calidad y V&V** define criterios y puede rechazar evidencia insuficiente. En esta fase la evidencia queda **Pendiente**.
- **Dirección** decide alcance, alianzas y gasto. El reparto no autoriza compras ni ejecución. Véase el [RACI de costes](07-organizacion.md).

En cada revisión semanal, PROJECT MANAGEMENT registra por entrega: **equipo, titular, suplente, fecha, dependencia, criterio de aceptación y enlace**. Las designaciones personales quedan pendientes en el registro privado. Si dos equipos discrepan, Sistemas documenta alternativas técnicas y PM escala a Dirección los efectos sobre plazo, alcance o presupuesto.

[Requisitos](03-requisitos.md) · [Misiones](04-final.md) · [Fuentes externas](06-fuentes.md) · [Planificación por sprints](09-plan-kairos-2027/README.md)

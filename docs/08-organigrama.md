# 08 · Organigrama por áreas

[Índice](README.md) · Vista funcional del equipo para la candidatura al **European Rover Challenge 2027**. Complementa [Organización, roles y gestión](07-organizacion.md), que detalla roles, RACI, costes y puertas.

**Estado:** borrador para discusión · **Fecha:** 2026-12-12 · **Ámbito:** equipo Kairos · **Fase:** planificación e investigación.

> **No son 16 puestos.** Son funciones. En un equipo pequeño, una persona cubre varias; lo importante es que cada función tenga un accountable y un suplente.
>
> **Dos vistas del mismo equipo.** [07-organizacion.md](07-organizacion.md) organiza por subsistema (chasis, brazo, etc.); este documento organiza por área funcional (mecánica, electrónica, sistemas, telecomunicaciones, gestión, etc.). La misma persona puede aparecer en ambas.

## 1. Criterio

- Las **áreas técnicas** hacen el producto.
- Las **áreas de gestión** habilitan el proyecto: plan, dinero, compras, personas, trámites y comunicación.
- Las **transversales** aseguran que el producto sea seguro y verificable.
- **Dirección** decide y representa; no sustituye a los responsables de área.

## 2. Diagrama

```mermaid
flowchart TB
    DIR["Dirección / Coordinación general<br/>representación · alcance · alianzas"]

    subgraph GES["Gestión y soporte"]
        PM["Gestión de proyecto<br/>plan · riesgos · entregas"]
        FIN["Finanzas y compras<br/>presupuesto · cotizaciones"]
        LOG["Logística y trámites<br/>viajes · aduana · seguros"]
        PER["Personas y coordinación<br/>altas · turnos · suplentes"]
        COM["Comunicación y patrocinio<br/>informes · vídeo · difusión"]
        DOC["Documentación y configuración<br/>CAD · BOM · versiones"]
    end

    subgraph TEC["Áreas técnicas"]
        MEC["Mecánica<br/>estructura · suspensión · tren motriz · brazo · perforadora"]
        ELE["Electrónica<br/>potencia · control · sensórica · cableado"]
        SIS["Sistemas y software<br/>requisitos · ROS 2 · autonomía · GCS"]
        TEL["Telecomunicaciones<br/>RF · Wi-Fi · vídeo · telemetría"]
    end

    subgraph MIS["Misión y ciencia"]
        CIE["Ciencia<br/>geología · muestreo · Astro-Bio"]
        DRN["Dron<br/>plataforma · vuelo · piloto"]
        OPS["Operaciones de misión<br/>GCS · roles de campo · entrenamiento"]
    end

    subgraph TRA["Transversales con autoridad"]
        SAF["Seguridad / EHS<br/>baterías · química · campo"]
        QA["Calidad y V&V<br/>criterios · pruebas · evidencias"]
    end

    DIR --> GES
    DIR --> TEC
    DIR --> MIS
    DIR --> TRA
```

## 3. Funciones por área

| Área | Función principal | Entregables clave |
|---|---|---|
| Dirección / Coordinación general | Representa al equipo, fija el alcance y decide conflictos | Acta, informes a sponsors, formularios firmados |
| Gestión de proyecto | Planifica, presupuesta, sigue riesgos y entregas | Plan, Gantt, presupuesto, registro de riesgos |
| Finanzas y compras | Controla dinero, cotizaciones, órdenes y pagos | Presupuesto, BOM maestro, registro de compras |
| Logística y trámites | Viajes, aduana, seguros, visados y transporte | Plan logístico, lista de empaque, expedientes |
| Personas y coordinación | Altas, disponibilidad, turnos, suplentes y formación | Plantilla, plan de suplentes, onboarding |
| Comunicación y patrocinio | Informes, vídeo, redes y dossier de sponsors | Vídeo, dossier, plan de difusión |
| Documentación y configuración | CAD, BOM, versiones, actas y registro de decisiones | Repositorio, documentos, línea base |
| Mecánica | Estructura, suspensión, tren motriz, brazo, perforadora y airframe del dron | CAD, BOM, piezas, protocolos de ensayo |
| Electrónica | Potencia, control, sensórica, cableado y E-stop | Esquemas, arnés, PCB, plan de protección |
| Sistemas y software | Requisitos, arquitectura, ROS 2, autonomía, GCS y logs | Arquitectura, código, presupuestos, plan de pruebas |
| Telecomunicaciones | RF, Wi-Fi, vídeo, telemetría, antenas y enlace | Inventario RF, link budget, pruebas de alcance |
| Ciencia | Geología, muestreo, Astro-Bio, análisis y informe | Plan científico, protocolo, informe |
| Dron | Plataforma, propulsión, vuelo, piloto y preflight | Diseño, preflight, geocerca, informe |
| Operaciones de misión | GCS, roles de campo, turnos, entrenamiento y runbooks | CONOPS, checklists, registro de incidencias |
| Seguridad / EHS | Riesgos, baterías, herramientas, química y campo | Plan de seguridad, checklists, veto |
| Calidad y V&V | Criterios de aceptación, pruebas, evidencias y auditorías | Plan de pruebas, registro de evidencias |

## 4. Cómo se reparte el trabajo por subsistemas

| Área funcional | Subsistemas o tareas que atiende |
|---|---|
| Mecánica | Chasis, suspensión, tren motriz, brazo, perforadora y estructura del dron |
| Electrónica | Todos los módulos: energía, control, sensórica y E-stop |
| Sistemas y software | Navegación, autonomía, brazo, perforadora, ciencia, GCS y dron |
| Telecomunicaciones | Enlace rover–base, vídeo, telemetría y enlace del dron |
| Ciencia | Análisis de muestras, muestreo superficial y profundo, Astro-Bio |
| Dron | Droning, preflight, aterrizaje y geocerca |
| Operaciones de misión | Traverse, Maintenance, Probing, Science y Droning |
| Gestión y soporte | Todos los subsistemas y entregables |
| Seguridad y calidad | Todos los subsistemas y pruebas |

## 5. Interfaces críticas

| Interfaz | Qué hay que acordar | Riesgo si no se coordina |
|---|---|---|
| Mecánica ↔ Electrónica | Soportes, cableado, conectores y disipación | Vibración, cortos o cables tirantes |
| Mecánica ↔ Sistemas | Actuadores, cinemática, límites y calibración | Colisiones o lazos de control inestables |
| Electrónica ↔ Telecomunicaciones | Alimentación, antenas y EMI | Ruido, pérdida de alcance o cortes |
| Sistemas ↔ Telecomunicaciones | Protocolos, vídeo, telemetría y latencia | Pérdida de datos o teleoperación insegura |
| Ciencia ↔ Mecánica | Muestreo, contención, masa y limpieza | Contaminación o pérdida de muestra |
| Ciencia ↔ Sistemas | Instrumentos, datos y protocolo | Medición inválida o no trazable |
| Dron ↔ Telecomunicaciones | Enlace, vídeo, telemetría y failsafe | Pérdida del dron o aterrizaje no seguro |
| Operaciones ↔ todos | Procedimientos, roles y entrenamiento | Operación insegura o ineficiente |
| Gestión ↔ todos | BOM, plazos y compras | Retraso o sobrecoste |
| Calidad ↔ todos | Criterios y evidencias | Incumplimiento no demostrable |
| Seguridad ↔ todos | Riesgos y veto | Accidente o descalificación |

## 6. Autoridad y escalamiento

| Decisión | Quién decide | Límite |
|---|---|---|
| Alcance y compromisos externos | Dirección | Ningún área cambia el alcance por su cuenta |
| Plan, presupuesto y prioridades | Gestión de proyecto | Los cambios grandes escalan a Dirección |
| Coherencia técnica e interfaces | Sistemas y software | Puede bloquear un cambio incompatible |
| Seguridad | Seguridad / EHS | Veto; ninguna fecha justifica una operación insegura |
| Aceptación de pruebas | Calidad y V&V | Puede rechazar evidencia insuficiente |
| Gasto | Dirección | El PM puede aprobar compras menores por delegación (D-ORG-05) |
| Cambio de configuración | Sistemas + líder de área | Se registra en el registro de decisiones o un ADR |

## 7. Responsables por área (a completar)

| Área | Responsable | Suplente | Estado |
|---|---|---|---|
| Dirección / Coordinación general | | | Pendiente |
| Gestión de proyecto | | | Pendiente |
| Finanzas y compras | | | Pendiente |
| Logística y trámites | | | Pendiente |
| Personas y coordinación | | | Pendiente |
| Comunicación y patrocinio | | | Pendiente |
| Documentación y configuración | | | Pendiente |
| Mecánica | | | Pendiente |
| Electrónica | | | Pendiente |
| Sistemas y software | | | Pendiente |
| Telecomunicaciones | | | Pendiente |
| Ciencia | | | Pendiente |
| Dron | | | Pendiente |
| Operaciones de misión | | | Pendiente |
| Seguridad / EHS | | | Pendiente |
| Calidad y V&V | | | Pendiente |

## 8. Referencias

- [Organización, roles y gestión](07-organizacion.md)
- [Matriz de 71 requisitos](03-requisitos.md)
- [Final: tareas, puntuación y operación](04-final.md)
- [Plan de trabajo y plantillas](05-plan.md)
- [Fuentes y actualización a 2027](06-fuentes.md)

Las fuentes externas están en [06-fuentes.md](06-fuentes.md). Este documento no introduce requisitos técnicos nuevos.

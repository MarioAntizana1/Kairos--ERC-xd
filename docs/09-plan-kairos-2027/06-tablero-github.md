# GitHub Projects · un tablero para los nueve equipos

Propuesta para [Scrum](03-scrum.md) y la decisión D-ORG-06. Estado: pendiente de configuración. [Calendario](01-calendario.md) · [Responsables](02-tareas.md).

PROJECT MANAGEMENT coordina el tablero. El campo `Equipo` admite un único responsable entre los [nueve equipos](07-capacidades.md). Registrar los apoyos y la revisión transversal de sistemas/integración en la descripción, sin duplicar tarjetas ni horas.

## Configuración inicial propuesta para 2026-12-14

1. Valeria crea un proyecto privado `Kairos ERC 2027` con acceso para el equipo. Usar borradores privados para gestión interna. La visibilidad de cada issue depende del repositorio de origen: no publicar información interna en issues públicos.
2. Omar prioriza una lista común. Cada líder incorpora las tareas del sprint actual y el siguiente. Mantener los objetivos posteriores en el calendario hasta desglosarlos.
3. Registrar responsable, equipo, sprint, horas estimadas, inicio, límite interno, estado y prioridad. En la descripción indicar quién revisa, quién necesita el resultado y cuándo. Vincular el documento técnico en lugar de copiarlo.
4. Preparar cuatro vistas de las mismas tarjetas:
   - **Sprint:** tablero por estado, agrupado por equipo. Pendiente → Lista → En curso → Revisión → Cerrada.
   - **Mi trabajo:** tabla filtrada por `assignee:@me`, ordenada por límite interno.
   - **Bloqueos:** tabla con campo `Bloqueo` marcado, responsable de resolver y próxima revisión. Incluir préstamos y permisos.
   - **Cronograma:** vista de hoja de ruta con inicio y límite interno. Identificar como proyecciones las fechas ERC de referencia.

## Ejemplo de arranque paralelo · S01

| Tarea independiente desde 2027-01-04 | Responsable propuesto | Primera entrega | Quién la usa |
|---|---|---|---|
| Definir espacio para muestras | Gabriel | 2027-01-08 · dimensiones y dudas | Mariel, para el plano |
| Dibujar vistas de operación | Laura | 2027-01-08 · zonas de visibilidad | Jhon, para soportes |
| Estimar alcance y carga del brazo | Alvaro | 2027-01-15 · límites de movimiento | Gabriel y Jhon, para pinza y anclajes |
| Proponer señales del brazo | Dario | 2027-01-15 · estados de mando | Mario Antizana, para firmware |
| Esbozar distribución eléctrica | Erik | 2027-01-15 · límites por módulo | Thomy y Mariano |
| Redactar interfaz Pi–controladores | Mario Antizana | 2027-01-15 · entradas, salidas y unidades | Thomy, para registros |
| Identificar préstamos y gastos | Alejandro | 2027-01-15 · dos escenarios | Omar, para priorizar |
| Asignar requisitos del informe | Ivan | 2027-01-15 · índice con responsables | Todos los autores |

**Regla de dependencia:** separar «redactar borrador» de «cerrar con datos confirmados». Por ejemplo, Mariel puede avanzar el esquema de chasis mientras Gabriel define las dimensiones. Solo el cierre de la zona de muestras depende de ese dato. Registrar el supuesto y revisar el impacto al recibirlo. Si el retraso supera 24 h, avisar a Valeria; a las 48 h, Omar decide.

## Plantilla de tarjeta

```md
Título: [Equipo] Verbo + resultado concreto
Requisito o decisión:
Responsable / revisor:
Sprint / horas / fecha interna:
Qué puedo avanzar hoy:
Dato pendiente / quién lo entrega / fecha:
Quién necesita el resultado y cuándo:
Criterio de cierre:
Enlace al entregable:
```

Referencia: [documentación de GitHub Projects](https://docs.github.com/es/issues/planning-and-tracking-with-projects).

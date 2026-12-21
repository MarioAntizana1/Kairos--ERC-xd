# Scrum adaptado a Kairos · nueve equipos, un calendario

[Calendario](01-calendario.md) · [Asignaciones](02-tareas.md) · [Decisiones de organización](../07-organizacion.md)

Recomiendo **Scrum quincenal para diseño e integración, Kanban para préstamos, compras y permisos, y revisiones obligatorias antes de fabricar, probar o enviar**. Los plazos de un proveedor no caben necesariamente en un sprint. Mantener esos trámites visibles permite avanzar con interfaces y documentación mientras llega una respuesta.

## Capacidad propuesta

El Excel registra 20 personas: Dirección 1, STEAM 8, Mecánica 5, Electrónica 2, Software 1 y Documentación 3. Suman **186 h/semana** declaradas en una ficha de 2026-I. Son categorías históricas, no asignaciones para 2027. PM coordina a los [nueve equipos](07-capacidades.md) y consolida sus horas. Sistemas/integración es un rol transversal: revisa interfaces y dependencias con los equipos afectados, sin plantilla ni capacidad propias.

> Supuesto: comprometer como máximo el 70 % de las horas confirmadas por persona, descontando ausencias y redondeando hacia abajo. Con 5 h semanales serían 7 h por quincena. Si alguien apoya a varios equipos, repartir esas 7 h sin duplicarlas. Excluir vacantes. S00 dura una semana. ¿Qué disponibilidad se mantiene durante vacaciones y exámenes?

**Omar** prioriza como Product Owner; **Valeria** facilita como Scrum Master. Primero requisitos excluyentes y piezas que bloquean integración; después informe y vídeo; al final mejoras opcionales. Titular/suplente para coordinación: mecánica Mariel/Jhon, brazo Alvaro/Dario, energía Erik/Karla, firmware Mario Antizana/Erik, registros Thomy/Mario Vilca, estación Laura/Thomy, expediente RF y aéreo Mariano/Sumy, ciencia Leonardo/Gabriel, documentación Ivan/Valeria, comunicación Sumy/Rodrigo y finanzas Alejandro/Omar. Confirmar responsables técnicos y suplentes de las [cuatro especialidades](05-convocatoria.md) en S00. La coordinación documental no habilita a operar ni a validar diseños especializados.

**Relevo para descanso.** Al planificar cada sprint, cada titular de los seis cargos directivos y cada referente de los nueve equipos operativos acuerda con su vice un bloque de descanso. En el tablero se anotan el inicio, el fin y las decisiones y pendientes que asume el vice. Durante ese bloque, las consultas van al vice; el titular no queda de guardia ni debe dar una segunda aprobación. Las horas de cobertura cuentan solo en la capacidad disponible del vice; si no alcanzan, se reduce el compromiso del sprint. Figurar como suplente técnico no equivale a un nombramiento de vice.

## Ritmo sugerido · hora de Lima

- Primer lunes 19:00, 40 min: cada equipo elige tareas según horas disponibles. Cada una tiene responsable, revisor de otro equipo, fecha y criterio de aceptación.
- Días de trabajo: actualización escrita «terminé / sigue / bloqueo». Miércoles 19:00, 15 min entre representantes para dependencias. A las 24 h, comunicar bloqueos a quien cubra la facilitación del sprint; a las 48 h, quien esté de turno para priorizar decide una alternativa o un recorte. Si la decisión excede su delegación, se consulta a una autoridad disponible o se deja pendiente sin interrumpir el descanso.
- Primer viernes: compartir interfaces y borradores. Segundo viernes 19:00: 30 min de revisión integrada y 15 de retrospectiva. Revisar riesgos, horas reales, tareas arrastradas y entregables sin revisor. Si quedan dos sprints seguidos con más de 20 % sin cerrar, reducir la carga siguiente al volumen realmente terminado.
- Tablero: pendiente → lista → en curso → revisión → cerrada. Una tarea activa por persona. Trámites externos en carril aparte con fecha de seguimiento y alternativa. Cierre documental exige requisito, fuente, diseño, criterio verificable y revisión; la evidencia experimental continúa **Pendiente**.

## Primer intercambio entre equipos

| Fecha | Entrega → receptor | Condición para continuar |
|---|---|---|
| 2027-01-08 | Gabriel y Laura → Mariel | Dimensiones requeridas por muestras, útiles y vistas de operación; incógnitas identificadas |
| 2027-01-15 | Mariel y Erik → Mariano y Thomy | Tabla de espacios, conectores y límites de energía por módulo; cada hueco con dueño |
| 2027-01-22 | Mario Antizana y Dario → Laura y Thomy | Contrato de mando, señales, estados y respuesta esperada ante pérdida de enlace |
| 2027-01-29 | Leonardo e Ivan → Omar | Cada fila de la [matriz de referencia](../03-requisitos.md) tiene responsable, método y fecha o justificación |

**Ruta crítica:** disponibilidad y permisos → diseño compatible → acceso a piezas → integración → verificación → tomas continuas → entrega. Si el 2027-01-29 faltan fondos, plataforma aérea o taller, Omar revisa la viabilidad con cada titular. Si el 2027-04-09 falta integración, congelar mejoras y dedicar S08 a recuperar lo imprescindible. No sustituir una maniobra exigida por una simulación.

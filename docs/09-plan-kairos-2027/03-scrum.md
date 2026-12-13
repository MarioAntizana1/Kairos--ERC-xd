# Scrum adaptado a Kairos · tres equipos, un calendario

[Calendario](01-calendario.md) · [Asignaciones](02-tareas.md) · [Decisiones de organización](../07-organizacion.md)

Recomiendo **Scrum quincenal para diseño e integración, Kanban para préstamos, compras y permisos, y revisiones obligatorias antes de fabricar, probar o enviar**. Los plazos de un proveedor no caben necesariamente en un sprint. Mantener esos trámites visibles permite avanzar con interfaces y documentación mientras llega una respuesta.

## Capacidad propuesta

El Excel registra 20 personas: Dirección 1, STEAM 8, Mecánica 5, Electrónica 2, Software 1 y Documentación 3. Suman **186 h/semana** declaradas en una ficha de 2026-I. Reagrupar por resultado, manteniendo las áreas originales como referencia. No contar dos veces las horas de líderes ni incluir vacantes.

| Frente · titular / suplente | Integrantes adicionales | Horas semanales | Tope de trabajo por quincena |
|---|---|---:|---:|
| Plataforma · Mariel / Erik | Josue, Dario, Jhon, Alvaro, Mario Vilca | 74 | 103 h |
| Sistemas y misión · Mariano / Laura | Gabriel, Karla, Mario Antizana, Rodrigo, Thomy | 56 | 78 h |
| Gestión y clasificación · Omar / Valeria | Sumy, Ivan, Leonardo, Alejandro | 56 | 78 h |

> Supuesto: comprometer como máximo 70 % de horas confirmadas y redondear hacia abajo por frente. ¿Se mantienen durante vacaciones y exámenes? Restar ausencias antes de calcular. Tope conjunto de 259 h por sprint completo; para 5 h semanales, máximo 7 h quincenales. Reservar el resto para coordinación, imprevistos y correcciones. S00 solo dura una semana.

**Omar** prioriza como Product Owner; **Valeria** facilita como Scrum Master. Primero requisitos excluyentes y piezas que bloquean integración; después informe y vídeo; al final mejoras opcionales. Titular/suplente para coordinación: mecánica Mariel/Jhon, brazo Alvaro/Dario, energía Erik/Karla, firmware Mario Antizana/Erik, registros Thomy/Mario Vilca, estación Laura/Thomy, expediente RF y aéreo Mariano/Sumy, ciencia Leonardo/Gabriel, documentación Ivan/Valeria, comunicación Sumy/Rodrigo y finanzas Alejandro/Omar. Confirmar responsables técnicos y suplentes de las [cuatro especialidades](05-convocatoria.md) en S00. La coordinación documental no habilita a operar ni a validar diseños especializados.

## Ritmo sugerido · hora de Lima

- Primer lunes 19:00, 40 min: cada frente elige tareas según horas disponibles. Cada una tiene responsable, revisor de otro frente, fecha y criterio de aceptación.
- Días de trabajo: actualización escrita «terminé / sigue / bloqueo». Miércoles 19:00, 15 min entre representantes para dependencias. Escalar bloqueos tras 24 h a Valeria; a las 48 h Omar decide alternativa o recorte.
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

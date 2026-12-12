# 04 · Qué preparar para la final

[Índice](README.md) · Referencia: [Rules 2026 §§5–7, tabla 3 y apéndice 6; Scoring, hojas D_Final_Report y M_](06-fuentes.md). Todos los puntos, tiempos y elementos son históricos.

| Bloque | Máximo 2026 | Prioridad recomendada |
|---|---:|---|
| Documentación | 400 | Se conservan los 150 del preliminar y 100 del vídeo; sumar 150 del informe final. |
| Science | 1000 | Integrar ciencia y mecánica desde el principio. Es un tercio de la puntuación. |
| Navigation | 600 | Rover 300 y dron 300. Los dos sistemas requieren ensayos propios. |
| Maintenance | 300 | Priorizar alcance y control fino antes de automatizar. |
| Probing | 200 | Ensayar búsqueda, recogida, almacenamiento y regreso como una sola operación. |
| Presentation | 300 | Entrenar defensa y preguntas con datos, no solo diapositivas. |
| Puntos adicionales | 200 | Control de masa: hasta 180 del rover y 20 del dron. |
| **Total** | **3000** | En el [marcador 2026](https://roverchallenge.eu/erc2026-scoreboard/) ganó EPFL Xplore con 2547,90. |

## Informe final · 150

Seguir el [formato documental](02-clasificacion.md). Actualizar la matriz (10) y plan de pruebas (20); describir diseño final (40), sistemas de seguridad (10), riesgos actualizados (20), lecciones aprendidas (20), radio final (20) y geología regional (10). Incluir árboles de producto, desglose del trabajo y estructura de responsables. Para cada cambio explicar problema, causa, decisión, resultado y riesgo que queda. No reutilizar el preliminar sin distinguir hardware previsto de instalado.

## Science · 1000

| Subtarea | Referencia 2026 | Preparación recomendada |
|---|---|---|
| Exploration · 300 | Análisis regional, planificación y observaciones contrastadas con hipótesis. | Preparar mapas con leyenda y escala, referencias científicas, predicciones que puedan resultar falsas y lista de fotos necesarias. Asignar un redactor antes del recorrido. |
| Surface Sampling · 200 | Recoger regolito y roca, almacenar y pesar a bordo. Referencias: 100 g, roca de 15 cm en eje mayor y pesaje de 1 g de exactitud. | Ensayar con muestras variadas y margen sobre los umbrales. Verificar contención y lectura después de circular. La rúbrica premia autonomía. |
| Deep Sampling · 200 | Extraer a más de 30 cm, recuperar al menos 100 g, almacenar y pesar. | Registrar profundidad efectiva y masa recuperada, no solo longitud de herramienta. La banda de máxima masa de la rúbrica decía >100 g. |
| Astro-Bio · 300 | Selección y justificación del lugar, identificación, mediciones, integridad de la muestra, interpretación e informe. | Preparar roles, control de calidad de datos, trazabilidad de imágenes y formato de conclusiones. Usar el protocolo de la edición vigente. |

**Escritura científica, §7.3.1:** el análisis regional pedía mapa y justificación técnica y científica de hasta 800 palabras. Para la planificación, revisar por separado los límites de 500, 1000, 500 y 1500 caracteres con espacios de los cuatro párrafos y sus figuras. En campo, documentar localización, imágenes y relación con las predicciones. El informe de exploración tenía límite de 3000 caracteres con espacios; Astro-Bio, 1500. Comprobar límites adicionales de figuras y objetos en las instrucciones de cada tarea.

Los PDF científicos se identificaban como `Equipo_NombreInforme.pdf`; el nombre incorrecto podía restar 5 %. En exploración el retraso suponía una reducción proporcional del 20 % por 24 h para las dos primeras partes y por hora para la tercera. Usar la [tabla de entregas](01-registro.md) y confirmar los plazos discrepantes antes de empezar.

## Navigation · 600

### Traverse · 300

15 min de preparación y 20 min de ejecución. Cargar salida y plan, visitar **cuatro objetivos y regresar al inicio**. Presentar después el método, los registros y la trayectoria real frente al plan.

- Cada objetivo: `máx(0, redondear(30 − 6 × d))`, con `d` en metros desde el borde del cuerpo del rover. A 0,5 m son 27 puntos; a 2 m, 18. Hasta 120 por precisión y 100 por autonomía, 25 por objetivo.
- Regreso: 25 si el centro geométrico acaba a no más de 1 m del inicio tras alcanzar al menos un objetivo; 25 adicionales por regreso autónomo. Seguir el plan de recorrido aportaba hasta 30.
- La tabla 3 aplica factores **separados** al recorrido y a la autonomía. Importa qué recibe y utiliza la estación, no solo qué sensores lleva el vehículo.

| Información utilizada por operador | Recorrido disponible | Bono autónomo disponible |
|---|---:|---:|
| Vídeo, con o sin GNSS | 50 % | 100 % si existe autonomía demostrada; 0 % en caso contrario |
| Solo GNSS | 80 % | Mismo criterio |
| Sin vídeo ni GNSS en estación | 100 % | Mismo criterio |

**Para el demostrador:** ejecutar una ruta de cuatro puntos y retorno, guardar datos de percepción y localización a bordo y comparar registros después. Diferenciar un mapa precargado de la posición real transmitida. Documentar qué recibe la estación, incluidos flujos de LiDAR, y toda intervención. No afirmar autonomía si el operador corrige la trayectoria. Comprobar de nuevo el diccionario ArUco: en Traverse se preveía 5×5, distinto al del dron.

### Droning · 300

- En 2026 el §7.3.2.2.3 exigía ensamblaje por el equipo y excluía el dron completo comercial, en conflicto con GEN-030. Tomar el criterio más estricto hasta recibir aclaración. El §7.3.2.2.1 exigía **MATLAB/Simulink** para procesamiento y detección de imágenes y para lógica de decisión de alto nivel. No extrapolar esta condición al rover.
- Informe de soluciones: hasta dos páginas de texto excluyendo imágenes. Preflight obligatorio: telemetría y vídeo en directo, estabilidad, toma manual, aterrizaje automático, respuesta segura a fallos de enlace, alimentación y posicionamiento, y configuración de geocerca. Piloto con visión directa y capacidad de intervenir. Sin aprobar no se intentaba la tarea.
- Preparación fuera de jaula: 15 min. Ejecución: 30 min. Jaula de 10 × 10 × 4 m; zona útil de 3 m de radio. Tres repeticiones automáticas de despegue, detección del destino aleatorio y aterrizaje de precisión. Se reponía el dron en salida entre intentos.
- Marcadores ArUco Original 101/102 de 15 cm para salida y destino. Objetivo circular de radio 0,5 m; contaba tocarlo con alguna parte del dron. Bonos por localizar tres sondas en cada misión (hasta 45), presentar plataforma propia acoplable al rover (15) y aterrizar en ella (hasta 45). Hay discrepancias en el reparto del resto de puntos: consultar [fuentes](06-fuentes.md).

## Maintenance · 300

15 min como mínimo para preparar y 30 min de ejecución. La figura 14 muestra un frente de 330 × 450 mm con posiciones ilustrativas. Ensayar identificación ArUco, interruptor principal primero, palancas, selectores giratorios, mandos de potencia, inserción del conector y colocación de placa sobre electroimán. Se puntuaban pasos intermedios y autonomía de detección, aproximación y operación.

**Prioridad:** demostrar primero una secuencia manual repetible sobre réplica sin tensión, con visibilidad de la pinza. Medir éxito por elemento, tiempo y fallos de alineación. Después automatizar las acciones más repetibles y ensayar cambios de posición del panel.

## Probing · 200

Preparación 15 min; ejecución 30 min. Salir de una de seis ubicaciones, localizar y agarrar tres sondas (40 por cada una), depositarlas en el recipiente a bordo (20 por cada una) y llegar a meta con las tres (20). El tiempo reducía los puntos: menos de 7:30 conservaba el 100 %; los tramos posteriores a 7:30, 12:30, 17:30 y 22:30 conservaban 90, 80, 70 y 60 % respectivamente. Evitar depender de los instantes exactos de corte.

**Prioridad:** completar sin pérdidas antes de optimizar tiempo. Ensayar con posiciones desconocidas para el operador y comprobar que la tercera sonda cabe sin expulsar las anteriores.

## Presentation · 300

Hasta 5 min de preparación, 20 de presentación y 20 de preguntas. Llevar ordenador, adaptador HDMI, copia local y PDF. Reparto: equipo 20; gestión 10; ingeniería 50; diseño y tareas 40; problemas y soluciones 40; aplicaciones futuras 30; difusión 20; comentarios al ERC 20; calidad de exposición 40; discusión 30. No entregar el archivo podía costar 50 puntos.

**Ensayo recomendado:** 18 minutos de exposición con preguntas cruzadas. Preparar respuestas sobre decisiones descartadas, diferencia entre diseño y vehículo final, resultados negativos, costes, autonomía real y qué cambiaría el equipo con otra iteración.

## Masa, operación y decisiones de campo

- Pesar cada montaje final con carga. En 2026 se consideraban seis configuraciones puntuables de rover, hasta 30 puntos por cada una, y una del dron. La rúbrica indicaba penalizaciones por exceso de 2 puntos/kg de rover y 10 por cada 0,5 kg de dron, con topes. Diseñar dentro de los límites de 75 y 5 kg y conservar margen sin perder tracción.
- Se podían cambiar configuraciones **entre** tareas. Llegar con todos los elementos necesarios; una plataforma incompleta podía quedar fuera de una prueba. Verificar turno, pesaje, RF y estado de energía antes de salir.
- La estación del rover no tenía visión directa. Dos observadores debían poder transportarlo, seguirlo a distancia segura y no guiar al operador. Comunicación excepcional a través del juez según §7.2.4. Solo observadores y jueces en el terreno.
- Avisar al juez para abortar. En general se conservaban los puntos acumulados conforme a la tarea; el mantenimiento físico durante el intento podía obligar a reiniciar y perder los puntos previos. No improvisar intervenciones. Las infracciones de seguridad podían descalificar al equipo entero.

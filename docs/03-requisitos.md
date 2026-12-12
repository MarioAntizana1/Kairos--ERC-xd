# 03 · Matriz técnica de preparación

[Índice](README.md) · Fuente: [apéndice 3, Requirements Rev.2, distribuido en 2026](06-fuentes.md). Resumen en español de las 71 filas. Para la entrega hay que usar el XLSX oficial vigente con sus métodos de verificación, notas y columnas originales.

**Cómo usarla:** por cada ID asignar responsable, estado de diseño, prueba y enlace a evidencia. La tercera columna es una propuesta interna, no un resultado ni un requisito adicional. Todas las verificaciones del equipo quedan pendientes. Según §5.1 se deben discutir las desviaciones pronto: recibir puntos parciales o tener una penalización definida no equivale a autorización para incumplir.

## Dimensiones y masa

En el reglamento 2026 Rev.3 y el apéndice 3 Rev.2 no se identificaron mínimos ni máximos generales de largo, ancho o altura del rover o del dron, ni de envergadura del dron. Tampoco se encontró masa mínima. Los máximos con carga por configuración eran 75 kg para el rover y 5 kg para el dron. Pendiente de verificar para 2027.

El §7.3.2.2.3 describe una zona de despegue de 1 × 1 m y una plataforma de aterrizaje de hasta 0,5 m de radio. Son medidas del escenario, no límites del dron. Para dimensionarlo, comprobar la separación entre hélices y obstáculos y la huella del tren de aterrizaje. Para el rover, verificar estabilidad, alcance del brazo y posibilidad de que dos observadores lo transporten (§7.2.4).

## Generales · 12

| ID | Referencia 2026 | Evidencia recomendada |
|---|---|---|
| REQ-GEN-010 | Plataforma móvil independiente, sin cables externos de energía ni datos durante la tarea. | Recorrido completo en configuración de misión. |
| REQ-GEN-020 | Diseñar y construir el rover. Componentes comerciales permitidos; plataforma comercial sujeta a revisión, con herramientas y software propios como mínimo esperado. | Despiece propio/comercial, autoría y consulta si se compra la base. |
| REQ-GEN-030 | Diseñar el dron para Droning. Existe conflicto sobre drones completamente comerciales con §7.3.2.2.3. | Documentar montaje propio; [resolver antes de comprar](06-fuentes.md). |
| REQ-GEN-040 | Rover ≤75 kg con carga por configuración de tarea. No contar repuestos sin montar. | Pesaje de cada configuración con batería, útiles y carga máxima. |
| REQ-GEN-050 | Dron ≤5 kg con carga por configuración. | Pesaje listo para volar. |
| REQ-GEN-060 | Equipos auxiliares de comunicación, control remoto y mantenimiento del rover. | Inventario y ensayo de despliegue. |
| REQ-GEN-070 | Equipos auxiliares equivalentes para el dron. | Lista de estación, mando y repuestos. |
| REQ-GEN-080 | Comprensión de exploración geológica planetaria. | Mapa, hipótesis, predicciones y conclusiones a partir de observaciones. |
| REQ-GEN-090 | Manipulador capaz de operar el panel humano de mantenimiento. | Ensayo en réplica acotada. |
| REQ-GEN-100 | Manipulador para recoger sondas. | Recogida y depósito desde posiciones diversas. |
| REQ-GEN-110 | Comprender la exploración científica de Astro-Bio. | Justificación de mediciones e interpretación de datos. |
| REQ-GEN-120 | Manipulador o herramientas adecuadas para Astro-Bio. | Prueba mecánica con recipientes simulados. |

## Diseño · 15

| ID | Referencia 2026 | Evidencia recomendada |
|---|---|---|
| REQ-DES-010 | Frecuencias y límites admitidos por el ERC. | Comparar inventario y [formularios RF](02-clasificacion.md). |
| REQ-DES-020 | Parada física roja accesible, accionable con un golpe de mano abierta, soporte rígido. | Inspección de ubicación y resistencia del montaje. |
| REQ-DES-030 | Una parada remota certificada no sustituye el botón físico. | Diagrama y demostración independiente de ambos medios si existen. |
| REQ-DES-040 | Botón físico de emergencia accesible en el control del dron; aterrizaje automático de emergencia. | Revisión de mando y comprobación autorizada en recinto protegido. |
| REQ-DES-050 | Luz de actividad de uno o más colores para comunicar estado. | Tabla de significado por modo. |
| REQ-DES-060 | Luz intermitente o destellante visible a 10 m bajo sol. | Vídeo con referencia de distancia e iluminación. |
| REQ-DES-070 | Regolito en recipiente a bordo. | Comprobar retención en recorrido. |
| REQ-DES-080 | Roca en recipiente a bordo. | Verificar apertura, volumen y retención. |
| REQ-DES-090 | Muestra profunda en recipiente a bordo. | Verificar identificación y separación. |
| REQ-DES-100 | Baterías reemplazables o recargables a tiempo para la siguiente tarea. | Tiempo de cambio y presupuesto energético por turno. |
| REQ-DES-110 | Comunicaciones resistentes a interferencias cercanas. | Registro de cortes y latencia en entorno Wi‑Fi compartido autorizado. |
| REQ-DES-120 | Centro de gravedad suficientemente bajo para pendientes. | Análisis de estabilidad con herramientas extendidas y recogidas. |
| REQ-DES-130 | Ruedas rígidas aptas para terrenos y pendientes exigentes. | Comparar tracción y deslizamiento en superficies representativas. |
| REQ-DES-140 | Interfaces para materiales, líquidos, interruptores, electroimán, enchufes y sondas. | Tabla objeto–herramienta–alcance y ensayo de cada interfaz. |
| REQ-DES-150 | Analizar y justificar redundancias en sistemas críticos de ambos vehículos; se espera en comunicaciones. | Diagrama de fallos, respaldo y transición segura. |

## Ambiente · 4

| ID | Referencia 2026 | Evidencia recomendada |
|---|---|---|
| REQ-ENV-010 | Rover y dron operativos de 0 a +30 °C. | Registro térmico en carga y límites de componentes. |
| REQ-ENV-020 | Ambos resisten lluvia moderada. | Revisión de sellado y validación en condiciones controladas. |
| REQ-ENV-030 | Rover tolera polvo y barro del terreno. | Inspección de conectores, ruedas y sensores tras ensayo. |
| REQ-ENV-040 | Ambos realizan tareas con poca luz. | Comparativa de percepción y maniobra en distintas iluminaciones. |

## Funcionales · 24

| ID | Referencia 2026 | Evidencia recomendada |
|---|---|---|
| REQ-FUN-010 | Avance y retroceso en plano y pendiente a ≤1 m/s. La nota lo llama recomendación de seguridad. | Usar como límite de diseño conservador; registrar velocidad máxima real. |
| REQ-FUN-020 | Rover capaz de superar terreno difícil, polvo e intemperie. | Vídeo y registro de recorridos con obstáculos y pendientes. |
| REQ-FUN-030 | Girar en ambos sentidos al avanzar y retroceder en plano. | Medir radios y envolvente de maniobra. |
| REQ-FUN-040 | Ambos mantienen enlace con mástil hasta 100 m. | Registro de calidad y continuidad frente a distancia. |
| REQ-FUN-050 | Mantener enlace aun con obstrucción natural del terreno. | Ensayo de radio con relieve; mantener visibilidad del piloto. |
| REQ-FUN-060 | Autonomía en partes de las tareas; contempla muestreo y navegación y mantenimiento completos. | Tabla de modos, acciones autónomas y momentos de intervención. |
| REQ-FUN-070 | En ambos vehículos la señal visible de autonomía difiere de otros modos. | Vídeo sincronizado con registro de cambios de modo. |
| REQ-FUN-080 | Recoger dos muestras superficiales: regolito y roca. | Secuencia de recogida y almacenamiento de ambas. |
| REQ-FUN-090 | Masa de muestra superficial de regolito/roca ≥100 g según la matriz. | Pesar ambas por separado y comprobar rúbrica específica. |
| REQ-FUN-100 | Pesaje a bordo del regolito con exactitud de 1 g o mejor. | Comparar con masas de referencia y reportar error. |
| REQ-FUN-110 | Recoger roca de al menos 15 cm en su eje mayor. | Medición y prueba de agarre. |
| REQ-FUN-120 | Pesaje a bordo de roca con exactitud de 1 g. | Referencia independiente y repetibilidad. |
| REQ-FUN-130 | Muestra profunda de al menos 100 g a profundidad **superior a 30 cm**. | Verificación independiente de profundidad y masa recuperada. |
| REQ-FUN-140 | Pesaje a bordo de muestra profunda con exactitud de 1 g. | Comparativa tras vibración y transporte. |
| REQ-FUN-150 | Entregar muestras recogidas en la meta designada. | Recorrido completo con comprobación de retención. |
| REQ-FUN-160 | Medir cada tipo de muestra por separado a bordo sin intervención manual. | Registro de tres medidas identificadas y sus taras. |
| REQ-FUN-170 | Registrar y transmitir desde el rover imágenes que permitan identificar objetos. | Fotos originales y recepción en estación en modos permitidos. |
| REQ-FUN-180 | Dron capaz de captar y transmitir imágenes del área a la estación. | Demostración de preflight y política de uso en autonomía. |
| REQ-FUN-190 | Operar interruptores de palanca y giratorios. | Serie de cambios con confirmación visual. |
| REQ-FUN-200 | Operar cierre electromagnético del panel. | Secuencia completa con placa. |
| REQ-FUN-210 | Insertar conector de tipo IEC320 C14 en la toma. | Ensayo sobre réplica sin tensión. |
| REQ-FUN-220 | Ambos determinan posición y orientación; GNSS admitido con condiciones de puntuación. | Comparar pose y referencia; distinguir cálculo a bordo de datos al operador. |
| REQ-FUN-230 | Detectar marcadores y determinar posición relativa. | Errores por ángulo y distancia en los diccionarios correctos. |
| REQ-FUN-240 | Evitar colisiones con otros rovers y obstáculos. | Registro de distancia mínima y respuesta en entorno controlado. |

## Operación · 16

| ID | Referencia 2026 | Evidencia recomendada |
|---|---|---|
| REQ-OPS-010 | Radio en tiempo real con ambos sistemas durante las tareas. | Registro de latencia y disponibilidad por misión. |
| REQ-OPS-020 | Al iniciar, antena hasta 50 m del rover y hasta 20 m de la estación. | Plano de despliegue y longitudes de cable. |
| REQ-OPS-030 | Mando cableado en tránsito fuera de la zona del equipo durante la competición; radio previa solo con autorización del jurado. | Procedimiento de traslado y cambio de modo. |
| REQ-OPS-040 | Minimizar ocupación de ancho de banda. | Presupuesto por flujo y medición del total. |
| REQ-OPS-050 | No tocar controles durante el tramo que se quiere puntuar como autónomo. | Registro de entradas del operador y toma de estación. |
| REQ-OPS-060 | Parar todo movimiento en ≤1 s tras pulsar la emergencia y permanecer parado hasta el rearme. Circuito fiable que aísle baterías. | Revisar esquema y medir hasta inmovilidad física, no solo hasta la orden. |
| REQ-OPS-070 | Aterrizaje automático de emergencia o ante pérdida de conexión del dron. | Validación segura supervisada y registro de eventos. |
| REQ-OPS-080 | Luz al menos 5 s antes de cualquier actividad del rover y hasta terminarla. | Cronometrar ruedas y demás actuadores. |
| REQ-OPS-090 | Inmovilidad de rover y dron durante los primeros 5 s de señal. | Línea temporal de señal y comienzo del movimiento. |
| REQ-OPS-100 | Inicio autónomo de ambos al menos 5 s después de la orden. | Registrar orden, señal, habilitación e inicio real. |
| REQ-OPS-110 | Piloto mantiene visión directa del dron incluso en autonomía y puede intervenir. | Posición y funciones del piloto verificadas. |
| REQ-OPS-120 | Traverse: evitar realimentación visual al operador; vídeo o GNSS en estación afectan puntos. | Auditar datos enviados, incluidas imágenes de LiDAR; ver [tabla](04-final.md). |
| REQ-OPS-130 | Dron autónomo sin realimentación visual a la estación durante la ejecución; telemetría y vídeo disponibles en preflight. | Diferenciar modos y acordar con jueces cómo mantener la supervisión segura. |
| REQ-OPS-140 | Rover apto para tareas de hasta 60 min sin contar preparación. | Perfil de consumo por tarea, preparación y reserva. |
| REQ-OPS-150 | Piloto formado y certificado cuando corresponda al sistema y regulación aplicable. | Revisar credenciales, lugar, permisos y seguro. |
| REQ-OPS-160 | Estación con control de todas las funcionalidades de ambos vehículos. | Lista de funciones y comprobación individual de teleoperación. |

## Qué aportaría el mini rover

El demostrador de navegación puede generar evidencia parcial de giro, velocidad, localización, percepción, prevención de colisiones y órdenes autónomas. Registrar configuración, versión, trayectoria, distancia al objetivo, intervenciones, errores y vídeo sincronizado. Distinguir pruebas en simulador y en hardware. Repetir en el vehículo definitivo: masa, frenado, visibilidad, consumo y comportamiento en terreno no se transfieren por simple semejanza.

# Kairos · European Rover Challenge 2027

El equipo **Kairos** prepara su candidatura presencial al European Rover Challenge 2027. Este repositorio reúne la guía de postulación, el diseño de los sistemas de navegación y percepción, y las cotizaciones en Perú.

## [Guía de postulación](docs/README.md)

> **Estado al 2026-12-12:** la [zona oficial de competidores](https://roverchallenge.eu/competitor-zone/) todavía mostraba la edición 2026. La guía usa esas bases como referencia. Las fechas, los requisitos y las puntuaciones de 2027 están pendientes de confirmación.

| Si necesitas… | Consulta |
|---|---|
| Comprobar quién puede participar y qué documentos reunir | [Registro, calendario y viaje](docs/01-registro.md) |
| Preparar el informe preliminar, la declaración de radio y el vídeo | [Clasificación y rúbrica de 250 puntos](docs/02-clasificacion.md) |
| Revisar dimensiones, masa, seguridad y autonomía del rover y del dron | [Matriz de 71 requisitos técnicos](docs/03-requisitos.md) |
| Entender las tareas, los tiempos y la puntuación en campo | [Final presencial](docs/04-final.md) |
| Asignar responsables, presupuestar y seguir las entregas | [Plan de trabajo y plantillas](docs/05-plan.md) |
| Verificar un dato o actualizar la guía al publicarse las bases | [Reglamento, anexos y fuentes oficiales](docs/06-fuentes.md) |
| Definir áreas, roles, costes, hitos y trámites | [Organización, roles y gestión](docs/07-organizacion.md) |
| Consultar la Dirección General propuesta y los nueve equipos operativos | [Organigrama de Kairos](docs/08-organigrama.md) |
| Organizar sprints, responsables y convocatoria | [Planificación Kairos 2027](docs/09-plan-kairos-2027/README.md) |

## Subproyectos

Estamos en fase de **planificación e investigación**. Las pruebas de integración y las calibraciones están pendientes.

| Proyecto | Alcance | Estado |
|---|---|---|
| [Mini-rover](mini-rover/README.md) | Navegación autónoma con Raspberry Pi 4 de 8 GB, Argon ONE, LiDAR 2D, ROS 2 Jazzy, Nav2 y Gazebo Harmonic. | [Documentación](mini-rover/docs/) y simulación en borrador. Validación en Ubuntu 24.04 pendiente. |
| [Dron](drone/README.md) | Visión estéreo y medición de distancia al suelo con Raspberry Pi 5, dos Camera Module 3 y TFmini Plus. | Diseño de calibración, profundidad y nube de puntos. Cotización disponible. |
| [Rover principal](rover-principal/README.md) | Percepción del vehículo de competición: cámaras, sensores de distancia y arquitectura de visión. | Investigación de sensores y requisitos documentados. |

## Cotización general

Antes de solicitar precios, consulta el [inventario completo de San Marcos](cotizaciones/inventario-i3tic.md) y su [contraste con las 40 partidas de compra](cotizaciones/inventario-san-marcos.md). Incluyen cantidades por proyecto, posibles reutilizaciones y el saldo estimado.

La **cotización general** reúne el BOM de los tres subproyectos agrupado por
proveedor, con cantidades totales, precios, stock al 2026-11-21 y enlaces, lista
para enviar la solicitud a cada empresa:

| Documento | Para qué sirve |
|---|---|
| [`cotizaciones/bom-consolidado.md`](cotizaciones/bom-consolidado.md) | Documento principal: 40 líneas, 63 unidades y ~S/ 8.178,27 repartidos en 9 proveedores, con cantidad por proyecto (mini-rover, dron y rover principal) |
| [`cotizaciones/bom-consolidado.csv`](cotizaciones/bom-consolidado.csv) | La misma información en tabla, para filtrar o adjuntar |
| [`cotizaciones/solicitud-plantilla.md`](cotizaciones/solicitud-plantilla.md) | Correo y WhatsApp listos, más la tabla de seguimiento de respuestas |

Los precios son de catálogo web consultado el 2026-11-21 y **no autorizan compra**;
el alcance, las exclusiones y la copia de BOM que no se suma están en
[`cotizaciones/README.md`](cotizaciones/README.md).

## Diseño del rover principal

- [Investigación de sensores del rover en Perú](rover-principal/docs/01-investigacion/sensores-peru-2026-11-21.md)
- [Visión del rover grande](rover-principal/docs/01-investigacion/vision-rover-grande.md)
- [BOM de visión](rover-principal/docs/04-diseno/bom-vision.md)
- [Registro de decisiones](rover-principal/docs/00-gobierno/registro-decisiones.md)

## Cómo colaborar

Para el alcance general del ERC —rover completo, dron, ciencia y gestión— consulta [AGENTS.general.md](AGENTS.general.md). Después revisa [las reglas del repo](AGENTS.md) y el `AGENTS.md` del subproyecto en el que trabajes. La guía compartida de la competición está en [`docs/`](docs/README.md). Cada subproyecto mantiene su propio diseño, lista de materiales y registro de evidencias.

Los [procedimientos compartidos](.dsh/README.md) y sus [fuentes](.dsh/SOURCES.md) orientan la documentación y la investigación. Los comandos de validación se reservan para la fase de ejecución (sección 7 de `AGENTS.md`).

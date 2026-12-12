# AGENTS.md — Guía general del proyecto ERC

> **Proyecto:** Kairos · European Rover Challenge 2027 (candidatura presencial).
> **Ámbito:** rover completo, dron, ciencia, operaciones y gestión.
> **Fase actual:** planificación e investigación. **No se ejecuta nada.**
> **Idioma:** documentación en español; código, identificadores, topics y logs en inglés.
> **Última actualización:** 2026-12-12.
> **Repositorio canónico:** [`Kairos--ERC-xd`](https://github.com/MarioAntizana1/Kairos--ERC-xd).

Este es el punto de entrada para cualquier persona o agente que trabaje en el proyecto ERC. No sustituye los `AGENTS.md` de cada carpeta: los complementa y fija las reglas comunes. La copia de trabajo vive en la raíz del workspace como `AGENTS.md`; la versión del repositorio es `AGENTS.general.md`.

## 0. Cómo leer este archivo

1. Lee este documento completo.
2. Identifica el área o subproyecto donde vas a trabajar.
3. Lee el `AGENTS.md` de esa carpeta y el documento técnico relacionado.
4. Si hay conflicto, gana la instrucción más cercana al trabajo, salvo la política de fase (§1), que es global.

| Orden | Fuente de instrucción |
|---|---|
| 1 | Instrucción explícita del usuario |
| 2 | Política de fase de este documento (§1) |
| 3 | `AGENTS.md` de la carpeta o subproyecto |
| 4 | Este documento (resto de reglas) |
| 5 | Skills compartidas (`.dsh/skills/`) |

## 1. Política de fase: solo planificación e investigación

Esta fase es **documental**. Hasta que el usuario diga explícitamente que se abre la ejecución, rige esta regla por encima de cualquier otra rutina:

| Prohibido ahora | Permitido ahora |
|---|---|
| Ejecutar scripts, validadores, `make`, `check_docs.py`, `check_bom.py` | Leer y analizar código y documentación |
| Lanzar simulaciones, ROS 2, Gazebo, `colcon`, `ros2 launch` | Documentar, planificar, diseñar y revisar |
| Correr pruebas, medir, calibrar, generar bags o datos | Investigar fuentes (fabricantes, normativa, tiendas, estado del arte) |
| Instalar paquetes o dependencias (`pip`, `apt`, `pnpm`) | Escribir requisitos, arquitectura, ADR, riesgos, BOM y cotizaciones |
| Tocar hardware (rover, dron, Raspberry Pi, cámaras, sensores) | Diseñar el plan de pruebas, los casos y los protocolos |
| Crear carpetas de evidencia de ejecución | Diseñar el plan de proyecto, guiones de demo y FAQ del jurado |
| Abrir una terminal para “comprobar que funciona” | Editar documentos Markdown, CSV de BOM y borradores de código como propuesta |

**Regla de oro:** si algo se ejecuta, se mide o se prueba, no es de esta fase. Si una tarea lo pide, entrega el **plan** de esa ejecución —qué se haría, con qué comando, en qué entorno y qué evidencia produciría— y pregunta antes de pasar a ejecutarla.

La fase de ejecución se abre solo con autorización explícita del usuario. Hasta entonces, **nada se declara probado, aprobado, calibrado ni “funciona”**.

## 2. Qué es el proyecto

El equipo **Kairos** prepara una candidatura presencial al **European Rover Challenge 2027**. El proyecto incluye:

- **Rover completo:** chasis, suspensión, tren motriz, brazo, perforadora, energía, navegación y ciencia.
- **Dron:** plataforma aérea, visión, pilotaje y tareas de Droning.
- **Ciencia:** exploración, muestreo, Astro-Bio y análisis de muestras.
- **Operaciones:** estación base, roles de campo, entrenamiento y cumplimiento.
- **Gestión:** alcance, costes, compras, plazos, riesgos, trámites y comunicación.

El repositorio contiene hoy los primeros subproyectos: navegación autónoma, visión del dron y visión del rover. El rover completo está en fase de organización y diseño. **No confundas un subproyecto con el vehículo de competición.**

> **Referencia 2026, no reglamento 2027.** Las cifras, masas y requisitos citados en la documentación provienen de la guía basada en el ERC 2026. Las bases de 2027 aún no están publicadas; verifica antes de comprometer compras, fechas o diseños.

## 3. Mapa del workspace

| Ruta | Qué es | Estado |
|---|---|---|
| `docs/` | Guía de postulación y gestión del ERC (01–08) | Documental |
| `Kairos--ERC-xd/` | Repositorio canónico en GitHub | Activo |
| `Kairos--ERC-xd/mini-rover/` | Navegación autónoma con ROS 2 y Nav2 | Documentación y simulación en borrador |
| `Kairos--ERC-xd/drone/` | Payload de visión del dron | Documental y cotizado |
| `Kairos--ERC-xd/rover-principal/` | Visión del rover grande | Documental |
| `Kairos--ERC-xd/cotizaciones/` | BOM consolidado y proveedores | Cotización |
| `Kairos--ERC-xd/docs/` | Guía ERC y documentos 07–08 | Documental |
| `rover/`, `drone/`, `rover-principal/` en la raíz | Copias de trabajo o material de apoyo | Verificar antes de editar |

**Regla de convivencia:** trabaja desde la carpeta del subproyecto o desde el repositorio canónico. No mezcles BOM, evidencias ni decisiones de dos copias o subproyectos en el mismo documento.

## 4. Áreas y responsabilidades

| Área | Qué cubre | Documento guía |
|---|---|---|
| Dirección y gestión | Alcance, presupuesto, plazos, riesgos, compras, trámites y comunicación | [07-organizacion.md](docs/07-organizacion.md) |
| Mecánica | Chasis, estructura, suspensión, tren motriz, brazo, perforadora y airframe del dron | [08-organigrama.md](docs/08-organigrama.md) |
| Electrónica | Potencia, control, sensórica, cableado y E-stop | [08-organigrama.md](docs/08-organigrama.md) |
| Sistemas y software | Requisitos, arquitectura, ROS 2, autonomía, GCS y logs | [08-organigrama.md](docs/08-organigrama.md) |
| Telecomunicaciones | RF, Wi-Fi, vídeo, telemetría y antenas | [08-organigrama.md](docs/08-organigrama.md) |
| Ciencia | Geología, muestreo, Astro-Bio, análisis y pH/composición | [04-final.md](docs/04-final.md) |
| Dron | Plataforma, vuelo, piloto, preflight y geocerca | [04-final.md](docs/04-final.md) |
| Operaciones | GCS, roles de campo, turnos y entrenamiento | [04-final.md](docs/04-final.md) |
| Seguridad / EHS | Riesgos, baterías, química, herramientas y campo | [07-organizacion.md](docs/07-organizacion.md) |
| Calidad y V&V | Criterios, pruebas, evidencias y auditorías | [03-requisitos.md](docs/03-requisitos.md) |

Los roles, el RACI de costes y las puertas están en [07-organizacion.md](docs/07-organizacion.md). La vista funcional —mecánica, electrónica, sistemas, telecomunicaciones, gestión— está en [08-organigrama.md](docs/08-organigrama.md).

## 5. Documentos clave

| Documento | Para qué sirve |
|---|---|
| [docs/README.md](docs/README.md) | Índice de la guía de postulación |
| [01-registro.md](docs/01-registro.md) | Elegibilidad, calendario y viaje |
| [02-clasificacion.md](docs/02-clasificacion.md) | Informe preliminar, RF y vídeo |
| [03-requisitos.md](docs/03-requisitos.md) | Matriz de 71 requisitos técnicos |
| [04-final.md](docs/04-final.md) | Tareas, puntuación y operación en la final |
| [05-plan.md](docs/05-plan.md) | Plan de trabajo, presupuesto, pruebas y riesgos |
| [06-fuentes.md](docs/06-fuentes.md) | Fuentes oficiales y actualización a 2027 |
| [07-organizacion.md](docs/07-organizacion.md) | Roles, RACI, costes, puertas y trámites |
| [08-organigrama.md](docs/08-organigrama.md) | Organigrama funcional por áreas |
| `cotizaciones/bom-consolidado.md` | BOM consolidado de los tres subproyectos |
| `rover-principal/docs/00-gobierno/registro-decisiones.md` | Registro de decisiones del rover |

Antes de editar, lee el `AGENTS.md` del subproyecto correspondiente. Cada subproyecto mantiene su propio diseño, BOM, pruebas y evidencias.

## 6. Reglas de documentación y evidencia

- **Idioma:** documentación en español; código, identificadores, topics y logs en inglés.
- **Fechas:** ISO 8601 (`2026-12-12`). Carpetas de evidencia en UTC.
- **Unidades:** SI (`m`, `cm`, `kg`, `W`, `°C`). Decimal con coma en prosa, punto en CSV.
- **Formato:** Markdown, archivos `kebab-case.md`, enlaces relativos y diagramas en Mermaid.
- **Fuentes:** especificaciones del fabricante; precio y stock de la tienda, con URL y fecha. Registra la fuente en el `docs/01-investigacion/fuentes.md` del subproyecto.
- **Sin invención:** si falta un dato, escribe `> Supuesto:` y abre una pregunta. No rellenes huecos con invenciones.
- **Evidencia antes que afirmaciones:** un test que no se ejecutó no está aprobado; una calibración que no se hizo no existe; un PDF que no se descargó no se cita.
- **Estados de evidencia:** `Pendiente`, `Ejecutada`, `Aprobada`, `Fallida`, `Obsoleta`. En esta fase todo queda en `Pendiente`.
- **Trazabilidad:** requisito → fuente/dato → diseño → prueba → evidencia. Si una feature no se traza a un requisito, no entra al alcance.
- **Una fuente de verdad:** el repositorio. No dupliques BOM, evidencias ni decisiones entre copias.

## 7. Reglas de gestión

- **Roles:** cada área tiene un accountable y un suplente, aunque una persona cubra varias funciones.
- **Costes:** el líder de área estima el BOM; Compras cotiza; Finanzas consolida y añade contingencia; el PM prioriza; Dirección autoriza.
- **Compras:** sin BOM y cotización no se compromete gasto. No se compra hardware sin aprobación explícita del usuario.
- **Contingencia:** se propone 10–20 %, pendiente de decisión de Dirección.
- **Puertas:** G0 equipo y alcance, G1 requisitos, G2 diseño, G3 implementación, G4 verificación, G5 envío. En esta fase solo se documentan.
- **Riesgos:** registro con dueño, probabilidad, impacto, mitigación y disparador; revisión quincenal.
- **Trámites:** universidad, ERC, RF, GDPR, seguros, aduana, visados, DGAC/MTC y seguridad química. Se planifican con suplente y margen.
- **Cambios de alcance:** se documentan, se explica el impacto y se proponen como ADR o fase nueva. No se cambian por iniciativa propia.

## 8. Git y colaboración

- **Conventional Commits:** `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
- **Ramas:** `feat/<tema>`, `fix/<tema>`, `docs/<tema>`.
- **No se suben:** `build/`, `install/`, `log/`, bags > 50 MB, credenciales, tokens ni datos personales.
- **Commit y push:** solo cuando el usuario lo pida. No hagas commits espontáneos.
- **Cambios compartidos:** si afectan a varios subproyectos, se explican en el mensaje del commit.
- **Rastro:** actualiza el documento afectado, la trazabilidad, la bitácora y el `CHANGELOG.md` cuando corresponda.

## 9. Seguridad y privacidad

- **Rover y dron:** nada de pruebas que los muevan sin autorización, preflight y parada de emergencia accesible. En esta fase, simplemente no se ejecutan.
- **Baterías:** carga vigilada, zona ignífuga, protecciones y transporte según normativa IATA y de la aerolínea.
- **Herramientas:** gafas, guantes, extracción y bloqueo de energía cuando corresponda.
- **Química:** fichas de seguridad (SDS), ventilación, residuos y manejo de muestras.
- **Dron:** permisos de vuelo, geocerca, piloto con visión directa y failsafe.
- **Privacidad:** nada de datos personales, credenciales, claves WiFi ni tokens en el repo. No se graban personas sin consentimiento.
- **Imágenes:** anonimiza rostros y matrículas antes de publicar.

## 10. Cómo abordar una tarea

1. Identifica el área o subproyecto y lee su `AGENTS.md`, su `README.md` y el documento relacionado.
2. Formula la pregunta y el criterio de aceptación.
3. Investiga con fuentes primarias y regístralas con fecha y URL.
4. Escribe o actualiza requisitos, arquitectura, diseño, riesgo, BOM o plan de pruebas.
5. Si hace falta evidencia para decidir, **propón el experimento** (protocolo, entorno, comando y criterio) y márcalo `Pendiente`; no lo ejecutes.
6. Actualiza la trazabilidad, la bitácora y el `CHANGELOG.md` si aplica.
7. Informa de supuestos, riesgos, preguntas abiertas y qué habría que ejecutar cuando se abra la fase de pruebas.

## 11. Checklist de cierre documental

- [ ] El cambio cumple su criterio de aceptación y está enlazado a un requisito o decisión.
- [ ] Toda afirmación técnica tiene fuente o `> Supuesto:` explícito.
- [ ] Los enlaces relativos resuelven.
- [ ] La trazabilidad requisito → diseño → prueba → evidencia está actualizada en su parte documental.
- [ ] La evidencia queda `Pendiente` y se indicó qué prueba hará falta, en qué entorno y con qué criterio.
- [ ] La bitácora y el `CHANGELOG.md` reflejan el cambio cuando corresponde.
- [ ] No se ejecutó nada ni se instaló nada para llegar a este estado.
- [ ] No hay secretos, tokens ni datos personales.

## 12. Decisiones abiertas

| ID | Decisión | Impacto | Responsable | Estado |
|---|---|---|---|---|
| D-ORG-01 | Tamaño del equipo y horas semanales | Roles, suplentes y plazos | Dirección / PM | Pendiente |
| D-ORG-02 | ¿Dron completo en el alcance 2027? | 300 puntos, 5 kg y piloto | Dirección | Pendiente |
| D-ORG-03 | Presupuesto y fuente de financiación | Compras, viaje y contingencia | Dirección / Finanzas | Pendiente |
| D-ORG-04 | Sede y permisos para pruebas de campo | Plan de V&V | Operaciones / Cumplimiento | Pendiente |
| D-ORG-05 | Umbral de aprobación de compras del PM | Agilidad frente a control | Dirección / Finanzas | Pendiente |
| D-ORG-06 | Modelo de organización: líderes de subsistema o matriz pura | Responsabilidad y conflictos | Dirección | Pendiente |
| D-ORG-07 | Protocolo científico y análisis (pH, composición, Astro-Bio) | Instrumentos, masa y puntuación | Ciencia | Pendiente |
| D-ORG-08 | ¿Se autoriza compra de hardware? | Lead time y compromiso de gasto | Dirección | Pendiente |

El detalle está en [07-organizacion.md](docs/07-organizacion.md). No inventes nombres de responsables: la tabla de áreas está pendiente de completar.

## 13. Preguntas frecuentes

**¿Puedo ejecutar `make`, ROS 2, Gazebo o un validador?**
No. En esta fase no se ejecuta nada. Si crees que hace falta, explica qué validaría y espera autorización.

**¿Puedo instalar dependencias?**
No. Se documentan en `requirements-dev.txt` y se instalan cuando se abra la fase de ejecución.

**¿Puedo comprar hardware o comprometer presupuesto?**
No. Hace falta aprobación explícita del usuario. Sin BOM y cotización no se propone una compra.

**¿Puedo escribir código nuevo?**
Como propuesta o borrador dentro de un documento de diseño, sí (pseudocódigo, interfaces, firmas). No se implementa ni se ejecuta código de runtime en esta fase.

**¿Puedo investigar en internet?**
Sí. Registra cada fuente con URL, fecha y nivel de confianza.

**¿Puedo crear una carpeta de evidencia?**
No. Se diseña el protocolo y la plantilla; la evidencia se genera cuando se ejecute la prueba.

**¿Puedo decir que la simulación o el estéreo funcionan?**
No. Sin evidencia sellada y ejecutada, el estado es `Pendiente`.

**¿Puedo cambiar el alcance de un subproyecto?**
No por iniciativa propia. Documéntalo, explica el impacto y propón un ADR o una fase nueva.

## 14. Referencias

- [Guía de postulación](docs/README.md)
- [Organización, roles y gestión](docs/07-organizacion.md)
- [Organigrama por áreas](docs/08-organigrama.md)
- [Matriz de 71 requisitos](docs/03-requisitos.md)
- [Final: tareas y puntuación](docs/04-final.md)
- [Plan de trabajo y plantillas](docs/05-plan.md)
- [AGENTS.md del repo Kairos](AGENTS.md)
- [AGENTS.md del mini-rover](mini-rover/AGENTS.md)
- [AGENTS.md del dron](drone/AGENTS.md)
- [AGENTS.md del rover-principal](rover-principal/AGENTS.md)

Las fuentes externas están en [06-fuentes.md](docs/06-fuentes.md). Este documento no introduce requisitos técnicos nuevos: fija las reglas de trabajo y enlaza la documentación que los contiene.

# 02 · Cómo preparar los 250 puntos de clasificación

[Índice](README.md) · Referencia: [Rules §§3.5, 3.7, 5–6; Scoring: D_Preliminary_Report y D_Video_Material; plantillas y anuncio de 2026](06-fuentes.md).

## 1. Qué eliminaba y qué daba puntos

En 2026, si faltaba **el informe preliminar o el vídeo**, el jurado indicó que no revisó el resto de la documentación. El formulario preliminar de radio figuraba como `DSQ` si faltaba, aunque valía cero puntos. El reglamento contempló hasta cinco invitaciones discrecionales y estimó inicialmente hasta 20 plazas ajustables; el anuncio acabó enumerando 25 clasificados. No planificar en torno a una excepción.

**Objetivo interno, no umbral ERC:** 138/150 en informe y 92/100 en vídeo = 230/250. Con 120 en informe se necesitan 96,75 en vídeo solo para igualar el último resultado observado. Con 115, ni un vídeo perfecto habría alcanzado 216,75. Con cero de los 22 puntos del bloque de dron del vídeo, el techo teórico sería 228 incluso antes de descontar el diseño de dron del informe.

## 2. Informe preliminar · 150 puntos

| Rúbrica de 2026 | Puntos | Contenido básico | Para una evaluación alta |
|---|---:|---|---|
| O/PRR-010 · Matriz de cumplimiento | 25 | Completar el apéndice 3 en XLSX, estado y comentario por fila, resumen en el PDF. | Justificar cada estado con mecanismo de verificación y referencia al diseño o ensayo. Comprobar que el adjunto se puede extraer. |
| O/PRR-020 · Plan preliminar de pruebas | 25 | Cubrir cada requisito verificable por ensayo: ID, nombre, método, montaje, criterio de éxito/fallo, estado y calendario. | Indicar instrumentos, tolerancias, repeticiones, escenario adverso, datos a capturar y responsable. La calidad técnica valía 20 de 25. |
| O/PRR-030 · Diseño | 48 | Árbol de producto de rover y dron, arquitectura, seguridad y presupuestos de masa, potencia y enlace de ambos. | Comparar alternativas con cálculos y prototipos. Estructura 8, excelencia del rover 25, del dron 15. Un dron íntegramente comercial recibía 0 en esa última partida. |
| O/PRR-040 · Riesgos, problemas y oportunidades | 25 | Método, responsables, causa, impacto, probabilidad, severidad, índice, respuesta, mitigación y estado. | Mostrar los 10 riesgos de mayor índice como máximo, hasta 5 problemas y 5 oportunidades. Priorizar causas concretas, disparadores y riesgo residual. |
| O/PRR-050 · Presupuesto | 27 | Fuentes y gasto actual, partidas mayores de ambos vehículos, fabricado/comercial, gastos no técnicos. | Ligar cada partida al árbol de producto. Acreditar cotizaciones y ahorros, separar aportaciones en especie, fondos comprometidos y faltantes. |
| O/PRR-060 · RF preliminar | 0 / exclusión | Envío específico independiente. | Auditoría cruzada del hardware y de cada enlace de datos, control y vídeo. |

### Formato y entrega de los informes

- Plantillas 2026 Rev.2: inglés, PDF A4 con texto buscable, márgenes mínimos de 2,54 cm por lado, fuente mínima de 10 puntos. La plantilla final permitía 8 en tablas RIO; usar 10 si es posible. Portada: edición, equipo, proyecto, afiliación, título del informe, fecha y revisión.
- Máximo **25 páginas preliminar / 35 final**. No contar portada, índices de contenido/figuras/tablas, apéndice 3 ni RF separado. Otros anexos sí cuentan. Mantener el orden de plantilla; quitar instrucciones, ejemplos y páginas de ayuda.
- Nombres del apéndice 3: `TeamName_PreRep.pdf`, `TeamName_PreRep.xlsx`, `TeamName_FinRep.pdf`, `TeamName_FinRep.xlsx`. Sustituir `TeamName` de forma consistente. Revisar nombres vigentes del RF en el formulario nuevo.
- El preliminar penalizaba fuente incorrecta con −10 y márgenes con −5; también penalizaba exceso de páginas y nombres erróneos. Un archivo imposible de identificar podía quedar sin puntuar. Verificar el PDF exportado, no solo el documento editable.
- **Diferencia importante:** el apéndice 3 del manual pide matriz separada; la rúbrica preliminar da 6 puntos por incrustarla como XLSX en el PDF frente a 2 por separado. Preparar ambos con idéntica versión, consultar el canal de entrega y comprobar que el PDF conserva el adjunto tras exportarlo. El RF siempre va por su canal.

### Cómo declarar cumplimiento sin confundirlo con ensayos

La plantilla preliminar pedía calificar el **diseño final previsto**: `C` cumple, `PC` parcial, `NC` no cumple, `N/A` no aplica. No convertir un objetivo en un resultado experimental. Ejemplo hipotético: “C previsto: presupuesto de masa 69 kg; prototipo actual 76 kg; sustituir soporte, verificar por pesaje completo en T-04; ensayo pendiente”. Justificar cada N/A y consultar desviaciones cuanto antes. Ver [matriz técnica](03-requisitos.md).

## 3. Radiofrecuencia (RF): dos entregas y control presencial

1. Inventariar todos los sistemas de rover, dron y estación. En el apéndice 5: equipo, país, responsable, contacto, fotos de rover y estación y cantidad de sistemas. Documentar cada módulo en la pestaña que corresponda.
2. Para cada enlace: finalidad, datos, modelos y versión de software, frecuencia central, ancho de banda, modulación. Por extremo: antena, potencia de transmisión, patrón de radiación, ganancia y potencia radiada equivalente (EIRP). Comprobar unidades y pérdidas. Conservar fichas y configuración.
3. Enviar RF preliminar junto al hito preliminar por su formulario; corregir observaciones. Repetir con hardware definitivo en RF final. En §5.2 también se pedía al menos dos semanas de antelación para puntuar; respetar la fecha específica, aunque sea anterior.
4. En sede: pasar el control con estación y vehículos antes de competir, recibir asignación de canales y llevar dos tarjetas RFCC cumplimentadas por tarea para firma y entrega al juez. Consultar pruebas inalámbricas fuera de turno. Diferencias o parámetros no autorizados podían costar hasta 20 puntos por infracción y un cambio no autorizado podía descalificar.

| Referencia RF 2026, §5.2 | Restricción que se debía verificar |
|---|---|
| 2,4 GHz, rover | Solo Wi‑Fi 802.11 b/g/n, canales 1–13, un canal de 20 MHz, hasta 100 mW EIRP, SSID `ERC_TeamName`. Sin vídeo analógico ni radiocontrol convencional en esa banda para el rover. Excepción para mandos del dron. |
| 5150–5725 MHz | Wi‑Fi o AirMax, dos canales de 40 MHz, hasta 1 W EIRP; 80 MHz solo con permiso escrito. SSID `ERC_TeamName_(A/B)`. |
| 5725–5875 MHz | Dos canales de 30 MHz según el manual. Verificar normativa local y autorización. |
| Otras bandas | En 2026 se admitían redes móviles; ISM solo conforme a regulación europea, sin asumir que 915 MHz sirve. Para bandas de radioaficionado, acreditar licencia aplicable. Consultar siempre permisos y restricciones locales. |

## 4. Vídeo público · 100 puntos, máximo 10 minutos

El orden de los bloques 1–7 era obligatorio en la rúbrica. Este reparto de tiempo es sugerido. La calidad se evalúa en toda la pieza.

| Tramo propuesto | Bloque y puntos | Qué debe quedar visible |
|---|---|---|
| 0:00–0:15 | 1 · Identidad, 3 | Equipo, rover y universidad. |
| 0:15–1:00 | 2 · Equipo, 10 | Integrantes, funciones y trabajo conjunto real. |
| 1:00–1:25 | 3 · Motivación, 5 | Razón concreta para competir, problema y aprendizaje buscado. |
| 1:25–4:15 | 4 · Rover, 30 | Diseño y mando. **Toma continua:** avanzar, retroceder, girar a la derecha, luego a la izquierda y recorrer pendientes. Después, demostrar parada de emergencia en avance bajo condiciones controladas. |
| 4:15–6:35 | 5 · Dron, 22 | Diseño y control. **Toma continua:** despegue, desplazamiento en seis sentidos de los tres ejes y aterrizaje. Después, demostrar aterrizaje automático de seguridad en recinto autorizado. |
| 6:35–9:10 | 6 · Herramientas, 15 | Manipulador operando, muestreo superficial y profundo, recipientes, pinza y demás útiles. Mostrar el resultado de cada operación. |
| Hasta 9:30 | 7 · Calidad, 15 | Cierre breve. Audio claro, rotulación en inglés, escala visible y edición que conserve la continuidad. |

Las maniobras de seguridad podían ir en otra toma, siempre después de la secuencia correspondiente. Penalizaciones: −5 por cada secuencia incumplida, −30 por manipulación para eludir requisitos, −10 por duración. Un elemento fuera de lugar podía no ser puntuado.

**Antes de enviar:** cronometrar el archivo final, revisar con la rúbrica y anotar minuto/segundo de cada criterio. Conservar originales. Diferenciar simulación, demostrador y vehículo de competición. Probar el enlace en sesión privada sin permisos, publicar en servicio accesible y enviar la URL por el formulario oficial; subirlo sin enviar el enlace no completa el trámite.

# San Marcos · Inventario frente a la lista de compra de Kairos

**Corte documental: 2026-12-12** · [Cotizaciones](README.md) · [Lista de materiales por proyecto](bom-consolidado.csv) · [Guía ERC](../docs/README.md)

**Primera gestión con I3TIC:** solicitar disponibilidad de la Raspberry Pi 5 de 8 GB para el dron y de dos BTS7960 y un XL4005 para el mini-rover. Esas cuatro unidades coinciden por modelo y podrían evitar **S/ 864,59** en compras. Después, confirmar la variante de las dos cámaras y la identificación de las celdas: otras dos partidas por S/ 432,00.

## 1. Cuánto quedaría por cotizar

| Proyecto | Unidades solicitadas | Coinciden por modelo | Saldo por resolver | Base (S/) | Reducción potencial (S/) | Saldo estimado (S/) |
|---|---:|---:|---:|---:|---:|---:|
| Mini-rover (MR) | 38 | 3 | 35 | 2.542,88 | 96,59 | 2.446,29 |
| Dron: percepción (DR) | 17 | 1 | 16 | 1.719,39 | 768,00 | 951,39 |
| Rover principal: visión (RP) | 8 | 0 | 8 | 3.916,00 | 0,00 | 3.916,00 |
| **Total** | **63** | **4** | **59** | **8.178,27** | **864,59** | **7.313,68** |

El saldo incluye artículos pendientes de identificar. Si también se aceptan las dos cámaras y ocho celdas, bajaría a **S/ 6.881,68**. No se han descontado herramientas, sustituciones, accesorios sin identificar ni bienes que ya estaban fuera del presupuesto. Los precios son referencias del consolidado, no ofertas actuales. Las unidades incluyen juegos y lotes.

**Fuentes y criterio**

- **F-01:** `Resultados.csv`, inventario local de San Marcos, I3TIC, facilitado por el equipo. 84 registros sin cabecera, IDs 6–89. Se interpretan como ID, descripción, categoría, dependencia y cantidad. Los IDs que siguen son la primera columna, no el número de fila. No consta fecha de recuento, estado, disponibilidad para préstamo ni unidad de medida de todos los consumibles. Lista completa en [inventario-i3tic.md](inventario-i3tic.md).
- **F-02:** [BOM consolidado](bom-consolidado.csv) y [alcance, precios y exclusiones](bom-consolidado.md), versión del repositorio `a6aedb3`. Se comparan sus 40 partidas, no todos los componentes de los vehículos completos. El kit de dron no aparece desglosado en F-01.
- **Criterio:** descontar en el escenario base solo coincidencias de modelo y cantidad, sujetas a disponibilidad y aceptación técnica. No contar un componente dos veces. «Sin identificar» significa que el CSV no acredita la pieza, no que falte físicamente en la universidad. Verificación física y asignación: **pendientes**.

## 2. Contraste de las 40 partidas

El número sigue el orden del CSV de compras, sin cabecera ni fila TOTAL. Las cantidades de la columna «Saldo» solo descuentan las cuatro unidades del escenario base.

### Coincidencias de modelo

| N.º | Necesidad | Inventario F-01 | Asignación propuesta | Saldo | Valor descontable |
|---|---|---|---|---:|---:|
| 05 | XL4005 5 A: MR 2, DR 1 | ID 77: 1 XL4005 DSN5000 | MR 1; si se prioriza DR, cambiar el reparto, no el total | 2 | S/ 6,59 |
| 13 | Raspberry Pi 5 8 GB: DR 1 | ID 34: 1 | DR 1; no contar también la de 16 GB | 0 | S/ 768,00 |
| 25 | BTS7960 43 A: MR 2 | ID 63: 4 | MR 2; quedan 2 sin asignar | 0 | S/ 90,00 |

### Posibles coincidencias: revisar antes de pedir

| N.º | Necesidad | Inventario F-01 | Qué falta confirmar | Saldo |
|---|---|---|---|---:|
| 08 | Parada de emergencia enclavada 660 V 10 A: MR 1 | ID 89: 2 botones AC660V 10A | Enclavamiento, rearme, contactos y compatibilidad con el circuito real. Los pulsadores de arranque ID 78 no cuentan. | 1 |
| 14 | Camera Module 3 Standard IMX708: DR 2 | ID 32: 2 Module 3 | Referencia de ambas, óptica Standard, filtro y compatibilidad del par. Revisar cables por separado. | 2 |
| 16 | EVE INR18650/35V 3500 mAh: MR 8 | ID 52: 111 celdas 18650 3500 mAh | Fabricante, modelo, procedencia, estado y aptitud según el responsable eléctrico. La capacidad declarada no acredita equivalencia. | 8 |
| 18 | Tira de níquel de 1 m: MR 1 | ID 69: 1 rollo | Material, sección y longitud útil. | 1 |
| 19 | Separadores 3×1 para 18650: MR 4 | ID 68: 1 base separadora | Geometría y piezas por juego; una base no equivale necesariamente a cuatro separadores. | 4 |
| 20 | Pareja XT60: MR 1 | ID 67: 1 set macho/hembra | Tipo y número de pares. Si se usa aquí, descontarlo del lote antes de asignar arneses. | 1 |
| 21 | Portafusible en línea mini cuchilla: MR 1 | ID 66: 1 mini; ID 75: 1 grande 12 AWG | Formato y capacidad. Resolver primero la discrepancia del consolidado entre soporte de 12 A y fusible por recalcular. | 1 |

### Material parcial: conservar el presupuesto del lote hasta desglosarlo

| N.º | Necesidad | Inventario F-01 | Pendiente | Saldo |
|---|---|---|---|---:|
| 10 | Dupont, JST y termorretráctil: DR 1 lote | IDs 56, 67: multiconductor y conectores | Identificar terminales, cantidad y aislantes. | 1 |
| 22 | Arnés del pack: MR 1 lote | IDs 48, 49, 56: cables | Verificar sección, aislamiento y longitud; no constan todos los elementos de protección. | 1 |
| 32 | XT60/XT30 y 14–18 AWG: MR 1 lote | ID 49: 12 de cable «18»; ID 67: 1 set | Confirmar calibre, unidad y conectores. | 1 |
| 33 | XT60/XT30, 18–20 AWG y fusible: DR 1 lote | IDs 48 y 49: 12 de cada tipo; ID 67 | Medir el remanente tras MR; no asumir metros ni fusible incluido. | 1 |
| 36 | Repuestos eléctricos: MR 1 lote | IDs 48, 49, 56, 67 | Solo asignar sobrantes reales; faltan referencias de fusibles. | 1 |
| 37 | Repuestos eléctricos: DR 1 lote | ID 54: 1 lote de repuestos de dron | Inventariar contenido antes de descontar cables, conectores o fusibles. | 1 |
| 40 | Ventilador, rejilla y espuma: MR 1 lote | ID 25: 3 × 12038HCL; ID 26: 2 × DBTA0420B2U | Comprobar tamaño, alimentación y fijación; no constan rejilla y espuma. | 1 |

### Sin coincidencia suficiente: mantener en la solicitud de cotización

| N.º | Partida | Reparto | Contraste con F-01 | Saldo |
|---|---|---|---|---:|
| 01 | RPLIDAR A1M8-R6 360° | MR 1, RP 2 | Sin escáner equivalente identificado. | 3 |
| 02 | TFmini Plus 12 m | MR 1, DR 1, RP 2 | ID 12: 1 VL53L0X V2; no acredita el modelo solicitado. | 4 |
| 03 | FIT0185 12 V con encoder | MR 2 | ID 18: 6 motores 10F125 sin encoder. | 2 |
| 04 | FPC 22–15 de 300 mm | DR 2 | Revisar accesorios del ID 32; no figuran por separado. | 2 |
| 06 | INA219 I²C | MR 1 | ID 33: 2 WCS1600, referencia distinta. | 1 |
| 07 | Surtido de fusibles de vidrio | MR 1 | IDs 66 y 75 son soportes, no fusibles. | 1 |
| 09 | Condensador 1000 µF de baja ESR | DR 1 | Sin identificar. | 1 |
| 11 | Elgato Facecam 4K | RP 2 | Las cámaras Raspberry del inventario no son estas cámaras USB. | 2 |
| 12 | Logitech Brio 4K | MR 1 | ID 23 es un mando Logitech; ID 15 es una Pi Camera V2.1. | 1 |
| 15 | Active Cooler oficial Pi 5 | DR 1 | Los ventiladores de los IDs 25 y 26 no acreditan este conjunto. | 1 |
| 17 | BMS 2S 25 A | MR 1 | Sin identificar; tampoco consta como parte del ID 52. | 1 |
| 23 | microSD 64 GB A2 | MR 1, DR 1 | ID 37: 1 de 32 GB, clase no indicada. | 2 |
| 24 | Desconectador de batería 12–48 V | MR 1 | No equivale a los pulsadores de los IDs 78 y 89. | 1 |
| 26 | Aisladores de vibración M3 | DR 1 lote | Revisar kit ID 53; sin detalle. | 1 |
| 27 | Tornillería e insertos M2,5/M3 | DR 1 lote | Sin detalle en kit ni repuestos. | 1 |
| 28 | Tornillería M3/M4 y tuercas en T | MR 1 lote | ID 62: 2 varillas roscadas, no el juego solicitado. | 1 |
| 29 | IMU BNO085 | MR 1 | ID 35: 2 BNO055; IDs 11 y 13: magnetómetro y MPU-6050. Sustitución pendiente de diseño. | 1 |
| 30 | Cargador TP5100-84 | MR 1 | No aparece un cargador de ese modelo. | 1 |
| 31 | Elevador 400 W 15 A | MR 1 | ID 86: 4 XL6009; sin equivalencia de potencia acreditada. | 1 |
| 34 | Barra de aluminio y soportes de visión | RP 1 conjunto | ID 70: barra VCL4140; no corresponde al conjunto de aluminio. | 1 |
| 35 | Cables y concentrador USB 3.0 | RP 1 lote | Sin identificar. | 1 |
| 38 | USB-C corto con ferrita | DR 1 | Sin identificar. | 1 |
| 39 | Almohadilla térmica, espuma y velcro | DR 1 lote | Sin identificar. | 1 |

## 3. Recursos locales que el presupuesto ya excluía

| Recurso | Qué consta en San Marcos | Decisión pendiente |
|---|---|---|
| Base del mini-rover | ID 7: 1 Raspberry Pi 4 Model B; ID 6: 1 Argon ONE Pi 4 | Confirmar 8 GB y carcasa V2. La carcasa genérica ID 36 no confirma la revisión. |
| Energía solar | ID 20: 4 paneles HFK de 6 V | Coinciden cantidad y tensión declarada. Verificar especificación y disponibilidad para los dos previstos. |
| Soldadura por puntos | ID 30: 1 soldador | Consultar acceso y personal habilitado. Ya estaba fuera de la compra base. |
| Estructura y fabricación | No se identifican perfiles V-Slot ni servicio de impresión 3D en el CSV | Confirmar con el taller. Una prestación local puede no figurar en el inventario de bienes. |

## 4. Otros recursos aprovechables fuera de las 40 partidas

| Área | Registros F-01 | Uso a estudiar |
|---|---|---|
| Cómputo y control | IDs 24 y 31: 1 Pi 5 de 16 GB y 2 Jetson Orin Nano de 8 GB; 8, 19 y 87: Arduino Uno y dos variantes ESP32 | Cómputo de visión o prototipos. No son ahorro adicional sobre la Pi 5 ya contabilizada. |
| Dron | IDs 53 y 54: kit y repuestos; 22: LiPo 11,1 V 2200 mAh | Solicitar lista de piezas, estado y masa. La lista de compra solo cubre la carga de percepción, no acredita una aeronave completa. |
| Mecanismos | IDs 9, 10, 16–18, 27–29, 39–42, 55, 57, 62, 64 y 70–74 | Motores, controladores, servos, rodamientos y materiales para estudiar mecanismos. Definir par, recorrido y masa antes de asignarlos. |
| Operación y comunicaciones | IDs 23, 38, 51, 76, 84 y 85 | Mandos, red y GPS para evaluar la estación y la navegación. Documentar el modelo del adaptador antes de incluirlo en RF. |
| Banco y taller | IDs 14, 43–47, 50, 79–83 y 88 | Reguladores, herramientas, protección, extensiones, pantallas, borneras y cables de banco. |
| Logística | IDs 21, 58–61 y 65 | Sin partida técnica equivalente. No imputar a componentes ni descontar del presupuesto. |

## 5. Orden de trabajo propuesto

1. **Almacén:** confirmar préstamo, cantidad libre, condición y responsable para IDs 34, 63 y 77. Asignar el único XL4005 a un solo proyecto. Si no se presta una unidad, devolver su importe a la cotización.
2. **Percepción y energía:** obtener referencias completas de IDs 32 y 52; revisar también IDs 6, 7, 66–69 y 89. Desglosar los kits 53 y 54 y medir el cable disponible antes de dividirlo.
3. **Cotizaciones:** priorizar los 3 RPLIDAR, 4 TFmini Plus y 2 Elgato. Suman **S/ 4.776,00** del saldo. Ninguno tiene coincidencia de modelo en el inventario.
4. **Sistemas:** contrastar las capacidades del [ERC](../docs/03-requisitos.md) todavía sin lista de materiales completa: plataforma aérea, manipulador, muestreo, pesaje y seguridad del vehículo final. No incluir esos costes en el saldo anterior sin un diseño aprobado.

Para actualizar: registrar por ID la cantidad prestable, asignada a MR/DR/RP, remanente, fecha y referencia confirmada. Recalcular cada saldo como `máx(0, necesidad − unidades aceptadas y asignadas)` y multiplicar por el precio unitario de la misma partida.

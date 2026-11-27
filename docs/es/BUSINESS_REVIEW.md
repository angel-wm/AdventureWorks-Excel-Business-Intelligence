# Qué permite concluir la muestra

[English version](../BUSINESS_REVIEW.md) · [Inicio en español](../../README.es.md)

¿Cómo difieren el volumen de pedidos y las compras repetidas según la forma de ingreso del pedido y la población de clientes?

El informe usa siete archivos OLTP fijados y las líneas elegibles de pedidos enviados del **30 de mayo de 2022 al 29 de junio de 2025**. La recencia se mide al 29 de junio de 2025. Las tablas corresponden a esta muestra fija. Puedes reproducirlas con la [guía de entrega](HANDOFF.md) y consultar los [resultados conservados](../validation/results/2026-11-08-checks.json).

## Forma de ingreso del pedido

`OnlineOrderFlag` indica quién ingresó el pedido. Por sí solo, el campo no permite clasificar revendedores ni tipos de cliente. [Definición oficial](https://github.com/microsoft/sql-server-samples/blob/8fe3fd0c9a825fef3ae6d601e97537b612d7b214/samples/databases/adventure-works/oltp-install-script/instawdb.sql#L6420).

| Ingreso | Pedidos enviados con líneas | Unidades | Importe de origen, moneda sin confirmar |
| --- | ---: | ---: | ---: |
| Vendedor (0) | 3.806 | 214.516 | 80.487.704,18 |
| Cliente en línea (1) | 27.659 | 60.398 | 29.358.677,22 |
| Total | 31.465 | 274.914 | 109.846.381,40 |

Los clientes ingresaron en línea el **87,9 % de los pedidos**. Los pedidos ingresados por vendedores concentraron el **78,0 % de las unidades**. Para dimensionar la gestión de pedidos y la preparación de envíos, conviene usar ambas medidas e investigar la composición de clientes y productos antes de cambiar la inversión por canal. La muestra por sí sola no establece causalidad ni rentabilidad. La comparación por importes sigue sujeta a la [decisión sobre moneda](DECISIONS.md).

## Años completos comparables

| Año calendario | Pedidos enviados con líneas | Unidades |
| --- | ---: | ---: |
| 2023 | 3.830 | 66.441 |
| 2024 | 14.244 | 131.936 |
| Variación | +271,9 % | +98,6 % |

Los pedidos crecieron más rápido que las unidades. Esto motiva investigar el tamaño de pedido y la composición de clientes y productos. Se excluyen 2022 y 2025 porque son años parciales. Los meses en los extremos de la muestra y las selecciones de fechas también pueden ser parciales. La comparación mide volumen.

## Poblaciones de clientes

Cada cliente elegible se cuenta una vez por `CustomerID`. Un `StoreID` presente prevalece sobre el contacto vinculado. Un cliente individual tiene `PersonID` y carece de `StoreID`.

| Grupo | Clientes observados | Clientes con dos o más pedidos | Proporción | Mediana de pedidos | Mediana de recencia en días |
| --- | ---: | ---: | ---: | ---: | ---: |
| Individual | 18.484 | 6.865 | 37,1 % | 1 | 168 |
| Vinculado a tienda | 635 | 605 | 95,3 % | 4 | 91 |

La proporción divide clientes con compras repetidas entre clientes compradores del mismo grupo dentro de la ventana fija. Historias de exposición y relaciones comerciales distintas podrían contribuir, pero esas hipótesis quedan sin probar. Estas proporciones se limitan a la ventana observada.

Los clientes vinculados a tiendas representan el **3,3 % de la población** y el **45,3 % del segmento global Champions** (437 de 964). La composición importa al interpretar la puntuación. Se conservan las bandas globales como descripción de la muestra y se separan los grupos al discutir acciones. El informe propone investigar oportunidades de seguimiento entre clientes individuales con un solo pedido y, por separado, necesidades de atención de cuentas de tiendas.

## Escenario de precios

Elige categoría, territorio y fechas en `DashboardSales`. La base de `SalesScenario` sigue esa selección. Un alza del 10 % seguida de un descuento adicional del 5 % aplica el multiplicador **1,045** y da **+4,5 %** a volumen constante. El cálculo no estima demanda, elasticidad, margen, impuestos, flete ni devoluciones. Restablece ambos supuestos a cero y quita los filtros al terminar. [Evidencias de validación](VALIDATION_EVIDENCE.md).

## Evidencia e interpretación

El asistente reconstruyó los valores RFM y las cohortes a partir de encabezados, líneas y dimensiones con `scripts/verify.py`. También comprobó pedidos, unidades y compras repetidas con una agregación separada en SQLite. Ambas ejecuciones fueron del asistente del proyecto.

Los importes se conservan tal como figuran en la fuente y el redondeo se aplica al mostrarlos. La interpretación operativa se apoya en pedidos, unidades y frecuencias dentro de cada población. [Decisiones de alcance](DECISIONS.md).

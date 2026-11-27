# Catálogo de indicadores entregados

[English version](../KPI_CATALOG.md) · [Inicio en español](../../README.es.md)

## Pedidos elegibles

El análisis principal filtra `SalesOrderHeader.Status = 5` (enviado) y usa `OrderDate`. La muestra abarca desde el 30 de mayo de 2022 hasta el 29 de junio de 2025. Los meses extremos y las selecciones de fecha pueden ser parciales. Compara periodos completos cuando estudies variaciones. El estado de envío por sí solo no confirma el cobro ni el reconocimiento contable.

## Ventas y pedidos

| Indicador | Cálculo y alcance |
| --- | --- |
| Ventas enviadas (`Shipped Sales`) | Suma de `SalesOrderDetail.LineTotal` de las líneas elegibles |
| Pedidos enviados (`Shipped Orders`) | Recuento distinto de `SalesOrderID` en las líneas elegibles |
| Unidades enviadas (`Shipped Units`) | Suma de `OrderQty` de las líneas elegibles |
| Valor promedio por pedido (`Shipped AOV`) | Ventas enviadas divididas entre pedidos enviados |
| Clientes compradores | Recuento distinto de `CustomerID` elegible en la población RFM |
| Compras repetidas | Clientes con al menos dos pedidos divididos entre compradores de la misma cohorte y ventana. Se calcula en el informe comercial |
| Crecimiento de volumen anual | Unidades o pedidos del año completo divididos por el valor del año anterior, menos uno. El informe compara 2024 con 2023 |

Al filtrar por categoría, el promedio usa las ventas de las líneas de esa categoría divididas entre los pedidos que contienen esas líneas. Un pedido puede aparecer en varias categorías, por lo que sumar sus recuentos puede duplicarlo.

`LineTotal` representa el importe descontado de la línea. `TotalDue` está a nivel de encabezado y puede incluir impuestos y flete. Se muestran dos decimales después de sumar, sin redondear cada línea. El modelo usa coma flotante y se compara con una agregación decimal usando una tolerancia absoluta inferior a 0,005.

Las ventas enviadas excluyen ajustes de devoluciones y reembolsos. Este límite se traslada al valor promedio, al importe RFM y al escenario. El propietario aceptó conservar los importes originales sin conversión y con moneda sin confirmar el 8 de noviembre de 2026. Su comparabilidad monetaria sigue sin establecerse. [Decisiones de alcance](DECISIONS.md).

## Clientes y RFM

Para cada `CustomerID`, se considera la ventana fija del **30 de mayo de 2022 al 29 de junio de 2025** y se mide al **29 de junio de 2025**.

- **Recencia.** Días desde el último pedido elegible observado.
- **Frecuencia.** Cantidad de pedidos elegibles distintos.
- **Valor monetario.** Suma descontada de las líneas elegibles.

La primera compra observada puede ser posterior a la primera transacción real. La categoría cambia las líneas y pedidos elegibles sin cambiar las bandas globales. El segmento acota la población resultante. `All` retira esa restricción. `RFMGuide` documenta bandas, empates y prioridades. [Evidencia de puntuación](../validation/2026-11-07-awbi-16-rfm-segments.md).

| Indicador del panel | Cálculo |
| --- | --- |
| Clientes observados | Recuento de IDs numéricos en la población seleccionada |
| Mediana de recencia | Mediana de días de recencia por cliente |
| Mediana de pedidos | Mediana de recuentos distintos de pedidos por cliente |
| Mediana de ventas por cliente | Mediana de los importes sin redondear, mostrada con dos decimales |

Los cuatro gráficos cuentan clientes por segmento, banda de recencia, banda de pedidos y banda de ventas. Para asignar la banda monetaria sí se redondea el total por cliente a dos decimales. Una selección sin coincidencias muestra cero clientes, medianas no disponibles y recuentos de gráfico en cero. Un fallo de estructura de origen tiene su propio tratamiento. Se conciliaron las 30 combinaciones expuestas de categoría y segmento y la categoría vacía. [Validación de paneles](../validation/2026-11-08-dashboards.md).

Las bandas combinadas describen la muestra. Para hablar de acciones comerciales, evalúa por separado las [cohortes de personas y tiendas](BUSINESS_REVIEW.md#poblaciones-de-clientes).

## Indicadores opcionales y escenario

Se excluyó el crecimiento monetario mensual por periodos parciales y comparabilidad de moneda pendiente. Los desgloses por categoría y territorio forman parte del panel, con la misma salvedad sobre importes. Una cuota de ventas separada requeriría validar su denominador. Un descuento ponderado dividiría la diferencia entre valores sin descuento y descontados por el valor sin descuento. Ese indicador queda fuera del alcance entregado.

El costo estándar actual puede diferir del vigente al momento de una venta histórica. Por ese motivo se excluyó el margen histórico. Un análisis futuro necesita asignar como máximo un costo efectivo a cada línea. El escenario aplica precio y descuento a volumen constante. La forma de ingreso (`OnlineOrderFlag`) se analiza en el [informe comercial](BUSINESS_REVIEW.md), a partir de los archivos fijados.

Concilia ventas, unidades, pedidos y clientes con el mismo filtro de origen. Comprueba que los desgloses preserven los totales e incluyan miembros desconocidos y contrasta el RFM con pedidos concretos. [Plan de validación](VALIDATION_PLAN.md).

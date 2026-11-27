# Decisiones de alcance y límites aceptados

[English version](../DECISIONS.md) · [Inicio en español](../../README.es.md)

## Moneda

El propietario aceptó el **8 de noviembre de 2026** conservar los importes originales sin conversión y con moneda sin confirmar. Se cerró la investigación para este alcance. Nueva evidencia de origen podría reabrir la interpretación.

El esquema OLTP fijado describe precios, subtotales y referencias de tipo de cambio sin identificar la moneda almacenada en las ventas ni el significado de un `CurrencyRateID` ausente. El tipo `money` de SQL Server almacena una cifra sin código de moneda. El modelo de ejemplo para DAX que declara USD pertenece a otra variante de AdventureWorks. La [investigación en inglés](../DECISIONS.md#currency) reúne las fuentes oficiales.

En una comprobación histórica, 13.976 de 31.465 encabezados tenían `CurrencyRateID` y 17.489 carecían de él. Los IDs apuntaban a 2.514 registros distintos de `CurrencyRate.csv`, con USD como origen y AUD, CAD, FRF, GBP, DEM o EUR como destino. El verificador actual de siete archivos no vuelve a comprobar esa tabla.

La conciliación confirma la aritmética de origen. La moneda y su comparabilidad siguen sin establecerse para ventas, valor promedio por pedido, puntajes monetarios de RFM y escenario. El territorio y la ausencia de un ID de cambio no bastan para asignar una moneda.

## Forma de ingreso y población de clientes

`OnlineOrderFlag` vale 0 cuando el vendedor ingresa el pedido y 1 cuando lo ingresa el cliente en línea. El campo describe el ingreso y por sí solo no identifica revendedores ni determina causalidad. La comparación reproducible está en el [informe comercial](BUSINESS_REVIEW.md#forma-de-ingreso-del-pedido).

La clasificación aplica a `CustomerID`. Si hay `StoreID`, el cliente se vincula a una tienda aunque tenga contacto personal. Si solo hay `PersonID`, se clasifica como cliente individual. Si faltan ambos, se clasifica como desconocido. Las bandas de RFM global se mantienen para describir la muestra. El informe separa las poblaciones antes de plantear acciones. Una puntuación específica por grupo requeriría objetivos y validación propios. [Comparación de poblaciones](BUSINESS_REVIEW.md#poblaciones-de-clientes).

## Alcance de los indicadores

| Indicador | Decisión |
| --- | --- |
| Ventas, unidades, pedidos y valor promedio | Entregados para líneas elegibles de pedidos enviados |
| Compradores y RFM | Entregados con ventana fija y filtros de categoría y segmento |
| Compras repetidas y crecimiento anual de volumen | Entregados en el informe para las cohortes y años completos definidos |
| Crecimiento monetario mensual | Excluido por periodos parciales y moneda sin confirmar |
| Cuota de ventas | Los desgloses existentes cubren el requisito de comparación, con salvedad sobre moneda |
| Descuento ponderado | Fuera del alcance acordado. El escenario cubre el efecto aritmético del descuento |
| Beneficio y margen históricos | Excluidos por falta de un método validado de costos históricos |
| Devoluciones y reembolsos | Los importes de líneas enviadas quedan antes de esos ajustes. No se incluyó una fuente y regla de correspondencia |

[Catálogo de indicadores](KPI_CATALOG.md).

## Límites de verificación

La aceptación de la cuarta fase documenta la salvedad sobre moneda, la prueba de actualización en otro equipo que se declinó y la cobertura limitada de fuentes, esquemas y filtros. Se comprobaron la fuente original y un traslado local de carpeta. Quedaron fuera rutas en la nube, cambios arbitrarios de origen y combinaciones más amplias de filtros. El propietario informó que revisó el libro. El asistente ejecutó la mayoría de las comprobaciones técnicas y las conciliaciones de origen. [AWBI-5](https://angel231995.atlassian.net/browse/AWBI-5) y [plan de validación](VALIDATION_PLAN.md).

## Publicación

El propietario autorizó la publicación el 8 de noviembre de 2026. El libro con las 14 correcciones de auditoría se publicó en `431284ac4cfd255a8082a36b88cff1951f0d61a8`. El propietario aceptó los metadatos de usuario y ruta detectados por la revisión histórica. Esa revisión abarcó un conjunto acotado de elementos. [Entrega](HANDOFF.md), [estado](CURRENT_STATE.md) y [revisión de metadatos](../validation/2026-11-07-audit-remediation.md).

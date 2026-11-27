# Arquitectura del libro

[English version](../ARCHITECTURE.md) · [Inicio en español](../../README.es.md)

Power Query carga siete tablas de origen en hojas y en el modelo de datos de Excel. Seis relaciones activas conectan las tablas. Otras dos consultas, `KeyChecks` y `SourceChecks`, alimentan los controles de claves y de procedencia. Las medidas y tablas dinámicas alimentan los paneles de ventas y clientes, las comparaciones por categoría y territorio y el escenario comercial. La validación local cubre las configuraciones detalladas en el [índice de evidencias](VALIDATION_EVIDENCE.md).

## Modelo lógico

La unidad de análisis de ventas es una línea de `SalesOrderDetail`. El encabezado aporta atributos compartidos por todas las líneas del pedido. Sumar importes del encabezado después de repetirlos en el detalle inflaría los totales.

![Modelo en Power Pivot con siete tablas y sus relaciones](../images/sales-data-model.png)

La captura es del 6 de noviembre de 2026. Incluye medidas históricas de diagnóstico. Las medidas entregadas se describen en el [catálogo de indicadores](KPI_CATALOG.md).

| Entidad | Clave o unidad | Función |
| --- | --- | --- |
| Hecho de ventas | `SalesOrderID` + `SalesOrderDetailID` | Importes, unidades, producto y vínculo al pedido |
| Encabezado | `SalesOrderID` | Fecha, cliente, territorio, forma de ingreso y estado |
| Producto | `ProductID` | Atributos, subcategoría y categoría |
| Cliente | `CustomerID` | Comportamiento y segmentación de personas y tiendas |
| Territorio | `TerritoryID` | Análisis geográfico |
| Fecha de pedido | `SalesOrderHeader.OrderDate` | Tendencia mensual y filtros de fecha |
| Supuestos | Celdas del escenario | Cambios hipotéticos de precio y descuento |

Mantén los archivos originales, comprueba tipos, claves y fechas, y concilia las uniones para evitar multiplicar líneas o importes. Define el tratamiento de descuentos, devoluciones y moneda antes de interpretar un gráfico. El margen histórico queda sujeto a un método de costos históricos validado. [Mapa de fuentes](SOURCE_MAP.md) y [decisiones de alcance](DECISIONS.md).

## Organización del libro

- `DashboardSales` muestra métricas de pedidos enviados, tendencia mensual y desgloses.
- `DashboardCustomers` muestra distribuciones y segmentos RFM en una ventana fija.
- `SalesScenario` aplica supuestos de precio y descuento a volumen constante.
- `SalesByDate`, `CustomerRFM` y `RFMGuide` detallan resultados y puntuación.
- `Validation` y `KeyChecks` concilian totales, orígenes, claves y uniones.
- `DashboardData`, `SourceConfig` y las siete hojas de origen sostienen los paneles y la actualización.

Hay 20 hojas, 17 visibles. Las vistas históricas `SalesOverview`, `SalesMonthly` y `CustomerOverview` están ocultas y conservan dependencias activas. La forma de ingreso del pedido se analiza en el [informe comercial](BUSINESS_REVIEW.md). La [guía de entrega](HANDOFF.md) ubica los controles.

Excel MCP creó y actualizó consultas, relaciones y tablas dinámicas de validación. La evaluación directa de DAX y DMV encontró un proveedor sin registrar. La [guía del flujo con IA](AI_WORKFLOW.md) documenta las operaciones y sus límites.

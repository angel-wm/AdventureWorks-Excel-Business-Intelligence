# Mapa de fuentes de AdventureWorks OLTP

[English version](../SOURCE_MAP.md) · [Inicio en español](../../README.es.md)

Se seleccionaron y perfilaron siete archivos de la [revisión oficial fijada](https://github.com/microsoft/sql-server-samples/tree/8fe3fd0c9a825fef3ae6d601e97537b612d7b214/samples/databases/adventure-works/oltp-install-script). Son archivos posicionales separados por tabuladores y sin encabezados. Comprueba el esquema con `instawdb.sql` y conserva los tipos, delimitadores y valores nulos de esa versión. El [registro de carga inicial](../validation/2026-11-06-initial-sales-load.md) conserva huellas y recuentos de campos.

## Relaciones

| Origen → destino | Clave | Cardinalidad |
| --- | --- | --- |
| `SalesOrderDetail` → `SalesOrderHeader` | `SalesOrderID` | Varias líneas por pedido |
| `SalesOrderDetail` → `Product` | `ProductID` | Varias líneas por producto |
| `SalesOrderHeader` → `Customer` | `CustomerID` | Varios pedidos por cliente |
| `SalesOrderHeader` → `SalesTerritory` | `TerritoryID` | Varios pedidos por territorio |
| `Product` → `ProductSubcategory` | `ProductSubcategoryID` | Varios productos por subcategoría opcional |
| `ProductSubcategory` → `ProductCategory` | `ProductCategoryID` | Varias subcategorías por categoría |

Las comprobaciones de origen encontraron correspondencia para todas las referencias con valor. Los 209 productos sin subcategoría requieren un grupo desconocido si aparecen posteriormente en ventas. La [validación del modelo](../validation/2026-11-06-model-relationships.md) comprueba las relaciones del libro.

## Selección y fuentes opcionales

Las líneas aportan cantidad, precio e importe. Los encabezados aportan fecha, cliente, territorio y estado. Las tablas de producto definen la jerarquía comercial, `Customer` identifica el vínculo con personas o tiendas, y `SalesTerritory` aporta el territorio a nivel de pedido.

| Fuente opcional | Uso potencial y comprobación |
| --- | --- |
| `Person`, `Store` | Atributos del cliente, previa validación de cardinalidad |
| `ProductCostHistory` | Margen histórico si se validan intervalos y aplicabilidad |
| `ProductListPriceHistory` | Historial de precios con control de fechas, huecos y descuentos |
| `SpecialOffer` | Promociones tras comprobar la granularidad y la unión |
| `SalesOrderHeaderSalesReason`, `SalesReason` | Motivos de venta mediante una relación muchos a muchos que preserve los totales |

Fabricación, inventario, compras, historial de transacciones y recursos humanos quedaron fuera del alcance comercial inicial.

Se eligieron los archivos oficiales con Power Query para evitar una dependencia de SQL Server. SQL Server queda como alternativa si se necesita el esquema nativo y se puede reproducir la conexión. La ruta relativa al libro se probó localmente. Para reproducir los controles, registra revisión, URL, huellas, estructura, recuentos, intervalo de fechas, unicidad de claves, referencias faltantes y cardinalidades. Consulta la [preparación de datos](DATA_SETUP.md) y el [plan de validación](VALIDATION_PLAN.md).

Los siete archivos bastan para el verificador y el análisis comercial. Los criterios de forma de ingreso, grupo de cliente y moneda se detallan en las [decisiones de alcance](DECISIONS.md).

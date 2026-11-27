# Preparar los archivos fuente de AdventureWorks

[English version](../DATA_SETUP.md) · [Inicio en español](../../README.es.md)

El libro ya contiene la muestra para exploración. Para actualizarla, usa Excel 365 de escritorio y coloca los siete archivos fuente junto al libro con la estructura indicada. Excel puede pedir confirmación del origen o de la configuración de privacidad.

1. Guarda `AdventureWorks-BI.xlsx` en una carpeta local y crea dentro `data/raw/adventureworks-oltp-8fe3fd0c`.
2. En la [revisión seleccionada de los archivos oficiales de Microsoft](https://github.com/microsoft/sql-server-samples/tree/8fe3fd0c9a825fef3ae6d601e97537b612d7b214/samples/databases/adventure-works/oltp-install-script), descarga el contenido original de los archivos siguientes. Conserva los nombres.
   - `SalesOrderHeader.csv` y `SalesOrderDetail.csv`
   - `Product.csv`, `ProductSubcategory.csv` y `ProductCategory.csv`
   - `Customer.csv` y `SalesTerritory.csv`
3. Desde la carpeta del proyecto, ejecuta este comando y compara los resultados con las [huellas registradas](../validation/2026-11-06-initial-sales-load.md#baseline).

   ```powershell
   Get-FileHash data/raw/adventureworks-oltp-8fe3fd0c/*.csv -Algorithm SHA256
   ```

4. Abre y guarda el libro. Comprueba que `SourceConfig` apunte a la carpeta de origen y luego usa **Datos → Actualizar todo**.
5. Revisa si hubo errores de actualización. Comprueba el estado general y los resultados individuales en `Validation`, y las claves, uniones y el resumen de origen en `KeyChecks`. Consulta la ubicación vigente de estos controles en la [guía de entrega](HANDOFF.md).

Los archivos están separados por tabuladores y carecen de fila de encabezado. Las consultas asignan los nombres de columnas. La muestra es ficticia. Git excluye los archivos originales y el libro incluye los datos cargados. Conserva la [atribución y licencia de Microsoft](../../THIRD_PARTY_NOTICES.md) al redistribuir el libro.

Se probó actualizar tras mover la carpeta en un equipo. Quedan sin verificar otros equipos, rutas en la nube, archivos faltantes y el orden de actualización con datos cambiados. La regla comercial principal incluye solo pedidos enviados. `Validation` compara el total de todos los estados con el total enviado. Una prueba histórica usó estados mixtos y cubre ese caso específico. [Registro de mejoras](../validation/2026-11-07-workbook-improvements.md).

Guarda el libro actualizado y sin filtros y ejecuta las [comprobaciones reproducibles](HANDOFF.md). Estas verifican archivos fijados y resultados guardados. [Límites aceptados](DECISIONS.md).

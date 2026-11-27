# Entrega y verificación del libro

[English version](../HANDOFF.md) · [Inicio en español](../../README.es.md)

El artefacto designado es `AdventureWorks-BI.xlsx`, identificado por su SHA-256 y el ID **AWBI-2026-11-08-audit-closure**. Conserva juntos [el manifiesto](../handoff.json), el libro y [la evidencia de cierre](../validation/2026-11-08-audit-closure.md).

El propietario publicó el libro en el [commit 431284a](https://github.com/angel-wm/AdventureWorks-Excel-Business-Intelligence/tree/431284ac4cfd255a8082a36b88cff1951f0d61a8). Usa ese árbol inmutable y verifica el hash del manifiesto. El mantenimiento posterior del verificador y la documentación preservó el libro designado.

## Explorar el libro

1. Abre el libro en Excel 365 de escritorio. Incluye los datos cargados.
2. En `DashboardSales`, selecciona categoría, territorio o fecha de pedido. Quita filtros para recuperar la vista completa.
3. En `DashboardCustomers`, la categoría cambia las compras elegibles y el selector de segmento acota los clientes. La ventana RFM permanece fija.
4. En `SalesScenario`, modifica el precio y el descuento adicional. La base sigue el panel de ventas. Después vuelve a cero.
5. Consulta el [análisis comercial](BUSINESS_REVIEW.md) para comparar formas de ingreso y grupos de clientes con tablas calculadas sobre las fuentes. Interpreta los importes con la [limitación de moneda](DECISIONS.md).

## Reproducir las comprobaciones

Usa Python **3.12 o posterior** con su biblioteca estándar. Para la conciliación con el libro, prepara los siete archivos originales según [preparación de datos](DATA_SETUP.md). Ejecuta los comandos desde la raíz del repositorio. Las pruebas sintéticas necesitan solo Python.

```powershell
python -m unittest discover -s tests -v
```

Guarda el libro sin filtros y con sus valores iniciales. Ejecuta la conciliación:

```powershell
python scripts/verify.py --output data/validation/latest.json
```

El código **0** indica que pasaron las comprobaciones implementadas. El código **1** indica un fallo o una discrepancia con los archivos fijados. Los archivos ausentes y estructuras incompatibles producen errores de Python. Consulta el detalle en el JSON generado. El verificador compara los valores guardados con una agregación decimal nueva de los archivos fuente, sin refrescar ni editar Excel.

Se comprueban huellas, esquemas, claves, uniones, identidades de precios, 40 grupos territorio/categoría, indicadores y valores iniciales del escenario. Las poblaciones guardadas deben reproducir los **19.119 clientes** y **38 meses**, con sus encabezados y valores. Fallan las filas extra, duplicadas, ausentes, inválidas o separadas por huecos. Las celdas vacías con formato se ignoran.

También se comprueban errores de celda o referencia, vínculos externos, inventario y visibilidad de las 20 hojas, 10 gráficos, 5 tablas dinámicas, enlaces y anclas locales, e identidad del artefacto. El número de elementos de fórmula y los párrafos largos repetidos son diagnósticos. El JSON conservado registra evidencia. Las expectativas se recalculan en cada ejecución. [Plan de validación](VALIDATION_PLAN.md).

Si Excel bloquea el archivo, ciérralo antes de calcular la huella.

```powershell
Get-FileHash AdventureWorks-BI.xlsx -Algorithm SHA256
git rev-parse HEAD
git status --short
```

Los comandos Git identifican la revisión local y sus cambios. Para confirmar publicación, consulta GitHub. Si se modifica intencionalmente el libro, vuelve a validarlo y actualiza juntos el manifiesto, el resultado conservado y la evidencia de cierre. Guardar puede cambiar el hash aunque los totales visibles sean iguales.

## Ubicación de los controles

- `Validation!D4` muestra el resultado general. Las 18 comprobaciones ocupan las filas 8–25. La tabla dinámica de detalle está en `A38:Z51`, con título en `A36`.
- `KeyChecks` muestra 25 resultados de claves y uniones en A:B y el resumen del origen en D:E.
- `SourceConfig!A2` obtiene la ruta del origen desde la ubicación del libro guardado.

Las tres vistas históricas ocultas y las cargas de origen a hoja y modelo conservan dependencias activas del artefacto.

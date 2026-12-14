# AdventureWorks — Excel Business Intelligence

[English](README.md) · **Español**

[![Excel 365 Desktop](https://img.shields.io/badge/Excel-365%20Desktop-217346)](#abre-y-verifica-el-libro) [![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-blue)](LICENSE)

Proyecto de portafolio en Excel 365 de escritorio que transforma transacciones de Microsoft AdventureWorks OLTP en un análisis interactivo de ventas, una segmentación descriptiva de clientes mediante RFM y un escenario de precios a volumen constante. Power Query prepara los datos y el modelo de datos vincula ventas, clientes, productos y territorios.

**Estado: terminado y publicado.** Se cerraron las cuatro fases de entrega y los dos seguimientos de auditoría. El [estado del proyecto](docs/es/CURRENT_STATE.md) y la [guía de entrega](docs/es/HANDOFF.md) documentan las correcciones de auditoría y la versión exacta del libro publicado.

## Qué muestra el análisis

- Los clientes ingresaron en línea el **87,9 % de los pedidos**. Los pedidos ingresados por vendedores representaron el **78,0 % de las unidades**. Conviene mirar ambas métricas al dimensionar la operación.
- La proporción de clientes con compras repetidas fue del **37,1 % entre clientes individuales** y del **95,3 % entre clientes vinculados a tiendas**. Las bandas globales de RFM describen la muestra combinada y deben interpretarse en el contexto de cada grupo.
- Un **aumento de precio del 10 %** seguido de un **descuento adicional del 5 %** da un **aumento del 4,5 % a volumen constante**. El ejercicio muestra el efecto aritmético de los supuestos.

El [análisis comercial](docs/es/BUSINESS_REVIEW.md) presenta las comparaciones reproducibles, las definiciones de cada grupo y las decisiones propuestas a partir de la muestra.

**Moneda sin confirmar.** Se conservan los importes originales sin conversión. La comparabilidad monetaria sigue sin establecerse. El propietario aceptó esta limitación para el alcance del proyecto. Consulta las [decisiones de alcance](docs/es/DECISIONS.md).

## Explora los paneles

**Ventas.** Consulta ventas de líneas de pedidos enviados, unidades, pedidos distintos, valor promedio por pedido y la evolución mensual. Filtra por fecha de pedido, categoría y territorio.

![Panel de ventas con indicadores, tendencia mensual y controles de categoría y territorio](docs/images/dashboard-sales.png)

**Clientes.** Consulta clientes observados, medianas de recencia, pedidos y ventas por cliente, y distribuciones RFM. La categoría cambia las compras incluidas y el selector de segmento acota los clientes resultantes. La ventana fija abarca del **30 de mayo de 2022 al 29 de junio de 2025**. La recencia se mide al cierre de esa ventana.

![Panel de clientes con indicadores RFM, distribuciones y controles de categoría y segmento](docs/images/dashboard-customers.png)

Las capturas muestran la muestra sin filtros. El [índice de evidencias](docs/es/VALIDATION_EVIDENCE.md) identifica las comprobaciones y el contexto de captura. Las tablas del análisis comercial se calculan por separado a partir de los archivos fuente.

## Abre y verifica el libro

1. Abre [AdventureWorks-BI.xlsx](AdventureWorks-BI.xlsx) en **Excel 365 de escritorio**. Puedes explorar los datos de muestra que ya contiene.
2. Empieza por `DashboardSales` o `DashboardCustomers`. Quita los filtros para volver a la muestra completa.
3. Abre `SalesScenario`, la tercera pestaña visible. Su base sigue la selección del panel de ventas. Al terminar, restablece los supuestos de precio y descuento a cero.
4. Para actualizar el libro, consulta la [preparación de datos](docs/es/DATA_SETUP.md). Para reproducir las comprobaciones, sigue la [guía de entrega](docs/es/HANDOFF.md).

Las ventas corresponden a importes de líneas enviadas con descuento, antes de impuestos, flete y ajustes por devoluciones o reembolsos. Los pedidos pueden aparecer en varias categorías. El valor promedio por pedido en una categoría usa las ventas de sus líneas y los pedidos que incluyen esas líneas. El margen histórico se excluyó porque no se validó un método de costos históricos. Consulta el [catálogo de indicadores](docs/es/KPI_CATALOG.md).

## Implementación y evidencia

Siete archivos oficiales alimentan Power Query y el modelo de datos de Excel. Las relaciones, las medidas DAX, las tablas dinámicas nativas y los gráficos basados en fórmulas sostienen las vistas. El desarrollo combinó Codex, Excel MCP y operaciones nativas de Excel. El complemento de ChatGPT para Excel se usó posteriormente para corregir textos, releer las celdas y capturar imágenes nativas de rangos. Consulta el [flujo de trabajo con IA](docs/es/AI_WORKFLOW.md).

El asistente ejecutó cálculos sobre las fuentes con un método separado de las fórmulas del libro. El propietario informó que revisó el libro. El [índice de evidencias](docs/es/VALIDATION_EVIDENCE.md) distingue las pruebas históricas, las verificaciones reproducibles y los casos pendientes de comprobar.

## Documentación en español

| Tema | Documentación |
| --- | --- |
| Hallazgos y decisiones comerciales | [Análisis comercial](docs/es/BUSINESS_REVIEW.md) |
| Objetivos, requisitos y límites | [Descripción del proyecto](docs/es/PROJECT_BRIEF.md) y [decisiones de alcance](docs/es/DECISIONS.md) |
| Modelo, relaciones y fuentes | [Arquitectura](docs/es/ARCHITECTURE.md) y [mapa de fuentes](docs/es/SOURCE_MAP.md) |
| Definiciones y filtros | [Catálogo de indicadores](docs/es/KPI_CATALOG.md) |
| Actualización del libro | [Preparación de datos](docs/es/DATA_SETUP.md) |
| Artefacto publicado y comandos de verificación | [Guía de entrega](docs/es/HANDOFF.md) |
| Cobertura y pruebas | [Plan de validación](docs/es/VALIDATION_PLAN.md) e [índice de evidencias](docs/es/VALIDATION_EVIDENCE.md) |
| Fases, seguimiento y estado documentado | [Hoja de ruta](docs/es/ROADMAP.md), [flujo en Jira](docs/es/JIRA_WORKFLOW.md) y [estado del proyecto](docs/es/CURRENT_STATE.md) |

## Fuente y licencia

El libro utiliza datos ficticios de la [revisión fijada de Microsoft AdventureWorks OLTP](https://github.com/microsoft/sql-server-samples/tree/8fe3fd0c9a825fef3ae6d601e97537b612d7b214/samples/databases/adventure-works/oltp-install-script). Los archivos originales y las copias locales quedan fuera de Git. El libro incluye los datos cargados. La [validación de la carga inicial](docs/validation/2026-11-06-initial-sales-load.md) registra la procedencia y las huellas SHA-256.

El material creado para este proyecto se distribuye bajo la [licencia MIT](LICENSE). El [aviso original de Microsoft](THIRD_PARTY_NOTICES.md) conserva las condiciones de terceros. Las [decisiones de alcance](docs/es/DECISIONS.md) documentan la revisión acotada de metadatos locales.

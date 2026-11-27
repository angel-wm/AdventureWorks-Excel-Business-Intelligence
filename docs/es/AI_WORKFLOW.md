# Flujo de trabajo en Excel con IA

[English version](../AI_WORKFLOW.md) · [Inicio en español](../../README.es.md)

El proyecto aplicó cambios acotados, leyó de nuevo el resultado guardado y concilió cálculos importantes contra los archivos fuente.

| Herramienta | Uso registrado |
| --- | --- |
| Codex | Requisitos, análisis, implementación, documentación y coordinación |
| Excel MCP | Carga y actualización de consultas, relaciones, creación de medidas, tablas dinámicas, segmentadores, escala de tiempo, diseño, guardado y relectura |
| Excel nativo | Inspección de fórmulas de Power Pivot y operaciones específicas de diseño y guardado |
| Complemento de ChatGPT para Excel | Cinco correcciones de celdas de texto en cuatro hojas, relectura exacta y capturas nativas |
| Jira y GitHub | Seguimiento y vínculos manuales a evidencia versionada |

La implementación original menciona Codex con Terra como atribución histórica. El complemento se usó durante el seguimiento de auditoría. La evidencia se limita a esas operaciones.

## Límites observados

La evaluación directa de DAX y DMV, y la enumeración o lectura de medidas con Excel MCP, encontraron un proveedor sin registrar. Los cuadros de diálogo de Power Pivot permitieron releer algunas fórmulas. Se crearon medidas y tablas dinámicas de modelo, y se probaron segmentadores y escalas de tiempo después de fallos al manipular filtros de informes OLAP.

Tras fallar un intento de gráfico dinámico se usaron gráficos estándar basados en fórmulas. El [registro de paneles](../validation/2026-11-08-dashboards.md) documenta cómo se recuperó el trabajo de fallos de RPC, desconexión y reserva de rutas. Ante una mutación incierta, primero comprueba el estado real del libro.

## Ciclo de trabajo

1. Selecciona una tarea con aceptación observable e identifica el libro y la sesión.
2. Revisa las herramientas instaladas y los objetos afectados. Conserva una copia local para volver atrás.
3. Ejecuta el cambio autorizado y realiza de forma secuencial las ediciones en el libro compartido.
4. Relee valores, fórmulas y objetos. Inspecciona la presentación con imágenes nativas.
5. Concilia resultados con la fuente o con un cálculo separado. Registra quién realizó la comprobación.
6. Guarda, [verifica el archivo guardado](HANDOFF.md) y vincula la versión y la evidencia según el [flujo de Jira](JIRA_WORKFLOW.md).

Para usar el complemento, comprueba que la sesión conectada corresponde al libro y que el panel está abierto con sesión iniciada. Excel MCP puede realizar por separado las operaciones nativas disponibles. El [índice de evidencias](VALIDATION_EVIDENCE.md) indica qué se ejecutó y sobre qué versión.

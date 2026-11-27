# Hoja de ruta de cuatro fases

[English version](../ROADMAP.md) · [Inicio en español](../../README.es.md)

Las cuatro fases originales quedaron cerradas en Jira al 8 de noviembre de 2026 con límites documentados. El asistente revisó la aceptación de la fase 3 y el propietario informó después que revisó el libro. [Estado documentado](CURRENT_STATE.md).

La estimación inicial fue de **8 a 12 días hábiles**, unas 24 a 48 horas de esfuerzo. Los intervalos eran orientativos y las fases podían solaparse.

| Fase | Estimación | Criterio de salida |
| --- | --- | --- |
| 1. Diseño y preparación | 1–2 días | Confirmar versión de la fuente, tablas, granularidad, indicadores y estructura del libro |
| 2. Ingesta y modelado | 2–3 días | Actualizar las consultas y conciliar relaciones, claves, fechas, recuentos e importes |
| 3. Análisis y paneles con IA | 3–4 días | Comprobar ventas, clientes, productos y escenarios contra datos fuente o transformados |
| 4. Validación, documentación y publicación | 1–3 días | Completar regresión, usabilidad, trazabilidad y revisión de publicación, o aceptar las excepciones |

Primero se delimitaron las tablas necesarias para las preguntas comerciales y se verificó el inventario de herramientas Excel MCP. Después se definió el flujo de origen a preparación y a resultados analíticos con Power Query y Power Pivot. La tercera fase reunió medidas, gráficos, RFM y escenario con las operaciones de Excel disponibles. La cuarta reunió evidencia de actualización, fórmulas, filtros, escenarios, atribución y usabilidad. [Plan de validación](VALIDATION_PLAN.md).

Jira conserva las épicas y las tareas con entregables comprobables. GitHub conserva los artefactos y resultados versionados. Documenta lo construido, lo comprobado y lo pendiente. La publicación requiere autorización del propietario. [Flujo en Jira](JIRA_WORKFLOW.md) y [decisiones de alcance](DECISIONS.md).

El propietario autorizó corregir los 14 puntos de auditoría el 8 de noviembre de 2026. El seguimiento se registró en [AWBI-21](https://angel231995.atlassian.net/browse/AWBI-21) y conserva el historial de aceptación de las cuatro fases. [Cierre de auditoría](../validation/2026-11-08-audit-closure.md).

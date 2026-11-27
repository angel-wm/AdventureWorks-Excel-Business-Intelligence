# Índice de evidencias de validación

[English version](../validation/README.md) · [Inicio en español](../../README.es.md)

La [guía de entrega](HANDOFF.md) identifica el libro designado y ubica los controles. El [plan de validación](VALIDATION_PLAN.md) describe la cobertura y las [decisiones](DECISIONS.md) registran las excepciones. Cada registro histórico conserva la versión y las condiciones que se probaron. Los enlaces de la cronología llevan a los registros originales en inglés.

## Verificación reproducible y cierre

- El [mantenimiento del verificador](../validation/2026-11-08-verifier-hardening.md) agregó comprobaciones de poblaciones completas guardadas, 29 pruebas de regresión y controles obligatorios del paquete. Conservó el libro designado. El [resultado de la versión 2](../validation/results/2026-11-08-verifier-hardening.json) registra las expectativas calculadas a partir del origen y el hash del libro.
- El [cierre de auditoría](../validation/2026-11-08-audit-closure.md) conserva la resolución de 14 puntos y la relectura del libro. Las correcciones se publicaron en `431284a`. El [JSON original](../validation/results/2026-11-08-checks.json) corresponde a la ejecución anterior.
- Usa el [verificador](../../scripts/verify.py) y sus [pruebas](../../tests/test_workbook_checks.py) siguiendo la [guía de entrega](HANDOFF.md). Las pruebas del paquete guardado no ejecutan una actualización de Excel ni repiten las interacciones históricas.

Las vistas previas actuales son capturas nativas de rangos tomadas tras corregir la visibilidad de la categoría vacía y las notas de clientes. Documentan la vista capturada. Los PDF previos pertenecen a otra etapa.

## Cronología

| Registro original | Qué documenta |
| --- | --- |
| [Carga inicial](../validation/2026-11-06-initial-sales-load.md) | Procedencia, esquema, huellas de origen e importes base |
| [Relaciones del modelo](../validation/2026-11-06-model-relationships.md) | Relaciones iniciales, conciliación por grupos y traslado local de carpeta |
| [Correcciones de auditoría](../validation/2026-11-07-audit-remediation.md) | Controles de claves, caso de subcategoría inválida y revisión acotada de metadatos |
| [AWBI-11](../validation/2026-11-07-awbi-11-prototype.md) | Ventas y unidades enviadas, con prueba de estados mixtos |
| [AWBI-13](../validation/2026-11-07-awbi-13-orders-aov.md) | Conteo de pedidos distintos y denominador del promedio |
| [AWBI-14](../validation/2026-11-07-awbi-14-sales-view.md) | Gráficos y filtros iniciales en una vista después ocultada |
| [AWBI-15](../validation/2026-11-07-awbi-15-customer-rfm.md) | Ventana fija y base inicial RFM |
| [AWBI-16](../validation/2026-11-07-awbi-16-rfm-segments.md) | Bandas, empates y prioridades de segmentos |
| [AWBI-17](../validation/2026-11-07-awbi-17-sales-scenario.md) | Volumen constante, entradas representativas e inválidas, e independencia de los datos históricos |
| [AWBI-18](../validation/2026-11-07-awbi-18-monthly-sales.md) | Tendencia original de 38 meses y prueba de filtros. Las mejoras incorporaron rangos dinámicos |
| [AWBI-19](../validation/2026-11-07-awbi-19-customer-overview.md) | Recuentos y gráficos iniciales, más pruebas de estructura en una vista después ocultada |
| [AWBI-20](../validation/2026-11-07-awbi-20-category-rfm.md) | Corrección de la fecha del último pedido por categoría y comprobaciones acotadas |
| [Moneda y devoluciones](../validation/2026-11-07-currency-returns-review.md) | Avisos históricos y corrección de una referencia de validación |
| [Revisión de fase 3](../validation/2026-11-07-phase-3-review.md) | Evidencias y dependencias previas a la aceptación |
| [Revisión de hojas](../validation/2026-11-07-workbook-sheet-review.md) | Inventario histórico y problemas corregidos en el seguimiento |
| [Mejoras del libro](../validation/2026-11-07-workbook-improvements.md) | Rangos dinámicos, consolidación de controles y pruebas acotadas, incluidas cuatro categorías |
| [Paneles](../validation/2026-11-08-dashboards.md) | Construcción, actualización, 30 combinaciones de clientes y prueba combinada de ventas |
| [Seguimiento de la revisión del propietario](../validation/2026-11-08-workbook-review-follow-up.md) | Revisión reportada, detalle del modelo en A38 y ocultamiento del elemento vacío |

Cada comprobación conserva sus mediciones y fallos. Si funcionó un método alternativo, el resultado corresponde a ese método. Las pruebas archivadas e ignoradas localmente no son necesarias para volver a ejecutar el verificador público actual.

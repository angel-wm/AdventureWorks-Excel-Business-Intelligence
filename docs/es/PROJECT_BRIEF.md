# Descripción del proyecto

[English version](../PROJECT_BRIEF.md) · [Inicio en español](../../README.es.md)

El alcance acordado del libro se entregó y las cuatro fases originales fueron aceptadas. Los requisitos se contrastan con las [evidencias de validación](VALIDATION_EVIDENCE.md), las [decisiones de alcance](DECISIONS.md) y la [guía de entrega](HANDOFF.md).

## Objetivo y preguntas comerciales

Construir una solución en Excel 365 de escritorio con Microsoft AdventureWorks OLTP. El portafolio muestra el paso de transacciones operativas a un modelo analítico de ventas, clientes, productos y territorios.

- ¿Cómo cambian los pedidos, las unidades y los importes según mes, categoría, territorio y forma de ingreso? El panel cubre los tres primeros y el [informe comercial](BUSINESS_REVIEW.md) cubre el último.
- ¿Qué clientes compraron recientemente o repitieron compras? RFM describe la muestra y el informe distingue personas y tiendas. La moneda sigue sin confirmar y los puntajes globales no establecen valor económico equivalente.
- ¿Qué categorías venden más y se puede calcular un margen histórico defendible?
- ¿Cómo cambia el resultado al variar precio o descuento y conservar los datos históricos?

## Requisitos

| ID | Capacidad | Condición de aceptación |
| --- | --- | --- |
| FR-01 | Ingesta OLTP repetible | La fuente original produce resultados estables |
| FR-02 | Modelo de hechos y dimensiones | Se concilian granularidad, claves y uniones |
| FR-03 | Panel de ventas | Tendencia y desgloses coinciden con líneas elegibles |
| FR-04 | Panel de clientes | Recuentos y RFM se comprueban contra pedidos |
| FR-05 | Categoría y territorio | Los filtros preservan totales y reflejan dimensiones faltantes |
| FR-06 | Rentabilidad condicional | Validar costos históricos o indicar que el margen no está disponible |
| FR-07 | Escenario | Los supuestos preservan los resultados históricos |
| FR-08 | Evidencia de trabajo con IA | Relectura y conciliación independiente de cambios |
| FR-09 | Documentación de portafolio | README, atribución, pruebas y evidencia de publicación vigentes |

El [cierre de auditoría](../validation/2026-11-08-audit-closure.md) relaciona requisitos con evidencias. La exclusión explícita del margen cumple la condición de FR-06.

## Alcance y restricciones

Quedaron fuera un ERP completo, compras y reposición, pronósticos, ejecución de fabricación, orquestación extensa con VBA e importación generalizada de tablas. El alcance se concentró en analítica comercial.

Se fijó una revisión OLTP y se eligió Power Query con los archivos oficiales. SQL Server quedó como alternativa. El modelo usa siete tablas de origen y seis relaciones activas. La estimación inicial fue de 8 a 12 días hábiles y 24 a 48 horas de trabajo en cuatro fases. Jira registra el estado y GitHub conserva artefactos y versiones. [Mapa de fuentes](SOURCE_MAP.md), [hoja de ruta](ROADMAP.md) y [flujo en Jira](JIRA_WORKFLOW.md).

Codex, Excel MCP y operaciones nativas construyeron el libro. Más adelante, el complemento de ChatGPT para Excel se usó en correcciones de auditoría y relectura. Las validaciones se apoyan en comprobaciones directas de los resultados y los archivos fuente. [Flujo de trabajo con IA](AI_WORKFLOW.md).

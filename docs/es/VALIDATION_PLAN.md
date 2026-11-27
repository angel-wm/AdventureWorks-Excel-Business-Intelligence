# Plan de validación

[English version](../VALIDATION_PLAN.md) · [Inicio en español](../../README.es.md)

El propietario aceptó los límites de la cuarta fase, marcada Done el 8 de noviembre de 2026. La tabla refleja el alcance de las comprobaciones ejecutadas. [Índice de evidencias](VALIDATION_EVIDENCE.md).

| ID | Comprobación | Cobertura |
| --- | --- | --- |
| DV-01 | Versión, procedencia y huellas | Registradas para la fuente elegida |
| DV-02 | Esquema, tipos y nulos | Fuente elegida comprobada. Cambios de origen quedan fuera |
| DV-03 | Claves, duplicados y nulos | Controles iniciales de fuente y libro |
| DV-04 | Cardinalidades y referencias | Relaciones iniciales comprobadas |
| DV-05 | Recuentos e importes tras las uniones | Desgloses seleccionados conciliados |
| DV-06 | Fechas, estados y periodos parciales | Regla de enviados, prueba con estados mixtos, fecha representativa y avisos |
| DV-07 | Ventas y unidades frente al origen | Fuente fijada y prueba histórica con estados mixtos. Moneda sin confirmar |
| DV-08 | Subtotales de encabezado frente al detalle | Subtotales comprobados. Tratamiento contable general fuera de alcance |
| DV-09 | Pedidos, clientes, crecimiento, descuento y RFM | Ventas, pedidos, unidades, promedio y RFM comprobados. El informe añade repetición por cohorte y crecimiento de volumen. Se excluyen crecimiento monetario mensual y descuento ponderado |
| DV-10 | Costo histórico | Margen excluido por método sin validar |
| DV-11 | Tablas dinámicas, filtros y totales | Selección combinada de ventas, 30 combinaciones RFM, selección vacía, restauración y valores representativos de gráficos |
| DV-12 | Escenario y preservación de datos históricos | Fórmulas a volumen constante, supuestos representativos y control de entradas inválidas |
| DV-13 | Actualización completa de Power Query | Nueve consultas actualizadas y releídas en el libro principal. Cambios arbitrarios de origen quedan fuera |
| DV-14 | Excel MCP y relectura | Cobertura limitada a las operaciones ejercitadas |
| DV-15 | Usabilidad, formatos, etiquetas y estados vacíos | El asistente inspeccionó capturas y exportaciones. El propietario informó su revisión |
| DV-16 | Enlaces, atribución y publicación | Documentación, aviso de origen y vistas previas registrados. Publicación autorizada y capturas vigentes de rangos nativos |

El alcance aceptado se documenta en [AWBI-5](https://angel231995.atlassian.net/browse/AWBI-5) y en las [decisiones](DECISIONS.md).

## Comprobaciones ejecutables

La [guía de entrega](HANDOFF.md) contiene los comandos. Las pruebas sintéticas cubren poblaciones, valores, encabezados, paquete e identidad, con ejemplos válidos e inválidos. Un caso descartable de fuente cambiada comprueba que el CLI devuelva 1. El verificador usa los archivos fijados para recalcular poblaciones mensuales y de clientes, desgloses y análisis comercial. Contrasta huellas, esquemas, claves, indicadores, escenario, paquete, enlaces e identidad con el libro guardado. [Registro del verificador](../validation/2026-11-08-verifier-hardening.md).

La comprobación del archivo guardado no ejecuta una actualización ni una nueva interacción de Excel. El seguimiento de auditoría corrigió cinco celdas de texto y comprobó su relectura, imágenes y preservación del paquete. [Cierre de auditoría](../validation/2026-11-08-audit-closure.md).

## Comprobaciones puntuales y aceptación

- Contrasta el encabezado y las líneas de un pedido con la tabla de hechos.
- Recalcula un mes y compara el resultado con el panel.
- Comprueba el recuento distinto de pedidos frente a la cantidad de líneas.
- Reproduce el RFM de un cliente con sus pedidos fechados.
- Si se incorpora costo histórico, comprueba que cada venta reciba como máximo un costo vigente.
- Verifica que las dimensiones faltantes no eliminen importes.

Registra resultado, fecha, versión y evidencia reproducible. Una tarea se cierra cuando pasan sus comprobaciones o se acepta una excepción explícita. [Flujo de Jira](JIRA_WORKFLOW.md).

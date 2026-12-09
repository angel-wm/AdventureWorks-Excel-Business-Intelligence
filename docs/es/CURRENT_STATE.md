# Estado documentado del proyecto

[English version](../CURRENT_STATE.md) · [Inicio en español](../../README.es.md)

**Estado: completado y publicado.** Verificado el 8 de diciembre de 2026. Las cuatro fases y los dos seguimientos de auditoría figuran como Done en [Jira](https://angel231995.atlassian.net/jira/software/projects/AWBI/boards/2).

## Artefacto entregado

`AdventureWorks-BI.xlsx` contiene paneles de ventas y clientes, ventas y unidades enviadas, pedidos distintos, valor promedio, RFM de ventana fija y un escenario a volumen constante. Tiene 20 hojas (17 visibles), 9 cargas de consulta, 7 tablas de modelo, 6 relaciones activas, 5 tablas dinámicas y 10 gráficos. [Arquitectura](ARCHITECTURE.md) y [guía de entrega](HANDOFF.md).

El [informe comercial](BUSINESS_REVIEW.md) compara forma de ingreso, años completos y cohortes de personas y tiendas con los mismos siete archivos. El [cierre de auditoría](../validation/2026-11-08-audit-closure.md) registra las 14 correcciones. La [ampliación del verificador](../validation/2026-11-08-verifier-hardening.md) agregó controles sobre poblaciones completas y pruebas de regresión, sin editar el libro.

| Trabajo | Estado registrado |
| --- | --- |
| Fases 1 y 2 | Done el 6 de noviembre de 2026. [AWBI-2](https://angel231995.atlassian.net/browse/AWBI-2) y [AWBI-3](https://angel231995.atlassian.net/browse/AWBI-3) |
| Fase 3 | Done el 7 de noviembre de 2026. [AWBI-4](https://angel231995.atlassian.net/browse/AWBI-4) |
| Fase 4 | Done el 8 de noviembre de 2026, con límites aceptados. [AWBI-5](https://angel231995.atlassian.net/browse/AWBI-5) |
| Seguimiento de auditoría | Done el 8 de noviembre tras revisar la versión publicada `431284a`. [AWBI-21](https://angel231995.atlassian.net/browse/AWBI-21) |
| Mantenimiento del verificador | Done el 18 de noviembre de 2026. En la revisión pasaron las 29 pruebas de regresión y el verificador v2 completo. [AWBI-22](https://angel231995.atlassian.net/browse/AWBI-22) |

El asistente revisó la aceptación original. Posteriormente, el propietario informó que revisó el libro. Cada prueba conserva la versión que observó. [Índice de evidencias](VALIDATION_EVIDENCE.md).

## Publicación y decisiones

El artefacto **AWBI-2026-11-08-audit-closure** se publicó en el [commit 431284a](https://github.com/angel-wm/AdventureWorks-Excel-Business-Intelligence/commit/431284ac4cfd255a8082a36b88cff1951f0d61a8) y se identifica mediante el [manifiesto](../handoff.json). La revisión de auditoría anterior fue `30b4ea8f37e3ee6ab3ba1af6260708591ee00ac4`. El mantenimiento del verificador se publicó en el [commit `e549130`](https://github.com/angel-wm/AdventureWorks-Excel-Business-Intelligence/commit/e54913060ca1aa320bf04df52e5113600cfd5a86) y preservó el libro designado.

Se mantienen la moneda sin confirmar, los importes sin conversión, la exclusión de ajustes por devoluciones y del margen histórico, y el uso descriptivo de RFM. Las pruebas de portabilidad, fuentes cambiadas y filtros más amplios quedaron fuera de la cobertura acordada. [Decisiones de alcance](DECISIONS.md) y [plan de validación](VALIDATION_PLAN.md).

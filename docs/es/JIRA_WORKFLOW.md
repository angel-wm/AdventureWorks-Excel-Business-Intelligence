# Flujo de trabajo en Jira

[English version](../JIRA_WORKFLOW.md) · [Inicio en español](../../README.es.md)

El [tablero Kanban AWBI](https://angel231995.atlassian.net/jira/software/projects/AWBI/boards/2) registra el estado vigente y la revisión del trabajo. GitHub conserva el libro, los archivos y la evidencia versionada. El [estado documentado](CURRENT_STATE.md) resume el cierre histórico.

## Tablero y épicas

Las columnas son **To Do → In Progress → In Review → Done**. Los tipos habituales son Epic, Task y Bug. Usa subtareas cuando el trabajo sea separable. Se prefiere una tarea principal activa para evitar ediciones simultáneas del libro. Registra un impedimento con su causa y el siguiente paso.

| Épica | Entregable |
| --- | --- |
| [AWBI-2](https://angel231995.atlassian.net/browse/AWBI-2) | Fijar fuentes, tablas, claves, indicadores y herramientas |
| [AWBI-3](https://angel231995.atlassian.net/browse/AWBI-3) | Preparar consultas y modelo y validar la actualización |
| [AWBI-4](https://angel231995.atlassian.net/browse/AWBI-4) | Implementar indicadores, paneles, RFM y escenario y comprobar sus interacciones |
| [AWBI-5](https://angel231995.atlassian.net/browse/AWBI-5) | Ejecutar regresión y aceptación y preparar documentación y materiales |

Consulta el estado vigente y las tareas hijas en Jira. La [hoja de ruta](ROADMAP.md) define las condiciones de salida.

## De la tarea a la aceptación

Una tarea debe tener un título con resultado concreto, alcance, artefacto objetivo, criterios observables y enlaces a la versión o comprobación. Registra dependencias relevantes y, cuando aporte contexto, la intervención de IA y las comprobaciones separadas.

1. **To Do.** Registra alcance y aceptación.
2. **In Progress.** Implementa y coordina las ediciones del libro compartido.
3. **In Review.** Inspecciona el artefacto, concilia el resultado y vincula evidencias.
4. **Done.** El artefacto existe, pasa los controles pertinentes o cuenta con una excepción aceptada, y su versión se puede rastrear.

Una respuesta de éxito de la herramienta debe acompañarse de la verificación del artefacto. La épica se cierra cuando se cumple la condición de salida de sus entregables. [Plan de validación](VALIDATION_PLAN.md).

Codex ha consultado, creado, editado y cambiado el estado de tickets, con enlaces manuales a GitHub. La vinculación automática GitHub–Jira queda sin verificar.

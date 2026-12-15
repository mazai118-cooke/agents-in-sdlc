---
title: "Lección 7 - Crea y usa un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos de la incidencia, la aptitud quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

En las lecciones anteriores implementaste y probaste la funcionalidad de filtrado. Ahora crearás un agente personalizado de control de calidad (QA) que utilice la incidencia como fuente de requisitos, la aptitud `quality-checks` para ejecutar comprobaciones y Playwright MCP para probar la aplicación.

## Escenario

El equipo quiere repetir el proceso de control de calidad de forma coherente en futuras tareas. Un agente personalizado puede reunir instrucciones para una función concreta y usar las herramientas y aptitudes disponibles para realizarla.

## Crea el agente de control de calidad

Pide a Copilot CLI que cree un agente QA en `.github/agents/qa.md`. Indícale que recupere los criterios de aceptación desde la incidencia, ejecute las comprobaciones pertinentes mediante `quality-checks`, pruebe la interfaz con Playwright MCP y comunique los resultados sin afirmar que una comprobación se ha superado si no se ha ejecutado.

Revisa el archivo generado y confirma que el frontmatter contiene `name` y `description`, y que las instrucciones distinguen entre los resultados verificados y los problemas encontrados.

## Usa el agente en el cambio

Selecciona el agente QA con `/agent` y pídele que revise el filtrado implementado. Comprueba que consulta la incidencia, ejecuta las pruebas y verifica la interfaz en el navegador. Revisa el informe y pide que corrija cualquier problema detectado.

> [!NOTE]
> Los resultados pueden variar. La revisión del agente es una ayuda para el control de calidad, no sustituye tu propia revisión de los cambios.

## Resumen y próximos pasos

Has creado y usado un agente personalizado de QA que combina los criterios de una incidencia con aptitudes y herramientas. A continuación, [crearás y combinarás la solicitud de incorporación de cambios][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/

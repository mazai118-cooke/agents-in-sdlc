---
title: "Lección 8 - Crea y combina la PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la aptitud, el perfil QA y las pruebas; después crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has implementado el filtrado, actualizado las instrucciones del proyecto, mejorado la aptitud de controles de calidad y revisado el resultado con el agente QA. Ahora revisarás los cambios en conjunto y abrirás una solicitud de incorporación de cambios (PR).

## Revisa todos los cambios

Usa `/diff` para inspeccionar los archivos modificados. Confirma que el filtrado funciona, que las instrucciones y la aptitud reflejan las convenciones del proyecto y que el perfil QA está bien delimitado. Revisa las pruebas y los resultados de las comprobaciones; pide a Copilot que corrija cualquier problema antes de crear la PR.

## Crea la solicitud de incorporación de cambios

Cuando la revisión esté completa, pide a Copilot que confirme los cambios con un mensaje claro y crea una PR. Comprueba el título, la descripción, los archivos y las comprobaciones en GitHub. No combines una solicitud mientras haya errores o cambios que no hayas revisado.

## Combina los cambios con Agent Merge

Usa Agent Merge para solicitar la combinación cuando las comprobaciones obligatorias hayan terminado correctamente y hayas aprobado los cambios. Revisa la acción propuesta y confirma que se va a combinar la PR correcta. Cuando se complete, actualiza tu rama local según las instrucciones del taller.

> [!IMPORTANT]
> La aprobación de una PR puede integrar cambios en el repositorio. Revisa el diff, el destino y el estado de las comprobaciones antes de autorizar la combinación.

## Resumen y próximos pasos

Has revisado el trabajo de Copilot, creado una PR y usado Agent Merge. A continuación, [explorarás herramientas avanzadas de Copilot CLI][next-lesson].

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/

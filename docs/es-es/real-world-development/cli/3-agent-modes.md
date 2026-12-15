---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia e Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI ofrece varios modos de agente para adaptar el nivel de autonomía a la tarea. En esta lección usarás Plan para acordar un enfoque, Autopilot para implementar la funcionalidad de filtrado y el modo Interactive para revisar el resultado.

## Escenario

El backlog de Tailspin Toys incluye una incidencia para añadir filtros a la lista de juegos. Ya preparaste un helper de editoriales en la lección anterior. Ahora pedirás a Copilot que analice la incidencia, planifique los cambios restantes y los implemente.

En esta lección:

- revisarás el plan de implementación antes de cambiar el código.
- usarás Autopilot para implementar el filtrado y ejecutar las comprobaciones.
- revisarás el cambio en modo Interactive.

## Planifica antes de implementar

Usa el comando `/plan` para pedirle a Copilot que recupere la incidencia pertinente y proponga una solución. Comprueba que el plan incluye la lógica de filtrado, la interfaz y las pruebas, y que tiene en cuenta el helper existente en `src/lib/publishers.ts`.

Revisa el plan antes de autorizar la implementación. Corrige cualquier requisito que falte y confirma que el alcance se limita a la funcionalidad solicitada.

## Implementa con Autopilot

Cuando el plan esté listo, pide a Copilot que continúe en modo Autopilot. Copilot realizará los pasos de forma autónoma y ejecutará las comprobaciones pertinentes. Revisa la actividad del agente y espera a que termine antes de examinar los cambios.

> [!NOTE]
> Copilot es probabilístico, por lo que las preguntas, los pasos y el código generado pueden variar. Comprueba el comportamiento frente a los criterios de aceptación, no frente a una implementación exacta.

## Revisa el resultado

Usa `/diff` para inspeccionar cada archivo modificado. Comprueba que los filtros de categoría y editorial funcionan por separado y combinados, que se pueden borrar y que las pruebas cubren los casos pertinentes. Pide las correcciones necesarias antes de continuar.

## Resumen y próximos pasos

Has usado Plan para acordar el enfoque y Autopilot para implementar el filtrado. A continuación, [probarás la funcionalidad con Playwright MCP][next-lesson].

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/

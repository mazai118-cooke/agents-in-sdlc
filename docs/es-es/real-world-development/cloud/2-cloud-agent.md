---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Instrucciones personalizadas][previous-lesson]

El agente de GitHub Copilot en la nube puede trabajar en tareas de forma asíncrona. Así puedes asignarle trabajo pendiente y revisar la solicitud de incorporación de cambios que prepara cuando termina.

## Escenarios

Tailspin Toys quiere añadir comentarios TSDoc a las funciones exportadas y mostrar juegos relacionados en la página de detalles. Estas tareas están bien delimitadas y se pueden asignar al agente para que trabaje en segundo plano.

## Asigna trabajo al agente en la nube

Revisa primero `.github/copilot-instructions.md` y `.github/instructions/unit-tests.instructions.md`. Después, crea en GitHub una incidencia titulada `Code lacks documentation`, con los requisitos para añadir comentarios de documentación donde aclaren el comportamiento. En la incidencia, selecciona **Assign to Copilot** y, después, **Assign**.

Sigue el progreso desde la solicitud de incorporación de cambios y **View session**. El agente puede tardar varios minutos en preparar el entorno, analizar el proyecto y completar la tarea.

## Asigna una segunda incidencia

Crea otra incidencia para mostrar juegos de la misma categoría en la página de detalles, excluyendo el juego actual. Incluye los requisitos de acceso a datos, interfaz y pruebas unitarias, y asígnala al agente en la nube.

> [!NOTE]
> El agente trabaja de manera asíncrona. Puedes seguir con otras tareas y revisar sus cambios cuando haya terminado.

## Resumen y siguiente paso

Has asignado incidencias al agente en la nube y observado cómo prepara sus cambios. A continuación, [crearás y asignarás una tarea a un agente personalizado][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/

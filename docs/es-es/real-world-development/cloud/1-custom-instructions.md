---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es clave cuando se trabaja con IA generativa. Los archivos de instrucciones permiten proporcionar a Copilot directrices sobre el proyecto, los estándares de código y la documentación.

## Archivos de instrucciones

Tailspin Toys aplica prácticas de desarrollo que incluyen pruebas unitarias para la capa de datos, una interfaz moderna en modo oscuro y comentarios TSDoc para documentar el código.

### Instrucciones personalizadas

El archivo `.github/copilot-instructions.md` proporciona contexto del repositorio a cada solicitud. Los archivos `.github/instructions/*.instructions.md` pueden aplicar directrices a tipos de archivo o tareas concretos mediante frontmatter `applyTo`.

Revisa `.github/copilot-instructions.md` y los archivos de `.github/instructions`. Presta atención a las secciones de estándares, a los patrones de pruebas y a las rutas de aplicación de las instrucciones.

## Añade un estándar del repositorio

En `.github/copilot-instructions.md`, añade reglas para documentar las funciones exportadas con comentarios TSDoc y para describir el propósito de cada archivo mediante un bloque de comentario inicial. Guarda los cambios, crea una rama, confirma los cambios y abre una PR para combinarlos en `main`.

El agente en la nube toma las instrucciones de la rama de destino de la incidencia. Por eso, las instrucciones deben estar combinadas en `main` antes de asignarle trabajo.

## Resumen y siguiente paso

Has revisado las instrucciones personalizadas y añadido un estándar general del repositorio. A continuación, [asignarás una incidencia al agente en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para las instrucciones personalizadas][instructions-best-practices]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository

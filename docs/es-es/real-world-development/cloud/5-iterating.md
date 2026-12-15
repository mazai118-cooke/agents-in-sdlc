---
title: "Ejercicio 5: Iteración sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Supervisión y gestión de agentes][previous-lesson]

En este taller has asignado al agente de GitHub Copilot varias tareas para mejorar la experiencia y añadir funcionalidad. Ahora revisarás las solicitudes de incorporación de cambios, ejecutarás los flujos de trabajo necesarios y pedirás correcciones cuando haga falta.

## Revisa el trabajo

El desarrollo de software y DevOps siguen requiriendo revisión humana. Antes de integrar cambios, comprueba los comentarios TSDoc, la funcionalidad de juegos relacionados y los modos de accesibilidad.

## Seguridad y agente en la nube

El agente trabaja en un entorno efímero de GitHub Actions y tiene acceso limitado al repositorio. Los flujos de trabajo requieren aprobación humana y el acceso a recursos externos está limitado de forma predeterminada.

## Revisa la documentación generada

En GitHub, abre la PR del agente y revisa **Files changed**. Confirma los comentarios de documentación y los estándares del proyecto. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows** solo después de revisarlos.

Puedes mencionar a **@copilot** en un comentario de la PR para pedir una actualización. Usa **View Session** para seguir el trabajo y vuelve a revisar los archivos modificados cuando llegue una nueva confirmación.

## Revisa la funcionalidad de juegos relacionados

Abre la PR correspondiente y revisa el código y las comprobaciones. Si quieres probar la rama en tu Codespace, ejecuta:

```bash
git fetch origin
git checkout <branch-name>
```

## Revisa las funciones de accesibilidad

Comprueba los selectores de modo, la persistencia de preferencias, los estilos y los atributos de accesibilidad. Ejecuta las comprobaciones pendientes antes de aprobar o combinar la PR.

## Resumen y próximos pasos

Has revisado e iterado sobre el trabajo del agente en la nube. Puedes asignar más incidencias, crear agentes personalizados para otros ámbitos o configurar `copilot-setup-steps.yml` para otra pila tecnológica.

[previous-lesson]: ../4-managing-agents/

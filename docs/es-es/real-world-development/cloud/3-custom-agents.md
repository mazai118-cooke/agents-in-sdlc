---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] son asistentes de IA especializados en tareas o ámbitos concretos. Se definen mediante archivos Markdown en `.github/agents` o, de forma global, en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con `name` y `description`, seguido de las instrucciones del agente.

### Agentes personalizados y aptitudes de agente

Un agente personalizado es quien realiza el trabajo; las aptitudes son herramientas que puede usar. Los agentes tienen su propia ventana de contexto y pueden orquestar aptitudes e incluso otros agentes.

> [!NOTE]
> No hay una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar el enfoque que mejor se adapte a tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

El equipo quiere mejorar la accesibilidad de Tailspin Toys con un modo de alto contraste que las personas puedan activar y desactivar.

## Revisa el agente de accesibilidad

Abre `.github/agents/accessibility.md`. Revisa `name`, `description`, las responsabilidades del agente y sus directrices para crear sitios accesibles.

## Crea y asigna una incidencia

Crea una incidencia que solicite un modo de alto contraste persistente y asígnala al agente personalizado **Accessibility agent** desde el cuadro **Assign to Copilot**.

## Resumen y siguiente paso

Has asignado una tarea de accesibilidad a un agente personalizado. A continuación, [supervisarás y dirigirás las sesiones de agente][next-lesson].

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/

---
title: "Ejercicio 3 - Prueba tu funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo de agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Antes de abrir una solicitud de incorporación de cambios, comprueba que el filtrado funciona en el navegador. Conectarás el servidor MCP de Playwright para que Copilot pueda controlar el navegador y probar la aplicación.

## ¿Qué es MCP?

Model Context Protocol (MCP) permite que los agentes de IA se conecten a herramientas y servicios externos. Los servidores MCP ofrecen herramientas que el agente puede usar.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código, confirma quién los publica y valora los permisos que necesitan.

## Añade Playwright MCP

Configura el servidor MCP de Playwright en VS Code siguiendo la documentación del [servidor MCP de Playwright][playwright-mcp]. Comprueba que el servidor esté conectado antes de continuar.

## Prueba la funcionalidad

Inicia la aplicación y pide a Copilot que abra el sitio con Playwright MCP, aplique filtros de categoría y editorial y compruebe que los resultados coinciden. Revisa el informe y corrige cualquier comportamiento inesperado.

## Resumen y siguiente paso

Has conectado Playwright MCP y probado la funcionalidad en un navegador. A continuación, [revisarás los agentes personalizados][next-lesson].

[playwright-mcp]: https://github.com/microsoft/playwright-mcp
[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/

---
title: "Lección 5: Personalizar y usar una skill de quality-checks"
description: "Explora la skill quality-checks existente, personaliza el formato de su informe y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Programar no consiste únicamente en escribir código. Ya has comprobado manualmente que funciona y has usado archivos de instrucciones para asegurarte de que sigue los estándares. Pero ¿qué ocurre con las pruebas, el lint y el resto de la integración continua (CI)?

Las **skills de agente** son adecuadas para estas tareas. Ayudan a Copilot a entender cómo ejecutar operaciones repetibles.

En esta lección:

- explorarás la skill `quality-checks` existente.
- personalizarás el formato de sus resultados.
- volverás a cargar la skill y la ejecutarás.

## Escenario

Tailspin Toys usa la skill `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Las skills de agente agrupan instrucciones de tareas reutilizables, scripts ejecutables y recursos auxiliares que el agente carga cuando los necesita. Una skill consiste en una carpeta con un archivo Markdown llamado `SKILL.md`. El frontmatter incluye un nombre y una descripción; el cuerpo explica qué hace la skill y cuándo debe usarse. La carpeta también puede incluir scripts y otros recursos.

> [!NOTE]
> Una skill no necesita archivos ni carpetas adicionales. La skill `quality-checks` de Tailspin Toys solo contiene `SKILL.md`, porque usa los comandos existentes del proyecto.

Las skills pueden estar en `.github/skills` para compartirlas y reutilizarlas en el repositorio o en la carpeta de skills del usuario `~/.copilot/skills`.

## Explorar la skill

Explora la skill `quality-checks` que creó el equipo de Tailspin Toys para ejecutar pruebas unitarias, lint y comprobaciones de tipos.

1. Vuelve a tu Codespace. En el editor, abre `.github/skills/quality-checks/SKILL.md`.
2. Lee el `name` y la `description` de la parte superior. La descripción ayuda a Copilot a decidir cuándo llamar a la skill.
3. Lee las instrucciones y observa cómo guían las pruebas y el lint.
4. Comprueba que la skill todavía no tiene una sección **Results output formatting**.

## Ejecutar la skill antes de modificarla

Puedes llamar a las skills directamente desde Copilot CLI o pedirlo en lenguaje natural. Pide a Copilot que ejecute las tres comprobaciones de la skill.

1. Vuelve a la conversación de filtrado en modo Interactive.
2. Envía esta instrucción:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Revisa el informe final.

## Personalizar el informe

Mejoremos el informe para que indique qué se ejecutó, si se completó correctamente y qué resultados proporcionaron las herramientas.

1. Vuelve a `.github/skills/quality-checks/SKILL.md`.
2. Añade esta sección al final del archivo:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. El archivo se guarda automáticamente.

## Ejecutar la skill actualizada

Copilot CLI puede volver a cargar las skills editadas sin reiniciar la conversación.

1. Escribe:

   ```plaintext
   /skills reload
   ```

2. Envía exactamente la misma instrucción:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Revisa el informe final y compáralo con el primero.

## Resumen y siguientes pasos

Has personalizado y utilizado una skill de agente existente. En esta lección:

- exploraste `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- personalizaste el formato de los resultados.
- volviste a cargar y ejecutaste la skill.

Ese cambio acompañará al filtrado en la PR de la funcionalidad. A continuación, permitirás que Copilot interactúe directamente con el sitio [mediante el servidor Playwright MCP][next-lesson].

## Más ejemplos de skills

Estos ejemplos de la comunidad sirven de referencia y no son tareas adicionales:

- [Especificación de Agent Skills][skill-spec]
- [Flujo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y script de exportación incluido: `drawio`][drawio-example]
- [Pruebas del navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing

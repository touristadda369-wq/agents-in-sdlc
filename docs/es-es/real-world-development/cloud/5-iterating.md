---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Administrar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia y añadir funcionalidad. Le pediste que documentara el código, creara una sección de juegos relacionados y añadiera mejoras de accesibilidad, incluidos los modos de alto contraste y claro. Revisarás los cambios y, si hace falta, pedirás a Copilot que los mejore.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al incorporar IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual de DevOps. Antes de activar la revisión para el resto del equipo, revisa las propuestas de Copilot para la documentación, los juegos relacionados y la accesibilidad.

## Seguridad y agente de GitHub Copilot en la nube

Como el agente trabaja de forma asíncrona y sin supervisión, se aplican restricciones para que el trabajo se realice de forma segura:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama en la que trabaja.
- El agente se ejecuta en GitHub Actions, en un entorno temporal independiente.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- De forma predeterminada, el acceso a recursos externos, incluidos los servidores MCP, está limitado.

## Revisar la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR) creada por el agente: la que añade documentación al código. La revisarás desde la interfaz habitual de PR de GitHub.com.

> [!NOTE]
> Es posible que veas una advertencia que indica que Copilot está bloqueado por un firewall. Es lo esperado: de forma predeterminada, Copilot tiene acceso limitado a recursos externos, incluidos los servidores MCP. Si quieres, puedes [personalizar o deshabilitar el firewall del agente en la nube][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista.
3. Abre la solicitud titulada, por ejemplo, **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR incluirá la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

4. Cuando la PR esté lista, selecciona **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, que incluirá comentarios TSDoc y otra documentación. Los cambios concretos pueden variar. Comprueba los comentarios TSDoc, las convenciones de TypeScript y los comentarios de cabecera que aportan las instrucciones personalizadas del ejercicio 2.
6. Cuando hayas revisado los cambios, vuelve a **Conversation** y desplázate hacia abajo.
7. Comprueba si hay flujos de trabajo pendientes de aprobación.
8. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Comprueba que los flujos de trabajo aparecen en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto Astro se superarán; puede tardar unos minutos.

## Pedir cambios a GitHub Copilot

El trabajo con Copilot no es un proceso unidireccional. Puedes mencionarlo en comentarios de la PR o en comentarios insertados en el código, igual que harías con otra persona del equipo. Copilot leerá los comentarios e iniciará otra sesión para resolverlos. Como los resultados son no deterministas, no hay una instrucción única que debas usar. Por ejemplo, puedes pedirle que:

- añada al principio de cada archivo de código un comentario breve que explique su función.
- añada comentarios TSDoc a los archivos TypeScript y Astro.
- cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y menciona a **@copilot**. Puedes usar una de las ideas anteriores.
2. Selecciona **View Session** para observar cómo Copilot inicia otra sesión y aplica los cambios.
3. Selecciona **Back to pull request** para volver a la PR.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, aparecerá una confirmación nueva en la PR.
5. Selecciona **Files changed** y revisa los cambios.

Puedes seguir iterando hasta que estés conforme. Después, marca la PR como lista para revisión y combínala.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la funcionalidad de juegos relacionados

Vuelve a la PR que Copilot creó para mostrar juegos relacionados en la página de detalles.

1. Abre el repositorio en GitHub.com y selecciona **Pull Requests**.
2. Selecciona la PR titulada, por ejemplo, **Show related games on the game details page**.
3. Selecciona **Files changed** y revisa el código generado.
4. Cuando termines, vuelve a **Conversation** y desplázate hacia abajo.
5. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

6. Comprueba que las comprobaciones del proyecto Astro se completan correctamente; pueden tardar unos minutos.
7. **Opcional:** cambia a la rama en tu Codespace para probar manualmente la funcionalidad. Sustituye `<branch-name>` por la rama creada por Copilot, por ejemplo, **copilot/fix-8**:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha creado la funcionalidad de juegos relacionados. Puedes pedirle cambios en comentarios de la pestaña **Conversation**, como ajustar el número de juegos o añadir comentarios de cabecera y TSDoc. Recuerda que esta tarea se asignó antes de actualizar las instrucciones personalizadas.

## Revisar las mejoras de accesibilidad

Por último, revisa la funcionalidad implementada por el agente personalizado de accesibilidad. La PR debería incluir el modo de alto contraste que asignaste en el ejercicio 3 y el modo claro que solicitaste desde el panel de agentes en el ejercicio 4.

1. Abre el repositorio en GitHub.com y selecciona **Pull Requests**.
2. Abre la PR titulada, por ejemplo, **Add high contrast mode to website**.
3. Si la PR aún tiene la etiqueta **[WIP]**, espera a que Copilot termine.
4. Selecciona **Files changed** y revisa la implementación. Presta atención a:
   - los controles para cambiar de modo.
   - el uso del almacenamiento local para guardar las preferencias.
   - los cambios CSS de los modos de alto contraste y claro.
   - los atributos de accesibilidad, la navegación con teclado y las etiquetas ARIA.
   - el código JavaScript/TypeScript que cambia de modo.
5. Cuando hayas revisado los cambios, vuelve a **Conversation**.
6. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

7. Comprueba que las comprobaciones del proyecto se superan.
8. **Opcional:** cambia a la rama en tu Codespace con `git fetch origin` y `git checkout <branch-name>`. Inicia la aplicación y prueba los modos de alto contraste y claro; confirma que funcionan y que la preferencia se conserva al volver a cargar la página.

El agente personalizado de accesibilidad ha orientado a Copilot para aplicar prácticas recomendadas. Si detectas algún problema, menciónalo en un comentario de la PR para pedir una actualización.

## Ejercicio opcional: seguir delegando

El agente en la nube resulta útil para trabajar en tareas reales del backlog mientras te ocupas de otras cosas. Para practicar, crea más incidencias y asígnaselas a Copilot. Por ejemplo:

- crear un formulario de interés para mecenas en la página de detalles del juego.
- implementar la paginación en la lista de juegos.
- añadir validación de entradas y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- **Revisaste los archivos de instrucciones personalizados del repositorio** para reconocer su efecto en el trabajo del agente.
- **Asignaste incidencias al agente de Copilot en la nube** y observaste cómo configura el entorno, planifica y trabaja de forma asíncrona.
- **Creaste y usaste un agente personalizado** de accesibilidad para añadir modos de alto contraste y claro.
- **Usaste la página de agentes de Copilot como panel de control** para supervisar y dirigir una sesión en curso.
- **Revisaste e iteraste sobre las PR del agente**, mencionando a `@copilot` para pedir cambios y aprobando los flujos de trabajo.

## Revisión y siguientes pasos

Has completado el recorrido del agente en la nube. Si quieres seguir aprendiendo, explora los otros recorridos:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración con MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, skills, un agente personalizado de control de calidad, Playwright MCP, Agent Merge y el comando opcional `/delegate`.

En tu propio repositorio, también puedes:

- asignar al agente una incidencia de refactorización o cobertura de pruebas.
- crear un agente personalizado para otro ámbito.
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente de Copilot en la nube][agent-firewall]

---

| [← Lección anterior: Administrar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/

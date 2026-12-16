---
title: "Ejercicio 2: Añadir funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios sencillos suelen requerir modificaciones en varios archivos y tareas como ejecutar pruebas. Un desarrollador tiene que localizar los archivos, hacer los cambios, ejecutar las pruebas, depurar, averiguar qué falta y volver a modificar el código. El modo agente de Copilot ayuda a coordinar estas tareas.

El modo agente trabaja de forma autónoma en el IDE: explora la estructura del proyecto, realiza cambios en los archivos necesarios, ejecuta pruebas y corrige los errores que encuentra. En este ejercicio lo usarás para añadir funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres se parecen, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en el IDE, con ciclos rápidos de comentarios e interacción. El agente en la nube trabaja de forma asíncrona como miembro del equipo, mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente explora el proyecto, identifica archivos y coordina cambios.
- el modo agente implementa funcionalidades en la interfaz de usuario y la capa de datos.
- revisar los cambios y las pruebas generados antes de combinarlos.

## Escenario

A medida que crece la lista de juegos, quieres que se puedan filtrar por categoría y editor. En el ejercicio anterior añadiste un ayudante de editores; ahora completarás con Copilot el resto del trabajo de datos, interfaz y pruebas.

## Ejecutar el sitio web Tailspin Toys

Antes de hacer cambios, explora el sitio para entender sus funciones actuales. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y sus detalles. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente la base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Los ayudantes de acceso a datos están en `src/lib/` y la interactividad se añade mediante scripts Astro `<script>` pequeños y acotados.

### Iniciar el sitio web

La tarea `npm run dev` inicia el servidor de desarrollo Astro.

1. Vuelve a tu Codespace. Después del ejercicio anterior, deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Actualiza `main` y crea una rama:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, aparecerá una dirección parecida a `http://localhost:4321`.
5. Abre el sitio manteniendo pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor.

> [!NOTE]
> En Codespaces, la URL de localhost se redirige a `https://<your-codespace-name>-4321.app.github.dev/`, un túnel privado al servidor del Codespace.

### Explorar el sitio web

Las funciones principales son:

- **Página de inicio**: muestra juegos de mesa con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, muestra más información, como el título, la descripción, el editor y la categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para empezar una conversación limpia. El modo y el modelo varían según el ejercicio.

La primera versión funciona, pero queremos añadir funciones. Pide a Copilot que muestre las incidencias del backlog creado a partir de la plantilla.

1. Selecciona **Agent** en el menú de agentes de Chat para que Copilot pueda planificar y hacer cambios en varios archivos, ejecutar comandos e invocar herramientas.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> Los autores no recomiendan un modelo concreto. El taller se creó con Claude Sonnet 4.5 para que las sugerencias fueran relativamente coherentes, pero los modelos de lenguaje son probabilísticos y tus resultados pueden ser distintos.

> [!NOTE]
> Por su naturaleza probabilística, Copilot puede usar un comando MCP diferente y aun así completar la tarea.

3. Envía esta instrucción:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que enumere las incidencias.
5. Revisa la lista y las prioridades propuestas.

## Revisar los archivos de instrucciones

Antes de pedirle al agente que genere código, revisa el archivo de instrucciones de interfaz de usuario que aporta contexto sobre cómo añadir funcionalidad.

1. En el Codespace, abre `.github/instructions/ui.instructions.md`.
2. Observa las directrices sobre arquitectura, diseño de componentes, pruebas y accesibilidad, y los enlaces a instrucciones para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas al archivo de instrucciones, lo que permite reutilizar contenido, dividir directrices complejas y ofrecer ejemplos.

## Implementar el filtrado

Para completar el filtrado, hay que modificar la lógica de datos en `src/lib/`, añadir o actualizar pruebas y crear la interfaz en la página de listado de juegos. Antes de combinar los cambios, hay que ejecutar las pruebas. El modo agente puede realizar estas tareas.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Ejemplo de selección del archivo de instrucciones UI](../../../_images/ex3-select-instructions-file.png)

3. Comprueba que **Agent** está seleccionado.
4. Comprueba que **Claude Sonnet 4.5** sigue seleccionado.
5. Envía esta instrucción:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza los archivos de datos, interfaz y pruebas, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> El proceso puede tardar varios minutos. Mientras trabaja, Copilot puede mostrar los controles **Keep** y **Undo**. No hace falta seleccionarlos hasta que termine.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.
8. Puede que algunas pruebas fallen durante el proceso. Copilot alternará entre la generación de código y las pruebas hasta completar la tarea sin detectar errores.
9. Revisa el código generado.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o por cualquier herramienta de IA.

10. Vuelve al navegador con el sitio y prueba la funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has usado el modo agente para ampliar el sitio de Tailspin Toys. Has aprendido cómo puede explorar el proyecto, hacer cambios coordinados en la interfaz y la capa de datos, y ayudarte a revisar cambios y pruebas antes de combinarlos.

A continuación, [probarás la funcionalidad con el servidor Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio de exploración adicional: implementar paginación

Cuando crezca la lista de juegos, será necesario paginarla. Usa lo aprendido para pedir a Copilot que añada paginación:

- sigue las prácticas recomendadas y usa los archivos de instrucciones existentes.
- decide si el usuario podrá elegir el tamaño de página o si será fijo.
- proporciona a Copilot el contexto necesario para implementar el comportamiento que quieres.
- itera y proporciona más contexto cuando haga falta; es normal hacerlo al trabajar con Copilot.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

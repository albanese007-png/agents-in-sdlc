---
title: "Ejercicio 2: Añadir funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios más sencillos suelen requerir modificar varios archivos y ejecutar tareas como pruebas. Normalmente hay que encontrar todos los archivos necesarios, hacer los cambios, ejecutar las pruebas, depurar, descubrir qué archivo se olvidó y volver a modificarlo. Para eso sirve el modo de agente de Copilot.

El modo de agente trabaja con mayor autonomía en el IDE. Explora la estructura del proyecto, realiza los cambios necesarios, ejecuta tareas como pruebas y corrige automáticamente los errores que encuentra. Veamos cómo utilizarlo para añadir funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres sean parecidos, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en tu IDE y permite ciclos de respuesta rápidos e interacción. El agente en la nube trabaja de forma asíncrona como miembro del equipo y se comunica contigo mediante incidencias y PR.

En este ejercicio aprenderás:

- cómo el modo de agente explora el proyecto, identifica archivos y coordina cambios;
- cómo implementar funciones en la interfaz de usuario y la capa de datos;
- cómo revisar los cambios y las pruebas antes de combinar el código.

## Escenario

A medida que crece la lista de juegos, queremos que las personas puedan filtrarlos por categoría y editorial. En el ejercicio anterior añadiste un helper de editoriales. Ahora completarás las tareas de la capa de datos, la interfaz y las pruebas con el modo de agente de Copilot.

## Ejecutar el sitio web de Tailspin Toys

Antes de hacer cambios, exploremos las funciones actuales del sitio. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de programación. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un marco de interfaz del lado del cliente. Los helpers de acceso a datos están en `src/lib/` y la interactividad se añade mediante un pequeño `<script>` de Astro con las API estándar del DOM.

### Iniciar el sitio web

La tarea `npm run dev` inicia el servidor de desarrollo de Astro.

1. Vuelve al codespace. Deberías estar en `main` después del ejercicio anterior.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, aparecerá una dirección similar a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321`, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección del servidor Astro en el terminal.

> [!NOTE]
> En un codespace, el enlace localhost del terminal redirige a `https://<your-codespace-name>-4321.app.github.dev/`, un túnel privado al servidor del codespace.

### Explorar el sitio web

La página principal muestra una lista de juegos de mesa con títulos, imágenes y descripciones. Al seleccionar un juego, se abre su página de detalles con el título, la descripción, la editorial y la categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Vuelve al codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; las instrucciones lo indicarán cuando corresponda.

La primera versión del sitio funciona, pero queremos añadir nuevas capacidades. La plantilla creó automáticamente un backlog de incidencias; pidamos a Copilot que lo muestre.

1. En el menú desplegable de agentes de Chat, selecciona **Agent**. El agente planifica e implementa cambios en varios archivos, ejecuta comandos del terminal y utiliza herramientas.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores no recomiendan un modelo sobre otro. Se utilizó Claude Sonnet 4.5 al crear este taller para obtener sugerencias relativamente coherentes, pero los modelos de lenguaje son probabilísticos y tus resultados pueden variar. Es normal.

> [!NOTE]
> Copilot puede utilizar un comando MCP diferente, pero debería completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que enumere las incidencias.
5. Revisa la lista generada y observa cómo Copilot prioriza los elementos según su posible utilidad para las personas usuarias.

## Revisar los archivos de instrucciones

Antes de pedirle al agente que genere código, revisa el archivo de instrucciones que proporciona contexto. Utilizarás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo añadir funciones al sitio.

1. En el codespace, abre `.github/instructions/ui.instructions.md`.
2. Revisa las pautas generales, que incluyen:
   - una descripción de la arquitectura;
   - principios de diseño de componentes, pruebas y accesibilidad;
   - enlaces a instrucciones específicas para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden incluir referencias a otros archivos de instrucciones y del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Así puedes reutilizar pautas, dividirlas en partes manejables y enlazar ejemplos y plantillas.

## Implementar el filtrado

Para completar el filtrado, hay que realizar al menos tres cambios:

- añadir o ajustar la lógica de filtrado en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del comportamiento;
- actualizar la página de listado de juegos con la interfaz de filtrado.

Además, las pruebas deben ejecutarse correctamente antes de combinar los cambios. El modo de agente puede encargarse de estas tareas.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context** → **Instructions** → **ui**.

   ![Seleccionar el archivo de instrucciones de interfaz de usuario](../../../_images/ex3-select-instructions-file.png)

3. Comprueba que **Agent** sigue seleccionado.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Comprueba que el modelo seleccionado sigue siendo **Claude Sonnet 4.5**.
5. Utiliza este prompt para implementar los requisitos de la incidencia:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza los helpers de datos, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> El proceso puede tardar varios minutos. Es posible que aparezcan los botones **Keep** y **Undo** mientras se generan cambios. Cuando termine, podrás aceptar o deshacer todos los cambios; no tienes que seleccionar esos botones mientras el agente todavía trabaja.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Copilot solicita permiso para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede que se produzcan pausas o que algunas pruebas fallen durante el proceso. Copilot alterna entre generar código y ejecutar pruebas hasta completar la tarea sin detectar errores.
9. Revisa el código generado para detectar posibles problemas.

   ![Sesión completa del modo de agente de Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio y explora la nueva funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has utilizado el modo de agente de GitHub Copilot para añadir funciones al sitio de Tailspin Toys. Has aprendido:

- cómo implementar funciones en la interfaz y la capa de datos;
- cómo explorar el proyecto, identificar archivos y coordinar cambios;
- cómo revisar los cambios y las pruebas antes de combinarlos.

A continuación, [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson] y abrirás una PR.

### Ejercicio adicional: implementar paginación

A medida que crezca la lista de juegos, será necesario habilitar la paginación. Utiliza las habilidades de este ejercicio y ten en cuenta lo siguiente:

- sigue las prácticas recomendadas y utiliza los archivos de instrucciones existentes;
- decide si las personas usuarias podrán seleccionar el tamaño de página o si será fijo;
- proporciona a Copilot la orientación necesaria en el prompt;
- itera y proporciona contexto adicional cuando sea necesario. Así se suele trabajar con Copilot.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

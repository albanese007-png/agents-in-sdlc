---
title: "Ejercicio 2: Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Pocas organizaciones están libres de deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que necesita actualizarse o solicitudes de funcionalidad relegadas porque no había tiempo para implementarlas. El agente en la nube de GitHub Copilot puede actualizar código y añadir funciones de forma autónoma. Al terminar, crea una PR en borrador para que una persona revise el resultado. Así puedes delegar tareas tediosas, acelerar el desarrollo y centrarte en el trabajo de mayor alcance.

Explorarás con el agente en la nube de Copilot:

- cómo personalizar el entorno de generación de código;
- cómo garantizar que las operaciones se realicen de forma segura;
- por qué es importante delimitar claramente las incidencias;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica. Los contratistas que crearon la primera versión del sitio dejaron la documentación en mal estado: de hecho, falta por completo. Como primer paso, el equipo quiere añadir comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles de cada juego. No hace falta una implementación pulida; solo algo que permita hacer pruebas de aceptación de la experiencia. Aunque esto bloquea al equipo, hay incidencias de mayor prioridad.

Son tareas que pueden quedar relegadas y que puedes asignar al agente en la nube de Copilot. Mientras trabaja de forma asíncrona, podrás ocuparte de otras tareas y volver después para revisar su trabajo.

## Presentación del agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano de forma similar a un desarrollador. Puedes, por ejemplo, [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Una vez asignada, Copilot crea una PR en borrador para registrar el progreso, configura un entorno y empieza a trabajar. Puedes explorar la sesión mientras se ejecuta o después de que termine. Cuando esté lista para revisión, te mencionará en la PR.

## La importancia de delimitar bien las instrucciones

GitHub Copilot no hace magia: no puedes saltarte el razonamiento. Incluso las tareas aparentemente sencillas pueden ser complejas; por eso, [delimita con cuidado las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a un programador colaborador con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian al añadir IA generativa.

## Instrucciones personalizadas de este repositorio

En ejercicios anteriores has visto cómo las instrucciones personalizadas orientan a Copilot. Si ya completaste el ejercicio práctico sobre instrucciones, habrás visto `.github/copilot-instructions.md` en acción. Si no, este es un buen momento para echarle un vistazo. Antes de asignar trabajo al agente, revisa los archivos de instrucciones que incluye este repositorio para reconocer después su efecto.

Abre los siguientes archivos en la interfaz web de GitHub o en un codespace:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: fíjate en los metadatos `applyTo`, que aplican las instrucciones a los archivos `**/*.test.ts`.

Cuando asignes al agente la incidencia **Code lacks documentation**, observa si la PR incluye comentarios TSDoc, convenciones de TypeScript y encabezados de archivo. Estos requisitos provienen de los archivos de instrucciones y los revisarás de nuevo en un ejercicio posterior.

## Configurar el entorno de desarrollo del agente

El desarrollo suele requerir un entorno específico y scripts de configuración. Lo mismo se aplica al agente, que trabaja de forma parecida a un ingeniero de software.

El agente utiliza [GitHub Actions][github-actions] como entorno. Puedes personalizarlo mediante un [flujo de trabajo de configuración especial][setup-workflow], definido en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de empezar. Así podrá acceder a las herramientas y dependencias necesarias. El repositorio ya incluye esta configuración para el taller: instala Node.js y las dependencias, los navegadores de Playwright y prepara y carga la base de datos SQLite de la aplicación Astro.

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para *tus pasos*. Copilot recibirá su propio token para sus operaciones.
    permissions:
      # Si quieres clonar el repositorio como parte de los pasos de configuración, por ejemplo, para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo clonas en esos pasos, Copilot lo hará automáticamente cuando terminen.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend y la aplicación: Node.js (ahora toda la aplicación utiliza Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos iniciales en SQLite local para que las compilaciones y pruebas dispongan de datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier flujo de trabajo de GitHub, pero tiene algunos aspectos importantes:

- Contiene un único trabajo llamado `copilot-setup-steps`, que se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la PR.
- El desencadenador `workflow_dispatch` permite ejecutarlo manualmente desde la pestaña **Actions** para comprobar que funciona, sin esperar a que Copilot lo inicie.

## Añadir documentación

Aunque todo el mundo reconoce la importancia de la documentación, muchos proyectos tienen información obsoleta o carecen de ella. Esta deuda técnica reduce la productividad y dificulta mantener el código o incorporar a nuevos miembros al equipo. Copilot destaca en la generación de documentación, así que le asignaremos esta incidencia para que trabaje en segundo plano. Revisarás el resultado en un ejercicio futuro.

1. En una nueva pestaña, ve a tu repositorio en github.com.
2. Selecciona **Issues** y, después, **New issue**.
3. Selecciona **Blank issue**.
4. Asigna el título `Code lacks documentation`.
5. Introduce esta descripción:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecciona **Create** para crear la incidencia.
7. En el lado derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación y, después, selecciona **Assign**.

    ![Asignar una incidencia a Copilot](../../../_images/shared-assign-copilot.png)

8. Abre la pestaña **Pull Requests** y abre la PR recién generada, cuyo título será similar a `[WIP]: Code lacks documentation`. Si todavía no aparece, espera un momento y actualiza la página.
9. Al cabo de unos minutos, Copilot debería crear una lista de tareas.

> [!NOTE]
> La lista puede tardar varios minutos en aparecer. Copilot está preparando el entorno mediante el flujo de trabajo anterior, analizando el proyecto y planificando la tarea.

10. Revisa las tareas que va a completar.
11. En la cronología de la PR, observa cuándo Copilot empieza a trabajar en la incidencia y selecciona **View session**.

    ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la página para ver el indicador actualizado.

12. Recorre la sesión en directo y observa cómo Copilot explora el código, analiza el estado, planifica el enfoque y crea código.

El proceso tardará varios minutos. Una ventaja importante del agente en la nube es que trabaja de forma asíncrona y te permite ocuparte de otras tareas. Aprovecharemos esa característica asignándole otra tarea y, mientras tanto, añadiremos funcionalidad a la aplicación.

## Añadir una sección de juegos relacionados a la página de detalles

El agente en la nube permite dividir el trabajo: puedes ocuparte de unas tareas mientras él se encarga de otras. Aunque añadir juegos relacionados quizá no lleve mucho tiempo, puedes emplearlo en otras tareas y asignar esta funcionalidad al agente.

1. Vuelve a tu repositorio en github.com.
2. Abre **Issues** → **New issue** → **Blank issue**.
3. Establece el título `Show related games on the game details page`.
4. Introduce esta descripción:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

5. Selecciona **Create** y, en el lado derecho, **Assign to Copilot** → **Assign**.

Poco después verás unos 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando en ella. El agente funciona de forma similar a un ingeniero de software: no hace falta supervisarlo continuamente; puedes revisar el resultado cuando termine. Ahora nos centraremos en crear y utilizar agentes personalizados.

## Resumen y siguientes pasos

En esta lección has explorado el [agente en la nube de GitHub Copilot][copilot-agents]. Puedes asignarle incidencias para que trabaje de forma asíncrona en deuda técnica, nuevas funcionalidades o migraciones de código entre marcos.

Has explorado estos conceptos:

- personalizar el entorno de generación de código;
- realizar las operaciones de forma segura;
- delimitar claramente las incidencias;
- asignar incidencias a Copilot.

Mientras el agente en la nube trabaja, puedes crear y utilizar agentes personalizados. También puede usar servidores MCP y las instrucciones personalizadas que has explorado en módulos anteriores.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

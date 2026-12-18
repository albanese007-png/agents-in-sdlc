---
title: "Ejercicio 4: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los dos últimos ejercicios has pedido al agente en la nube de Copilot que se ocupe de tres tareas diferentes para mejorar la experiencia y añadir funcionalidad. Aunque trabaja de forma autónoma y asíncrona, es importante poder supervisar esas tareas.

Hay varias herramientas para gestionar las tareas asignadas al agente, como la [página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver las tareas de los agentes que tienen PR abiertas, explorar las operaciones realizadas y orientar una sesión que esté en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas;
- orientarás una sesión en curso para pedir funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo ha decidido que también sería un buen momento para añadir un modo claro. Como ya se están actualizando los estilos y la funcionalidad de alternancia, parece lógico incluirlo. Orientarás al agente para que añada el modo claro además del modo de alto contraste.

## Revisar las tareas del agente en la nube

Veamos el estado actual de las tareas asignadas al agente en la nube de Copilot.

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas del panel principal y del panel izquierdo. Deberías ver las tareas que asignaste, entre ellas:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en curso y revisa las acciones que ha realizado Copilot, como obtener el código del repositorio, preparar el entorno, configurar servidores MCP y completar distintos pasos de la tarea.

> [!NOTE]
> Las acciones que aparezcan dependen del estado de la tarea y del enfoque que haya seguido Copilot.

4. Observa también el panel de PR de la derecha, que permite ver la PR y los archivos modificados.

## Orientar al agente en la nube

Ya has visto las tareas activas. Ahora pidamos al agente que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto dependerá del nombre que le haya dado Copilot y del estado del trabajo.

    ![Sesión de accesibilidad en el centro de control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos hasta que la sesión indique que ha terminado de preparar el entorno y ha empezado a trabajar.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, introduce este prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Diálogo para orientar una tarea activa del agente en la nube](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot lo recibe e incorpora a su flujo de trabajo.

## Dejar que Copilot trabaje

Copilot incorporará la nueva solicitud cuando termine el paso en el que estaba trabajando. Como antes, tardará varios minutos; puedes aprovechar para repasar lo aprendido hasta ahora.

## Resumen y siguientes pasos

En esta lección has explorado la página de agentes de Copilot, el centro de control para supervisar y orientar tareas del agente en la nube. Puedes realizar un seguimiento de tareas activas y completadas, revisar el trabajo y redirigir una sesión en curso para ajustar el alcance o dar indicaciones.

Has explorado estos conceptos:

- utilizar el centro de control y la página de agentes para supervisar tareas;
- redirigir una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot termina de trabajar en las funciones de accesibilidad, puedes [iterar sobre las PR que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

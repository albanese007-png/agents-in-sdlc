---
title: "Ejercicio 3: Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot son asistentes de IA especializados que puedes adaptar a tareas o ámbitos concretos de tu flujo de desarrollo. Se definen mediante archivos Markdown en la carpeta `.github/agents` del repositorio. Estos archivos proporcionan instrucciones, prácticas recomendadas, patrones de programación y conocimientos del dominio para que Copilot realice determinados tipos de trabajo de forma más eficaz. Los equipos pueden codificar su experiencia en agentes reutilizables: uno de accesibilidad que aplique las directrices de [WCAG][wcag], uno de seguridad que siga prácticas seguras de programación o uno de pruebas que mantenga patrones coherentes.

Los archivos de agentes personalizados se guardan en `.github/agents` del proyecto o, de forma global, en `~/.copilot/agents`. Cada archivo tiene metadatos YAML con al menos los campos `name` y `description`, seguidos de un prompt Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Diferencias entre los agentes personalizados y las habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] tienen algunos aspectos en común: ambos se definen principalmente mediante archivos Markdown que explican a una IA cómo realizar ciertas operaciones. La diferencia más sencilla es que un **agente personalizado** es el trabajador y las **habilidades** son sus herramientas.

Los agentes personalizados tienen su propia ventana de contexto y coordinan habilidades e incluso otros agentes para realizar el trabajo. En este taller, el agente de accesibilidad revisará y actualizará el sitio de acuerdo con las directrices de accesibilidad; para hacerlo, podría utilizar habilidades de flujo de PR o de ejecución y gestión de pruebas.

> [!NOTE]
> No existe una única forma correcta de crear agentes personalizados. Como ocurre con cualquier herramienta de IA, prueba distintas opciones e itera para encontrar lo que funciona en cada entorno y situación.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

En este ejercicio explorarás:

- cómo se definen los agentes personalizados;
- cómo asignarles tareas.

## Escenario

Tailspin Toys quiere que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades visuales o preferencias. Comentarios recientes indican que algunas personas tienen dificultades para leer el tema oscuro debido al escaso contraste entre el texto y el fondo. El equipo de diseño ha solicitado un modo de alto contraste que se pueda activar y desactivar.

Como la accesibilidad es importante, queremos implementar esta funcionalidad cuanto antes. Para ello, utilizaremos un agente personalizado.

## Revisar el agente de accesibilidad

Ya hay un agente personalizado de accesibilidad preparado. Revisemos su contenido para entender cómo orientará a Copilot.

1. Vuelve al codespace y abre `.github/agents/accessibility.md`.
2. Observa los campos YAML `name` y `description` de los metadatos.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios en los metadatos de un agente personalizado.

3. Revisa las secciones siguientes, que describen:
   - las responsabilidades principales al generar código para un sitio web accesible;
   - las prácticas recomendadas de accesibilidad;
   - ejemplos de código HTML, CSS y JavaScript;
   - errores y problemas comunes.

## Crear y asignar una incidencia

El panel de agentes es el centro de control de los agentes de tu entorno. Puedes asignar tareas, supervisarlas y proporcionar indicaciones adicionales. Asignemos a Copilot la creación del modo de alto contraste.

1. Ve a tu repositorio y selecciona **Issues** → **New issue** → **Blank issue**.
2. Establece el título `Add high contrast mode to website`.
3. Introduce esta descripción:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

4. Selecciona **Create** y, en el lado derecho, **Assign to Copilot**.
5. En la lista de agentes personalizados, selecciona **Accessibility agent** y, después, **Assign**.

    ![Asignación del agente en la nube con el agente de accesibilidad seleccionado](../../../_images/ex5-select-custom-agent.png)

Copilot empezará a trabajar en segundo plano.

## Resumen y siguientes pasos

En esta lección has explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes especializados en tareas y ámbitos concretos. Permiten codificar la experiencia y los estándares del equipo en agentes reutilizables que orientan el trabajo de Copilot.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados;
- cómo asignarles tareas.

Mientras Copilot implementa el modo de alto contraste, aprenderás a [supervisar y orientar la sesión del agente][next-lesson] desde el centro de control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Prepararse para usar agentes personalizados en una organización][org-custom-agents]
- [Prepararse para usar agentes personalizados en una empresa][enterprise-custom-agents]

---

| [← Lección anterior: Agente en la nube de GitHub Copilot][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents

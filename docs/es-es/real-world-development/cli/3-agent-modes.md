---
title: "Lección 3: Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia e Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una pequeña función al proyecto, pero los cambios mayores necesitan un proceso más sólido. GitHub Copilot CLI está diseñado para adaptarse al flujo de trabajo de una organización y ayudarnos a crear lo adecuado de la manera correcta. En esta lección iniciaremos un proceso de desarrollo con agentes a partir de una incidencia; comprobaremos que el código es válido, que la función se comporta como se espera y que finalmente se integra en el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama durante el flujo de trabajo de esta función. Normalmente se usarían ramas o PR diferentes para distintos tipos de archivos, pero seguiremos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una conversación de Copilot a partir de una incidencia de GitHub;
- definirás requisitos en el modo Plan;
- implementarás la función en el modo Autopilot;
- revisarás el código;
- probarás manualmente la función en un navegador reenviado.

Durante el trabajo actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás validación MCP, crearás un agente de QA y abrirás la PR de la función.

## Escenario

El catálogo de Tailspin Toys está creciendo y las personas visitantes necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero antes de programar hay que acordar algunos detalles, como la combinación de categorías. Utilizarás el modo Plan para tomar esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

La IA generativa no cambia los fundamentos del desarrollo; los hace aún más importantes. Un flujo habitual consiste en:

1. Partir de una incidencia que describa el trabajo.
2. Planificar lo que se va a crear.
3. Programar y revisar el código.
4. Ejecutar pruebas para validar el código.
5. Probar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Combinar el código después de revisarlo y superar la integración continua.

> [!NOTE]
> Los detalles varían entre equipos y organizaciones, pero la mayoría de los procesos siguen un patrón parecido.

Seguir este enfoque ayuda a comprobar que el código generado por IA cumple los requisitos y pasa por el mismo proceso de validación que el código escrito manualmente.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: colaboras con el agente. Propone cambios y espera tus indicaciones.
- **Plan**: el agente prepara un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en Plan, revisa el plan y, después, utiliza Autopilot para implementarlo.

## Empezar por la incidencia

Antes de trabajar en el filtrado, vuelve al codespace y prepara el repositorio y el terminal.

1. Vuelve al codespace. Si está detenido, reinícialo.
2. Confirma que la PR de valoración por estrellas se ha combinado.
3. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Con las flechas, selecciona **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia al prompt y volver a la pestaña **Session**.

Verás que el prompt empieza con `#7` (o un número similar). El carácter `#` añade al contexto una incidencia o PR de GitHub.

## Planificar la función de filtrado

La planificación permite acordar el enfoque antes de implementar una función o realizar una tarea. Es útil dedicar tiempo a planificar las tareas complejas. Cambia al modo Plan y pide a Copilot que cree un plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para seleccionar Plan. Comprueba que el indicador debajo del prompt muestre **Plan**.
2. Después de la referencia a la incidencia, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot explorará el proyecto y determinará el mejor enfoque.

3. Puede que Copilot pregunte cómo debería funcionar el filtrado. Responde según tus preferencias; no hay respuestas incorrectas.
4. Cuando termine el plan, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Lee el plan y pide que revise cualquier parte que no se ajuste a tus decisiones.

## Aprobar Autopilot

Una vez redactado y revisado el plan, puedes pedir a Copilot que lo implemente.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión.
2. Comprueba que el indicador de modo muestre **Autopilot**.
3. Observa cómo Copilot sigue el plan, genera código y ejecuta pruebas.

> [!NOTE]
> Al aprobar el plan, la implementación puede empezar inmediatamente; revísalo antes. Si Copilot informa de dependencias ausentes o conflictos de puertos, resuelve primero el problema de configuración y no des por terminadas las comprobaciones.

## Revisar y verificar la implementación

Antes de integrar el código generado, revísalo como cualquier otro cambio.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para volver a Interactive. El indicador ya no debe mostrar **Plan** ni **Autopilot**.
2. Escribe `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara los cambios con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando termines de revisar, pulsa <kbd>Esc</kbd> para salir de la vista diff.
5. Revisa los resultados de las comprobaciones y pide a Copilot que resuelva cualquier fallo.

## Explorar la nueva funcionalidad

El código parece correcto, pero ¿funciona? Inicia la aplicación y abre el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba los filtros de categoría y editorial, así como las combinaciones acordadas en el plan.
4. Comprueba que el reinicio y los resultados vacíos se comporten según la incidencia y tus decisiones.
5. Vuelve al codespace y pide a Copilot que detenga el servidor de desarrollo.

## Resumen y siguientes pasos

Has utilizado distintos modos de conversación para crear y revisar una función. En esta lección:

- has iniciado una conversación de Copilot a partir de una incidencia de GitHub;
- has definido requisitos en el modo Plan;
- has implementado la función con Autopilot;
- has revisado el código;
- has probado manualmente la función en un navegador reenviado.

A continuación, profundizarás en cómo generar código que siga las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/

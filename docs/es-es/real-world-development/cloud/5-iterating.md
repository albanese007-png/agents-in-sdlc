---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia y añadir funcionalidad: documentar el código, crear una sección de juegos relacionados e implementar funciones de accesibilidad, incluidos los modos de alto contraste y claro. Revisemos los cambios y, si hace falta, demos indicaciones a Copilot para mejorarlos.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al añadir IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual de DevOps. Antes de habilitar la revisión para el resto del equipo, revisaremos las sugerencias de Copilot para la documentación, los juegos relacionados y las funciones de accesibilidad.

## Seguridad y agente en la nube de GitHub Copilot

Como el agente en la nube realiza tareas de forma asíncrona y sin supervisión, se aplican restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utilizará para el código.
- El agente se ejecuta en GitHub Actions y crea un entorno independiente y efímero.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- De forma predeterminada, el [acceso a recursos externos está limitado](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisar la documentación generada

Empecemos con la primera PR generada por el agente: añadir documentación al código. Utilizarás la interfaz estándar de PR de GitHub.com.

> [!NOTE]
> Es posible que veas una advertencia indicando que un cortafuegos bloqueó a GitHub Copilot. Es **lo esperado**, ya que el acceso a recursos externos, incluidas las llamadas a servidores MCP externos, está limitado de forma predeterminada. Si quieres, puedes [personalizar o deshabilitar el cortafuegos del agente][agent-firewall].

1. Vuelve a tu repositorio en github.com y abre la pestaña **Pull Requests**.
2. Abre la PR titulada **Add missing documentation** o algo similar.

> [!NOTE]
> Si Copilot todavía trabaja en la tarea, la PR tendrá la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

3. Cuando la PR esté lista, selecciona **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

4. Explora el código actualizado, que incluirá comentarios TSDoc y otra documentación. El resultado exacto puede variar. Comprueba los comentarios TSDoc, las convenciones de TypeScript y los encabezados de archivo: provienen de los archivos de instrucciones que revisaste al principio del ejercicio 2.
5. Si los cambios son correctos, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Busca el indicador de flujos de trabajo pendientes de aprobación. Si los hay, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

7. Los flujos de trabajo aparecerán en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro pasarán. Esto puede tardar unos minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una PR no es una comunicación unidireccional. Puedes mencionarlo en comentarios de la PR o en comentarios en línea del código, igual que a otros miembros del equipo. Copilot verá el comentario e iniciará otra sesión para resolverlo. Como los resultados no son deterministas, no hay un prompt único que debas utilizar. Puedes pedirle, por ejemplo:

- que añada encabezados breves al principio de cada archivo de código;
- que añada comentarios TSDoc a archivos TypeScript y Astro;
- que cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que solicite un cambio en la documentación y menciona a **@copilot**. Puedes elegir una de las ideas anteriores u otra mejora.
2. Selecciona **View Session** para ver cómo Copilot inicia una nueva sesión y realiza los cambios. **Back to pull request** te lleva de vuelta a la PR.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

3. Cuando Copilot termine, aparecerá una confirmación nueva en la PR. Selecciona **Files changed** y revisa los cambios.

Puedes seguir iterando hasta que estés conforme. Después, convierte la PR en lista para revisión y combínala.

![Convertir una PR en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la función de juegos relacionados

Ahora vuelve a la PR que Copilot generó para la incidencia sobre los juegos relacionados.

1. Vuelve a tu repositorio en GitHub.com y abre **Pull Requests**.
2. Selecciona la PR titulada **Show related games on the game details page** o algo similar.
3. Abre **Files changed** y revisa el código generado.
4. Si todo está bien, vuelve a **Conversation**. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

5. Revisa las comprobaciones de la PR. Si todo va bien, las comprobaciones de la aplicación Astro pasarán.
6. **Opcional:** cambia a la rama en tu codespace para probar manualmente la función. Sustituye `<branch-name>` por el nombre de la rama de Copilot, por ejemplo, **copilot/fix-8**:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot ha creado la función. Como antes, puedes pedirle cambios con un nuevo comentario en la pestaña **Conversation**. Por ejemplo, puedes modificar el número de juegos relacionados o solicitar los encabezados y comentarios TSDoc que no se le pidieron al asignar la incidencia, antes de actualizar las instrucciones personalizadas.

## Revisar las funciones de accesibilidad

Por último, revisemos las funciones implementadas con el agente personalizado de accesibilidad. La PR debería incluir el modo de alto contraste solicitado en el ejercicio 3 y el modo claro que pediste desde el centro de control en el ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com y abre **Pull Requests**.
2. Selecciona la PR titulada **Add high contrast mode to website** o algo similar.

> [!NOTE]
> Si Copilot todavía trabaja en la tarea, la PR mostrará **[WIP]**. Espera a que termine; puede tardar unos minutos.

3. Abre **Files changed** y revisa la implementación. Presta atención a:
   - los controles para cambiar de modo;
   - el uso del almacenamiento local para guardar las preferencias;
   - los cambios CSS o de estilo para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como etiquetas ARIA y navegación con teclado;
   - el código JavaScript o TypeScript que controla el cambio de modo.
4. Vuelve a **Conversation**. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

5. Comprueba que los flujos de trabajo y las comprobaciones del proyecto terminen correctamente.
6. **Opcional:** cambia a la rama en tu codespace para probar manualmente las funciones de accesibilidad:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Inicia la aplicación y prueba los controles de los modos de alto contraste y claro en el navegador. Comprueba también que las preferencias se conservan al volver a cargar la página.

El agente personalizado de accesibilidad ayudó a orientar a Copilot para que implementara estas funciones siguiendo las prácticas recomendadas. Si detectas problemas o mejoras de accesibilidad, puedes pedir cambios mencionando a **@copilot** en un comentario.

## Ejercicio opcional: seguir delegando

El agente en la nube resulta útil cuando puede ocuparse de elementos reales del backlog mientras tú trabajas en otra cosa. Para practicarlo, crea algunas incidencias más en el repositorio y asígnaselas a Copilot. Algunas ideas:

- crear un formulario para indicar el interés de quienes apoyan un juego en su página de detalles;
- implementar la paginación en la página de juegos;
- añadir validación de entradas y gestión de errores a los métodos de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizados del repositorio** para reconocer después su efecto en el trabajo del agente.
- **Has asignado incidencias al agente en la nube de Copilot** y has visto cómo prepara el entorno, planifica y trabaja de forma asíncrona.
- **Has creado y utilizado un agente personalizado** para implementar modos de alto contraste y claro.
- **Has utilizado la página de agentes de Copilot como centro de control** para supervisar y orientar una sesión.
- **Has revisado e iterado sobre las PR del agente**, mencionando a `@copilot` para solicitar cambios y aprobando flujos de trabajo.

## Revisión y siguientes pasos

Has completado el recorrido del agente en la nube. Si quieres seguir explorando, los otros recorridos complementan lo que has practicado:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo de agente de Copilot Chat y la integración con MCP directamente desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente de QA personalizado, MCP de Playwright, Agent Merge y el puente opcional `/delegate` al agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asigna al agente una incidencia de refactorización o cobertura de pruebas;
- crea un agente personalizado para otro ámbito;
- configura `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el agente en la nube][cloud-agent-best-practices]
- [Configurar el cortafuegos del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/

---
title: "Ejercicio 5: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando utilizas el modo de agente de GitHub Copilot, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como trabaja en tu máquina en tiempo real, Copilot Chat en VS Code muestra las llamadas a herramientas y las ediciones conforme se realizan. Puedes revisar cada diff, aceptar o rechazar cambios y orientar la conversación con prompts de seguimiento sin salir del editor.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad;
- revisarás y aceptarás las ediciones propuestas;
- orientarás la sesión para añadir un control de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un control para el modo claro, para quienes consideran demasiado oscuro el tema predeterminado. En vez de iniciar una conversación nueva, ampliarás la sesión existente.

## Supervisar el progreso de Copilot

La vista Copilot Chat muestra los pasos del agente: archivos que explora, comandos que ejecuta y cambios que propone. Cada edición se muestra en el chat con un diff y los controles **Keep** y **Undo**.

1. Vuelve a Copilot Chat desde el ejercicio 4.
2. Mientras trabaja el agente, recorre el chat para ver las llamadas a herramientas, lecturas y ediciones de archivos y los comandos del terminal.
3. Cuando proponga una edición, el diff aparecerá en línea:
   - selecciona **Keep** para aceptar el cambio;
   - selecciona **Undo** para revertirlo y pedir al agente que vuelva a intentarlo.
4. También puedes abrir el indicador **Files changed** de la parte superior para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta requiere permiso —por ejemplo, para ejecutar un comando del terminal—, el agente se detendrá y mostrará una solicitud **Allow**. Aprueba solo los comandos que te parezcan adecuados.

5. Espera a que termine de implementar el modo de alto contraste. Aparecerá un mensaje final con un resumen de los cambios.

## Orientar al agente para añadir el modo claro

El modo de alto contraste ya está implementado. Ahora ampliarás la misma conversación para añadir un control de modo claro. Como continuarás en la misma sesión, el agente conservará el contexto de su trabajo: los componentes modificados, el enfoque de estilos y el uso de almacenamiento local.

1. Envía este prompt de seguimiento desde Copilot Chat:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente revisará sus cambios previos y propondrá cambios para el modo claro.
3. Revisa cada edición a medida que aparezca y selecciona **Keep** o **Undo**.
4. Si el agente sigue un enfoque que no quieres —por ejemplo, reorganiza demasiado la interfaz de controles—, puedes detenerlo con **Stop** junto al cuadro de entrada y enviar una aclaración.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de nuevo. Utiliza prompts de seguimiento para solicitar ajustes («simplifica el CSS y utiliza variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer control; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también métodos abreviados de teclado para ambos controles»).

## Revisar el conjunto de cambios

Antes de confirmar el trabajo, revisa todos los archivos modificados por el agente.

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos. Deberías ver cambios en componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos y revisa los diffs. Comprueba los patrones de accesibilidad indicados por el agente personalizado: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has utilizado el modo de agente de Copilot Chat para supervisar y orientar una sesión en curso: has revisado ediciones de archivos, aceptado o rechazado cambios y enviado prompts de seguimiento sin perder el contexto.

Has aprendido:

- a supervisar el trabajo de un agente en tiempo real;
- a aceptar y rechazar ediciones individuales;
- a orientar una sesión en curso mediante prompts de seguimiento.

En la [siguiente lección][next-lesson], publicarás los cambios de accesibilidad como una PR y revisarás el trabajo del agente personalizado local durante el taller.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

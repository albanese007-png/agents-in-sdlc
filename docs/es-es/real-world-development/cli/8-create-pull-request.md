---
title: "Lección 8: Crear y combinar la PR de la función"
description: "Revisa el filtrado, las instrucciones, la habilidad actualizada, el perfil de QA y las pruebas; crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las instrucciones, la actualización de la habilidad, el perfil de aseguramiento de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlos en conjunto y abrir una solicitud de incorporación de cambios (PR). La PR de valoración por estrellas la combinaste manualmente; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la habilidad y el agente de QA en varias PR. Para agilizar el taller, has mantenido todo el trabajo de filtrado y calidad en una conversación y una rama.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- inspeccionarás los cambios de la función y las pruebas de verificación;
- crearás la PR de filtrado;
- habilitarás Agent Merge después de revisar los cambios y confirmarás que la PR se ha combinado.

## Escenario

Has utilizado Copilot para planificar, implementar y verificar el filtrado. Tailspin Toys quiere automatizar el trabajo restante de la PR sin renunciar a que el desarrollador autorice la combinación.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para integrar una solicitud de incorporación de cambios. Cuando lo habilitas, Copilot resuelve los bloqueos de la PR —corrige errores de integración continua (CI), responde a comentarios de revisión y vuelve a aplicar cambios sobre la rama base cuando hace falta— y, después, habilita la combinación automática de GitHub si el repositorio la permite.

Hasta ahora has seleccionado manualmente **Merge pull request**. Agent Merge puede encargarse de ese proceso, pero debes revisar el trabajo y confirmar que está listo antes de activarlo.

## Utilizar Agent Merge para gestionar la PR

Revisemos los cambios y creemos la PR. Después, Agent Merge podrá encargarse del proceso restante.

1. Vuelve al codespace.
2. Abre el cuadro de agentes con `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con `/pr create`.
5. Activa Agent Merge mediante `/pr agentmerge`.
6. Copilot supervisará la integración continua de la PR y, cuando se completen correctamente todas las comprobaciones, la combinará.
7. Confirma que Copilot indique algo parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si se bloquea, revisa el motivo indicado y completa manualmente la combinación revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación y, ahora, gestión de la PR. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la PR;
- has inspeccionado los cambios completos de la función y las pruebas de verificación;
- has creado la PR de filtrado;
- has habilitado Agent Merge después de revisar los cambios y has confirmado la combinación.

A continuación, [explorarás comandos de barra útiles de Copilot CLI][next-lesson] para gestionar contexto, modelos y uso compartido, y para delegar trabajo en la nube de forma opcional.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

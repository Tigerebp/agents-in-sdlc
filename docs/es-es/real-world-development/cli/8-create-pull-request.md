---
title: "Lección 8 - Crea y combina la PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas en conjunto; después, crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Ha llegado el momento de revisarlos en conjunto y abrir una solicitud de incorporación de cambios. Tú mismo combinaste la solicitud de incorporación de cambios (PR) de las valoraciones con estrellas; esta vez dejarás que **Agent Merge** se encargue del proceso.

> [!NOTE]
> Normalmente, dividiríamos la función, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente de QA en varias PR. Para simplificar el taller, has mantenido todo el trabajo de filtrado y control de calidad en una sola conversación y una sola rama, y lo incluirás en una PR.

En esta lección aprenderás a:

- entender qué es Agent Merge y cómo automatiza el ciclo de combinación.
- inspeccionar todos los cambios de la función y las pruebas de verificación.
- crear la PR de filtrado.
- habilitar Agent Merge solo después de revisar los cambios y confirmar que la PR se ha combinado.

## Escenario

Durante el flujo de trabajo de filtrado, has usado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR, pero manteniendo el control de la autorización para combinarla en manos del desarrollador.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo restante para integrar una solicitud de incorporación de cambios. Al habilitarlo, Copilot resuelve los bloqueos de la PR: corrige los errores de las comprobaciones de integración continua (CI), responde a los comentarios de revisión y vuelve a basar la rama cuando sea necesario. Después, habilita la combinación automática de GitHub si el repositorio lo permite.

Hasta ahora, tú mismo has seleccionado **Merge pull request**. Agent Merge puede encargarse de ello. Revisa el trabajo y asegúrate de que está listo antes de habilitar Agent Merge.

## Usa Agent Merge para administrar la PR

Ya has creado todo el código. Vamos a revisarlo, crear la PR y dejar que Agent Merge se encargue del resto del proceso.

1. Vuelve al codespace.
2. Escribe `/agent` para abrir el cuadro de diálogo del agente.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea una PR con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo termine correctamente, la combinará.
7. Confirma que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, las reglas de protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si algo bloquea la combinación, lee el motivo indicado y, cuando el repositorio lo permita, completa manualmente el proceso después de revisarlo.

## Resumen y pasos siguientes

Has automatizado varias partes del proceso de desarrollo: la generación de código, las pruebas y la validación del código y, ahora, el proceso de la solicitud de incorporación de cambios. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de combinación.
- has inspeccionado todos los cambios de la función y las pruebas de verificación.
- has creado la PR de filtrado.
- has habilitado Agent Merge solo después de revisar los cambios y has confirmado que la PR se ha combinado.

A continuación, [explorarás comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Administrar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

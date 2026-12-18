---
title: "Lição 8 - Criar e mesclar o PR do recurso"
description: "Revise juntos a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma branch. É hora de revisá-los juntos e abrir um pull request. Você integrou o pull request das avaliações por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações das instruções, a atualização da skill e o agente de QA em alguns PRs diferentes. Para tornar o workshop mais direto, mantemos todo o fluxo de filtragem e qualidade em uma conversa e uma branch, e todo esse trabalho será incluído neste PR.

Nesta lição, você:

- entenderá o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- analisará o conjunto completo de alterações do recurso e as evidências de verificação;
- criará o PR da filtragem;
- habilitará o Agent Merge somente depois da revisão e confirmará que o PR foi integrado.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora a Tailspin Toys deseja automatizar o restante do trabalho do PR, mantendo a autorização do merge sob controle do desenvolvedor.

## Apresentando o Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para integrar um pull request. Ao habilitá-lo, o Copilot resolve o que está bloqueando o PR — corrige falhas de integração contínua (CI), responde a comentários de revisão e faz rebase quando necessário — e, depois, ativa o merge automático do GitHub quando o repositório permite.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar o PR

Com todo o código criado, vamos revisá-lo juntos, criar o PR e permitir que o Agent Merge gerencie o restante do processo.

1. Retorne ao seu Codespace.
2. Abra o diálogo do agente digitando `/agent`.
3. Selecione **Default** na lista de opções e pressione <kbd>Enter</kbd>.
4. Crie um novo PR com o comando `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua no PR. Depois que tudo passar, ele fará o merge.
7. Confirme que você vê uma mensagem do Copilot semelhante a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteção de branch, filas de merge, configurações do repositório ou permissões ausentes. Se ele estiver bloqueado, leia o motivo informado e conclua o merge manualmente após a revisão, caso seu repositório permita.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo geração de código, testes e validação, e agora o processo de pull request. Você:

- entendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- analisou o conjunto completo de alterações do recurso e as evidências de verificação;
- criou o PR da filtragem;
- habilitou o Agent Merge somente depois da revisão e confirmou que o PR foi integrado.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

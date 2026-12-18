---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando você coloca o GitHub Copilot no modo de agente, ele trabalha de forma autônoma: explora sua base de código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho acontece na sua máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição de arquivo à medida que ocorre. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e orientar a conversa com prompts de acompanhamento.

Neste exercício, você:

- monitorará o trabalho do agente de acessibilidade em tempo real;
- revisará e aceitará as edições propostas;
- orientará o agente durante a sessão para adicionar um modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design fez um pedido adicional: também quer um modo claro para pessoas que considerem o tema padrão muito escuro. Em vez de começar uma conversa nova do zero, você orientará a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa realizada pelo agente — arquivos explorados, comandos executados e alterações propostas. Cada edição aparece na conversa, com um diff e controles **Keep** / **Undo**.

1. Retorne à visualização do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, role a conversa para acompanhar cada chamada de ferramenta. Você verá leituras de arquivos, edições e comandos de terminal para os quais ele solicita permissão.
3. Quando o agente propor uma edição:
    - Selecione **Keep** para aceitar a alteração.
    - Selecione **Undo** para reverter a alteração e permitir que o agente faça outra tentativa.
4. Você também pode abrir o indicador **Files changed** na parte superior da conversa para ver todos os arquivos alterados durante esta sessão.

> [!NOTE]
> Se uma chamada de ferramenta solicitar permissão — por exemplo, para executar um comando no terminal — o agente pausará e mostrará um prompt **Allow**. Aprove apenas os comandos com os quais você se sente confortável.

5. Aguarde o agente concluir o modo de alto contraste. Você deverá ver uma mensagem final resumindo as alterações feitas.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, você ampliará a mesma conversa para adicionar o modo claro. Como a sessão continuará no mesmo chat, o agente manterá todo o contexto do trabalho anterior — incluindo componentes alterados, abordagem de estilo e padrão de armazenamento local.

1. Na entrada do Copilot Chat, envie o seguinte prompt de acompanhamento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente continuará a partir do ponto atual, examinando as alterações já feitas e propondo recursos para o modo claro.
3. Revise cada nova edição como fez para o modo de alto contraste. Use **Keep** ou **Undo** em cada diff.
4. Se o agente seguir uma direção indesejada — por exemplo, tentar refatorar a interface de alternância de uma forma que você não deseja — pare-o com o botão **Stop** ao lado da entrada do chat e envie uma mensagem de esclarecimento.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar do zero. Use prompts de acompanhamento para solicitar ajustes, corrigir o rumo ou ampliar o escopo.

## Revisar o conjunto de arquivos alterados

Antes de fazer o commit, faça uma passagem rápida por tudo que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados. Você deverá ver atualizações em componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos alterados e examine os diffs. Confirme que os padrões de acessibilidade definidos pelo agente personalizado estão presentes — atributos ARIA, navegação pelo teclado, HTML semântico e persistência por meio do armazenamento local.
4. Quando estiver satisfeito, prepare e faça o commit das alterações pelo painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo de agente do Copilot Chat para monitorar e orientar uma sessão em andamento, revisando cada edição, aceitando ou rejeitando alterações e enviando prompts de acompanhamento sem perder o contexto.

Nesta lição, você explorou:

- como monitorar o trabalho de um agente em tempo real;
- como aceitar ou rejeitar edições individuais;
- como orientar uma sessão em andamento por prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações produzidas pelo agente personalizado local ao longo deste laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

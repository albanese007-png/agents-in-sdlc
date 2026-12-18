---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao Copilot cloud agent que assumisse três tarefas separadas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o cloud agent opere de forma assíncrona e autônoma, monitorar essas tarefas continua importante.

A [página de agentes][agents-page] no GitHub.com permite ver todas as tarefas de agentes com pull requests (PRs) abertos, explorar as operações realizadas e redirecionar uma sessão em andamento.

Nesta lição, você:

- explorará a página de agentes para monitorar tarefas do cloud agent;
- redirecionará uma sessão em andamento para solicitar uma funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe considerou apropriado adicionar também um modo claro. Você orientará o agente para que ele adicione o modo claro junto ao modo de alto contraste.

## Revisar as tarefas do Copilot cloud agent

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você verá:
    - atualização da documentação da base de código;
    - geração de APIs para modificar jogos;
    - adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução e revise as operações realizadas pelo Copilot.

> [!NOTE]
> As etapas exibidas variam conforme o estado do trabalho e a abordagem utilizada.

4. Observe o painel de pull requests à direita para monitorar o PR e os arquivos alterados.

## Orientar o cloud agent

Agora você solicitará ao Copilot que inclua o modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste.

    ![Sessão de acessibilidade na Central de missão](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até ela indicar que a configuração foi concluída e o trabalho foi iniciado.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixar o Copilot trabalhar

Como antes, o Copilot começará a trabalhar na tarefa atualizada. Ele incorporará o novo pedido ao fluxo depois de concluir a etapa em que estava trabalhando.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro central para monitorar e orientar tarefas do GitHub Copilot cloud agent.

Você explorou:

- como monitorar tarefas do cloud agent;
- como redirecionar uma sessão em andamento para solicitar uma funcionalidade adicional.

Agora podemos [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

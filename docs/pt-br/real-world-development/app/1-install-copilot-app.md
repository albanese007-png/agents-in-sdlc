---
title: "Lição 1 - Instalar o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e experimente um chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento orientado por agentes. Ele foi criado com base no GitHub Copilot CLI e se integra nativamente ao GitHub, portanto seus repositórios, branches e pipelines de CI funcionam sem configuração adicional. Ele foi desenvolvido para fluxos em que você orienta vários agentes em paralelo — cada um em seu próprio espaço de trabalho isolado — em vez de fazer todo o trabalho por conta própria e automatizar tarefas repetitivas. Com o Node.js instalado e sua cópia do projeto pronta, a próxima etapa é instalar o aplicativo e conectar esse repositório.

Nesta lição, você:

- instalará o aplicativo GitHub Copilot e fará login;
- adicionará seu projeto ao aplicativo a partir do repositório no GitHub;
- conhecerá o espaço de trabalho, incluindo o backlog preparado pelo modelo;
- experimentará um chat rápido para aprender sobre o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho — selecionar issues, executar agentes, revisar alterações e mesclar pull requests. Esta lição prepara a instalação e a conexão e permite que você comece uma conversa sobre seu projeto.

> [!NOTE]
> É necessário um plano elegível do Copilot — Copilot Free, Copilot Student ou qualquer plano pago (Pro, Pro+, Business ou Enterprise). Se você usa o Copilot Business ou o Copilot Enterprise, seu administrador deve manter a política do **aplicativo GitHub Copilot** habilitada.

## Instalar e configurar o aplicativo GitHub Copilot

O primeiro passo para usar o aplicativo GitHub Copilot é instalá-lo. Há versões disponíveis para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar a conta e adicionar nosso repositório Tailspin Toys.

1. Em um navegador, abra a [página do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo da sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo depois da instalação.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, escolha **GitHub Enterprise Cloud** e informe o hostname `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, conclua primeiro a integração com sua conta na nuvem. Depois, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme descrito no [guia de login no Enterprise Server][ghes-sign-in].

5. Se a integração oferecer a seleção de repositórios, selecione o repositório Tailspin Toys criado a partir do modelo. Você também pode ignorar a seleção de repositórios e adicionar o projeto depois da integração.
6. Escolha um tema quando solicitado e conclua a integração.
7. Procure seu repositório em **Sessions** na barra lateral. Se ele já estiver listado, não será necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma nova sessão e, depois, selecione **Add GitHub repository**. Use o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme que seu repositório aparece na barra lateral. No layout usado aqui, pastas de repositório como `tailspin-toys` ficam agrupadas em **Sessions**, com sessões individuais abaixo de cada repositório.

## Conhecer o espaço de trabalho

Com o projeto conectado, reserve um momento para conhecer o ambiente. O aplicativo organiza tudo em algumas áreas da barra lateral:

- **New** — como era de se esperar, você pode iniciar uma nova sessão de chat com o Copilot aqui.
- **Pull requests** — seus pull requests, apresentados por meio da integração nativa do aplicativo com o GitHub. Aqui, você pode navegar e filtrar pull requests, verificar o status da CI e revisá-los sem sair do aplicativo.
- **Issues** — suas issues, apresentadas da mesma forma. Aqui, você pode navegar e filtrar issues e iniciar uma sessão a partir de uma issue.
- **Automations** — tarefas de agente salvas que são executadas em uma programação ou sob demanda. Elas são úteis para gerenciar listas de tarefas, manutenção regular do projeto ou outras atividades repetitivas que você queira delegar. O resumo aponta para elas como próximo passo, não como outro exercício do workshop.
- **Customize** — adicione recursos e funções ao aplicativo Copilot na forma de servidores MCP, plugins, skills e outros componentes. Você usará essa opção para configurar o MCP do Playwright.
- **Chats** — conversas rápidas para perguntas e brainstorming que não precisam de uma branch ou de um espaço de trabalho próprio. Esta seção aparece depois que você inicia seu primeiro chat. Se ela não estiver visível, selecione **+** ao lado de **Sessions** para iniciar seu primeiro chat.
- **Sessions** — agrupa pastas de repositório e suas sessões de agente. Selecione o nome de um repositório, como `tailspin-toys`, para abrir sua visualização ou uma sessão abaixo dele para retomar aquela conversa. Cada sessão é executada em seu próprio espaço de trabalho isolado, permitindo executar várias sessões ao mesmo tempo sem que as alterações entrem em conflito. Você iniciará sua primeira sessão ao adicionar avaliações por estrelas.

À medida que você trabalha no workshop, explorará o espaço de trabalho.

> [!TIP]
> Na dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se algo for possível, peça orientação ao Copilot.

### Localizar o backlog criado pelo modelo

Provavelmente não existe projeto sem backlog, e o Tailspin Toys não é diferente. Vamos explorar o backlog criado quando você criou o repositório a partir do modelo.

1. Em **Sessions** na barra lateral, selecione a pasta do repositório Tailspin Toys, não uma sessão individual abaixo dela. Depois, selecione **Issues** na navegação superior do repositório.
2. Encontre estas issues pelo título, em vez de presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler seus detalhes. Cada issue também é um ponto de partida para uma sessão de agente. Você começará pela issue de filtragem depois de concluir uma alteração rápida.

> [!NOTE]
> As listas de itens em **Issues** e **Pull requests** são filtradas automaticamente para mostrar somente itens dos repositórios adicionados ao aplicativo Copilot. Quer ver itens de trabalho de outros repositórios? Adicione esses repositórios ao aplicativo.

## Experimentar um chat rápido

Uma ótima maneira de se familiarizar com o aplicativo é usá-lo para aprender sobre o *próprio aplicativo*. Um **chat rápido** é a ferramenta adequada para isso. Os chats rápidos permitem fazer uma pergunta ou desenvolver ideias sem criar uma branch ou worktree, portanto são perfeitos para uma pergunta rápida e descartável — sem exigir uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir um novo chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar seu primeiro chat; **Chats** aparecerá em seguida.
2. Pergunte ao aplicativo como funcionam suas próprias sessões:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na visualização da conversa. Você verá que cada sessão é executada em seu próprio git worktree isolado — o detalhe que permite executar vários agentes em paralelo sem que as alterações entrem em conflito. Você pode continuar a conversa ou iniciar um novo chat a qualquer momento.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou seu projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub;
- adicionar um projeto a partir do repositório no GitHub;
- conhecer o espaço de trabalho e localizar o backlog criado em **Issues**;
- usar um chat rápido para fazer uma pergunta rápida e descartável.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e a usará para mostrar uma avaliação por estrelas nos cartões dos jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app

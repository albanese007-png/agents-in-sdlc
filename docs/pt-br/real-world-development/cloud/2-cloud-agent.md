---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas organizações — ou nenhuma — não enfrentam dívidas técnicas. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações que ficaram no backlog por falta de tempo. O GitHub Copilot cloud agent foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Quando o agente conclui o trabalho, ele gera um PR em rascunho, pronto para revisão por uma pessoa desenvolvedora.

Com o Copilot cloud agent, você explorará:

- como personalizar o ambiente usado para gerar código;
- como garantir operações seguras;
- a importância de issues claramente definidas;
- como atribuir issues ao Copilot.

## Cenários

A Tailspin Toys tem dívidas técnicas que deseja resolver. Os contratados que criaram a primeira versão do site deixaram a documentação incompleta. Como primeiro passo, a equipe deseja que comentários TSDoc sejam adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Eles desejam que a página de detalhes de cada jogo mostre jogos relacionados da mesma categoria. Essa funcionalidade pode começar como uma implementação simples para testes de aceitação da experiência.

Essas são tarefas que podem ser delegadas ao Copilot cloud agent. Ele poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras atividades.

## Apresentando o GitHub Copilot cloud agent

O [GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, da mesma forma que uma pessoa desenvolvedora. Isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot criará um pull request em rascunho, configurará um ambiente e iniciará o trabalho.

## A importância de instruções bem definidas

Não há mágica no GitHub Copilot — até operações simples ganham complexidade quando examinadas em detalhes. [Defina as tarefas do Copilot cloud agent com cuidado][cloud-agent-best-practices]. Trate o agente como um par programador de IA: trabalhe em etapas, aprenda, faça experimentos e adapte-se ao longo do processo.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram as instruções personalizadas e a forma como elas orientam o Copilot. Antes de atribuir trabalho ao cloud agent, examine os arquivos de instruções já incluídos no repositório.

Abra os arquivos a seguir na interface web do GitHub:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções TypeScript e comentários TSDoc;
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que limita estas instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao cloud agent, observe o pull request resultante em busca de comentários TSDoc, convenções TypeScript e cabeçalhos de comentários.

## Configurar o ambiente de desenvolvimento

Criar código normalmente exige um ambiente específico e scripts de configuração. Isso também vale ao atribuir tarefas ao Copilot.

O cloud agent usa [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [workflow de configuração especial][setup-workflow], definido em `.github/workflows/copilot-setup-steps.yml`.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

Esse workflow contém um único job chamado `copilot-setup-steps`, executado no GitHub Actions antes o Copilot começar a trabalhar no pull request. O gatilho `workflow_dispatch` permite executá-lo manualmente pela guia **Actions**.

## Adicionar documentação

Vamos delegar uma issue de documentação ao cloud agent.

1. Acesse seu repositório em github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o **Title** como `Code lacks documentation`.
5. Defina a **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecione **Create**.
7. À direita, selecione **Assign to Copilot** e depois **Assign**.
8. Selecione a guia **Pull Requests** e abra o novo PR, cujo título será semelhante a `[WIP]: Code lacks documentation`.
9. Depois de alguns minutos, o Copilot terá criado uma lista de tarefas.

> [!NOTE]
> Pode levar vários minutos para a lista de tarefas aparecer no PR. O Copilot estará criando o ambiente, analisando o projeto e determinando a melhor abordagem.

10. Revise a lista e as tarefas que ele pretende concluir.
11. Na linha do tempo do PR, observe a atualização indicando que o Copilot começou a trabalhar.
12. Selecione **View session** para acompanhar o trabalho ao vivo.

## Adicionar uma seção de jogos relacionados

Vamos atribuir outra tarefa ao Copilot cloud agent.

1. Retorne ao repositório em github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o **Title** como `Show related games on the game details page`.
5. Defina a **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

6. Selecione **Create**.
7. À direita, selecione **Assign to Copilot** e depois **Assign**.

O Copilot trabalhará na solicitação em segundo plano. Depois, você revisará o trabalho.

## Resumo e próximos passos

Esta lição apresentou o [GitHub Copilot cloud agent][copilot-agents]. Com ele, você pode atribuir issues ao Copilot para execução assíncrona e delegar dívidas técnicas, novos recursos ou migrações de código.

Você explorou:

- personalização do ambiente usado para gerar código;
- garantia de operações seguras;
- importância de issues claramente definidas;
- atribuição de issues ao Copilot.

O Copilot cloud agent também pode usar servidores MCP e instruções personalizadas, que exploramos nos módulos anteriores.

## Recursos

- [Sobre o Copilot cloud agent][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do workflow de configuração do cloud agent][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

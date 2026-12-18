---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo a menor atualização em um aplicativo normalmente exige alterações em vários arquivos e operações como executar testes. Como desenvolvedor, seu fluxo costuma envolver localizar todos os arquivos necessários, fazer as alterações, executar os testes, depurar, descobrir qual arquivo ficou de fora e aplicar outra atualização. A lista continua.

É aqui que entra o modo de agente do Copilot.

O modo de agente foi criado para atuar com maior autonomia no IDE. Ele se comporta de forma semelhante à de uma pessoa desenvolvedora: começa explorando a estrutura existente do projeto, realiza as atualizações necessárias, executa tarefas como testes e corrige automaticamente os problemas encontrados. Vamos ver como usar o modo de agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo de agente e o cloud agent oferecem tipos diferentes de experiência. O modo de agente executa tarefas no IDE e permite ciclos rápidos de feedback e interação. O cloud agent foi criado como uma pessoa parceira de programação, trabalhando de forma assíncrona como membro da equipe e interagindo por issues e pull requests.

Neste exercício, você aprenderá como:

- o modo de agente do Copilot pode explorar seu projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- o modo de agente do GitHub Copilot pode implementar novos recursos na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo de agente antes da integração.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir que as pessoas filtrem por categoria e editora. Você já adicionou um helper de editoras no exercício anterior e agora concluirá o restante do trabalho na camada de dados, na interface e nos testes com o modo de agente do Copilot.

## Executar o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site da Tailspin Toys para entender sua funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temas voltados a desenvolvedores. Ele permite listar jogos e mostrar detalhes sobre eles. O site é um único aplicativo Astro que renderiza suas páginas como HTML estático no momento da build. As páginas consultam diretamente um banco SQLite local no frontmatter por meio do Drizzle ORM — não há uma API backend separada nem framework de interface do lado do cliente. Os helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e qualquer interatividade é adicionada por meio de um pequeno `<script>` Astro com escopo, usando APIs DOM padrão.

### Iniciar o site

Para facilitar a execução, foi fornecida uma tarefa `npm run dev` que inicia o servidor de desenvolvimento único do Astro. Execute-a no GitHub Codespace com estas etapas:

1. Retorne ao codespace. Você deve estar em `main` depois do exercício anterior.
2. Abra uma nova janela de terminal no Codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma nova branch para este trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute o seguinte comando para iniciar o site:

   ```bash
   npm run dev
   ```

   Quando o servidor de desenvolvimento do Astro estiver pronto, você verá um banner com a URL, semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo pedir para abrir a URL `http://localhost:4321`, feche-a selecionando o **x**.

5. Abra o site mantendo pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione o endereço `http://localhost:4321` no terminal.

> [!NOTE]
> Em um codespace, selecionar o link localhost no terminal redirecionará automaticamente para `https://<nome-do-codespace>-4321.app.github.dev/`. Esse é um túnel privado para o codespace que hospeda seu servidor web.

### Explorar o site

Com o site em execução, você pode explorar suas funcionalidades. Os principais recursos são:

- **Página inicial**: mostra uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você verá uma página com mais informações, incluindo título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de começar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo podem variar conforme o exercício — cada etapa indicará a seleção apropriada.

A implementação inicial do site funciona, mas queremos aprimorá-la com novos recursos. Vamos começar revisando o backlog. Ao configurar o projeto a partir do modelo, um backlog de issues é criado automaticamente — peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no menu suspenso de agentes da visualização Chat. O agente **Agent** planeja e implementa alterações em vários arquivos de forma autônoma, executa comandos no terminal e usa ferramentas.

   ![Captura de tela mostrando o seletor de modo do agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. Ao criar o workshop, usamos Claude Sonnet 4.5 e o incluímos nas instruções para obter sugestões relativamente consistentes e uma boa experiência. No entanto, como os LLMs são probabilísticos, as sugestões podem diferir do indicado. Isso é normal e esperado.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Pergunte ao Copilot sobre o backlog enviando o seguinte prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Revise a lista gerada.

Observe como o Copilot também priorizou os itens com base no que considera mais útil para o usuário.

## Revisar os arquivos de instruções

Antes de iniciar o agente para gerar o código, é uma boa hora para revisar o arquivo de instruções usado para fornecer contexto ao trabalho. Você usará o arquivo [de interface do usuário (UI)][ui-instructions], que contém orientações sobre como adicionar funcionalidades ao site.

1. No codespace, acesse `.github/instructions/ui.instructions.md`.
2. Observe a orientação geral sobre como adicionar funcionalidades. Isso inclui:
   - uma visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para arquivos de instruções específicos de vários tipos de arquivo, incluindo:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Os arquivos de instruções permitem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções. Isso permite reutilização, quebra de instruções complexas em partes menores e fornecimento de exemplos e modelos.

## Implementar a funcionalidade de filtragem

Para concluir a filtragem, serão necessárias pelo menos três atualizações no aplicativo:

- adicionar ou aprimorar a lógica de filtragem restante na camada de dados (`src/lib/`);
- adicionar ou atualizar testes para o comportamento da filtragem;
- atualizar a página de listagem de jogos para incluir a interface de filtragem.

Além disso, os testes precisam executar e passar antes da integração. O modo de agente do Copilot pode realizar essas tarefas. Vamos adicionar o recurso.

1. Continue na conversa atual ou inicie uma nova selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e `ui` como arquivo de instruções.

   ![Captura de tela mostrando um exemplo de seleção do arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado no menu suspenso de agentes da visualização Chat.

   ![Captura de tela mostrando o seletor de modo do agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado como modelo.
5. Solicite ao Copilot que implemente o recurso com base na issue relacionada do backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe enquanto o Copilot começa explorando o projeto e localizando os arquivos associados ao recurso. Ele encontrará os helpers da camada de dados e da interface, além dos testes, e começará a alterar arquivos e executar testes.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot executará várias tarefas, como explorar o projeto, alterar arquivos e executar testes. Isso pode levar alguns minutos, dependendo da complexidade da tarefa e da base de código. Durante o processo, podem aparecer os botões **Keep** e **Undo** no editor. Ao concluir, você terá uma opção **Keep** ou **Undo** para todas as alterações, sem precisar selecionar nada durante o trabalho.

7. Quando solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando uma caixa de diálogo no painel do Copilot Chat perguntando se o usuário aceita executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e até falhas de testes durante o processo. Isso é normal. O Copilot alterna entre geração de código e testes até concluir a tarefa sem detectar erros.

   ![Captura de tela mostrando uma sessão completa do Copilot Agent Mode](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explore o código gerado em busca de possíveis problemas.

> [!CAUTION]
> É sempre importante revisar o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Retorne ao navegador com o site em execução e explore o novo recurso.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Parabéns. Neste exercício, você explorou como usar o modo de agente do GitHub Copilot para adicionar novos recursos ao site da Tailspin Toys. Você aprendeu como:

- o modo de agente do GitHub Copilot pode implementar recursos na interface e na camada de dados;
- o modo de agente pode explorar o projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- revisar alterações e testes gerados pelo modo de agente antes da integração.

Agora [teste o recurso com o servidor MCP do Playwright][next-lesson] e abra um pull request.

### Exercício bônus — implementar paginação

À medida que a lista de jogos crescer, será necessário implementar paginação. Use as habilidades aprendidas neste exercício e peça ao Copilot que atualize o site. Considere:

- seguir as melhores práticas existentes, incluindo os arquivos de instruções;
- decidir como deseja implementar a paginação, por exemplo, permitindo que o usuário selecione o tamanho da página ou fixando-o;
- incluir orientação suficiente no prompt para que o Copilot implemente o comportamento desejado;
- iterar com o GitHub Copilot, solicitando alterações e fornecendo contexto. Esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usá-los][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

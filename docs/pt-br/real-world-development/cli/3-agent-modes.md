---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o Plan para definir uma abordagem, o Autopilot para criar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um pequeno recurso ao projeto. Mudanças maiores, porém, exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi criado para trabalhar com os fluxos existentes de uma organização e garantir que construamos as coisas certas da maneira correta. Esta é a primeira de várias lições em que você seguirá um processo típico de desenvolvimento orientado por agentes: começará por uma issue para gerar um novo recurso, garantirá que o código seja válido e que o recurso se comporte como esperado e, por fim, mesclará o trabalho no projeto.

> [!NOTE]
> Você usará a mesma conversa e branch durante todo o fluxo do recurso. Normalmente, haveria branches ou PRs diferentes para os tipos de arquivo em que você trabalha, mas usaremos um atalho para nos concentrarmos nos conceitos principais.

Nesta lição, você:

- iniciará uma nova conversa no Copilot a partir de uma issue do GitHub;
- definirá os requisitos no modo Plan;
- implementará o novo recurso no modo Autopilot;
- revisará o código;
- validará o recurso manualmente em um navegador encaminhado.

À medida que continuar neste recurso, você atualizará as instruções do repositório, personalizará a skill `quality-checks` existente, adicionará validação com MCP, criará um agente de QA e abrirá o PR do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam filtrar os jogos por categoria e editora. A issue do backlog descreve o recurso, mas detalhes como a combinação de categorias exigem acordo antes da programação. Você usará o modo Plan para resolver essas decisões e, depois, autorizará uma implementação limitada com o Autopilot.

## Contexto

A introdução de agentes de programação por IA ao fluxo de desenvolvimento não altera os fundamentos. Na verdade, esses fundamentos se tornam ainda mais importantes. A maioria dos desenvolvedores segue um fluxo semelhante a este:

1. Começar por uma issue registrada que descreva o que precisa ser feito.
2. Criar um plano do que deve ser desenvolvido.
3. Desenvolver e revisar o código.
4. Executar os testes para validar o código.
5. Validar manualmente o novo recurso.
6. Criar um pull request (PR).
7. Depois que o código for revisado e a integração contínua for concluída, integrar o código.

> [!NOTE]
> Dependendo da sua equipe e da sua organização, os detalhes específicos variam. A maioria seguirá uma variação do fluxo mostrado acima.

Ao seguir essa abordagem padrão, você garante que o código gerado pela IA atenda aos requisitos definidos e passe pelo mesmo processo de validação que o código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla o grau de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de prosseguir.
- **Plan**: o agente cria um plano primeiro e fica impedido de editar os arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o Autopilot para implementá-lo.

## Começar pela issue

Antes de iniciar o trabalho de filtragem, retorne ao seu Codespace e confirme que o repositório e o terminal estão prontos.

1. Retorne ao seu Codespace. Se ele estiver parado, reinicie-o antes de continuar.
2. Confirme que o PR de avaliações por estrelas foi integrado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para mostrar todas as issues.
8. Use as teclas de direção para destacar a issue intitulada **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e retornar à guia **Session**.

Observe que o prompt agora começa com `#7` ou um número semelhante. O `#` permite incorporar uma issue ou pull request (PR) do GitHub ao contexto.

## Planejar o recurso de filtragem

O planejamento permite definir a abordagem que será usada para implementar um recurso ou executar tarefas antes de entregá-las ao Copilot. Para qualquer tarefa complexa, vale a pena reservar um tempo para planejar. Vamos alternar para o modo Plan e pedir ao Copilot que crie o plano.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar para o modo Plan. Confirme que o indicador de modo abaixo do prompt mostra **Plan**.
2. Depois da referência à issue adicionada na etapa anterior, insira o seguinte prompt:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot começa a criar o plano. Primeiro, ele explorará o projeto e, depois, determinará a melhor abordagem.

3. Ao longo do processo, o Copilot pode fazer perguntas sobre o funcionamento da filtragem. Responda com base em suas preferências. Não há respostas erradas.
4. Quando o plano estiver concluído, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
5. Percorra o plano para cima e para baixo e revise-o.
6. Peça ao Copilot que revise qualquer parte do plano que não corresponda às suas decisões.

## Aprovar o Autopilot

Com o plano escrito e revisado, é hora de implementá-lo. Vamos deixar o Copilot trabalhar usando o Autopilot.

O Autopilot permite que o Copilot itere sobre o problema até considerar que ele está concluído.

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção com rótulo semelhante na versão instalada.
2. Confirme que o indicador de modo abaixo do prompt mostra **Autopilot**.
3. Observe enquanto o Copilot percorre o plano definido, gera código e executa testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revisar e verificar a implementação

Depois que o código é gerado, ele precisa ser revisado antes da integração, como qualquer outro código. Vamos revisar o código e executar o site para garantir que tudo esteja correto.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive. Confirme que o indicador de modo não mostra mais **Plan** nem **Autopilot**.
2. Insira `/diff` e inspecione a implementação da filtragem e os testes.
3. Compare o resultado com a issue e com as decisões tomadas durante o planejamento.
4. Depois que o código tiver sido revisado, pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise a saída das verificações do projeto e peça ao Copilot que resolva eventuais falhas.

## Explorar o novo recurso

O código parece bom, mas será que ele funciona? Vamos iniciar o aplicativo como fizemos antes e abrir o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste a filtragem por categoria, a filtragem por editora e as combinações definidas no plano.
4. Confirme que os comportamentos de redefinição e de ausência de resultados correspondem à issue e às suas decisões.
5. Retorne ao seu Codespace e peça ao Copilot que pare o servidor de desenvolvimento iniciado por ele.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Nesta lição, você:

- iniciou uma nova conversa no Copilot a partir de uma issue do GitHub;
- definiu os requisitos no modo Plan;
- implementou o novo recurso no modo Autopilot;
- revisou o código;
- validou o recurso manualmente em um navegador encaminhado.

Em seguida, vamos aprofundar a geração de código e garantir que ela siga práticas documentadas [usando instruções personalizadas][next-lesson].

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/

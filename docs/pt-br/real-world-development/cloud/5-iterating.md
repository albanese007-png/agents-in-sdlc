---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo modos de alto contraste e alternadores de tema claro. Agora vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como foi destacado várias vezes, os fundamentos de design de software e DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.

## Segurança e Copilot cloud agent

Como o Copilot cloud agent executa suas tarefas de forma assíncrona e sem supervisão direta, foram implementadas restrições de segurança para manter o ambiente protegido. Elas incluem:

- O Copilot tem somente acesso de leitura ao repositório e acesso de escrita apenas à branch usada para o código.
- O cloud agent é executado dentro do GitHub Actions, em um ambiente separado e temporário.
- Os workflows do GitHub Actions exigem aprovação humana antes da execução.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive para servidores MCP.

## Revisar a documentação gerada

Vamos começar examinando o primeiro pull request (PR) gerado pelo GitHub Copilot cloud agent: a adição de documentação ao código. Você realizará esta tarefa pela interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar o PR, talvez veja um aviso informando que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado, pois o acesso a recursos externos é limitado por padrão, inclusive para chamadas a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do Copilot cloud agent][agent-firewall].

1. Retorne ao seu repositório em github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o pull request com um título semelhante a **Add missing documentation** ou a uma descrição mais específica.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request terá o indicador **[WIP]**. Nesse caso, aguarde a conclusão. Isso pode levar alguns minutos.

4. Depois que o pull request estiver pronto, selecione a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine o código atualizado, que inclui os comentários TSDoc e outras documentações recém-criados. As alterações exatas podem variar.

   Ao revisar, procure comentários TSDoc, convenções TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados que você analisou no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role a página até o final.
7. Você verá um indicador de workflows aguardando aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto passarão para o aplicativo Astro único. A conclusão pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é apenas uma via de mão única. Você também pode mencionar o Copilot em comentários, como faria com outras pessoas da equipe, no pull request ou em comentários no código. O Copilot verá esses comentários e iniciará outra sessão para atendê-los. Como os resultados não são determinísticos, não fornecemos um texto prescritivo do que solicitar. Algumas ideias de atualização são:

- adicionar cabeçalhos de comentário no início de cada arquivo de código, com uma breve descrição de sua finalidade;
- adicionar comentários TSDoc aos arquivos TypeScript e Astro;
- criar um README com uma descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com qualquer outro usuário. Use uma das ideias acima ou faça outra sugestão sobre a documentação que deseja ver na base de código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe como ele inicia uma nova sessão para fazer as atualizações.
3. Selecione **Back to pull request** para retornar ao pull request.

    ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, você verá um novo commit no pull request.
5. Selecione a guia **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Quando estiver pronto, converta o PR de rascunho para pronto e integre-o à branch principal.

![Converter PR em pronto](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Vamos retornar ao PR criado pelo Copilot para resolver a issue sobre a exibição de jogos relacionados na página de detalhes.

1. Retorne ao repositório no GitHub.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com título semelhante a **Show related games on the game details page** ou a uma descrição mais específica.
4. Selecione a guia **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role até o final.
6. Você verá um indicador de workflows aguardando aprovação.
7. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

8. Os workflows entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto passarão para o aplicativo Astro único.
9. **Opcional:** você pode selecionar essa branch no Codespace para testar manualmente o recurso de jogos relacionados. No Codespace, abra o terminal e execute os comandos a seguir, substituindo `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo **copilot/fix-8**:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados. Como antes, você pode trabalhar iterativamente com o Copilot cloud agent para solicitar atualizações. Por exemplo, pode pedir que ele ajuste a quantidade de jogos relacionados ou garanta que cabeçalhos de comentário e comentários TSDoc sejam adicionados — lembre-se de que esse recurso foi atribuído antes das atualizações das instruções personalizadas. Como antes, faça essas solicitações na guia **Conversation**; o Copilot iniciará uma nova sessão.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Este PR deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado na Central de missão no Exercício 4.

1. Retorne ao repositório no GitHub.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com título semelhante a **Add high contrast mode to website** ou a uma descrição mais específica.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request terá o indicador **[WIP]**. Aguarde a conclusão, pois isso pode levar alguns minutos.

4. Selecione a guia **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - componentes da interface usados para alternar entre os modos;
   - uso do armazenamento local para preservar as preferências do usuário;
   - alterações de CSS ou estilo nos modos de alto contraste e claro;
   - atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado;
   - código JavaScript/TypeScript que gerencia a alternância de modos.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role até o final.
7. Você verá um indicador de workflows aguardando aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto passarão para o aplicativo Astro único.
10. **Opcional:** você pode selecionar essa branch no Codespace para testar manualmente os recursos de acessibilidade. No terminal, execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Depois, inicie o aplicativo e teste os modos de alto contraste e claro no navegador para confirmar que funcionam como esperado e persistem após recarregar a página.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar esses recursos seguindo as melhores práticas de acessibilidade. Se encontrar alguma preocupação ou oportunidade de melhoria, mencione **@copilot** em um comentário para solicitar atualizações, como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O cloud agent oferece melhores resultados quando você pode delegar itens reais do backlog e se concentrar em outras atividades. Para criar o hábito, registre mais algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse em apoiar um jogo na página de detalhes;
- implementar paginação na página da lista de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers da camada de dados.

## Resumo

Você concluiu o percurso do cloud agent. Ao longo destas lições, você:

- **inspecionou os arquivos de instruções personalizados fornecidos por este repositório** para observar seus efeitos no resultado do cloud agent;
- **atribuiu issues ao Copilot cloud agent** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** de acessibilidade para adicionar modos de alto contraste e claro;
- **usou a página de agentes do Copilot como Central de missão** para monitorar e orientar a sessão de acessibilidade durante a execução;
- **revisou e iterou sobre os pull requests do cloud agent**, mencionando `@copilot` para solicitar alterações e aprovando workflows.

## Revisar e próximos passos

Você concluiu o percurso do cloud agent. Se quiser continuar explorando, os outros percursos complementam o que você praticou aqui:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP diretamente no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agente, um agente personalizado de QA, Playwright MCP, Agent Merge e uma ponte opcional `/delegate` para o cloud agent.

No seu próprio repositório, experimente estas ideias:

- atribuir uma issue de refatoração ou cobertura de testes ao cloud agent;
- criar um agente personalizado para outra área;
- configurar `copilot-setup-steps.yml` para outra pilha tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do workflow de configuração do Copilot cloud agent][cloud-agent-best-practices]
- [Configurar o firewall do Copilot cloud agent][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/

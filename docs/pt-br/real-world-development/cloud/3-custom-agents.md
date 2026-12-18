---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes especializados em tarefas ou áreas específicas do seu fluxo de desenvolvimento. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, melhores práticas, padrões de código e conhecimento específico que orientam seu trabalho de forma mais eficaz. As equipes podem registrar sua expertise em agentes reutilizáveis — um agente de acessibilidade que aplica os requisitos da [WCAG][wcag], um agente de segurança que segue práticas de programação segura ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem um frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados comparados com skills de agente

Há sobreposição entre agentes personalizados e [skills de agente][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e indicam à IA como realizar operações. A separação mais clara é: um **agente personalizado** é o trabalhador, e as **skills** são suas ferramentas.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade. Como parte desse trabalho, ele pode chamar skills como uma skill de fluxo de pull request ou outra que execute e gerencie testes.

> [!NOTE]
> Não existe uma única forma “correta” de criar um agente personalizado. Como em tudo que envolve IA, teste e faça iterações para descobrir o que funciona melhor nos seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Neste exercício, você explorará:

- como os agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas. Comentários recentes indicaram que algumas pessoas consideram o tema escuro difícil de ler por causa do contraste insuficiente entre texto e fundo. Para resolver essa questão, a equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Você usará um agente personalizado para gerar essa funcionalidade.

## Revisar o agente personalizado de acessibilidade

Já foi criado um agente personalizado de acessibilidade para você. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

1. Retorne ao codespace e abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Examine as seções seguintes, que destacam:
   - responsabilidades principais ao gerar código acessível;
   - melhores práticas de acessibilidade;
   - exemplos de código em HTML, CSS e JavaScript;
   - armadilhas e erros comuns.

## Criar e atribuir uma issue

A Central de missão permite trabalhar com todos os agentes do ambiente. Você pode atribuir tarefas ao Copilot cloud agent, monitorá-las e redirecioná-las.

1. Acesse seu repositório.
2. Selecione a guia **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o **Title** como `Add high contrast mode to website`.
6. Defina a **Description** como:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

    ![Captura de tela da atribuição do cloud agent, com o agente personalizado e a opção Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. O Copilot começará a trabalhar em segundo plano.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] no GitHub Copilot. Com eles, você pode registrar a expertise e os padrões da equipe em agentes reutilizáveis.

Você explorou:

- como os agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

Com o Copilot implementando o modo de alto contraste, podemos agora [monitorar e orientar a sessão do agente][next-lesson].

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados em sua organização][org-custom-agents]
- [Preparar o uso de agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: GitHub Copilot cloud agent][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents

---
slug: pt-br/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** no VS Code traz o GitHub Copilot para o editor de código que você já usa. No Visual Studio Code e no GitHub Codespaces, você usará o Copilot Chat no modo de agente, conectará ferramentas externas por meio de servidores MCP e contará com agentes personalizados — tudo sem sair da sua IDE, onde o Copilot tem visão completa dos arquivos, do terminal e dos problemas.

Você começará adicionando instruções personalizadas e observando o Copilot segui-las. Depois, usará o modo de agente para criar um recurso de filtragem que abrange a interface, a camada de dados e os testes. Em seguida, conectará o servidor MCP do Playwright e permitirá que o Copilot controle um navegador para testar o recurso antes de abrir um pull request. Por fim, revisará e usará um agente personalizado para trabalhar a acessibilidade e, depois, monitorará, orientará e iterará sobre as alterações do Copilot — tudo sem sair do editor.

## Exercícios

| Exercício | Tema | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Criar seu repositório e seu codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicionar e verificar instruções personalizadas no VS Code |
| [2. Modo de agente][ex2] | Geração de código | Criar um recurso de filtragem no modo de agente |
| [3. MCP com Playwright][ex3] | Ferramentas externas | Testar o recurso em um navegador com o servidor MCP do Playwright |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revisar e usar agentes personalizados |
| [5. Gerenciar agentes][ex5] | Monitoramento | Monitorar e orientar sessões de agentes |
| [6. Iterar][ex6] | Revisão | Revisar o trabalho do Copilot localmente e escolher próximos passos |
| [Opcional: Incorporar o Foundry][foundry-toolkit] | Agentes de IA | Preparar um modelo, implantar um agente e conectá-lo ao site em três módulos com o VS Code e o Foundry Toolkit |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Acesso ao GitHub Codespaces

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente por meio do [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop, portanto você pode concluir todo o percurso com ele.

[callout-student-plan-education]: https://github.com/education/students

## Começar

**[Comece pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/

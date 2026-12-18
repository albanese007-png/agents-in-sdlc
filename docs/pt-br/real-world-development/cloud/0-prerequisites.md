---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do Copilot cloud agent, prepare tudo o que você precisa. Você criará sua própria cópia do repositório Tailspin Toys e iniciará um [codespace][codespaces] para editar arquivos de instruções e revisar o trabalho produzido pelo cloud agent.

## Configurar o repositório do laboratório

Para criar uma cópia do repositório onde você fará as alterações, use o [modelo][template-repository]. A nova cópia conterá todos os arquivos necessários para o laboratório.

1. Em uma nova janela do navegador, acesse o [modelo da Tailspin Toys][tailspin-template].
2. Crie sua própria cópia selecionando **Use this template** na página do repositório do laboratório e, depois, **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver realizando o workshop como parte de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções das pessoas instrutoras. Caso contrário, crie o repositório em uma organização onde você tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**nome-da-organizacao-ou-usuario/nome-do-repositorio**), pois você precisará dele mais adiante.

## Criar um codespace

Em seguida, você usará um codespace para concluir os exercícios.

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado na nuvem que permite escrever, executar e depurar código diretamente no navegador.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Selecione o botão Code](../../../_images/ex0-code-button.png)

3. Selecione a guia **Codespaces** e o botão **+** para criar um novo Codespace.

    ![Crie um novo codespace](../../../_images/ex0-create-codespace.png)

A criação levará alguns minutos, embora seja muito mais rápido do que instalar manualmente todos os serviços.

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, mantenha-o aberto em uma guia do navegador.

> [!NOTE]
> Este workshop foi criado para executar dentro de um codespace ou de um [dev container][dev-containers] local. Ambos garantem que o ambiente tenha todos os pré-requisitos necessários.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Resumo

Parabéns: você criou uma cópia do repositório do laboratório e iniciou a criação do codespace que usará com o Copilot cloud agent.

## Próximo passo

Vamos adicionar instruções personalizadas que o cloud agent seguirá. Continue no [Exercício 1 - Instruções personalizadas][next-lesson].

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Introdução aos Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/

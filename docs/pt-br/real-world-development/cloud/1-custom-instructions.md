---
title: "Exercício 1 - Instruções personalizadas (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Copilot cloud agent →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser realizada de uma maneira específica — ou há informações de contexto que o Copilot deve conhecer — você deve garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] fornecem essa orientação, para que o Copilot compreenda não apenas *o que* você deseja, mas *como* deseja que seja feito.

Neste exercício, você:

- explorará como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos com escopo de caminho;
- adicionará um novo padrão global em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos percursos de VS Code e CLI, você não executará um prompt de *antes/depois* aqui — o Copilot cloud agent trabalha de forma assíncrona em issues do GitHub. Você verá a influência do arquivo de instruções ao revisar os pull requests produzidos pelo cloud agent.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- a camada de dados sempre precisa de testes unitários;
- a interface deve usar o tema escuro e uma aparência moderna;
- a documentação deve ser adicionada ao código na forma de comentários TSDoc;
- um bloco de comentários deve ser adicionado no início de cada arquivo, descrevendo sua finalidade.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações certas para seguir essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Você pode especificar convenções de código preferidas, bibliotecas e até os tipos de comentários que deseja incluir.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **cada** solicitação feita ao repositório;
- arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos.

> [!NOTE]
> Em seu IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat, não para conclusões de código ou sugestões da próxima edição.
>
> O Copilot Chat, o Copilot CLI e o Copilot cloud agent usam arquivos do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> O Copilot também [suporta instruções em outros padrões][custom-instructions-support], incluindo arquivos AGENTS.md e CLAUDE.md.

### Melhores práticas para gerenciar arquivos de instruções

- mantenha as instruções em `copilot-instructions.md` concentradas em orientação do projeto, como a descrição do que está sendo criado, a estrutura do projeto e padrões globais de código;
- use arquivos `*.instructions.md` para instruções específicas de tipos de arquivo — testes unitários, componentes Astro ou camada de dados — ou para tarefas específicas;
- use linguagem natural e seja claro. Forneça exemplos do que o código deve e não deve conter.

Não existe uma única forma correta de criar arquivos de instruções, assim como não existe uma única forma correta de usar IA. Por meio de experimentação, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa o GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, você encontrará instruções para vários tipos de tarefa, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos pelo repositório. Há um `copilot-instructions.md` central e vários arquivos `*.instructions.md` para tarefas diferentes.

1. Abra `.github/copilot-instructions.md`.
2. Observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions` e examine os arquivos.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` na parte superior.
5. Observe as instruções específicas para criar testes unitários neste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o final. Observe os links para outros arquivos de instruções e para arquivos existentes do projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentário em arquivos.

## Adicionar um novo padrão ao repositório

O próximo passo é adicionar uma regra global que exige documentação no código, em comentários TSDoc e em um cabeçalho no nível do arquivo.

Antes de editar, crie uma branch:

```bash
git checkout -b custom-instructions-cloud
```

O arquivo `.github/copilot-instructions.md` fornece ao Copilot informações do projeto. Vamos garantir que os padrões de código estejam documentados.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, perto da linha 27.
3. Adicione as linhas Markdown a seguir logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

## Fazer commit, enviar e integrar sua atualização

O cloud agent lê os arquivos de instruções da branch definida pela issue. Quando você atribuir uma issue ao Copilot no próximo exercício, ele criará a branch a partir de `main`; portanto, suas alterações precisam chegar a `main`.

1. Prepare e faça o commit:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request da branch `custom-instructions-cloud` para `main` no github.com e integre-o.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão global em `.github/copilot-instructions.md`. Você verá esse padrão aplicado nos pull requests gerados pelo cloud agent.

Em seguida, você [atribuirá sua primeira issue ao Copilot cloud agent][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas do Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

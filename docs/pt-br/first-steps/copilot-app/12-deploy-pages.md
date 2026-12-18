---
title: "Lição 12 - Publicar o site com o GitHub Pages"
description: "Use o aplicativo GitHub Copilot para configurar um workflow do Pages, revisar seu pull request e verificar o Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dê ao Space Quiz uma presença pública fazendo o deploy com o GitHub Pages. O Copilot pode preparar o workflow e orientar o deploy, mas você continua responsável por revisar as alterações e confirmar que o site está no ar.

Nesta lição, você:

- solicitará ao Copilot que configure um deploy no GitHub Pages;
- revisará o workflow e o pull request antes da integração;
- acompanhará o deploy e verificará o site publicado.

## Cenário

O Space Quiz já está em um repositório do GitHub, mas as pessoas ainda precisam de uma maneira simples de experimentá-lo. Publicar o site de arquivo único com o GitHub Pages o torna disponível em uma URL pública, sem adicionar um servidor ou dependência de tempo de execução.

## Solicitar ao Copilot que prepare o deploy

> [!WARNING]
> Criar um pull request pode fazer commit e push do código. Revise suas configurações de aprovação e o repositório de destino antes de enviar este prompt. Com **Approve all**, não espere uma confirmação separada.

Na sessão do aplicativo Copilot para `space-quiz`, envie este prompt:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisar o workflow e o pull request

1. Confirme que o README foi adicionado somente se o repositório ainda não tiver um.
2. Revise as alterações do pull request, incluindo as etapas de build e deploy, os gatilhos e as permissões do workflow.
3. Confirme que o workflow faz o deploy a partir da branch padrão, não de um pull request não integrado.
4. Solicite as correções necessárias e revise o diff atualizado. Aguarde a aprovação das verificações obrigatórias do pull request antes de autorizar o merge.

## Autorizar o merge e o deploy

> [!WARNING]
> O prompt a seguir autoriza o agente a integrar o pull request revisado, alterar as configurações do Pages do repositório e publicar o site. Envie-o somente depois de concluir a revisão e confirmar o repositório e o pull request. As configurações de aprovação podem permitir essas ações sem outro prompt de confirmação.

Substitua `<PR_NUMBER>` pelo número do pull request que você revisou e envie este prompt separado:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de três etapas: um pull request integrado do space-quiz; uma execução bem-sucedida de Deploy website no GitHub Actions, com Build website, Upload artifact e Deploy to Pages; e o Space Quiz publicado em yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verificar o deploy

1. Acompanhe a execução do deploy no GitHub Actions até ela ser concluída com sucesso.
2. Abra a URL informada e confirme que o Space Quiz é carregado.

Se o agente não conseguir habilitar o Pages ou integrar o pull request, siga as instruções específicas fornecidas por ele. Não considere a tarefa concluída até o deploy ser bem-sucedido e o site publicado carregar.

## Resumo e próximos passos

Seu Space Quiz agora está disponível como um site publicado, e você verificou o deploy em vez de confiar apenas no relatório do agente. Continue para a [Lição 13: Revisão e próximos passos][next-lesson].

[next-lesson]: ../13-review/

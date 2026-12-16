---
title: "Lição 1 - Instale o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e experimente uma conversa rápida."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento com agentes. Criado com base no GitHub Copilot CLI e integrado nativamente ao GitHub, ele permite usar repositórios, branches e pipelines de CI imediatamente. O aplicativo foi desenvolvido para fluxos de trabalho em que você orienta vários agentes em paralelo — cada um em seu próprio espaço de trabalho isolado — em vez de fazer todo o trabalho por conta própria, além de automatizar tarefas repetitivas. Com o Node.js instalado e uma cópia do projeto pronta, agora você instalará o aplicativo e conectará o repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta;
- adicionar o projeto ao aplicativo a partir do repositório GitHub;
- conhecer o espaço de trabalho, incluindo o backlog criado pelo modelo;
- experimentar uma conversa rápida para saber mais sobre o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para avançar em um backlog crescente. O aplicativo Copilot oferece um único local para orientar esse trabalho: selecionar issues, executar agentes, revisar alterações e mesclar pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou qualquer plano pago (Pro, Pro+, Business ou Enterprise). Se você usa o Copilot Business ou Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instale e configure o aplicativo GitHub Copilot

O primeiro passo para usar o aplicativo GitHub Copilot é instalá-lo. Há versões para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar sua conta e adicionar o repositório Tailspin Toys.

1. Em um navegador, abra a [página inicial do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo depois da instalação.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou do GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, escolha **GitHub Enterprise Cloud** e digite o nome de host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, primeiro conclua a integração com sua conta na nuvem. Em seguida, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme descrito no [guia de entrada do Enterprise Server][ghes-sign-in].

5. Se o processo de integração oferecer a seleção de repositórios, escolha o repositório Tailspin Toys criado a partir do modelo. Você também pode ignorar essa etapa e adicionar o projeto depois.
6. Quando solicitado, escolha um tema e conclua a integração.
7. Procure seu repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, em seguida, selecione **Add GitHub repository**. Use o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme que o repositório aparece na barra lateral. No layout usado aqui, pastas de repositório como `tailspin-toys` aparecem agrupadas em **Sessions**, com sessões individuais abaixo de cada repositório.

## Conheça o espaço de trabalho

Com o projeto conectado, reserve um momento para conhecer o aplicativo. A barra lateral organiza o espaço de trabalho em algumas áreas:

- **New** — permite iniciar uma nova sessão de chat com o Copilot.
- **Pull requests** — mostra seus pull requests por meio da integração nativa com o GitHub. Você pode navegar e filtrar os PRs, verificar o status de CI e revisá-los sem sair do aplicativo.
- **Issues** — mostra suas issues. Você pode navegar e filtrá-las e iniciar uma sessão a partir de uma issue.
- **Automations** — tarefas salvas do agente que são executadas em um horário programado ou sob demanda. Elas são úteis para gerenciar listas de tarefas, manutenção regular do projeto e outras atividades repetitivas. A recapitulação menciona essas tarefas como uma próxima etapa, não como outro exercício do workshop.
- **Customize** — permite adicionar recursos e funções ao aplicativo Copilot por meio de servidores MCP, plug-ins, skills e outros componentes. Você usará esta área para configurar o MCP do Playwright.
- **Chats** — conversas leves para perguntas e brainstorming que não precisam de uma branch ou de um espaço de trabalho próprio. Esta seção aparece depois que você inicia a primeira conversa. Se ela não estiver visível, selecione **+** ao lado de **Sessions** para iniciar uma conversa.
- **Sessions** — agrupa pastas de repositório e sessões dos agentes. Selecione o nome de um repositório, como `tailspin-toys`, para abrir a exibição do repositório ou selecione uma sessão abaixo dele para voltar à conversa. Cada sessão é executada em um espaço de trabalho isolado, permitindo executar várias ao mesmo tempo sem conflito entre alterações. Você iniciará sua primeira sessão ao adicionar avaliações por estrelas.

Você explorará o espaço de trabalho durante o workshop.

> [!TIP]
> Em caso de dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se não tiver certeza de que é possível, peça orientação ao Copilot.

### Encontre o backlog criado pelo modelo

É provável que todo projeto tenha um backlog, e a Tailspin Toys não é exceção. Vamos explorar o backlog criado quando você criou o repositório a partir do modelo.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório Tailspin Toys, não uma sessão individual. Depois, selecione **Issues** na navegação superior do repositório.
2. Localize estas issues pelo título, sem presumir quais são os números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão do agente. Depois de uma primeira alteração rápida, você começará pela issue de filtragem.

> [!NOTE]
> As listas de **Issues** e **Pull requests** são filtradas automaticamente para mostrar somente itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de outros repositórios, adicione-os ao aplicativo.

## Experimente uma conversa rápida

Uma ótima maneira de conhecer o aplicativo é usá-lo para aprender sobre o *próprio aplicativo* — e uma **conversa rápida** é ideal para isso. Com conversas rápidas, você pode fazer uma pergunta ou trocar ideias sem criar uma branch nem uma worktree. Elas são perfeitas para perguntas rápidas e descartáveis, sem precisar de uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir uma nova conversa. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar sua primeira conversa; **Chats** aparecerá depois.
2. Pergunte como funcionam as sessões do aplicativo:

   ```plaintext
   Como o aplicativo GitHub Copilot usa worktrees?
   ```

3. Leia a resposta na exibição da conversa. Cada sessão é executada em sua própria worktree Git isolada, o que permite executar vários agentes em paralelo sem conflito entre as alterações. Você pode continuar a conversa ou iniciar uma nova a qualquer momento.

## Resumo e próximas etapas

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou seu projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub;
- adicionar um projeto a partir do repositório GitHub;
- conhecer o espaço de trabalho e encontrar o backlog em **Issues**;
- usar uma conversa rápida para fazer uma pergunta breve e descartável.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e a usará para exibir uma avaliação por estrelas nos cartões de jogos.

## Recursos

- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app

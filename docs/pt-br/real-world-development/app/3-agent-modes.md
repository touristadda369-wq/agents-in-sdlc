---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Explore os modos de agente: use Plan para definir uma abordagem, Autopilot para implementar a filtragem a partir de uma issue e Interactive para revisar e verificar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Começamos adicionando uma pequena funcionalidade ao projeto, mas alterações maiores exigem um processo mais robusto. Felizmente, o aplicativo GitHub Copilot foi criado para funcionar com o fluxo de trabalho existente da organização e ajudar a criar as coisas certas da maneira certa. Esta é a primeira de várias lições em que você seguirá um processo típico de desenvolvimento orientado por agentes, começando com uma issue para gerar uma funcionalidade, verificando se o código é válido e se a funcionalidade se comporta como esperado e, por fim, mesclando-a ao projeto.

> [!NOTE]
> Você usará a mesma sessão durante o fluxo de trabalho da funcionalidade. Normalmente, você usaria sessões ou PRs diferentes para cada tipo de arquivo, mas faremos um atalho para nos concentrarmos nos conceitos principais.

Nesta lição, você vai:

- iniciar uma sessão de agente a partir de uma issue do GitHub;
- definir requisitos no modo **Plan**;
- implementar a funcionalidade no modo **Autopilot**;
- revisar o código;
- validar manualmente a funcionalidade em um canvas do navegador.

Ao continuar o trabalho nesta funcionalidade, você atualizará as instruções do repositório, personalizará a skill existente `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá o PR da funcionalidade.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam filtrar os jogos por categoria e publicadora. A issue do backlog descreve a funcionalidade, mas detalhes como combinar categorias precisam ser definidos antes de começar a codificação. Você usará o modo Plan para decidir esses pontos e, em seguida, autorizará uma implementação com escopo limitado usando o Autopilot.

## Contexto

Adicionar agentes de codificação de IA ao fluxo de desenvolvimento não altera os fundamentos — na verdade, eles se tornam ainda mais importantes. A maioria das pessoas desenvolvedoras segue um fluxo parecido com este:

1. Abrir uma issue criada que descreve o trabalho necessário.
2. Criar um plano do que precisa ser implementado.
3. Criar e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar um pull request (PR).
7. Depois que o código for revisado e o processo de integração contínua for concluído com êxito, mesclar o código.

> [!NOTE]
> Os detalhes exatos variam conforme a equipe e a organização, mas a maioria segue alguma variação do processo acima.

Ao seguir essa abordagem padrão, você garante que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de revisão que o código escrito manualmente.

## Modos de sessão

O **modo da sessão** controla o nível de autonomia do agente. Você pode defini-lo no menu suspenso abaixo do campo de prompt e alterá-lo a qualquer momento:

- **Interactive**: você e o agente trabalham em conjunto. O agente sugere alterações e aguarda sua orientação antes de continuar.
- **Plan**: o agente cria primeiro um plano. Você o revisa e aprova antes de o agente executá-lo.
- **Autopilot**: o agente trabalha de forma totalmente autônoma: escreve código, executa testes e faz iterações sem aguardar orientações.

Comece no modo Plan, revise o plano e depois use o Autopilot para implementá-lo.

## Inicie uma sessão a partir da issue

Antes de começar, confirme que o PR das avaliações por estrelas foi mesclado e que sua `main` local está atualizada.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório Tailspin Toys e, na navegação superior do repositório, selecione **Issues**. Abra **Allow users to filter games by category and publisher**. Essa issue já foi criada no modelo; não é necessário criar outra.
2. Selecione **New session** e escolha uma **new working tree** baseada na `main` atualizada.

    ![Exibição de uma issue no aplicativo GitHub Copilot com uma seta para o botão New session](../../../_images/app-new-session-from-issue.png)

3. Confirme que a issue foi anexada à sessão e selecione **Plan** no seletor de modo.

> [!NOTE]
> Se o Node.js ou o npm não forem encontrados, peça ao agente para executar `node --version` e `npm --version`. Se os comandos funcionarem no terminal, mas não na sessão, verifique a configuração do PATH ou do gerenciador de versões do aplicativo e feche e reabra o aplicativo completamente. Tente novamente a operação e as verificações que falharam. Não reinstale o npm apenas porque o agente não o encontrou.

## Planeje a funcionalidade de filtragem

O planejamento permite revisar a abordagem antes de o Copilot escrever código. Como você iniciou pela issue, o Copilot já tem a solicitação de funcionalidade no contexto. Envie:

```plaintext
Implemente esta funcionalidade.
```

Responda às perguntas do Copilot e compare o plano com os critérios de aceitação da issue. Confirme se ele inclui a filtragem por categoria e publicadora, controles acessíveis, alterações de acesso a dados e testes. Converse sobre qualquer comportamento que não esteja claro, como a combinação de várias categorias ou o que deve acontecer quando nenhum jogo corresponder.

O plano deve incluir lint, testes unitários, testes E2E e verificação de tipos com as ferramentas existentes no projeto. Mantenha o escopo focado na implementação e nos testes da filtragem; você criará o PR depois de concluir o fluxo de qualidade. Peça alterações no plano antes de aprová-lo e guarde a URL da issue e quaisquer esclarecimentos acordados para usá-los na validação.

## Aprove explicitamente o Autopilot

Quando estiver satisfeito com o plano, selecione **Approve and implement this plan** ou a opção equivalente na sua versão. Confirme o modo ativo em vez de presumir que a aprovação o altera. Verifique se o indicador de modo mostra **Autopilot**.

O Copilot começará a implementação. Você verá o agente seguir o plano definido, gerar código e executar testes em várias etapas.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas. Pare somente os servidores que você iniciou.

## Revise e verifique a implementação

Depois que o código for gerado, revise-o antes de mesclar, como faria com qualquer outro código. Vamos revisar o código e executar o site para confirmar que tudo funciona.

1. Abra **Changes** e inspecione a implementação da filtragem e os testes.
2. Compare o resultado com a issue e os esclarecimentos aprovados, incluindo as combinações de várias categorias e publicadoras. Confirme que as alterações seguem as instruções existentes do repositório.
3. Inspecione os resultados de lint, testes unitários, testes E2E e verificação de tipos. Uma verificação ignorada não conta como aprovada.
4. Resolva as falhas e execute novamente as verificações afetadas antes de aceitar a implementação. A configuração E2E do Playwright compila e serve uma prévia e pode reutilizar um servidor local. Confirme que o servidor usado nos testes pertence a esta worktree, e não a uma lição anterior.

## Explore a nova funcionalidade

O código parece bom, mas será que funciona? Vamos iniciar o aplicativo como antes e abrir o site em um canvas do navegador.

1. Use o prompt a seguir para pedir ao Copilot que inicie o aplicativo e abra a página no canvas do navegador:

    ```plaintext
    Inicie o aplicativo e abra-o no canvas do navegador.
    ```

2. Em alguns instantes, o aplicativo será iniciado e uma janela do navegador será aberta dentro do aplicativo Copilot.
3. Selecione uma categoria e confirme que os resultados correspondem a ela. Limpe o filtro e selecione uma publicadora; confirme que os resultados correspondem a essa publicadora.
4. Combine os filtros de categoria e publicadora e compare os resultados com a issue e o plano aprovado. Se houver suporte a várias categorias, verifique o comportamento acordado para a combinação.
5. Teste uma combinação sem jogos correspondentes e confira o estado vazio. Limpe ou redefina os filtros e confirme que a lista completa volta a aparecer.
6. Quando terminar, peça ao Copilot que pare o servidor de desenvolvimento iniciado para esta sessão:

    ```plaintext
    Pare o servidor de desenvolvimento e feche o canvas do navegador.
    ```

## Mantenha esta sessão para as próximas lições

Ainda não crie nem mescle o PR da filtragem. Mantenha esta sessão, a worktree e a branch para as Lições 4 a 8. Em seguida, você aplicará instruções personalizadas ao código de filtragem e depois adicionará melhorias à skill e ao QA antes de criar e mesclar o PR combinado na Lição 8. Você pode deixar a sessão ociosa depois de parar o servidor de desenvolvimento e voltar a ela na próxima lição.

## Resumo e próximas etapas

Você usou diferentes modos de agente para criar e revisar uma funcionalidade. Nesta lição, você:

- iniciou uma sessão de agente a partir de uma issue do GitHub;
- definiu requisitos no modo **Plan**;
- implementou a funcionalidade no modo **Autopilot**;
- revisou o código;
- validou manualmente a funcionalidade em um canvas do navegador.

Em seguida, vamos aprofundar como o código é gerado e garantir que siga as práticas documentadas, [usando instruções personalizadas][next-lesson].

## Recursos

- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions

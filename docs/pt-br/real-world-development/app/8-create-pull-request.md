---
title: "Lição 8 - Crie e mescle o PR da funcionalidade"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes em conjunto. Depois, crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora, revise tudo em conjunto e abra um pull request. Você mesmo mesclou o pull request (PR) das avaliações por estrelas; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos a funcionalidade, as atualizações das instruções, a atualização da skill e o agente de QA em alguns PRs. Para simplificar o workshop, mantivemos todo o fluxo de trabalho de filtragem e qualidade em uma sessão e branch, e incluiremos tudo neste PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionar o PR completo da funcionalidade e as evidências de verificação;
- autorizar o Agent Merge somente depois da revisão e confirmar que o PR foi mesclado.

## Cenário

Ao longo do fluxo de trabalho de filtragem, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora, a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo o controle da autorização de mesclagem com o desenvolvedor.

## Conheça o Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir um pull request no aplicativo GitHub Copilot. Quando você o habilita, a sessão do aplicativo lê seu pull request e resolve os impedimentos: corrige verificações de integração contínua (CI) com falha, responde a comentários de revisão e faz rebase quando necessário. Em seguida, o mescla assim que o GitHub permitir. O processo é executado em segundo plano, continua após a reinicialização do aplicativo e é desativado quando o pull request é mesclado.

Até agora, você mesmo selecionou **Merge pull request**. O Agent Merge pode assumir essa responsabilidade, mas ainda precisa de autorização explícita para editar o código e mesclar. Revise as ações permitidas e o trabalho antes de conceder a permissão de mesclagem.

## Use o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo do PR.

1. Use o seletor de agente para escolher **Default agent**.
2. Selecione a lista suspensa ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Escolher a opção no menu suspenso não o inicia.

O processo do Agent Merge será iniciado. Ele:

- criará o pull request com título e descrição;
- se você tiver iniciado a sessão a partir de uma issue, incluirá uma referência à issue relacionada no corpo da descrição;
- fará rebase ou tratará possíveis conflitos de mesclagem com a branch de destino;
- monitorará o processo de CI para confirmar que todas as verificações foram aprovadas;
- monitorará comentários de outros desenvolvedores ou da revisão de código do Copilot e fará atualizações para resolvê-los;
- poderá mesclar automaticamente o PR depois que tudo for concluído com êxito.

Vamos permitir que o Agent Merge também mescle o PR depois que todas as verificações forem aprovadas.

5. Revise o diff do PR e as evidências de verificação antes de conceder permissão de mesclagem.
6. Selecione a lista suspensa ao lado de **Agent Merge**.
7. Confirme se a opção **Merge pull request** está marcada.
8. Peça explicitamente ao agente que faça a mesclagem:

    ```plaintext
    Mescle o PR depois que todas as verificações e aprovações obrigatórias forem concluídas com êxito. Não ignore as proteções do repositório.
    ```

9. Acompanhe o progresso e resolva quaisquer bloqueios informados. Confirme que o status do PR é **Merged** antes de continuar. Ter habilitado a permissão de mesclagem ou um agente em execução não confirma que a mesclagem foi concluída.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem permissões ausentes. Resolva esses bloqueios antes de continuar.

## Resumo e próximas etapas

Você automatizou várias partes do processo de desenvolvimento: geração de código, testes e validação e, agora, o processo do pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionou o PR completo da funcionalidade e as evidências de verificação;
- autorizou o Agent Merge somente depois da revisão e confirmou que o PR foi mesclado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma maneira mais rica de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app

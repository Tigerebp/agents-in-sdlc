---
title: "Lição 8 - Criar e integrar o PR do recurso"
description: "Revise em conjunto a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações das instruções e da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em um único branch. Agora, revise tudo em conjunto e abra um pull request. Você mesclou o PR de avaliação por estrelas manualmente; desta vez, permita que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos o recurso, as atualizações das instruções e da skill e o agente de QA em alguns PRs separados. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma sessão e um branch, e incluiremos todo esse trabalho neste PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionar todo o PR do recurso e as evidências de verificação;
- autorizar o Agent Merge somente depois da revisão e confirmar que o PR foi mesclado.

## Cenário

Durante o fluxo de trabalho de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora, a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo o controle da autorização de mesclagem com a pessoa desenvolvedora.

## Conheça o Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir um pull request no aplicativo GitHub Copilot. Quando habilitado, a sessão do aplicativo lê o pull request e resolve o que estiver bloqueando a mesclagem: corrige verificações de integração contínua (CI) com falha, responde a comentários de revisão e faz rebase quando necessário. Depois, mescla o PR assim que o GitHub permite. O Agent Merge é executado em segundo plano, continua funcionando após reinicializações do aplicativo e é desativado automaticamente quando o pull request é mesclado.

Até agora, você selecionou **Merge pull request** por conta própria. O Agent Merge pode assumir essa responsabilidade, mas sua capacidade de editar código e fazer a mesclagem ainda exige sua autorização explícita. Revise as ações permitidas e o trabalho antes de conceder permissão para mesclar.

## Use o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo do PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione o menu suspenso ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Apenas escolher a opção no menu suspenso não inicia o processo.

O Agent Merge começa a trabalhar. Ele vai:

- criar o pull request com título e descrição;
- se você iniciou a sessão a partir de uma issue, incluir no corpo da descrição uma referência à issue correspondente;
- fazer rebase ou resolver possíveis conflitos de mesclagem com o branch de destino;
- monitorar o processo de CI para garantir que todas as verificações sejam aprovadas;
- monitorar o PR para receber feedback de outras pessoas desenvolvedoras ou da revisão de código do Copilot e atualizar o código para resolver os comentários;
- opcionalmente, fazer o merge automático do PR quando tudo for aprovado.

Vamos permitir que o Agent Merge também mescle o PR depois que tudo for aprovado.

5. Revise o diff do PR e as evidências de verificação antes de conceder permissão para mesclar.
6. Selecione o menu suspenso ao lado de **Agent Merge**.
7. Confirme que há uma marca ao lado de **Merge pull request**.
8. Peça explicitamente ao agente para mesclar:

    ```plaintext
    Mescle o PR quando todas as verificações e aprovações obrigatórias forem concluídas. Não ignore as proteções do repositório.
    ```

9. Acompanhe o progresso e resolva eventuais impedimentos informados. Confirme que o status do PR é **Merged** antes de continuar; permitir a mesclagem ou ter um agente em execução não confirma que o PR foi mesclado.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem as permissões ausentes. Resolva esses impedimentos antes de continuar.

## Resumo e próximos passos

Você automatizou várias etapas do processo de desenvolvimento, incluindo geração de código, testes e validação e, agora, o processo de pull request. Nesta lição, você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionou todo o PR do recurso e as evidências de verificação;
- autorizou o Agent Merge somente depois da revisão e confirmou que o PR foi mesclado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma forma mais completa de examinar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app

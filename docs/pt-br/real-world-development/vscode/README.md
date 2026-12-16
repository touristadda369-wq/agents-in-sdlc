---
slug: pt-br/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** no VS Code traz o GitHub Copilot para o editor que você já usa. No Visual Studio Code (e no GitHub Codespaces), você conduzirá o Copilot Chat no modo de agente, conectará ferramentas externas por meio do MCP e usará agentes personalizados — tudo sem sair do IDE, onde o Copilot tem acesso aos seus arquivos, ao terminal e aos problemas.

Você começará adicionando instruções personalizadas e observando o Copilot segui-las. Em seguida, usará o modo de agente para criar uma funcionalidade de filtragem na interface, na camada de dados e nos testes. Depois, conectará o servidor MCP do Playwright e permitirá que o Copilot controle um navegador para testar a funcionalidade antes de abrir um pull request. Por fim, revisará e usará um agente personalizado para tarefas de acessibilidade e monitorará, conduzirá e iterará nas alterações do Copilot — tudo sem sair do editor.

## Exercícios

| Exercício | Tema | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione e verifique instruções personalizadas no VS Code |
| [2. Modo de agente][ex2] | Modo de agente | Crie uma funcionalidade de filtragem com o modo de agente |
| [3. MCP com Playwright][ex3] | Ferramentas externas | Teste sua funcionalidade em um navegador com o servidor MCP do Playwright |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revise e use agentes personalizados |
| [5. Gerenciamento de agentes][ex5] | Monitoramento | Monitore e conduza sessões do agente |
| [6. Iteração][ex6] | Revisão | Revise localmente o trabalho do Copilot e escolha os próximos passos |
| [Opcional: Incorpore o Foundry][foundry-toolkit] | Agentes de IA | Prepare um modelo, implante um agente e conecte-o ao site em três módulos com o VS Code e o Foundry Toolkit |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano **Copilot Student, Pro, Pro+, Business ou Enterprise** ativo
- [ ] Acesso ao GitHub Codespaces

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente por meio do [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop — assim, você pode concluir todos os percursos com esse plano.

[callout-student-plan-education]: https://github.com/education/students

## Primeiros passos

**[Comece pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/

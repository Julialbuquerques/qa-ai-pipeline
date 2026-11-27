# Pipeline de QA com agentes de IA

Um pipeline de qualidade que cobre o ciclo inteiro de uma entrega, do requisito à produção, operado por 23 skills e agentes de IA (Claude) integrados ao Linear, Testmo, Outline e Slack via MCP.

Em 5 meses de operação, em 4 times de produto, o pipeline validou **mais de 110 entregas** e barrou **quase 200 defeitos antes do deploy**, com pico de mais de 100 em um único mês.

> Projeto real, construído e operado por mim como QA Engineer em uma healthtech. Nomes de empresa, produtos, times, pessoas, IDs e URLs foram substituídos por nomes fictícios (`Acme`, `Acme Flow`, `Team Alpha`…). Nenhum código de produto ou dado de cliente está neste repositório.

## Por que existe

O QA dependia de etapas manuais e desconectadas: documentação desatualizada, casos de teste reescritos à mão em cada ferramenta e nenhum rastro entre issue, teste e execução. Com vários times entregando em paralelo, isso não escalava.

A resposta não foi "usar IA para escrever testes". Foi desenhar uma **arquitetura de agentes** em que cada etapa do ciclo de qualidade tem uma responsabilidade única, uma saída definida e um ponto de revisão humana onde o risco é maior.

## Arquitetura

```mermaid
flowchart LR
    A[Análise documental<br/>issue × documentação] --> B[Desenho de CTs<br/>repositório × sessão exploratória]
    B --> C[Publicação<br/>Linear + Testmo]
    C --> D[Execução assistida<br/>navegador, retestes, produção]
    C --> E[Automação E2E<br/>Playwright → PR em rascunho]
    D --> F[Pós-produção<br/>escapes e bugs de agentes de IA]
    E --> F
    F -. falhas viram novos CTs .-> B

    classDef human fill:#eef4ff,stroke:#2b6cb0
    class B,E human
```

Etapas em azul têm revisão humana obrigatória: os CTs são gerados **para revisão** e a automação nasce como **PR em rascunho**.

Detalhes e decisões de design: [docs/arquitetura.md](docs/arquitetura.md).

## Estudos de caso

1. [Pipeline de QA com agentes de IA](docs/casos/01-pipeline.md): como as 23 peças se encadeiam e o que aprendi operando.
2. [Automação E2E assistida por IA](docs/casos/02-automacao-e2e.md): do caso de teste marcado como "Automação" ao PR de Playwright.
3. [Aprender com os bugs que escapam](docs/casos/03-pos-producao.md): análise de escape e reprodução de bugs em agentes conversacionais.

## Inventário

| Etapa | Skill / agente | O que faz |
| --- | --- | --- |
| Análise | [product-doc-analyzer](skills/product-doc-analyzer/SKILL.md) | Lacunas entre issue e documentação → bloco `documentation:` |
| Análise | [doc-writer](skills/doc-writer/SKILL.md) | Aplica as mudanças nos docs e sugere commit e branch |
| Análise | [doc-consistency-checker](agents/doc-consistency-checker.md) | Audita coerência entre as regras dos agentes conversacionais do produto |
| Desenho | [qa-test-architect](skills/qa-test-architect/SKILL.md) | CTs por criticidade: repositório × sessão exploratória |
| Desenho | [template-criacao-casos-testes](skills/template-criacao-casos-testes/SKILL.md) | CTs em tabela simples, sem integração |
| Desenho | [leitor-pr](skills/leitor-pr/SKILL.md) | PR × plano de testes; checklist de reteste de bug |
| Publicação | [linear-ct-exporter](skills/linear-ct-exporter/SKILL.md) | Sub-issue de QA no Linear, atualizada por trecho |
| Publicação | [testmo-api-exporter](skills/testmo-api-exporter/SKILL.md) | CTs e sessões no Testmo, com checagem de duplicatas |
| Execução | [qa-chrome-tester](skills/qa-chrome-tester/SKILL.md) | Executa CTs no navegador, retestes e testes em produção |
| Execução | [impedibug-writer](skills/impedibug-writer/SKILL.md) | Registro padronizado com evidência e hipótese de causa |
| Reporte | [qa-issue-report](skills/qa-issue-report/SKILL.md) | Relatório de QA agendado (Testmo + Linear + Slack) |
| Automação | [e2e-automation-linear](skills/e2e-automation-linear/SKILL.md) | Filtra os CTs marcados como Automação e cria as subtasks |
| Automação | [e2e-testid-writer](skills/e2e-testid-writer/SKILL.md) | Insere `data-testid` no front via PR e trava a automação até chegarem |
| Automação | [e2e-automation-cowork](skills/e2e-automation-cowork/SKILL.md) | Gera a automação Playwright e abre o PR em rascunho |
| Pós-produção | [bug-escape-analyzer](skills/bug-escape-analyzer/SKILL.md) | Classifica por que um bug escapou para produção |
| Pós-produção | [bug-backlog-analyzer](skills/bug-backlog-analyzer/SKILL.md) | Triagem e priorização do backlog de bugs |
| Pós-produção | [bug-validator](skills/bug-validator/SKILL.md) | Gera a suíte de cenários para bugs de agentes de IA |
| Pós-produção | [bug-repro-tracker](skills/bug-repro-tracker/SKILL.md) | Registra se cada bug reproduziu após a suíte |

Este repositório traz 18 das 23 peças do pipeline. Das 23, 17 criei do zero e 6 adaptei de uma base interna de automação de outro time (entre elas a `e2e-automation-linear`). As 5 adaptadas restantes (padrões, execução, git, revisão de PR e orquestração da automação) não estão publicadas aqui.

## Resultados

| Métrica | Valor |
| --- | --- |
| Entregas validadas | mais de 110 (ago–nov/2026) |
| Defeitos barrados antes do deploy | quase 200 (jun–nov/2026), pico de 106 em um mês |
| Bugs de produção triados | 122, com prioridade, confiança e próxima ação |
| Bugs com hipótese de causa | 80 |
| Possíveis duplicatas apontadas | 27 |
| Cenários de teste reproduzíveis gerados | 27 |
| Times de produto atendidos | 4 |

## Stack

Claude (skills e agentes) · MCP · Linear · Testmo · Outline · Slack · Playwright · TypeScript · Git

## Como ler uma skill

Cada pasta em `skills/` tem um `SKILL.md`: o contrato da skill (quando usar, entradas, passos, regras e formato de saída). Algumas têm `references/` com modelos e matrizes de apoio. As skills foram escritas para o formato de skills do Claude e assumem conectores MCP do Linear e do Testmo.

## Autora

Júlia Albuquerque, QA Engineer · [github.com/Julialbuquerques](https://github.com/Julialbuquerques)

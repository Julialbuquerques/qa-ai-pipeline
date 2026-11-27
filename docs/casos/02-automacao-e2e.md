# Caso 2: automação E2E assistida por IA

**Resultado:** uma cadeia de agentes que transforma os casos de teste marcados como Automação em um PR de Playwright em rascunho, sobre uma arquitetura em camadas que estruturei para o produto.

## Problema

O produto não tinha automação E2E própria. O front é AngularJS com um design system em Shadow DOM, muitos elementos não tinham atributo de teste, e escrever cada teste à mão não acompanhava o ritmo de entregas.

## Solução

1. Adaptei ao meu time o padrão de skills de automação de outro time (padrões, execução, git, revisão de PR).
2. Reorganizei o código em camadas: paths (seletores), page objects e fixtures, separados das specs.
3. Criei o filtro que lê a sub-issue de QA e só leva para automação os CTs do repositório marcados como Automação. Os manuais e a sessão exploratória ficam de fora.
4. Criei a etapa que insere `data-testid` no front via PR e trava a automação até eles chegarem à branch.
5. Criei a etapa que gera a automação e abre o PR em rascunho, com Testmo e Linear atualizados.

```mermaid
flowchart LR
    S[(Sub-issue de QA)] --> F{CT marcado<br/>Automação?}
    F -- não --> X[fica manual]
    F -- sim --> T[insere data-testid<br/>via PR no front]
    T --> W{testids na branch?}
    W -- não --> T
    W -- sim --> G[gera spec Playwright<br/>paths + page objects + fixtures]
    G --> R[roda e valida]
    R --> P[(PR em rascunho<br/>+ Testmo + Linear)]
```

## Decisões de design

- **Seletores estáveis:** só `data-testid` ou `data-cy`, nunca classe CSS ou estado Angular (`ng-dirty`, `ng-invalid`), para evitar testes instáveis.
- **Page objects com métodos estáticos**, recebendo `page` como primeiro parâmetro, e enum de seletores por domínio.
- **Dados de teste criados e limpos via API** no `beforeEach` e `afterEach`, sem depender de estado anterior.
- **Nada de Shadow DOM direto:** componentes do design system passam por helpers.

## Resultado

18 testes em 5 suítes (chats e configurações) e um fluxo repetível do CT ao PR.

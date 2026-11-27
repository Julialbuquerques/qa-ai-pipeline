# Arquitetura

O pipeline separa o ciclo de qualidade em seis etapas. Cada etapa tem uma ou mais skills com uma única responsabilidade, e a saída de uma é a entrada da próxima.

## Fluxo de dados

```mermaid
flowchart TB
    I[(Issue no Linear)] --> PDA[product-doc-analyzer]
    D[(Documentação<br/>do produto)] --> PDA
    PDA -- "bloco documentation:" --> DW[doc-writer]
    DW --> OUT[(Outline)]
    PDA -- "bloco documentation:" --> QTA[qa-test-architect]
    I --> QTA
    QTA -- "YAML de CTs<br/>(revisado por humano)" --> LCE[linear-ct-exporter]
    QTA -- "YAML de CTs" --> TAE[testmo-api-exporter]
    LCE --> SUB[(Sub-issue de QA)]
    TAE --> TM[(Testmo)]
    PR[(Pull request)] --> LPR[leitor-pr]
    SUB --> LPR
    SUB --> CHR[qa-chrome-tester]
    CHR --> IMP[impedibug-writer]
    IMP --> REV{revisor<br/>independente}
    REV --> BUG[(Impedibug no Linear)]
    SUB --> AL[e2e-automation-linear]
    AL --> TID[e2e-testid-writer]
    TID --> AC[e2e-automation-cowork]
    AC --> DPR[(PR em rascunho)]
    TM --> REP[qa-issue-report]
    SUB --> REP
    REP --> SL[(Slack)]
    SUP[(Bugs de produção)] --> BEA[bug-escape-analyzer]
    SUP --> BBA[bug-backlog-analyzer]
    BBA --> BV[bug-validator]
    BV --> BRT[bug-repro-tracker]
    BEA -. novos CTs .-> QTA
```

## Decisões de design

**Uma responsabilidade por skill.** Cada skill faz uma coisa e entrega um artefato com formato fixo (`documentation:`, YAML de CTs, sub-issue, relatório). Isso permite rodar uma etapa sozinha, trocar uma peça sem mexer nas outras e depurar onde o resultado desandou.

**Revisão humana onde o risco é maior.** Os CTs são gerados para revisão antes de publicar. A automação nasce como PR em rascunho. O registro de bug passa por um revisor independente antes de ir para o Linear. A automação fica travada até os `data-testid` chegarem à branch.

**Idempotência.** Rodar duas vezes não pode duplicar nem apagar trabalho. Os exportadores checam duplicatas e atualizam a sub-issue por trecho, preservando edições manuais. O rastreador de reprodução ignora relatórios já registrados.

**Acesso só pelos conectores.** As skills falam com Linear e Testmo apenas via MCP: nunca chamam a API direto nem leem tokens. As skills de pós-produção são só leitura no backlog.

**Fonte citada em toda afirmação.** Classificações de escape, hipóteses de causa e lacunas de documentação sempre citam a issue, o CT ou o trecho de doc de onde vieram, com um nível de confiança. Sem sinal suficiente, a resposta é "não determinável".

**Onde cada etapa roda.** Análise, desenho e publicação são disparadas a partir do Linear. A documentação roda localmente, porque edita o repositório, e a execução roda no navegador. A exportação para o Testmo e o relatório de QA também rodam como tarefas agendadas.

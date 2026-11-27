---
name: "product-doc-analyzer"
description: "Analisador de gap documental da Acme. Recebe uma issue_key do Linear e a documentação do repositório product-docs, e produz um bloco documentation: com regras de negócio identificadas, documentos impactados, sugestões de atualização e nível de confiança da análise. Nenhuma alteração é feita no repositório sem chamar o doc-writer. A saída segue para a qa-test-architect independentemente de as atualizações terem sido aplicadas. Triggers: \"analisa a documentação\", \"compara com a doc\", \"verifica a doc\", \"checa a documentação da issue\", \"roda o doc-analyzer\", \"product-doc-analyzer\"."
---

# Product Doc Analyzer — Acme

Analisador de gap documental. Responsabilidade única: cruzar issue + docs e
produzir o bloco `documentation:` para consumo da `qa-test-architect`.

**Não aplica mudanças diretamente.** Toda escrita e edição de arquivos é
delegada à skill `doc-writer` após aprovação explícita.

Não analisa cenários de teste, não classifica risco de QA, não gera CTs.
Isso é trabalho da `qa-test-architect`.

---

## ⚠️ REGRAS GLOBAIS

**Nenhum arquivo é alterado por esta skill.** Para aplicar mudanças,
invocar a skill `doc-writer` passando o bloco `documentation:` como contexto.

**A saída final é emitida sempre**, mesmo que as atualizações estejam pendentes.
O campo `applied` indica o estado de cada item.

---

## Contexto do ambiente

- **Repositório de docs (`product-docs`)**: fica no computador da usuária, em
  `~/Documents/acme-hub/product-docs`. É **somente consulta** para esta skill.
  Localizar nesta ordem (ver Passo 0):
  1. Pasta já conectada à sessão que contenha `docs/contexto_geral_plataforma.md`:
     ```bash
     ls -d $HOME/mnt/*/docs/contexto_geral_plataforma.md $HOME/mnt/*/*/docs/contexto_geral_plataforma.md /sessions/*/mnt/*/docs/contexto_geral_plataforma.md 2>/dev/null
     ```
  2. Se não estiver conectada: pedir acesso com `device_request_folder_access` em
     `~/Documents/acme-hub/product-docs` (motivo: ler a documentação, somente consulta).
  3. Se ainda assim não encontrar: **parar e perguntar à usuária onde está o repositório**.
  **Nunca** usar caminho de outra pessoa, nunca usar `.` como "repositório" por padrão e nunca
  seguir a análise sem ter lido a documentação.
  **Exceção — Modo automático do `doc-writer` (Ready to Deploy):** ler a documentação do clone
  da automação, `$HOME/mnt/repos/.docs-auto/product-docs` (sempre no último commit da branch
  padrão). Antes, conferir `$HOME/mnt/repos/.docs-auto/status.txt`: `fetch=ok` e `fim=` com
  menos de 2h; senão a base está velha e a análise não segue (quem decide o aviso é a tarefa).
- **Pasta de docs editáveis**: `docs/`
- **Linear**: `linear.app/acme-team` (MCP Linear conectado)

### Estrutura de docs editáveis
```
docs/
  contexto_geral_plataforma.md
  prompt_agentes_geral.md
  agentes/
    agendamento.md
    agendamento_link.md
    agendamento_terceiros.md
    cadastro.md
    disparo_automatico.md
  submodulos/
    chats.md
    consumo.md
    dashboard_atendimento.md
    envios.md
    leads.md
    paineis.md
  prontuario/          # Team Omega — prontuário novo, GUS, solicitações, oftalmologia (Tipo 2)
  docsign/             # Team Omega — questionário do DocSign (Tipo 2)
```

---

## PASSO 0 — Localizar a documentação

Seguir a ordem do "Contexto do ambiente". Confirmar que o arquivo
`docs/contexto_geral_plataforma.md` existe no caminho encontrado e informar no chat:
`Documentação encontrada em: [caminho]`.

Se a documentação não for encontrada, **não seguir para os próximos passos**. Perguntar:
*"Não encontrei o repositório product-docs. Em qual pasta ele está?"* e aguardar.

---

## PASSO 1 — Ler a issue no Linear

Use `get_issue` com o identificador da issue (ex: `ALP-123`). Extrair:
- `title`, `description`, `labels`
- `children` (sub-issues), `relations` (use `includeRelations: true`)
- comentários via `list_comments` — **todos**, todas as páginas, inclusive respostas e
  comentários inline; no Modo automático do `doc-writer`, também os comentários das sub-issues
  (em especial a `[QA]`), porque é ali que as regras costumam ser fechadas depois da descrição

A issue é lida para **entender o contexto** — o que está mudando, qual módulo
é afetado, quais comportamentos são introduzidos ou alterados.

---

## PASSO 2 — Identificar docs relevantes

Com base no título, descrição e labels da issue, identificar
quais arquivos do repositório são candidatos a leitura. Estratégia:

1. Mapear palavras-chave da issue para módulos conhecidos:
   - agendamento → `docs/agentes/agendamento*.md`
   - leads → `docs/submodulos/leads.md`
   - envios → `docs/submodulos/envios.md`
   - chats → `docs/submodulos/chats.md`
   - consumo / painéis → `docs/submodulos/consumo.md`, `docs/submodulos/paineis.md`
   - agentes / disparo → `docs/agentes/disparo_automatico.md`
   - cadastro → `docs/agentes/cadastro.md`
   - **Team Omega (OMG)** — prontuário novo, evoluções, laudo, rascunho, finalizar
     atendimento, impressão/PDF, GUS, solicitação de cirurgia/exames, orçamento, TUSS/LOINC,
     oftalmologia → `docs/prontuario/*.md` (listar a pasta e escolher pelo tema; arquivos
     sugeridos: `evolucoes.md`, `finalizar_atendimento.md`, `laudo.md`, `gus.md`,
     `solicitacao_cirurgia.md`, `solicitacao_exames.md`, `oftalmologia.md`)
   - DocSign / questionário → `docs/docsign/questionario.md`
   - Escopo pela **descrição** da issue, não pelo time: issue do OMG que trata de Flow usa os
     mapeamentos acima do Flow. Prontuário/DocSign de times que não sejam o OMG: fora do escopo.

2. Sempre incluir `docs/contexto_geral_plataforma.md` como base de contexto.

Listar os arquivos que serão lidos antes de avançar.

---

## PASSO 3 — Ler a documentação

Ler o conteúdo de cada arquivo identificado no Passo 2.

---

## PASSO 4 — Gap analysis: issue × documentação

Foco exclusivo: **o que está desalinhado ou ausente na documentação** em
relação ao que a issue introduz ou altera.

**Extrair regras de negócio documentadas** relevantes ao tema da issue.
Apenas regras já documentadas — não inferir comportamentos não escritos.

**Classificar o impacto documental** em uma das três situações:

### Situação A — Feature nova, módulo já existe
A issue introduz comportamento novo dentro de um módulo/submodulo já mapeado
em `docs/`. Sugerir atualização no arquivo existente com a seção e conteúdo
que deve ser adicionado.

### Situação B — Feature nova, módulo não existe
A issue introduz um módulo ou submodulo que não tem nenhum arquivo em `docs/`.
Sugerir criação de novo arquivo. O `doc-writer` usará seus templates para
estruturar o conteúdo:
- Se for um agente: `docs/agentes/[nome].md` → template Tipo 1
- Se for um submódulo de UI: `docs/submodulos/[nome].md` → template Tipo 2
- Se for funcionalidade do Team Omega: `docs/prontuario/[tema].md` ou
  `docs/docsign/[tema].md` → template Tipo 2 (`template_type: "prontuario"` ou `"docsign"`).
  Enquanto essas pastas estiverem vazias, a primeira issue de cada tema cai aqui (Situação B):
  documentar **só o que a issue e a discussão definem**, sem inventar o restante da tela.

### Situação C — Documentação desatualizada
O arquivo existe e cobre o módulo, mas o conteúdo conflita com o que a issue
descreve. Sugerir atualização da seção específica.

**Avaliar confiança da análise** com base nos critérios:
- `high` — issue bem especificada com critérios de aceite claros + doc cobre o módulo
- `medium` — issue tem lacunas ou doc está parcialmente desatualizada / incompleta
- `low` — issue vaga, módulo pouco ou nada documentado, ou doc contradiz
  comportamentos sem resolução clara
- A confiança **nunca** é `high` se algum arquivo listado no Passo 2 não pôde ser lido —
  nesse caso, citar os arquivos não lidos no motivo.

---

## PASSO 5 — Apresentar análise para validação

```
📚 DOCUMENTAÇÃO ANALISADA
[lista de arquivos lidos]

📋 REGRAS DE NEGÓCIO IDENTIFICADAS
[regras extraídas dos docs relevantes à issue]

📝 IMPACTO DOCUMENTAL

  [A] Atualizar arquivo existente
  - docs/[arquivo].md — seção "[seção]"
    Motivo: [motivo]
    Como ficará no arquivo:
    ```markdown
    [trecho completo da seção após a atualização — inclui o conteúdo
     já existente + linhas novas ou alteradas marcadas com ← NOVO
     ou ← ALTERADO ao final da linha]
    ```

  [B] Criar novo arquivo
  - docs/[pasta]/[nome].md
    Motivo: [módulo novo não documentado]
    Tipo de template: [Tipo 1 — Agente | Tipo 2 — Submódulo (inclui docs/prontuario e docs/docsign)]
    Conteúdo sugerido:
    ```markdown
    [estrutura de seções baseada no template correspondente do doc-writer]
    ```

  [C] Corrigir documentação desatualizada
  - docs/[arquivo].md — seção "[seção]"
    Motivo: [motivo]
    Como ficará no arquivo:
    ```markdown
    [trecho completo da seção corrigida, com linhas alteradas marcadas
     com ← ALTERADO ao final]
    ```

🎯 CONFIANÇA DA ANÁLISE: [high | medium | low]
   [motivo em uma linha]
```

**A saída final (Passo 6) é emitida imediatamente após esta etapa.**

Para aplicar as alterações no repositório:
→ Invocar a skill `doc-writer` com o bloco `documentation:` como contexto.
   O doc-writer aplicará os templates corretos, verificará conflitos internos
   e sugerirá a mensagem de commit.

---

## PASSO 6 — Emitir saída final (não aguarda aprovação)

Emitir o bloco abaixo imediatamente após a validação da análise.
Este bloco é o input adicional para a `qa-test-architect` e o contexto
para o `doc-writer` aplicar as mudanças.

```yaml
documentation:
  files_reviewed:
    - path: "docs/submodulos/leads.md"
      editable: true

  rules:
    - "[regra de negócio extraída dos docs]"
    - "[regra de negócio extraída dos docs]"

  update_required: true   # false se não houver impacto documental

  impacted_documents:
    - "docs/[arquivo].md"

  update_suggestions:
    - type: "update"          # update | create
      file: "docs/[arquivo].md"
      section: "[seção]"
      reason: "[motivo]"
      template_type: null     # null para update; "agente", "submodulo", "prontuario" ou "docsign" para create
      suggested_content: "[descrição do que adicionar/alterar]"
      applied: false

    - type: "create"
      file: "docs/[pasta]/[nome].md"
      reason: "[módulo novo introduzido pela feature]"
      template_type: "agente"   # "agente", "submodulo", "prontuario" ou "docsign"
      suggested_structure: "[seções sugeridas baseadas no template do doc-writer]"
      applied: false

  confidence: high            # high | medium | low
  confidence_reason: "[motivo em uma linha]"
```
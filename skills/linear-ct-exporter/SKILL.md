---
name: linear-ct-exporter
description: "Publica o output da skill qa-test-architect como sub-issue de QA na\nissue principal no Linear. Recebe o bloco YAML gerado pela qa-test-architect,\nformata os CTs em Markdown, cria a sub-issue de QA se não existir (com\nlabel \"QA\" e título \"[QA] + título da issue pai\") e atualiza a descrição\npor trecho, sem apagar ajustes feitos depois (revisão do PR, edições à mão).\nUse quando o usuário quiser registrar os CTs no Linear após aprovação da\nqa-test-architect.\nTriggers: \"posta no Linear\", \"atualiza a sub-issue\", \"manda pro Linear\",\n\"registra os CTs na issue\", \"publica no Linear\", \"exporta pro Linear\".\n"
---

# Linear CT Exporter — Acme

Publica o output aprovado da `qa-test-architect` na sub-issue de QA da
issue principal. Formata os CTs em Markdown, cria a sub-issue se não existir
e transiciona o status até In Review.

---

## ⚠️ REGRAS GLOBAIS

**Publicar sem pedir aprovação** (autorizado pela usuária para a sub-issue de QA). Os CTs já
foram aprovados na `qa-test-architect`. Depois de publicar, mostrar no chat o resumo do que mudou.

**Nunca apagar o que já está na sub-issue.** Se a sub-issue já tiver descrição, ela é tratada
como a versão oficial: a skill só **acrescenta** ou **substitui o trecho que mudou** (Passo 5B),
nunca reescreve a descrição inteira. Conteúdos protegidos, que nunca são removidos nem
reescritos por esta skill:
- linhas `⚠️ Não confirmado — …` e notas `_Ajuste [data]: …_` (Passo 7 da `qa-test-architect`);
- a seção `### Comportamentos identificados na revisão do PR …` e os CTs dentro dela;
- lacunas marcadas `(revisão do PR, …)`;
- qualquer trecho que não exista no bloco YAML (editado à mão por alguém) — manter e avisar.

---

## Contexto do ambiente

- **Linear**: `linear.app/acme-team` (MCP Linear conectado)
- **Usuário logado**: email disponível no contexto da sessão

---

## PASSO 1 — Obter o bloco de saída

O usuário deve fornecer o bloco `yaml` gerado pela skill `qa-test-architect`.
Se não houver bloco, solicitar:
*"Cole o bloco de saída da qa-test-architect para continuar."*

Extrair do bloco:
- `metadata.issue_key` — chave da issue principal (ex: `GAM-3619`, `DEL-42`, `ALP-10`)
- `repository_tests` — lista de CTs do repositório, incluindo para cada CT:
  `nome`, `strategy`, `preconditions` (pré-requisitos), `steps` (passo a passo)
  e `expected_result` (comportamento esperado)
- `session_tests` — cenários exploratórios
- `metadata.session_name`, `metadata.mission`
- `analysis.gaps` — lacunas identificadas (se houver)
- `analysis.impact` — áreas impactadas com justificativa
- `analysis.risks` — classificação de risco por categoria

---

## PASSO 2 — Localizar ou criar a sub-issue de QA

### 2a. Buscar a issue principal

Use `get_issue` com `metadata.issue_key`. Extrair:
- `id`, `title`, `teamId`, `projectId`, `projectMilestone.name`

**Não exibir o conteúdo da issue no chat.** Informar apenas:
`Issue encontrada: [issue_key] — [title]` e prosseguir.

Se `projectMilestone.name` estiver preenchido, usar como Delivery nos metadados.
Se vazio, exibir `—`.

### 2b. Buscar sub-issue de QA existente

Use `list_issues` com `parentId: [id da issue principal]` e `label: "QA"`.

- Se encontrar → usar essa issue. Informar: `Sub-issue de QA encontrada: [key]`
- Se não encontrar → criar no Passo 2c

### 2c. Criar sub-issue de QA (se não existir)

Use `save_issue` com:
- `title`: `[QA] [title da issue principal]`
- `teamId`: mesmo team da issue principal
- `parentId`: id da issue principal
- `labelNames`: `["QA"]`
- `projectId`: mesmo projeto da issue principal (se houver)

Após criar, informar: `Sub-issue de QA criada: [nova key]` e prosseguir.

---

## PASSO 3 — Montar o conteúdo em Markdown

Construir o corpo da descrição com a estrutura abaixo.

```
## 🧪 Casos de Teste — [ISSUE_KEY]

> Gerado automaticamente pela qa-test-architect
> Issue: [issue_key] | Delivery: [milestone ou —]

---

## 📁 Repositório ([N] test cases)

**CT01** — [Automação|Manual] — [nome completo do CT]

Pré-requisitos:
- [pré-condição 1]
- [pré-condição 2]

Passo a passo:
1. [passo 1]
2. [passo 2]

Comportamento esperado: [expected_result]

---

**CT02** — [Automação|Manual] — [nome completo do CT]

Pré-requisitos:
- [pré-condição 1]

Passo a passo:
1. [passo 1]
2. [passo 2]

Comportamento esperado: [expected_result]

...
(um bloco completo por CT: nome + estratégia, pré-requisitos, passo a passo
e comportamento esperado — sem tabela de metadados adicionais do Testmo)

O rótulo de estratégia vem do campo `strategy` de cada CT em
`repository_tests[].strategy`: `Automated` → **Automação**, `Manual` → **Manual**.

Se um CT não tiver `preconditions` no bloco de origem, omitir a linha
"Pré-requisitos" apenas para esse CT.

Omitir seção inteira se `repository_tests` estiver vazio.

---

## 🧭 Session Exploratória

**Nome:** [session_name]

**Mission:** [mission — parágrafo completo]

### [Nome do Cenário 1]

Pré-requisitos:
- [pré-requisito comum]

**CT01** — [nome do CT]
**CT02** — [nome do CT]
  - *Pré-requisito adicional: [condição específica]*

### [Nome do Cenário 2]
...

Session é exploratória por natureza — o bloco `session_tests` não traz
`steps` nem `expected_result` fixos. Manter apenas nome do CT e
pré-requisitos (comuns + adicionais).

Omitir seção inteira se `session_tests` estiver vazio.

---

## ⚡ Impacto & Risco

**Áreas impactadas:**
- [área] — [justificativa]

**Classificação de risco:**
- 🔴 Negócio: [Alto|Médio|Baixo] — [justificativa]
- 🔴 Operacional: [Alto|Médio|Baixo] — [justificativa]
- 🔴 Regressão: [Alto|Médio|Baixo] — [justificativa]
- 🔴 Integração: [Alto|Médio|Baixo] — [justificativa]
(usar 🔴 para Alto, 🟡 para Médio, 🟢 para Baixo)

---

[se houver lacunas — omitir bloco inteiro se analysis.gaps estiver vazio:]
## ⚠️ Lacunas Identificadas

- Secundária N — [descrição completa] → [decisão: session / aguardar / etc.]
```

---

## PASSO 4 — Ler a descrição atual

`get_issue` na sub-issue de QA e guardar a descrição atual.
- **Vazia** (sub-issue nova ou sem CTs) → Passo 5A.
- **Com conteúdo** → Passo 5B. Nunca usar o 5A nesse caso.

---

## PASSO 5A — Primeira publicação (descrição vazia)

Use `save_issue` com:
- `id`: id da sub-issue de QA
- `description`: Markdown construído no Passo 3

---

## PASSO 5B — Atualização por trecho (descrição já existe)

Comparar o Markdown do Passo 3 com a descrição atual, **bloco a bloco**:
- cada CT do repositório (do `**CTxx** —` até o `---` seguinte);
- cada cenário e CT da session;
- Mission, Impacto & Risco e cada linha de Lacunas.

Para cada bloco:

| Situação | Ação |
|---|---|
| Igual ao atual | Não mexer |
| CT existe e o texto mudou | Substituir **só esse CT**, mantendo logo abaixo dele as linhas protegidas que já existiam (`⚠️ Não confirmado`, `_Ajuste …_`) |
| CT novo | Inserir no fim da sua seção, continuando a numeração |
| CT existe na sub-issue e não está mais no YAML | **Não apagar.** Listar no chat e perguntar se deve sair |
| Lacuna nova | Acrescentar no fim de `⚠️ Lacunas Identificadas`, sem duplicar |
| Trecho protegido (ver Regras Globais) | Nunca mexer |

Aplicar tudo com **um único** `save_issue` usando `patch` (`replace`, `insert_before`, `append`),
nunca com `description` inteira. Se algum trecho âncora não for encontrado (descrição editada à
mão), não forçar: aplicar o resto e listar no chat o que ficou pendente.

Atualizar o contador do título da seção (`## 📁 Repositório ([N] test cases)`) se o número de
CTs mudar.

Mostrar no chat o resumo:
```
📝 [KEY] atualizada por trecho
Alterados: CT02, CT05 · Novos: CT08 · Mantidos sem mudança: 5
Protegidos preservados: 3 marcações ⚠️, 1 seção de revisão do PR
Pendente de decisão: CT06 não está mais no YAML (não apaguei)
```

---

## PASSO 6 — Atribuir responsável

Use `list_users` para buscar o usuário pelo email disponível no contexto da sessão.
Extrair o `id` do usuário encontrado.

Use `save_issue` com:
- `id`: id da sub-issue de QA
- `assigneeId`: id do usuário encontrado

---

## PASSO 7 — Transicionar status

Só transicionar se a sub-issue estiver **antes** de In Review (ex.: Backlog, Todo, In Progress).
Se já estiver em In Review ou depois (Ready to Review, Ready to Test, Done…), **não mexer no
status** — numa atualização por trecho a sub-issue nunca volta de etapa.

Use `list_issue_statuses` com o `teamId` da issue principal para listar os
estados disponíveis do time.

Executar em sequência — aguardar confirmação de cada `save_issue` antes do próximo:

1. **In Progress** — buscar estado com `name == "In Progress"` (type `started`)
   → `save_issue` com `stateId` correspondente

2. **In Review** — buscar estado com `name == "In Review"` (type `started`)
   → `save_issue` com `stateId` correspondente

Se algum dos estados não for encontrado pelo nome exato, buscar por nome
aproximado (contém "progress" ou "review") e avisar antes de prosseguir.

---

Após todos os passos concluídos com sucesso, exibir resumo final:

```
✅ [KEY] atualizada
📋 Descrição: publicada (primeira vez) | atualizada por trecho (ver resumo do Passo 5B)
👤 Responsável: [nome do usuário]
📌 Status: In Review
🔗 [link direto para a sub-issue]
```

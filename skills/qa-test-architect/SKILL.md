---
name: "qa-test-architect"
description: "Analisa issues do Linear (Acme Flow e Team Omega: prontuário, GUS, solicitações, DocSign) e gera CTs para revisão, separando Repositório × Session por criticidade; também revisa o PR contra o plano. Triggers: \"gera CTs pra BET-XXXX\", \"o que testar nessa issue\", \"revisa o PR da BET-XXXX\"."
---

# QA Test Architect — Acme

Cabeça do processo de QA. Analisa a issue, classifica os cenários, gera os
CTs e revisa a cobertura. Nenhum arquivo é gerado — a saída é um bloco
estruturado no chat para consumo das skills `linear-ct-exporter` e `testmo-api-exporter`.

---

## ⚠️ REGRA GLOBAL

**Nenhum arquivo (CSV, Excel) é gerado por esta skill.**

**Aprovação explícita** — aceitar apenas:
`OK`, `Aprovar`, `Pode gerar`, `Pode continuar`, `Prosseguir`

**Ajuste** — qualquer outra resposta é tratada como solicitação de ajuste.
Aplicar o ajuste, reexecutar apenas os blocos afetados e permanecer aguardando
aprovação explícita. Ajustes não avançam o fluxo.

Na ausência de resposta, permanecer no estágio atual.

---

## Contexto do ambiente

- **Linear**: `linear.app/acme-team` (MCP Linear conectado)
- **Testmo**: `https://acme.testmo.net`, projeto **<PROJECT_ID>** (Alpha) — acesso só pelo conector
  do Testmo (`mcp__Testmo__*`) e **só leitura** nesta skill (exceto o item 4 do Passo 7, com
  aprovação). Nunca chamar a API direto nem ler o token; nunca usar ferramentas `delete_*`.

---

## Escopo: Acme Flow e Team Omega

A skill cobre dois escopos, com a **mesma metodologia** (Passos 1 a 7, formato de saída,
Repositório × Session, gates):

| Escopo | Times | Módulos | Raiz no Testmo (projeto <PROJECT_ID>) | Documentação |
|---|---|---|---|---|
| **Acme Flow** | ALP, BET, DEL, GAM, EPS e OMG quando a issue é do Flow | agentes de IA, chats, canais, envios, modelos de mensagem, leads, painéis, consumo, dashboard, jornadas, oportunidades, Meu Dia/Tarefas | `Acme Flow` (id `<FOLDER_ID>`) | `docs/agentes/`, `docs/submodulos/` |
| **Omega (clínico)** | só **Team Omega (OMG)** | prontuário novo (evoluções, laudo, rascunho, finalizar atendimento, barra de registrar/salvar, impressão/PDF), GUS (assistente de IA do prontuário), solicitações de cirurgias e exames (orçamento, TUSS/LOINC), oftalmologia | `Prontuário` (id `<FOLDER_ID>`) | `docs/prontuario/` |
| **Omega (DocSign)** | só **Team Omega (OMG)** | questionário do DocSign (construtor e página de resposta) | `DocSign` (id `<FOLDER_ID>`) | `docs/docsign/` |

- O escopo é decidido pela **descrição** da issue (e pelo projeto do Linear, ex.: `Prontuário`,
  `Solicitação (Cirurgias e Exames)`), nunca só pelo time. Issue do OMG que trata de Flow segue o
  escopo Acme Flow.
- Prontuário/DocSign de **outros times** (fora do OMG) continuam fora desta skill.
- Nos escopos do Omega, a documentação ainda está sendo construída: se `docs/prontuario/` ou
  `docs/docsign/` não tiver o arquivo do tema, os CTs nascem da issue, dos comentários e das
  sub-issues, e a falta de doc vai para `⚠️ Lacunas Identificadas` como "Documentação — tema sem
  arquivo em docs/ (a criar pelo doc-writer)". Isso **não** bloqueia a geração.
- Session: `OMG-XXXX — [Summary da issue]`, como nos demais times.

---

## PASSO 1 — Ler a issue no Linear

> **Regra de ouro:** o plano (Passos 1 a 6) nasce **só da issue**, dos comentários e da
> documentação. Nunca ler o código do repositório para gerar os CTs iniciais — senão os CTs
> passam a testar o que foi feito, e não o que foi pedido. O código entra apenas depois, no
> Passo 7, para conferir o plano.

Use `get_issue` com o identificador da issue (ex: `ALP-123`). Use
`includeRelations: true` para obter relações. Puxe:

- `title`, `description` — base para análise e geração dos CTs
- `children` (sub-issues), `relations`, `parent` — contexto e decisões de implementação
- comentários via `list_comments` — restrições e decisões técnicas
- `state`, `priority`, `labels`

Leia vínculos relevantes (sub-issues de produto, decisões técnicas). Não puxe
todos cegamente.

**Após buscar a issue, não exibir o conteúdo bruto no chat.** Apenas informar:
`Issue encontrada: [issue_key] — [summary]` e prosseguir.

`milestone` → usar como `milestone` nos metadados se preenchido; omitir se vazio.

---

## PASSO 1.5 — Identificar lacunas

Antes de avançar, verificar se há informação suficiente para gerar CTs confiáveis.

Extrair e listar os critérios de aceite identificados na issue. Se não houver
critérios de aceite formais, sinalizar: *"Não identifiquei CAs formais — vou
usar os comportamentos descritos como base. Confirmas?"* e aguardar resposta.

Para cada lacuna identificada, classificar:

**Lacuna crítica** — impede a criação de CTs corretos (ex: comportamento
esperado do fluxo principal não está definido) → bloqueia e aguarda resposta
antes de continuar.

**Lacuna secundária** — afeta edge cases ou comportamentos periféricos, mas
o núcleo pode ser gerado → sinaliza o risco, registra o ponto em aberto e
segue. Esses pontos serão rastreados nos CTs gerados.

Não assumir comportamento não documentado.

---

## PASSO 2 — Analisar e classificar os cenários

### Definição de Cenário e Caso de Teste

**Cenário** representa um fluxo de negócio ou objetivo do usuário — uma
jornada funcional completa. Não é uma categoria de testes, um componente
de interface (modal, banner, botão) ou um agrupamento temático.

O nome do cenário deve ser uma **interpretação direta do título da issue**,
em linguagem de comportamento do usuário. Ex: issue "Busca de contatos sem DDI"
→ cenário "Busca de contatos sem DDI no campo de Nova Conversa".

**Caso de Teste** representa uma validação específica dentro do cenário:
uma condição, variação, regra ou comportamento do fluxo. Um cenário pode
originar vários casos de teste.

Os CTs podem ser **agrupados visualmente** por tema dentro do cenário quando
fizer sentido (ex: fluxo principal / erros / edge cases) — use subgrupos com
rótulo simples entre os CTs, sem criar cenários separados só para isso.

**Regras obrigatórias:**
- NÃO criar cenários para agrupar testes por tema ou componente de UI.
- NÃO criar cenários separados quando todos os CTs pertencem ao mesmo
  fluxo de negócio.
- Agrupar CTs pelo objetivo do usuário e pela regra de negócio validada.
- Criar novo cenário apenas quando houver **mudança real de fluxo, objetivo do
  usuário ou regra de negócio principal** — não apenas porque os CTs cobrem
  aspectos diferentes da mesma feature.
- Nunca transformar cenário em CT sem explicitar os passos necessários.

**Teste do cenário único:** antes de criar um segundo cenário, pergunte:
*"A regra de negócio mudou? O objetivo do usuário mudou?"*
Se a resposta for não, é o mesmo cenário. Uma feature completa tipicamente
tem **1 cenário de session**. Só divida se os fluxos forem genuinamente distintos.

**Exemplo incorreto — dividir por aspecto da mesma feature:**
Cenário: Fluxo e interface da Sugestão de IA → CT01, CT02, CT03
Cenário: Controle de limite de uso → CT04, CT05
*(errado — é a mesma feature, a regra de negócio não mudou)*

**Exemplo incorreto — dividir por componente de UI:**
Cenário: Modal de Criação → CT01 Fechar pelo X / CT02 Fechar fora
Cenário: Banner → CT03 Exibir máscara / CT04 Exibir mensagem
*(errado — são componentes de UI, não fluxos de negócio)*

**Exemplo correto — feature inteira num único cenário:**
Cenário: Sugestão de Resposta com IA no Chat de Atendimento
→ CT01 hint text no estado padrão
→ CT02 funcionalidade indisponível em Notas
→ CT03 digitar durante loading descarta geração
→ CT04 coerência com histórico da conversa
→ CT05 limite independente por clínica
→ CT06 qualidade do tom de voz
*(correto — todos pertencem à mesma feature e ao mesmo objetivo do usuário)*

**Exemplo correto — dois fluxos genuinamente distintos:**
Cenário: Agendar consulta para o próprio paciente
Cenário: Agendar consulta para terceiro
*(correto — são objetivos do usuário diferentes, com regras de negócio próprias)*

---

Com base na issue e nos critérios de aceite extraídos, identificar os cenários
e classificá-los. Antes de apresentar, fazer o checklist interno:

- Cobri o fluxo principal?
- Cobri os fluxos de erro e exceção?
- Cobri os fluxos de borda?
- Todos os critérios de aceite têm pelo menos um cenário associado?

Só avançar quando todas as respostas forem sim.

### Critérios para Repositório × Session

O Repositório deve conter apenas os casos de teste essenciais para validar que a
funcionalidade foi implementada corretamente — a menor suíte possível capaz de comprovar
o funcionamento da feature. A decisão é pela **criticidade** do CT, não por ele ser
positivo ou negativo, e **nunca pela quantidade** de CTs.

Para cada caso de teste, individualmente (nunca em lote), perguntar:

**Se este caso de teste não existir, ainda será possível afirmar, com segurança, que a
funcionalidade está funcionando corretamente?**

- **Não** → Repositório.
- **Sim** → Session.

**Vão para o Repositório:**
- Happy path (fluxo principal)
- Desvios críticos: erros e cenários negativos indispensáveis para validar o comportamento
  esperado
- Validações críticas da regra de negócio
- Qualquer CT cuja ausência comprometa a validação da funcionalidade

**Vão para a Session:**
- Fluxos alternativos
- Casos de borda (edge cases)
- Cenários de exceção
- Validações complementares, de UX, usabilidade ou visual
- Testes de robustez
- Permissões específicas
- Integrações
- Comportamentos "a definir" ou não documentados
- Regressões em áreas adjacentes não mencionadas diretamente na issue
- Demais cenários cuja ausência não comprometa a validação do funcionamento principal

**Anti-padrão a evitar:** criar um CT de repositório para cada critério de aceite.
Critérios de aceite são a especificação da feature, não um mapeamento 1:1 com CTs de
repositório — vários CAs podem ser cobertos num mesmo CT se pertencem ao mesmo fluxo.

### Matriz CA → CT

Montar a matriz de rastreabilidade:

```
CA01 → CT01, CT02
CA02 → CT03
CA03 → CT04, CT05
```

Nenhum critério de aceite pode ficar sem cobertura. Se um CA não tiver CT,
é uma lacuna obrigatória a resolver.

---

## PASSO 2.5 — Análise de impacto

Classificar as áreas impactadas pela issue e justificar o porquê de cada uma:

- Frontend
- Backend
- API
- Permissões
- Integrações
- Banco
- IA/Agentes

Com base no impacto, sugerir regressões que a issue não menciona explicitamente
mas que representam risco real. Essas regressões aparecerão no Passo 4 para
a usuária decidir o que incluir.

---

## PASSO 2.6 — Avaliação de risco

Com base no impacto mapeado no 2.5, classificar os riscos:

- **Risco de negócio** — impacto em fluxos críticos, faturamento, dados do cliente
- **Risco operacional** — impacto em operações do dia a dia
- **Risco de regressão** — chance de quebrar comportamentos existentes
- **Risco de integração** — chance de falha em integrações externas

Classificação para cada categoria: `Alto` / `Médio` / `Baixo` com justificativa.

---

## PASSO 3 — Sugerir metadados

Alimentado pelo impacto (2.5) e risco (2.6):

**Priority**:
- Risco Alto em negócio ou integração → `Critical`
- Funcionalidade principal do sprint, alto impacto → `High`
- Comportamento secundário, impacto moderado → `Normal`
- Edge case ou melhoria menor → `Low`

**Strategy**:
- UI navegável (cliques, formulários, telas) → `Manual`
- API, automação de agente, integração → `Automated`
- Dúvida → `Manual`

**Test type**:
- Funcionalidade nova → `Aceitação`
- Correção de bug ou mudança em comportamento existente → `Regressão`
- Fluxo crítico mínimo (login, disparo, acesso básico) → `Smoke`
- Dúvida → `Aceitação`

**Test layer**: sempre `E2E`.

**Tags** — baseadas no módulo/tema. Exemplos:
`agendamento`, `whatsapp`, `leads`, `permissoes`, `envios`, `chats`,
`dashboard`, `canais`, `faturamento`, `integracao`, `notificacao`

Omega: `prontuario`, `evolucoes`, `laudo`, `finalizar-atendimento`, `gus`,
`solicitacao-cirurgia`, `solicitacao-exames`, `oftalmologia`, `impressao`, `docsign`

**Folder** — caminho no repositório Testmo. Sugerir com base no módulo da issue.
Regra obrigatória: sugerir apenas **1 subpasta** (nunca múltiplos níveis de hierarquia).
O objetivo é centralizar todos os testes no mesmo submódulo. Só sugerir criação
de nova pasta se ainda não existir uma pasta correspondente ao módulo da issue.

**Buscar as pastas atuais no Testmo antes de sugerir** (somente leitura, pelo conector):

1. `get_repository_folders(project_id: <PROJECT_ID>, per_page: 100)`, paginando enquanto `next_page` não
   for `null`. Cada pasta tem `id`, `name`, `parent_id`, `depth`.
2. Montar os caminhos a partir de `parent_id` e considerar só a subárvore da **raiz do escopo**
   (ver "Escopo: Acme Flow e Team Omega"). Formato que a `testmo-api-exporter` resolve:
   - **Acme Flow** → caminho **relativo** à raiz `<FOLDER_ID>`, sem repetir o nome dela
     (ex.: `Módulo / Chats / Meus Chats`).
   - **Omega** → caminho começando pelo **nome da raiz** (ex.: `Prontuário / Evoluções`,
     `Prontuário / Solicitação de cirurgia`, `DocSign / Questionário`). Pasta de tema que ainda
     não existe dentro de `Prontuário` pode ser sugerida (1 nível abaixo da raiz); a criação é
     da `testmo-api-exporter`.
   Usar os nomes exatamente como o conector retorna.
3. Sugerir a pasta a partir dessa lista atual. Informar no chat:
   `Pastas do Testmo: lidas agora pelo conector (N pastas)`.
4. **Se o conector falhar** (tentar de novo uma vez): não chutar pasta. Deixar o campo Folder como
   `[definir — Testmo indisponível]` e avisar no chat (ou no relatório da tarefa agendada). A
   `testmo-api-exporter` resolve a pasta na hora de subir, quando o conector estiver de volta.
   Nunca criar pasta a partir desta skill (criação é da `testmo-api-exporter`, com aprovação).

**Milestone** — incluir apenas se a issue tiver `milestone` preenchido.

**Session:**
- **Name**: `ALP-XXXX — [Summary da issue]`
- **Mission**: parágrafo curto (3 a 5 linhas) descrevendo o que a session vai
  cobrir, baseado nos cenários exploratórios identificados.

---

## PASSO 4 — Apresentar para validação (1ª aprovação)

Apresentar em blocos sequenciais. Solicitações de ajuste reexecutam apenas
os blocos afetados — permanecer neste passo até receber aprovação explícita.

```
📋 LACUNAS IDENTIFICADAS
[lista de lacunas críticas e secundárias, ou "Nenhuma lacuna identificada"]

⚡ IMPACTO E RISCO
[áreas impactadas com justificativa + classificação de risco por categoria]
[regressões sugeridas — incluir nos CTs?]

🔍 CENÁRIOS
📁 REPOSITÓRIO (Test Case) — X cenários

   Cada CT do repositório exibe nome + metadados em tabela. Formato obrigatório:

   ---
   **CT01 — Validar que [descrição completa]**

   | Campo      | Valor               |
   |------------|---------------------|
   | Folder     | [caminho]           |
   | Tags       | [tag1], [tag2]      |
   | Priority   | [valor]             |
   | Strategy   | [valor]             |
   | Test type  | [valor]             |
   | Test layer | E2E                 |
   | Issues     | [issue_key]         |
   | Origem     | [CA/Impacto/Risco]  |

   ---
   **CT02 — Validar que [descrição completa]**

   | Campo      | Valor               |
   |------------|---------------------|
   | ...        | ...                 |

   ...

🧭 SESSION (Exploratório) — Y cenários

🏷️ METADADOS DA SESSION

| Campo      | Valor                        |
|------------|------------------------------|
| Priority   | [valor] — [justificativa]    |
| Strategy   | [valor]                      |
| Test type  | [valor] — [justificativa]    |
| Test layer | E2E                          |
| Tags       | [tag1], [tag2]               |
| Folder     | [caminho]                    |
| Milestone  | [milestone ou omitir]       |

🎯 MISSION (rascunho)
[parágrafo de 3 a 5 linhas]

   Cenários englobam casos de teste. Formato obrigatório:

   **Cenário 1 — [interpretação do título da issue]**

   Pré-requisitos:
   - [pré-requisito comum a todos os CTs]
   - [pré-requisito comum a todos os CTs]

   **[Subgrupo opcional — ex: Fluxo principal]**
   - CT01 — [descrição do comportamento]
   - CT02 — [descrição do comportamento]

   **[Subgrupo opcional — ex: Erros]**
   - CT03 — [descrição do comportamento]
   - CT04 — [descrição do comportamento]
     - *Pré-requisito adicional: [condição específica deste CT]*

   Regras:
   - Pré-requisitos comuns ficam na seção "Pré-requisitos" do cenário
   - Pré-requisito adicional de um CT específico fica em itálico logo abaixo do CT
   - Subgrupos são opcionais — usar apenas quando houver 3+ CTs num mesmo tema
   - Cada cenário deve ter ao menos um CT — nunca comentar comportamento sem CT
   - CTs são autoexplicativos sem depender do título do cenário

📊 MATRIZ CA → CT
CA01 → CT01, CT02
CA02 → CT03
...
```

---

## PASSO 5 — Gerar os CTs no chat

Gerar todos os CTs no chat. **Nenhum arquivo.**

Cada CT deve conter o campo `Origem`:
- `Critério de Aceite (CA##)`
- `Impacto ([área])`
- `Risco ([categoria] - [Alto/Médio/Baixo])`
- `Regressão sugerida`
- `Lacuna identificada`

CTs com origem em lacuna secundária recebem marcação `⚠️ não confirmado`.

**Granularidade por modo:**

Session — CTs consolidados. Cada CT cobre um fluxo funcional completo.

❌ Fragmentado:
- CT01: Validar que ao clicar em "Confirmar" o status muda
- CT02: Validar idempotência se já estiver Confirmado

✅ Consolidado:
- CT01: Validar que ao clicar em "Confirmar consulta" o agendamento é
  atualizado para "Confirmado", com idempotência se já estiver Confirmado
  e sem sobrescrever estado terminal (Cancelado)

Test Case — CTs granulares. Um test case por comportamento verificável,
executável independentemente.

Estrutura de cada Test Case:

```
Nome:            Validar que [descrição completa do comportamento]
Origem:          [origem do cenário]
Priority:        [Critical|High|Normal|Low — pode variar por CT]
Strategy:        [Manual|Automated]
Test type:       [Aceitação|Regressão|Smoke — pode variar por CT]
Test layer:      E2E
Tags:            [tag1, tag2]
Folder:          [caminho no repositório Testmo]
Issues:          [[issue_key]]
Milestone:       [milestone ou omitir]
Preconditions:
  - [pré-condição 1]
  - [pré-condição 2]
Steps:           [ações numeradas do usuário — apenas ações, nunca o resultado]
Expected result: [resultado único e verificável]
```

⚠️ **Regra das preconditions:** cada pré-condição é um tópico separado na lista —
nunca texto corrido em linha única. Ex errado: `"Existir Lead com número +55... Conhecer número sem DDI."` →
Ex correto:
```
- Existir ao menos um Lead com número no formato +55XXXXXXXXXXX
- Conhecer o número correspondente sem DDI
```

⚠️ **Regra dos steps:** cada passo descreve **uma ação do usuário ou do sistema**.
O resultado esperado **nunca** é um passo — ele vai exclusivamente no campo
`Expected result`. Não terminar a lista de steps com "Verificar que..." ou
"Validar que..." — isso é resultado, não ação.

Cada CT do repositório tem seus próprios metadados. CTs de regressão recebem
`Test type: Regressão`; CTs de aceitação recebem `Test type: Aceitação`.
Não copiar cegamente os metadados globais do Passo 3 — ajustar por CT conforme o contexto.

---

## PASSO 6 — Revisor de cobertura

Revisar o conjunto de CTs gerados e apresentar o relatório no chat.
Para cada problema encontrado: CT afetado + motivo + sugestão de correção.

Severidade:
- 🔴 **Bloqueante** — impede importação ou tornaria o CT incorreto
- 🟡 **Atenção** — risco real mas não impede execução
- 🟢 **Sugestão** — melhoria de qualidade

Validar:
- Todos os CAs possuem cobertura (matriz CA→CT)
- Todos os impactos identificados possuem cobertura adequada
- Lacunas de fluxo principal, regressão, integração, permissão
- CTs duplicados ou redundantes
- CTs baseados em comportamento não documentado
- **CTs que já existem no Testmo** (só leitura; não muda a regra de ouro, porque o Testmo não é
  código): `search_cases(project_ids: [9], context: {subject: "[título da issue]",
  coverable_issues: [{title: "[título]", description: "[critérios de aceite]"}]},
  max_test_cases: 20)`. Ler cada resultado (a busca ordena por relevância, não prova
  cobertura). Caso que cobre o mesmo comportamento → 🟡 `CTxx já coberto por "[nome]" (id [id],
  pasta [pasta], issue [KEY])` — sugerir reaproveitar, reforçar o existente ou justificar o
  novo. Se o conector falhar, dizer que a checagem não foi feita.
- Análise de lacunas do Testmo (`analyze_coverage_gaps`) **só se a usuária pedir**: consome
  créditos de IA do Testmo.

Se CT crítico não documentado for irresolvível → sinalizar 🔴 e deixar a
decisão com a usuária (importar assumindo risco ou aguardar PO/Dev).

Aguardar aprovação explícita. Após aprovação, emitir o bloco de saída final.

---

## SAÍDA FINAL

Emitir o bloco abaixo após aprovação da revisão. Este é o contrato de saída
consumido pelas skills `linear-ct-exporter` e `testmo-api-exporter`.

```yaml
analysis:
  impact:
    - area: "[Frontend|Backend|API|Permissões|Integrações|Banco|IA/Agentes]"
      justificativa: "[motivo]"
  risks:
    negocio: "[Alto|Médio|Baixo] — [justificativa]"
    operacional: "[Alto|Médio|Baixo] — [justificativa]"
    regressao: "[Alto|Médio|Baixo] — [justificativa]"
    integracao: "[Alto|Médio|Baixo] — [justificativa]"
  gaps:
    - tipo: "[crítica|secundária]"
      descricao: "[descrição da lacuna]"

repository_tests:
  - nome: "Validar que [descrição completa do comportamento]"
    origem: "[CA## | Impacto ([área]) | Risco ([categoria] - [nível]) | Regressão sugerida]"
    priority: "[Critical|High|Normal|Low]"
    strategy: "[Manual|Automated]"
    test_type: "[Aceitação|Regressão|Smoke]"
    test_layer: E2E
    folder: "[caminho no repositório Testmo]"
    issues: ["[issue_key]"]
    milestone: "[milestone ou null]"
    tags: ["tag1", "tag2"]
    preconditions:
      - "[pré-condição 1]"
      - "[pré-condição 2]"
    steps:
      - "[passo 1]"
      - "[passo 2]"
    expected_result: "[resultado único e verificável]"

session_tests:
  - cenario: "[Nome do cenário]"
    preconditions: "[pré-requisitos comuns a todos os CTs do cenário]"
    cts:
      - id: CT01
        nome: "Validar que [descrição consolidada do fluxo completo]"
        origem: "[CA## | Impacto | Risco]"
        preconditions_extra: "[pré-requisito adicional específico deste CT, ou null]"

metadata:
  issue_key: "ALP-XXXX"
  summary: "[summary da issue]"
  session_name: "ALP-XXXX — [summary]"
  mission: |
    [parágrafo de 3 a 5 linhas descrevendo o que a session vai cobrir]
  priority: "[Critical|High|Normal|Low]"
  strategy: "[Manual|Automated]"
  test_type: "[Aceitação|Regressão|Smoke]"
  test_layer: E2E
  tags: ["tag1", "tag2"]
  folder: "[caminho]"
  milestone: "[milestone ou null]"
  generated_at: "[ISO 8601 — ex: 2026-06-03T10:30:00]"
  generated_by: "qa-test-architect"

documentation_review:
  update_required: "[true|false]"
  impacted_documents:
    - "[docs/arquivo.md ou null]"
  pending_updates:
    - "[descrição resumida da atualização pendente]"
  confidence: "[high|medium|low — herdado do product-doc-analyzer, ou null se não rodou]"
```

Regras do bloco `documentation_review`:
- Preencher a partir do bloco `documentation:` recebido do `product-doc-analyzer`, se presente
- Se o `product-doc-analyzer` não rodou, emitir o bloco com `update_required: null`,
  `impacted_documents: []`, `pending_updates: []`, `confidence: null`
- Nunca omitir o bloco — ele deve estar presente em todas as saídas

---

## PASSO 7 — Revisão do PR contra o plano (pós-PR, só issues de feature)

Roda **depois** que o plano foi aprovado e publicado na sub-issue `[QA]`, quando a issue tiver
PR anexado. Também pode ser chamado direto: "revisa o PR da BET-XXXX".

1. Invocar a skill `leitor-pr` com a issue_key. Ela detecta o modo:
   - **modo feature** → segue este passo;
   - **modo bug** → issue de bug não tem CT; encerrar aqui e informar que o checklist de reteste
     é gerado pela `leitor-pr` em modo bug (usada pela `qa-chrome-tester`).
2. A `leitor-pr` devolve o bloco de revisão: CTs que cobrem o código, **código sem CT**, **CT sem
   código**, **fora do escopo**, divergência front × API, regressões sugeridas a partir de quem
   usa o código alterado e sugestão de camada (API/unit vs E2E).
3. Apresentar o bloco no chat e, para cada apontamento, sugerir uma ação:
   - código sem CT → novo CT (repositório ou session, pelos critérios do Passo 2) **ou** registrar
     como risco aceito;
   - CT sem código → confirmar com Dev/PO se ficou fora da entrega (vira lacuna) ou se o CT
     estava errado;
   - fora do escopo / divergência → pergunta objetiva para PO/Dev;
   - camada → sugestão, nunca mudança automática de `Test layer`.
4. **Aplicar os ajustes direto na sub-issue `[QA]`, sem pedir aprovação** (autorizado pela
   usuária), usando `save_issue` com `patch` (edições pontuais — nunca reescrever a descrição
   inteira):
   - **A regra de ouro continua valendo:** o código nunca rebaixa o esperado de um CT. Quando o
     código diverge do requisito, o CT **mantém o esperado do requisito** e ganha a marcação
     `⚠️ Não confirmado — aguardando PO/Dev: [o que o código faz hoje]`.
   - CT que testa algo que não existe no produto e não está no requisito → remover só a parte
     afetada, com nota `_Ajuste [data]: …_`, e registrar em Lacunas.
   - Comportamentos do código sem CT → novos CTs de **session** numa seção
     `### Comportamentos identificados na revisão do PR ([data])`, continuando a numeração.
   - Novas lacunas → acrescentar em `⚠️ Lacunas Identificadas` com o prefixo
     `Secundária (revisão do PR, [data])`.
   - Depois, a `leitor-pr` publica o comentário com os resultados e as perguntas para PO e dev.
   - Testmo: conferir com `search_cases(project_ids: [9], issues: ["[KEY]"], context: {subject:
     "[título]"}, max_test_cases: 100)` se os CTs alterados já estão lá. Se estiverem, listar no
     chat `id — nome — o que mudou` e oferecer atualizar com `update_repository_cases`; só
     atualizar depois de aprovação explícita para esses ids. Nunca apagar caso.
5. Os repositórios são **somente consulta** (ver regra da `leitor-pr`). Achados vão para o chat
   ou para o Linear — nunca para o código.
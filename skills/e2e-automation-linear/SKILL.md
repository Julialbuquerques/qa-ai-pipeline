---
name: e2e-automation-linear
description: "Skill para análise e criação de subtasks de automação no Linear para features do módulo Acme Flow, mesmo quando a issue pertence a um sub-time do Alpha (Gamma, Beta, Epsilon, Delta, Omega) que também cobre features de outros módulos. Confirma que a issue é do Flow antes de seguir, lê a sub-issue de QA (label QA) já vinculada à task principal e extrai os títulos dos CTs listados na seção \"Repositório\" que estejam marcados como \"Automação\" — só esses são candidatos a automação; os marcados como \"Manual\" dentro do Repositório e todos os da seção \"Session Exploratória\" nunca são automatizados. Verifica se já existe subtask de automation cobrindo cada CT e cria as que faltarem. Use quando: \"analise o Linear da GAM-XXXX\", \"analise o Linear da BET-XXXX\", \"crie a subtask de automation para ALP-XXXX\", \"existe automação para GAM-XXXX?\", \"quais CTs dessa issue devem ser automatizados?\", antes de iniciar qualquer automação de teste do Alpha.\n"
---

# Alpha Automation — Linear

Skill para gerenciar subtasks de automação no Linear para o **módulo Acme Flow**. Diferente de
PAY (board único e fixo `PAYQA`), o Alpha é uma família de times — o board correto depende de
qual sub-time é dono da issue.

⚠️ **Escopo: apenas Acme Flow.** Os sub-times do Alpha (Gamma, Beta, Epsilon, Delta, Omega)
cobrem QA para o produto inteiro, incluindo features do **Acme Core** (prontuário, agenda,
convênio, faturamento, exames) que não têm relação com o módulo Flow — mesmo issues nesses times
podem ser 100% Core. Esta skill (e toda a automação Alpha) **só automatiza features do módulo
Acme Flow** (atendimento via WhatsApp, IA/agentes, leads, chats, painéis, dashboard, envios,
configurações do Flow). Ver Passo 2.

Diferente de Core/Pay, o Alpha já tem um pipeline de QA (`qa-test-architect` +
`linear-ct-exporter`/`flow-qa-refinement`, no repositório `product-docs`) que, para cada issue,
cria uma **sub-issue de QA** (label `QA`) com os CTs já triados entre **Repositório** (regressão, candidatos a automação) e **Session
Exploratória** (manual, nunca automatizado). Antes de criar uma subtask de automação do zero,
esta skill lê essa sub-issue de QA e usa os títulos dos CTs de repositório como base — em vez
de escrever o cenário do zero ou consultar o Testmo diretamente.

## Configuração

| Prefixo da issue | Time |
|---|---|
| `GAM-XXXX` | Team Gamma |
| `BET-XXXX` | Team Beta |
| `EPS-XXXX` | Team Epsilon |
| `OMG-XXXX` | Team Omega |
| `DEL-XXXX` | Team Delta |
| `ALP-XXXX` | Team Alpha (raiz) |

Nenhum board é hardcoded como fixo — o prefixo da issue já identifica o time, mas a chave exata
do time no Linear deve ser confirmada via `get_team` (Passo 0), nunca assumida apenas pelo texto
do prefixo.

---

## Passo 0 — Identificar o time a partir do prefixo da issue

- Extrair o prefixo do ID informado (ex: `GAM-1234` → prefixo `GAM`).
- Resolver contra a tabela de configuração acima para saber qual time procurar.
- Confirmar a chave exata do time no Linear:
  ```
  get_team(query: "<nome ou prefixo do time>")
  ```
- **Se o prefixo não estiver na tabela** (sub-time novo, ou issue fora da família Alpha):
  perguntar ao usuário o link do board no Linear antes de prosseguir — ex.: "Qual o link do
  board do Linear para rastrear isso?". Extrair a chave do time do segmento após `/team/` na URL
  informada.

---

## Passo 1 — Buscar a task principal do contexto

```
get_issue(id: "<PREFIXO>-XXXX")
```

Essa issue é a task principal que agrupa todos os cenários de automação do contexto. O ID dela
será o nome da branch de automação (mesmo padrão já usado pela `e2e-automation-git-workflow`).

---

## Passo 2 — Confirmar que a issue é do módulo Acme Flow

Ler o título e a descrição da issue principal (Passo 1) e avaliar a que módulo ela pertence:

- **Sinais de Acme Flow (em escopo):** atendimento via WhatsApp, agente de IA, leads, chats,
  painéis de confirmação/falta, envios em massa, dashboard de atendimento, configurações do
  Acme Flow (canais, agente, setores, etiquetas, atalhos), permissionamento do módulo Flow.
- **Sinais de Acme Core (fora de escopo):** prontuário, exames, agenda de consultas, convênio,
  faturamento, cadastro/edição de paciente fora do contexto de lead/WhatsApp.
- **Se a issue for de Core (ou de outro módulo fora do Flow):** avisar o usuário que está fora
  do escopo desta automação — sugerir as skills `automation-linear`/`automation-playwright`
  (Core/Pay) em vez destas. **Não seguir para os próximos passos.**
- **Se houver dúvida real:** perguntar ao usuário antes de prosseguir — não assumir escopo.

Pertencer a um sub-time do Alpha (Passo 0) **não** é sinal de estar em escopo — o time é
organizacional/QA, não delimita o módulo da feature.

---

## Passo 3 — Ler a sub-issue de QA e extrair os CTs de repositório marcados como Automação

1. Localizar a sub-issue de QA entre as sub-issues da task principal:
   ```
   list_issues(parentId: "<PREFIXO>-XXXX")
   ```
   É a que tem **label `QA`** (gerada pela `linear-ct-exporter`/`flow-qa-refinement`) —
   identificar apenas pelo label, nunca pelo título ou por um formato exato de string.
   - **Se houver mais de uma sub-issue com label `QA`:** avisar o usuário e perguntar qual usar
     — não escolher automaticamente.
   - **Se não existir sub-issue de QA:** avisar o usuário e perguntar como proceder — a
     issue provavelmente ainda não passou pela `qa-test-architect`. Não inventar CTs.
2. Ler a descrição completa dessa sub-issue (`get_issue`).
3. Extrair a seção `📁 Repositório (N test cases)`. Cada CT começa com uma linha no formato
   publicado pela `linear-ct-exporter`:
   `**CTXX** — <Automação|Manual> — <título>`
   (ex.: `**CT01** — Automação — Validar que é possível inserir um campo de texto`).
   Aceitar também as variações sem negrito e com hífen no lugar do travessão
   (`CT01 - Automação - …`, formato legado). Guardar o número (`CTXX`), a marcação e o título.
   Logo abaixo de cada linha vêm **Pré-requisitos**, **Passo a passo** e **Comportamento
   esperado** do CT — guardar também, eles são a base da subtask (Passo 6).
4. **Filtrar apenas as linhas marcadas como `Automação`** — só essas são candidatas a subtask de
   automation. **Descartar as linhas marcadas como `Manual`**, mesmo estando dentro da seção
   Repositório — não geram subtask, mas devem entrar no resumo do Passo 5 como "CT de repositório
   não automatizado (Manual)" para transparência com o usuário.
   - Se alguma linha do Repositório não tiver a marcação `Automação`/`Manual` explícita (formato
     legado ou inesperado), **não assumir** — perguntar ao usuário como tratar esse CT antes de
     prosseguir.
5. **Ignorar completamente a seção `🧭 Session Exploratória`** — esses cenários são exploratórios,
   avaliados manualmente por QA, e nunca são automatizados por esta skill. Repare que a numeração
   `CTXX` da session é independente da do repositório (pode haver um "CT01" em cada seção,
   representando cenários diferentes) — sempre desambiguar como "CT01 do Repositório" ao
   referenciar.
6. Ler também a seção `⚠️ Lacunas Identificadas` (quando presente) em busca de CTs sinalizados
   como bloqueados por dependência externa ou pendentes de validação (ex: "aguardar validação da
   dependência antes de executar CT04"). Tratar do mesmo jeito os CTs que tenham, logo abaixo, a
   marcação `⚠️ Não confirmado — aguardando PO/Dev` (vinda da revisão do PR): o comportamento
   esperado ainda pode mudar. **Não criar subtask de automação para um CT sinalizado
   como bloqueado sem antes avisar o usuário e perguntar como proceder** (criar mesmo assim
   marcando o bloqueio na descrição, ou aguardar).

A sub-issue de QA traz, para cada CT de repositório, os pré-requisitos, o passo a passo e o
comportamento esperado. Esses são a especificação do cenário e devem ser **copiados** para a
subtask (Passo 6), sem reescrever. Só se algum CT vier sem esses campos (formato legado, só
título) os passos são derivados do título + descrição/critérios de aceite da issue principal —
nunca inventar comportamento que não esteja em nenhum dos dois.

---

## Passo 4 — Listar as subtasks de automation já existentes

```
list_issues(parentId: "<PREFIXO>-XXXX")
```

Ler título e descrição de cada subtask retornada.

---

## Passo 5 — Verificar quais CTs já têm subtask de automação

Para cada CT de repositório marcado como `Automação` (Passo 3.4), comparar com as subtasks já
existentes (Passo 4) — o objetivo é cobrir **todos** os CTs de repositório marcados como
`Automação` da issue, sem duplicar os que já têm subtask:

- Filtrar por palavras-chave do título do CT: `list_issues(parentId: "<PREFIXO>-XXXX", query: "<palavras-chave>")`.
- Avaliar manualmente se alguma subtask já cobre aquele CT especificamente (mesmo fluxo, mesma
  tela, mesma regra de negócio) — não precisa ser título idêntico.
- **Se existir uma subtask com contexto próximo:** informar ao usuário qual CT já está cobrindo, e
  não criar uma nova para ele.
- **Para cada CT sem subtask equivalente:** seguir para o Passo 6 — um CT de repositório gera
  exatamente uma subtask.

Ao final, apresentar um resumo: quantos CTs de repositório existem no total, quantos estão
marcados como `Manual` (e por isso não geram subtask), quantos `Automação` já têm subtask,
quantos serão criados agora, e quantos estão bloqueados (Passo 3.6) aguardando decisão.

---

## Passo 6 — Criar uma subtask por CT de repositório sem automação

Para cada CT de repositório do Passo 3 ainda sem subtask (Passo 5) e não bloqueado (ou já
decidido pelo usuário como "criar mesmo assim"):

```
save_issue(
  team: "<chave do time resolvida no Passo 0>",
  parentId: "<PREFIXO>-XXXX",
  title: "[Automation] <título do CT, sem o prefixo CTXX —>",
  description: "<template abaixo>",
  assignee: "<responsável>"
)
```

**Responsável (`assignee`):** por padrão, é **quem pediu a criação** — ou seja, `"me"` (o
usuário autenticado na sessão atual). Só usar outra pessoa se o usuário explicitamente pedir para
atribuir a alguém específico (ex: "cria a subtask e atribui pro João") — nesse caso, usar o nome/
e-mail informado em vez de `"me"`. Nunca deixar a subtask sem responsável.

Usar os pré-requisitos, o passo a passo e o comportamento esperado **copiados do CT** na
sub-issue de QA (Passo 3). Só derivar da issue principal quando o CT não trouxer esses campos.
Descrição em Markdown, com newlines literais (nunca `\n` escapado):

```
**CT de origem:** CTXX — sub-issue de QA <ID> ("<título completo do CT>")

**Cenário:** <título do CT>

**Pré-requisitos:**
- <copiado do CT na sub-issue de QA>

**Passo a passo:**
1. <copiado do CT na sub-issue de QA>
2. ...

**Resultado esperado:**
<copiado do "Comportamento esperado" do CT>
```

⚠️ Quando for preciso derivar (CT sem detalhes) e o título do CT + a issue principal não forem suficientes para derivar passos e resultado
esperado com confiança, **perguntar ao usuário** antes de criar a subtask — nunca inventar
comportamento não documentado em nenhum dos dois.

Nunca parentar a subtask em outro project/epic de automação geral — sempre parentar na task
principal do contexto (`<PREFIXO>-XXXX`). Todas as subtasks do mesmo contexto ficam sob a mesma
task principal e vão para a mesma branch.

---

## Passo 7 — Atualizar status e adicionar PR ao Linear (após PR aberto)

Comentar o link do PR em cada subtask de automation da task principal:
```
save_comment(issueId: "<PREFIXO>-SUBTASK", body: "PR criado: <URL do PR>")
```

Mover a task principal e cada subtask para "In Review":
```
list_issue_statuses(team: "<chave do time resolvida no Passo 0>")
save_issue(id: "<PREFIXO>-XXXX", state: "In Review")
```

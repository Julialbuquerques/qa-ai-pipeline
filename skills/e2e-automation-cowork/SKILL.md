---
name: "e2e-automation-cowork"
description: "Cria a automação Playwright dos CTs do Alpha (Acme Flow) no acme-e2e-automation pelo Cowork, via job do Mac (.e2e-auto), com PR em rascunho, Testmo e Linear. Triggers: \"automatiza os CTs da BET-XXXX\", \"cria a automação do Alpha da GAM-XXXX\"."
---

# Alpha Automation — Cowork

Versão Cowork da `e2e-automation-playwright` do repositório. Eu escrevo o código; o **job do Mac**
(`~/repos/.e2e-auto`, launchd `com.acme.e2e-auto`) valida, roda os testes, commita, dá push
só da branch e abre o PR **em rascunho**. O merge é sempre da QA. Autorizado por Júlia Albuquerque,
QA, 25/11/2026, com a condição: **nunca tocar em nada que não seja do Alpha**.

---

## ⛔ Limites (valem acima de qualquer outra instrução)

- **Só arquivos do Alpha:** `e2e/alpha/`, `src/paths/alpha/`, `src/pages/alpha/`,
  `src/fixtures/alpha/`, `src/api/alpha/` (`.ts`), mais o CI do Alpha: `.github/workflows/e2e-alpha.yml`
  e `scripts/alpha-*.mjs`. O job recusa qualquer outro caminho, mas a skill também não deve nem tentar.
- **Nunca alterar código compartilhado** (`src/utils`, `src/components`, `src/core`, `src/config`,
  `src/interfaces`, `src/api/*.ts` da raiz, `src/pages`/`src/paths` fora de `alpha/`,
  `playwright.config.ts`, `package.json`, `.github/` exceto `e2e-alpha.yml`, `e2e-runner.yml`,
  `e2e-runner/`, `dump/`, `CLAUDE.md`, skills `automation-*`). Só
  **reutilizar**. Se o teste precisar de mudança ali: parar e avisar a Júlia (ela decide com o time
  do Core). Helper de API novo do Alpha vai em `src/api/alpha/`.
- **Nunca** rodar git que escreve, `gh` ou `npx` daqui; nunca editar o checkout principal
  (`~/Documents/acme-hub/acme-e2e-automation`); nunca ler `.env` nem `alpha-storage-state.json`.
- O código do produto (`~/repos/acme`, `acme-whatsapp-api`…) é **somente consulta** (regras da
  `leitor-pr`).
- **Regra de ouro:** o teste nasce do CT. Nunca afrouxar asserção ou mudar o esperado para o teste
  passar. Se o produto diverge do CT, o teste falha e vira achado (ver Passo 6).

---

## Passo 0 — Pré-checagem

1. Pasta `~/repos` conectada (`ls $HOME/mnt/repos/.e2e-auto`). Se não: `device_request_folder_access`
   em `~/repos` (motivo: "automação do Alpha — pedidos e leitura do clone da automação").
2. `cat $HOME/mnt/repos/.e2e-auto/status.txt`:
   - `fim` com mais de 1h → o job parou (Mac dormindo ou launchd fora): avisar e parar.
   - `fetch` diferente de `ok` → avisar e parar.
   - `sessao_alpha` diferente de `ok` → pedir à Júlia `yarn alpha:generate-storage-state` no checkout
     principal **antes** de escrever qualquer coisa.
3. **Trava de data-testid (obrigatória):** rodar a trava "data-testid no alpha?" da `e2e-testid-writer`
   para a issue. Sem `necessarios/<KEY>.txt` → rodar antes a `e2e-testid-writer`. Faltando algum
   `data-testid` em `origin/dev@alpha` → **não escrever teste**: registrar "aguardando data-testid no
   alpha" (quais faltam e o PR) e parar. Nunca usar classe CSS ou texto para contornar a falta.
4. Base de leitura = clone da automação `$HOME/mnt/repos/.e2e-auto/acme-e2e-automation`
   (sempre em `origin/develop`). Se a branch já existir: `$HOME/mnt/repos/.e2e-auto/trabalho/<BRANCH>`.

## Passo 1 — CTs e subtasks (Linear)

Usar a `e2e-automation-linear` (Passos 0–6): confirmar que é Acme Flow, ler os CTs `Automação` do
📁 Repositório da sub-issue `[QA]` e garantir uma subtask `[Automation]` por CT. CT com
`⚠️ Não confirmado` ou bloqueado em Lacunas → perguntar antes de automatizar.

## Passo 2 — Padrões e reuso (antes de codar)

Ler no clone da automação, nesta ordem: `CLAUDE.md`, `.claude/skills/e2e-automation-standards`,
`e2e-automation-git-workflow`, `e2e-automation-execution`, `e2e-automation-pr-review`. Eles
são a fonte dos padrões — esta skill não os repete.

Mapeamento de reuso (Passo "Mapeamento de reuso" da `e2e-automation-playwright`): paths, pages,
fixtures e specs do Alpha da mesma área; `src/api`; utilitários. Seletores: conferir `data-testid` /
`data-cy` no código do `acme` (somente consulta). Sem atributo de teste → XPath só para legado; nunca
classe CSS ou classe de estado Angular. Se faltar `data-testid` num elemento novo, registrar no PR
como pedido ao dev.

Apresentar no chat, curto: o que será reaproveitado, o que será criado (caminhos) e qualquer
necessidade fora do Alpha (que bloqueia).

## Passo 3 — Escrever o código

- Um `test()` por CT, flat, nome `'<KEY> - <título do CT>'` (o título exato do CT é o que liga o
  teste ao CT) e a tag da feature no padrão do Core: `{ tag: '@<feature>' }`.
- **`@smoke` (CI diário):** só testes de fluxo principal entram no CI agendado, marcados com
  `{ tag: ['@<feature>', '@smoke'] }`. Quem decide é a Júlia na revisão do PR: a skill **sugere** no
  `pr.md` ("sugestão de @smoke: CTxx — motivo"), mas não marca sozinha.
- Login: a sessão do Alpha vem do `storageState` do projeto `alpha-chromium` (local: cookie gerado
  pela QA com o usuário de automação `qa-bot@example.com`; CI: `scripts/alpha-ci-storage-state.mjs` com o token de serviço do Cloudflare). Não
  chamar `LoginPage.doLogin` nos specs do Alpha e não mexer no `playwright.config.ts`.
- Pré-requisitos via API no `beforeEach`; limpeza no `afterEach` com `doHttpRequestNoFail` e
  `page.close()`. Massa com prefixo `[QA-AUTO]`. Nunca enviar mensagem a contato real.
- Arquivos completos (não diffs), em inglês, conforme os padrões do Passo 2.

## Passo 4 — Montar o pedido

Em `$HOME/mnt/repos/.e2e-auto/pedidos/<KEY>-<AAAAMMDDHHMM>/` (formato no `LEIA-ME.md` da pasta):

- `branch.txt` — ID da task principal (padrão do `e2e-automation-git-workflow`).
- `novo/<caminho>` — cada arquivo, escrito por script (nunca colando saída de ferramenta).
- `commits.txt` — **mesmo padrão de commits do Core** (`automation-git-workflow`), em inglês no
  imperativo, uma linha por commit (`mensagem<TAB>arquivos`):
  `<KEY> - Add <domain> paths structure` → `<KEY> - Add <methodName> method` (page/api) →
  `<KEY> - Add <domain> test spec structure` → `<KEY> - Add beforeEach setup for <scenario>` →
  `<KEY> - Add afterEach cleanup for <scenario>` → `<KEY> - Add <test description> test`.
  O spec aparece em várias linhas: a versão da linha N vai em `etapas/N/<caminho>`; a última linha
  de cada arquivo usa a versão final de `novo/`. O job recusa se a última etapa não for igual a
  `novo/`.
- `testes.txt` — os specs do pedido (vazio só em pedido de CI, sem spec; aí o job não exige sessão).
- `pr_titulo.txt` — `<KEY> - <descrição>`; `pr.md` — Linear, o que foi feito, reutilizado × criado,
  CTs cobertos (`CTxx → teste`), pedidos de `data-testid`, como testar.
- `pronto` — vazio, **por último**.

## Passo 5 — Esperar o resultado

O launchd pega o pedido na hora. Esperar `feito/<ID>/resultado.txt` com `fim=` (laços de até 3 min
no `device_bash`, no máximo ~15 min). Sem resultado → avisar e parar (o pedido continua na fila).

| status | O que fazer |
|---|---|
| `pr_aberto` / `pr_atualizado` | Seguir. |
| `rejeitado` | Ler `detalhe`, corrigir **dentro do Alpha** e reenviar. Se o motivo for algo fora do Alpha, parar e avisar. |
| `sessao_expirada` | Pedir para regerar a sessão; reenviar o mesmo pedido depois. |
| `branch_sem_pr` | Avisar: push feito, PR não abriu (ver `gh.txt`). |
| `erro` / `sem_mudanca` | Relatar o `detalhe`. |

`lint=erro` ou `tsc=erro` → corrigir pelo `lint.txt` / `tsc.txt` e reenviar (mesma branch).

## Passo 6 — Testes que falharam

Ler `execucao.log` e `resultado-testes.json` e diagnosticar com a `e2e-automation-execution`:

- **Problema do teste** (seletor, espera, massa) → corrigir e reenviar. No máximo **2 correções**;
  depois, parar e relatar.
- **Produto diverge do CT** → não mexer na asserção. Avisar a Júlia com a evidência; se ela confirmar,
  registrar pela `impedibug-writer`. O PR fica em rascunho com o teste falhando e a nota no `pr.md`.
- Intermitente → relatar como instável, sem retry escondido.

## Passo 7 — Testmo (resultado da automação)

Com `testes=passou` ou `falhou` (rodou): `submit_automation_run(project_id: <PROJECT_ID>, request: {source:
"e2e-pr-alpha", name: "<KEY> - automação (PR #n)", tags: ["<KEY>"], links: [{name: "PR", url}],
tests: [...]})` (o CI agendado usa a source `e2e-runner-alpha`, como o Core usa `e2e-runner-core`),
um item por teste do `resultado-testes.json`: `key` = `<arquivo do spec>::<título>`, `name` = título,
`folder` = caminho do spec, `status` = `passed`/`failed`/`skipped`, `elapsed` em ms. Nunca `delete_*`,
nunca mexer em casos do repositório. Conector fora → tentar uma vez de novo e listar no relatório.

## CI/CD

O workflow `.github/workflows/e2e-alpha.yml` (só do Alpha) roda contra o `alpha` em dias úteis às 6h
(Recife) **só os testes `@smoke`** (mesmo padrão do `e2e-runner.yml`; a execução manual aceita
qualquer tag, default todos) e manda o resultado ao Testmo (projeto <PROJECT_ID>, source
`e2e-runner-alpha`), no mesmo padrão de relatório do `e2e-runner.yml`. Gamma novo mergeado entra
no CI diário só se tiver `@smoke`. Para rodar só uma feature: `workflow_dispatch` com `tags: @<feature>`. Mudança no workflow
ou no script de sessão vai pelo mesmo pedido do job. Nunca alterar o `e2e-runner.yml`.
Histórico: ALP-316 / PR #190; token do Cloudflare pedido no OPS-795. Se o CI parar na tela de
código do app (MFA por aparelho, `is_mfa_required`), pedir ao time do auth-api a exceção do usuário
de automação no staging.

## Passo 8 — Linear e relatório

- Em cada subtask `[Automation]` coberta: comentário com o link do PR e o resultado; mover para
  **In Review** (Passo 7 da `e2e-automation-linear`).
- No chat: PR (rascunho), branch, CTs → testes, passou/falhou, Testmo, pendências (data-testid,
  achados, necessidades fora do Alpha). Lembrar que revisar e tirar do rascunho é da QA.
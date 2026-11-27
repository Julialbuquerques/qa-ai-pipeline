---
name: "qa-issue-report"
description: "Gera e envia o relatório de QA de issues do Team Alpha e sub-times em Ready to Deploy (Testmo + Linear + Slack do time). Roda pela tarefa agendada de hora em hora, logo depois que a qa-chrome-tester passa uma issue para deploy, ou quando pedirem \"gera o report de QA\"."
---

# QA Issue Report — Acme

Gera o relatório de QA para issues do Linear que entraram em **Ready to Deploy**
e foram **validadas pelo time de QA**, posta comentário na sub-issue de QA no Linear
e envia para o canal Slack do time.

Roda de três formas (fonte: Júlia Albuquerque, QA, 25/11/2026):

| Modo | Quando | Quais issues |
|---|---|---|
| **Agendado** | Tarefa "Qa deploy reporter", de hora em hora (8h–20h, America/Recife) | Busca as issues em Ready to Deploy (Passo 2). Pega as que a QA finalizou à mão. |
| **Na finalização** | Logo depois que a `qa-chrome-tester` passa a `[QA]` para Ready to Deploy e coloca o Testmo em Done (sem fechar) | Só a issue que acabou de ser finalizada. Quem finalizou sabe que terminou, então o report sai na hora, sem esperar a próxima hora cheia. |
| **Pedido no chat** | A usuária pede "gera o report de QA" (de uma issue ou geral) | A issue citada; sem issue citada, igual ao Agendado. |

Em qualquer modo: **não pedir confirmação**, executar todos os passos. O claim do Passo 4 é o
que impede report duplicado entre os modos: a issue reportada na finalização fica em
`processed` e a próxima execução agendada a pula.

---

## Configuração

- **Linear workspace**: `linear.app/acme-team` (MCP Linear conectado)
- **Pasta `product-docs`**: fica no computador da usuária
  (`~/Documents/acme-hub/product-docs`). Na tarefa agendada ela já vem conectada.
  **Todos os comandos desta skill rodam no shell do computador (`device_bash`)**, nunca
  na nuvem. Como cada chamada é um shell novo, todo comando começa localizando a pasta:
  ```bash
  BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
  ```
  Se `BASE` vier vazio: no chat, pedir acesso a `~/Documents/acme-hub/product-docs`;
  na tarefa agendada, seguir a regra de falha do Passo 1.
- Arquivos (relativos a `$BASE`):
  - State file (deduplicação): `private/qa-deploy-reporter-state.json`
- **Testmo**: só pelo conector do Testmo (`mcp__Testmo__*`), projeto **<PROJECT_ID>** (Alpha). Esta skill
  só **lê** o Testmo: nunca cria, edita, fecha ou apaga nada lá. Não existe mais token nem
  script do Testmo (aposentados em 25/11/2026) — nunca chamar a API direto.

---

## Times cobertos → Canais Slack

Este fluxo cobre **apenas** os times abaixo. Nunca buscar issues fora desta lista (o
workspace tem outros times — Marketing, Acme Pay, Product Design etc. — que não fazem
parte deste relatório).

| Prefixo | Time (nome exato no Linear) | Canal Slack     | Channel ID  |
|---------|-----------------------------|-----------------|-------------|
| ALP     | Team Alpha                  | #time-alpha     | <SLACK_CHANNEL_ID> |
| GAM    | Team Gamma                   | #time-gamma      | <SLACK_CHANNEL_ID> |
| EPS     | Team Epsilon              | #time-epsilon | <SLACK_CHANNEL_ID> |
| OMG     | Team Omega                 | #time-omega    | <SLACK_CHANNEL_ID> |
| DEL     | Team Delta                 | #time-delta    | <SLACK_CHANNEL_ID> |
| BET    | Team Beta                  | #time-beta     | <SLACK_CHANNEL_ID> |

Canais conferidos no Slack em 27/10/2026. O antigo Team 404 não existe mais no Linear;
issues `DEL-` antigas não têm canal — omitir o Slack e registrar no log. Se o time não
estiver na tabela, omitir o Slack e registrar no log.

---

## PASSO 1 — Conferir a pasta e o conector do Testmo

1. Conferir a pasta:
   ```bash
   BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
   test -n "$BASE" && test -d "$BASE/private" && echo OK
   ```
2. Conector do Testmo: carregar em **uma** ToolSearch
   `select:mcp__Testmo__get_current_user,mcp__Testmo__get_runs,mcp__Testmo__get_sessions` e
   chamar `get_current_user` (deve voltar "QAs Alpha"). Tentar de novo uma vez se falhar.

Se a pasta não for encontrada ou o conector não existir/não responder:
- **Encerrar a execução** sem processar nenhuma issue (nada foi reivindicado ainda). A próxima
  execução tenta de novo; nenhum report se perde.
- Avisar a Júlia **no máximo uma vez por dia** (a tarefa roda de hora em hora). Com a pasta
  acessível, conferir e marcar o aviso no state file:
  ```bash
  BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
  python3 -c "
  import json, sys, fcntl, datetime
  path = sys.argv[1] + '/private/qa-deploy-reporter-state.json'
  hoje = datetime.date.today().isoformat()
  with open(path, 'a+') as f:
      fcntl.flock(f, fcntl.LOCK_EX)
      f.seek(0); raw = f.read().strip()
      try: state = json.loads(raw) if raw else {'processed': []}
      except Exception: state = {'processed': []}
      av = state.setdefault('avisos', {})
      if av.get('testmo_fora') == hoje: print('JA_AVISADO')
      else:
          av['testmo_fora'] = hoje
          f.seek(0); f.truncate(); json.dump(state, f, indent=2); print('AVISAR')
      fcntl.flock(f, fcntl.LOCK_UN)
  " "$BASE"
  ```
  `AVISAR` (ou pasta inacessível) → DM **apenas para Júlia Albuquerque** (user_id `<SLACK_USER_ID>`):
  ```
  ⚠️ *QA Deploy Reporter — Testmo ou pasta indisponível*
  [Conector do Testmo não disponível nesta tarefa | Pasta product-docs não encontrada]. Os reports ficam esperando e saem sozinhos assim que voltar.
  ```
  `JA_AVISADO` → só encerrar.

---

## PASSO 2 — Buscar issues elegíveis em Ready to Deploy

**Modo Na finalização ou issue citada no chat:** não fazer a busca. A candidata é só a issue
principal informada. Conferir com `get_issue` que ela é de um time da tabela, é raiz e não tem
label "QA-not-needed". Ela pode já estar Released (deploy feito antes do fim da validação):
isso não impede o report. Seguir direto para o Passo 4 (pular a limpeza do Passo 3).

**Modo Agendado:** `list_issues` filtra um time por chamada. Rodar **uma chamada por time** da tabela:

```
list_issues(team: "<nome do time>", state: "Ready to Deploy", limit: 50)
```

Em cada resultado:
- Apenas issues de nível raiz (sem `parentId`)
- Excluir issues com label "QA-not-needed"

Unir os resultados numa lista única de `identifier`. Nunca buscar sem o parâmetro `team`.

---

## PASSO 3 — Limpar o state file (remover issues Released)

O state file tem o formato:
```json
{
  "processed": ["ALP-1234", "GAM-5678"],
  "sem_testmo": { "BET-900": { "first_seen": "2026-10-27T15:05:00Z", "alerted": false } }
}
```
- `processed`: issues já reportadas (ou em processamento) — nunca reportar de novo.
- `sem_testmo`: issues que estavam em Ready to Deploy sem session/run no Testmo. Ficam fora
  de `processed` para serem olhadas de novo na próxima execução (ver Passo 5a).

Ler (sem trava — só para decidir o que checar):
```bash
BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
cat "$BASE/private/qa-deploy-reporter-state.json" 2>/dev/null || echo '{"processed":[]}'
```

Conferir no Linear (`get_issue`) quais chaves de `processed` estão em "Released" e
limpar **com trava exclusiva**: tirar as Released de `processed` e tirar de `sem_testmo` toda
chave que não está mais na lista de candidatas do Passo 2 (saiu de Ready to Deploy).
Passar as duas listas separadas por vírgula (vazia = `""`):
```bash
BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
python3 -c "
import json, sys, fcntl
path = sys.argv[1] + '/private/qa-deploy-reporter-state.json'
released = set(filter(None, sys.argv[2].split(',')))
candidatas = set(filter(None, sys.argv[3].split(',')))
with open(path, 'a+') as f:
    fcntl.flock(f, fcntl.LOCK_EX)
    f.seek(0); raw = f.read().strip()
    try: state = json.loads(raw) if raw else {'processed': []}
    except Exception: state = {'processed': []}
    state['processed'] = [k for k in state.get('processed', []) if k not in released]
    state['sem_testmo'] = {k: v for k, v in state.get('sem_testmo', {}).items() if k in candidatas}
    f.seek(0); f.truncate(); json.dump(state, f, indent=2)
    fcntl.flock(f, fcntl.LOCK_UN)
" "$BASE" "<RELEASED_SEPARADAS_POR_VIRGULA>" "<CANDIDATAS_DO_PASSO_2_SEPARADAS_POR_VIRGULA>"
```

---

## PASSO 4 — Reivindicar (claim) cada issue ⚠️ CRÍTICO

Pode haver execuções simultâneas (a tarefa de hora em hora + um pedido no chat). Para
nunca gerar relatório duplicado, cada issue candidata é reivindicada no state file, com
trava exclusiva, **antes** de qualquer chamada a Testmo, Linear ou Slack. Uma de cada
vez, nunca em paralelo:

```bash
BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
python3 -c "
import json, sys, fcntl
path = sys.argv[1] + '/private/qa-deploy-reporter-state.json'
identifier = sys.argv[2]
with open(path, 'a+') as f:
    fcntl.flock(f, fcntl.LOCK_EX)
    f.seek(0); raw = f.read().strip()
    try: state = json.loads(raw) if raw else {'processed': []}
    except Exception: state = {'processed': []}
    processed = state.setdefault('processed', [])
    if identifier in processed:
        print('ALREADY_CLAIMED')
    else:
        processed.append(identifier)
        f.seek(0); f.truncate(); json.dump(state, f, indent=2)
        print('CLAIMED')
    fcntl.flock(f, fcntl.LOCK_UN)
" "$BASE" "<IDENTIFIER>"
```

- `ALREADY_CLAIMED` → pular a issue, sem nenhuma chamada a Testmo, Linear ou Slack.
- `CLAIMED` → a issue é desta execução. Seguir só com as `CLAIMED`.

Se nenhuma for `CLAIMED`, encerrar silenciosamente. Não existe passo final de gravação
no state: o claim já marca a issue como processada, mesmo que algo falhe depois. A única
exceção é a issue sem Testmo, que devolve o claim (Passo 5a).

---

## PASSO 5 — Para cada issue CLAIMED, coletar dados

### 5a. Dados do Testmo (executar PRIMEIRO)

**Pelo conector do Testmo, só leitura, projeto <PROJECT_ID>:**

1. `get_runs(project_id: <PROJECT_ID>, name: "<KEY>", expands: "issues", per_page: 100)` e
   `get_sessions(project_id: <PROJECT_ID>, name: "<KEY>", expands: "issues", per_page: 100)`. Paginar
   enquanto `next_page` não for `null`.
2. Ficar só com run/session cujo nome começa com `<KEY> -` **ou** cujo issue ligado (em
   `expands.issues`, pelo id em `issues`) tem `display_id` **exatamente** `<KEY>` — a busca
   por nome também traz `BET-616` quando a chave é `BET-61`.
3. Somar os contadores de **todas** as runs e sessions que sobraram. Os campos `statusN_count`
   seguem o `system_name` do status, não o id:

| Campo | Status no Testmo | Conta como |
|---|---|---|
| `status6_count` | Passed (id 7) | `passed` |
| `failure_count` (= `status1_count` + `status2_count`) | Exception (id 2) + Failed (id 3) | `failed` |
| `status5_count` | Skipped (id 6) | `skipped` |
| `status4_count` | Blocked (id 5) | `blocked` |
| `status3_count`, `untested_count` | Testing / Untested | não entram |

`total_count` = casos escritos = `passed + skipped + blocked` (excluindo failed).
`sources` = lista das runs/sessions usadas (tipo, id, nome) — só para o log.

(Regras de contagem corrigidas em 25/11/2026 em relação ao script antigo: Blocked separado de
Skipped; Exception só como falha; Testing fora de Escritos; chave da issue exata.)

⚠️ Se não sobrar nenhuma run nem session para a issue: parar esta issue —
nenhuma chamada ao Linear nem ao Slack. **Devolver o claim** (para ela ser olhada de novo
na próxima execução) e registrar em `sem_testmo`, com trava exclusiva:

```bash
BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
python3 -c "
import json, sys, fcntl
from datetime import datetime, timezone
path = sys.argv[1] + '/private/qa-deploy-reporter-state.json'
key = sys.argv[2]
now = datetime.now(timezone.utc)
with open(path, 'a+') as f:
    fcntl.flock(f, fcntl.LOCK_EX)
    f.seek(0); raw = f.read().strip()
    try: state = json.loads(raw) if raw else {'processed': []}
    except Exception: state = {'processed': []}
    state['processed'] = [k for k in state.get('processed', []) if k != key]
    st = state.setdefault('sem_testmo', {})
    e = st.setdefault(key, {'first_seen': now.strftime('%Y-%m-%dT%H:%M:%SZ'), 'alerted': False})
    horas = (now - datetime.strptime(e['first_seen'], '%Y-%m-%dT%H:%M:%SZ').replace(tzinfo=timezone.utc)).total_seconds() / 3600
    avisar = horas >= 24 and not e['alerted']
    if avisar: e['alerted'] = True
    f.seek(0); f.truncate(); json.dump(state, f, indent=2)
    fcntl.flock(f, fcntl.LOCK_UN)
print('AVISAR' if avisar else 'AGUARDAR', round(horas, 1))
" "$BASE" "<IDENTIFIER>"
```

- `AGUARDAR` → seguir para a próxima issue, em silêncio.
- `AVISAR` → mandar **uma** DM para a Júlia (user_id `<SLACK_USER_ID>`) e seguir:
  ```
  ⏳ *QA Deploy Reporter — issue sem Testmo*
  <https://linear.app/acme/issue/{IDENTIFIER}|{IDENTIFIER}> está em Ready to Deploy há mais de 1 dia sem session/run no Testmo. O report sai automaticamente assim que os testes forem registrados.
  ```
  O script já marca `alerted: true`, então o aviso não se repete.

Se o Testmo voltar dados para uma issue que estava em `sem_testmo`, ela segue normalmente
(o claim do Passo 4 já a colocou em `processed`). Depois do Passo 8, tirar a chave de
`sem_testmo`:
```bash
BASE=$(ls -d "$HOME/mnt/product-docs" "$HOME"/mnt/*/product-docs 2>/dev/null | head -1)
python3 -c "
import json, sys, fcntl
path = sys.argv[1] + '/private/qa-deploy-reporter-state.json'
with open(path, 'a+') as f:
    fcntl.flock(f, fcntl.LOCK_EX)
    f.seek(0); state = json.loads(f.read() or '{}')
    state.get('sem_testmo', {}).pop(sys.argv[2], None)
    f.seek(0); f.truncate(); json.dump(state, f, indent=2)
    fcntl.flock(f, fcntl.LOCK_UN)
" "$BASE" "<IDENTIFIER>"
```

### 5b. Dados do Linear (só se o Testmo retornou dados)

**Dados básicos** — `get_issue` com o identifier: `id`, `title`, `team.name`.

**Sub-issues** — `list_issues` com `parentId: <identifier>`:
- **Sub-issue de QA**: filha com label **"QA"** (título `[QA] …`). Guardar `identifier` e
  `assignee.name` → QA Validador.
- **Impedibugs**: filhas com label "Impedibug" e estado **não** "Discarded": `identifier`,
  `title`, estado, URL `https://linear.app/acme/issue/<identifier>`.
  Impedibugs "Discarded" são ignorados por completo.

**Issues relacionadas (Issues Abertas)** — `get_issue` com `includeRelations: true`. Para
cada relacionada: `identifier`, `title`, labels, URL. Tipo pela label: "Bug" → Bugs;
"Melhoria" → Melhorias; "Atividade" → Atividades; "História" → Histórias. Sempre exibir
as 4 categorias, mesmo com 0.

**To Fix Transition** — `list_comments` (`issueId`, `limit: 20`, mais recentes primeiro).
Filtrar autores Júlia Albuquerque ou outros QAs e pegar o comentário
mais recente com valor numérico de "to fix". Se não houver → `0`.

**QA Validador** — `assignee.name` da sub-issue de QA; sem sub-issue ou sem responsável →
`"Não atribuído"`.

---

## PASSO 6 — Montar o relatório

⚠️ **Links no Slack**: formato mrkdwn com `<` e `>` LITERAIS (nunca `&lt;` / `&gt;`).

```
📄 *Report da Issue*
*<{issue_url}|{IDENTIFIER} - {title}>*

👤 *QA Validador:* {qa_validador}

🔄 *To Fix Transition:* {to_fix}

✏️ *Casos de Teste*
• Escritos: {total_count}
[linha "• Passaram: N" somente se passed > 0]
[linha "• Falharam: N" somente se failed > 0]
[linha "• Skipped: N" somente se skipped > 0]
[linha "• Blocked: N" somente se blocked > 0]

🛑 *Impedibugs*
• Quantidade: {qtd_imped}
[para cada impedibug: "   ◦ <{imped_url}|{KEY} - {imped_title}>"]

🐛 *Issues Abertas*
• Bugs: {qtd_bugs}
[para cada bug: "   ◦ <{url}|{KEY} - {title}>"]
• Melhorias: {qtd_melhorias}
[para cada melhoria: "   ◦ <{url}|{KEY} - {title}>"]
• Atividades: {qtd_atividades}
[para cada atividade: "   ◦ <{url}|{KEY} - {title}>"]
• Histórias: {qtd_historias}
[para cada história: "   ◦ <{url}|{KEY} - {title}>"]

✅ *Status final*
• Testes concluídos com sucesso
• Issue apta para deploy
```

Regras:
- `issue_url` = `https://linear.app/acme/issue/<IDENTIFIER>`
- Linhas de Casos de Teste com valor 0 são omitidas.
- Impedibugs "Discarded" não aparecem na contagem nem na lista.
- As 4 categorias de Issues Abertas sempre aparecem; com 0, sem subitens.
- O bloco Status final é sempre ✅ fixo (falhas no Testmo são histórico: viraram Impedibug
  e foram corrigidas antes do Ready to Deploy).

Exemplo (referência, não enviar):
```
📄 *Report da Issue*
*<https://linear.app/acme/issue/ALP-3458|ALP-3458 - Acrescentar a configuração de HORAS no Envio do tipo Confirmação>*

👤 *QA Validador:* outro QA

🔄 *To Fix Transition:* 1

✏️ *Casos de Teste*
• Escritos: 15
• Passaram: 14
• Falharam: 1

🛑 *Impedibugs*
• Quantidade: 1
   ◦ <https://linear.app/acme/issue/ALP-3460|ALP-3460 - Horário não salva ao confirmar>

🐛 *Issues Abertas*
• Bugs: 1
   ◦ <https://linear.app/acme/issue/ALP-3462|ALP-3462 - Erro ao salvar configuração de horas>
• Melhorias: 0
• Atividades: 0
• Histórias: 0

✅ *Status final*
• Testes concluídos com sucesso
• Issue apta para deploy
```

---

## PASSO 7 — Comentar na sub-issue de QA no Linear

`save_comment` na sub-issue de QA (label "QA"). Se não houver, na issue principal.
Mesmo conteúdo do relatório, em Markdown.

---

## PASSO 8 — Enviar para o Slack

`slack_send_message` com o `channel_id` do time (tabela) e a mensagem do Passo 6.
Time sem canal → omitir o Slack, sem erro crítico.

---

## Notas operacionais

- **Não pedir confirmação.**
- **Três modos, um report por issue**: Agendado, Na finalização e Pedido no chat usam o mesmo
  claim. Quem chegar primeiro reporta; os outros recebem `ALREADY_CLAIMED` e pulam.
- **Escopo fixo**: só os times da tabela.
- **QA-not-needed**: excluídas no Passo 2.
- **Concorrência**: o claim do Passo 4 garante um report por issue. Nunca pular o Passo 4
  nem movê-lo para depois do Passo 5.
- **Sem Testmo**: pular a issue (nada no Linear ou Slack), devolver o claim e registrar em
  `sem_testmo` — ela é olhada de novo a cada execução enquanto estiver em Ready to Deploy;
  depois de 1 dia, uma única DM para a Júlia.
- **Sem sub-issue de QA**: postar na issue principal.
- **Sem canal Slack**: postar só no Linear.
- **Erros não fatais**: registrar e continuar.
- **Falha na pasta ou no conector do Testmo (Passo 1)**: encerrar sem processar nada; DM para a
  Júlia no máximo uma vez por dia.
- **Testmo só leitura**: nunca chamar ferramentas de criar, editar, fechar ou apagar do Testmo.

---

## Serviço fora do ar

Se uma chamada ao Linear, ao Slack, ao Testmo ou ao computador da usuária falhar (erro,
timeout, sem conexão):
1. Tentar de novo **uma vez**, cerca de 1 minuto depois.
2. Se falhar de novo, **não travar**: pular só o que depende daquele serviço e seguir com o resto.
3. Nunca inventar dado para cobrir a falha.
4. No fechamento, listar o que não foi feito e por quê (serviço, passo, mensagem de erro).
5. Em execução agendada (ninguém olhando), mandar também uma DM para a Júlia no Slack
   (user_id `<SLACK_USER_ID>`) com esse resumo — a não ser que o próprio Slack seja o serviço fora do ar.

Cuidado com o claim do Passo 4, para o report não se perder nem sair duplicado:
- **Falhou antes de postar qualquer coisa** (leitura do Testmo ou do Linear): devolver o
  claim — tirar a chave de `processed` com o mesmo script de trava do Passo 5a, sem mexer em
  `sem_testmo` — para a próxima execução tentar de novo.
- **Já comentou no Linear, mas o Slack falhou**: manter o claim (senão o comentário se
  repete) e mandar o texto do report na DM para a Júlia postar à mão. Se o próprio Slack
  estiver fora, só registrar no fechamento.
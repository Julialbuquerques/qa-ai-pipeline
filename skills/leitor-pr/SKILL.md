---
name: "leitor-pr"
description: "Lê, somente para consulta, os PRs anexados a uma issue do Linear nos repositórios do Flow e devolve um resumo para QA. Modo feature (PR × CTs da sub-issue [QA]) ou modo bug (checklist de reteste comentado na sub-issue [QA]). Triggers: \"revisa o PR da BET-XXXX\", \"bate o PR com o plano\", \"o que o PR mudou?\", \"gera o checklist de reteste do bug\"."
---

# Leitor de PR — Acme

Lê o código dos PRs de uma issue e devolve **só um resumo estruturado** para QA. É usado pela
`qa-test-architect` (modo feature, Passo 7) e pela `qa-chrome-tester` (modo bug, reteste), ou
direto pela usuária.

---

## ⛔ REPOSITÓRIOS SÃO SOMENTE PARA CONSULTA

- **Permitido:** `git log`, `git show`, `git diff`, `git grep`, `git blame`, `git rev-parse`,
  `git branch -r`, sempre com `git -C <repo>`.
- **Proibido, sem exceção:** editar, criar ou apagar arquivos nos repositórios; `commit`, `push`,
  `checkout`, `switch`, `reset`, `stash`, `merge`, `rebase`, `cherry-pick`, `clean`, criar ou
  apagar branch, alterar `git config`; comentar, aprovar, revisar, fechar ou fazer merge de PR;
  qualquer comando `gh` que escreva.
- Ler outra versão sem trocar de branch: `git show origin/<branch>:<arquivo>` ou
  `git diff <base>...<head>`.
- Se uma tarefa parecer exigir alteração no repositório, **parar e avisar a usuária**. Nunca
  contornar.
- Achados vão para o chat ou para o Linear — nunca para o código.
- Nunca opinar sobre qualidade de código, estilo ou arquitetura. O foco é comportamento testável.

**Regra de ouro:** esta skill **nunca** é usada para escrever o plano de testes inicial de uma
feature. O plano nasce da issue (`qa-test-architect`, Passos 1–6). O código serve para conferir.

---

## Contexto do ambiente

- **Repositórios** (organização `acme` no GitHub), clonados em `~/repos` no computador da
  usuária e acessados com `device_bash` em `$HOME/mnt/repos/<repo>`:

| Repositório | Conteúdo |
|---|---|
| `acme` | Front (AngularJS) e monolito — telas do Flow |
| `acme-whatsapp-api` | API do Flow (chats, templates, envios, botões) |
| `flow-settings-api` | Configurações do Flow |
| `acme-bot-api` | Atendimentos |
| `agendeai-api` | API do AgendeAí |
| `agendeai-ui` | Front do AgendeAí |
| `agendemais-api` | API do AgendeMais |
| `acme-mcp-service` | Serviço MCP |
| `ai-agent-flow-api` | Agente de IA do Flow |

A lista que vale é `~/repos/.automacao/repos.txt`. PR de um repositório da `acme` que não
esteja lá: acrescentar uma linha com o nome (nunca apagar linhas); o clone sai sozinho em até
30 minutos.

- Branch base: `develop` (confirmar com `git -C <repo> rev-parse --abbrev-ref origin/HEAD` se
  houver dúvida).
- **A sessão não faz `git fetch`** (sem credencial). Os clones são atualizados **sozinhos** no Mac
  da usuária a cada 30 minutos pelo launchd `com.acme.atualizar-repos` (script
  `~/repos/.automacao/atualizar-repos-auto.sh`: fetch, clone dos que faltam e bloqueio de push).
  O resultado da última rodada fica em `$HOME/mnt/repos/.automacao/status.txt` (`fim=`,
  `<repo>=ok|clonado|ERRO_FETCH|ERRO_CLONE`). O atalho `atualizar-repos` no Terminal continua
  existindo para forçar uma atualização na hora.
- **Linear:** o PR fica anexado à issue (`get_issue` com `attachments`), no formato
  `https://github.com/acme/<repo>/pull/<n>`. O nome da branch costuma ser a chave da issue em
  minúsculas (`gitBranchName`, ex.: `bet-813`).

---

## PASSO 0 — Pré-checagem

1. Confirmar que a pasta `~/repos` está conectada (`ls $HOME/mnt/repos`). Se não estiver, pedir
   acesso com `device_request_folder_access` em `~/repos` (motivo: leitura somente consulta).
2. Conferir o bloqueio de push em todos os repositórios:
   `git -C <repo> remote get-url --push origin` deve retornar `SOMENTE_LEITURA`. Se algum não
   retornar, **parar** (o script automático reaplica o bloqueio em até 30 minutos); no chat,
   avisar a usuária; em tarefa agendada, pular e registrar.
3. Ler `status.txt`. Se `fim` tiver mais de 2h ou o repositório do PR estiver com `ERRO_*`, a
   atualização automática parou: avisar (Mac desligado ou launchd descarregado) em vez de seguir
   com dado velho.
4. **Atualizar na hora — obrigatório quando a leitura é para testar, retestar ou registrar
   Impedibug** (pedido no chat ou vindo da `qa-chrome-tester` / `impedibug-writer`). O dev pode ter
   subido a correção minutos antes. Nunca pedir para a usuária atualizar: pedir ao Mac.
   ```bash
   A="$HOME/mnt/repos/.automacao"; ANTES=$(grep '^fim=' "$A/status.txt" | cut -d= -f2)
   date '+%Y-%m-%dT%H:%M:%S%z' > "$A/pedido-atualizacao"
   for i in $(seq 1 34); do sleep 5; F=$(grep '^fim=' "$A/status.txt" | cut -d= -f2); [ "$F" != "$ANTES" ] && break; done
   cat "$A/status.txt"
   ```
   (rodar com `timeout_ms: 180000`). Gravar o arquivo `pedido-atualizacao` faz o launchd
   `com.acme.atualizar-repos` atualizar todos os repositórios na hora (cerca de 1 minuto).
   - `fim` mudou e o repo do PR está `=ok`/`=clonado` → seguir com o código atualizado.
   - `fim` não mudou em ~3 min → seguir com o clone atual, dizendo no resultado a hora da última
     atualização (`fim` do `status.txt`) e que a atualização na hora não respondeu.
   - Em tarefa agendada de revisão (sem teste), este passo é opcional: a atualização de 30 em
     30 minutos basta.
   - Atualizar o clone **não** coloca a correção no ambiente (alpha, dev). Para saber se o ambiente
     tem a correção, comparar o commit citado pelo dev no comentário de deploy com o último commit
     do PR (`git log -1 origin/<branch>`). Se o ambiente estiver com commit anterior ao da
     correção, avisar antes de retestar.

---

## PASSO 1 — Ler a issue e achar os PRs

1. `get_issue` com `attachments`, `labels`, `team`, `gitBranchName`, `description`,
   `assignee`, `createdBy`, `includeRelations: true`; `list_comments`.
2. Filtrar anexos com URL `github.com/acme/<repo>/pull/<n>`. Pode haver mais de um PR, em
   repositórios diferentes (ex.: front + API).
3. **Sem PR anexado:** informar e parar. Não procurar código por palavra-chave para "adivinhar"
   o PR.
4. Localizar a sub-issue de QA: `list_issues(parentId: <issue>)`, a que tem label `QA`. Se houver
   mais de uma, perguntar qual usar.

---

## PASSO 2 — Detectar o modo

Aplicar na ordem:

1. Issue com label **`bug`** → **modo bug**.
2. Issue com label `GUT …` ou relação com o time **Bugs** / issue do Suporte (`SUP-…`) →
   **modo bug**, mesmo que o PR diga outra coisa. Labels de severidade (`ALTO` / `MÉDIO` /
   `BAIXO`) **sozinhas não decidem o modo** — também são usadas como prioridade em Tasks de
   feature (ex.: BET-581, label `ALTO` + `Task` + PRs `feat` = feature).
3. Título do PR começa com **`fix`** → **modo bug**.
4. Título do PR começa com **`feat`** → **modo feature**.
5. Sinais contraditórios (ex.: PRs `fix` e `feat` na mesma issue) ou ausentes (`refactor`,
   `chore`, sem prefixo) → **perguntar à usuária** antes de seguir.

Informar no chat: `Modo: [feature|bug] — motivo: [sinal usado]`.

---

## PASSO 3 — Localizar o código de cada PR

Para cada PR (`<repo>`, `#<n>`):

- **Mergeado:** achar o merge commit
  `git -C <repo> log --all --oneline --grep "Merge pull request #<n> "` e usar
  `git diff <merge>^1 <merge>`. Para listar só os commits do PR:
  `git log --oneline <merge>^1..<merge>^2`.
- **Aberto:** usar a branch remota `origin/<gitBranchName>` (ou o nome da branch do PR) e
  `git diff origin/develop...origin/<branch>`.
- **Não encontrado localmente** (branch ou commit ausente): pedir a atualização na hora (Passo 0,
  item 4) e procurar de novo. Ainda ausente com o repo `=ok` → a branch não está no remoto ou foi
  apagada; atualização parada → avisar. Não seguir com dado incompleto.
- Se um arquivo antigo não estiver disponível (clone parcial / blob ausente), avisar a
  limitação e reduzir a confiança — nunca deduzir o diff como se fosse fato.
- Ignorar lockfiles, arquivos gerados, minificados e de build.

---

## PASSO 4 — Ler o PR com subagente (um por PR, em paralelo)

Para não estourar a janela de contexto, delegar **cada PR a um subagente** (Agent tool). O
subagente recebe a regra de somente consulta acima, o repositório, o intervalo de commits, a
descrição/critérios da issue e o modo. Instrução:

> Leia o diff (só o necessário: regras de negócio, validações, condições, mensagens de erro,
> parâmetros enviados/recebidos, permissões). Use `git grep` nas funções, rotas e constantes
> alteradas para achar **outros chamadores** (outras telas, endpoints, jobs). Liste testes
> unitários incluídos no PR. Devolva SOMENTE, em português, máx. 25 linhas:
> ```
> REPO/PR:
> ARQUIVOS POR MÓDULO:
> REGRAS ALTERADAS: (uma por linha, com repo:arquivo:linha)
> MENSAGENS DE ERRO / STATUS NOVOS:
> OUTROS CHAMADORES DO CÓDIGO ALTERADO: (arquivo:linha + fluxo)
> TESTES UNIT NO PR:
> LIMITAÇÕES DA LEITURA:
> ```
> Nunca invente; o que for dedução, marque como dedução.

---

## PASSO 5A — Modo feature: PR × plano

1. Ler a descrição da sub-issue `[QA]` (seções `📁 Repositório`, `🧭 Session Exploratória`,
   `⚠️ Lacunas Identificadas`).
2. Se a sub-issue estiver **vazia** ou sem CTs: dizer isso explicitamente e listar o que
   deveria ter CT (achado de processo). Não gerar CTs.
3. Cruzar os resumos dos subagentes com os CTs e devolver:

```
🔎 REVISÃO DO PR × PLANO — [ISSUE] · modo feature
PRs: [repo #n, …]

✅ CTs que cobrem o código: CTxx → regra (repo:arquivo:linha)
⚠️ CÓDIGO SEM CT: comportamento alterado que nenhum CT cobre (repo:arquivo:linha)
⚠️ CT SEM CÓDIGO: CT sem correspondência nos PRs (ficou fora da entrega? CT errado?)
⚠️ FORA DO ESCOPO: mudança não pedida na issue
⚠️ DIVERGÊNCIA FRONT × API: regras diferentes entre camadas (se houver mais de um PR)
🔁 REGRESSÕES SUGERIDAS: fluxos que usam o código alterado (arquivo + fluxo)
🧱 CAMADA: CTs que já têm teste unit no PR ou que caberiam em teste de API
🎯 CONFIANÇA: alta / média / baixa — motivo
```

**Publicar direto, sem pedir aprovação** (autorizado pela usuária): depois de montar o bloco,
publicar na sub-issue `[QA]` (nunca na issue principal, nunca editar comentário antigo)
**dois comentários separados, nesta ordem**:

1. **Comentário de resultados** (`🔎 Revisão do PR × plano de testes — [data]`): PRs lidos,
   divergências, código sem CT, divergência front × API, o que mudou nos CTs (se a
   `qa-test-architect` ajustou) e o que foi confirmado. **Sem perguntas e sem menções.**
   Terminar com: "As perguntas para PO e dev estão no comentário seguinte."
2. **Comentário só de perguntas** (`❓ Perguntas para PO e Dev: [tema] ([ISSUE])`): uma linha
   mencionando os destinatários com `@displayName` (ver **Menções obrigatórias** abaixo) e as
   perguntas **separadas por destinatário** — regra de negócio para o PO, implementação para o
   dev —, numeradas, cada uma com o CT afetado (`→ CT04`). Se não houver perguntas, não publicar
   este comentário.

Depois de publicar, mostrar no chat os links e um resumo. Se a usuária pedir ajuste, publicar um
**novo** comentário indicando o que mudou.

---

## PASSO 5B — Modo bug: checklist de reteste

Issue de bug **não tem criação de CT**. Gerar um checklist curto, **máximo 6 itens**, em três
blocos:

1. **Reprodução original** — o cenário do bug, para confirmar a correção.
2. **O que a correção mudou além do bug** — outros comportamentos alterados pelo mesmo código
   (ex.: o mesmo método atende "confirmar" e "cancelar").
3. **Vizinhos que usam o mesmo código** — regressão focada, a partir dos outros chamadores.

Cada item: ação curta + resultado esperado + origem (`repo:arquivo:linha`). Priorizar por risco
e cortar o que passar de 6.

**Publicar direto, sem pedir aprovação** (autorizado pela usuária), como **comentário novo na
sub-issue `[QA]`** (`save_comment` com o id da sub-issue — nunca na issue principal, nunca editar
comentário antigo). Depois de publicar, mostrar no chat o link do comentário e o checklist. Se a
usuária pedir ajuste, publicar um **novo** comentário corrigido indicando o que mudou — nunca
editar nem apagar o anterior.

```
🧪 **Checklist de reteste (gerado a partir do PR) — [data]**
PRs: [repo #n](url), …

**1. Reprodução original**
- [ ] [ação] → [esperado]

**2. O que a correção mudou além do bug**
- [ ] [ação] → [esperado] · `repo:arquivo:linha`

**3. Vizinhos que usam o mesmo código**
- [ ] [ação] → [esperado] · `repo:arquivo:linha`

_Gerado pela leitura somente consulta do código. Não substitui a validação na interface._
```

**Dúvidas sobre o bug ou a correção:** publicar em **comentário separado**, logo depois do
checklist (`❓ Dúvida para Dev: [tema] ([ISSUE])`), começando pela menção ao dev
(ver **Menções obrigatórias**). O checklist não leva perguntas nem menções. Se não houver dúvida,
não publicar.

Se a issue de bug **não tiver sub-issue `[QA]`**: não criar; entregar o checklist no chat e
perguntar onde registrar.

Após o reteste aprovado, lembrar a regra de regressão (decisão da usuária): **nada** (bug
cosmético/trivial) / **reforçar CT existente** / **CT novo** só se quebrou regra de negócio,
envolveu dado, escapou para produção ou a área teve 2+ bugs recentes.

---

## Menções obrigatórias (vale para os dois modos)

Todo comentário de perguntas **sempre** marca quem deve responder — nunca publicar pergunta sem
menção.

- **Dev:** o responsável (`assignee`) da issue principal. Se estiver vazio, o autor dos commits
  do PR (`git -C <repo> log --format='%an <%ae>' <intervalo> | sort -u`). Havendo mais de um dev
  (ex.: front e API), marcar todos.
- **PO:** quem criou a issue principal (`createdBy`), se a pergunta for de regra de negócio.
- Achar o `displayName` com `list_users(query: <nome ou e-mail>)` e mencionar como
  `@displayName` (ex.: `@dev`).
- Se não der para identificar ninguém, publicar sem menção e avisar a usuária no chat (ou no
  relatório, em execução agendada).
- Esqueceu a menção num comentário já publicado: responder **no mesmo thread** só com a menção
  (`save_comment` com `parentId`) — nunca editar o comentário original.

---

## Fora de escopo

- Escrever o plano inicial de testes de uma feature.
- Code review, sugestões de refatoração ou estilo.
- Confirmar qual commit está em cada ambiente (depende de os ambientes exporem a versão).
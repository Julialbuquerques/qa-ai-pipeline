---
name: "testmo-api-exporter"
description: "Insere os CTs de repositório da qa-test-architect direto no Testmo (projeto Alpha, id 9) e a Session Exploratória como sessão do Testmo, pelo conector, com checagem de duplicatas; também roda sozinho na tarefa de Ready to Test. Triggers: \"publica no Testmo\", \"sobe os casos no Testmo\"."
---

# Testmo Exporter — Acme

Insere test cases no Testmo pelo **conector do Testmo** (ferramentas `mcp__Testmo__*`).
Recebe o bloco YAML da `qa-test-architect` e cria os casos no repositório do projeto Alpha.
A `🧭 Session Exploratória` vai para o Testmo como **sessão exploratória** (seção "Sessão
exploratória" abaixo), nunca como caso de repositório.
Na tarefa agendada de Ready to Test, roda sozinho (Modo automático).

---

## Configuração

- **Projeto**: `9` (Alpha) — `repo_id: 283`
- **Pasta raiz Acme Flow**: id `<FOLDER_ID>` (padrão)
- **Raízes do Team Omega** (mesmo projeto <PROJECT_ID>): `Prontuário` id `<FOLDER_ID>` (prontuário novo, GUS,
  solicitações de cirurgias e exames, oftalmologia) e `DocSign` id `<FOLDER_ID>` (questionário do
  DocSign). Criadas/confirmadas em 26/11/2026 por decisão da Júlia. Casos do Omega **nunca** vão
  para dentro de `Acme Flow`, e casos do Flow nunca vão para essas raízes.
- **Acesso**: só pelo conector do Testmo. **Nunca** chamar a API do Testmo direto (curl,
  python, script) nem ler o token do `testmo-config.json` — o próprio conector proíbe.
  Não precisa do computador da usuária.
- Carregar as ferramentas em **uma** ToolSearch:
  `select:mcp__Testmo__get_repository_folders,mcp__Testmo__create_repository_folders,mcp__Testmo__get_milestones,mcp__Testmo__get_repository_cases,mcp__Testmo__get_repository_case_names,mcp__Testmo__search_cases,mcp__Testmo__create_repository_cases,mcp__Testmo__update_repository_cases`
- **template_id**: `2` (TC Expected Result steps) — fixo para todos os casos
- **Integração Linear**: `integration_id: 3`
- O conector entra como o usuário **QAs Alpha**: tudo o que for criado aparece com esse autor.

### Segurança

- O conector tem acesso total, inclusive para apagar. Esta skill **nunca** chama ferramentas
  `delete_*`. `update_repository_cases` só no Modo automático (abaixo), e só nos campos de
  conteúdo. Se a usuária pedir para apagar ou mudar algo, confirmar o item exato (id e nome)
  antes, em uma pergunta.

---

## Modo automático (tarefa agendada de Ready to Test)

Quando chamada pela tarefa agendada "Revisão de PR + Testmo — Ready to Test", depois que a
revisão do PR (Passo 7 da `qa-test-architect`) já ajustou a sub-issue `[QA]`. Ninguém está no
chat: **não perguntar nada**. Autorizado pela Júlia em 25/11/2026.

1. **Entrada (no lugar do Passo 1):** não há bloco YAML. Montar os `repository_tests` a partir
   da seção `📁 Repositório` da descrição da sub-issue `[QA]`, já ajustada: cada `CTxx` vira um
   item (nome, pré-requisitos, passos, comportamento esperado; `Automação` → Strategy
   `Automated`, `Manual` → `Manual`). Metadados (priority, test type, layer, folder, tags,
   milestone) pelo Passo 3 da `qa-test-architect`, com as pastas lidas pelo conector.
   - CTs da `🧭 Session Exploratória` **nunca** viram caso de repositório: sobem como sessão
     exploratória (seção "Sessão exploratória").
   - CT com `⚠️ Não confirmado — aguardando PO/Dev` sobe com o esperado do requisito e a tag
     `nao-confirmado`.
   - Sub-issue sem seção Repositório → não sobe nada; registrar no relatório.
   - **Tag de identidade:** todo caso criado ou atualizado leva a tag `[KEY]-CTxx` (ex.:
     `BET-1313-CT03`), além das tags de tema. É por ela que o caso é achado nas próximas
     rodadas, mesmo se o nome mudar.
2. **Pasta não encontrada (Passo 2):** não criar pasta. Usar o nível mais fundo do caminho que
   existe e registrar no relatório `pasta sugerida X não existe — casos em Y`.
   **Exceção — raízes do Omega:** se faltar só a pasta de tema **logo abaixo** de `Prontuário`
   (`<FOLDER_ID>`) ou `DocSign` (`<FOLDER_ID>`) (ex.: `Prontuário / Evoluções`), criar essa única pasta com
   `create_repository_folders` (autorizado pela Júlia em 26/11/2026, para a árvore do Omega
   nascer organizada) e registrar no relatório `pasta criada: [caminho] (id N)`. Antes de criar,
   conferir de novo se já existe uma pasta com o mesmo nome ignorando maiúsculas/acentos, para
   não duplicar. Nunca criar mais de um nível nem fora dessas raízes.
3. **Duplicatas (Passo 4) — tudo resolvido sozinho, sem pendência para a Júlia.** Para cada CT,
   achar o caso correspondente nesta ordem: (1) tag `[KEY]-CTxx`; (2) mesmo nome normalizado
   ligado à mesma issue; (3) caso ligado à mesma issue cujo nome bate com o "nome antigo" de
   uma nota `_Ajuste [data]: renomeado de "…"_` da sub-issue; (4) caso ligado à mesma issue,
   sem tag, com passos e esperado praticamente iguais (mesma ação e mesmo resultado).
   - **Achou (1 a 4):** se nome, pré-requisitos, passos ou esperado mudaram →
     `update_repository_cases` com `name`, `custom_preconditions`, `custom_steps`,
     `custom_expected` e `tags` (incluindo a tag de identidade). Se iguais → só garantir a tag.
     Renomeado conta como "renomeado" no relatório.
   - **Mesmo nome normalizado em outra issue:** reaproveitar o caso — `update_repository_cases`
     com `issues_add: [{display_id: "[KEY]", integration_id: 3}]` e a tag de identidade. Não
     criar outro. Relatório: "reaproveitado de [outra KEY] (id)".
   - **Caso ligado à issue que não corresponde a nenhum CT atual** (CT removido na revisão):
     **não apagar**. Acrescentar a tag `obsoleto` (mantendo as outras) e registrar no
     relatório. Se o CT voltar depois, tirar a tag `obsoleto`.
   - **Caso ligado à issue, sem tag, que não casou com nenhum CT por 1 a 4 e parece
     duplicata** de um CT novo: criar o novo com a tag de identidade e marcar o antigo com a tag
     `revisar-duplicata` (nunca apagar). Registrar no relatório.
   - Parecido em outra issue (checagem 3, nome diferente) → criar normalmente e citar no
     relatório.
4. **Passo 5:** tratar como aprovado; não exibir prévia esperando resposta.
5. **Idempotência:** rodar de novo na mesma issue não pode duplicar casos — a checagem 1 do
   Passo 4 sempre roda antes de criar.
6. **Sessão exploratória:** depois dos casos, criar ou atualizar a sessão da issue (seção
   "Sessão exploratória").
7. **Relatório (Passo 7):** devolver à tarefa: criados, atualizados (id + o que mudou),
   sessão (id, criada / atualizada / fechada e não alterada), pulados, pendentes de decisão e
   erros.

---

## Sessão exploratória

Decidido pela Júlia em 25/11/2026 (antes não subia porque não havia conector). Vale no modo
manual e no automático, sem gate no automático.

- **Uma sessão por issue**, com a seção `🧭 Session Exploratória` inteira da sub-issue `[QA]`.
- **Achar a existente:** `get_sessions(project_id: <PROJECT_ID>, tags: "[key]-session")` (tag em
  minúsculas, ex.: `bet-1182-session`). Se não houver, procurar por `name: "[KEY] - "`.
- **Criar** (`create_session`, projeto <PROJECT_ID>):
  - `name`: `[KEY] - [título da issue principal]` (ex.: `BET-1182 - [Meus chats] Nova fila "Envios sem resposta"`)
  - `template_id`: `1` (Exploratory session)
  - `tags`: tema (ex.: `meus-chats`), `júlia` e `[key]-session`
  - `custom_mission`: HTML no formato das sessões antigas — `<p>🧭 Session Exploratória</p>`,
    `<p><strong>Nome:</strong> <a href="[link da issue]">[KEY]</a> — [título]</p>`,
    `<p><strong>Mission:</strong> …</p>`, o título do grupo, `Pré-requisitos:` em `<ul>`, cada
    CT como `<p><strong>CTxx</strong> — [texto]</p>` (com `⚠️ não confirmado` quando houver) e
    o pré-requisito adicional em `<ul><li><i>…</i></li></ul>`. No fim, uma linha em itálico com
    os ids dos casos de repositório da issue.
  - **Não** enviar `issues`: a API de sessões não aceita (422). O vínculo fica pelo link na
    mission e pela tag; registrar no relatório que o vínculo com o Linear não foi feito.
- **Atualizar:** sessão existente e aberta → `update_session` só se a mission mudou
  (`custom_mission`). Sessão **fechada** não pode ser alterada: não mexer, registrar no
  relatório.
- Nunca apagar nem fechar sessão.

---

## Mapeamento de valores dos campos

O conector aceita o ID ou o nome da opção. Os nomes do projeto estão em português
(Urgente/Alta/Normal/Baixa), diferentes do YAML — **usar sempre os IDs abaixo**. Se a criação
voltar 422 por opção inválida, conferir com `get_fields` (entity `repository_case`) e avisar.

### Priority (custom_priority)
| YAML         | ID | Nome no Testmo |
|--------------|----|----------------|
| Critical     | 8  | Urgente        |
| High         | 1  | Alta           |
| Normal       | 2  | Normal         |
| Low          | 3  | Baixa          |

### Strategy (custom_strategy)
| YAML      | ID |
|-----------|----|
| Manual    | 17 |
| Automated | 19 |

### Test type (custom_tipo_de_teste)
| YAML       | ID |
|------------|----|
| Aceitação  | 25 |
| Regressão  | 24 |
| Smoke      | 23 |
| Negativo   | 26 |

### Test layer (custom_test_layer)
| YAML | ID |
|------|----|
| E2E  | 49 |

---

## PASSO 1 — Obter o bloco YAML

Receber o bloco YAML da `qa-test-architect`. Se não estiver presente, solicitar:
*"Cole o bloco de saída da qa-test-architect para continuar."* (No Modo automático, montar a
entrada pela sub-issue `[QA]`, como descrito acima.)

Extrair `repository_tests` e `metadata`. Se `repository_tests` estiver vazio,
informar: *"Nenhum test case de repositório encontrado no bloco."* e encerrar.

---

## PASSO 2 — Resolver folder_id

O caminho vem da `qa-test-architect` no formato `Pasta / Subpasta / …`. Não confiar numa lista
fixa: a árvore muda.

1. Dividir o caminho por `/` e limpar espaços.
   - Primeiro trecho `Prontuário` ou `DocSign` (escopo Omega) → a pasta inicial é a raiz
     correspondente (`<FOLDER_ID>` ou `<FOLDER_ID>`) e o resto do caminho é resolvido a partir dela.
   - Qualquer outro primeiro trecho → caminho relativo à raiz **Acme Flow** (`<FOLDER_ID>`), como
     sempre (ex: `Módulo / Chats / Meus Chats`).
   - Issue do Team Omega (chave `OMG-`) cujo caminho não começa por `Prontuário`/`DocSign` e que
     não é do Flow pela descrição → não subir; registrar "pasta fora da raiz do Omega".
2. Partindo da pasta inicial, descer um nível por vez com
   `get_repository_folders(project_id: <PROJECT_ID>, parent_id: <pasta anterior>, per_page: 100)`,
   buscando cada nome exatamente como o conector retorna. Paginar enquanto `next_page` não for
   `null`.
3. Se encontrar → usar o `id` da última pasta. Avançar para o Passo 3.
4. Se **não encontrar** → não criar silenciosamente. Exibir:

```
⚠️ Pasta não encontrada: "[caminho informado]"

Deseja criar essa pasta no Testmo?
  - Pasta a criar: "[nome]"
  - Dentro de: "[pasta pai]" (id [id])

Responda OK para criar ou informe o caminho correto.
```

Aguardar aprovação explícita antes de criar. Após aprovação:
`create_repository_folders(project_id: <PROJECT_ID>, request: {folders: [{name: "[nome]", parent_id: [id_pai]}]})`.
Usar o `id` retornado como `folder_id`.

---

## PASSO 3 — Resolver milestone_id

Se `metadata.milestone` estiver **preenchido**:
`get_milestones(project_id: <PROJECT_ID>, name: "[nome]", per_page: 100)` e ficar só com o nome **exato**.

- Se encontrar → usar o `id` como `milestone_id` em todos os CTs.
- Se **não encontrar** → não enviar `milestone_id` e avisar:
  *"Milestone '[nome]' não encontrada no Testmo — os CTs serão criados sem milestone."*

Se `metadata.milestone` estiver **vazio ou null** → não buscar, não enviar `milestone_id`.

---

## PASSO 4 — Verificar duplicatas

Três checagens, no projeto inteiro (um CT pode ter sido movido de pasta):

1. **Casos já ligados à issue** — `search_cases(project_ids: [9], issues: ["[issue_key]"],
   context: {subject: "[título da issue]"}, max_test_cases: 100)`. Paginar com `page_cursor`
   até vir `null`. Todo caso que voltar está ligado à mesma issue.
2. **Mesmo nome em qualquer pasta** — para cada CT, `get_repository_case_names(project_id: <PROJECT_ID>,
   name: "[trecho do nome]")` e comparar com o nome normalizado (minúsculas, sem acento,
   espaços colapsados, sem pontuação no fim).
3. **Parecidos sem vínculo com a issue** (opcional, quando o nome é genérico) —
   `search_cases(project_ids: [9], context: {subject: "[nome do CT] — [esperado]"},
   max_test_cases: 5)`. Ler cada resultado: a busca devolve por relevância, não prova
   duplicata.

Classificar:
- **Mesmo nome normalizado** em qualquer pasta → **duplicata**: não criar.
- **Nome diferente, mas ligado à mesma issue** (checagem 1) → **possível duplicata** (ex.: CT
  renomeado depois da revisão do PR). Não decidir sozinha: listar no Passo 5, lado a lado.
- **Mesmo comportamento em outra issue** (checagem 3, depois de ler o caso) → **reaproveitável**:
  listar no Passo 5 com id e pasta; a usuária decide criar ou reaproveitar.
- Nenhum dos casos → incluir na lista de criação.

(No Modo automático, valem as regras de duplicata da seção dele.)

Se **todos** os CTs forem duplicata, informar e encerrar sem criar nada.

---

## PASSO 5 — Exibir resumo e aguardar aprovação

Antes de criar qualquer caso, exibir:

```
📋 Pronto para inserir no Testmo:

• N test cases em: [folder resolvida]
• Milestone: [nome encontrado | "não informada"]
• Duplicatas ignoradas: [N ou "nenhuma"] — [nome] (id [id], pasta [pasta])
• Possíveis duplicatas (decidir): [N ou "nenhuma"]
    - CT novo "[nome]" × existente "[nome]" (id [id]) — mesma issue [KEY]
• Reaproveitáveis (decidir): [N ou "nenhum"]
    - CT novo "[nome]" ≈ existente "[nome]" (id [id], issue [KEY])
• Projeto: Alpha (9) · autor no Testmo: QAs Alpha

CT01 — [nome]
CT02 — [nome]
...
```

Aguardar aprovação explícita: `OK`, `Aprovar`, `Pode criar`, `Prosseguir`. Se houver possíveis
duplicatas ou reaproveitáveis, a usuária diz quais criar; sem resposta sobre eles, **não criar**.

---

## PASSO 6 — Criar os test cases

Montar **todos** os casos aprovados numa chamada só (até 100 por chamada; acima disso, dividir):

```
create_repository_cases(project_id: <PROJECT_ID>, request: {cases: [
  {
    "name": "[nome do CT]",
    "folder_id": [id resolvido],
    "template_id": 2,
    "milestone_id": [id resolvido — omitir se não houver],
    "issues": [{"display_id": "[issue_key]", "integration_id": 3}],
    "custom_priority": [id mapeado],
    "custom_strategy": [id mapeado],
    "custom_tipo_de_teste": [id mapeado],
    "custom_test_layer": [id mapeado],
    "custom_preconditions": "[preconditions — se vier como lista, juntar os itens com \n]",
    "custom_expected": "[expected_result]",
    "custom_steps": [
      {"text1": "[passo 1]", "text3": ""},
      {"text1": "[passo 2]", "text3": ""},
      {"text1": "[último passo]", "text3": "[expected_result]"}
    ],
    "tags": ["tag1", "tag2"]
  },
  ...
]})
```

Regra do campo `issues`:
- Usar o valor de `issues` de cada `repository_test` do YAML. Se ausente, usar
  `[metadata.issue_key]`.
- Sempre como array de objetos: `[{"display_id": "ALP-123", "integration_id": 3}]`.
- `integration_id: 3` é o ID fixo da integração Linear no Testmo.

Regra do campo preconditions:
- Lista de strings (formato novo da qa-test-architect) → juntar com `\n`. String única → usar
  direto.

Regras dos steps:
- `text1` = texto do passo
- `text3` = resultado esperado — **só no último step**; nos demais, vazio
- `custom_expected` = mesmo valor do `expected_result` (campo de texto separado)
- `milestone_id` = só se resolvido no Passo 3; omitir se não encontrado ou não informado

Erros: a validação do conector devolve todos os casos com problema de uma vez
(`cases.N.campo`) e não cria nada nesse caso. Corrigir só os itens apontados e reenviar o lote.
Se o erro vier depois de criar parte (raro), conferir com a checagem 1 do Passo 4 antes de
reenviar — **nunca** criar de novo um caso que já voltou com `id`.

---

## PASSO 7 — Relatório final

```
✅ [N] test cases criados no Testmo

CT01 — [nome] → id [id] ✅
CT02 — [nome] → id [id] ✅
CT03 — [nome] → ❌ [mensagem de erro]

⏭️ Ignorados (duplicata):
  - [nome] (já existia com id [id])

📂 Folder: [caminho]
🔗 https://acme.testmo.net/repositories/<PROJECT_ID>
```

---

## Serviço fora do ar

Se o conector do Testmo não responder ou não estiver disponível nesta conversa:
1. Tentar de novo **uma vez**, cerca de 1 minuto depois.
2. Se falhar de novo, **não travar** e **não** cair para a API direta: avisar que o Testmo está
   fora e entregar o resumo do Passo 5 para a usuária criar depois (no Modo automático, no
   relatório da tarefa — a próxima execução tenta de novo, sem duplicar).
3. Nunca inventar dado para cobrir a falha.
4. No fechamento, listar o que não foi feito e por quê (passo, mensagem de erro).
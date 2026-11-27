---
name: "bug-backlog-analyzer"
description: "Analisa o backlog de bugs de dois boards do Linear — IMP Flow e sub-time Bugs (label Flow) de Acme Suporte — e devolve painel, estado e canvas do Slack separados por board. Só leitura no Linear."
---

# Bug Backlog Analyzer — Acme Flow & Acme Suporte

Analisa o backlog de bugs de **dois boards** no Linear — time **IMP Flow**
e o recorte Flow do sub-time **Bugs** (dentro de **Acme Suporte**) — e devolve um painel
de priorização **por board**. Não fecha bug, não muda prioridade, não cria
relação de duplicidade e não comenta na issue — tudo isso fica para uma
decisão humana ou para uma versão futura desta skill, com autorização
explícita.

Esta é a v1 com dois boards: **a operação no Linear é estritamente somente
leitura** — nada é criado, alterado ou apagado lá. A skill grava seus
próprios arquivos de estado (Passo 10) e artifacts (Passo 9), e publica no
Slack conforme a autorização do Passo 11; essas gravações são da skill, não
do Linear, e não contradizem o "somente leitura" acima.

---

## ⚠️ REGRAS GLOBAIS

**Nenhuma alteração é feita no Linear.** Não criar comentário, não aplicar
label, não mudar status, não criar relação de duplicidade. A skill lê e
recomenda; a ação fica com a usuária.

**Os dois boards nunca são combinados em um único relatório.** Cada board
tem seu próprio painel (Passo 9), seu próprio arquivo de estado (Passo 10)
e seu próprio artifact. Se a usuária pedir os dois na mesma conversa,
rodar o fluxo completo duas vezes — uma por board — e entregar dois
artifacts distintos, nunca uma tabela ou seção misturando issues `IMP-*`
com `SUP-*`/`SUPL-*`. Isso vale mesmo que um bug do Suporte pareça ser a
mesma causa raiz de um bug do Flow — nesse caso o vínculo é reportado como
achado de **Passo 3C (regressão/duplicidade cross-board)**, nunca como
fusão de linhas na tabela.

**Nunca assumir que um bug continua acontecendo.** Um bug antigo sem
evidência recente é "não validado", não "resolvido" nem "confirmado".
Ausência de comentário novo não é evidência de nada — é ausência de
informação, e isso deve ser dito explicitamente.

**Nunca inventar evidência.** Se não há vídeo, print, log ou relato na
issue, declarar "sem evidência anexada" — não presumir que o bug foi
reproduzido ou descartado. A mesma regra vale para labels e outros dados do
Linear: nunca supor que uma label existe sem ter confirmado isso numa busca
real (ver Passo 1 e Passo 6).

**Toda conclusão deve ser rastreável.** Cada classificação (duplicidade,
relevância, impacto, risco, prioridade) precisa apontar de onde veio —
comentário, descrição da issue, relação nativa do Linear, ou inferência
explícita marcada como tal.

---

## PASSO 0 — Determinar o(s) board(s) da rodada

Antes de buscar qualquer issue, decidir qual board (ou boards) esta rodada
cobre, a partir do pedido da usuária:

- Menção a "Flow", "IMP Flow", ou nenhuma menção de board (comportamento
  histórico da skill) → board **IMP Flow**.
- Menção a "Suporte", "Acme Suporte", "SUP" → board **Acme Suporte**.
- Menção aos dois, ou pedido genérico tipo "analisa os bugs" quando a
  usuária já indicou anteriormente que quer os dois boards → rodar o
  **Passo 1 ao Passo 10 inteiros para o Flow primeiro, depois inteiros
  para o Suporte** (ou em qualquer ordem, mas sempre um board por vez,
  nunca intercalando coleta). Nunca perguntar "os dois?" se o pedido já
  deixou claro; se estiver genuinamente ambíguo qual board, perguntar uma
  vez antes de seguir.

Cada board roda com seu próprio contexto (ver "Contexto do ambiente"), sua
própria busca (Passo 1), seu próprio painel (Passo 9) e seu próprio
arquivo de estado (Passo 10). Os passos 2 a 8 são a mesma lógica aplicada
a cada board separadamente.

---

## Contexto do ambiente

Valores conferidos em 23/10/2026 (statuses via `list_issue_statuses`;
painéis, canvases e arquivos de estado da rodada de 19/10/2026). Status
de time mudam: sempre reconfirmar no Passo 1, e se divergir desta tabela,
seguir o Linear e avisar no fechamento.

| | Board IMP Flow | Board Suporte |
|---|---|---|
| `team` na API | `"IMP Flow"` | `"Bugs"` (sub-time de Acme Suporte; **nunca** `"Acme Suporte"` nem `"SUPL"` — a API não agrega o sub-time ao consultar o pai) |
| Prefixo | `IMP-` | `SUP-` |
| Filtro de label | nenhum | `Flow` |
| Status no escopo (tipo) | `Backlog` (backlog), `Solicitado` (unstarted), `Pendências - IMP` (unstarted) | `Solicitado` (backlog), `Analisado - sup` (unstarted), `Pendências - sup` (unstarted) |
| Excluir do lote | sub-issues "Cenário de testes - Bug" (criadas pelo `bug-validator`) | idem |
| Labels de prioridade do time | `GUT <n>` | `GUT <n>`, grupo `IMPACTO` (`ALTO`/`MÉDIO`/`BAIXO`/`PRIORIZADO`) e `Acionamentos <n>` |
| Arquivo de estado | `state.json` | `state-suporte.json` |
| `automated_test` | gravado pelo `bug-repro-tracker` | normalmente não existe |
| Painel (Artifact) | <link-do-painel> — "Painel de Bugs IMP Flow" | <link-do-painel> — "Painel de Bugs Suporte" |
| Canvas do Slack | `F0BSHUCE8NR` — "Bugs - Implantação" | `F0BSFKZECPM` — "Bugs - Suporte" |

Link de issue: `https://linear.app/acme/issue/<ID>`.

**Arquivos de estado.** Ficam no computador da usuária, na pasta
`~/Documents/acme-hub/product-docs/private/bug-backlog-analyzer/`.
Acessar pelo computador vinculado (pedir acesso a essa pasta se ainda não
estiver conectada) e ler/gravar lá mesmo, sem copiar para a nuvem. Nessa
pasta também existe `state.test-run.json` (teste antigo, de agosto):
nunca ler nem gravar. Se o computador não estiver acessível (já aconteceu
em rodadas agendadas: 31/08 e 07/09), seguir sem estado conforme o Passo 10
e dizer isso no cabeçalho do painel e na mensagem do Slack.

**Fontes de comportamento esperado (Passo 5C).** `agent-rules.md` é a
referência da skill irmã `bug-validator` (`bug-validator/references/agent-rules.md`);
`docs/agentes/*.md` fica em `~/Documents/acme-hub/product-docs/`. Se
nenhuma das duas for consultada na rodada, dizer isso no rodapé do painel.

**Slack.** Grupo "Reports dos bugs (suporte e implantação)", `channel_id`
`<SLACK_CHANNEL_ID>` (DM em grupo com o time de Suporte). A rotina
agendada roda toda segunda, 10h (America/Recife); nela a publicação já está
autorizada. Formato da mensagem (o mesmo das rodadas anteriores):
1ª linha "Reports semanais de bugs — dd/mm/aaaa (dois reports separados, um
por board)"; depois uma linha por board com o nome do board, a contagem de
bugs, o link do canvas e uma frase do que mudou desde a rodada anterior;
por fim, até 3 destaques. Sem acesso ao estado, um ⚠️ no topo dizendo isso.

---

## PASSO 1 — Buscar bugs elegíveis

**Board IMP Flow**: usar `list_issues` com `team: "IMP Flow"` (sem filtro
de `label`) e os campos `title`, `description`, `status`, `statusType`,
`priority`, `labels`, `createdAt`, `updatedAt`, `url`. Buscar por status
(`state`) cobrindo `Backlog`, `Solicitado` e `Pendências - IMP`
separadamente se a busca não permitir múltiplos status de uma vez, e
juntar os resultados. Filtrar localmente: manter apenas `statusType` em
`["backlog", "unstarted"]`. Descartar o resto sem mencionar.

⚠️ Antes de rodar em produção pela primeira vez num time novo, confirmar o
total retornado bate com o que a usuária vê no board do Linear — o filtro
de label já causou uma divergência de 33 issues reais contra 2 filtradas
incorretamente numa rodada anterior. Se os números não baterem, parar e
perguntar antes de seguir.

**Board Suporte**: usar `list_issues` com `team: "Bugs"` (⚠️ NUNCA
`"Acme Suporte"` nem `"SUPL"` — ver "Contexto do ambiente": `Bugs` é um
sub-time, a API não agrega as issues dele quando se consulta o time pai,
mesmo que a UI do Linear mostre tudo junto) e `label: "Flow"`. Dentro
desse conjunto, filtrar localmente por `statusType` em
`["backlog", "unstarted"]` (ver lista de status atual em "Contexto do
ambiente" — sempre reconfirmar via `list_issue_statuses` com
`team: "Bugs"`). Campos a buscar: os mesmos do Flow, mais `labels` já
cobre GUT, severidade (`ALTO`/`MÉDIO`/`BAIXO`/`PRIORIZADO`) e
`Acionamentos N`.

Em ambos os boards, nesta mesma etapa, buscar também a lista completa de
labels `GUT <score>` já existentes no time daquele board (ex: via
`list_issue_labels`, filtrado por `team: "IMP Flow"` ou `team: "Bugs"`
conforme o board da vez). Essa lista alimenta o Passo 6 — a skill nunca
deve supor qual label existe sem ter confirmado isso numa busca real.

Em ambos os boards: se a busca retornar zero bugs elegíveis, informar isso
diretamente e encerrar aquele board — não gerar painel vazio (mas, se o
outro board tiver bugs, seguir normalmente com ele).

---

## PASSO 2 — Coletar histórico de cada bug

Para cada bug elegível (do board da vez), buscar em paralelo:

- `get_issue` com `includeRelations: true` — pega `relations` (blocks,
  blockedBy, relatedTo, duplicateOf) e `stateHistory` (há quanto tempo está
  parado no status atual).
- `list_comments` — histórico de discussão, tentativas de investigação já
  registradas, decisões técnicas.

Extrair da descrição: evidências anexadas (vídeo, print, log), passos de
reprodução, comportamento atual vs. esperado, cliente/contexto envolvido.

**Idade do bug parado**: calcular há quantos dias o bug está no status atual
usando `stateHistory` (última entrada sem `endedAt`). Isso alimenta a
avaliação de relevância no Passo 4.

---

## PASSO 3 — Verificar duplicidade

**Primeiro, sempre checar as relações nativas do Linear** (`relations.duplicateOf`,
`relations.relatedTo`) antes de qualquer heurística de texto — se o Linear já
sabe que é duplicata, não adivinhar.

Se não houver relação nativa, comparar contra os outros bugs elegíveis do
**mesmo lote e mesmo board** (não contra o histórico inteiro do time, e não
contra o outro board — comparação cross-board é o Passo 3C, não este
passo) por:

- mesmo sintoma raiz (ex: "Flow confirma agendamento mas não persiste na
  agenda" é o mesmo padrão de falha mesmo com clínica e paciente diferentes)
- mesma etapa do fluxo de agendamento
- mesmo comportamento atual descrito

Reportar como **possível duplicidade** (nunca "é duplicata") com um nível de
confiança qualitativo (alta / média / baixa) e a justificativa — ex: "mesmo
sintoma (confirmação sem persistência), clínicas diferentes, sem relação
nativa no Linear ainda". Duas issues sobre o mesmo bug em clínicas diferentes
não são o mesmo atendimento, mas podem ser a mesma causa raiz — sinalizar
isso como hipótese técnica, não como duplicidade de relato.

**Duplicidade não é limitada a pares.** Se 3 ou mais bugs do lote atual
compartilham o mesmo sinal forte de origem (ex: mesmo link de suporte,
mesmo `relatedTo` nativo em cadeia), agrupar todos em um único cluster no
painel (`IMP-A ↔ IMP-B ↔ IMP-C ↔ IMP-D`, ou `SUP-A ↔ SUP-B` no board do
Suporte) em vez de listar pares repetidos. Cada cluster leva seu próprio
nível de confiança e justificativa.

Nunca criar a relação de duplicidade no Linear — apenas sugerir.

---

## PASSO 3B — Identificar padrões temáticos (sem duplicidade)

Depois de resolver duplicidades, olhar o lote inteiro (do board da vez) em
busca de **grupos de bugs distintos que compartilham uma hipótese técnica
de causa raiz**, mesmo sem serem o mesmo relato. Isso é diferente de
duplicidade: são sintomas diferentes, geralmente em clínicas diferentes,
que provavelmente vêm da mesma falha de sistema (ex: "informação divergente
da base de conhecimento", "transferência indevida para atendimento
humano", "endereço incorreto informado ao paciente", "falha ao consultar
agenda por um convênio específico").

Para cada padrão encontrado com 2+ bugs, registrar: nome do padrão, lista de
issues, e uma frase explicando a hipótese técnica compartilhada e o que
distingue os casos entre si. Esta seção é sempre exibida no painel (Passo 9),
mesmo que só existam 1 ou 2 padrões na rodada — nunca omitir a seção por
inteiro.

---

## PASSO 3C — Checar regressão e sobreposição cross-team (incluindo o outro board desta skill)

Bugs de Flow — em qualquer um dos dois boards — costumam ter uma
contraparte já corrigida em outro time (`Team Delta` prefixo `DEL`,
`Team Epsilon` prefixo `EPS`, `Team Alpha` prefixo `ALP`, `Team Zeta`
prefixo `ZET`, `Team Beta` prefixo `BET`, entre outros), **e também no
outro board desta mesma skill** — um bug relatado no IMP Flow pode já
estar (ou vir a estar) reportado como chamado de suporte no Acme Suporte,
e vice-versa. Para cada bug novo ou alterado nesta rodada, rodar
`list_issues` (sem filtro de `team`, `includeArchived: true`) com 1-2
termos-chave do sintoma (ex: "convênio", "transfere atendimento humano",
"data de nascimento") e revisar os resultados de outros times **e do outro
board desta skill**:

- Se encontrar um ticket **já lançado/completado** (`statusType: completed`)
  com o mesmo sintoma, cuja data de conclusão é anterior à criação do bug
  atual → reportar como **possível regressão**, com os dois IDs, as datas,
  e uma frase pedindo investigação de por que o comportamento retornou.
  Só elevar para **regressão com alta confiança** quando houver evidência
  de que a correção lançada cobria de fato o mesmo componente e
  comportamento — semelhança de sintoma em texto mais status `completed`,
  sozinhos, nunca confirmam regressão.
- Se encontrar um ticket **ainda em aberto/andamento** em outro time (ou no
  outro board desta skill) com o mesmo sintoma → reportar como
  **hipótese** (não é regressão — nada foi lançado ainda), recomendando
  acompanhar o lançamento antes de abrir desenvolvimento duplicado. Se o
  achado for no outro board desta skill (Flow ↔ Suporte), deixar isso
  explícito na frase (ex: "possível mesmo caso do SUP-812, aberto no board
  de Suporte") — **isso é só um link informativo, nunca motivo para
  mesclar as duas issues em uma linha só do painel** (ver regra global).
- Se não encontrar nada relevante → registrar explicitamente que a busca
  cross-team não encontrou candidato para aquele bug (não deixar a ausência
  de resultado implícita).

Refazer esta busca cross-team a cada rodada, para todo bug elegível —
mesmo quando o conteúdo não mudou desde a rodada anterior (Passo 10). O
arquivo de estado (Passo 10) não grava achado de regressão/cross-team, só
a classificação (GUT, P0-P3, próxima ação etc.); não há de onde
reaproveitar um achado antigo sem refazer a busca.

Esta seção (**Regressão pendente**) é sempre exibida no painel (Passo 9),
mesmo quando vazia — nesse caso, declarar que nenhuma pendência de
regressão está aberta e por quê (resolvida, ou bug saiu do escopo).

---

## PASSO 4 — Avaliar relevância

Relevância aqui não é "o bug foi reproduzido" (isso é validação futura, fora
do escopo desta v1) — é "faz sentido continuar tratando isso como está
descrito?".

Classificar cada bug em uma das situações, sempre com justificativa:

- **Aplicável** — nada na issue ou no contexto sugere que o fluxo mudou;
  segue válido como está descrito.
- **Possivelmente obsoleto** — a issue descreve um fluxo, tela ou
  comportamento que parece ter sido alterado ou substituído desde a
  abertura (baseado em comentários, ou em quanto tempo se passou sem
  qualquer movimentação — usar a idade calculada no Passo 2 como sinal, não
  como prova).
- **Não é possível avaliar** — informação insuficiente na issue para decidir.

Nunca marcar como "obsoleto" apenas por tempo parado. Tempo parado é sinal
de que precisa de validação, não de que o problema sumiu sozinho.

**Se houver `automated_test` no arquivo de estado do board** (ver "Contexto
do ambiente" — hoje só existe para o Flow), usar o veredito como mais um
insumo rastreável, nunca decisivo por si só: `reproduziu` reforça
"Aplicável" com evidência automatizada recente; `nao_reproduziu_nesta_rodada`
NUNCA vira "obsoleto" ou "resolvido" automaticamente — é uma execução com
dado genérico, não prova de correção (mesmo alerta da regra global de nunca
assumir resolvido); `inconclusivo` não move a classificação em nenhuma
direção. Sempre citar o veredito e a data do teste ao lado da justificativa,
nunca em vez dela.

---

## PASSO 5 — Avaliar impacto e risco

Mesma estrutura usada pela `qa-test-architect` para consistência entre as
skills do Acme Flow, aplicada igualmente aos dois boards:

**Impacto** — descrever objetivamente a partir da issue:
- Usuários/clínicas afetadas (quantas, ou "não é possível estimar")
- Fluxo afetado (qual etapa do agendamento/atendimento)
- Existe workaround conhecido? (ex: SUP reagenda manualmente)
- Impacto no negócio (paciente não é atendido, clínica perde a consulta,
  retrabalho operacional, risco de queixa do cliente)

**Risco** — classificar `Alto` / `Médio` / `Baixo` com justificativa em cada
fator, usando a régua de `references/priority-matrix.md` (seção "Risco —
Alto / Médio / Baixo"):
- Risco de negócio (fluxos críticos, faturamento, dados do cliente)
- Risco operacional (retrabalho do time de suporte)
- Risco de regressão (chance de o mesmo padrão aparecer em outros fluxos)
- Risco de integração (dependência de sistemas externos — agenda, CRM)

Regra herdada do `priority-matrix.md`: nunca elevar risco por título
alarmante, urgência marcada pelo criador da issue, ou volume de comentários.
Basear-se no que a issue e o histórico realmente descrevem.

---

## PASSO 5B — Reincidência por clínica

Depois de avaliar impacto e risco de todos os bugs do lote (do board da
vez), contar quantos bugs citam cada clínica/cliente (pelo nome/ID
explícito na descrição, ou por hipótese de mesmo link de suporte já
registrada no Passo 3). Ordenar do maior para o menor.

Reportar no painel (Passo 9) a clínica com mais bugs em destaque — quantidade
e percentual do total do lote, lista de issues, e se a contagem inclui
hipóteses de mesmo link de suporte (não só menções explícitas). Listar em
seguida o 2º e 3º lugar (com empates). Esta seção é sempre exibida, mesmo
que nenhuma clínica se repita — nesse caso, declarar isso.

**No board Acme Suporte, isso é um sinal diferente da label
`Acionamentos N`.** `Acionamentos N` é quantas vezes aquele chamado
específico já foi reportado (uma issue, um número) — é exibido por issue
na tabela (Passo 9), não somado aqui. Este passo (5B) é sobre quantas
**issues diferentes** do lote citam a mesma clínica — não confundir os
dois números nem tentar somá-los.

---

## PASSO 5C — Hipótese de causa

Esta skill não tem acesso ao trace real de execução do agente (quais tools
foram chamadas, o que cada uma retornou), não consulta o banco de produção
para confirmar a configuração real de uma clínica (grade, convênio, catálogo,
endereço) e não assiste aos vídeos anexados nas issues — só lê texto e
metadados (descrição, comentários, `automated_test`). Por isso, a hipótese de
causa é sempre uma leitura probabilística a partir do que a issue e os
comentários descrevem, **nunca um diagnóstico** — e precisa vir sempre com o
sinal textual em que se baseia. Isso vale para bugs dos dois boards.

Classificar cada bug em exatamente uma destas categorias, com justificativa:

- **Alucinação / desvio de prompt** — o agente afirmou algo sem
  fundamento em nenhuma tool estruturada nem na base de conhecimento (ex:
  confirma especialidade, procedimento, convênio ou forma de pagamento que a
  base de conhecimento ou as tools não sustentam). Sinal característico: a
  issue ou os comentários indicam que a resposta do agente diverge do que
  está de fato configurado/documentado, sem menção a erro de sistema.
- **Dado de configuração/produção da clínica** — o comportamento relatado é
  plausivelmente consequência de um cadastro desatualizado ou incorreto
  daquela clínica específica (grade, convênio, endereço, valor), não de uma
  falha do agente em seguir uma regra ou tool. Sinal característico: a issue
  não indica erro de sistema nem contradição com uma regra geral — é uma
  discrepância que só aparece ao comparar com o cadastro real daquela
  unidade.
- **Bug de integração/código** — falha técnica explícita: mensagem de erro
  do sistema, `action` retornada sem a tool obrigatória correspondente, ou
  comportamento que um guardrail documentado em `agent-rules.md` (ver "Contexto do ambiente")
  deveria ter impedido (ex: confirmação sem persistência, falha ao consultar
  agenda, validação de data incorreta). Sinal característico: erro relatado
  literalmente na issue, ou divergência de uma regra/guardrail de código
  documentado.
- **Comportamento correto (divergência de expectativa)** — o que a issue
  descreve como bug é, na verdade, o comportamento correto segundo
  `agent-rules.md` (ver "Contexto do ambiente") ou `docs/agentes/*.md`; a expectativa de quem
  relatou está desalinhada com a regra documentada. Mesmo critério já usado
  pelo `bug-validator` (Passo 3) para resolver ambiguidade — se este bug
  também for processado por aquela skill, citar a mesma divergência sem
  reavaliar do zero.
- **Não determinável** — não há sinal textual suficiente (sem trecho da
  resposta do agente, sem indicação de qual tool foi ou não chamada, sem
  menção a erro de sistema) para preferir uma das quatro categorias acima.
  Esta é a categoria default sempre que faltar esse sinal — nunca forçar uma
  das outras quatro sem base concreta.

**Se houver `automated_test` no arquivo de estado do board para o bug**, ler a
`justification` do `BehaviorJudge` em cada `run` — frequentemente ela contém
o sinal mais concreto disponível (ex: "o chatbot não identificou o CPF como
existente porque considerou o formato inválido" aponta para bug de
integração/validação, não alucinação). Priorizar esse texto como base da
classificação quando existir, citando-o. Um veredito `reproduziu` reforça que
o comportamento é real e reproduzível, mas **não** por si só distingue entre
as quatro categorias — só a `justification`, quando presente, ajuda nisso.
(No Suporte, esse campo normalmente ainda não existe — ver "Contexto do
ambiente" — a classificação segue só com a issue e os comentários.)

Sempre citar, por bug: categoria escolhida, confiança qualitativa (alta /
média / baixa) e o trecho ou sinal específico da issue/comentário/
`automated_test` que sustenta a escolha. Nunca omitir a categoria "não
determinável" por parecer uma resposta fraca — ela é a resposta correta
quando o sinal realmente não existe.

---

## PASSO 6 — Sugerir prioridade (GUT e P0-P3, independentes)

Ler `references/priority-matrix.md` antes deste passo.

**GUT**: atribuir Gravidade, Urgência e Tendência de 1 a 5 cada, com uma
frase de justificativa por fator. Calcular `score = G × U × T`. Indicar o
label `GUT <score>` mais próximo **dentre os que foram confirmados na
busca do Passo 1** para aquele board — nunca supor um valor que não
apareceu nessa lista (Flow e Suporte usam a mesma régua de labels GUT, mas
cada time tem seu próprio conjunto de labels aplicadas). Se o bug já tiver
uma label GUT aplicada, mostrar a atual ao lado da sugerida.

**P0-P3**: classificar independentemente segundo a matriz de
`references/priority-matrix.md` — **a mesma matriz para os dois boards**
(decisão explícita: não inventar uma régua P0-P3 separada para o Suporte).
Em caso de dúvida entre duas prioridades, escolher a **menos urgente**
(ex.: P2 em vez de P1 — P0 é a mais crítica, não a "menor") e explicitar
a incerteza.

Mostrar os dois lado a lado no painel, sem tentar fazer um concordar com o
outro — são leituras diferentes e podem divergir legitimamente.

**Só no board Acme Suporte**: se a issue já tiver uma label de severidade
própria do time (`ALTO` / `MÉDIO` / `BAIXO` / `PRIORIZADO`) e/ou uma label
`Acionamentos N`, mostrar as duas como colunas informativas adicionais na
tabela (Passo 9), ao lado do GUT e do P0-P3 — nunca substituindo nenhuma
das duas réguas sugeridas, e nunca tentando reconciliar a severidade do
time com o P0-P3 sugerido por esta skill.

---

## PASSO 7 — Definir próxima ação

Uma única ação principal por bug, escolhida entre:

- 🟢 **Priorizar correção** — impacto e risco claros, informação suficiente,
  não há duplicidade nem dúvida de relevância.
- 🟡 **Validar reprodução** — aplicável mas sem evidência recente o
  suficiente para confirmar que ainda ocorre.
- 🟠 **Solicitar informações** — falta informação crítica para qualquer
  classificação confiável (ex: sem evidência, sem passos de reprodução).
- 🔵 **Possível duplicidade** — ver Passo 3.
- ⚪ **Possivelmente obsoleto** — ver Passo 4.

**Quando mais de uma condição se aplicar ao mesmo bug**, usar esta ordem de
precedência (da mais alta para a mais baixa) para decidir a ação principal,
e mencionar no racional do bug quais outras condições também se aplicavam:

1. 🟠 **Solicitar informações** — se faltar informação crítica para
   qualquer uma das outras classificações, isso vem primeiro: sem essa
   informação, as demais leituras (duplicidade, relevância, impacto, risco)
   não são confiáveis.
2. 🔵 **Possível duplicidade** — se houver informação suficiente e a
   suspeita de duplicidade for de confiança média ou alta.
3. ⚪ **Possivelmente obsoleto** — se não for possível duplicidade e a
   relevância (Passo 4) apontar para obsolescência.
4. 🟡 **Validar reprodução** — se for aplicável mas faltar evidência recente
   de que o bug ainda ocorre.
5. 🟢 **Priorizar correção** — quando nenhuma das condições acima se
   aplicar.

Se houver `automated_test.verdict: "reproduziu"` com evidência recente, isso
pesa a favor de mover o bug do item 4 para o item 5 desta lista (🟢
**Priorizar correção** em vez de 🟡 **Validar reprodução**) — a validação já
foi feita pela automação. Um veredito `nao_reproduziu_nesta_rodada` ou
`inconclusivo` **não** é motivo para tirar o bug do item 4 por conta
própria — continua precisando de validação, agora com uma evidência
adicional (e seu alerta) anexada ao racional, não uma conclusão substituindo
a próxima ação. (No Suporte, esse campo normalmente ainda não existe — ver
"Contexto do ambiente" — essa regra raramente se aplica lá.)

---

## PASSO 8 — Informações faltantes e decisão recomendada

Listar objetivamente o que falta para fechar a análise com mais confiança
(ex: "sem vídeo de evidência", "sem retorno do time de SUP sobre se ainda
ocorre"). Se não faltar nada relevante, declarar isso.

Fechar com uma frase curta e acionável — a leitura executiva do bug.

**Confiança da análise** por bug: `high` / `medium` / `low`, mesma escala
usada pelo `product-doc-analyzer`.

---

## PASSO 9 — Gerar o painel

Este é o formato de entrega — **não texto solto no chat**. Consultar a
skill `dataviz` antes de montar qualquer elemento visual (cores, badges,
tabela) para manter consistência visual. **Um painel por board — nunca
combinar Flow e Suporte no mesmo HTML** (ver regra global).

Seguir a especificação abaixo — estilo já validado com a usuária (nunca
reabrir essa discussão) e as 8 seções do painel, sempre nesta ordem,
sempre todas presentes.

**Quando o bug tiver `automated_test` em `state.json`/`state-suporte.json`**,
refletir isso na tabela via o badge "teste auto" na célula do Issue, e
mencionar o veredito por extenso (nunca só a cor) na coluna Nota, incluindo
— sempre que o veredito for `nao_reproduziu_nesta_rodada` — o alerta de que
é evidência de uma execução com dado genérico, não prova de correção. Esta
skill nunca escreve, recalcula ou infere esse campo; só exibe o que o
`bug-repro-tracker` já gravou (hoje, só para o board IMP Flow).

Para bugs marcados "sem mudança desde {data}" no Passo 10, usar os valores
já cacheados no `state.json`/`state-suporte.json` (GUT, P0-P3, próxima
ação, confiança, hipótese de causa) para preencher a linha desses bugs na
tabela — nunca inventar ou deixar em branco um valor que não foi
reprocessado nesta rodada.

Publicar com o `Artifact`, atualizando o painel daquele board (URL fixa
em "Contexto do ambiente"), para que cada rodada atualize o mesmo painel
e os dois painéis nunca se sobrescrevam. Se a publicação falhar, entregar
o HTML pelo chat e avisar.

### Especificação do painel

Estilo já validado com a usuária — não reabrir a discussão; copiar do
painel publicado do board (ler com `Artifact` `action: "read"`) e trocar só
o conteúdo.

- Tema claro fixo, fundo `#F6F4EF`, cartões brancos com borda `#E4E0D6`.
  Fontes do Google Fonts: IBM Plex Sans (títulos), Source Sans 3 (texto),
  IBM Plex Mono (IDs e números). Largura máxima 1180px, gutter de 16px,
  tabela com rolagem horizontal no celular.
- Tokens de cor (`:root`): accent `#0F6E63`; crit `#B23A1B` (regressão);
  warn `#A9670A` (hipótese); pattern `#5B4B93` (padrão/hipótese);
  core `#0E6FA0` (duplicidade e clínica); P0 `#F8DCD4`, P1 `#FBE7D4`,
  P2 `#FBF0DD`, P3 `#ECEAE2` (fundos dos selos P).
- Cor nunca carrega significado sozinha: todo selo, pílula e badge também
  tem o texto. Texto sempre na cor de tinta (`#1D2321`), a cor fica no fundo.

**Cabeçalho**
- Sobretítulo: `bug-backlog-analyzer · somente leitura · board IMP Flow` (ou `board Suporte`).
- Título: "Backlog de bugs — Time IMP Flow" / "Backlog de bugs — Suporte (sub-time Bugs)".
- Linha de escopo: data da rodada, time, status cobertos, filtro de label
  e total de bugs, terminando em "Este painel cobre só este board."
- Duas notas menores: (1) o que mudou desde a rodada anterior — novos,
  que saíram do escopo, que mudaram por sinal externo (fix lançado em
  outro time), e se a busca cross-team foi refeita; (2) se o arquivo de
  estado foi lido e gravado, e se algum valor veio do cache.

**Seções, sempre nesta ordem e sempre presentes** (vazia → dizer por quê):
1. **Próxima ação — contagem**: 5 cartões (🟢 Priorizar correção,
   🟡 Validar reprodução, 🟠 Solicitar informações, 🔵 Possível
   duplicidade, ⚪ Possivelmente obsoleto). Se houver `automated_test`,
   faixa 🧪 abaixo com quantidade, IDs, veredito e data.
2. **Possíveis duplicidades**: um cartão por par ou cluster (`A ↔ B ↔ C`),
   pílula com a confiança e uma frase de justificativa.
3. **Regressão pendente / cross-board**: cartão vermelho com pílula
   "possível regressão" (fix concluído antes do relato); cartão roxo com
   pílula "hipótese", "hipótese — fix lançado", "hipótese — área alterada"
   ou "hipótese — regra de produto". Fechar com um cartão cinza listando os
   bugs sem candidato cross-team.
4. **Padrões temáticos**: um cartão por padrão — IDs, nome em negrito e uma
   frase com a hipótese comum.
5. **Clínica com maior reincidência**: quantidade, % do lote, IDs, e
   menção cross-board entre parênteses; no Suporte, lembrar que é
   independente de `Acionamentos`.
6. **Possivelmente obsoletos**: uma linha ("N de M." + motivo).
7. **Bugs do backlog — ordenado por GUT sugerido**: ordem GUT
   decrescente; empate → P0-P3, depois ID.
8. **Rodapé**: somente leitura; GUT e P0-P3 independentes e label
   aplicada mostrada como "real:"; no Suporte, Severidade e Acionamentos
   só informativas; hipótese de causa nunca é diagnóstico; se as fontes do
   Passo 5C foram consultadas; nome do painel do outro board.

**Colunas da tabela**
- Flow: Issue · Ação · P0-P3 · GUT · Hipótese de causa · Conf. · Nota
- Suporte: Issue · Ação · P0-P3 · GUT · Severidade · Acion. · Hipótese de causa · Conf. · Nota

Células:
- Issue: link para o Linear + badges `novo`, `mudou` e `teste auto`.
- Ação: rótulo curto com emoji ("🟢 Priorizar", "🟡 Validar reprodução",
  "🟠 Solicitar info", "🔵 Possível duplicidade", "⚪ Possivelmente obsoleto").
- GUT: score sugerido; embaixo, "real: N" se o bug já tiver label GUT.
- Hipótese de causa: ⚙️ Bug de integração · 🌀 Alucinação · 🗂️ Dado de
  config. · ✅ Comportamento correto · ❔ Não determinável, seguida da
  confiança **da hipótese** entre parênteses.
- Conf.: confiança **da análise** (alta/média/baixa, com bolinha
  verde/âmbar/vermelha).
- Nota: até ~200 caracteres — clínica e sintoma, vínculo cross-team ou
  cross-board e, se houver, o veredito do teste automatizado por extenso.
  Quando a ação mudou desde a rodada anterior, dizer de onde para onde e por quê.

**Publicação**: atualizar o painel do board com `Artifact` (`url` do
painel na tabela do Contexto do ambiente), nunca criar outro. Se a
publicação falhar, entregar o HTML pelo chat e avisar.

**Canvas (Passo 11)**: mesmo conteúdo em Markdown de canvas, nesta ordem:
título fixo; parágrafo com rodada, escopo, delta e link "abrir painel";
callout de somente leitura e status do estado; Próxima ação (lista, com a
linha 🧪); Possíveis duplicidades; Regressão pendente / cross-board;
Padrões temáticos; Clínica com maior reincidência; tabela (Flow: Issue ·
Ação · P · GUT · Causa · Conf. · Nota; Suporte com Sev. e Acion. depois do
GUT); linha final de obsoletos. GUT com label aplicada diferente aparece
como "100 (GUT 1)".

---

## PASSO 10 — Atualizar o arquivo de estado

Para cada bug analisado, gravar no arquivo de estado **daquele board**
(`state.json` para IMP Flow, `state-suporte.json` para Acme Suporte — ver
"Contexto do ambiente"; nunca gravar issues dos dois boards no mesmo
arquivo) **o resultado completo da classificação** (não só a próxima ação)
— isso é o que permite ao Passo 9 preencher o painel de um bug "sem
mudança" sem reprocessar nada:

O formato exato está logo abaixo: objeto por issue, versionamento que
entra no critério de "sem mudança", regra de nunca remover issue
(`in_scope: false`), valores fixos de `cause_hypothesis.category` e merge
que preserva `automated_test`.

Se o dispositivo/arquivo de estado não estiver acessível nesta rodada (ver
"Contexto do ambiente"), seguir sem gravar o estado e avisar isso
claramente no fechamento da análise — nunca interromper o painel por causa
disso.

### Formato do arquivo de estado

```json
{
  "analysis_schema_version": 2,
  "rules_version": "2026-09-02",
  "issues": {
    "IMP-85": { ...objeto por issue... }
  }
}
```

Objeto por issue (campos gravados por esta skill):

| Campo | Valor |
|---|---|
| `last_analyzed` | ISO 8601 UTC da rodada |
| `status_at_analysis` | nome do status no Linear |
| `comment_count_at_analysis` | inteiro |
| `updated_at_at_analysis` | `updatedAt` da issue |
| `in_scope` | `true` / `false` |
| `next_action` | `"Priorizar correção"`, `"Validar reprodução"`, `"Solicitar informações"`, `"Possível duplicidade"` ou `"Possivelmente obsoleto"` (sem emoji) |
| `gut` | `{ "g", "u", "t", "score", "label_suggested": "GUT 48", "label_current": "GUT 125" ou null }` |
| `p0_p3` | `"P0"`…`"P3"` |
| `confidence` | `"high"` / `"medium"` / `"low"` |
| `impact_summary`, `risk_summary`, `note` | texto curto |
| `missing_info` | lista de textos (vazia se nada faltar) |
| `cause_hypothesis` | `{ "category", "confidence", "signal" }` |
| `possible_duplicate_of`, `duplicate_confidence` | ID e `"alta"`/`"média"`/`"baixa"`, só quando houver |
| `team_severity`, `acionamentos` | só no Suporte: label `IMPACTO` (ou null) e número (ou null) |

`cause_hypothesis.category` aceita só: `alucinacao`, `dado_configuracao`,
`bug_integracao`, `comportamento_correto`, `nao_determinavel`.
`cause_hypothesis.confidence` usa `high`/`medium`/`low`.

**"Sem mudança desde {data}"** — reaproveitar os valores gravados só se
tudo bater: mesmo `updated_at_at_analysis`, mesmo
`comment_count_at_analysis`, mesmo `status_at_analysis`, e o arquivo tiver
o mesmo `analysis_schema_version` e `rules_version` desta versão da skill.
Faltando versão no arquivo, reprocessar tudo. Ao mudar uma regra de
classificação desta skill, atualizar `rules_version` (data da mudança). A
busca cross-team do Passo 3C é refeita mesmo quando não houve mudança.

**Nunca remover uma issue.** Se saiu do escopo, gravar `in_scope: false`,
o status atual e uma `note` "Saiu do escopo em dd/mm (status: X)",
mantendo os demais campos. Valores antigos como `"Duplicidade confirmada —
mesclado em IMP-X"` em `next_action` ficam como estão.

**Gravar por merge, nunca sobrescrevendo o arquivo inteiro.** Ler o
arquivo, atualizar só os campos acima de cada issue e manter qualquer outra
chave. Em especial: `automated_test` (gravado pelo `bug-repro-tracker`) e
`ct_status` (gravado na análise de escape) nunca são alterados nem apagados
por esta skill. Gravar só no arquivo do board da vez.

---

## PASSO 11 — Publicar no Slack

Depois que os artifacts (Passo 9) e os arquivos de estado (Passo 10) dos
boards executados nesta rodada estiverem atualizados, publicar somente os
canvases desses boards:

1. Para cada board que rodou, montar um resumo do painel em
   Canvas-flavored Markdown (cabeçalho, contagem por próxima ação,
   duplicidades, regressão/cross-board, padrões temáticos, reincidência,
   obsoletos, e a tabela completa ordenada por GUT — mesmo conteúdo do
   painel HTML, adaptado pra Markdown de canvas) e link para o artifact
   completo (cores, layout) no topo.
2. Atualizar o canvas correspondente (ver "Contexto do ambiente → Slack"
   pelos `canvas_id`) via `slack_update_canvas`, substituindo as seções
   pelo conteúdo novo — nunca criar canvas novo, nunca deixar o título do
   canvas mudar entre rodadas ("Bugs - Implantação" / "Bugs - Suporte").
3. Enviar **uma mensagem** no grupo (`channel_id` `<SLACK_CHANNEL_ID>`) linkando
   os canvases atualizados desta rodada, deixando explícito que são
   reports separados (nunca "o report" no singular quando os dois
   rodaram). Se só um board rodou nesta conversa, mandar só o link
   daquele board, sem inventar ou reenviar o do outro board sem necessidade.
4. Os dois canvases (e a mensagem) **nunca combinam issues dos dois
   boards** — mesma regra global dos artifacts.

Fora da rotina semanal agendada, publicar no Slack é uma ação que envia
mensagem em nome da usuária — pedir confirmação antes de enviar, a menos
que a própria rodada seja a execução do scheduled task semanal (ver
"Contexto do ambiente → Slack"), caso em que a autorização já foi dada.

---

## Serviço fora do ar

Se uma chamada ao Linear, ao Slack ou ao computador da usuária falhar (erro, timeout, sem
conexão):
1. Tentar de novo **uma vez**, cerca de 1 minuto depois.
2. Se falhar de novo, **não travar**: pular só o que depende daquele serviço e seguir com o resto.
3. Nunca inventar dado para cobrir a falha.
4. No fechamento, listar o que não foi feito e por quê (serviço, passo, mensagem de erro).
5. Em execução agendada (ninguém olhando), mandar também uma DM para a Júlia no Slack
   (user_id `<SLACK_USER_ID>`) com esse resumo — a não ser que o próprio Slack seja o serviço fora do ar.

Na prática, por board:
- **Linear fora**: sem dados, não há painel daquele board nesta rodada — não publicar painel
  nem canvas com dados velhos como se fossem novos.
- **Computador fora**: seguir sem estado (Passo 10), como já previsto.
- **Slack fora**: painéis e estado são atualizados normalmente; canvas e mensagem ficam para
  a usuária, e o fechamento diz isso.

---

## Fora de escopo desta v1 (propositalmente, nos dois boards)

- Tentar reproduzir o bug (Playwright ou manual), gerar cenários de teste ou
  rodar qualquer automação — isso é feito pelas skills `bug-validator`
  (fase 2, gera o `suite.txt`) e `bug-repro-tracker` (fase 3, lê os
  relatórios e grava `automated_test` em `state.json`), hoje só cobrindo o
  board IMP Flow. Esta skill só exibe o que essas duas já registraram —
  nunca gera nem infere reprodução por conta própria.
- Criar labels, comentários, relações ou mudar status no Linear.
- Fechar ou arquivar qualquer issue.
- Combinar os dois boards em um único relatório, tabela ou arquivo de
  estado — ver regra global.

Essas ações só entram depois que esta v1 rodar algumas vezes e a usuária
validar que as classificações fazem sentido.
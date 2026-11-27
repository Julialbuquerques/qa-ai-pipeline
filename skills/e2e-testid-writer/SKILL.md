---
name: "e2e-testid-writer"
description: "Insere data-testid nas telas do Acme Flow (front do acme) para os CTs marcados Automação de uma issue em Ready to Test, via robô .testid-auto (PR), e trava a automação até chegarem ao alpha."
---

# Alpha — data-testid para automação

As features normalmente chegam sem `data-testid`. Esta skill descobre quais elementos os CTs de
automação precisam, abre o PR só com os `data-testid` que faltam (robô `~/repos/.testid-auto`) e
mantém o registro que trava a automação até tudo estar no alpha. Autorizado por Júlia Albuquerque
(QA) em 25/11/2026. Roda na tarefa agendada de Ready to Test ou quando pedirem "coloca os data-testid
da BET-XXXX".

---

## ⛔ Limites

- **Só atributos `data-testid`** em templates HTML das telas do Flow (`client/views/whatsapp`, `crm`,
  `flow-follow-up`, `chat-*`, `whatsapp-*`, `flow-*`). O robô recusa qualquer outra coisa (linha nova,
  JS, arquivo novo, `data-testid` existente alterado). Nunca tentar contornar.
- **Nunca** mexer no PR da feature, dar push, rodar git que escreve, nem subir o ambiente local (a
  tarefa roda sem ninguém para aprovar o login da AWS).
- O código do produto é lido só para consulta (regras da `leitor-pr`).
- Elemento que só dá para marcar em JS/diretiva com template inline, ou fora das telas do Flow: não
  marcar; listar como "fora do alcance do robô" no comentário para o dev.

## Passo 0 — Pré-checagem

1. `$HOME/mnt/repos/.testid-auto/status.txt`: `fetch=ok` e `fim` com menos de 2h. Senão, parar e
   registrar (DM para a Júlia no máximo 1 vez por dia: robô de data-testid parado).
2. A issue é **feature** (bug não tem CT de automação) e a sub-issue `[QA]` tem CTs do 📁 Repositório
   marcados `Automação`. Sem CT de automação → nada a fazer.
3. PRs da issue no repositório `acme/acme` (anexos do Linear). Sem PR no `acme` → o front não
   mudou: verificar só se os elementos já têm `data-testid` (Passo 2) e registrar.

## Passo 1 — Base do PR

- PR da feature **aberto** → base = branch da feature (`gitBranchName`, ex. `bet-1419`). O
  `data-testid` entra junto com a feature.
- PR da feature **mergeado** → base = `develop`.
- Ler os templates **sempre** do clone do robô: `git -C $HOME/mnt/repos/.testid-auto/acme show
  origin/<base>:<arquivo>` (é contra essa versão que o robô confere linha a linha).

## Passo 2 — Mapear CT → elemento → data-testid

Para cada CT `Automação`: listar os elementos que o teste vai tocar ou verificar (botões, campos,
listas e itens, abas, modais, mensagens, estados vazio/erro/carregando), a partir dos passos e do
resultado esperado. Localizar o template de cada um (arquivos do PR + `git grep` por texto/label).

- Já tem `data-testid` → registrar o existente.
- Não tem → propor um, no padrão da própria tela: kebab-case, prefixo pelo tipo (`button-`,
  `input-`, `select-`, `checkbox-`, `tab-`, `modal-`, `list-`, `item-`, `text-`, `badge-`,
  `empty-state-`, `error-state-`), contexto e elemento; item repetido leva sufixo dinâmico
  `-{{ expressão }}` (ex.: `conversation-item-{{ chat.id }}`). Nunca reaproveitar um valor já usado
  em outro elemento da mesma tela.
- Preferir 1 atributo por elemento necessário — nada de marcar a tela inteira "por garantia".

## Passo 3 — Pedido ao robô

Em `$HOME/mnt/repos/.testid-auto/pedidos/<KEY>-<AAAAMMDDHHMM>/` (formato no `LEIA-ME.md`):
`branch.txt` = `<key minúsculo>-testid`; `base.txt` = base do Passo 1; `novo/<arquivo>` (arquivo
inteiro, escrito por script de troca exata, nunca redigitado); `commits.txt` = um commit por arquivo
`chore(flow): add data-testid to <tela> (<KEY>)`; `pr_titulo.txt` = `chore(flow): add data-testid for
QA automation (<KEY>)`; `pr.md` = Linear, tabela CT → elemento → `data-testid` → arquivo, e "só
atributos, sem mudança de comportamento"; `pronto` por último. Esperar `feito/<ID>/resultado.txt`
(≤ 3 min). `rejeitado` → corrigir dentro das regras e reenviar uma vez; persistiu → relatar.

## Passo 4 — Registro (é ele que trava a automação)

Gravar `$HOME/mnt/repos/.testid-auto/necessarios/<KEY>.txt`, uma linha por elemento:
`CTxx<TAB>data-testid exatamente como está no template<TAB>arquivo<TAB>existente|novo<TAB>PR`.
Inclui os que já existiam. Reescrever o arquivo inteiro a cada atualização.

## Passo 5 — Linear

Comentário novo na sub-issue `[QA]` (nunca na principal, nunca editar antigo):
`🧷 data-testid para automação — [data]` com a tabela do registro, o link do PR, a base, e os itens
"fora do alcance do robô". Em comentário separado, mencionar o dev (assignee da issue principal; se
vazio, autor dos commits do PR) com `@displayName`: "Pode aceitar o PR [link] (só data-testid) e
subir em dev@alpha? A automação dos CTs aguarda isso." Sem nada novo a marcar → só o primeiro
comentário, sem menção.

## Passo 6 — Idempotência

Já existe `necessarios/<KEY>.txt` e o PR do robô está aberto: só refazer se os CTs `Automação`
mudaram ou houve commit novo na feature (o novo pedido vai para a mesma branch e vira
`pr_atualizado`).

## Trava — "data-testid no alpha?" (usada pela `e2e-automation-cowork` e pela tarefa agendada)

Para cada linha de `necessarios/<KEY>.txt`:
`git -C $HOME/mnt/repos/acme grep -qF 'data-testid="<valor>"' origin/dev@alpha -- client/views`
(clone de leitura, atualizado de 30 em 30 min). Todas presentes → **liberado**. Faltando alguma →
**aguardando data-testid no alpha**: não automatizar; informar quais faltam.

**Aviso:** PR do robô da issue ainda não está no alpha **há mais de 1 dia útil** (desde o `inicio=` do
`resultado.txt`) → DM para a Júlia (user_id `<SLACK_USER_ID>`), no máximo uma por issue por dia:
"⏳ data-testid da [KEY] aguardando há [N] dia(s) útil(eis): [link do PR] — a automação está parada
até subir em dev@alpha." Controle do "uma por dia" em `necessarios/<KEY>.aviso` (data).
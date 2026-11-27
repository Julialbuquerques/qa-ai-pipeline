---
name: "bug-repro-tracker"
description: "Lê os relatórios do whatsapp-qa-agent depois da suíte do bug-validator e registra no state.json, por bug, se reproduziu ou não; comenta só na sub-issue \"Cenário de testes - Bug\". Fase 3 do fluxo IMP Flow."
---

# Bug Repro Tracker — Acme Flow (fase 3 do bug backlog)

Lê os relatórios JSON que o `whatsapp-qa-agent` salva em `reports/` depois de
rodar um `suite.txt` gerado pelo `bug-validator`, casa cada relatório ao bug
correto, e registra o resultado no `state.json` do `bug-backlog-analyzer`.
Fecha o ciclo: fase 1 analisa, fase 2 gera o teste, fase 3 lê o resultado.

Esta skill não roda nada — a suíte já foi executada pela usuária. O trabalho
aqui é só leitura, correspondência e registro.

---

## ⚠️ REGRAS GLOBAIS

**Nenhuma alteração é feita na issue principal do bug no Linear, e nenhum
bug é fechado, resolvido ou reclassificado automaticamente.** Esta skill
escreve no `state.json` local (a mesma régua de estado do
`bug-backlog-analyzer`) e gera um relatório para a usuária ler. A decisão
sobre o que fazer com cada resultado é sempre humana.

**A única escrita no Linear permitida é um comentário na sub-issue "Cenário
de testes - Bug" já existente daquele bug** (a mesma sub-issue que o
`bug-validator` cria/reaproveita na fase 2) — nunca na issue principal, nunca
em outro lugar. Regras dessa escrita:
- **Só comentar se a sub-issue já existir.** Se o bug tiver resultado de
  teste mas não tiver essa sub-issue (ex: a suíte foi rodada sem passar pelo
  `bug-validator` antes, ou a sub-issue foi apagada), **não criar a
  sub-issue aqui** — isso é responsabilidade exclusiva do `bug-validator`.
  Marcar esse bug na seção "sem sub-issue no Linear" do relatório final
  (Passo 7) e seguir sem travar o restante do processamento.
- **Sempre um comentário novo, nunca editar ou apagar um comentário
  anterior.** O objetivo é ter uma linha do tempo cronológica de execuções
  na própria sub-issue — cada rodada da suíte que produzir um veredito para
  aquele bug gera um comentário adicional, mesmo que o veredito repita o da
  rodada anterior.
- Isso não muda o fato de que o `state.json` continua sendo a fonte que o
  `bug-backlog-analyzer` lê para exibir `automated_test` no painel — o
  comentário no Linear é adicional (para quem está direto na issue), não um
  substituto do registro em `state.json` (Passo 5).

**Um veredito "não reproduziu" é evidência de UMA execução, não prova de
correção.** Os cenários do `bug-validator` costumam usar dados genéricos
("um profissional específico", "um convênio específico") porque os dados
reais do relato não existem no ambiente de teste — a IA paciente escolhe algo
concreto por conta própria, que pode não corresponder exatamente à condição
que expõe o bug. Por isso, todo veredito "não reproduziu" no relatório final
vem acompanhado desse alerta, nunca apresentado como "bug corrigido".

**A correspondência entre relatório e bug é sempre por texto exato do
`espera`, nunca por aproximação.** O relatório do `whatsapp-qa-agent` não
guarda a chave da issue nem o texto do `cenario` — o único campo preservado
literalmente do `suite.txt` é `summary.expected_behavior` (o texto de
`espera:`). Ver `references/report-schema.md` para os detalhes. Se, depois de
normalizar espaços, o texto não bater com nenhum `espera` conhecido, o
relatório fica na lista de "não correspondido" — nunca advinhar por
similaridade.

**O veredito do `BehaviorJudge` é invertido em relação ao que se costuma
pensar de "bug":** `passed: true` significa que o comportamento CORRETO foi
observado (o bug não reproduziu nessa execução); `passed: false` significa
que o comportamento incorreto ocorreu (o bug reproduziu), e a justificativa
do juiz é a evidência. Essa inversão existe porque `espera` sempre descreve o
comportamento correto (regra do `bug-validator`) — nunca o bug.

---

## Contexto do ambiente

- **Entrada**: o `suite.txt` que foi de fato usado na execução (pode ter sido
  editado pela usuária para substituir os dados genéricos — isso é esperado e
  correto) e a pasta `reports/` do mesmo projeto `whatsapp-qa-agent`, com um
  ou mais arquivos `report_<timestamp>_<slug>.json`.
- **Formato do relatório reativo**: ver `references/report-schema.md`. Os
  campos relevantes são `summary.expected_behavior`, `summary.behavior_verdict
  .passed`, `summary.behavior_verdict.justification`, `summary.goal_achieved`,
  `summary.finish_reason`, `summary.generated_at`. Relatórios de RAG/imagem
  (identificáveis por terem `results` em vez de `exchanges`, ou por não terem
  `summary.expected_behavior`) são ignorados — não fazem parte deste fluxo.
- **Saída registrada em**: `state.json` do `bug-backlog-analyzer`, no computador da
  usuária, em `~/Documents/acme-hub/product-docs/private/bug-backlog-analyzer/state.json`.
  Acessar pelo shell do computador (`device_bash`), localizando a pasta com
  `ls -d "$HOME"/mnt/bug-backlog-analyzer "$HOME"/mnt/product-docs/private/bug-backlog-analyzer "$HOME"/mnt/*/product-docs/private/bug-backlog-analyzer 2>/dev/null | head -1`;
  se não achar, pedir acesso a `~/Documents/acme-hub/product-docs/private/bug-backlog-analyzer`.
  Gravar com script Python de ler-alterar-gravar no próprio computador, nunca
  redigitando o arquivo. Nunca ler nem gravar `state.test-run.json`.
  No mesmo objeto por issue que o `bug-backlog-analyzer` já usa — adiciona a
  chave `automated_test`, nunca sobrescreve `next_action`, `gut`, `p0_p3` ou
  qualquer outro campo já existente. Os `report_file` já listados em
  `automated_test.runs` de qualquer issue também servem de registro de
  "já processado" (ver Passo 1) — a pasta `reports/` pode acumular
  relatórios de rodadas diferentes sem risco de duplicar comentário ou
  entrada de estado para o mesmo relatório.
- **Sub-issue do cenário (Linear, MCP Linear conectado)**: título fixo
  "Cenário de testes - Bug", filha (`parentId`) da issue do bug, criada pelo
  `bug-validator` na fase 2. Localizar via `list_issues` filtrando
  `parentId: "<ISSUE_KEY>"` e conferindo o título exato — nunca supor que
  existe sem confirmar numa busca real. Postar comentário via
  `save_comment` com `issueId` da sub-issue (nunca da issue principal).

---

## PASSO 1 — Localizar os arquivos

Pedir (ou usar o caminho já conhecido) o `suite.txt` usado na execução e a
pasta `reports/` do mesmo projeto. Se algum dos dois não existir ou a pasta
`reports/` estiver vazia, dizer isso diretamente e parar — não há o que
processar.

Listar todos os `report_*.json` em `reports/`. Para cada um, verificar se tem
`exchanges` e `summary.expected_behavior` — só esses são relatórios reativos
relevantes para esta skill. Os demais são ignorados sem alarde (não é escopo
desta skill, não é erro).

**Marcar relatórios já processados em rodadas anteriores.** Antes de seguir,
ler o `state.json` (ver "Contexto do ambiente") e montar o conjunto de todos
os `report_file` já presentes em algum `automated_test.runs` de qualquer
issue. Marcar cada arquivo desta lista cujo nome já esteja nesse conjunto
como **já registrado** — ele continua entrando no mapeamento dos Passos 2 a
4 (a comparação entre rodadas do Passo 4 depende de ver o histórico
completo), mas essa marca é o que impede duplicar a entrada dele em
`automated_test.runs` (Passo 5) e comentário repetido na sub-issue (Passo
6) por causa de um relatório que já foi registrado antes. Isso é o que
permite rodar esta skill de novo mais adiante — com relatórios novos
misturados na mesma pasta `reports/` — sem precisar apagar ou mover os
antigos. Se, depois desse levantamento, não houver nenhum relatório sem a
marca de "já registrado" em toda a pasta, dizer isso diretamente e parar —
não há resultado novo para processar.

---

## PASSO 2 — Reconstituir o mapeamento issue ↔ cenário a partir do `suite.txt`

Ler o `suite.txt` como texto (não precisa usar o parser estrito do
`whatsapp-qa-agent` — esta skill só precisa da chave da issue e do texto de
`espera` de cada bloco). Para cada bloco entre separadores `---`:

1. Procurar uma linha de comentário imediatamente acima do bloco no formato
   `# <ISSUE_KEY> — <título>` (o `bug-validator` sempre gera essa linha; pode
   haver mais de uma chave separadas por "e", ex: `# IMP-36 e IMP-37 — ...`).
   Se não houver esse comentário, o bloco não é rastreável — pular, sem
   inventar uma chave.
2. Extrair o valor de `espera:` (juntando linhas de continuação — qualquer
   linha que não comece com `cenario:`/`perfil:`/`espera:` é continuação da
   chave anterior, igual ao parser real).
3. Normalizar o texto (colapsar espaços/quebras de linha em um espaço só,
   `strip()`) e guardar num dicionário `espera_normalizada -> [chaves_de_issue]`.

Se duas issues diferentes acabarem com o mesmo texto de `espera` sem
compartilhar o comentário de rastreio (ou seja, coincidência textual real, não
o caso já esperado de duplicidade tipo IMP-36/IMP-37), sinalizar isso no
relatório final como um ponto de atenção — a correspondência ficará ambígua
para esse texto.

---

## PASSO 3 — Casar os relatórios com os bugs

Para cada relatório reativo (Passo 1), normalizar `summary.expected_behavior`
do mesmo jeito (espaços colapsados, `strip()`) e procurar no dicionário do
Passo 2.

- **Encontrou**: associar o relatório à(s) issue(s) correspondente(s).
- **Não encontrou**: colocar na lista "relatórios não correspondidos" —
  mostrar o texto de `expected_behavior` do relatório e o veredito, mas não
  tentar adivinhar a qual bug pertence.

Uma issue pode ter mais de um relatório associado (ex: `repeticoes` > 1, ou
issues como a IMP-16 do exemplo que geraram 2 cenários pra causas distintas do
mesmo bug) — todos os relatórios de uma issue entram na consolidação do Passo
4.

---

## PASSO 4 — Consolidar o veredito por bug

Para cada issue com pelo menos um relatório correspondido:

- Se **qualquer** execução tiver `behavior_verdict.passed: false` →
  `"reproduziu"` — o bug ainda ocorre. Citar a(s) justificativa(s) das
  execuções que falharam, na íntegra (não resumir a ponto de perder o
  trecho da conversa citado pelo juiz).
- Se **todas** as execuções tiverem `passed: true` → `"nao_reproduziu_nesta_rodada"`
  — sempre com o alerta da regra global (dado genérico, evidência de uma
  execução).
- Verificar `summary.goal_achieved` e `summary.finish_reason` de cada
  execução: se a conversa terminou por timeout ou por limite de turnos sem
  atingir o objetivo, sinalizar confiança reduzida nesse veredito específico
  — a conversa pode não ter chegado ao ponto que expõe o bug.

Se uma issue tiver relatórios com vereditos que parecem inconsistentes entre
execuções (ex: 2 rodadas, uma passou e outra não), classificar como
`"inconclusivo"` e mostrar as duas evidências lado a lado, sem escolher uma.

**Este veredito considera o histórico completo, não só os relatórios novos
desta rodada.** "Qualquer execução" e "todas as execuções", acima, incluem
tanto os relatórios novos encontrados nesta rodada quanto os relatórios já
registrados em `automated_test.runs` no `state.json` (marcados no Passo 1)
— é assim que uma issue com uma rodada antiga que reproduziu e uma rodada
nova que não reproduziu vira `"inconclusivo"` em vez de sobrescrever
silenciosamente o histórico com o resultado mais recente.

---

## PASSO 5 — Atualizar o `state.json`

Para cada issue com pelo menos um relatório **novo** (não marcado como já
registrado no Passo 1), atualizar `automated_test` mantendo o histórico —
`verdict` e `tested_at` refletem a consolidação completa do Passo 4 (todo o
histórico), mas `runs` só recebe as execuções novas desta rodada anexadas
às que já existiam (nunca duplicar uma entrada cujo `report_file` já esteja
na lista, nunca remover uma entrada antiga):

```json
"automated_test": {
  "tested_at": "<generated_at do relatório mais recente usado>",
  "verdict": "reproduziu | nao_reproduziu_nesta_rodada | inconclusivo",
  "runs": [
    {
      "report_file": "report_....json",
      "passed": true,
      "justification": "texto completo do BehaviorJudge",
      "goal_achieved": true,
      "finish_reason": "...",
      "confidence_flag": null
    }
  ],
  "note": "Evidência de teste automatizado via whatsapp-qa-agent — não é prova definitiva. Cenário pode ter usado dado genérico adaptado; confirmar se o dado escolhido pela IA paciente de fato corresponde ao padrão de falha original antes de decidir."
}
```

Nunca tocar em `next_action`, `gut`, `p0_p3`, `confidence` ou qualquer outro
campo já gravado pelo `bug-backlog-analyzer` — a leitura desse resultado e a
decisão de mudar algo ficam com a usuária, apresentadas no relatório do Passo
7, não aplicadas automaticamente aqui.

---

## PASSO 6 — Comentar o resultado na sub-issue do cenário (Linear)

Para cada issue que teve **pelo menos um relatório novo** correspondido
nesta rodada (Passo 1/3) — nunca para uma issue cujo veredito só mudou de
posição no Passo 4 por causa de histórico já comentado antes, sem nenhum
relatório novo desta vez:

1. Buscar a sub-issue "Cenário de testes - Bug" via `list_issues` com
   `parentId: "<ISSUE_KEY>"`, conferindo o título exato entre as issues
   filhas retornadas.
2. **Encontrou a sub-issue**: postar um comentário novo nela (`save_comment`,
   `issueId` = id da sub-issue) com:
   - Um marcador claro do veredito por extenso (nunca só emoji/cor) — ex:
     `🔴 Reproduziu`, `🟢 Não reproduziu nesta rodada`, `🟡 Inconclusivo`.
   - A data do teste (`tested_at`) e o número de execuções.
   - A(s) justificativa(s) do `BehaviorJudge`, citada(s) na íntegra — nunca
     resumida a ponto de perder o trecho da conversa citado pelo juiz.
     Priorizar a(s) execução(ões) nova(s) desta rodada; se o veredito for
     `inconclusivo` por divergir de uma execução antiga já comentada antes,
     citar também a data e o resultado dessa execução antiga para dar
     contexto (sem repetir a justificativa inteira dela de novo).
   - Para `nao_reproduziu_nesta_rodada`: sempre incluir o alerta da regra
     global (evidência de uma execução com dado genérico, não é prova de
     correção).
   - Para `inconclusivo`: mostrar as execuções divergentes lado a lado, sem
     escolher uma.

   Exemplo de corpo do comentário:
   ```
   🔴 **Reproduziu** — teste automatizado via whatsapp-qa-agent em 2026-08-19

   **Justificativa do BehaviorJudge:**
   <texto completo da execução que falhou>

   Execuções: 1 | Relatório: report_20260819_143210_ifl34.json
   ```
3. **Não encontrou a sub-issue**: não criar nada — apenas anotar esse bug na
   lista de "sem sub-issue no Linear" para aparecer no relatório do Passo 7.
   Continuar processando os demais bugs normalmente.
4. **Nunca** comentar, editar ou apagar qualquer coisa na issue principal do
   bug, e **nunca** editar/apagar um comentário já postado por uma rodada
   anterior — cada rodada é um comentário novo, formando a linha do tempo.

---

## PASSO 7 — Gerar o relatório de resultados

Consultar a skill `dataviz` antes de montar o HTML, para manter consistência
visual com o painel do `bug-backlog-analyzer`.

Montar um HTML autocontido com:

- Cabeçalho: quantos relatórios foram lidos, quantos eram novos vs. já
  registrados em rodadas anteriores (Passo 1), quantos corresponderam a um
  bug, quantos ficaram sem correspondência, data da rodada.
- Lista por bug testado: chave da issue, veredito (com o badge E o texto por
  extenso — nunca só a cor, principalmente porque "não reproduziu" tem um
  alerta que precisa aparecer sempre, não só no expansível), justificativa
  citada, número de execuções, alertas de confiança reduzida quando houver,
  e se o resultado foi ou não postado como comentário na sub-issue do
  cenário (Passo 6).
- Seção de relatórios não correspondidos: arquivo, `expected_behavior` bruto,
  veredito — para revisão manual.
- **Seção "sem sub-issue no Linear"**: bugs com veredito consolidado cuja
  sub-issue "Cenário de testes - Bug" não foi encontrada (Passo 6) — o
  resultado ficou só no `state.json`, não foi comentado no Linear. Sugerir
  rodar o `bug-validator` naquele bug para criar a sub-issue, se a usuária
  quiser o comentário registrado lá também.
- Seção de ambiguidades textuais do Passo 2, se houver.

Publicar com a ferramenta `Artifact` como uma página separada do painel principal do
`bug-backlog-analyzer` (este é um relatório de resultados de teste, não o painel de
priorização). Se já existir um artifact de resultados desta skill (procurar com
`Artifact` `action: "list"` pelo título "Resultados do bug-repro-tracker"), atualizar esse
mesmo pela `url` em vez de criar outro. Se a publicação falhar, entregar o HTML pelo chat
e avisar.

No fechamento do relatório, no chat, dizer explicitamente: os resultados
ficaram gravados no `state.json` e, para os bugs com sub-issue encontrada,
também comentados na sub-issue "Cenário de testes - Bug" no Linear (Passo
6). O painel principal do `bug-backlog-analyzer` passa a mostrar a evidência
do `automated_test` na próxima vez que ele rodar.

---

## Fora de escopo desta v1 (propositalmente)

- Alterar automaticamente `next_action`, `gut` ou `p0_p3` com base no
  resultado do teste — fica registrado como evidência ao lado, a decisão é
  humana.
- Fechar, comentar ou alterar a issue principal do bug no Linear — a única
  escrita permitida é o comentário na sub-issue do cenário (Passo 6).
- Criar a sub-issue "Cenário de testes - Bug" quando ela não existir — isso é
  responsabilidade exclusiva do `bug-validator` (fase 2).
- Editar ou apagar um comentário já postado numa rodada anterior — cada
  rodada é sempre um comentário novo.
- Rodar a suíte — isso é feito manualmente pela usuária, fora desta skill.
- Atualizar o painel do `bug-backlog-analyzer` na hora — ele só lê o
  `automated_test` na próxima rodada dele.
- Correspondência aproximada/fuzzy entre relatório e bug — só texto exato
  (normalizado) do `espera`, ou o relatório fica em "não correspondido".
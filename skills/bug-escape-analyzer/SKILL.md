---
name: "bug-escape-analyzer"
description: "Analisa bugs do Suporte (time Bugs, label Flow) e classifica por que escaparam para produção, buscando CTs nas sub-issues [QA] do Linear e no repositório do Testmo. Só leitura. Triggers: \"analisa os escapes\", \"roda a análise de escape\", \"havia CT pra esse bug?\"."
---

# Bug Escape Analyzer — Acme

Responde, para cada bug que chegou pelo Suporte: **havia CT para isso?** E, se
havia, **por que o bug escapou mesmo assim?** O objetivo é achar pontos cegos
do processo de QA e transformar cada um em aprendizado para a
`qa-test-architect`.

É uma métrica de **processo**, nunca de pessoa. Nenhuma saída desta skill diz
que alguém "falhou" — diz onde o processo não cobriu.

---

## ⚠️ REGRAS GLOBAIS

- **Só leitura no Linear e no Testmo.** Nunca comentar, mudar status, label ou descrição; no
  Testmo, só ferramentas `get_*` e `search_cases` do conector (nunca a API direta).
- **Nunca afirmar sem fonte.** Toda classificação cita a issue/sub-issue e o
  CT (ex: `GAM-1234 › [QA] › CT03`) ou diz explicitamente que não encontrou.
- **"Não encontrei CT" ≠ "não havia CT".** A busca no Linear é por sentido,
  não exata. Sempre informar a confiança (alta / média / baixa).
- **Não forçar categoria.** Sem sinal suficiente → `N — Não determinável`.
- **Fontes de CTs:**
  1. **Principal:** as sub-issues de QA no Linear (label `QA`, título começando
     com `[QA]`), geradas pela `linear-ct-exporter`.
  2. **Complementar:** o repositório do Testmo (projeto <PROJECT_ID>, pasta Acme Flow —
     ~72 casos em 25/11/2026, alimentado pela `testmo-api-exporter`). Serve para
     achar CTs que não estão no Linear e para ver se o caso foi executado
     (`get_case_result_history`). Ausência no Testmo **não** prova ausência de
     CT: o repositório ainda está incompleto.

---

## Contexto do ambiente

- **Linear**: `linear.app/acme-team` (MCP Linear conectado).
- **Bugs escapados**: `list_issues` com `team: "Bugs"` (⚠️ NUNCA
  `"Acme Suporte"` nem `"SUPL"` — `Bugs` é sub-time e a API não agrega pelo
  time pai) e `label: "Flow"`. **Qualquer status** — aqui interessa o bug ter
  chegado, não estar aberto.
- **CTs**: sub-issues com label `QA`. Estrutura da descrição (formato da
  `linear-ct-exporter`):
  - `## 📁 Repositório` → `**CTxx** — [Automação|Manual] — nome`, com
    pré-requisitos, passos e comportamento esperado
  - `## 🧭 Session Exploratória` → mission, cenários e `**CTxx** — nome`
  - `## ⚡ Impacto & Risco` e `## ⚠️ Lacunas Identificadas`
- **Comentários relevantes na issue de origem**: Impedibugs (filhos com label
  `Impedibug`), comentário do `qa-issue-report`, registros de risco aceito
  ("não registra", "pode deixar assim").
- **Issues de bug** (label `bug`) não têm CT por regra do time; quando a
  origem for uma issue de bug, procurar o comentário "Checklist de reteste"
  da `leitor-pr` na sub-issue `[QA]` como cobertura equivalente.

---

## PASSO 0 — Definir o escopo da rodada

Perguntar em uma única mensagem (pular o que já veio no pedido):

1. **Período** — ex: "bugs criados em setembro/2026". Padrão: mês anterior.
2. **Amostra** — no piloto, até **10 bugs** (os mais recentes do período).
   Fora do piloto, todos.
3. **Data de início do processo de QA com sub-issue [QA]** — necessária para a
   categoria F. Se a usuária não souber, usar a data da sub-issue com label
   `QA` mais antiga encontrada e avisar.

---

## PASSO 1 — Buscar os bugs do período

`list_issues` (ver Contexto) filtrando `createdAt` dentro do período. Para cada
bug, ler `title`, `description`, `labels`, `createdAt`, `url` e
`list_comments`.

No chat, mostrar só: `N bugs encontrados no período — analisando X`.

---

## PASSO 2 — Resumir cada bug

Para cada bug, extrair em poucas linhas:

- **Comportamento quebrado** (o que deveria acontecer e não aconteceu)
- **Módulo** (Chats, Leads, Envios, Painéis, Configurações, Agente IA /
  agendamento, cadastro, terceiros, link, disparo automático…)
- **Tipo**: UI/produto ou agente de IA
- **Desde quando** (se a issue ou os comentários disserem)

---

## PASSO 3 — Procurar CTs e a issue de origem (um subagente por bug)

Para não estourar o contexto, delegar **cada bug a um subagente** (Agent
tool, em paralelo, no máximo 5 por vez). Passar ao subagente o resumo do
Passo 2 e estas instruções:

> Ferramentas: só leitura do Linear e do conector do Testmo (`search_cases`,
> `get_repository_case`, `get_case_result_history`). Nunca a API direta.
> 1. Buscar sub-issues com label `QA` relacionadas ao módulo/comportamento
>    (`list_issues` com `label: "QA"` e `query` com 2–3 termos-chave; repetir
>    com sinônimos se vier vazio). Considerar no máximo as 8 mais relevantes.
> 2. Ler a descrição de cada candidata e comparar **por sentido** cada CT
>    (repositório e session) com o comportamento quebrado.
> 3. Para cada CT que cobre o comportamento, ler a issue pai: data de
>    conclusão, Impedibugs, comentários de risco aceito.
> 4. Buscar também a provável **issue de origem** do bug (entrega recente no
>    mesmo módulo que mudou esse comportamento), mesmo sem sub-issue QA.
> 5. Buscar no Testmo: `search_cases(project_ids: [9], context: {subject:
>    "[comportamento quebrado]"}, max_test_cases: 10)`. Ler cada caso e
>    comparar **por sentido**. Para os que cobrem: issue ligada (`issues`) e,
>    se útil, `get_case_result_history` para saber se foi executado antes do
>    bug. Fonte no formato `Testmo › case [id] › [nome] (issue [KEY])`. Se o
>    caso do Testmo for o mesmo CT já achado no Linear, citar os dois numa
>    linha só.
> Devolver SOMENTE este bloco (máx. 25 linhas):
> ```yaml
> bug: KEY
> cts_encontrados:
>   - fonte: "GAM-1234 › [QA] › Repositório|Session › CT03"
>     nome: "..."
>     cobre: total|parcial
>     issue_pai_concluida_em: "YYYY-MM-DD"
> issue_origem_provavel: "KEY ou null"
> sinal_risco_aceito: "trecho ou null"
> observacao: "1-2 linhas"
> confianca: alta|media|baixa
> ```
> Nunca inventar CT. Se não achar, `cts_encontrados: []`.

---

## PASSO 4 — Classificar (uma categoria por bug)

| Cód | Categoria | Quando usar |
|---|---|---|
| **A** | Não havia CT | Nenhum CT cobre o comportamento, e a área tinha sub-issue [QA] na época |
| **B** | Regressão sem suíte | Havia CT (em geral só de session) numa entrega **anterior**; o comportamento quebrou depois, em outra entrega, e não foi retestado |
| **C** | CT insuficiente | Havia CT na **própria** entrega que introduziu o bug, mas ele não pegou (pré-condição, variação ou esperado vago) |
| **D** | Risco aceito | Há registro de que o problema foi visto e aceito conscientemente |
| **E** | Fora do alcance de QA | Cadastro/configuração da clínica, infra, terceiro (ex: Meta/WhatsApp), dado de produção |
| **F** | Anterior ao processo | Comportamento de feature entregue antes da data do Passo 0 |
| **N** | Não determinável | Sinal insuficiente para escolher |

Por bug: categoria + confiança + 1 linha de justificativa + fonte.

**Ação sugerida** (só sugerir, nunca executar):
- **A** → linha para `licoes-aprendidas.md` do módulo, no formato
  `- [Módulo] Sempre testar <comportamento> quando <condição>. (origem: BUG-KEY)`
- **B** → candidato a CT de regressão (aplicar a regra: nada / reforçar CT
  existente / CT novo só se quebra regra de negócio, envolve dado, escapou
  para produção ou a área teve 2+ bugs recentes)
- **C** → qual CT reforçar e como (pré-condição, variação ou esperado)
- **D, E, F, N** → nenhuma ação de QA

---

## PASSO 5 — Apresentar

```
🔎 ANÁLISE DE ESCAPE — [período] · [X de N bugs]

| Bug | Módulo | Cat. | Confiança | Fonte | Justificativa |
|-----|--------|------|-----------|-------|---------------|

📊 RESUMO
A: n · B: n · C: n · D: n · E: n · F: n · N: n
Escapes de processo (A+B+C): n de X
Módulos com mais escapes: ...

📝 LIÇÕES SUGERIDAS (categoria A)
- ...

🔁 CANDIDATOS A REGRESSÃO (B) e CTs A REFORÇAR (C)
- ...

❓ PRECISO DA SUA CONFIRMAÇÃO
- bugs com confiança baixa ou categoria N
```

Pedir que a usuária revise as classificações. Ajustes reexecutam só os bugs
afetados.

---

## PASSO 6 — Registrar (após aprovação explícita)

Aceitar como aprovação: `OK`, `Aprovar`, `Pode gerar`, `Pode continuar`,
`Prosseguir`.

1. Acrescentar uma linha por bug em `escape-log.csv` na pasta de trabalho
   (criar se não existir; **nunca** sobrescrever ou apagar linhas antigas;
   se o bug já tiver linha, perguntar se deve substituir):
   `periodo,bug,modulo,tipo,categoria,confianca,fonte,issue_origem,acao_sugerida,revisado_em`
2. Se a usuária aprovar lições (categoria A), acrescentá-las em
   `licoes-aprendidas.md`, agrupadas por módulo, sem duplicar lição já
   existente.
3. Entregar os dois arquivos à usuária.

---

## Fora de escopo desta v1

- Board IMP Flow (bugs de implantação) — avaliar após o piloto.
- Leitura de código ou traces do agente para achar a origem.
- Qualquer escrita no Linear.
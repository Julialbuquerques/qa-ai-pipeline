---
name: "doc-writer"
description: "Cria ou atualiza a documentação do Acme Flow e do Team Omega (product-docs: docs/agentes, docs/submodulos, docs/prontuario e docs/docsign), manualmente, a partir de issue Linear, aplicando o bloco documentation: do product-doc-analyzer ou em Modo automático (Ready to Deploy, via PR)."
---

# doc-writer — Guia de Criação de Documentação

Este repositório tem dois tipos principais de documentação técnica. Identifique qual o usuário
quer criar/atualizar e siga a estrutura correspondente.

O doc-writer pode ser acionado de duas formas:
- **Manual**: o usuário fornece contexto diretamente
- **Via pipeline**: recebe o bloco `documentation:` do `product-doc-analyzer` ou
  inconsistências do `doc-consistency-checker` — nesse caso, o contexto já está no bloco YAML

---

## Contexto do ambiente

- **Onde fica**: o repositório `product-docs` está no computador da usuária, em
  `~/Documents/acme-hub/product-docs`. Localizar como a `product-doc-analyzer`: uma pasta
  já conectada que contenha `docs/contexto_geral_plataforma.md`; se não houver, pedir acesso a
  `~/Documents/acme-hub/product-docs` (motivo: criar ou atualizar a documentação). Se ainda
  assim não achar, perguntar onde está e aguardar.
- **Como ler e editar**: tudo lá mesmo, pelo shell do computador da usuária. Ler com
  `cat`/`grep`. Editar trechos com `sed -i` ou um script Python curto que lê o arquivo, troca o
  trecho e grava — nunca reescrever um arquivo inteiro a partir de saída de ferramenta (pode vir
  cortada). Arquivo novo: gravar direto em `docs/agentes/`, `docs/submodulos/`, `docs/prontuario/` ou `docs/docsign/`.
- **Git**: não rodar `git commit`, `branch`, `checkout` nem `push` — o shell não apaga
  arquivos e o git deixa travas `.lock` no repositório. Esta skill só **sugere** a branch e a
  mensagem de commit; quem commita é a usuária. **Exceção:** no Modo automático (seção
  própria), quem faz o git é o launchd `com.acme.docs-auto` no Mac; a skill só escreve o
  pedido na fila.
- **doc-consistency-checker**: é um agente do próprio repositório e não roda aqui. Se a
  usuária colar o resultado dele, tratar como modo pipeline.
- Esta é a única skill que **escreve** em `docs/`. As outras (ex.: `product-doc-analyzer`)
  tratam o repositório como somente consulta.

---

## ⚠️ Regra crítica: Atualizações em documentação existente

Quando o pedido for **atualizar** um arquivo que já existe (e não criar do zero), siga este
protocolo antes de escrever qualquer coisa:

1. **Leia o arquivo na íntegra** antes de fazer qualquer alteração
2. **Identifique possíveis conflitos** entre a nova regra/informação e o que já está documentado:
   - A nova regra contradiz alguma regra existente?
   - A nova regra sobrepõe algum comportamento já definido em outra seção?
   - A nova regra implica mudança de fluxo que afeta outras etapas do mesmo documento?
3. **Questione o usuário** sobre qualquer divergência encontrada antes de salvar. Exemplos:
   - "A nova regra sobre X parece conflitar com a seção Y que diz Z. Isso está sendo substituído ou é complementar?"
   - "O fluxo atual na etapa 3 já cobre parcialmente esse caso — você quer substituir ou adicionar?"
   - "Essa mudança implica que o comportamento em [outra seção] também precisa ser atualizado. Confirmo as duas alterações?"
4. **Só aplique a mudança após confirmação** do usuário sobre os conflitos levantados

O objetivo é garantir que o documento permaneça internamente consistente. Uma regra nova
nunca deve ser adicionada silenciosamente se contradiz algo que já está escrito.

---

## Modo pipeline — recebendo output do product-doc-analyzer

Quando acionado com um bloco `documentation:` do `product-doc-analyzer`:

1. Ler o bloco e identificar cada item em `update_suggestions`
2. Para cada item `type: update`: ler o arquivo existente na íntegra, verificar conflitos,
   aplicar a mudança sugerida na seção indicada, marcando linhas alteradas com `← NOVO` ou
   `← ALTERADO`
3. Para cada item `type: create`: criar o arquivo usando o template correspondente ao
   `template_type` (`agente` → Tipo 1, `submodulo`/`prontuario`/`docsign` → Tipo 2), populado com o conteúdo
   da issue
4. Após aplicar, confirmar com lista de arquivos atualizados e sugerir commit

---

## Modo automático — Ready to Deploy (tarefa agendada, via PR)

Usado pela tarefa "Documentação — Ready to Deploy (Alpha)". Ninguém está assistindo: não
perguntar nada. A Júlia autorizou em 25/11/2026 que este modo atualize a documentação **sem
aprovação no chat**, porque a mudança nunca vai direto para a branch padrão: vira **branch +
PR** para ela revisar. Isso sobrepõe a etapa "Questione o usuário" da Regra crítica e o passo 3
do Modo Issue Linear — mas **não** o cuidado: o que precisaria de pergunta não é aplicado, vai
para o PR como ponto em aberto.

### Onde fica (pasta `~/repos`, montada em `$HOME/mnt/repos`)
- `~/repos/.docs-auto/product-docs/` — clone só da automação, sempre no último commit da
  branch padrão (o launchd atualiza a cada 15 min). **Somente leitura** para a skill: é a base da
  análise e da edição. Nunca editar arquivo aqui, nunca rodar git que escreve.
- `~/repos/.docs-auto/status.txt` — `fim=`, `fetch=ok|ERRO_*`, `branch_padrao=`, `commit=`.
- `~/repos/.docs-auto/fila/KEY/` — pedido que a skill escreve.
- `~/repos/.docs-auto/feito/KEY/` — pedido processado, com `resultado.txt`
  (`status=pr_aberto|branch_sem_pr|conflito|sem_mudanca|erro`, `pr=`, `detalhe=`) ou o registro
  que a própria skill grava quando não há PR a abrir (ver abaixo).

### Leitura da issue — completa, antes de qualquer análise
1. `get_issue` com `includeRelations: true`; **todos** os comentários (`list_comments`, todas
   as páginas, inclusive respostas em thread e comentários inline da descrição); imagens da
   descrição/comentários com `extract_images` quando trouxerem regra (tela, mensagem, tabela).
2. Sub-issues (`children`) e seus comentários — em especial a sub-issue `[QA]`: CTs, itens
   `⚠️ Não confirmado — aguardando PO/Dev` e as respostas a eles.
3. Issues relacionadas/bloqueadoras quando a descrição remeter a elas para a regra.
4. PR anexado: pode ler com a `leitor-pr` (repos em `$HOME/mnt/repos/<repo>`, só consulta) para
   **confirmar** o que foi entregue. O código nunca é a única fonte de uma regra e nunca rebaixa
   o que a issue/discussão decidiu; divergência entre código e decisão vira ponto em aberto.

### Qual regra vale
- Ordem de precedência: decisão explícita mais recente nos comentários (PO, dev ou QA
  confirmando) > descrição da issue > CTs da sub-issue `[QA]` > código do PR.
- Para cada regra que entra na doc, registrar a origem ("descrição", "comentário de @fulano em
  dd/mm", "resposta na BET-XXXX"). Vai para o PR.
- Pergunta sem resposta, "vamos ver", "depois decidimos", ou duas falas que se contradizem sem
  fechamento → **não aplicar**; listar em "Pontos em aberto" no PR.

### Análise e edição
1. Rodar a `product-doc-analyzer` (Passos 1 a 6) lendo a documentação do **clone da automação**
   (não a pasta de Documents) e com o contexto completo acima.
2. `update_required: false` ou `confidence: low` → **não editar**. Gravar o registro
   `feito/KEY/resultado.txt` com `status=sem_impacto` ou `status=baixa_confianca`,
   `comentarios=<total de comentários lidos>` e `detalhe=<motivo em uma linha>`.
3. Para cada item aplicável, montar o pedido em `fila/KEY/` (criar a pasta só agora):
   - `update`: copiar o arquivo do clone para `original/<caminho>` **e** para `novo/<caminho>`;
     editar **só** `novo/<caminho>` com script Python de leitura-troca-gravação (nunca redigitar o
     arquivo inteiro). `create`: escrever só `novo/<caminho>` com o template do tipo certo.
   - Caminhos sempre `docs/...md`. Nunca tocar em arquivo fora de `docs/`.
   - Protocolo de conflito da Regra crítica, sem perguntar: se a regra nova **substitui**
     claramente o que está escrito (a discussão diz isso), substituir e citar no PR "Substitui:
     [texto antigo]"; se não está claro se substitui ou complementa, **não aplicar** o trecho e
     levar para "Pontos em aberto". Manter a consistência cruzada entre arquivos (passo 6 do Modo
     Issue Linear).
   - **Sem** marcadores `← NOVO` / `← ALTERADO` no arquivo (o diff do PR já mostra). Citar a issue
     onde o template pedir ("Nota de mudança relevante (issue KEY)").
4. Arquivos de controle do pedido:
   - `arquivos.txt` — uma linha por arquivo: `update docs/submodulos/leads.md` ou
     `create docs/agentes/novo.md`.
   - `branch.txt` — `KEY/descricao-curta` (Convenção de Commits).
   - `commit.txt` — mensagem na Convenção de Commits (`KEY: docs(submodulo): ...`).
   - `pr_titulo.txt` — `KEY: docs — [resumo]`.
   - `pr.md` — link da issue; resumo do que mudou por arquivo/seção; tabela regra → origem;
     "Substitui" (se houver); "Pontos em aberto (não aplicados)"; confiança da análise; linha
     final "Gerado automaticamente na passagem para Ready to Deploy — revisar antes do merge".
   - `comentarios.txt` — total de comentários lidos.
   - **Por último** `pronto` (arquivo vazio). O launchd só lê pedidos com `pronto`.
5. Nada confirmado para aplicar, só pontos em aberto → não criar pedido; registro
   `status=aguardando_decisao` com a lista dos pontos em `detalhe=`.

### O que nunca fazer neste modo
- Editar `~/Documents/acme-hub/product-docs` ou o clone da automação; rodar git que escreve.
- Apagar arquivos (`fila/` e `feito/` só recebem arquivos novos; para refazer, mover com `mv -n`
  para `feito/arquivo/`).
- Escrever na issue do Linear, mudar status, label ou responsável.

## Modo Issue Linear — gap documental em prosa, sem bloco `documentation:`

Quando o input é uma issue do projeto **Flow - Doc** (ou qualquer issue cuja descrição já
contém a análise do gap em prosa, sem o bloco YAML `documentation:` do `product-doc-analyzer`
— por exemplo, originada pelo `flow-duvidas`, pelo `flow-bug-refinement`, ou por investigação
manual do usuário registrada diretamente na issue):

1. **Leia a issue** via `get_issue` (+ `list_comments`) para extrair:
   - o problema descrito (o que falta documentar);
   - as "Referências consultadas" citadas na issue — são os arquivos candidatos a alteração;
   - a lista de pontos em aberto / questionamentos (ex.: seção "Ponto em aberto identificado na
     documentação" ou qualquer pergunta levantada no corpo da issue).

2. **Checagem de respostas pendentes.** Para cada ponto em aberto identificado no passo 1,
   procure nos comentários da issue se existe uma resposta explícita. Monte um checklist interno:
   - **Resolvido** — com a resposta encontrada e o comentário de origem;
   - **Ainda em aberto** — nenhum comentário responde a esse ponto.

3. **Se restar qualquer ponto em aberto sem resposta nos comentários**, pare e pergunte ao
   usuário aqui no chat antes de escrever qualquer coisa — um ponto por vez ou em lista
   curta. Nunca preencha a lacuna por suposição, e nunca escreva a documentação de forma parcial
   sem sinalizar quais pontos ainda faltam responder.

4. **O texto da issue (descrição + comentários) é insumo, não redação final.** Ainda assim leia
   os arquivos citados na íntegra e aplique o protocolo de conflito (seção "⚠️ Regra crítica")
   normalmente — ter todos os pontos respondidos não dispensa a verificação contra o que já está
   escrito nos arquivos.

5. **Trate toda resposta como comportamento esperado confirmado** — seja ela encontrada em
   comentário da issue (passo 2), seja dada no chat (passo 3). Registre de onde veio cada resposta
   (ex.: "confirmado no comentário de [autor]" ou "confirmado no chat em [data]") para deixar
   rastreável.

6. **Se a issue tocar mais de um arquivo** (ex.: um submódulo + `contexto_geral_plataforma.md`),
   aplique a mudança nos arquivos afetados e garanta consistência cruzada entre eles — adicione
   referência explícita de um arquivo para o outro quando os dois descreverem o mesmo
   comportamento, em vez de deixá-los desconectados.

7. **Ao final**, além do commit/branch sugeridos, ofereça comentar na issue original do Linear
   com o resumo do que foi aplicado (arquivos + seções) — incluindo, se aplicável, as respostas
   que vieram do chat no passo 3, para que fiquem registradas na issue também.

---

## Tipo 1 — Regras de Negócio de Agente (`docs/agentes/`)

Documenta o comportamento de um agente de IA no WhatsApp. O agente segue um prompt base
(`docs/prompt_agentes_geral.md`) e regras específicas definidas em seu arquivo.

### Estrutura obrigatória

```markdown
## Regras de Negócio - [Nome do Agente]

[Descrição de 1-2 frases explicando o que o agente faz e quando é ativado.]

## Papel do assistente

- [O que o assistente FAZ — ações que ele pode realizar]
- [O que o assistente NÃO FAZ — limites claros de escopo]
- [Regras de canal: nunca sugerir ligar, nunca prometer retorno, etc.]

## Saudação

- [Regra de saudação na primeira mensagem]

## Horário de atendimento

- [Verificação de horário antes de ações operacionais]
- [Lista de ações operacionais deste agente — o que é bloqueado fora do horário]
- [O que pode responder fora do horário (dúvidas gerais)]

## Paciente duplicado

- [Comportamento ao detectar duplicado]
- [O assistente nunca informa ao paciente sobre duplicação]

## Fluxo de [ação principal]

### 1) [Primeira etapa]
[Regras detalhadas, cenários possíveis (if/else), variações por configuração da clínica]

### 2) [Segunda etapa]
...

## Casos de borda

- [Situações não cobertas pelo fluxo principal]
- [Comportamentos em erros de sistema, timeouts, dados inválidos]
- [Regras para inputs inesperados do paciente]
```

### Diretrizes de conteúdo para agentes

- Escreva em bullets curtos e diretos — o arquivo vira parte de um prompt de IA
- Use **negrito** para destacar regras críticas ou palavras-chave de fluxo
- Inclua os três cenários de configuração da clínica quando relevante (ex: aceita convênio + particular / só convênio / só particular)
- Quando houver fluxo ramificado, use estrutura if/else explícita no texto
- Consulte `docs/contexto_geral_plataforma.md` para entender habilidades (skills) disponíveis e roteamento
- Consulte `docs/prompt_agentes_geral.md` para não duplicar diretrizes que já existem no prompt base

---

## Tipo 2 — Mapeamento de Submódulo da UI (`docs/submodulos/`)

Documenta o comportamento real da interface do Acme Flow — o que cada tela exibe, como funciona
e quais ações estão disponíveis.

**Também vale para o Team Omega** (`docs/prontuario/` e `docs/docsign/`): prontuário novo
(evoluções, laudo, rascunho, finalizar atendimento, impressão), GUS, solicitações de cirurgias e
exames, oftalmologia e questionário do DocSign. Mesma estrutura; omitir as seções que não se
aplicam (ex.: listagem/paginação num modal). Um arquivo por tema funcional, nome em snake_case
(`finalizar_atendimento.md`, `solicitacao_cirurgia.md`). Na primeira versão de cada arquivo,
documentar só o que a issue e a discussão definem, e abrir com a linha
`> Documento iniciado a partir de OMG-NNN — cobre só o que foi especificado até aqui.`

### Estrutura obrigatória

```markdown
# [Nome do Submódulo] — Documentação Técnica

## Visão Geral

[Parágrafo curto: o que o submódulo faz e qual seu objetivo no sistema.]

> **[Nota de mudança relevante (issue XXXX-NNN):]** [Descreva aqui mudanças importantes que alteraram o comportamento esperado, se houver.]

---

## 1. Estrutura da Listagem (se houver listagem)

### 1.1 Colunas exibidas

| Coluna | Conteúdo |
|---|---|
| **[Nome da coluna]** | [O que exibe] |

### 1.2 Ordenação

[Ordenação padrão e opções de mudança pelo usuário]

### 1.3 Paginação

[Comportamento de paginação]

---

## 2. Busca e Filtros

### 2.1 Busca rápida

[Campo, comportamento, o que filtra]

### 2.2 Filtros avançados

[Painel, cada filtro com nome e opções possíveis]

---

## 3. Ações Disponíveis

[Botões, menus ⋮, ações em massa — o que fazem, quando estão ativos/inativos]

---

## 4. Formulários / Modais

[Campos, validações, comportamento de submit]
```

### Diretrizes de conteúdo para submódulos

- Documente o que a UI **realmente faz** — este é o arquivo de referência para comportamento real
- Use tabelas para colunas, filtros e campos — mais fácil de atualizar
- Use diagramas ASCII para layouts quando ajudar a entender a estrutura de telas
- Inclua o identificador da issue Linear quando um comportamento foi introduzido por uma feature específica

---

## Convenção de Commits

Ao final de qualquer criação ou atualização, **sempre** sugira a mensagem de commit e o nome de branch (sem rodar o git — ver "Contexto do ambiente"):

```
Mensagem de commit:
XXXX-NNN: docs(agente): [descrição clara do que foi feito]
XXXX-NNN: docs(submodulo): [descrição clara do que foi feito]
XXXX-NNN: fix(agente): [correção de inconsistência ou erro]
XXXX-NNN: docs(contexto): [mudança no contexto geral da plataforma]
OMG-NNN: docs(prontuario): [descrição] — docs/prontuario/
OMG-NNN: docs(docsign): [descrição] — docs/docsign/

Branch:
XXXX-NNN/descricao-curta-da-tarefa
```

Se o usuário não souber o identificador da issue, use `XXXX-???` como placeholder e avise que ele precisa ser preenchido antes do commit.

---

## Fluxo de trabalho

### Modo manual

1. **Identifique** se é criação (novo arquivo) ou atualização (arquivo existente)
2. **Leia** os arquivos relevantes antes de escrever:
   - Para agentes: leia `docs/prompt_agentes_geral.md` e `docs/contexto_geral_plataforma.md`
   - Para atualizações: leia o arquivo existente na íntegra e aplique o protocolo de verificação de conflitos (seção ⚠️ acima)
3. **Questione divergências** antes de aplicar qualquer mudança em arquivo existente
4. **Escreva** o documento seguindo a estrutura do tipo correto
5. **Salve** em `docs/agentes/`, `docs/submodulos/`, `docs/prontuario/` ou `docs/docsign/` conforme o tipo
6. **Sugira** sempre a mensagem de commit e o nome de branch

### Modo pipeline (recebendo bloco documentation:)

1. **Leia** o bloco `documentation:` recebido (do product-doc-analyzer ou doc-consistency-checker)
2. **Para cada `update_suggestion`**: ler arquivo → verificar conflitos → aplicar → marcar `applied: true`
3. **Para cada `create`**: usar o template correto (`template_type`) → criar arquivo populado
4. **Confirme** listando todos os arquivos atualizados/criados
5. **Sugira** a mensagem de commit com o `issue_key` do contexto
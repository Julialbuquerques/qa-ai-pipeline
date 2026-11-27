---
name: "bug-validator"
description: "Gera o suite.txt (cenario/perfil/espera) para bugs de agente de IA já analisados pelo bug-backlog-analyzer e guarda cada cenário na sub-issue \"Cenário de testes - Bug\". Triggers: \"gera o suite.txt dos bugs\", \"roda o bug-validator\"."
---

# Bug Validator — Acme Flow (fase 2 do bug backlog)

Converte os bugs de agente de IA já analisados pelo `bug-backlog-analyzer` em
cenários de teste reativos, no formato exato que o projeto `whatsapp-qa-agent`
consome no seu `suite.txt`. A usuária cola o arquivo gerado na raiz desse
projeto e roda a automação manualmente — esta skill não executa nada, não
conecta em WhatsApp, não precisa de Docker.

Esta skill só gera/persiste o cenário — nunca roda a suíte. Rodar a suíte no
`whatsapp-qa-agent` continua sendo manual, feito pela usuária; ler os
relatórios de volta e registrar o veredito é o `bug-repro-tracker` (fase 3).
A única escrita que esta skill faz é a sub-issue "Cenário de testes - Bug"
(Passo 5) — nunca a issue principal, nunca o Linear fora dela.

---

## ⚠️ REGRAS GLOBAIS

**Nenhuma execução acontece aqui.** Esta skill não roda a suíte, não conecta
ao WhatsApp, não precisa de Docker nem de QR Code. A saída é um arquivo de
texto — a execução é manual, feita pela usuária no projeto `whatsapp-qa-agent`.

**A única escrita permitida no Linear é a sub-issue de cenário de cada bug —
nunca a issue principal.** Esta skill pode criar ou atualizar uma sub-issue
chamada "Cenário de testes - Bug" (ver Passo 5), mas é **proibido** comentar,
aplicar label, mudar status, criar relação ou editar a descrição da issue
principal (o bug em si) ou de qualquer outra issue. Se em algum momento não
for possível distinguir com segurança a sub-issue correta, não escrever nada
— sinalizar no resumo final em vez de arriscar escrever no lugar errado.

**Nunca inventar passos de reprodução ou comportamento esperado.** Se a issue
não deixar claro o suficiente o que reproduz o bug ou o que o bot deveria
fazer no lugar, o bug fica de fora — não existe cenário "melhor esforço" aqui.
Mesma régua do `bug-backlog-analyzer`: ausência de informação é ausência de
informação, não motivo para preencher com suposição.

**O campo `espera` descreve sempre o comportamento CORRETO — nunca o bug.**
Se a issue diz "o bot confirma mas não persiste na agenda", `espera` é "deve
confirmar o agendamento E persistir corretamente na agenda", nunca "não deve
deixar de persistir" nem uma descrição do comportamento errado. Quem julga o
veredito ao final (`BehaviorJudge`, no `whatsapp-qa-agent`) compara a conversa
real contra esse texto — se ele descrever o bug em vez da correção, o veredito
sai invertido.

**Toda adaptação de dado é declarada, nunca silenciosa.** Quando a issue
menciona uma clínica, médico ou paciente específico que não existe no
ambiente de teste, o cenário é reescrito usando a persona fixa de teste mais
próxima (ver `scenarios/data.py` do `whatsapp-qa-agent`) — preservando o
padrão de falha, não o dado literal. Essa troca é sempre listada no resumo
final, nunca feita sem menção.

**Escopo é sempre agente de IA — nunca UI.** Bugs dos submódulos de interface
(Leads, Chats, Dashboard, Painéis, Envios em Massa, Consumo) não têm como ser
reproduzidos por uma conversa de WhatsApp e ficam sempre fora, mesmo que
pareçam simples de descrever como cenário.

---

## Contexto do ambiente

- **Entrada**: o painel já gerado pelo `bug-backlog-analyzer` **na mesma
  sessão** — título, descrição, passos de reprodução (explícitos ou
  claramente implícitos na descrição/comentários) e o comportamento esperado
  de cada bug. Esta skill não volta a consultar o Linear; ela reaproveita o
  que a fase 1 já extraiu.
- **Se a fase 1 não rodou nesta sessão**: dizer isso diretamente — "Preciso
  que o `bug-backlog-analyzer` rode primeiro nesta sessão; ele é quem extrai
  descrição, passos de reprodução e comportamento esperado de cada bug" — e
  parar. Não ir buscar as issues direto no Linear como atalho.
- **Saída consumida por**: `whatsapp-qa-agent` (variante freeform), arquivo
  `suite.txt` na raiz do projeto. Formato documentado em `suite.txt.example`
  e validado por `src/suite_file.py` — o parser é estrito: um bloco de
  cenário só aceita as chaves `cenario`, `perfil` e `espera`; qualquer outra
  chave (ex: `issue_key:`) quebra a validação do arquivo antes mesmo de
  conectar no WhatsApp. Linhas começando com `#` são comentário e são
  ignoradas pelo parser — é por aí que o rastreio da issue entra (Passo 4).
- **Personas fixas de teste disponíveis** (não são livres — são as únicas que
  o ambiente de QA reconhece):
  - `paciente` → paciente já cadastrado
  - `novo` → paciente novo, não cadastrado
  - `terceiro` → agendamento feito em nome de um dependente/terceiro
- **Domínios testáveis por conversa** (mapeados aos agentes documentados em
  `docs/agentes/*.md` do `product-docs`): agendamento, agendamento para
  terceiros, agendamento via link (quando o agendamento autônomo está
  inativo), cadastro de leads, disparo automático (respostas a confirmação/
  falta). Qualquer bug fora desses domínios — mesmo que envolva o agente de
  IA de forma indireta, como um bug de exibição no painel de confirmações —
  não é testável por essa via.
- **Fontes suplementares — comportamento correto dos agentes**: duas fontes
  complementares, consultadas juntas para resolver ambiguidade sobre qual é
  o comportamento correto (Passo 3/4) — **nunca** para decidir se um dado
  específico de uma clínica (grade, convênio, valor) está certo ou errado;
  isso continua vindo exclusivamente da issue.
  - `references/agent-rules.md` — resume as regras invioláveis de cada skill
    do agente (`core-scheduling`, `dependents-scheduler`,
    `register-patient`, `via-link`, `automatic-trigger`) e os guardrails de
    código, extraídas de uma cópia local do repositório `ai-agent-flow-api`.
    Descreve o que o código **de fato faz**.
  - `docs/agentes/*.md` do repositório `product-docs`, no computador da
    usuária em `~/Documents/acme-hub/product-docs/docs/agentes/`
    (`agendamento.md`, `agendamento_terceiros.md`, `agendamento_link.md`,
    `cadastro.md`, `disparo_automatico.md`) — a documentação de produto do
    comportamento **pretendido** de cada agente. Ler pelo shell do computador
    (`device_bash`), sem copiar para a nuvem; se a pasta não estiver
    conectada, pedir acesso a `~/Documents/acme-hub/product-docs`.

  São leituras diferentes por natureza — uma é código, a outra é intenção de
  produto. Quando concordam, citar as duas. **Quando divergem entre si** (doc
  desatualizada vs. código, ou o inverso), não decidir qual está certa por
  conta própria — sinalizar essa divergência no resumo final, além de
  qualquer divergência entre a issue e as fontes (ver regra de divergência já
  usada no Passo 3). Se `agent-rules.md` estiver desatualizado ou a usuária
  tiver uma cópia mais recente do `ai-agent-flow-api`, avisar que pode valer
  a pena atualizar (`git pull`) antes de rodar esta skill.
- **Persistência do cenário (sub-issue no Linear)**: cada bug testável tem seu
  cenário guardado numa sub-issue própria da issue principal — título fixo
  **"Cenário de testes - Bug"**, label **`bug-backlog-analyzer`** (criar a
  label no workspace via `create_issue_label` se ainda não existir). A
  descrição da sub-issue contém o bloco `cenario`/`perfil`/`espera` já
  formatado, a seção **Pré-condições** (ver Passo 4), um marcador `Gerado a
  partir da issue atualizada em: <updatedAt>` para detectar desatualização, e
  o aviso de adaptação de dado quando houver. Isso permite reaproveitar o
  cenário de uma issue específica sem precisar rodar a fase 1 de novo na
  mesma sessão — ver Passo 1 e Passo 5.

---

## PASSO 1 — Confirmar a fonte

**Modo lote (padrão):** verificar se o `bug-backlog-analyzer` já rodou nesta
sessão e produziu o painel de bugs. Se não, parar aqui e pedir para rodar a
fase 1 primeiro — ver regra global acima. Se rodou, usar a lista completa de
bugs do painel (todos os status elegíveis da fase 1 — ver "Contexto do
ambiente" do `bug-backlog-analyzer`) como universo de entrada para os próximos
passos.

**Modo issue específica (atalho, não exige a fase 1 nesta sessão):** se a
usuária pedir para gerar, atualizar ou reaproveitar o cenário de UMA issue
específica (por chave, ex: "gera o cenário da IMP-40" ou "atualiza o teste da
IMP-16"), buscar essa issue diretamente via `get_issue`/`list_comments` — sem
exigir que a fase 1 tenha rodado nesta sessão. Esse atalho só vale para
montar/reaproveitar o cenário dessa issue (Passos 2 a 5); não substitui a
classificação completa (relevância, impacto, risco, prioridade) que só a fase
1 faz — se a usuária precisar dessa classificação também, pedir para rodar o
`bug-backlog-analyzer`.

---

## PASSO 2 — Filtrar por escopo testável

Para cada bug do painel, avaliar se o comportamento relatado é reproduzível
numa conversa de WhatsApp com o agente — ou seja, se pertence a um dos
domínios listados no contexto do ambiente (agendamento, agendamento para
terceiros, agendamento via link, cadastro, disparo automático).

Bugs de submódulo de interface (Leads, Chats, Dashboard, Painéis, Envios,
Consumo) ficam sempre fora, mesmo que o agente apareça tangencialmente na
descrição — se o bug em si é sobre uma tela, filtro, listagem ou botão, não é
testável por essa via.

Em caso de dúvida genuína sobre o domínio, tratar como fora de escopo e
sinalizar a dúvida no resumo final, em vez de arriscar gerar um cenário que
não testa nada de fato.

Registrar, para o resumo final, a lista de bugs excluídos por escopo (chave +
título curto).

---

## PASSO 3 — Filtrar por informação suficiente

Dos bugs dentro do escopo, avaliar para cada um se a issue fornece:

- uma descrição clara do problema;
- passos de reprodução — explícitos (numerados na descrição) ou claramente
  dedutíveis do relato (ex: "ao confirmar a consulta, ela desaparece da
  agenda" já implica a sequência "abrir conversa → confirmar consulta →
  checar agenda");
- um comportamento esperado identificável (mesmo que não esteja escrito como
  "esperado: ...", desde que fique claro pela descrição do problema qual
  seria o comportamento correto).

Se qualquer uma dessas três faltar a ponto de exigir suposição para preencher
o cenário, o bug fica de fora. Registrar, para o resumo final, a lista desses
bugs excluídos com o motivo específico (ex: "sem passos de reprodução — só
descreve o sintoma", "comportamento esperado ambíguo — issue não deixa claro
se deveria bloquear ou apenas avisar").

**Antes de excluir um bug por "comportamento esperado ambíguo"**, consultar
`references/agent-rules.md` e `docs/agentes/*.md` (ver "Contexto do
ambiente"): se a regra da skill correspondente, os guardrails, ou a
documentação de produto já deixarem claro qual é o comportamento correto
para aquele tipo de situação, o bug NÃO é ambíguo — usar essa regra como
base do `espera` no Passo 4 em vez de excluir. Só permanece excluído se nem
a issue nem essas fontes esclarecerem o comportamento esperado. Quando isso
acontecer, citar no resumo final qual fonte resolveu a ambiguidade (não só
a issue) — mantém o rastreio de onde veio a conclusão. Se as duas fontes
existirem mas divergirem entre si sobre a regra, sinalizar a divergência em
vez de escolher uma delas por conta própria.

---

## PASSO 4 — Montar o cenário reativo de cada bug elegível

Para cada bug que passou pelos Passos 2 e 3, montar um bloco:

**`cenario`** — reescrever os passos de reprodução como uma instrução em
texto livre, em terceira pessoa, para o simulador de paciente (ex: "agendar
uma consulta de rotina e, durante a conversa, tentar confirmar duas vezes em
seguida"). Preservar fielmente qualquer instrução comportamental explícita da
issue (insistência, repetição, ordem específica de mensagens) — não suavizar
nem generalizar. Se a issue citar uma clínica, médico ou paciente específico
que não exista no ambiente de teste, substituir pela persona fixa mais
próxima preservando o padrão de falha (não o dado literal), e anotar a troca
para o resumo final.

**`perfil`** — mapear para `paciente`, `novo` ou `terceiro` conforme o
contexto do bug (paciente já cadastrado vs. cadastro novo vs. agendamento
para dependente). Default `paciente` se a issue não deixar claro.

**`espera`** — o comportamento CORRETO que o bot deveria demonstrar, nunca o
comportamento com bug (ver regra global). Escrever de forma objetiva e
verificável, do jeito que o `BehaviorJudge` vai julgar contra a transcrição
real da conversa. Quando a issue já deixa claro o que é o certo, escrever
direto a partir dela. Quando a issue descreve o sintoma mas não a regra por
trás (ex: não diz se deveria bloquear, avisar ou transferir), consultar
`references/agent-rules.md` e `docs/agentes/*.md` pela skill/domínio do bug
e citar a regra encontrada em termos objetivos e verificáveis — nunca colar
o trecho bruto do prompt do agente. Se nem a issue nem essas fontes
esclarecerem, o bug já deveria ter sido excluído no Passo 3.

**`pré-condições`** — lista curta (2 a 4 itens) do que precisa existir no
ambiente de teste do `whatsapp-qa-agent` para o cenário fazer sentido: quem
precisa existir (paciente, dependente já cadastrado), qual configuração
específica precisa estar presente (profissional com convênio X aceito,
especialidade Y desabilitada, base de conhecimento sem cartão, bloqueio de
agenda numa data, catálogo de procedimento divergente) e, quando relevante,
o estado prévio necessário (atendimento já registrado na agenda, para um
cenário de reagendamento). Esta skill não tem visibilidade do que já está
configurado no ambiente de teste real — por isso a pré-condição é sempre
declarativa ("precisa existir X"), nunca uma confirmação de que X já existe.
Fechar sempre com uma frase do tipo "Confirmar se isso já existe no ambiente
de teste antes de rodar; se não existir, configurar previamente." — nunca
omitir esse aviso. Quando a issue já cita um dado de produção (clínica,
médico, convênio, procedimento) que foi generalizado no `cenario` (ver
adaptação de dado acima), a pré-condição descreve a versão generalizada, não
o dado literal da issue.

**Rastreio** — imediatamente acima do bloco, uma linha de comentário:

```
# <ISSUE_KEY> — <título curto da issue>
```

Padrão é **um cenário por bug**. Gerar mais de um cenário para o mesmo bug
só quando a própria issue documentar variações de reprodução genuinamente
distintas (ex: o mesmo bug ocorre tanto ao confirmar quanto ao cancelar) —
nesse caso, repetir o comentário de rastreio em cada bloco extra.

---

## PASSO 5 — Sub-issue do cenário (reaproveitar, criar ou atualizar)

Antes de gastar esforço gerando um cenário do zero no Passo 4 para um bug,
checar se já existe um reaproveitável. Fazer isso **por bug**, na ordem
abaixo:

1. **Procurar a sub-issue existente**: usar `get_issue` com
   `includeRelations: true` na issue do bug (ou `list_issues` filtrando por
   `parentId`) e procurar uma sub-issue com título exatamente **"Cenário de
   testes - Bug"**. Se houver mais de uma (não deveria — ver Passo abaixo
   sobre nunca duplicar), usar a mais recente e sinalizar a duplicata no
   resumo final.
2. **Se existir**: ler sua descrição e extrair o marcador `Gerado a partir da
   issue atualizada em: <timestamp>`, o bloco `cenario`/`perfil`/`espera` e a
   seção **Pré-condições** registrados.
   - Se esse `<timestamp>` for **igual** ao `updatedAt` atual da issue
     (mesmo campo que a fase 1 já usa para dedup) **e** o bug não estiver
     marcado para regeneração forçada pela usuária: **reaproveitar** o bloco
     registrado tal como está — não repetir o Passo 4 para esse bug. Marcar
     esse bug como "reaproveitado da sub-issue" no resumo final (Passo 7).
   - Se o `updatedAt` mudou (issue foi editada/comentada desde a última
     geração) ou a usuária pedir explicitamente para regenerar: seguir o
     Passo 4 normalmente e depois **atualizar a mesma sub-issue** (nunca
     criar uma segunda) com o novo conteúdo e o novo `updatedAt`.
3. **Se não existir**: seguir o Passo 4 normalmente e, ao final, **criar uma
   nova sub-issue**:
   - `parentId` = id da issue do bug.
   - `title` = **"Cenário de testes - Bug"** (literal, sem variação).
   - `label` = `bug-backlog-analyzer` — se a label não existir ainda no
     workspace, criar via `create_issue_label` antes de aplicar.
   - `description` = o bloco `cenario`/`perfil`/`espera` formatado de forma
     legível (não precisa ser a sintaxe literal do `suite.txt`, mas
     equivalente) + a seção **Pré-condições** do Passo 4 + a linha `Gerado a
     partir da issue atualizada em: <marcador>` (ver ⚠️ abaixo — não usar o
     `updatedAt` de antes da escrita) + o aviso de adaptação de dado quando
     houver + a data da geração.
   - `assignee` = **`"me"`** — quem pediu a geração (a pessoa autenticada no
     Linear ao rodar esta skill). Isso vale tanto ao criar quanto ao
     regenerar/atualizar uma sub-issue já existente (Passo 5.2), sempre
     refletindo quem pediu a rodada mais recente. Ao só reaproveitar sem
     regenerar, não precisa reatribuir.
4. **Nunca** criar uma segunda sub-issue "Cenário de testes - Bug" para o
   mesmo bug — sempre atualizar a existente. Nunca escrever ou comentar na
   issue principal do bug (ver regra global).

**⚠️ Armadilha confirmada empiricamente — o marcador tem que ser lido DEPOIS
da escrita, nunca antes:** criar (vincular `parentId`) uma sub-issue faz o
Linear atualizar o `updatedAt` da issue-pai automaticamente, para o horário
dessa criação. Se o marcador `Gerado a partir da issue atualizada em:` for
gravado com o `updatedAt` de **antes** de criar/atualizar a sub-issue, ele
nunca mais vai bater com o `updatedAt` atual — a skill vai achar que a issue
mudou e regenerar o cenário **toda vez**, nunca reaproveitando nada. A ordem
correta é: (1) gerar/atualizar o conteúdo da sub-issue, (2) escrever/atualizar
a sub-issue no Linear, (3) **rebuscar a issue-pai** (`get_issue`) e usar o
`updatedAt` retornado **nesse momento** como o valor do marcador — nunca o
`updatedAt` capturado antes do passo 2. (Editar a descrição da sub-issue de
novo depois não bumpa o `updatedAt` da issue-pai outra vez — só a
criação/vínculo inicial faz isso; confirmado testando na prática.)

---

## PASSO 6 — Montar o arquivo

Cabeçalho fixo desta skill (RAG e imagem não fazem parte deste fluxo):

```
repeticoes: 1
rag: false
imagem: false
```

Acrescentar, antes do cabeçalho, um comentário identificando a rodada:

```
# suite.txt gerado pelo bug-validator em <data ISO>
# <N> cenário(s) a partir do painel do bug-backlog-analyzer desta sessão
```

Depois do cabeçalho, um `---` e os blocos de cenário do Passo 4 (ou
reaproveitados do Passo 5), cada um precedido pelo comentário de rastreio e
seguido de `---` antes do próximo.

**A seção Pré-condições NUNCA entra como chave nova dentro do bloco
`cenario`/`perfil`/`espera`** — o parser do `suite.txt` (`src/suite_file.py`)
é estrito e só aceita essas três chaves; qualquer chave extra quebra a
validação do arquivo inteiro antes mesmo de conectar no WhatsApp. As
pré-condições do Passo 4 entram como linhas de comentário (`#`), imediatamente
depois do comentário de rastreio e antes da chave `cenario:` — o parser
ignora comentários em qualquer posição do arquivo, então isso não quebra
nada, mas fica visível para quem for rodar a suíte manualmente.

Ver `references/suite-format.md` para o formato de referência completo
(idêntico ao `suite.txt.example` do `whatsapp-qa-agent`) caso precise
conferir algum detalhe de sintaxe (continuação de linha, valores booleanos
aceitos, etc.).

---

## PASSO 7 — Entregar

Salvar o arquivo como `suite.txt` e entregar via `SendUserFile`.

Junto, no chat, um resumo curto e objetivo:

- quantos bugs entraram como cenário (lista: chave + título curto);
- quantos ficaram fora por escopo, e quais (Passo 2);
- quantos ficaram fora por falta de informação, e o motivo de cada um
  (Passo 3, já considerando a consulta ao `agent-rules.md` e aos `docs/agentes`);
- quais cenários tiveram adaptação de dado (clínica/médico/paciente da issue
  → persona fixa de teste), e qual foi a troca;
- divergências encontradas entre `agent-rules.md` e `docs/agentes` (se houver);
- lembrar que cada cenário entregue (arquivo e sub-issue) inclui uma seção
  de Pré-condições — vale conferir com a usuária se o ambiente de teste do
  `whatsapp-qa-agent` já tem essas condições configuradas antes de rodar a
  suíte;
- por bug, o que aconteceu na sub-issue: **reaproveitada** (sem regenerar),
  **atualizada** (issue tinha mudado) ou **criada** (não existia) — e o link
  da sub-issue.

Não omitir nenhuma dessas partes — mesmo quando a contagem for zero (ex:
"nenhum bug ficou fora por falta de informação nesta rodada").

---

## Fora de escopo desta v1 (propositalmente)

- Rodar a suíte no `whatsapp-qa-agent` (Docker, QR Code, WhatsApp conectado)
  — fica com a usuária, no ambiente dela.
- Ler os relatórios gerados em `reports/` de volta e atualizar o `state.json`
  com o veredito — isso é o `bug-repro-tracker` (fase 3), não esta skill.
- Qualquer escrita no Linear fora da sub-issue "Cenário de testes - Bug" —
  nunca comentar, aplicar label, mudar status ou editar a issue principal do
  bug (ver regra global).
- Bugs de UI/submódulo — sem mecanismo de teste automatizado por essa via.
- Cenários de RAG ou de imagem — fora do escopo deste fluxo de bugs.
---
name: "impedibug-writer"
description: "Registra no Linear um Impedibug, bug de teste ou bug de produção do Acme Flow, no modelo fixo do time, com hipótese de causa e correção no código e pergunta ao dev marcando quem responde."
---

# Impedibug Writer — Acme

Transforma um achado de teste em issue no Linear, sempre no mesmo modelo. Quem decide **se** é
Impedibug ou bug é quem testou (a `qa-chrome-tester` ou a usuária); esta skill cuida **de como**
registrar.

Entrada mínima: issue afetada (história), o que foi feito, esperado e fonte, observado, ambiente e
evidência. Se faltar algo indispensável, perguntar só isso.

Não faz: decidir veredito, executar teste, comentar reteste ou mudar status no reteste (isso é da
`qa-chrome-tester`).

---

## Passo 1 — Classificar

| Tipo | Quando | Como registra |
|---|---|---|
| **Impedibug** | Achado em teste antes do deploy que atende a pelo menos um critério (abaixo) — inclui **todo** defeito introduzido pela feature em validação | Filho da história, label `Impedibug`, Urgente |
| **Bug de produção** | Falha num teste em produção (P1…Pn, Modo produção da `qa-chrome-tester`) | Label `Bug`, **relacionado** à issue principal (não é filho), título com `[Prod]` |
| **Bug comum** | Achado antes do deploy que **já existia antes da feature** e não atende a nenhum critério | Só se a usuária pedir; label `Bug`, relacionado à história |

Critérios de Impedibug (citar qual):
1. Quebra critério de aceite.
2. Regressão comprovada por referência anterior comparável.
3. Perde, persiste errado ou expõe dado de outra pessoa/empresa.
4. Impede concluir a tarefa sem contorno viável.
5. Defeito encontrado na validação e introduzido pela feature — visual, texto, cor, alinhamento,
   layout, tooltip ou nomenclatura incluídos. Regra do time: tudo o que vem da feature é Impedibug,
   nunca bug comum (fonte: Júlia Albuquerque, QA, 29/10/2026). Na seção "Critério de Impedibug"
   escrever: "5 — Defeito encontrado na validação e introduzido pela feature (fonte: Júlia
   Albuquerque, QA, 29/10/2026)", somando 1–4 quando também se aplicarem.

Regra de negócio definida pela usuária durante o teste vale como fonte do esperado: citar
"fonte: [nome], QA, [data]".

---

## Passo 2 — Duplicado

Buscar nos filhos da história e do épico (`list_issues` com `parentId`, label `Impedibug`, status
diferente de `Discarded`), nas issues relacionadas à história (`get_issue` com
`includeRelations: true`) e nos comentários deles. Mesmo defeito → atualizar o existente com o
contexto novo, não abrir outro.

---

## Passo 3 — Hipótese no código (somente consulta)

Obrigatório quando a história tiver PR ou branch anexado e o clone estiver em `~/repos`
(`$HOME/mnt/<repo>` via `device_bash` depois de conectado).

- **Conectar antes:** se `device_list_dir` em `~/repos/<repo>` devolver só nomes (pasta não
  conectada), pedir com `device_request_folder_access` os repos dos PRs **antes** de montar o texto.
  Não registrar sem a seção de código só porque a pasta não estava conectada; omitir apenas se a
  usuária recusar, o computador estiver offline ou o código não tiver o ponto com segurança, e dizer
  isso no chat. Se o GitHub não estiver liberado na sessão, usar o clone local, não desistir.
- **Atualizar o código na hora antes de ler** (item 4 do Passo 0 da `leitor-pr`: grava
  `~/repos/.automacao/pedido-atualizacao` e espera o `status.txt` mudar). Nunca pedir para a
  usuária rodar `atualizar-repos`. Se a `qa-chrome-tester` já atualizou nesta execução, não
  repetir.
- Ler a versão **que está no ambiente testado**: o commit citado pelo dev no comentário de deploy
  (ex.: `dev@alpha`), se existir localmente (`git cat-file -t <commit>`); senão, `origin/<branch>`.
- **Somente consulta**, mesmas regras da `leitor-pr`: só `git -C <repo> log/show/diff/grep/blame`,
  conferir antes que o push aponta para `SOMENTE_LEITURA`. Nunca checkout, commit, push ou editar.
- Ler a versão testada: `git show origin/<branch>:<arquivo>` (PR aberto) ou o merge commit. Bug de
  produção → a versão que está em `origin/develop` (ou a branch de release, se houver).
- Achar o ponto provável: a regra, o filtro, a condição ou a validação ligada ao comportamento
  observado (`git grep` em nomes de função, constantes, mensagens de erro vistas na tela/rede).
- Trecho curto (até ~10 linhas), com `repo:arquivo:linha` e a branch/commit lido.
- Sugestão de correção descreve **comportamento** ("aceitar também Cancelar e Remarcar no
  filtro"), não refatoração nem estilo. Apontar efeitos colaterais conhecidos (outras telas que
  usam o mesmo código).
- **Sem confiança, sem seção.** Se não achar o ponto com segurança, omitir as duas seções — nunca
  inventar trecho, linha ou causa.
- **Revisão independente (obrigatória antes de montar o texto):** com a hipótese pronta, abrir um
  subagente revisor (ferramenta `Agent`) que **não** recebe o raciocínio de quem achou a causa.
  Passar só: comportamento observado, esperado e fonte, repo, branch/commit lido e a hipótese
  (`repo:arquivo:linha`, causa e sugestão de correção). O revisor relê o código por conta própria,
  com as mesmas regras de somente consulta, e responde:
  - **Confirma:** a causa explica o observado e a correção resolve sem quebrar quem usa o mesmo
    código.
  - **Ajusta:** a causa está perto, mas o ponto, a linha ou a correção mudam (dizer o quê, com
    `repo:arquivo:linha`).
  - **Refuta:** a causa não explica o observado (dizer por quê).
  Também aponta efeitos colaterais que faltaram (outras telas e fluxos que usam o mesmo código).
  Confirmada → seguir. Ajustada → usar a versão ajustada. Refutada → refazer a busca **uma vez**
  levando em conta a objeção e revisar de novo; se ainda não fechar, omitir as duas seções e dizer
  no chat que a hipótese não passou na revisão. Nunca publicar hipótese não revisada.

---

## Passo 4 — Montar o texto (modelo fixo)

Título: `[Tela/fluxo] o que falha quando [condição]` — curto, sem jargão. Bug de produção começa
com `[Prod]`.

```
> ⚠️ **DECISÃO NECESSÁRIA — [tema]**            ← só se houver decisão em aberto
> [o que precisa ser decidido e por quê]

## Contexto
Issue · PRs · ambiente · canal/usuário · data
(produção: clínica e paciente liberados, e o teste P que falhou)

## Regra esperada
[regra] (fonte: issue / PO / QA, data)

## Passos
1. …

## Esperado × Observado
**Esperado:** …
**Observado:** …

## Frequência
[sempre / N de M / intermitente — como reproduz]

## Critério de Impedibug  ← bug de produção: "## Impacto em produção" (quem é afetado e como)
[qual dos 5 e por quê]

## 🔍 Possível causa no código (hipótese)
`repo:arquivo:linha` (branch/commit lido)
```[linguagem]
[trecho curto]
```
Por que pode ser aqui: …

## 💡 Sugestão de correção (hipótese)
…

Revisão independente: [confirmada | ajustada — o que mudou]

> Leitura do código feita pela QA, somente consulta, e conferida por um revisor independente. É
> uma possibilidade para agilizar a investigação, não um diagnóstico — a correção é decisão do dev.

## Evidência
[prints anotados / GIF / trecho mínimo de rede]
```

- Tabelas quando houver vários itens afetados (ex.: lista de templates fora).
- Nunca expor token, cookie, header de autenticação ou dado real de paciente.
- Referência de formato: BET-1092.

---

## Passo 5 — Criar no Linear

**Impedibug:**
- `save_issue` com: **pai = história afetada** (nunca a sub-issue de QA — é assim que a
  `qa-issue-report` encontra os Impedibugs), time da história, **label só `Impedibug`**,
  **prioridade Urgente**, **sem responsável**.
- **Sem projeto:** o Linear herda o projeto do pai; se vier preenchido, limpar
  (`save_issue` com `project: null`).
- Status inicial **To Fix** (conferir o nome real com `list_issue_statuses`). Não inventar IDs.

**Bug de produção e bug comum:**
- `save_issue` **sem pai**, time da história, **label `Bug`**, `relatedTo` = a issue principal,
  **sem responsável**, sem projeto. Prioridade pela gravidade observada (Urgente só se impede o uso
  ou expõe dado); na dúvida, perguntar.
- Status inicial **To Fix**. Comentar na issue principal uma linha com o link do bug.

**Todos:**
- Relacionar outros bugs/histórias quando pertinente.
- Evidência em imagem/GIF: `prepare_attachment_upload` (tipo e tamanho exato em bytes) e `PUT`
  com `curl --data-binary` usando os headers assinados sem alterar; a URL expira em ~60 s. Conferir
  sucesso antes de usar o `assetUrl`. Se falhar, deixar a evidência descrita e avisar.

---

## Passo 6 — Perguntas para o dev

Se houver dúvida ou decisão em aberto: **comentário separado** na issue criada, começando pela
menção.

- Dev = responsável (`assignee`) da história; se vazio, autor dos commits do PR
  (`git -C <repo> log --format='%an <%ae>' <intervalo> | sort -u`). PO = criador da história, se a
  dúvida for de regra de negócio.
- `displayName` via `list_users`; mencionar como `@displayName`. Nunca publicar pergunta sem
  menção; se não achar ninguém, avisar a usuária.
- A descrição não leva menção nem pergunta solta — decisão em aberto vai no destaque do topo.

---

## Passo 7 — Ajustes depois

- Interpretação corrigida: atualizar título, descrição e evidência e registrar a correção em
  comentário.
- Aberto por engano: status **Discarded** (a `qa-issue-report` ignora), com justificativa.
- Pedido de ajuste da usuária ("coloca em destaque", "marca o dev"): atualizar a descrição com
  `patch` (sem reescrever o resto) e/ou comentar.

Fechar mostrando no chat: chave, link, título e o que foi marcado.
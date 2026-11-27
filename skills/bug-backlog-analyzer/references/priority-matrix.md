# Matriz de Prioridade — Bug Backlog Analyzer

Duas réguas são usadas, **de forma independente uma da outra**: o GUT (já em
uso pelos times IMP Flow e Acme Suporte) e o P0-P3 (leitura executiva
própria desta skill). Não existe conversão entre as duas — cada uma é
calculada a partir da mesma análise de impacto/risco, mas pode divergir, e
isso é esperado.

**Esta matriz vale igualmente para os dois boards da skill** (IMP Flow e
Acme Suporte, sub-time Bugs, recorte Flow) — não existe uma versão separada do
P0-P3 para o Suporte.

⚠️ **No board Acme Suporte, não confundir com as labels do próprio time.**
O time de Suporte usa uma label de severidade própria (`ALTO` / `MÉDIO` /
`BAIXO` / `PRIORIZADO`, grupo `IMPACTO`) e uma label `Acionamentos N`
(quantas vezes aquele chamado já foi reportado). Os nomes `ALTO`/`MÉDIO`/
`BAIXO` coincidem por acaso com os apelidos de P1/P2/P3 abaixo, mas são
réguas diferentes, calculadas por pessoas diferentes, em momentos
diferentes — **não são a mesma coisa e podem divergir**. As duas labels do
Suporte entram no painel só como informação lateral (Passo 6/9), nunca
para calcular ou substituir o GUT ou o P0-P3 sugeridos por esta skill.

---

## GUT — Gravidade × Urgência × Tendência

Escala já usada no board (labels `GUT 1` a `GUT 125`). Cada fator vai de 1 a 5.

**Gravidade** — quão grave é o dano causado se o bug se manifestar de novo:
- 1 — impacto cosmético, sem consequência funcional
- 2 — impacto pequeno, funcionalidade continua utilizável
- 3 — impacto real, mas com workaround conhecido
- 4 — impacto significativo, sem workaround, funcionalidade comprometida
- 5 — impacto severo (perda de agendamento real, paciente não atendido,
  dado incorreto persistido)

**Urgência** — quão rápido precisa ser resolvido:
- 1 — sem prazo, pode esperar vários ciclos
- 2 — pode esperar, mas vale olhar em breve
- 3 — deveria ser resolvido no próximo ciclo
- 4 — precisa de atenção esta semana
- 5 — precisa de ação imediata (fluxo crítico ativo quebrado agora)

**Tendência** — se nada for feito, tende a piorar?
- 1 — ocorrência aparentemente isolada, sem evidência de repetição nem
  mecanismo conhecido de propagação (não usar "provavelmente some
  sozinho" como justificativa — isso contradiria a regra global de nunca
  assumir que um bug parou de acontecer por falta de evidência)
- 2 — pouca chance de piorar
- 3 — pode se repetir com a mesma frequência atual
- 4 — tende a aumentar em frequência ou afetar mais clínicas
- 5 — tende a piorar rapidamente ou se espalhar para outros fluxos

`score = G × U × T`. Indicar o label `GUT <score>` mais próximo **dentre os
que foram confirmados numa busca real das labels existentes no time** (ver
Passo 1 e Passo 6 do SKILL.md) — nunca supor que um valor existe sem
checar. Se o bug já tiver uma label GUT, mostrar a atual ao lado da
sugerida sem sobrescrever — a decisão de trocar a label é da usuária.

---

## P0-P3 — Leitura executiva

## P0 — CRÍTICO
Usar somente quando existir impacto severo:
- sistema indisponível;
- perda de dados;
- corrupção de dados;
- fluxo crítico (agendamento) completamente indisponível;
- impacto generalizado (várias clínicas simultaneamente).

P0 exige evidência forte. Não usar P0 baseado somente em hipótese ou em
título alarmante da issue.

## P1 — ALTO
Usar quando:
- fluxo importante está quebrado (ex: confirmação não persiste na agenda);
- muitas clínicas/pacientes podem ser afetados;
- não existe workaround;
- existe impacto significativo no negócio (paciente não atendido);
- existe risco relevante de regressão ou de integração.

## P2 — MÉDIO
Usar quando:
- existe impacto real, mas o fluxo continua utilizável;
- existe workaround (ex: SUP reagenda manualmente);
- o problema afeta um cenário específico, não o fluxo principal.

## P3 — BAIXO
Usar quando:
- impacto pequeno ou cosmético;
- caso extremamente específico;
- pouca ou nenhuma consequência funcional real.

---

## Risco — Alto / Médio / Baixo

Régua própria para a classificação de risco do Passo 5 do SKILL.md,
independente do P0-P3 (o P0-P3 mistura impacto e risco numa leitura
executiva única; esta régua isola só o risco, fator a fator). Vale
igualmente para os dois boards da skill.

Avaliar os quatro fatores abaixo individualmente — negócio, operacional,
regressão, integração — cada um como presente/relevante ou não, com base no
que a issue e o histórico realmente descrevem (nunca por título ou
urgência declarada):

- **Alto** — dois ou mais fatores relevantes ao mesmo tempo (ex: risco de
  negócio real **e** risco de integração com sistema externo), ou um único
  fator com consequência severa e concreta (ex: risco de dado do cliente
  corrompido).
- **Médio** — exatamente um fator relevante, com consequência real mas não
  severa (ex: só risco operacional — retrabalho do time de SUP — sem
  indício dos demais).
- **Baixo** — nenhum fator relevante identificado nas evidências
  disponíveis, ou o único fator presente tem consequência mínima.

Se a informação disponível não for suficiente para avaliar um fator,
declarar isso explicitamente ("não é possível avaliar risco de integração
com a informação atual") em vez de presumir "baixo" por omissão.

---

## Regras

Nunca elevar prioridade (nem GUT, nem P0-P3, nem a classificação de risco
acima) apenas por:
- título alarmante;
- urgência declarada pelo criador da issue sem evidência de impacto real;
- bug antigo (idade não é gravidade);
- quantidade de comentários.

Sempre considerar impacto e risco reais, apurados nos Passos 5 e 6 da skill.

Se houver dúvida entre duas prioridades (em qualquer uma das duas escalas):
- no GUT, escolher o score mais baixo (menos grave);
- no P0-P3, escolher a prioridade menos urgente (o número mais alto — ex.:
  P2 em vez de P1; P0 é a mais crítica, não a "menor");
- explicar a incerteza;
- recomendar validação como próxima ação em vez de fechar a classificação.

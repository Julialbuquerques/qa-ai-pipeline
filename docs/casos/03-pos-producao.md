# Caso 3: aprender com os bugs que escapam

**Resultado:** o pipeline não termina no deploy. Cada bug que chega à produção é classificado pelo motivo do escape, e os bugs dos agentes de IA do WhatsApp são reproduzidos de forma sistemática antes de voltar para o time.

## Problema

Bugs de produção chegavam pelo Suporte sem ligação com o QA: ninguém sabia se havia caso de teste para aquele cenário. E bugs de agentes conversacionais são difíceis de reproduzir, porque dependem do diálogo, do perfil do paciente e do momento.

## Solução: dois fluxos

**1. Análise de escape.** Para cada bug do Suporte, a skill busca CTs nas sub-issues de QA e no Testmo e classifica o motivo em uma categoria:

| Cód. | Categoria |
| --- | --- |
| A | Não havia CT |
| B | Regressão sem suíte |
| C | CT insuficiente |
| D | Risco aceito |
| E | Fora do alcance de QA |
| F | Anterior ao processo |
| N | Não determinável |

Toda classificação cita a fonte e tem um nível de confiança. Os casos sem CT (A) viram lições para novos CTs.

**2. Bugs de agentes de IA, em três fases.**

```mermaid
flowchart LR
    B[(Backlog de bugs)] --> A1[bug-backlog-analyzer<br/>prioridade, causa, duplicatas]
    A1 --> A2[bug-validator<br/>suíte de cenários]
    A2 --> E[execução da suíte<br/>contra o agente]
    E --> A3[bug-repro-tracker<br/>reproduziu ou não]
    A3 --> B
```

## Decisão de design

Os dois fluxos são só leitura no backlog: analisam e comentam, mas não mudam status nem prioridade. A decisão continua com o time.

## Resultado

- 122 bugs triados em dois backlogs, cada um com prioridade (GUT e P0–P3), nível de confiança e próxima ação
- 80 com hipótese de causa
- 27 apontados como possível duplicata
- 27 cenários de teste reproduzíveis gerados

Isso fecha o ciclo: falha em produção → causa → nova cobertura. É o que diferencia um processo de qualidade de uma etapa de teste.

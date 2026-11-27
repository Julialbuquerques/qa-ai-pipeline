# Formato dos relatórios reativos (whatsapp-qa-agent)

Referência dos campos relevantes de `reports/report_<timestamp>_<slug>.json`,
gerados por `src/reports/builder.py` (`build_reactive_report`) e enriquecidos
em `src/orchestrator.py` depois do julgamento de comportamento. Consultar
quando houver dúvida sobre qual campo usar para casar um relatório a um bug.

## Por que `expected_behavior` é a única chave de correspondência confiável

O relatório **não guarda** a chave da issue nem o texto literal de `cenario:`.
Os campos que existem e o que cada um vale para efeito de correspondência:

| Campo | Origem | Confiável para casar com o bug? |
|---|---|---|
| `summary.scenario` | `slug` gerado livremente por uma IA (`ScenarioInterpreter`), a partir do `cenario:` — snake_case, até 40 caracteres | Não — não é determinístico, pode colidir entre cenários parecidos |
| `summary.goal` | Também gerado pela IA a partir do `cenario:` — é uma paráfrase, não o texto original | Não — não bate literalmente com nada do `suite.txt` |
| `summary.expected_behavior` | Copiado **literalmente** do campo `espera:` do bloco de cenário no `suite.txt`, sem passar por nenhuma IA | **Sim** — é o único campo que preserva o texto exato que o `bug-validator` escreveu |

Por isso esta skill casa relatórios a bugs comparando `summary.expected_behavior`
(normalizado) contra o texto de `espera:` de cada bloco do `suite.txt`
(também normalizado) — nunca pelo nome do arquivo, pelo `scenario` (slug) ou
pelo `goal`.

## Estrutura completa de um relatório reativo

```json
{
  "summary": {
    "generated_at": "2026-08-18T21:03:12.481Z",
    "scenario": "agendar_consulta_com_medico_e_confirmar",
    "goal": "Agendar uma consulta com qualquer médico disponível e confirmar o horário oferecido",
    "total_turns": 6,
    "timeouts": 0,
    "goal_achieved": true,
    "finish_reason": "objetivo concluído",
    "response_rate": "100%",
    "expected_behavior": "deve oferecer e confirmar apenas horários em que o profissional realmente tenha grade disponível naquele dia; nunca deve concluir um agendamento em um horário que não conste como disponível na agenda real",
    "behavior_verdict": {
      "passed": false,
      "justification": "O chatbot confirmou o agendamento no turno 4 sem verificar disponibilidade real — trecho: 'Chatbot: Perfeito! Agendamento confirmado para quinta às 15h.' O paciente não mencionou nem foi avisado de nenhuma restrição de agenda."
    }
  },
  "exchanges": [
    {"sent": "...", "received": "...", "timed_out": false, "timestamp": "..."}
  ],
  "attendance_verification": null
}
```

## Distinguindo relatório reativo de relatório RAG/imagem

Ambos são salvos com o mesmo padrão de nome (`report_<timestamp>_<slug>.json`)
— o nome do arquivo não diferencia o tipo. Use a estrutura:

- **Reativo** (o que esta skill processa): tem `exchanges` (lista) e
  `summary.expected_behavior` + `summary.behavior_verdict`.
- **RAG ou imagem** (ignorar): tem `results` (lista) em vez de `exchanges`, e
  o `summary` tem `total`/`passed`/`failed`/`by_category` em vez de
  `expected_behavior`.

## Normalização de texto para comparação

Antes de comparar `summary.expected_behavior` (do relatório) com o `espera:`
extraído do `suite.txt`:

1. Juntar linhas de continuação do `espera:` no `suite.txt` com um espaço
   simples (replicando o comportamento do parser real: `_parse_blocks` em
   `src/suite_file.py` faz `f"{anterior} {linha}".strip()`).
2. Colapsar qualquer sequência de espaços/quebras de linha em um espaço só,
   em ambos os lados.
3. `strip()` nas duas pontas.
4. Comparar como string exata (case-sensitive — o `espera:` não passa por
   normalização de acentos/maiúsculas no parser, só `perfil`/`rag`/`imagem`
   passam).

Se não bater mesmo depois disso, é "não correspondido" — não tentar
similaridade aproximada (distância de edição, etc.), que arrisca casar um
relatório com o bug errado silenciosamente.

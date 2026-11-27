# Formato do `suite.txt` (whatsapp-qa-agent)

Referência de sintaxe, espelhando `suite.txt.example` do projeto
`whatsapp-qa-agent` e o parser em `src/suite_file.py`. Consultar quando
houver dúvida sobre algum detalhe ao montar o arquivo no Passo 5 da skill.

## Estrutura

- Linhas começando com `#` são comentário; linhas em branco são ignoradas.
  Ambas podem aparecer em qualquer lugar do arquivo, inclusive dentro de um
  bloco de cenário — é assim que o comentário de rastreio da issue (Passo 4
  da skill) convive com o bloco sem quebrar o parser.
- Uma linha com apenas `---` separa blocos.
- O bloco ANTES do primeiro `---` é o cabeçalho (configuração global).
- Cada bloco DEPOIS de um `---` é um cenário reativo.
- Uma linha que não começa com `chave:` é tratada como continuação da chave
  anterior — por isso valores longos (`cenario`, `espera`) podem quebrar em
  várias linhas, desde que a linha seguinte não abra com uma chave nova.

## Cabeçalho — chaves aceitas

| Chave | Obrigatória | Default | Valor |
|-------|-------------|---------|-------|
| `repeticoes` | não | `1` | inteiro positivo — quantas vezes cada cenário roda |
| `rag` | não | `false` | `true` abre a seleção de categorias RAG no CLI |
| `imagem` | não | `false` | idem, para cenários de imagem |

Esta skill sempre usa `repeticoes: 1`, `rag: false`, `imagem: false` — RAG e
imagem pertencem a outro fluxo, fora do escopo de validação de bugs.

## Bloco de cenário — chaves aceitas

O parser é estrito: **só** estas três chaves são válidas dentro de um bloco
de cenário. Qualquer outra (incluindo algo como `issue_key:`) faz a
validação falhar antes de qualquer conexão com o WhatsApp.

| Chave | Obrigatória | Default | Valor |
|-------|-------------|---------|-------|
| `cenario` | sim | — | o que testar, em texto livre, 3ª pessoa |
| `perfil` | não | `paciente` | `paciente` \| `novo` \| `terceiro` |
| `espera` | sim | — | comportamento CORRETO esperado do bot |

Acentos e maiúsculas não importam nos valores.

## Exemplo completo

```
# suite.txt gerado pelo bug-validator em 2026-08-18
# 2 cenário(s) a partir do painel do bug-backlog-analyzer desta sessão

repeticoes: 1
rag: false
imagem: false

---
# IMP-42 — Confirmação de consulta não persiste na agenda
cenario: agendar uma consulta de rotina com qualquer horário disponível e,
         ao final, confirmar o agendamento
perfil: paciente
espera: deve confirmar o agendamento e persistir corretamente na agenda
        da unidade, sem exigir uma segunda confirmação

---
# IMP-58 — Cadastro aceita CPF com dígito verificador inválido
cenario: fazer um cadastro novo insistindo em usar um CPF com dígito
         verificador inválido
perfil: novo
espera: deve recusar o CPF inválido, explicar o motivo e nunca concluir
        o cadastro com esse CPF
```

## Erros comuns que o parser rejeita

- Chave desconhecida num bloco de cenário (ex: `issue_key:`, `severidade:`).
- `cenario` ou `espera` vazios ou ausentes.
- `perfil` fora de `paciente` / `novo` / `terceiro`.
- `repeticoes` não numérico ou ≤ 0.
- `rag` / `imagem` com valor que não seja booleano (`true`/`false`,
  `sim`/`nao`, `1`/`0`).

Todos os erros são listados de uma vez, com o número da linha, antes de
qualquer tentativa de conexão com o WhatsApp — não há execução parcial.

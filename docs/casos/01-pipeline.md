# Caso 1: pipeline de QA com agentes de IA

**Resultado:** um pipeline de 23 skills e agentes que leva cada issue da análise de requisitos ao pós-produção, em operação em 4 times de produto. Em 5 meses, validou mais de 110 entregas e barrou quase 200 defeitos antes do deploy.

## Problema

O QA dependia de etapas manuais e desconectadas. A documentação ficava desatualizada, os casos de teste eram reescritos à mão em cada ferramenta e não havia rastro entre issue, teste e execução. Com vários times entregando em paralelo, isso não escalava.

## Solução

Separei o ciclo em etapas com uma responsabilidade cada e criei uma skill por etapa. A saída de uma é a entrada da próxima:

1. **Análise documental:** compara a issue com a documentação e gera um bloco `documentation:` com regras de negócio, documentos impactados e nível de confiança.
2. **Desenho de CTs:** recebe a issue e o bloco, separa os casos entre repositório (regressão) e sessão exploratória por criticidade e entrega um YAML para revisão.
3. **Publicação:** o YAML aprovado vira sub-issue de QA no Linear e casos e sessões no Testmo, com rastreabilidade entre os três.
4. **Execução assistida:** os CTs rodam no navegador, com retestes e testes em produção, e cada defeito vira um registro padronizado.
5. **Automação:** os CTs marcados como Automação viram testes Playwright em PR de rascunho ([caso 2](02-automacao-e2e.md)).
6. **Pós-produção:** bugs que escapam são analisados e voltam como cobertura nova ([caso 3](03-pos-producao.md)).

Diagrama completo em [arquitetura.md](../arquitetura.md).

## Decisões de design

- **Revisão humana nos pontos de risco:** CTs gerados para revisão, PRs em rascunho, automação travada até os `data-testid` chegarem.
- **Idempotência:** exportadores checam duplicatas e atualizam por trecho, sem apagar ajustes feitos à mão.
- **Padrão fixo:** modelos de bug, convenção de commits e estrutura do Testmo iguais para todo o time.

## Resultados

| Mês (2026) | Defeitos barrados antes do deploy |
| --- | --- |
| Jun | 6 |
| Jul | 9 |
| Ago | 22 |
| Set | 34 |
| Out | 106 |
| Nov (até dia 27) | 21 |

Os defeitos vão de regras de negócio e APIs a integrações, responsividade e acessibilidade (contraste e navegação por teclado).

## Aprendizados

Cada ajuste veio de uma falha real em uso:

- **O agente não pode revisar o próprio trabalho.** O registro de bug ganhou um revisor independente antes de ir para o Linear, o que corta falsos positivos.
- **Testar o deploy errado custa caro.** A execução passou a conferir a versão em ambiente antes de começar e a reprovar na hora qualquer erro 5xx.
- **Exportar não pode apagar trabalho humano.** A publicação no Linear passou a atualizar por trecho, e a do Testmo ganhou checagem de duplicatas. O exportador por CSV foi aposentado em favor da API.
- **Escopo de automação precisa de filtro explícito.** Só os CTs do repositório marcados como Automação seguem para o Playwright.
- **Rodar duas vezes não pode duplicar.** O rastreador de reprodução passou a ignorar relatórios já registrados.

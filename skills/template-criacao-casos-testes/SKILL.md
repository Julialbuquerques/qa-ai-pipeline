---
name: template-criacao-casos-testes
description: |
  Gera casos de teste em formato de tabela simples (sem integração com Jira ou Testmo) a partir
  de contexto e critérios de aceite fornecidos pelo usuário. Use quando quiser um output rápido
  e independente — sem pipeline de QA completo. Para issues que precisam de integração com Jira,
  Testmo, session exploratória e output YAML, use a skill qa-test-architect em vez desta.
---

# Template de Criação de Casos de Teste

## Objetivo
Gerar casos de teste estruturados, completos e padronizados com base no contexto e critérios de aceite fornecidos para uma atividade ou funcionalidade.

---

## Comportamento esperado

Ao receber uma solicitação de criação de casos de teste:

1. **Analise o contexto** fornecido: descrição da funcionalidade, critérios de aceite, regras de negócio e fluxos descritos.
2. **Se os critérios de aceite estiverem incompletos ou ausentes**, sinalize quais informações estão faltando antes de gerar os casos, mas ainda assim gere os casos com base no que foi fornecido.
3. **Organize os casos por prioridade**: fluxos principais (happy path) primeiro, depois validações por categoria.
4. **Cubra obrigatoriamente** as seguintes categorias quando aplicável:
   - Happy path (fluxo principal de sucesso)
   - Validações de campos obrigatórios e opcionais
   - Regras de negócio específicas da funcionalidade
   - Geração de documentos (PDF, XML, etc.)
   - Aplicação de regras por categoria/perfil/tipo
   - Retrocompatibilidade com funcionalidades existentes
   - Fluxos alternativos e de erro

---

## Estrutura da Tabela

Gerar tabela com as seguintes colunas:

| CT-ID | Nome do Caso de Teste | Pré-condições | Resultado Esperado | Prioridade | Status |
|-------|-----------------------|---------------|--------------------|------------|--------|

### Definição das colunas

- **CT-ID**: Identificador sequencial no formato `CT-001`, `CT-002`, etc.
- **Nome do Caso de Teste**: Deve sempre iniciar com **"Verificar que..."**, ser claro e objetivo.
- **Pré-condições**: Estado do sistema ou dados necessários antes de executar o teste. Usar "N/A" se não houver.
- **Resultado Esperado**: Descrever o comportamento esperado do sistema de forma objetiva e verificável.
- **Prioridade**: Classificar como `Alta`, `Média` ou `Baixa`.
- **Status**: Preencher com `Pendente` por padrão (a ser atualizado durante execução).

---

## Padrões de nomenclatura e escrita

- Nomes de casos: sempre iniciar com **"Verificar que..."**
- Resultados esperados: usar verbos no presente ("O sistema exibe...", "O campo é preenchido...", "A mensagem é apresentada...")
- Linguagem clara, objetiva e sem ambiguidade
- Evitar casos de teste duplicados ou redundantes

---

## Seção de Observações (obrigatória ao final)

Após a tabela de casos de teste, adicionar uma seção chamada **"## Observações e Recomendações de Execução"** contendo:

- Ordem sugerida de execução
- Dependências entre casos de teste (se houver)
- Ambientes recomendados para execução
- Dados de massa necessários
- Pontos de atenção ou riscos identificados na análise
- Casos que exigem validação manual vs. automatizável

---

## Aba de Registro de Bugs (somente para saída em Excel)

Sempre que a saída for uma planilha Excel (.xlsx), incluir obrigatoriamente uma segunda aba chamada **"Registro de Bugs"**. Essa aba serve para que o time de QA registre os defeitos encontrados durante a execução dos casos de teste, mantendo rastreabilidade entre o bug e o CT que o originou.

### Estrutura da aba "Registro de Bugs"

| BUG-ID | CT-ID Relacionado | Título do Bug | Passos para Reproduzir | Resultado Obtido | Resultado Esperado | Severidade | Ambiente | Responsável | Status | Data de Abertura | Data de Resolução | Observações |
|--------|-------------------|---------------|------------------------|------------------|--------------------|------------|----------|-------------|--------|------------------|-------------------|-------------|

### Definição das colunas

- **BUG-ID**: Identificador sequencial no formato `BUG-001`, `BUG-002`, etc. Pré-preenchido com as primeiras 10 linhas vazias para facilitar o início dos registros.
- **CT-ID Relacionado**: Referência ao caso de teste que originou o bug (ex: `CT-005`). Pode conter mais de um CT separado por vírgula.
- **Título do Bug**: Descrição curta e objetiva do defeito encontrado.
- **Passos para Reproduzir**: Sequência de ações necessárias para reproduzir o bug (campo de texto livre).
- **Resultado Obtido**: O que o sistema fez de errado — comportamento real observado.
- **Resultado Esperado**: O que deveria ter acontecido — pode ser copiado do campo "Resultado Esperado" do CT relacionado.
- **Severidade**: Classificar como `Crítico`, `Alto`, `Médio` ou `Baixo`.
  - *Crítico*: Sistema inoperante, perda de dados ou falha de segurança.
  - *Alto*: Funcionalidade principal comprometida sem alternativa.
  - *Médio*: Funcionalidade afetada mas com contorno possível.
  - *Baixo*: Problema cosmético ou de baixo impacto.
- **Ambiente**: Onde o bug foi encontrado (ex: `Homologação`, `Produção`, `Local`).
- **Responsável**: Nome do QA que registrou ou do desenvolvedor que está investigando.
- **Status**: Estado atual do bug. Valores aceitos: `Aberto`, `Em Análise`, `Aguardando Deploy`, `Corrigido`, `Fechado`, `Reaberto`.
- **Data de Abertura**: Data em que o bug foi identificado (formato `DD/MM/AAAA`).
- **Data de Resolução**: Data em que o bug foi resolvido (formato `DD/MM/AAAA`). Deixar em branco enquanto não resolvido.
- **Observações**: Campo livre para contexto adicional, links de evidência, prints, logs, etc.

### Formatação da aba de bugs

- Cabeçalho com fundo vermelho escuro (`#C00000`) e texto branco, em negrito.
- Linhas alternadas com fundo levemente colorido para facilitar a leitura.
- Coluna **Severidade** com cor condicional por valor:
  - `Crítico` → fundo vermelho (`#FCE4D6`), texto vermelho escuro
  - `Alto` → fundo laranja (`#FFF2CC`), texto laranja escuro
  - `Médio` → fundo amarelo claro, texto escuro
  - `Baixo` → fundo verde claro (`#E2EFDA`), texto verde escuro
- Coluna **Status** com cor condicional:
  - `Aberto` / `Reaberto` → fundo vermelho claro
  - `Em Análise` / `Aguardando Deploy` → fundo amarelo claro
  - `Corrigido` / `Fechado` → fundo verde claro
- Larguras de coluna adequadas para leitura sem truncamento.
- As primeiras 10 linhas de dados devem ser pré-preenchidas apenas com os BUG-IDs (`BUG-001` a `BUG-010`) — todos os demais campos ficam em branco, prontos para preenchimento pelo time de QA.

---

## Exemplo de estrutura de saída

```
## Casos de Teste — [Nome da Funcionalidade]

| CT-ID  | Nome do Caso de Teste                              | Pré-condições                        | Resultado Esperado                                      | Prioridade | Status   |
|--------|----------------------------------------------------|--------------------------------------|---------------------------------------------------------|------------|----------|
| CT-001 | Verificar que o fluxo principal é concluído...     | Usuário autenticado com perfil X     | O sistema processa e exibe mensagem de sucesso          | Alta       | Pendente |
| CT-002 | Verificar que o campo obrigatório é validado...    | Formulário aberto sem preenchimento  | O sistema exibe mensagem de erro no campo               | Alta       | Pendente |
| CT-003 | Verificar que a regra de negócio Y é aplicada...   | Condição Z configurada no ambiente   | O sistema aplica desconto conforme regra Y              | Média      | Pendente |

## Observações e Recomendações de Execução

- Executar CT-001 antes de CT-003, pois CT-003 depende do fluxo principal.
- CT-002 pode ser executado de forma independente.
- Dados de massa: necessário usuário com perfil X cadastrado no ambiente de homologação.
```

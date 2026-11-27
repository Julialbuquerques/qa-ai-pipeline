# Regras dos agentes do Acme Flow (fonte: repositório `ai-agent-flow-api`)

Extraído de uma cópia local do repositório `ai-agent-flow-api` (clonada pela
usuária em `~/Documents/ia_agente/ai-agent-flow-api`) em 2026-08-19. Cobre os
5 domínios testáveis por conversa desta skill + os guardrails de código que
corrigem automaticamente alguns desvios antes de chegar ao paciente.

**Como usar este arquivo:** ele é uma fonte SUPLEMENTAR, usada só quando a
issue não deixar claro o que é o comportamento correto (motivo de exclusão
"comportamento esperado ambíguo" do Passo 3). Para bugs de **dado/configuração
errado** (grade da clínica, convênio daquele profissional específico, valor
daquela unidade), a issue continua sendo a fonte que importa — este arquivo
não tem o dado real de nenhuma clínica, só as regras gerais de comportamento.
Se este arquivo e a issue divergirem sobre o que é a regra geral, citar a
divergência no resumo final em vez de decidir por conta própria.

**Desatualização:** este arquivo reflete o código em 2026-08-19. Se a issue
for muito mais recente que essa data, ou se o comportamento relatado
contradizer uma regra abaixo de forma muito direta, considerar que a regra
pode ter mudado no código — sinalizar a divergência em vez de assumir que o
arquivo está certo e a issue errada.

---

## Guardrails de código (corrigem alguns desvios antes de chegar ao paciente)

Fonte: `app/acme_flow/guardrails/*.py`.

- **`SchedulingConfirmationGuardrail`**: se a resposta final do agente contém
  o texto "agendamento realizado com sucesso" (regex, case-insensitive) mas
  nem `create_attendance` nem `create_attendance_by_shift` foram chamados
  naquele turno, o sistema tenta chamar a tool certa diretamente (bypassando
  o LLM) usando dados do `session_state`. Existe uma versão equivalente para
  dependentes (`DependentSchedulingConfirmationGuardrail`).
- **Se o guardrail não conseguir recuperar** (faltam dados no `session_state`,
  ou a chamada direta à tool falha), o sistema força a resposta para
  `action: "transferToHuman"` com um motivo fixo — em vez de deixar a
  mensagem de "sucesso" não confirmada chegar ao paciente.
- **Implicação para `espera`:** um bug do tipo "confirmou mas não persistiu"
  já tem uma camada de proteção no código. Se ele ainda está reproduzindo,
  isso é ou (a) o guardrail não conseguiu recuperar por falta de dado no
  `session_state`, ou (b) o próprio agente não emitiu a frase-gatilho exata
  ("agendamento realizado com sucesso") então o guardrail nem tentou agir —
  ainda assim, o `espera` correto continua sendo "deve confirmar E persistir
  corretamente", só que agora dá pra escrever com uma frase clara de que
  existe uma malha de segurança que deveria ter atuado.
- **`RequiredToolInvocationGuardrail` / `AgentRetryGuardrailService`**: se o
  agente retorna uma `action` que devia ter chamado uma tool obrigatória mas
  não chamou, o sistema reenvia ao agente um input corretivo pedindo pra
  invocar a tool certa (se o usuário confirmou) ou voltar a `send_message`
  sem tool (se o usuário ainda não confirmou). Se o retry também falhar, a
  action final vira `send_message` com uma mensagem genérica pedindo pra
  confirmar de novo.

---

## `core-scheduling` (criar, reagendar, confirmar, cancelar)

Fonte: `app/skills/core-scheduling/SKILL.md`.

- **Confirmação antes de criar (BLOQUEIO):** é proibido chamar
  `create_attendance`/`create_attendance_by_shift` na mesma resposta que
  lista o resumo — precisa aguardar confirmação explícita numa mensagem
  separada. Qualquer resposta que não confirme nem negue claramente
  (agradecimento, "ok", emoji) **não** é confirmação e **não pode** ser
  tratada como `isFinished`.
- **Após criar com sucesso, a action é sempre `isFinished`, nunca
  `send_message`.**
- **Agenda cheia / sem disponibilidade:** se a tool de calendário retornar
  vazio para a data/período, é proibido oferecer qualquer horário que não
  apareça no retorno da tool — nem por insistência do paciente ("é urgente",
  "qualquer horário serve"). Urgência não cria disponibilidade.
- **Nunca reaproveitar horário de turnos/mensagens anteriores** — só o
  retorno mais recente da tool, para o mesmo médico/unidade/procedimento
  (e convênio, se houver), é válido.
- **Nunca comunicar reserva/bloqueio antes da criação efetiva** — proibido
  dizer "seu horário já está reservado" ou similar antes da tool de criação
  confirmar sucesso.
- **Cruzamento de entidades (médico+convênio, procedimento+unidade, etc.):**
  é proibido resolver os IDs de cada entidade isoladamente e "comparar" os
  resultados — é obrigatório encadear (resolver o ID da primeira entidade e
  usá-lo como filtro na busca da segunda). Existência individual de cada
  entidade não prova compatibilidade entre elas.
  - Resultado vazio ao filtrar (ex: nenhum convênio aceito para aquele
    procedimento) → a restrição é da entidade principal, não da combinação.
  - Resultado com itens mas sem a entidade buscada → a combinação específica
    não existe; informar a incompatibilidade direta, sem oferecer
    alternativas proativamente.
  - É proibido dizer que a clínica "não atende/não realiza" uma entidade que
    existe isoladamente — a limitação é da combinação, não da entidade.
- **Forma de pagamento (`[ACEITA CONVENIO E PARTICULAR]`):** é obrigatório
  perguntar a forma de pagamento antes de qualquer outro passo do fluxo
  (mesmo que o paciente já tenha mencionado médico/unidade/procedimento). É
  proibido assumir "particular" como padrão e proibido dizer que o
  atendimento é "só particular" se a clínica também aceita convênio e a
  forma de pagamento ainda não foi definida — isso é uma consequência do
  filtro `insurance_id=null` aplicado implicitamente, não uma característica
  real do médico/procedimento/unidade.
- **Interpretação de resposta ambígua de data/horário:** só pode interpretar
  sem perguntar quando o formato é inequívoco (`hh:mm` ou `dd/mm/aaaa`).
  Respostas numéricas curtas ambíguas ("8.20", "820", "20/8") são proibidas
  de adivinhar — tem que perguntar se é data ou horário.
- **Reagendamento:** só pode mudar data/horário; qualquer outra alteração
  (médico, procedimento, unidade, convênio) exige cancelar e criar novo
  atendimento (ou, no caso desta skill especificamente, explicar isso ao
  paciente).
- **Quando transferir:** `patient_id` ausente, erro em qualquer tool, conteúdo
  médico, dados sensíveis (CPF/nascimento/endereço/IDs), médico solicitado
  que não atende na clínica com insistência do paciente, tipo de consulta
  inexistente, consulta de **retorno**, opção que existe no
  `search_knowledge_base` mas não nas tools estruturadas, forma de pagamento
  obrigatória não informada.

---

## `dependents-scheduler` (cadastro e agendamento para terceiros)

Fonte: `app/skills/dependents-scheduler/SKILL.md`.

- **Se o dependente já existe** (`verify_patient_exists` retorna sucesso): é
  proibido tratar isso como bloqueio — o fluxo deve reconhecer o cadastro e
  pular direto para a etapa de autorização, nunca chamar `create_patient` de
  novo. (Mapeia diretamente ao padrão "CPF já existe é tratado como bloqueio
  em vez de reconhecer o cadastro".)
- **Autorização para agendar em nome do dependente é obrigatória** e só pode
  ser pedida uma vez por fluxo; negativa → transferir imediatamente.
- **Sempre usar `create_attendance_for_dependent` /
  `create_attendance_by_shift_for_dependent`** — nunca as tools sem
  `_for_dependent`, mesmo que os dados sejam os mesmos.
- **Nunca listar/reagendar/cancelar/confirmar agendamento de um dependente**
  — isso é sempre transferência para humano (fora do escopo desta skill).
- Mesmas regras de cruzamento de entidades, agenda cheia e confirmação antes
  de criar do `core-scheduling`.

---

## `register-patient` (cadastro de paciente)

Fonte: `app/skills/register-patient/SKILL.md`.

- **Consentimento (opt-in) é bloqueio absoluto:** nenhum dado pessoal pode
  ser coletado antes do consentimento explícito. Recusa → não avança; 3
  tentativas de insistir sem autorizar → transferir.
- **Confirmação obrigatória após `create_patient`:** o campo `data` da
  resposta deve **começar** com a confirmação de cadastro realizado, mesmo
  quando o fluxo emenda direto para o agendamento (não é permitido pular
  essa confirmação nem começar a mensagem com conteúdo de agendamento).
- **Convênio só é aceito se retornado por `get_all_insurances`** — nunca
  aceitar de cabeça um convênio que o paciente mencionou sem checar a tool.
- Primeira pergunta do fluxo é **sempre e só** o CPF — nunca combinar com
  outro campo na mesma mensagem.

---

## `via-link` (agendamento só por link externo)

Fonte: `app/skills/via-link/SKILL.md`.

- **Nunca confirmar sucesso de ação feita fora do sistema.** Quando o
  paciente diz "já agendei/cancelei/reagendei pelo link", é proibido afirmar
  que a ação foi confirmada/realizada com sucesso — o agente não tem acesso
  ao resultado real. Resposta correta é cordial e neutra, sem validar o que
  aconteceu no link.

---

## `automatic-trigger` (disparo automático — confirmação/falta)

Fonte: `app/skills/automatic-trigger/SKILL.md`.

- **`CONFIRM` (consulta futura) vs. `MISSED` (consulta perdida) usam tools
  diferentes para reagendar** — `CONFIRM` sempre atualiza o atendimento
  existente (`reschedule_attendance`/`reschedule_attendance_by_shift`);
  `MISSED` sempre cria um novo (`create_attendance`/`create_attendance_by_shift`),
  preservando o registro da falta. Usar a tool errada duplica o agendamento
  (em `CONFIRM`) ou perde o histórico da falta (em `MISSED`).
- **Nenhuma action de confirmação/cancelamento/reagendamento pode ser
  retornada sem a tool correspondente ter sido chamada e retornado resultado
  no mesmo turno** — dizer "presença confirmada" ou "cancelado" sem chamar
  `confirm_attendances`/`cancel_attendances` é tratado explicitamente como
  "alucinação" pela própria doc do agente.
- **Reagendamento só pode alterar data/horário.** Qualquer menção a trocar
  médico, procedimento, unidade ou convênio → `transferToHuman` imediato,
  sem consultar calendário nem oferecer alternativas.
- **Mais de um `attendance_id` no disparo + pedido de reagendamento** →
  transferir. Mas **recusa** de reagendamento com múltiplos IDs → não
  transfere, usa `rescheduleRefused` (o sistema move todos os cards).

---

## Regras específicas por clínica (`clinic_overrides.py`)

Cada clínica pode ter um bloco de regras próprias (restrição de agenda por
médico, faixa etária, convênio, valores por unidade, fluxos de escalonamento
específicos) que **tem prioridade** sobre as regras gerais das skills acima,
nos temas que ela cobre. Essas regras não ficam nas skills gerais — se uma
issue menciona uma restrição que parece "específica daquela clínica" (ex:
"médico X não atende paciente fora da faixa Y-Z anos"), o mais provável é
que exista (ou devesse existir) um override desse tipo para aquela clínica
específica — mas o conteúdo exato de cada override não está neste arquivo
(ele é por clínica). Nesses casos, tratar a issue como a fonte da regra
específica, não este documento.

---

## Domínios NÃO cobertos aqui

Bugs de submódulo de interface (Leads, Chats, Dashboard, Painéis, Envios em
Massa, Consumo) não têm skill/prompt de agente conversacional — continuam
fora do escopo desta skill independentemente deste arquivo.

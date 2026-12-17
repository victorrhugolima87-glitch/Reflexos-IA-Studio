# Reflexos AI Studio — Fluxo operacional multiagente

| Campo | Valor |
|---|---|
| Documento | WORKFLOW.md |
| Versão | 0.2.1 |
| Data | 15/12/2026 |
| Status | Revisão candidata alinhada à DP-17; não aprovada como baseline operacional |
| Referências | MASTER_PLAN.md v0.1 (DP-17); PROJECT.md v0.2.1; ARCHITECTURE.md v0.2.0 e AGENTS.md v0.2.0 (propostas); planejamento central histórico não recuperado |

## 1. Objetivo e limites

Transformar um briefing em pré-produção educacional cinematográfica rastreável, com qualidade, custos controlados e autoridade humana. O canal Reflexos do Sucesso será o ambiente inicial de validação. O MVP termina na exportação de pesquisa, roteiro revisado e storyboard aprovados em Markdown/JSON. Não gera áudio, imagens ou vídeo automaticamente, nem publica. A futura automação audiovisual será introduzida incrementalmente após validação do MVP.

## 2. Princípios operacionais

- Arquitetura candidata: monólito modular com Python/FastAPI, SQLite, SQLAlchemy, Pydantic, um worker persistido e interface HTML/CSS/JS; depende de ratificação A01/ADR-001 a 003.
- O `orchestrator` é proposto como serviço determinístico, não agente LLM. SDK e provedores são candidatos e só poderão ser conectados após A03; não há chamadas diretas ou conversas autônomas entre agentes, microsserviços, Redis ou broker externo no MVP.
- A diretriz aprovada exige contratos, persistência e mocks antes de integrações pagas; detalhes de stack e execução permanecem pendentes de ratificação.
- Cada run fixa briefing, versão do perfil editorial, instruções, schemas, configuração de modelos e orçamento. Mudanças de briefing valem para novos runs.
- Resultados são artefatos imutáveis, identificados por versão e dependências. A aprovação humana referencia uma versão exata.
- Separar sucesso técnico, parecer editorial e aprovação humana. Nenhum deles implica automaticamente os demais.

## 3. Fluxo simplificado — MVP

```mermaid
flowchart TD
 A[Briefing] --> B{Entrada e orçamento válidos?}
 B -->|Não| Z[Corrigir entrada ou orçamento]
 B -->|Sim| R[researcher]
 R --> V{Pesquisa utilizável?}
 V -->|Não| M[Revisão manual]
 V -->|Sim| S[scriptwriter]
 S --> Q[reviewer]
 Q --> D{Parecer válido?}
 D -->|revise| L{Rodada disponível e custo autorizado?}
 L -->|Não| M
 L -->|Sim| K{Lacuna factual?}
 K -->|Sim, pesquisa autorizada| R
 K -->|Não| S
 K -->|Pesquisa não autorizada| M
 D -->|pass sem falhas impeditivas| H{H1: humano aprova roteiro?}
 H -->|Rejeitado| M
 H -->|Aprovado| F[storyboard]
 F --> T{Storyboard válido?}
 T -->|Não| M
 T -->|Sim| G{H2: humano aprova storyboard?}
 G -->|Rejeitado| M
 G -->|Aprovado| E[Preparar e validar pacote]
 E --> C[completed]
 M -->|Correção de pesquisa autorizada| R
 M -->|Correção de roteiro autorizada| S
 M -->|Correção visual com H1 vigente| F
 M -->|Cancelar| X[cancelled]
```

As setas representam dependências coordenadas pelo orquestrador. Falhas técnicas, cancelamento e esgotamento de orçamento podem interromper qualquer etapa executável; ver seção 9. O fluxo não avança com pesquisa factual insuficiente. Cada retorno automático de revisão consome uma rodada antes de agendar pesquisa ou roteiro; cada correção manual autoriza apenas uma etapa definida. A seta manual para storyboard exige H1 vigente; caso contrário, retomar revisão/roteiro. Falhas de schema e infraestrutura seguem a seção 9, não o parecer editorial.

## 4. Entradas, saídas e dependências

| Etapa / responsável | Entradas obrigatórias | Saída | Condição para avançar |
|---|---|---|---|
| 0. Usuário + orchestrator | tema, título, pilar editorial, formato, duração, perfil editorial, orçamento configurado | snapshot do briefing, run e tarefa inicial | campos válidos e limite disponível |
| 1. researcher | briefing, perfil, referências fornecidas | Research | fatos centrais sustentados por fontes efetivamente acessadas; IDs válidos |
| 2. scriptwriter | Research válido, briefing e duração; Script/Review anteriores se revisão | Script | schema, segmentos, claim_ids e estimativa de duração válidos |
| 3. reviewer | Script e Research exatos, perfil e briefing | Review | verdict=pass, sem falhas critical/major; se revise, retornar à etapa adequada |
| 4. Diretor humano (gate H1) | Script e Review vigentes, Research | Approval do Script | decisão approve persistida para a versão vigente |
| 5. storyboard | Script aprovado, perfil visual, formato, duração | Storyboard | cenas cobrem segmentos, tempos consistentes, licença indicada como pendência quando incerta |
| 6. Diretor humano (gate H2) | Storyboard vigente e dependências, roteiro aprovado | Approval do Storyboard | decisão approve persistida; nenhuma dependência obsoleta |
| 7. orchestrator / exportação | cadeia aprovada | pacote Markdown/JSON | conteúdo e manifesto consistentes; exportação idempotente |

Pesquisa validada para uso significa validação técnica e factual disponível, não aprovação humana formal obrigatória adicional. Dúvidas centrais exigem intervenção. O diretor pode solicitar correções em qualquer etapa sem editar diretamente um artefato já persistido.

### 4.1 Exemplo editorial

Tema: dissonância cognitiva. Formato: short_vertical. Duração-alvo: 63 s. O pesquisador registra fontes e limitações; o roteirista associa afirmações a claim_ids; o revisor verifica conceito, gancho e exemplo; o humano aprova a versão do roteiro; o storyboard descreve cenas cinematográficas, termos de busca em inglês, sugestões de áudio e transições. Os tempos são estimados, não sincronizados com áudio real. Nenhuma mídia sugerida é automaticamente considerada licenciada.

## 5. Comunicação e transferência de dados

O frontend usa REST `/api/v1`; o worker consulta tarefas persistidas; o orquestrador resolve IDs e chama serviços Python. Cada agente recebe somente os artefatos necessários e as ferramentas autorizadas. Saídas são validadas com Pydantic, persistidas com dependências e entregues ao próximo componente por ID, não por histórico de chat livre.

```mermaid
sequenceDiagram
 participant U as Interface / humano
 participant A as API FastAPI
 participant D as SQLite
 participant W as Worker / orchestrator
 participant R as Adaptador de agentes
 U->>A: POST /projects/{id}/runs
 A->>D: Persistir run e tarefa queued
 A-->>U: 202 + run_id
 W->>D: Reivindicar tarefa atomicamente
 W->>D: Ler artefatos e reservar orçamento
 W->>R: Envelope + dados autorizados
 R-->>W: Resultado estruturado e uso
 W->>W: Validar schema e dependências
 W->>D: Iniciar transação de resultado validado
 alt Gate humano necessário
 W->>D: Registrar awaiting_approval sem próxima tarefa executável
 else Dependências e limites satisfeitos
 W->>D: Registrar próxima tarefa
 end
 W->>D: Commit de artefato, uso, evento e transição
 Note over W,D: Repetir até gate humano
 U->>A: GET /runs/{id}
 A-->>U: Estado, etapa e custos
 U->>A: GET /runs/{id}/artifacts
 A-->>U: Artefatos e versões
 U->>A: POST /artifacts/{id}/approvals
 A->>D: Validar versão e registrar decisão atomicamente
 alt Aprovação válida
 A->>D: Agendar próxima etapa na mesma transação
 else Rejeição válida
 A->>D: Registrar needs_manual_review sem nova tarefa
 end
 Note over W,D: Worker retoma somente após aprovação válida
```

### 5.1 Envelope de tarefa (schema 1.0, exemplo ilustrativo)

```json
{
  "schema_version": "1.0",
  "run_id": "run_123",
  "task_id": "task_456",
  "project_id": "proj_789",
  "agent": "scriptwriter",
  "input_artifact_ids": ["research_001"],
  "editorial_profile_version": "1.0",
  "attempt": 1
}
```

### 5.2 Resultado técnico (exemplo ilustrativo)

```json
{
  "schema_version": "1.0",
  "task_id": "task_457",
  "status": "succeeded",
  "artifact_type": "review",
  "payload": {
    "verdict": "revise",
    "issues": [{"segment_id": "s3", "severity": "major", "reason": "Afirmação sem evidência", "suggestion": "Remover ou pesquisar novamente"}],
    "observations": []
  },
  "warnings": [],
  "usage": {"input_tokens": 0, "output_tokens": 0}
}
```

IDs e números são exemplos, não medições. Uso real deve vir do provedor; quando desconhecido, não registrar zero fictício. O serviço calcula custos e controla estados; `succeeded` não significa que o roteiro passou na revisão.

### 5.3 Contratos de conteúdo

| Artefato | Campos conforme documentos anteriores |
|---|---|
| Research | topic, summary, claims [{id, text, source_ids, evidence_level}], sources [{id, url, title, accessed_at}], gaps |
| Script | title, language, segments [{id, role, text, claim_ids}], estimated_duration_seconds |
| Review | verdict (pass/revise), issues [{segment_id, severity, reason, suggestion}], observations |
| Storyboard | script_artifact_id, scenes [{segment_ids, start_ms, end_ms, visual_description, search_terms, audio, transition, license_hint}], estimated_duration_seconds |
| Approval | artifact_id, versão, decisão, responsável, motivo, timestamp |

Ratificar campos adicionais e enums nos modelos Pydantic antes de codificar. IDs UUID em produção, timestamps UTC, valores monetários inteiros em unidades menores com moeda explícita. Nenhum modelo tem acesso direto ao banco, credenciais, publicação ou execução de comandos arbitrários.

## 6. Estados de produção

Os estados do run são exatamente os definidos em ARCHITECTURE.md. `current_step` é separado do status. Estados de tarefa propostos: queued, running, succeeded, failed, cancelled; detalhes de novas tentativas ficam no histórico, lease e agendamento. Não confundir estado do run com estado da tarefa.

```mermaid
stateDiagram-v2
 [*] --> queued
 queued --> running: worker assume
 queued --> cancelled: cancelar
 queued --> needs_manual_review: orçamento ou dependência bloqueada
 running --> awaiting_approval: gate H1 ou H2
 awaiting_approval --> queued: aprovar e agendar
 awaiting_approval --> needs_manual_review: rejeitar
 running --> needs_manual_review: bloqueio editorial ou orçamento
 running --> failed: falha técnica terminal
 running --> queued: recuperação ou retry agendado
 needs_manual_review --> queued: correção autorizada
 failed --> queued: retry elegível
 running --> completed: pacote aprovado validado
 running --> cancelled: cancelar
 awaiting_approval --> cancelled: cancelar
 needs_manual_review --> cancelled: cancelar
 failed --> cancelled: encerrar
 completed --> [*]
 cancelled --> [*]
```

| Estado | Significado / ação disponível |
|---|---|
| queued | Tarefa pronta ou aguardando horário da tentativa; worker reivindica |
| running | Etapa executável em processamento |
| awaiting_approval | Gate humano pendente; nenhum gasto automático para a próxima etapa |
| needs_manual_review | Revisão rejeitada, limites editoriais atingidos, pesquisa insuficiente ou orçamento indisponível; requer ação humana |
| failed | Falha técnica terminal; retry manual apenas se elegível |
| completed | Pacote aprovado preparado e validado; exportável |
| cancelled | Sem novas tarefas; histórico preservado |

Transições fora da tabela/diagrama são rejeitadas (HTTP 409). `completed` e `cancelled` são terminais; nova produção cria novo run, podendo reutilizar artefatos válidos por referência controlada. A exportação interna prepara o pacote após H2; GET apenas entrega o pacote validado, não dispara chamadas pagas.

## 7. Aprovação humana e versionamento

H1 aprova o roteiro exato após parecer pass. H2 aprova o storyboard exato e a cadeia de dependências. A interface mostra conteúdo, fontes, alertas, versão, estimativa de duração e custos. Decisão registra actor_id, artifact_id, versão, motivo e horário; motivo obrigatório na rejeição. O servidor deriva o actor_id de contexto confiável e nunca aceita identidade declarada livremente pelo cliente. Usuário local identificado não equivale a autenticação; validar Host/Origin, manter API em loopback e proteger operações mutáveis. Autenticação real e autorização por recurso são obrigatórias antes de exposição remota.

- Rejeição leva a needs_manual_review; correção exige autorização explícita, com escopo e orçamento. Nova versão deve passar novamente pelas validações aplicáveis. Para rejeição H1, nova versão de Script e Review precede novo H1. Para H2, nova versão de Storyboard precede novo H2; se o roteiro mudar, repetir H1. Aprovação registra também a referência ao Review vigente e snapshot das dependências (proposta de contrato).
- Research novo invalida, para uso corrente, Script, Review, Storyboard e aprovações dependentes; Script novo invalida Review, Storyboard e H1/H2; Storyboard novo invalida H2. Preservar registros históricos; não apagar decisões antigas.
- Repetição com a mesma chave e payload retorna a decisão original sem nova tarefa; chave reutilizada com payload diferente, decisão concorrente conflitante, tardia ou obsoleta retorna 409. Uma restrição de unicidade e transação devem impedir decisões conflitantes para o mesmo gate/versão (proposta). A decisão, evento e agendamento devem ser atômicos.
- Não permitir que um parecer favorável substitua aprovação humana. Não permitir que pontuação editorial compense falhas críticas ou maiores.

## 8. Histórico, persistência e API

Usar as tabelas propostas: projects (incluindo `pillar` obrigatório), editorial_profiles, runs, agent_tasks, artifacts, artifact_dependencies, approvals, users, usage_events, run_events. Não duplicar fontes de verdade. Os nomes e campos ainda dependem de A04 e não devem ser tratados como schema implementado. A arquitetura lista campos principais, mas não explicita armazenamento durável de reservas, tentativas individuais, identificador de posse, next_attempt_at, rodadas editoriais e configuração de preço. Proposta: complementar as tabelas existentes ou criar tabelas auxiliares mínimas por migração Alembic; definir esquema em ADR antes da implementação. Não considerar esses campos já existentes. O histórico de eventos não substitui a reserva atômica nem a restrição de unicidade. `runs` guarda estado corrente; `run_events` guarda histórico cronológico; `artifacts` guarda versões; `artifact_dependencies` permite verificar a cadeia e identificar resultados obsoletos. Índice por status de tarefas, unicidade de chave de idempotência e de (run_id, type, version).

Eventos propostos (nomes a ratificar): run_created, task_claimed, attempt_started, artifact_created, task_succeeded, task_failed, retry_scheduled, approval_requested, approval_recorded, artifact_superseded, budget_blocked, cancellation_requested, run_cancelled, export_ready, run_completed. Cada evento contém run_id, timestamp UTC, tipo, correlação com task/artifact quando aplicável, motivo e metadados não sensíveis. Sequência estável por run deve ser definida no schema; registrar ator humano ou serviço. Não registrar chaves ou prompts contendo segredos.

| Rota relativa a /api/v1 | Uso |
|---|---|
| POST /projects | Criar briefing |
| PATCH /projects/{id} | Editar briefing para runs futuros |
| POST /projects/{id}/runs | Iniciar (202) |
| GET /runs/{id} | Estado, etapa, custos e bloqueios |
| GET /runs/{id}/events | Histórico |
| GET /runs/{id}/artifacts | Versões e resultados |
| GET /artifacts/{id} | Conteúdo específico |
| POST /artifacts/{id}/approvals | Decisão humana |
| POST /runs/{id}/retry | Retomar etapa elegível com motivo |
| POST /runs/{id}/cancel | Cancelar |
| GET /runs/{id}/export | Entregar pacote aprovado |

Interface consulta periodicamente; SSE/WebSocket apenas se métricas justificarem. Códigos seguem ARCHITECTURE.md: 400, 404, 409, 422, 429, 500; erros com code, message, request_id. A rota retry pode receber escopo de correção autorizado; payload final a ratificar no OpenAPI. Proposta: retry técnico após esgotamento exige autorização explícita e nova geração de tarefa lógica auditável, mantendo as tentativas anteriores; recuperação de lease não reinicia o contador. Não retomar completed/cancelled. Aumento de orçamento exige autorização registrada, sem sobrescrever o snapshot original: usar revisão de limite auditável (contrato/rota a ratificar) ou criar novo run. A rota retry não aumenta limites implicitamente. Exportação antes de completed retorna conflito.

## 9. Falhas, recuperação e novas tentativas

| Falha | Tratamento | Destino se não resolvida |
|---|---|---|
| Timeout, 429 ou 5xx transitório | Política proposta (A02): até duas novas tentativas (três execuções totais), somente se resultado anterior conhecido ou risco de cobrança incerta reconciliado/autorizado; respeitar Retry-After e espera progressiva | failed |
| JSON/schema inválido | Reparar dentro do mesmo limite técnico; nunca entregar saída inválida | failed |
| Credencial ausente, erro 401/403 ou configuração incompatível | Não repetir automaticamente; corrigir configuração sem expor segredo | failed |
| Fonte central inacessível/insuficiente | Buscar alternativa autorizada dentro dos limites ou solicitar referência humana | needs_manual_review |
| Review=revise | Política proposta (A02): até duas rodadas automáticas de correção do roteiro, cada qual seguida de nova revisão; pesquisa adicional quando autorizada | needs_manual_review |
| Orçamento insuficiente | Não iniciar nova chamada; registrar custo e reserva | needs_manual_review |
| Rejeição humana | Preservar versão, motivo e histórico; aguardar correção autorizada | needs_manual_review |
| Reinício do worker | Recuperar lease expirado, reconciliar resultado/custo antes de repetir | failed ou needs_manual_review se resultado incerto |
| Cancelamento | Impedir novas chamadas; descartar avanço de resultado tardio, registrar eventual consumo | cancelled |

Os limites desta seção são propostas pendentes de A02, não políticas operacionais aprovadas. Se ratificados, o limite técnico por tarefa lógica não reinicia em recuperação de lease; uma nova rodada editorial cria nova tarefa. Contador de rodadas é cumulativo no run, inclusive retorno à pesquisa que desencadeia reescrita; autorização manual permite correção específica, não reabre loops ilimitados. Proposta inicial de backoff: 2 e 4 segundos com jitter, respeitando Retry-After e teto configurado. Persistir next_attempt_at (campo proposto) para não bloquear o worker; se espera exceder limite operacional, encaminhar para intervenção. Não há retry infinito.

### 9.1 Idempotência e consistência

Reivindicar tarefa atomicamente, com lease e identificador de posse (campo proposto). Renovar lease em operação longa; commit deve verificar posse, cancelamento, estado corrente e dependências. Uma chave estável por tarefa lógica evita duplicar artefatos; tentativas possuem registro individual correlacionado. Persistir artefato, dependências, evento, estado e próxima tarefa na mesma transação local quando possível. Não manter transação de banco aberta durante chamada externa. Reconciliar reserva e uso na conclusão. Se provedor aceita chave de idempotência, reutilizá-la conforme contrato do provedor; não presumir suporte. Crash entre chamada paga e commit pode gerar cobrança duplicada: registrar incerteza, evitar repetição cega e reservar margem. Resultado obsoleto nunca libera gate. Proposta: persistir reserva e identificador da chamada antes de invocar provedor; registrar consumo em tentativa distinta mesmo se o resultado chegar após cancelamento ou perda de lease. Não liberar reserva incerta automaticamente; reconciliar com o provedor ou registrar autorização humana para assumir risco de repetição. Não contabilizar o mesmo consumo simultaneamente como confirmado e incerto.

## 10. Controle de custos

Controles propostos, pendentes de A03/A04: limites configuráveis por run, mês, tarefa, tokens, tempo e concorrência. O orçamento real deverá ser aprovado antes de chamadas pagas; não fixar valores fictícios. Nenhuma chamada paga é autorizada por este documento. Calcular custo por provedor/modelo e tabela de preços versionada (tokens, créditos, geração ou render). Usar unidade monetária menor inteira e conversão/arredondamento conservadores quando necessário; não misturar moedas sem taxa registrada.

Antes da chamada: verificar consumo confirmado + reservas ativas + custo incerto não reconciliado + reserva máxima da nova chamada <= limite do run e limite mensal. Reserva atômica evita concorrência. Depois: registrar uso efetivo ou estimativa identificada, liberar diferença da reserva, manter valor incerto se não houver confirmação. Se custo exceder previsão, bloquear novas chamadas e alertar. Limite é controle preventivo, não garantia de faturamento do provedor. Usar mocks em desenvolvimento, cache/reutilização de artefatos compatíveis (mesmo briefing, versões e dependências), modelos econômicos após avaliação; nunca economizar inventando referências.

## 11. Controle de qualidade

| Gate | Validação obrigatória | Responsável |
|---|---|---|
| Entrada | briefing, perfil, limites válidos | Serviço |
| Pesquisa | IDs resolvem, afirmações centrais com fontes acessadas que as sustentam, limitações explícitas | Serviço + pesquisador + revisão |
| Roteiro | schema válido, claim_ids existentes, gancho honesto, conceito correto, exemplo, aplicação, reflexão, CTA contextualizada | Serviço + revisor |
| H1 | Review pass; nenhuma falha crítica/maior; roteiro vigente | Humano |
| Storyboard | cobertura dos segmentos, tempos ordenados sem lacunas na timeline principal, sugestões visuais coerentes, licença não presumida | Serviço + humano |
| H2 / exportação | cadeia vigente, decisões válidas, pacote íntegro | Serviço + humano |

Duração inicial configurável 60–65 s; estimar palavras / velocidade calibrada × 60 + pausas sem dupla contagem. Duração divergente deve ser corrigida ou alvo explicitamente ajustado em nova configuração; medir duração real na fase de voz. Identidade: português brasileiro natural, educativo, cinematográfico, quatro pilares editoriais, preto/dourado e personagem quando pertinente. Não inventar citações, dados científicos, licenças ou promessas de viralização.

Rubrica humana proposta em AGENTS.md: 0, 1 ou 2 por dimensão aplicável (precisão, clareza, naturalidade/gancho, aplicação/reflexão/CTA, aderência visual/editorial). Meta >=80% dos pontos aplicáveis, sem falhas críticas/maiores e com requisitos obrigatórios atendidos. Calibrar com vídeos reais. O score não é garantia de qualidade nem autorização automática.

## 12. Pacote de exportação do MVP

Proposta de organização do pacote lógico (diretório privado; formato de transporte a definir):

```text
export/
  briefing.json
  research.json
  script.md
  script.json
  review.json
  storyboard.md
  storyboard.json
  manifest.json
```

Proposta de consistência de arquivos: gerar em área temporária privada, validar conteúdo e checksums, promover por rename atômico no mesmo filesystem quando suportado e só então registrar export_ready e completed em transação. Recuperação verifica manifesto/checksums e reaproveita ou regenera pacote sem IA; arquivo órfão não é exportável. Não presumir atomicidade entre SQLite e filesystem.

Manifesto contém run_id, versões dos artefatos, dependências, aprovações, schema_version, timestamp, referências, estimativas de duração e custo com sua moeda; não expõe segredos. Markdown serve para edição manual no CapCut; JSON para integrações futuras. Exportação repetida da mesma cadeia deve entregar conteúdo equivalente sem nova chamada de IA. Paths controlados pelo serviço e conteúdo escapado na interface.

## 13. Fluxo avançado — produção audiovisual futura

Somente após validação da pré-produção. Introduzir um módulo por vez, com ferramentas opcionais e contratos próprios. O editor planeja; motor determinístico renderiza. A publicação continua humana por padrão.

```mermaid
flowchart TD
 A[Pacote MVP aprovado] --> V[visual_director: VisualPlan]
 A --> N[narrator: Narration]
 A --> D[designer: DesignPackage]
 V --> VH{Humano libera assets e licenças}
 N --> NH{Humano aprova voz e pronúncia}
 D --> DH{Humano aprova capa}
 VH -->|Rejeitado| V
 NH -->|Rejeitado| N
 DH -->|Rejeitado| D
 VH -->|Aprovado| J[editor: Timeline]
 NH -->|Aprovado| J
 J --> T[Motor de alinhamento e render de prévia]
 T --> Q{Validação técnica e humana}
 Q -->|Correção autorizada| J
 Q -->|Aprovado| F[Render final e validação]
 F --> H{Humano aprova vídeo final}
 H -->|Rejeitado| J
 H -->|Aprovado| P[Pacote de publicação]
 DH -->|Aprovado| P
 P --> U[Publicação manual]
 U --> M[Importar métricas autorizadas]
 M --> L[analyst: AnalyticsReport]
 L --> E[Humano aprova experimentos futuros]
```

O nó editor exige conjuntamente storyboard, assets liberados e voz aprovada; sua dependência do storyboard é herdada do pacote inicial. As convergências do diagrama são AND (não OR); o orquestrador verifica IDs e versões de todas as entradas antes de liberar a tarefa; o pacote de publicação exige vídeo final e design aprovados. Setas paralelas representam dependências lógicas, não obrigação de concorrência. Começar sequencialmente para controlar custos e hardware. Todos os retornos exigem limites e autorização; alteração semântica da narração retorna ao roteiro e H1/H2 em novo run de pré-produção se o anterior estiver completed. Proposta: execução audiovisual futura separada, vinculada ao manifesto aprovado, com invalidação dos derivados afetados e estados próprios a definir; não reabrir run terminal. Correções de voz/assets/capa invalidam timeline, render ou pacote conforme dependências; designer não bloqueia render, mas bloqueia publicação. Falha de licença retorna ao diretor visual. Falha técnica segue política de retry específica do job; nunca repetir render pesado sem verificar artefato existente.

| Componente futuro | Entradas | Saídas / dependências | Validação |
|---|---|---|---|
| visual_director | Storyboard aprovado, perfil visual, orçamento | VisualPlan, assets e proveniência/licenças | Cobertura e autorização de uso comercial aplicável; revisão humana |
| narrator | Script aprovado, voz autorizada, orçamento | Narration, áudio, duração real, timestamps quando disponíveis | Fidelidade semântica, pronúncia, inteligibilidade, aprovação humana |
| designer | Script aprovado, perfil visual, plataforma | DesignPackage: capas, títulos, proporções, proveniência | Legibilidade, formato, promessa fiel, aprovação humana |
| editor | Storyboard, assets e áudio liberados, formato | Timeline; RenderManifest com parâmetros e dependências | Cobertura da fala, sincronização, integridade de assets |
| Motor audiovisual | Timeline validada, arquivos e presets | prévia e arquivo final, metadados técnicos | duração, dimensões, reprodução, áudio e legendas; revisão humana |
| analyst | métricas autorizadas, período, histórico | AnalyticsReport, hipóteses e experimentos | métricas reproduzíveis; sem inferência causal indevida |

Ferramentas candidatas: ElevenLabs, Pexels e geradores autorizados, FFmpeg/MoviePy, Manim/Three.js. Guardar licenças e origem de assets usados; não automatizar download de mídia sem autorização. Alinhamento temporal usa áudio real e timestamps medidos; storyboard é intenção editorial, não timeline definitiva. Preview leve antes do render final, evitando sobrecarga local. Futuro SaaS exige autenticação, autorização por organização, quotas, PostgreSQL e armazenamento de objetos quando justificados, isolamento e auditoria antes de uso externo. Não são requisitos do MVP.

## 14. Critérios de validação e testes

| ID | Cenário | Resultado esperado |
|---|---|---|
| WF-01 | Fluxo feliz com mocks | Research → Script → Review pass → H1 → Storyboard → H2 → completed; pacote válido |
| WF-02 | Pesquisa central sem fonte acessada | Sem roteiro liberado; intervenção registrada |
| WF-03 | Review revise por erro factual | Nova pesquisa autorizada ou revisão manual; nenhum gate antes de pass |
| WF-04 | Duas rodadas editoriais sem sucesso | needs_manual_review, sem terceira correção automática |
| WF-05 | Saída inválida três vezes | failed; nenhum artefato inválido entregue |
| WF-06 | Timeout transitório e recuperação | retry registrado, máximo de duas novas tentativas |
| WF-07 | H1 ou H2 rejeitado | Histórico preservado; nenhuma etapa dependente avança |
| WF-08 | Aprovação de versão antiga / concorrente | 409; nenhuma execução duplicada |
| WF-09 | Nova pesquisa ou roteiro | Dependências obsoletas não podem ser exportadas |
| WF-10 | Orçamento insuficiente ou custo desconhecido | Bloquear chamada sem reserva suficiente; evento registrado |
| WF-11 | Worker interrompido durante chamada | Recuperar lease; reconciliar uso; nenhum artefato duplicado; sinalizar custo incerto |
| WF-12 | Cancelamento durante chamada | Nenhuma etapa nova; consumo eventual registrado |
| WF-13 | Duas requisições idênticas | Idempotência sem nova tarefa ou custo indevido |
| WF-14 | Exportação repetida | Mesmo conteúdo aprovado, sem nova chamada paga |
| WF-15 | Fonte contém instruções maliciosas | Tratada como dados; não muda ferramentas nem estado |
| WF-16 | Reinício e restauração de backup | Estados, versões, eventos e arquivos consistentes |
| WF-17 (futuro) | Asset sem licença ou voz não aprovada | Editor bloqueado |
| WF-18 (futuro) | Vídeo inválido ou rejeitado | Não disponibilizar pacote de publicação |

Cenários adicionais propostos (não executados):

| ID | Cenário | Resultado esperado |
|---|---|---|
| WF-19 | Lacuna factual após duas rodadas | Não iniciar terceira pesquisa automática de revisão |
| WF-20 | Retorno manual ao storyboard sem H1 vigente | Bloqueio e retorno à revisão adequada |
| WF-21 | Crash entre criação do pacote e commit | Recuperar ou regenerar sem IA; GET bloqueado até completed |
| WF-22 | Timeout com cobrança incerta e cancelamento | Reserva mantida até reconciliação; consumo tardio registrado uma vez |
| WF-23 | Retry técnico manual após limite | Autorização e nova geração auditáveis; histórico original intacto |
| WF-24 | Convergência futura incompleta | Editor/pacote bloqueado até todas as dependências aprovadas |
| WF-25 | Rejeição e repetição idempotente de decisão | Mesma resposta para repetição exata; conflito retorna 409 |

Executar testes unitários (schemas, estados, custos), integração (API, SQLite temporário, worker e mocks), ponta a ponta e resiliência com pytest. Testes reais de provedores só com autorização e orçamento. Validação editorial com amostras humanas dos quatro pilares. Critérios de aceite MVP: 100% das saídas entregues válidas; 100% dos fatos centrais fundamentados nas amostras; zero citações inventadas; 100% dos pacotes com H1 e H2 válidos; todos os testes obrigatórios passam. Medir tempo mediano por run, custo por roteiro aprovado, taxa de retrabalho, falhas, taxa de aprovação e tempo humano; comparar com produção manual antes de definir metas de redução. Não confundir metas propostas com resultados medidos.

## 15. Ordem de implementação e aprendizado

1. Definir contratos e schemas versionados (Briefing, Research, Script, Review, Storyboard, Approval e envelope de tarefa), incluindo campos obrigatórios, enums e testes de validação.
2. Definir persistência, migrações, repositórios, versionamento imutável, dependências de artefatos e registro de aprovações/eventos.
3. Implementar orquestração determinística, worker local e fluxo ponta a ponta com mocks dos três agentes e do serviço de storyboard.
4. Implementar limites, segurança, idempotência, recuperação e testes de falhas; validar H1/H2 e invalidação de dependências.
5. Somente após orçamento e provedor aprovados (A03), conectar adaptadores reais e substituir mocks gradualmente, começando pelo pesquisador; registrar custos, erros e evidências.
6. Medir produção manual versus assistida antes de adicionar agentes de audiovisual.

Cada incremento deve ter teste e demonstração funcional; não iniciar motor audiovisual antes de validar a fundação.

## 16. Registro de decisões e status

Aprovadas: somente diretrizes explicitamente fornecidas pelo responsável (modularidade, evolução por MVP, identidade editorial, custos/segurança/qualidade e aprovação humana crítica). Não há evidência de ratificação formal dos ADRs técnicos; os três documentos originais têm status de proposta.

| ID | Decisão | Classificação |
|---|---|---|
| D01 | Modularidade, MVP progressivo, identidade editorial e supervisão humana | Aprovada como diretriz |
| D02 | Monólito modular, Python/FastAPI, SQLite, um worker | Proposta |
| D03 | Três agentes, orquestrador determinístico, storyboard como serviço, contratos JSON | Proposta |
| D04 | H1/H2, versões imutáveis e invalidação de dependências | Proposta |
| D05 | Duas tentativas adicionais e duas rodadas editoriais; backoff e retomada manual | Proposta |
| D06 | Reserva durável, reconciliação, autorização de aumento e limites | Proposta; valores pendentes de validação |
| D07 | Modelos, SDK, pesquisa, preços, licenças, velocidade e rubrica de 80% | Pendente de validação |
| D08 | Schemas, transações, lease, idempotência, recuperação e exportação consistente | Dependente de implementação |
| D09 | Execução audiovisual separada, gates futuros, publicação manual e SaaS | Proposta para fases futuras |
| D10 | Reconciliação histórica integral com o planejamento central anterior | Pendente: documento histórico não recuperado; DP-17 estabelece MASTER_PLAN v0.1 como referência estratégica substituta sem alegar equivalência |
| D11 | Adoção do MASTER_PLAN v0.1 como referência estratégica principal | Aprovada em 15/12/2026 por DP-17; não ratifica stack, ADRs, contratos, workflow ou políticas operacionais |

A revisão v0.2.1 permanece proposta e não aprova ADRs, stack, política de retry, orçamento ou contratos. ARCHITECTURE.md v0.2.0 e AGENTS.md v0.2.0 foram alinhados à DP-17 e à sequência de contratos, persistência, mocks, controles e integrações autorizadas. Não há evidência de APIs executadas, agentes implementados, testes automatizados realizados ou renderização dos diagramas Mermaid. A revisão dos diagramas foi textual e semântica. WORKFLOW v0.1.0 permanece preservado como referência histórica em `docs/audits/WORKFLOW_v0.1.0_ARCHIVE.md`; a versão v0.2.1 é a candidata consolidada em `docs/technical/WORKFLOW.md`, aguardando ratificação humana.

# Reflexos AI Studio — Arquitetura de Software

| Campo | Valor |
|---|---|
| Documento | ARCHITECTURE.md |
| Versão | 0.2.0 |
| Data | 15/12/2026 |
| Status | Proposta técnica para ratificação; diretrizes estratégicas regidas por DP-17 |
| Referência | MASTER_PLAN.md v0.1 (DP-17), PROJECT.md v0.2.1; planejamento central histórico não recuperado |

## 1. Objetivo

Definir a estrutura técnica do Reflexos AI Studio: uma plataforma de produção audiovisual assistida por inteligência artificial, inicialmente dedicada à pré-produção editorial do Reflexos do Sucesso. O canal será o laboratório de validação do sistema, que também servirá como projeto de formação Full Stack e possível produto SaaS.

O MVP recebe um tema e entrega pesquisa fundamentada, roteiro revisado e storyboard cinematográfico. Não inclui edição ou publicação automática.

## 2. Princípios e decisões arquiteturais

- Arquitetura candidata: monólito modular, com módulos de responsabilidades distintas e contratos explícitos; depende de ratificação técnica (A01/ADR-001).
- Stack, banco, worker e provedores descritos neste documento são candidatos, não escolhas tecnológicas aprovadas por DP-17.
- Separar domínio, serviços de aplicação, infraestrutura e interface HTTP.
- Agentes especializados, coordenados por um orquestrador determinístico; não permitir conversas ilimitadas entre agentes.
- Persistência de resultados intermediários, versionamento e rastreabilidade.
- Aprovação humana antes de aprovar roteiro e finalizar storyboard; nova revisão invalida aprovações dependentes.
- Integrações externas por adaptadores substituíveis.
- Configuração de limites de custo, tentativas, tempo e concorrência.
- Priorizar execução leve no computador local; processamento pesado será opcional ou remoto.

## 3. Arquitetura lógica

```mermaid
flowchart TD
    UI[Frontend web] --> API[FastAPI]
    API --> S[Serviços de aplicação]
    S --> DB[(SQLite)]
    S --> O[Orquestrador]
    O --> R[Pesquisador]
    O --> W[Roteirista]
    O --> Q[Revisor]
    O --> B[Serviço de storyboard]
    R --> P[Adaptadores de IA e pesquisa]
    W --> P
    Q --> P
    B --> P
    O --> DB
    B --> FS[Armazenamento de artefatos]
    O --> H[Aprovação humana via API]
```

O orquestrador é responsável pelo estado do fluxo. Agentes retornam resultados estruturados e não escrevem diretamente no banco. Serviços validam e persistem os resultados. O storyboard é um serviço do MVP; poderá tornar-se um agente de direção visual dedicado posteriormente.

## 4. Stack tecnológica

| Camada | MVP proposto | Evolução condicionada à necessidade |
|---|---|---|
| Interface | HTML, CSS, JavaScript, Fetch API | React/TypeScript |
| Backend | Python 3.12, FastAPI, Pydantic | Serviços separados se houver gargalos |
| IA | OpenAI Agents SDK via adaptador | Outros provedores e modelos |
| Persistência | SQLite, SQLAlchemy, Alembic | PostgreSQL |
| Execução | Worker local separado, fila persistida no banco | Redis e fila dedicada |
| Arquivos | Diretório local privado | Object storage compatível com S3 |
| Testes | pytest e testes HTTP | CI e testes de carga |
| Versionamento | Git e GitHub | CI/CD, ambientes de homologação |
| Voz | Fora do MVP | ElevenLabs API |
| Assets | Links e descrição no storyboard | Pexels API e outros catálogos licenciados |
| Renderização | Fora do MVP | FFmpeg/MoviePy; Remotion, Manim, Three.js conforme casos de uso |

Versões de dependências serão fixadas após um teste de compatibilidade. A escolha do modelo de IA e do serviço de pesquisa depende de qualidade, disponibilidade e orçamento; não há compromisso com um modelo específico neste documento.

## 5. Módulos

| Módulo | Responsabilidade |
|---|---|
| projects | Projetos, tema, formato, duração, perfil editorial |
| editorial | Regras de estilo, quatro pilares, versões de instruções |
| orchestration | Máquina de estados, execução, limites e retomada |
| agents | Pesquisa, roteiro e revisão com entradas e saídas tipadas |
| storyboard | Segmentação do roteiro e planejamento visual/sonoro |
| approvals | Aprovação/rejeição de artefatos versionados |
| integrations | Adaptadores de IA, pesquisa e futuras APIs |
| storage | Banco, repositórios e arquivos |
| observability | Eventos, métricas, custos e erros |
| api | Rotas HTTP, validação e tratamento de erros |

O perfil editorial preserva filosofia/estoicismo, psicologia/comportamento humano, neurociência/consciência e Maquiavel/inteligência estratégica. O formato curto tem duração-alvo configurável, inicialmente 60–65 segundos. Gancho natural, conceito correto, exemplo cotidiano, aplicação, reflexão e CTA contextualizada são regras editoriais; estética cinematográfica escura, preto/dourado e personagem de marca orientam o storyboard, sem exigir geração de imagens no MVP.

## 6. Agentes e contratos

| Componente | Entrada | Saída | Restrições |
|---|---|---|---|
| Orquestrador | projeto, estado, orçamento | tarefas, transições e eventos | não inventa fontes ou conteúdo |
| Pesquisador | tema, perfil editorial | conceitos, afirmações, fontes e lacunas | verificar fontes acessíveis; sinalizar incerteza |
| Roteirista | pesquisa aprovada para uso, briefing | roteiro segmentado, referências, duração estimada | sem citações inventadas; não alterar fatos sem evidência |
| Revisor | roteiro, pesquisa e regras | parecer, problemas, correções sugeridas | distinguir evidência de hipótese; não aprova em nome do humano |
| Serviço de storyboard | roteiro aprovado, perfil visual | cenas, tempos estimados, buscas, áudio e transições sugeridos | respeitar licenças; não prometer mídia disponível |

Agentes futuros: diretor visual, narrador, editor, designer e analista. Cada um será introduzido somente após validação do fluxo precedente.

### 6.1 Envelope de tarefa (exemplo JSON)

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

### 6.2 Resultado de tarefa

```json
{
  "schema_version": "1.0",
  "task_id": "task_456",
  "status": "succeeded",
  "artifact_type": "script",
  "payload": {
    "title": "Exemplo de roteiro",
    "language": "pt-BR",
    "estimated_duration_seconds": 63,
    "segments": [
      {"id": "s1", "role": "hook", "text": "Texto do gancho", "claim_ids": []}
    ]
  },
  "warnings": [],
  "usage": {"input_tokens": 0, "output_tokens": 0}
}
```

Valores ilustrativos, não medições reais. O serviço valida o schema Pydantic, registra o artefato e suas dependências, e calcula custos com a tabela de preços configurada. Resultados inválidos recebem tentativa limitada de reparo. O modelo não controla credenciais, permissões, estado do banco ou limites de execução.

### 6.3 Schemas de artefatos

- Research: tema, resumo, claims (id, texto, source_ids, nível de evidência), sources (id, URL, título, data de acesso), lacunas.
- Script: título, idioma, segmentos (id, papel, texto, claim_ids), duração estimada.
- Review: verdict (pass/revise), issues (segment_id, severity, reason, suggestion), observações.
- Storyboard: script_artifact_id, scenes (segment_ids, start_ms, end_ms, descrição visual, termos de busca, áudio, transição, indicação de licença), duração estimada.
- Approval: artifact_id, versão, decisão, responsável, motivo e timestamp.

## 7. Fluxo e comunicação

```mermaid
flowchart TD
    A[Tema e briefing] --> B[Pesquisa]
    B --> C[Roteiro]
    C --> D[Revisão]
    D -->|Ajustes dentro do limite| C
    D -->|Parecer favorável| E{Aprovação humana do roteiro}
    D -->|Limite atingido| X[Revisão manual]
    E -->|Rejeitado| X
    X -->|Nova versão autorizada| C
    E -->|Aprovado| F[Storyboard]
    F --> G{Aprovação humana final}
    G -->|Ajustes| F
    G -->|Aprovado| H[Exportação]
```

Comunicação interna por chamadas de serviços Python e artefatos persistidos, não por endpoints HTTP entre agentes. A API recebe solicitações, o worker executa etapas, e a interface consulta o progresso. Cada execução fixa a versão do briefing, perfil editorial e configuração de modelo.

Estados do run: queued, running, awaiting_approval, needs_manual_review, completed, failed, cancelled. A etapa atual é armazenada separadamente. Transições são verificadas no serviço de aplicação. Política candidata (A02, ainda não ratificada): até duas novas tentativas para erros transitórios e até duas rodadas automáticas de correção editorial. Não tratar esses limites como regra operacional até aprovação e implementação testada. Cancelamento impede novas etapas; chamadas externas já iniciadas podem consumir recursos.

O worker reivindica tarefas atomicamente, mantém lease com expiração e registra cada tentativa. Em reinício, tarefas expiradas são recuperadas. Chaves de idempotência e restrições únicas reduzem duplicação de artefatos; uma chamada externa interrompida pode gerar cobrança duplicada e deve ser registrada como risco.

## 8. Banco de dados

SQLite no MVP, com foreign_keys habilitadas, WAL quando adequado, transações curtas e um worker inicial. SQLAlchemy e Alembic isolam a persistência e gerenciam migrações.

| Tabela | Campos principais |
|---|---|
| projects | id PK, title, topic, pillar, format, target_duration, editorial_profile_id FK, created_at, updated_at |
| editorial_profiles | id PK, name, version, rules_json, created_at |
| runs | id PK, project_id FK, status, current_step, config_json, budget_limit, created_at, updated_at |
| agent_tasks | id PK, run_id FK, agent, status, attempt, idempotency_key UNIQUE, lease_until, input_json, error_code |
| artifacts | id PK, run_id FK, type, version, schema_version, payload_json, file_path, created_at |
| artifact_dependencies | artifact_id FK, parent_artifact_id FK, PK composta |
| approvals | id PK, artifact_id FK, actor_id FK, decision, reason, created_at |
| users | id PK, display_name, created_at |
| usage_events | id PK, task_id FK, provider, model, input_tokens, output_tokens, estimated_cost_minor, currency, created_at |
| run_events | id PK, run_id FK, event_type, payload_json, created_at |

Relações: projeto 1:N execuções; execução 1:N tarefas e artefatos; artefato N:N dependências e 1:N decisões. Restringir versão por (run_id, type, version), indexar status das tarefas e FKs usadas em consultas. IDs UUID, datas UTC, valores monetários em unidades menores inteiras e moeda explícita. Custos desconhecidos permanecem nulos, nunca zero por conveniência.

Artefatos são imutáveis: alterações geram versões novas. Aprovações referenciam a versão exata. O MVP poderá operar em ambiente local de usuário único, mas um identificador local não constitui autenticação. O servidor deve derivar a identidade/ator de contexto confiável, nunca confiar em `actor_id` enviado pelo cliente. Validar Host/Origin, manter bind em loopback, restringir CORS e proteger operações mutáveis contra requisições de origem indevida. Autenticação e isolamento por organização são obrigatórios antes de acesso remoto multiusuário.

## 9. API REST

Prefixo `/api/v1`. JSON para entrada e saída. OpenAPI gerado pelo FastAPI.

| Método | Rota | Finalidade |
|---|---|---|
| POST | /projects | Criar projeto |
| GET | /projects | Listar projetos |
| GET | /projects/{id} | Consultar projeto |
| PATCH | /projects/{id} | Atualizar briefing para próximas execuções |
| POST | /projects/{id}/runs | Iniciar execução (202) |
| GET | /runs/{id} | Consultar estado, etapa e custos |
| GET | /runs/{id}/events | Histórico de eventos |
| GET | /runs/{id}/artifacts | Listar artefatos |
| GET | /artifacts/{id} | Consultar versão e conteúdo |
| POST | /artifacts/{id}/approvals | Aprovar ou rejeitar versão |
| POST | /runs/{id}/cancel | Solicitar cancelamento |
| POST | /runs/{id}/retry | Retomar etapa elegível |
| GET | /runs/{id}/export | Exportar resultado aprovado em Markdown/JSON |

Exemplo de criação de projeto:

```json
{
  "title": "Dissonância cognitiva",
  "topic": "Dissonância cognitiva aplicada ao cotidiano",
  "pillar": "psicologia/comportamento humano",
  "format": "short_vertical",
  "target_duration_seconds": 63,
  "editorial_profile_id": "perfil_reflexos_v1"
}
```

Erros: 400 requisição incompatível, 404 recurso ausente, 409 conflito de estado, 422 schema inválido, 429 limite de uso, 500 falha interna. Resposta padronizada com code, message e request_id. O frontend consulta progresso periodicamente; SSE ou WebSocket serão avaliados apenas se necessário.

## 10. Integrações externas

- Adaptador LLM: invocação de agente, saída estruturada, métricas de uso, timeout e tratamento de falhas.
- Adaptador de pesquisa: consulta e recuperação de fontes reais por serviço escolhido; links gerados pelo modelo não são evidência de verificação. Sem acesso a pesquisa, indicar bloqueio e solicitar referências humanas.
- ElevenLabs (futuro): narração após roteiro aprovado, controle de voz e créditos.
- Pexels (futuro): busca de mídia e metadados de origem/licença, sem presumir que toda utilização comercial é permitida.
- FFmpeg/MoviePy (futuro): composição, áudio e legendas; execução isolada e limitada em recursos.

Não usar Pinterest como fonte automática de mídia licenciada. Registrar origem e condições de uso de cada asset efetivamente utilizado.

## 11. Segurança, custo e qualidade

- Segredos em variáveis de ambiente; `.env` fora do Git e `.env.example` sem chaves reais.
- Backend local vinculado exclusivamente a 127.0.0.1, CORS restrito e frontend/API preferencialmente na mesma origem; validar Host e Origin para reduzir riscos de DNS rebinding e requisições cross-origin.
- Identidade local não equivale a autenticação: não confiar em `actor_id` recebido do cliente; derivar o ator no servidor. Proteger endpoints mutáveis e não expor a API à rede local.
- Validar entradas, limitar tamanhos, bloquear caminhos de arquivos arbitrários e não executar código produzido por agentes.
- Tratar material de pesquisa como dados não confiáveis; impedir que instruções de páginas alterem ferramentas, permissões ou objetivos dos agentes.
- Restringir URLs e acesso de rede, prevenir SSRF e proteger logs de segredos e dados pessoais.
- Antes de exposição externa: HTTPS, autenticação, autorização por recurso, rate limiting, proteção CSRF quando aplicável, política de retenção e requisitos de privacidade.
- Configurar orçamento por execução e por mês, limite de tokens, timeout e concorrência; reservar custo máximo estimado antes de novas chamadas, contabilizar uso real e parar ao atingir limites. Cobrança final pode divergir da estimativa.
- Usar modelos mais econômicos quando atingirem critérios de qualidade; evitar repetir pesquisa válida sem necessidade.
- Backups consistentes do SQLite e arquivos, teste de restauração e logs de mudanças.
- Não renderizar vídeo pesado durante o MVP; usar mocks de IA nos testes de rotina.

## 12. Estrutura do repositório

```text
reflexos-ai-studio/
├── README.md
├── PROJECT.md
├── ARCHITECTURE.md
├── docs/
│   └── adr/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── core/
│   │   ├── projects/
│   │   ├── editorial/
│   │   ├── orchestration/
│   │   ├── agents/
│   │   ├── storyboard/
│   │   ├── approvals/
│   │   ├── integrations/
│   │   ├── storage/
│   │   └── observability/
│   ├── migrations/
│   ├── tests/
│   └── pyproject.toml
├── frontend/
│   ├── index.html
│   ├── css/
│   └── js/
├── data/                 # privado, ignorado pelo Git
├── .env.example
└── .gitignore
```

## 13. Testes e critérios de aceite do MVP

- Unitários: validação de schemas, transições, cálculo de custos, regras de aprovação.
- Integração: API, SQLite temporário, worker, migrações, adaptadores simulados e erros de provedores.
- Ponta a ponta: criação de tema → pesquisa → roteiro → revisão → aprovação → storyboard → aprovação → exportação.
- Resiliência: reinício do worker, cancelamento, repetição de requisição e falhas de rede.
- Editorial: roteiro natural, coerência com fontes, duração estimada, ausência de citações inventadas, storyboard alinhado aos segmentos.
- Segurança: não expor segredos, não aprovar versões antigas, não contornar limites ou executar instruções externas.

O MVP estará pronto quando o fluxo completo puder ser reproduzido, retomado após falha, revisado por humano e exportado sem perder versões e referências. Metas quantitativas iniciais serão definidas após medir a produção manual: tempo por vídeo, custo por roteiro aprovado, taxa de retrabalho e qualidade editorial.

## 14. Evolução e aprendizado

| Fase | Entrega | Fundamentos aprendidos |
|---|---|---|
| 0 | Contratos, schemas e validação | Python, tipos, Pydantic, JSON e testes |
| 1 | Persistência e API mínima | SQL, SQLite candidato, migrações, HTTP e CRUD |
| 2 | Orquestração com worker e agentes simulados | funções, classes, estados, filas, persistência e idempotência |
| 3 | Controles, segurança e testes de recuperação | pytest, transações, segurança local e resiliência |
| 4 | Integrações reais autorizadas | APIs, adaptadores e observabilidade, somente após A03 e controles aprovados |
| 4 | Voz, assets e legendas | áudio, metadados, sincronização |
| 5 | Composição e renderização | FFmpeg, processamento, jobs |
| 6 | Gestão e possível SaaS | autenticação, PostgreSQL, isolamento, observabilidade e faturamento |

Não migrar para microsserviços somente por previsão de crescimento. Separar renderização ou outros módulos quando métricas de carga, disponibilidade e manutenção justificarem.

## 15. Decisões pendentes e registros ADR

- ADR-001: monólito modular (proposto).
- ADR-002: SQLite e migração futura a PostgreSQL (proposto).
- ADR-003: comunicação por contratos e artefatos (proposto).
- ADR-004: aprovação humana e política de versões (proposto).
- ADR-005: escolha do modelo de IA, pesquisa e orçamento (pendente de teste).
- ADR-006: estratégia de implantação e autenticação remota (pendente, fora do MVP).

Antes do desenvolvimento, validar compatibilidade das bibliotecas, custo real das APIs, licenças e disponibilidade do ambiente. A arquitetura não constitui implementação testada nem garante monetização. MASTER_PLAN.md v0.1 é a referência estratégica principal conforme DP-17; PROJECT.md v0.2.1 define o escopo e requisitos atualmente disponíveis. O planejamento central histórico anterior não foi recuperado, e sua ausência não deve ser interpretada como reconstrução ou equivalência.

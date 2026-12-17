# Reflexos AI Studio — DECISION_LOG.md

**Versão:** 0.1.0  
**Data:** 15/12/2026  
**Status:** registro de decisão aprovado  
**Escopo:** governança documental da Fase 0

## DP-17 — Adoção do MASTER_PLAN como referência estratégica principal

**Status: APROVADA**

- **Decisão:** adotar oficialmente o arquivo `docs/strategy/MASTER_PLAN.md`, versão v0.1, como referência estratégica principal do Reflexos AI Studio.
- **Data da aprovação:** 15/12/2026.
- **Autoridade:** aprovação expressa do responsável humano do projeto.
- **Efeito:** define a hierarquia documental e encerra a pendência de DP-17 quanto à escolha da referência estratégica.
- **Limite:** esta aprovação não ratifica automaticamente propostas técnicas, ADRs, stack, provedores, orçamento, contratos, políticas de retry, metas, tamanho do piloto, workflow, perfil editorial executável ou funcionalidades futuras.

### Registro da lacuna histórica

O planejamento central histórico anterior não foi recuperado. A adoção do MASTER_PLAN v0.1 é uma decisão explícita de governança para estabelecer a referência daqui em diante; não significa que o documento novo seja cópia, reconstrução integral ou equivalente ao planejamento ausente. A lacuna deve permanecer registrada em documentos e auditorias futuras.

### Hierarquia documental aprovada

| Documento | Autoridade principal |
|---|---|
| `MASTER_PLAN.md` | Estratégia, missão, visão, objetivos, prioridades, governança e direção de evolução. |
| `PROJECT.md` | Definição do produto, escopo, requisitos funcionais/não funcionais e critérios de aceite. |
| `ARCHITECTURE.md` | Arquitetura técnica, módulos, stack candidata/aprovada, dados, APIs e ADRs. |
| `AGENTS.md` | Papéis, responsabilidades, entradas, saídas, permissões e critérios dos agentes. |
| `WORKFLOW.md` | Estados, transições, dependências, aprovações, falhas, tentativas, retomada e exportação. |
| `EDITORIAL_SKILL.md` | Identidade editorial, padrões de conteúdo, estilo visual e avaliação humana. |
| `ROADMAP.md` | Fases, sequência de implementação, backlog, marcos e gates. |
| `docs/audits/*` | Evidências históricas de auditoria, achados, limitações e pareceres; não substituem decisões aprovadas. |

Os documentos especializados são fontes de verdade dentro de seus domínios, desde que permaneçam compatíveis com a direção estratégica e o escopo aprovados. Em caso de conflito, registrar o achado e propor correção/ADR; não resolver divergências silenciosamente nem permitir que um documento especializado altere unilateralmente a estratégia.

## O que esta decisão não aprova

Permanecem pendentes, conforme a auditoria geral:

- ADRs e decisões de stack, banco, worker, provedores e modelos;
- contratos completos de briefing, pesquisa, roteiro, revisão, aprovação e exportação;
- política de custos, moeda, tetos, reservas e autorização de chamadas pagas;
- política de retry, retomada, idempotência e reconciliação de cobranças;
- promoção formal do WORKFLOW v0.2.1 como workflow canônico;
- definições finais de rubrica, duração, amostra piloto e metas de desempenho;
- controles técnicos de segurança e preparação para qualquer acesso remoto;
- biblioteca audiovisual, renderização, publicação automatizada e SaaS.

## Situação da Fase 0 após DP-17

| Item | Situação |
|---|---|
| Escolha da referência estratégica | **Concluída:** MASTER_PLAN v0.1 adotado por DP-17. |
| Registro da ausência do planejamento histórico | **Concluído:** lacuna declarada, sem reconstrução presumida. |
| Inventário e reconciliação dos documentos | Em andamento. |
| Correção da ordem I11 | Pendente de sincronização entre ARCHITECTURE, AGENTS, WORKFLOW e ROADMAP. |
| Correções críticas de contratos e segurança | Pendentes (G01, G05, G06, G07, G08 e G09). |
| Ratificação dos ADRs e baseline técnica integrada | Pendente. |
| Integrações pagas | Bloqueadas até controles, orçamento e aprovação humana. |

## Próximos passos recomendados

1. Sincronizar a sequência I11: contratos e schemas → persistência/migrações → orquestração e agentes simulados → controles e testes → integrações reais somente após autorização de orçamento.
2. Consolidar os contratos e os campos/enums pendentes antes da implementação.
3. Resolver a persistência de aprovações, evidências, custos e exportação.
4. Definir segurança local e fronteiras de confiança antes de qualquer exposição externa.
5. Ratificar ADRs e aprovar a baseline técnica integrada antes da implementação oficial.

**Nota de execução:** este registro e sua aprovação não comprovam implementação, execução de testes, compatibilidade de bibliotecas, uso de APIs, desempenho ou validação de produto.

## DP-18 — Aprovação da direção técnica inicial do MVP (A01)

**Status: APROVADA**

- **Decisão:** aprovar a proposta A01 como direção técnica inicial do MVP do Reflexos AI Studio.
- **Data da aprovação:** 16/12/2026.
- **Autoridade:** aprovação expressa do responsável humano do projeto.
- **Arquitetura:** monólito modular.
- **Backend:** Python com FastAPI.
- **Persistência inicial:** SQLite.
- **Execução de tarefas:** um worker local.
- **Agentes:** Pesquisador, Roteirista e Revisor.
- **Orquestração:** determinística; nenhum agente LLM terá autoridade para controlar livremente os demais.
- **Storyboard:** serviço independente, não um quarto agente.
- **Aprovações humanas:** H1 para roteiro e H2 para storyboard.
- **Limite de integração:** integrações pagas somente após contratos, persistência, mocks, controles e testes pertinentes, além de autorização humana e orçamento aprovado.
- **Resultado pretendido do MVP:** pesquisa fundamentada, roteiro revisado e storyboard exportável. Edição e publicação automáticas permanecem fora do MVP inicial.

### Justificativa

A direção prioriza simplicidade operacional, separação clara de responsabilidades, previsibilidade, rastreabilidade e baixo custo inicial. O monólito modular evita a complexidade prematura de microsserviços; SQLite reduz a infraestrutura necessária; o worker separa tarefas demoradas do atendimento da aplicação; agentes especializados tornam a qualidade mais verificável; a orquestração determinística mantém o fluxo sob controle; e os gates humanos preservam a responsabilidade editorial.

### Limites da aprovação

Esta decisão aprova a direção arquitetural, não constitui aprovação da baseline técnica integrada nem comprova implementação. Permanecem pendentes as definições detalhadas de contratos, schemas, persistência, segurança, política de falhas/retries, custos, provedores, testes e critérios de aceite. Esses itens serão tratados nas decisões e etapas seguintes da Fase 0.

### Próxima decisão

A02 — política de falhas, tentativas, idempotência, retomada e recuperação. A aprovação de A01 não antecipa nem aprova A02.


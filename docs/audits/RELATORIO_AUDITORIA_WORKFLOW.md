# Reflexos AI Studio — Relatório de auditoria documental

Auditado: WORKFLOW.md v0.1.0. Revisão proposta: WORKFLOW_REVISADO.md v0.2.0.

## Escopo e evidências

Leitura documental dos arquivos locais ARCHITECTURE.md, AGENTS.md e WORKFLOW.md (todos v0.1.0); comparação por seção. Diretrizes permanentes fornecidas pelo responsável: modularidade, identidade editorial, MVP progressivo, aprendizado, controle de custo/qualidade/segurança, aprovação humana, potencial SaaS. PROJECT.md e planejamento central integral não foram localizados entre arquivos disponíveis nem na busca realizada; não se presume seu conteúdo. Não há evidência de aprovação formal dos ADRs, implementação, execução de testes ou renderização Mermaid.

## Matriz de compatibilidade

| Área | Evidência | Parecer |
|---|---|---|
| Escopo MVP | ARCH §1,4,6; AGENTS §1,2,8; WF §1,4,13 | Coerente: pré-produção, três agentes, storyboard como serviço; sem vídeo automático |
| Arquitetura | ARCH §2–4,7; AGENTS §4,10; WF §2,5,8 | Coerente: monólito, worker local, comunicação interna por contratos e adaptadores |
| Autoridade humana | ARCH §6–8; AGENTS §2,4,7,8; WF §7 | Coerente no princípio; guardas precisam formalização |
| Custos e recuperação | ARCH §7,8,11; AGENTS §12; WF §9–10 | Viável conceitualmente; persistência e reconciliação exigem especificação |
| Identidade editorial | ARCH §5; AGENTS §3,5–8,13; WF §11 | Coerente; duração e rubrica devem ser calibradas |
| Futuro | ARCH §4,10,14; AGENTS §9; WF §13 | Coerente na separação, mas junções e ciclo de vida precisam definição |
| Planejamento central e PROJECT | Não disponíveis integralmente | Compatibilidade não verificável |

## Registro de inconsistências e riscos

Gravidade indica impacto potencial, não falha observada em software. Alta: pode permitir bypass, gasto ou perda de consistência; média: ambiguidade de contrato/processo; baixa: manutenção documental.

| ID | Gravidade | Evidência documental | Achado e tratamento proposto |
|---|---|---|---|
| I01 | Alta | WF §3 versus §9; AGENTS §12 | Caminho de lacuna factual não passa explicitamente pelo limite editorial. Unificar guarda e contabilizar antes de agendar pesquisa. |
| I02 | Alta | WF §3,7; AGENTS §8 | Retorno manual direto ao storyboard pode ser interpretado como bypass de H1. Exigir roteiro vigente aprovado e validação de storyboard. |
| I03 | Alta | WF §5,7; ARCH §7 | Sequência representa próxima tarefa mesmo no gate. Explicitar ramificação, transação e ausência de tarefa executável quando pendente/rejeitado. |
| I04 | Alta | ARCH §8; WF §8–10 | Campos principais não especificam reserva durável, tentativas individuais, posse, preço e rodadas. Propor migração mínima e ADR; não afirmar que campos existem. |
| I05 | Alta | WF §9–10; ARCH §7 | Timeout pode ocorrer após cobrança; retry cego pode duplicar gasto. Exigir reconciliação/autorização e contabilizar resultado tardio sem duplicação. |
| I06 | Média | WF §2,8–10 | Orçamento fixado e retomada por falta de orçamento carecem de regra de alteração. Propor revisão auditável ou novo run; retry não amplia limite. |
| I07 | Alta | WF §6,12; ARCH §8 | SQLite e filesystem não têm transação conjunta; risco de pacote órfão ou completed inconsistente. Propor manifesto, checksum, promoção e recuperação. |
| I08 | Média | WF §6,9 | failed permite retry, mas limite técnico não reinicia: definir autorização e nova geração de tarefa auditável. |
| I09 | Alta | WF §7; ARCH §8 | Aprovação de Script precisa vincular Review vigente e dependências; repetição idempotente precisa preceder conflito de estado. Propor contrato e unicidade. |
| I10 | Alta | WF §13 | Junções no Mermaid futuro não expressam AND por si; remover seta direta redundante para editor e explicitar dependências conjuntas, invalidação e execução audiovisual separada. |
| I11 | Média | ARCH §14; AGENTS §16; WF §15 | Ordens de implementação diferem: worker/mocks antes ou depois dos agentes. Não é conflito de execução; ratificar ordem no ROADMAP, preferindo contratos e mocks antes de chamadas pagas. |
| I12 | Média | ARCH §6.2–6.3; AGENTS §6; WF §5 | Exemplo Script da arquitetura omite language exigido no schema; exemplo de arquitetura deve ser atualizado em revisão própria. WF preserva contrato completo. |
| I13 | Média | AGENTS §6,14; WF §11 | Ajuste humano de duração não pode dispensar pass nem alterar snapshot silenciosamente. Ratificar regra de novo run quando alvo muda. |
| I14 | Baixa | ARCH §7; AGENTS §10; WF §3 | Diagramas parcialmente duplicados e com menor detalhe nos documentos anteriores; manter WORKFLOW como referência operacional após ratificação, atualizar referências sem copiar toda máquina de estados. |
| I15 | Média | WF §6–7 | Bloqueio de orçamento pode acontecer antes de worker iniciar; incluir queued → needs_manual_review. |
| I16 | Média | WF §5,8,9; ARCH §9 | GET run não substitui listagem de artefatos; sequência corrigida. Payload de retry, aprovação e aumento de orçamento ainda precisam OpenAPI ratificado. |

Nenhuma alteração foi feita nos originais. I11–I14 exigem alinhamento transversal; demais ajustes são propostas no workflow revisado, ainda não implementadas.

## Decisões e aprovações

Aprovadas como diretrizes: exclusivamente orientações explícitas do responsável, não ADRs técnicos. Propostas: ADR-001 a 004, stack local, três agentes, storyboard serviço, H1/H2, limites de duas tentativas e duas rodadas, persistência complementar, política de exportação e fluxo futuro. Pendentes de validação: ADR-005/006, modelos, pesquisa, custos e moeda, licenças, rubrica 80%, duração calibrada, compatibilidade integral com referências ausentes. Dependentes de implementação: schemas, transações, idempotência, lease, reservas, segurança, recuperação e testes.

| Aprovação | Responsável | Condição |
|---|---|---|
| A01 Escopo e ADRs 001–004 | Diretor humano | Conferir PROJECT e planejamento central; ratificar arquitetura e gates |
| A02 Política de falhas | Diretor humano | Ratificar limites, backoff, risco de cobrança e retry manual |
| A03 Orçamento | Diretor humano | Definir moeda, limites run/mês e autorização de aumento antes de chamadas pagas |
| A04 Contratos e persistência | Diretor humano com revisão técnica | Ratificar campos, migrations e semântica de aprovação/idempotência |
| A05 Qualidade | Diretor humano | Calibrar duração/rubrica em amostras dos quatro pilares |
| A06 Evolução | Diretor humano | Ratificar ordem de implementação e separação dos runs futuros |

## Mermaid e viabilidade

Quatro diagramas foram inspecionados textualmente: fluxo MVP, sequência, estados e fluxo futuro. Foram corrigidas guardas editoriais, caminho manual, gate na sequência, transição de bloqueio e dependências futuras. Setas não são validação de execução: o orquestrador deve impor as regras em código. Não houve parser Mermaid nem renderização, logo sintaxe/renderização permanece pendente. Um worker local e SQLite são plausíveis para MVP textual; concorrência, WAL, leases, limites de API, recuperação, capacidade e custos reais exigem validação empírica. Não há resultados de testes. WF-01 a WF-25 são cenários de aceite planejados.

## Parecer

Recomenda-se aprovação condicional da revisão documental, não aprovação definitiva nem início de chamadas pagas. Recuperar documentos ausentes, ratificar decisões e ADRs, atualizar referências cruzadas e iniciar implementação incremental com mocks. Somente declarar MVP validado após evidência dos testes e piloto editorial autorizado.

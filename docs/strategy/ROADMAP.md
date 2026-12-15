# Reflexos AI Studio — ROADMAP.md

Versão: 0.1.0 | Status: proposta para aprovação | Data: 30/11/2026

## 1. Propósito e fontes

Transformar a especificação do Reflexos AI Studio em entregas incrementais: primeiro pré-produção editorial assistida, depois automação audiovisual e, se validada a demanda, SaaS. O Reflexos do Sucesso é o laboratório de aplicação; o desenvolvimento é também formação profissional Full Stack. Não confundir documentação, código escrito, software testado e produto validado.

Referências consultadas: MASTER_PLAN.md v0.1 (adotado como referência estratégica principal pela DP-17 em 15/12/2026), PROJECT.md v0.2.1, ARCHITECTURE.md v0.1.0, AGENTS.md v0.1.0, WORKFLOW.md v0.2.1 (revisão candidata, não aprovada), EDITORIAL_SKILL.md v1.0.0, relatórios de auditoria e ROADMAP.md. O planejamento central histórico não foi recuperado; a ausência está registrada, sem alegação de reconstrução. No repositório, a revisão v0.2.0 está no caminho WORKFLOW.md; versões anteriores e cópias de trabalho também existem na Biblioteca e precisam de reconciliação de inventário. Nenhum teste do produto foi executado neste trabalho.

## 2. Estratégia e limites

Diretrizes estabelecidas: modularidade, aprendizado, evolução por MVP, identidade editorial, controle de qualidade/custos/segurança e supervisão humana. Stack candidata: HTML/CSS/JS, Python 3.12, FastAPI, Pydantic, SQLite, SQLAlchemy, Alembic, pytest, Git, worker local e adaptador do OpenAI Agents SDK. Fixar versões após prova de compatibilidade. Sem microsserviços, Redis, React, renderização, TTS, publicação automática ou multi-tenancy obrigatórios no MVP.

O MVP recebe briefing e entrega Research, Script, Review, Storyboard e pacote Markdown/JSON aprovado. Três agentes especializados; orquestrador determinístico e storyboard como serviço. Aprovação H1 do roteiro vigente e H2 da pré-produção vigente. Sem chamadas pagas antes de aprovação de orçamento e ferramentas. Usar mocks e fontes de teste explicitamente identificadas antes do piloto.

## 3. Mapa de evolução

```mermaid
flowchart TD
 A[F0 Governança] --> B[F1 Fundação Full Stack]
 B --> C[F2 Fluxo com mocks]
 C --> D[F3 Agentes reais controlados]
 D --> E[F4 Storyboard e exportação]
 E --> F[F5 Piloto e aceite MVP]
 F --> G[F6 Voz e materiais]
 G --> H[F7 Timeline e render]
 H --> I[F8 Métricas e operação]
 I --> J[F9 Validação comercial]
 J --> K[F10 SaaS condicionado]
```

Ordem proposta resolve I11: contratos, persistência e fluxo mínimo com mocks antecedem chamadas externas. F3 e F4 são incrementos sobre o fluxo simulado, não novas arquiteturas. Fases futuras só iniciam após aceite anterior pertinente e autorização humana. O diagrama foi escrito, não validado por parser Mermaid.

## 4. Fases de desenvolvimento

| Fase | Entrega e tarefas | Competências | Gate de conclusão |
|---|---|---|---|
| F0 — Governança | Registrar DP-17; consolidar inventário e hierarquia documental; reconciliar versões; resolver I11–I14 e achados críticos; ratificar A01–A06 e ADRs pertinentes; fechar contratos, orçamento, escopo e corpus | requisitos, ADR, Git, critérios de aceite | decisão estratégica registrada; fontes e versões rastreáveis; pendências críticas resolvidas ou formalmente bloqueadas com responsável; baseline técnica aprovada; sem chamadas pagas |
| F1 — Fundação | Repositório, ambiente virtual, dependências fixadas, .env.example, .gitignore, API health, CRUD projects, schemas de briefing/artefatos, migrations, interface mínima | Python, funções, módulos, HTTP, JSON, SQL, DOM, Fetch, CRUD | instalação reproduzível; projeto criado/listado/editado; migration e testes de contrato passam; segredos fora do Git |
| F2 — Orquestração simulada | Máquina de estados, worker local, fila persistida, mocks dos três agentes e storyboard, H1/H2 simulados, histórico, limites, idempotência, reservas e exportação simulada | classes, enums, transações, dependências, exceções, pytest, máquinas de estados | fluxo feliz sem API paga; bloqueios e retomada demonstrados; contratos e testes de segurança/resiliência aplicáveis passam |
| F3 — Agentes reais | Prova de compatibilidade SDK; adaptador de IA/pesquisa; researcher, scriptwriter, reviewer; perfil editorial versionado; validação de evidências, custo e duração estimada | APIs, injeção de dependência, prompts, Pydantic, tratamento de rate limit, tokens | A03 autorizada; pesquisa rastreável; review pass precede H1; falhas e custos registrados; corpus inicial avaliado por humano |
| F4 — Pré-produção utilizável | Storyboard a partir de roteiro aprovado; interface de aprovação/rejeição e versões; pacote MD/JSON e manifesto; recuperação de exportação; documentação de uso | arquivos, checksums, versionamento de dados, interface assíncrona por polling, testes E2E | H1/H2 obrigatórios e vigentes; exportação consistente e repetível sem nova IA; testes obrigatórios do MVP aprovados |
| F5 — Piloto MVP | Comparar produção manual e assistida; amostras dos quatro pilares; revisão humana; corrigir regressões; medir custo e tempo; release versionada | métricas, qualidade, depuração, documentação, análise de dados | todos os critérios da seção 7 atingidos; diretor registra aceite; resultados e limitações publicados no repositório sem segredos |
| F6 — Voz e assets (futuro) | Run audiovisual separado, narrador e diretor visual; prova com TTS, áudio real, licenças, timestamps; design de capa | APIs de áudio, metadados, arquivos, direitos | voz fiel e aprovada, assets licenciados, custos controlados; sem modificar roteiro aprovado |
| F7 — Edição (futuro) | Timeline, alinhamento, legendas, efeitos, composição; preview leve e render final; designer; gates de vídeo e capa | FFmpeg/MoviePy, processamento de mídia, jobs e profiling | editor só inicia com entradas liberadas; vídeo reproduzível, sincronizado e aprovado; pacote exige capa e vídeo aprovados |
| F8 — Métricas (futuro) | Importação autorizada de dados, relatórios, hipóteses e experimentos; publicação manual | agregação SQL, visualização, estatística descritiva | métricas reproduzíveis, revisão de experimentos humana; sem alterar identidade automaticamente |
| F9 — Validação comercial (futuro) | Entrevistas com criadores, protótipo de oferta, custos por cliente, suporte, termos e licenças | descoberta de produto, unit economics, privacidade | evidência de demanda e disposição a pagar, margem potencial e risco aceitáveis; decisão go/no-go |
| F10 — SaaS (futuro) | Autenticação, autorização, isolamento por organização, quotas, auditoria, backups; PostgreSQL/object storage se justificados; implantação, cobrança e suporte | segurança, deploy, CI/CD, multi-tenancy, observabilidade | testes de isolamento e restauração, autorização de lançamento, custos e operação sustentáveis; sem exposição pública antecipada |

## 5. Cadência e estimativa

Estimativa de planejamento, não compromisso: F0 1 semana; F1 2; F2 3–4; F3 2–3; F4 2–3; F5 2–3. Total MVP: 12–16 semanas de calendário se houver 8–10 horas semanais dedicadas e dependências resolvidas. Reestimar após F1; bloqueios documentais, estudo e APIs podem ampliar prazo. F6–F10 sem prazo até métricas do piloto. Não trabalhar em várias fases críticas simultaneamente.

Rotina sugerida: 30% estudo dirigido, 50% implementação, 20% testes/documentação. Uma demonstração por semana, um incremento pequeno por vez. Em cada tarefa: compreender requisito, estudar fundamento, escrever código, explicar com palavras próprias, testar caso feliz e erro, fazer commit e registrar evidência. IA auxilia; o desenvolvedor precisa conseguir explicar e modificar o código sem depender de respostas prontas.

## 6. Backlog inicial executável

| ID | Tarefa | Dependência | Evidência |
|---|---|---|---|
| R00 | Registrar DP-17, reconciliar referências e ratificar escopo técnico | — | DECISION_LOG.md, matriz de fontes, inventário de versões e decisões pendentes |
| R01 | Criar repositório, README, ambiente e .gitignore | R00 para baseline oficial | instalação limpa e commit |
| R02 | API /health e teste HTTP | R01 | resposta local e pytest |
| R03 | Schemas Project/Briefing e validação | R02 | testes de entrada válida/inválida |
| R04 | SQLite, migrations e CRUD | R03 | persistência após reinício |
| R05 | Formulário web e listagem | R04 | demo DOM/Fetch e erros tratados |
| R06 | Contratos Research/Script/Review/Storyboard/Approval | R03 | fixtures e schemas, incluindo language |
| R07 | Máquina de estados e worker mock | R04,R06 | WF-01 e transições proibidas |
| R08 | Aprovação versionada, histórico e invalidação | R07 | WF-07–09,20,25 |
| R09 | Limites, reservas, retry e recuperação | R07 | WF-03–06,10–13,19,22–23 |
| R10 | Adaptador pesquisa/IA e corpus | R06,R09,A03 | prova limitada e revisão de fontes |
| R11 | Pesquisador, roteirista, revisor | R10 | ED aplicáveis e H1 vigente |
| R12 | Storyboard, H2 e exportação | R08,R11 | WF-14,21 e pacote válido |
| R13 | Segurança, backup/restauração e regressão | R12 | WF-15,16 e suíte obrigatória |
| R14 | Piloto, comparação e release MVP | R13,A05 | relatório e aceite humano |

R00 permanece parcialmente concluído: DP-17 está aprovada, mas a reconciliação documental e a ratificação da baseline técnica continuam pendentes. A ausência do planejamento central histórico não bloqueia a hierarquia, pois foi registrada formalmente; exercícios locais descartáveis sem custos podem ocorrer sem assumir ADR aprovado. Prioridades: P0 segurança e fluxo; P1 ergonomia; P2 melhorias opcionais. Cada issue registra fase, dependência, responsável, critérios, status e link de evidência. Estados do backlog: planejado, pronto, em andamento, revisão, bloqueado, concluído (distintos dos estados dos runs).

## 7. Definição de pronto e aceite MVP

Uma tarefa só é concluída quando código e documentação estão versionados, critérios atendidos, testes pertinentes executados com registro, erros tratados, sem segredos, revisão humana quando exigida e demonstração reproduzível. Uma fase só encerra com todos os itens obrigatórios aceitos; escopo extra não substitui pendência.

MVP: (1) briefing persistido; (2) pesquisa com evidências e lacunas; (3) roteiro segmentado e review pass; (4) H1 da versão vigente; (5) storyboard completo e validado; (6) H2 vigente; (7) exportação consistente e histórico recuperável; (8) limites de gastos e tentativas impostos em código; (9) recuperação, cancelamento, idempotência e segurança demonstrados; (10) piloto editorial aprovado pelo diretor. Não exige MP4, TTS ou publicação.

Cenários obrigatórios candidatos: WF-01–16, WF-19–23 e WF-25 (22 cenários de MVP, conforme revisão proposta); WF-17,18,24 são futuros. ED-01–06,09,10 aplicáveis ao MVP; ED-07,08,11,12 condicionados à produção audiovisual/capas. Ratificar aplicabilidade antes de congelar a suíte. Rodar unitários, integração com SQLite temporário, E2E com mocks, falhas induzidas e testes limitados de provedores autorizados. Validar sintaxe/renderização Mermaid e contratos OpenAPI separadamente. Não registrar teste como aprovado sem saída de execução, versão e data.

## 8. Indicadores e metas

| KPI | Cálculo / unidade | Meta proposta / condição | Frequência |
|---|---|---|---|
| Progresso da fase | itens obrigatórios aceitos / total | 100% para gate | semanal |
| Testes obrigatórios | aprovados / total obrigatório (não executado não conta) | 100% | por release |
| Validade de saída | entregues válidas / entregues | 100% | por run |
| Fundamentação | fatos centrais sustentados / fatos centrais auditados | 100% nas amostras | por H1 |
| Citações inventadas | contagem auditada | 0 | por H1 |
| Gates válidos | pacotes com H1/H2 vigentes / exportados | 100% | por exportação |
| Qualidade editorial | pontos / máximo aplicável | >=80%, sem falhas críticas/maiores; calibrar | por avaliação |
| Custo por roteiro aprovado | gasto de todos os runs do lote, inclusive falhas / roteiros aprovados | dentro de orçamento autorizado; redução após baseline | semanal |
| Tempo humano | minutos ativos por pacote aprovado, incluindo retrabalho | comparar mediana com manual | por piloto |
| Tempo total | briefing até pacote, separado tempo em aprovação | medir mediana | por piloto |
| Retrabalho | runs com correção / runs iniciados | medir antes de fixar redução | semanal |
| Falhas técnicas | runs failed / runs iniciados na coorte | medir por classe de falha | semanal |
| Aprovação | runs aprovados / runs submetidos a H2 | medir com tamanho de amostra | semanal |
| Aprendizado | tarefas explicadas e demonstradas sem assistência integral | uma demonstração semanal | semanal |

Denominador zero = não aplicável, não 100%. Separar cancelados, pendentes e falhos; usar coortes comparáveis. Registrar custo estimado, confirmado, reservado e incerto com moeda e tabela de preço; aplicar limite por run e mensal. Não inventar preços ou medir economia a partir de estimativas. Não atribuir retenção ou monetização exclusivamente à automação.

## 9. Plano de piloto

Proposta: 8 briefings (2 por pilar), com duração/complexidade semelhantes, mais exemplos negativos de regressão. Comparar trabalho manual e assistido sob critérios iguais, registrando minutos ativos, espera, custo incremental, revisões e qualidade humana. Usar conjunto de avaliação fixo para comparar versões de prompts, sem apresentar resultados fictícios como reais. Amostra pequena serve para detectar problemas, não comprovar causalidade. Após baseline, definir metas de redução com o diretor (por exemplo 20% de tempo humano, apenas hipótese). Registrar data, commit, perfil editorial, provedor, configuração, resultados e decisão. Publicação é manual; resultados públicos são métricas secundárias.

## 10. Aprendizado e evidências de portfólio

F1: explicar request/response, CRUD, validação, chaves primárias e migrations; demo do painel local. F2: desenhar máquina de estados, explicar transação e idempotência; demonstrar falha e recuperação. F3: explicar tokens, adaptadores, fontes, schemas e testes de agentes; mostrar exemplos anonimizados. F4: explicar dependências, aprovação e arquivos; demo ponta a ponta. F5: publicar estudo de caso com arquitetura, decisões, testes, métricas reais e limitações. Futuro: aprofundar algoritmos, sistemas operacionais, redes, concorrência, processamento de mídia e segurança conforme demanda. README em português e resumo técnico em inglês são sugestões para portfólio. Não divulgar chaves, dados privados, materiais sem licença ou receitas não verificadas.

## 11. Governança, riscos e decisões

| Risco | Mitigação | Gate |
|---|---|---|
| Escopo divergente de PROJECT | recuperar fonte e ratificar ADRs | F0 |
| Custo incerto/duplicado | reservas duráveis, reconciliação e bloqueio; sem retry cego | F2/F3 |
| Alucinações e prompt injection | fontes acessadas, dados externos não confiáveis, permissões mínimas, revisão | F3 |
| Perda de dados/versões | migrations, backups testados, manifesto e recuperação | F4 |
| Hardware limitado | execução textual local, um worker inicial; medir RAM/latência antes de render | F1/F7 |
| Perda de identidade | perfil versionado e corpus dos quatro pilares | F3/F5 |
| Direitos autorais e voz | origem, licenças e autorização de voz; bloqueio de mídia irregular | F6/F7 |
| Complexidade e baixa demanda | não migrar stack sem evidência; validar mercado antes de SaaS | F9 |

Classificação: aprovadas como diretrizes — modularidade, aprendizado, MVP, qualidade, identidade e supervisão humana. Propostas — ordem F0–F10, stack, worker, gates H1/H2, duas novas tentativas e duas rodadas editoriais, duração 60–65 s configurável, cronograma e corpus. Pendentes — A01 escopo/ADRs, A02 falhas, A03 moeda e orçamento run/mês, A04 contratos e persistência, A05 rubrica/duração, A06 evolução, E04–E06/E08 e referências ausentes. Dependentes de implementação — schemas, máquina de estados, reservas, idempotência, recuperação, segurança, exportação e testes. Não há aprovação formal de ADR registrada nas fontes consultadas.

## 12. Registro de progresso e próximos passos

Estado verificável em 15/12/2026: o repositório contém os documentos estratégicos, técnicos, editoriais e de auditoria; MASTER_PLAN v0.1 foi adotado como referência estratégica pela DP-17; o planejamento central histórico não foi recuperado. WORKFLOW.md no repositório está na versão 0.2.0, ainda proposta. A baseline técnica permanece pendente. Não há evidência de implementação do software ou testes executados; todas as fases de produto permanecem planejadas. Não atribuir porcentagem de software concluído pela quantidade de arquivos.

Modelo de revisão semanal: fase e issue; objetivo; realizado; commit/PR; teste e resultado; custo confirmado/incerto; aprendizado; bloqueio; próxima ação; decisão humana. Atualizar roadmap quando houver evidência, preservar histórico e registrar mudanças arquiteturais em ADR. Próxima ação: reconciliar os documentos técnicos, resolver I11 e os achados de contrato/segurança/custo, ratificar A01–A06 e aprovar a baseline técnica antes de R01–R02 oficiais. Exercícios locais sem custos podem antecipar o aprendizado. Nenhuma integração externa ou renderização foi executada neste planejamento.

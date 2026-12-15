# Reflexos AI Studio — MASTER_PLAN.md

| Campo | Registro |
|---|---|
| Versão | v0.1 — referência estratégica principal adotada (DP-17) |
| Data | 30/11/2026 |
| Status | Adotado como referência estratégica principal em 15/12/2026 (DP-17); propostas técnicas e decisões internas permanecem sujeitas a ratificação |
| Responsável pela aprovação | Diretor humano do projeto |
| Abrangência | Estratégia, produto, formação profissional, identidade, governança e evolução comercial |

## 1. Identidade do projeto

**Nome:** Reflexos AI Studio. **Marca editorial inicial:** Reflexos do Sucesso. São entidades distintas: o Studio é o sistema de produção; o canal é o primeiro usuário, laboratório e contexto editorial. A possibilidade de atender outras marcas não implica abandonar a identidade do canal.

**Propósito:** integrar programação, inteligência artificial e engenharia audiovisual em um sistema modular de produção assistida, capaz de reduzir tarefas repetitivas, preservar qualidade autoral e gerar competências profissionais demonstráveis.

**Missão do Studio (redação proposta):** tornar a produção audiovisual educacional mais organizada, confiável e eficiente, combinando automação responsável, criatividade humana e engenharia de software. **Missão editorial estabelecida:** despertar pela reflexão, ensinar pelo conhecimento e transformar pela consciência.

**Visão (proposta):** evoluir de uma ferramenta local de pré-produção validada pelo Reflexos do Sucesso para um sistema audiovisual modular e, se houver evidência de demanda e sustentabilidade, um produto comercial configurável.

**Valores:** rigor factual, autoria, originalidade, respeito a direitos, transparência de limitações, qualidade acima de volume, aprendizado contínuo, simplicidade, segurança, controle de custos e responsabilidade humana. A automação serve à decisão criativa; não a substitui.

| Problema-alvo | Resposta estratégica | Evidência a obter |
|---|---|---|
| Pesquisa, roteiro e planejamento dispersos | Fluxo integrado e histórico versionado | Comparação de tempo e retrabalho |
| Risco de conteúdo genérico ou impreciso | Perfil editorial, pesquisa rastreável, revisão independente | Avaliação humana e corpus de regressão |
| Busca e edição de mídia repetitivas | Storyboard e biblioteca de recursos reutilizáveis, futuramente motor audiovisual | Cobertura de cenas e redução de esforço |
| Custos e dependência de ferramentas | Adaptadores, limites e integração gradual | Custo por entrega e recuperação de falhas |
| Necessidade de experiência profissional | Desenvolvimento incremental com estudo, testes e portfólio | Demonstrações, commits e explicação técnica |

Diferenciais pretendidos, ainda não comprovados frente ao mercado: especialização editorial com rigor científico e filosófico; agentes com papéis delimitados; rastreabilidade da pesquisa à publicação; automação cinematográfica por programação; aprovação humana e custos visíveis; perfis editoriais configuráveis no futuro. Não se reivindica exclusividade, superioridade competitiva comprovada ou garantia de monetização.

Objetivos por horizonte: curto prazo — consolidar documentação, construir e validar MVP de pré-produção; médio prazo — integrar voz, assets, biblioteca visual, timeline e renderização após aceite; longo prazo — medir desempenho, validar mercado e decidir sobre SaaS. Horizontes dependem de gates, não de datas garantidas.

## 2. Planejamento estratégico

Quatro frentes interdependentes: (a) engenharia de software Full Stack, responsável por interface, API, dados, testes e operação; (b) engenharia de IA, responsável por especialização, contratos e avaliação; (c) engenharia audiovisual, responsável por recursos visuais, áudio, sincronização e render determinístico; (d) produto e negócio, responsável por medir valor, demanda e sustentabilidade.

O Reflexos do Sucesso será o laboratório de validação: escolher temas dos quatro pilares, comparar o processo manual com o assistido em etapas equivalentes, registrar dificuldades, medir qualidade, tempo, custo e retrabalho, incorporar feedback humano. Usar métricas reais autorizadas do canal apenas quando disponíveis; não inferir causalidade a partir de um vídeo viral. A experimentação não deve comprometer a identidade, a originalidade ou as regras de plataforma.

A prioridade é resolver um problema interno repetível antes de vender. A formação profissional é objetivo permanente: cada incremento deve ser compreendido, explicado, testado e documentado pelo desenvolvedor. IA auxilia o aprendizado, não substitui os fundamentos. A validação comercial será uma decisão independente do sucesso editorial do canal.

## 3. Estrutura multiagente

Catálogo estratégico alinhado a AGENTS.md §§2–9. O termo agente orquestrador é funcional: tecnicamente `orchestrator` é um serviço determinístico em Python, não um LLM autônomo. O storyboard permanece serviço distinto no MVP, com IA opcional via adaptador. Não são nove agentes obrigatórios na primeira versão.

| Componente / ID | Fase | Propósito e contribuição | Entrega principal |
|---|---|---|---|
| Orquestrador / orchestrator | MVP | Coordenar dependências, orçamento, validação, estados e gates; impedir execução indevida | Tarefas, eventos, estados |
| Pesquisador / researcher | MVP | Delimitar conceitos, acessar fontes e registrar evidências/lacunas | Research |
| Roteirista / scriptwriter | MVP | Traduzir evidências em narrativa natural e educacional sem inventar fatos | Script |
| Revisor / reviewer | MVP | Avaliar precisão, clareza, estilo e correções; parecer não equivale a aprovação | Review |
| Serviço de storyboard / storyboard | MVP | Traduzir roteiro aprovado em planejamento visual e sonoro, sem baixar ou gerar mídia | Storyboard |
| Diretor visual / visual_director | Futuro | Planejar e selecionar recursos, manter coerência estética e proveniência | VisualPlan |
| Narrador / narrator | Futuro | Preparar pronúncia e solicitar voz autorizada, medir áudio real | Narration |
| Editor / editor | Futuro | Planejar composição e sincronização; motor separado renderiza | Timeline, RenderManifest |
| Designer / designer | Futuro | Desenvolver capas, títulos e identidade gráfica coerentes | DesignPackage |
| Analista / analyst | Futuro | Interpretar métricas e propor experimentos, sem alteração autônoma do perfil | AnalyticsReport |

O diretor humano define briefing, autoriza gastos, resolve bloqueios e aprova artefatos. Nenhum agente concede permissões, altera orçamento, publica ou aprova em nome do humano. Agentes não se comunicam por conversas ilimitadas; serviços orquestram dependências de artefatos tipados e versionados. Ferramentas, prompts, schemas e permissões detalhadas pertencem a AGENTS.md e ARCHITECTURE.md.

## 4. Estratégia de desenvolvimento

### 4.1 Escopo e fronteiras

MVP candidato: aplicação local de pré-produção. Recebe briefing e perfil editorial, registra projeto/run, pesquisa fontes acessadas, cria roteiro segmentado, revisa, solicita aprovação H1, planeja storyboard, solicita H2 e exporta Markdown/JSON com histórico e dependências. Inclui controles de segurança, custos, recuperação e testes. Não gera áudio, imagens, animações ou vídeo automaticamente; não publica; não exige multiusuário, cobrança, microsserviços, Redis ou infraestrutura pesada.

Futuro: voz, recursos licenciados, animações, biblioteca visual, design, timeline, legendas, efeitos, prévia, renderização, pacote de publicação manual, análise de métricas e eventual SaaS. Introduzir um incremento por vez, condicionado ao benefício e ao aceite anterior. O fluxo audiovisual candidato é separado do run de pré-produção concluído; alterações semânticas exigem novo ciclo de aprovação.

### 4.2 Sequência de implementação

A ordem de desenvolver contratos, persistência e mocks antes das integrações pagas é exigência explícita desta solicitação. O detalhamento abaixo remete ao ROADMAP.md F0–F10 e não cria calendário paralelo.

```mermaid
flowchart TD
 A[Governança e escopo] --> B[Fundação Full Stack e contratos]
 B --> C[Persistência e orquestração com mocks]
 C --> D[Integração real autorizada]
 D --> E[Storyboard e exportação]
 E --> F{MVP validado e aceito?}
 F -->|Não| C
 F -->|Sim| G[Voz e recursos visuais]
 G --> H[Timeline e renderização]
 H --> I[Métricas e operação]
 I --> J{Demanda e sustentabilidade comprovadas?}
 J -->|Não| K[Manter ferramenta interna ou iterar]
 J -->|Sim| L[SaaS condicionado à segurança e aprovação]
```

Diagrama estratégico, não máquina de estados nem autorização de retorno automático. Escrito nesta revisão; não validado em parser Mermaid. Gate de governança não impede exercícios locais descartáveis sem custos, mas bloqueia baseline oficial até resolução das pendências críticas.

### 4.3 Gates e princípios operacionais

Fluxo candidato de referência: briefing → Research → Script → Review pass → H1 humano → Storyboard → H2 humano → pacote validado. Aprovações vinculadas às versões exatas e dependências vigentes; nova versão invalida derivados quando aplicável. Correção editorial e falha técnica são distintas; tentativas limitadas, sem loops infinitos. A revisão WORKFLOW_REVISADO v0.2.0 foi consolidada no repositório como `docs/technical/WORKFLOW.md` v0.2.1, ainda candidata e não aprovada como baseline operacional. Ela propõe duas novas tentativas técnicas, duas rodadas editoriais cumulativas, reconciliação de cobrança incerta e retomada autorizada; valores e contratos ainda dependem de ratificação. O original v0.1.0 foi preservado em `docs/audits/WORKFLOW_v0.1.0_ARCHIVE.md`.

Antes de chamada paga, autorizar orçamento por execução e mês, limitar tokens/tempo/concorrência e reservar custo máximo plausível. Contabilizar gastos confirmados, reservas e incertezas sem dupla contagem; impedir novas chamadas que excedam limite. Cancelamento não garante reversão de cobrança externa. Repetir exportação não deve disparar IA. Segurança por privilégio mínimo, segredos fora do Git, fontes externas tratadas como dados, controle de acesso, backup e restauração. Detalhes pertencem a ARCHITECTURE e WORKFLOW.

### 4.4 Biblioteca audiovisual reutilizável (diretriz de evolução)

Proposta futura, não requisito do MVP: organizar componentes como animações conceituais, movimentos de câmera, composições, transições, efeitos, trilhas autorizadas, legendas, personagem e templates de capa. Cada recurso terá ID/versão, finalidade editorial, origem/licença, formatos compatíveis, parâmetros editáveis, custo de processamento e exemplo de uso (metadados propostos, schema a definir). Priorizar recursos próprios, parametrização e reprodução determinística; não reutilizar mídia sem direito comprovado. Iniciar por poucos componentes úteis a vídeos reais e expandir após medir economia de tempo. Evitar motor genérico de edição antes de validar casos de uso; não pressupor integração direta com CapCut.

## 5. Identidade editorial e audiovisual

Referência especializada: EDITORIAL_SKILL.md v1.0.0, ainda proposta para aprovação. Padrões explícitos da marca: filosofia/estoicismo; psicologia/comportamento humano; neurociência/consciência; Maquiavel/inteligência estratégica. Um conceito central por vídeo, fundamentação adequada ao domínio, distinção entre fato, hipótese, interpretação e exemplo, nenhuma citação inventada. Priorizar fontes primárias e literatura científica pertinente, verificar atribuições e não transformar correlação em causalidade.

Narrativa: gancho curioso e honesto, identificação cotidiana, revelação e explicação do conceito, aplicação, reflexão e CTA contextualizada; ordem flexível. Português brasileiro natural, sem clichês motivacionais, promessas milagrosas ou diagnósticos indevidos. Duração curta historicamente preferida em torno de 60–65 s, configurável; tempo real depende da narração. Formato e duração por briefing, não imposição universal.

Estética cinematográfica escura, preto/dourado, luz dramática, personagem da marca quando pertinente, diamante minimalista, voz masculina grave, trilha dark cinematic emocional, legendas legíveis e movimentos motivados pela fala. Capas com expressão temática e título curto fiel ao conteúdo; preferência histórica vertical 3:4, a confirmar recorte de destino. Paleta hexadecimal, presets, tipografia licenciada, masters e voz específica ainda precisam validação. Não confundir preferência com especificação técnica aprovada.

Originalidade significa autoria e transformação substantiva, não simplesmente adicionar efeitos. Cada asset efetivamente utilizado exige proveniência e autorização de uso aplicável. Pinterest é referência estética, não licença; catálogos e IA exigem verificação de termos. Não prometer elegibilidade de monetização, viralização ou qualidade garantida por nota. Bloquear conteúdo com erro central, citação inventada, promessa enganosa ou, quando houver mídia, direito não comprovado. Aprovação humana é obrigatória nos pontos críticos.

## 6. Estratégia tecnológica

Nenhuma ratificação formal dos ADRs tecnológicos foi encontrada. A tabela distingue candidatas essenciais do desenho atual e opções futuras; a seleção final depende de compatibilidade, orçamento e aprovação.

| Camada | MVP candidato | Futuro / alternativa condicionada | Validação necessária |
|---|---|---|---|
| Interface | HTML/CSS/JavaScript, Fetch | React/TypeScript | Ergonomia e necessidade real |
| Backend | Python 3.12, FastAPI, Pydantic, REST | Separação de serviços apenas por métricas | Versões e testes HTTP |
| IA | Adaptador OpenAI Agents SDK; mocks primeiro | Outro provedor/modelo atrás do mesmo contrato; chamada estruturada direta como alternativa proposta | SDK, qualidade, latência, preços, limites |
| Pesquisa | Adaptador de leitura e recuperação real | Fontes humanas verificadas como alternativa controlada | Acesso, confiabilidade e permissões |
| Dados | SQLite, SQLAlchemy, Alembic | PostgreSQL | Migrações, transações, concorrência, backup |
| Execução | Worker local, fila persistida | Redis/fila dedicada se necessário | Lease, idempotência, recuperação |
| Arquivos | Diretório privado | Object storage compatível com S3 | Integridade, acesso, restauração |
| Engenharia | Git/GitHub, pytest | CI/CD, observabilidade e carga | Reprodutibilidade e evidências |
| Voz | Fora do MVP | ElevenLabs ou TTS autorizado alternativo | Pronúncia, licença, duração e créditos |
| Assets | Descrições e links no storyboard | Pexels, geradores e acervo próprio | Termos, origem, custos |
| Render | Fora do MVP | FFmpeg/MoviePy; Manim, Three.js, Remotion conforme caso | Compatibilidade, desempenho e licenças |
| Implantação | Local, acesso restrito | Hospedagem remota, autenticação e isolamento | Segurança, custo, privacidade |

O ambiente de desenvolvimento informado anteriormente é um Acer Aspire E1-571 com 8 GB de RAM e SSD de 240 GB; configuração não aferida nesta sessão. Priorizar edição textual, um worker e testes leves. Medir memória, CPU, disco e duração antes de selecionar motor audiovisual; usar prévias leves, cache e render remoto apenas se justificável e autorizado. Não pressupor GPU adequada nem desempenho medido.

Custos incluem tokens, pesquisa, créditos de voz/imagem, render, armazenamento, transferência, infraestrutura, tempo humano e suporte. Não fixar preços ou orçamento sem cotação/medição e aprovação. Registrar moeda, data e tabela de preços; separar estimado, confirmado e incerto. Limites por run e mês antes de chamadas externas pagas. Proteger segredos, usar adaptadores substituíveis e evitar dependência de um fornecedor sem plano de saída. Nenhuma API foi chamada ou compatibilidade de biblioteca testada neste trabalho.

## 7. Estratégia profissional e comercial

| Competência | Evidência esperada no portfólio |
|---|---|
| Full Stack | CRUD, interface, API REST documentada e banco persistente |
| Engenharia de software | Arquitetura modular, ADRs, testes, tratamento de falhas e versionamento |
| Engenharia de IA | Contratos estruturados, adapters, avaliações, prompts versionados, rastreabilidade |
| Automação | Fluxo com estados, aprovações e retomada demonstráveis |
| Audiovisual programático | Timeline, biblioteca parametrizada e render reproduzível (futuro) |
| Produto | Estudo de caso, métricas, pesquisa de usuários e unit economics |

Cadência proposta no ROADMAP: 8–10 h/semana, 30% estudo, 50% implementação, 20% testes/documentação; uma demonstração semanal. Estimativa MVP de 12–16 semanas depende de F0, aprendizado e disponibilidade; não é compromisso. Produzir README, demos e relatórios sem segredos ou dados de terceiros. O desenvolvedor deve explicar, modificar e testar o código de forma independente.

Caminhos comerciais candidatos: (1) ferramenta interna para reduzir custo e esforço do canal; (2) serviço de pré-produção/automação sob demanda para criadores, com escopo e direitos acordados; (3) licenciamento de templates próprios; (4) SaaS por assinatura ou créditos/uso, com limites transparentes. Não definir preços nem prometer receita sem pesquisa. Receitas do canal e do Studio são distintas; ganhos de audiência não comprovam demanda por software.

Validação: entrevistar criadores sobre problemas e fluxo atual, demonstrar protótipo, observar uso, testar disposição a pagar, estimar custo variável por cliente e suporte, avaliar retenção e riscos. Propostas de amostra e critérios comerciais devem ser aprovadas em F9. Go/no-go humano baseado em evidência de necessidade, margem potencial positiva, capacidade operacional e requisitos legais. Antes de uso externo, autenticação, autorização por organização, isolamento, quotas, backups, privacidade, cobrança segura e suporte. Não implementar multi-tenancy antecipadamente.

## 8. Indicadores de sucesso

Todos os valores abaixo são metas propostas ou indicadores a medir; nenhum resultado quantitativo de execução foi comprovado nesta revisão. Definir período, amostra, versão e denominador; quando denominador zero ou dado ausente, registrar N/A, não 100%. Métricas de pré-produção não se confundem com vídeo final.

| KPI | Definição / unidade | Meta proposta ou direção | Evidência e fase |
|---|---|---|---|
| Tempo por produção | Mediana de minutos ativos humanos e tempo total por pacote aprovado; futuro: por vídeo final | Redução versus baseline equivalente; percentual após piloto | Cronometragem manual e eventos, F5/F7 |
| Custo por produção | Gastos confirmados + indicação separada dos incertos; total dividido por entregas aprovadas, incluindo falhas no numerador | Dentro do limite autorizado; alvo unitário após piloto | Ledger e reconciliação, F3–F5 |
| Qualidade editorial | Pontos obtidos / pontos aplicáveis da rubrica | ≥80% candidato, zero falhas impeditivas | Revisão humana versionada, F5 |
| Fundamentação | Claims centrais sustentados / claims centrais avaliados | 100% na amostra; zero citações inventadas | Research, Script e revisão humana |
| Qualidade audiovisual | Vídeos que passam critérios técnicos e humanos / vídeos avaliados | 100% dos vídeos liberados; alvo de primeira passagem após piloto | Checklist de voz, sincronização, reprodução e design, F7 |
| Originalidade e direitos | Assets efetivamente usados com proveniência e autorização / assets usados; revisão de autoria | 100% dos assets liberados com evidência; zero violações confirmadas | Manifesto de mídia e revisão, F6–F7 |
| Retenção | Tempo médio assistido / duração, e conclusão quando disponível | Baseline por formato/tema, melhoria a testar | Métricas autorizadas, janela fixa, F8 |
| Engajamento | Interações definidas (curtidas, comentários, compartilhamentos) / visualizações elegíveis à análise | Comparar por plataforma/formato, sem meta universal inicial | Dados oficiais disponíveis, F8 |
| Confiabilidade | Runs concluídos / runs iniciados elegíveis; falhas por tipo e sucesso técnico na primeira tentativa | 100% dos testes obrigatórios aprovados; alvo operacional após piloto | Logs, suíte e piloto |
| Validade estrutural | Artefatos entregues válidos / artefatos entregues | 100% | Validadores e testes |
| Aprovação humana | Exportações com H1/H2 válidos / exportações | 100%; não reduzir gates para melhorar velocidade | Aprovações persistidas |
| Intervenção extraordinária | Runs com intervenção fora dos gates / runs iniciados; minutos humanos e rodadas | Reduzir retrabalho após baseline, manter supervisão obrigatória | Histórico e cronômetro |
| Aprendizado | Demonstrações aceitas por semana; competências explicadas e testadas | 1 demonstração/semana (proposta) | Commits, diário e revisão |
| Viabilidade comercial | Conversão de pilotos em clientes pagantes, retenção, receita líquida menos custos variáveis por cliente | Demanda verificável e contribuição positiva; limiares a aprovar | F9–F10, entrevistas, uso e pagamentos reais |

Piloto candidato do ROADMAP: oito briefings, dois por pilar. Comparar manual/assistido em tarefas equivalentes, com mesmas condições e critérios; registrar versões, falhas e tempo humano inclusive revisões. Não extrapolar pequena amostra a todo o mercado. Baseline ausente até medição. Aprovação do MVP exige suite obrigatória aprovada, integridade de artefatos, cadeia de aprovações, orçamento controlado, recuperação demonstrada e aceite humano; ver ROADMAP §7 e WF-01–25/ED-01–12 aplicáveis. Esses cenários são planejados, não executados.

## 9. Governança documental

O MASTER_PLAN orienta estratégia e prioridades; não substitui contratos, schemas, código, políticas operacionais ou identidade específica. A versão v0.1 foi adotada como referência estratégica principal em 15/12/2026, conforme DP-17. Essa adoção define a hierarquia documental, mas não ratifica automaticamente propostas técnicas, ADRs, metas, cronograma, contratos ou decisões futuras. Conflitos nos domínios especializados devem ser registrados e resolvidos formalmente, sem alterar silenciosamente o escopo estratégico.

| Documento | Fonte de verdade por domínio | Quando atualizar |
|---|---|---|
| MASTER_PLAN.md | Missão, objetivos, prioridades, governança, estratégia comercial | Mudança estratégica aprovada |
| PROJECT.md | Requisitos, escopo e critérios de produto | Mudança de requisito/escopo aprovada |
| ARCHITECTURE.md | Estrutura, stack, dados, APIs e ADRs | Mudança arquitetural/contrato aprovada |
| AGENTS.md | Papéis, ferramentas, permissões, entradas/saídas e instruções | Mudança de papel, modelo de contrato ou avaliação |
| WORKFLOW.md | Sequência, estados, gates, falhas e exportação | Mudança operacional aprovada |
| EDITORIAL_SKILL.md | Perfil editorial, visual, narrativo e direitos | Mudança editorial aprovada |
| ROADMAP.md | Ordem, backlog, gates de entrega, estudo e prazos | Replanejamento conforme evidências |

WORKFLOW.md v0.2.1 é a revisão candidata consolidada a partir de WORKFLOW_REVISADO.md v0.2.0; não é fonte operacional canônica até ratificação humana. WORKFLOW v0.1.0 foi preservado em `docs/audits/WORKFLOW_v0.1.0_ARCHIVE.md`. RELATORIO_AUDITORIA_WORKFLOW.md registra achados e propostas; preservá-lo como histórico. EDITORIAL_GUIDELINES.md foi nome planejado anterior; propor referência única EDITORIAL_SKILL.md após ratificação. Evitar copiar prompts, schemas e diagramas completos entre documentos; apontar para a seção responsável.

Processo proposto: registrar issue com motivo, origem, documentos afetados, risco, proposta, responsável e critérios; confrontar versões vigentes; resolver conflito com responsável humano e revisão técnica; registrar ADR para decisão arquitetural; atualizar documentos afetados na mesma revisão de Git; preservar anteriores no histórico; executar verificações aplicáveis e registrar evidência. Sem aprovação, alteração continua proposta. Em conflito não resolvido, bloquear baseline e etapa afetada; não escolher documento só por data ou número de versão. Segurança e direitos não podem ser contornados por meta de prazo.

Versionamento proposto: documentos com versão, status, data, responsável, referências, registro de mudanças e commit; versão maior para ruptura aprovada, menor para mudança compatível, patch para correção editorial. MASTER_PLAN inicia v0.1 conforme solicitação; demais versões são preservadas como encontradas. Cada run fixa versão do briefing/perfil/schema/configuração; mudanças não alteram histórico. Registro de decisão deve conter ID, evidência de aprovação, data, alternativas, motivação, impacto, owner e estado de implementação/validação. Status de aprovação e status de execução são dimensões distintas.

## 10. Riscos e limitações

| Risco | Impacto potencial | Mitigação / condição de avanço | Responsável proposto |
|---|---|---|---|
| Documentos estratégicos ausentes | Alto: escopo não reconciliado | Recuperar PROJECT e planejamento anterior, auditar antes da baseline | Diretor |
| Escopo excessivo e dívida técnica | Alto | MVP textual, módulos simples, mocks antes de APIs; adiar recursos sem valor medido | Desenvolvimento |
| Alucinação, erro conceitual, prompt injection | Alto | Fontes acessadas, validação, privilégio mínimo, corpus adversarial, H1 | Desenvolvimento/editorial |
| Falha de API, cobrança duplicada | Alto | Limites, idempotência quando suportada, reservas duráveis, reconciliação e retry limitado | Desenvolvimento/diretor |
| Perda de dados ou aprovação obsoleta | Alto | Transações, dependências imutáveis, manifesto, backup/restore e testes | Desenvolvimento |
| Hardware limitado | Médio/alto | Profiling, processamento leve, render opcional remoto autorizado | Desenvolvimento |
| Perda de identidade / conteúdo repetitivo | Alto | Perfil versionado, revisão independente, avaliação humana e exemplos reais | Diretor editorial |
| Direitos autorais, voz e imagem | Alto | Proveniência, licença aplicável, consentimento de voz, revisão antes de uso | Diretor |
| Privacidade, exposição de segredos e multiusuário | Alto | Dados mínimos, segredos fora de logs/Git, isolamento, autenticação e revisão jurídica antes de SaaS | Desenvolvimento/diretor |
| Regras de plataforma e desmonetização | Alto | Verificar regras oficiais no momento de publicar; originalidade e revisão; sem garantias | Diretor |
| Dependência de fornecedor | Médio/alto | Adaptadores, alternativas testadas, formatos portáveis | Desenvolvimento |
| Falta de demanda, margem ou capacidade de suporte | Alto | Pilotos comerciais, unit economics, go/no-go; manter uso interno se necessário | Diretor |
| Aprendizado superficial | Médio | Explicar código, escrever testes, commits pequenos, demonstrações | Desenvolvedor |

Classificações são estimativas qualitativas de impacto, não incidentes observados. Probabilidade, responsáveis nominais, prazos e planos de contingência específicos devem ser definidos conforme implementação. Regras jurídicas e de plataforma não foram verificadas nesta revisão; não constitui parecer jurídico.

## 11. Registro de decisões

Classificações: A = aprovada explicitamente como diretriz pelo usuário; P = proposta sem ratificação; H = pendente de aprovação humana; T = pendente de validação técnica/documental; I = dependente de implementação. Uma decisão pode ter mais de uma dimensão (ex.: proposta que requer teste). Nenhuma classificação A abaixo significa código executado ou ADR técnico aprovado.

| ID | Decisão | Classe | Evidência / ação |
|---|---|---|---|
| MP01 | Modularidade, escalabilidade, manutenção e simplicidade | A | Diretrizes permanentes e solicitação §§2,4 |
| MP02 | MVP incremental, contratos/persistência/mocks antes de integrações pagas | A | Solicitação §4; detalhamento técnico permanece P |
| MP03 | Canal como laboratório, formação Full Stack e potencial SaaS condicionado | A | Solicitação §§2,7 |
| MP04 | Quatro pilares, narrativa natural, rigor, originalidade e direitos | A | Solicitação §5 e diretrizes editoriais explícitas |
| MP05 | Aprovação humana crítica, custos, segurança e qualidade | A | Solicitação §4; gates específicos P/H |
| MP06 | MASTER_PLAN v0.1 como referência estratégica principal | A | DP-17 aprovada em 15/12/2026; propostas técnicas e metas internas continuam sujeitas a ratificação |
| MP07 | Monólito modular, SQLite, worker, contratos JSON, stack candidata | P/H/T | ADR-001–003; A01/A04 |
| MP08 | Três agentes, orquestrador determinístico, storyboard serviço e fronteira MVP | P/H | ARCH §6; AGENTS §2; A01 |
| MP09 | H1/H2, invalidação, manifesto e estado completed | P/H/I | ADR-004, A01/A04; WF revisado |
| MP10 | Limites de duas tentativas e duas rodadas, backoff e retomada | P/H/I | A02; WF revisado §9 |
| MP11 | Orçamento por run/mês, moeda, fornecedores e aumento auditável | H/T/I | A03, ADR-005; definir valores antes de chamadas pagas |
| MP12 | Schemas, persistência, reservas, lease, idempotência, API e recuperação | P/H/I | A04; I04/I07/I09/I16 |
| MP13 | Rubrica ≥80%, duração calibrada, piloto de oito briefings | P/H/T | A05, E03/E05, ROADMAP §§7–9 |
| MP14 | Ordem detalhada F0–F10, cronograma e cadência de estudo | P/H | A06, ROADMAP §§4–5 |
| MP15 | Biblioteca visual, motores e runs audiovisuais separados | P/H/T/I | AGENTS §9, WF revisado §13; biblioteca detalhada proposta aqui |
| MP16 | Perfil visual exato, voz, fontes licenciadas e presets | P/H/T | E02/E04/E06 |
| MP17 | Nome canônico EDITORIAL_SKILL e promoção do workflow revisado | P/H | E08 e auditoria anterior |
| MP18 | Estratégia comercial, modelos de receita e implantação SaaS | P/H/T/I | F9–F10, ADR-006; validar demanda e segurança |
| MP19 | Compatibilidade integral PROJECT e planejamento original | T/H | Referências indisponíveis; E09/D10 |
| MP20 | Testes, pilotos, medições, render, APIs e produto funcional | I | Sem evidência de execução nesta revisão |

### Aprovações humanas necessárias

| Aprovação | Decisão a ratificar | Condição |
|---|---|---|
| A01 | Escopo, arquitetura e ADR-001–004 | Recuperar referências e reconciliar escopo |
| A02 | Política de falhas, retry, backoff e retomada | Aceitar limites e risco financeiro residual |
| A03 | Orçamento, moeda, provedores e autorização de despesas | Antes de qualquer chamada paga |
| A04 | Contratos, dados, API, reservas e versionamento | Revisão técnica e schemas acordados |
| A05 | Qualidade, duração, rubrica e corpus/piloto | Calibrar com amostras humanas |
| A06 | Roadmap, ordem detalhada e evolução audiovisual | Ratificar fases e dependências |
| MP-A07 (proposta) | Ratificação do WORKFLOW.md v0.2.1 como workflow operacional canônico e definição de nomenclatura | Revisão cruzada, decisão humana e sincronização dos contratos |
| MP-A08 (proposta) | Identidade visual final e biblioteca reutilizável | Masters, direitos e testes de mídia |
| MP-A09 (proposta) | Oferta comercial e go/no-go SaaS | Evidência de mercado, custos, segurança e direitos |
| MP-A10 | Adoção do MASTER_PLAN v0.1 como referência estratégica principal | Aprovada em 15/12/2026 por DP-17; não equivale à aprovação automática das propostas técnicas internas |

## 12. Fontes e relatório de inconsistências

### 12.1 Inventário de referências

Fontes locais identificadas e examinadas nesta revisão (ver também o relatório de auditoria preexistente para rastreabilidade):

| Fonte | Versão / status registrado | Uso |
|---|---|---|
| ARCHITECTURE.md | 0.1.0, proposta | Escopo, módulos, stack, dados, API, ADRs (§§1–15) |
| AGENTS.md | 0.1.0, proposta | Catálogo, contratos, ferramentas e ordem (§§1–16) |
| WORKFLOW.md | 0.1.0, proposta | Fluxo original, gates e estados (§§1–16) |
| WORKFLOW.md | 0.2.1, revisão candidata não aprovada; derivada de WORKFLOW_REVISADO.md v0.2.0 | Guardas, falhas, custos, dependências e critérios (§§1–16) |
| docs/audits/WORKFLOW_v0.1.0_ARCHIVE.md | 0.1.0, arquivo histórico preservado | Fluxo original, antes da revisão (§§1–16) |
| RELATORIO_AUDITORIA_WORKFLOW.md | Sem versão própria declarada; audita 0.1.0 e propõe 0.2.0 | I01–I16 e A01–A06 |
| EDITORIAL_SKILL.md | 1.0.0, proposta | Identidade, perfil, direitos, E01–E09 (§§1–16) |
| ROADMAP.md | 0.1.0, proposta | F0–F10, R00–R14, indicadores, piloto (§§1–12) |
| Solicitação atual e diretrizes permanentes do projeto | Sem versão de arquivo | Estratégia explicitamente requerida; conversa central disponível no contexto atual |

Disponível: PROJECT.md v0.2.1 integral no repositório. Não recuperado: arquivo/conversa anterior integral do planejamento estratégico central. A DP-17 adota MASTER_PLAN v0.1 como referência estratégica substituta sem alegar reconstrução ou equivalência. Não se pode afirmar compatibilidade histórica integral nem inventar requisitos ausentes. Também não foram disponibilizados masters de identidade visual, código-fonte, logs, faturas, resultados de testes ou aprovações formais de ADR. A auditoria geral continua necessária. A busca de fontes anterior consta do relatório; esta revisão usa os arquivos locais e a conversa visível, não afirma acesso a toda fonte privada possível.

### 12.2 Inconsistências e lacunas

I01–I16 são achados documentais da auditoria anterior, não falhas observadas em software. Foram cotejados com a revisão candidata e não considerados encerrados. Esta tabela preserva os IDs e indica tratamento e pendência.

| ID | Gravidade potencial | Evidência / achado | Tratamento e status |
|---|---|---|---|
| I01 | Alta | WF §§3,9: retorno factual pode contornar contador | WF revisado unifica guarda; ratificar e testar |
| I02 | Alta | WF §§3,7: retorno manual ao storyboard sem H1 explícito | Exigir H1 vigente; proposta revisada |
| I03 | Alta | WF §5: sequência sugere tarefa antes de gate | Ramificação e transação propostas; testar |
| I04 | Alta | ARCH §8, WF §§8–10: reservas/tentativas insuficientes | ADR/migração e persistência durável; pendente |
| I05 | Alta | ARCH §7, WF §§9–10: timeout pode duplicar cobrança | Reconciliação, incerteza e autorização; pendente |
| I06 | Média | WF §§2,8–10: alteração de orçamento ambígua | Revisão auditável ou novo run; A03/A04 |
| I07 | Alta | ARCH §8, WF §§6,12: banco e arquivos sem transação conjunta | Manifesto/checksum/recuperação; A04 e testes |
| I08 | Média | WF §§6,9: retomada após limite | Nova geração autorizada, histórico intacto; A02 |
| I09 | Alta | WF §7, ARCH §8: aprovação e dependências | Vincular Review e versão vigente; A04 |
| I10 | Alta | WF §13: junções futuras ambíguas | AND explícito e run separado; A06 |
| I11 | Média | ARCH §14, AGENTS §16, WF §15: ordens diferentes | ROADMAP F2 antes de F3; diretriz explícita atual; atualizar documentos após ratificação |
| I12 | Média | ARCH §6.2 omite language exigido por AGENTS §6 | Corrigir exemplo e testes de contrato; A04 |
| I13 | Média | AGENTS §6/14 e WF §11: duração e ajuste humano | Novo briefing/run quando alvo mudar; não dispensar pass; A05 |
| I14 | Baixa | ARCH §7, AGENTS §10, WF §3: duplicação de diagramas | Referenciar workflow canônico após ratificação |
| I15 | Média | WF §6: bloqueio antes de worker ausente | Revisão inclui queued → needs_manual_review; testar |
| I16 | Média | ARCH §9, WF §§5,8,9: API e payloads incompletos | Ratificar OpenAPI, separar consulta/listagem; A04 |

Achados adicionais de consolidação (novos IDs MP-I, não substituir registro anterior):

| ID | Natureza / evidência | Proposta de resolução |
|---|---|---|
| MP-I01 | Lacuna de fonte: planejamento central histórico não recuperado; PROJECT.md v0.2.1 está disponível | DP-17 resolve a hierarquia ao adotar MASTER_PLAN v0.1 como referência estratégica; preservar a ausência histórica e não alegar equivalência ou reconstrução |
| MP-I02 | Ambiguidade de nomenclatura: solicitação chama orquestrador de agente, AGENTS §2 define serviço | Preservar serviço determinístico; termo funcional apenas; não adicionar LLM |
| MP-I03 | Catálogo estratégico solicitado lista nove papéis, AGENTS §2 inclui storyboard separado | Preservar serviço MVP; diretor visual é futuro; não fundir sem ADR |
| MP-I04 | EDITORIAL_SKILL v1.0.0 ainda proposta; nome anterior EDITORIAL_GUIDELINES | Ratificar nome e status; versão numérica não equivale a aprovação |
| MP-I05 | WORKFLOW v0.1.0 preservado como arquivo histórico; WORKFLOW.md v0.2.1 é candidato consolidado derivado da revisão v0.2.0 | Preservar arquivo histórico; ratificar v0.2.1 antes de declará-lo workflow operacional canônico e sincronizar contratos |
| MP-I06 | Biblioteca audiovisual pedida como diretriz mas sem especificação detalhada nas fontes | Planejar módulo futuro e critérios de proveniência; não ampliar MVP |
| MP-I07 | Indicadores ROADMAP focados em pré-produção; solicitação inclui vídeo final e comercial | Separar métricas por fase e denominadores; valores adicionais são propostas |
| MP-I08 | Cronograma do ROADMAP pressupõe F0 resolvida, porém fontes ausentes | Não iniciar contagem como compromisso; reestimar depois da governança |

Não se identificou contradição estratégica material entre as diretrizes explícitas desta solicitação e o escopo técnico disponível; há ambiguidades e divergências documentais acima. Não é possível afirmar ausência de contradições com o planejamento anterior integral. A auditoria semântica não substitui parser Mermaid, teste de software ou prova de desempenho.

## 13. Próximos passos e condição de aprovação

1. DP-17 foi aprovada em 15/12/2026: adotar MASTER_PLAN v0.1 como referência estratégica principal. O planejamento central histórico não foi recuperado; registrar a lacuna sem presumir reconstrução ou equivalência.
2. Realizar auditoria documental geral confrontando requisitos, versões, ADRs, contratos, gates e perfil editorial.
3. Resolver I01–I16 e MP-I01–08 por prioridade; ratificar A01–A06 e aprovações adicionais pertinentes.
4. Registrar a decisão e a hierarquia em Git, preservar versões e atualizar referências cruzadas. A adoção estratégica está aprovada; a baseline técnica integrada só poderá ser promovida após resolver as inconsistências críticas e ratificar as decisões pertinentes.
5. Executar F1/F2 incrementalmente com mocks; não acionar APIs pagas antes de aprovação de orçamento, compatibilidade e controles. Avançar F3–F5 por gates e registrar evidências.
6. Autorizar audiovisual e eventual SaaS apenas com resultados e decisão de negócio demonstráveis.

**Parecer:** v0.1 foi adotado como referência estratégica principal em 15/12/2026 (DP-17). Essa aprovação não transforma as propostas internas em decisões técnicas ratificadas nem constitui baseline técnica integrada. O planejamento central histórico permanece não recuperado. Nenhum teste de software, API, agente, renderização ou validação Mermaid foi executado; nenhuma métrica real foi coletada. A adoção documental não comprova implementação, desempenho, receita ou lançamento.

### Histórico de versões

| Versão | Data | Alteração | Aprovação |
|---|---|---|---|
| v0.1 | 30/11/2026 | Consolidação estratégica, inventário, indicadores e registro de decisões | Adoção como referência estratégica principal aprovada em 15/12/2026 (DP-17); propostas técnicas internas permanecem pendentes |

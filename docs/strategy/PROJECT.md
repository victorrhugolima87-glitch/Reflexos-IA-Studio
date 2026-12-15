# Reflexos AI Studio — Documento fundador

**Versão:** 0.2.1 | **Data:** 15/12/2026 | **Status:** DP-17 aprovada; hierarquia estratégica definida; baseline técnica integrada ainda pendente

**Base:** PROJECT.md v0.1.0 (27/11/2026), diretrizes permanentes do projeto e contexto disponível das conversas de planejamento. Esta revisão não constitui aprovação automática das propostas nem comprovação de implementação. Consulte as seções 17–20 para a classificação de decisões e rastreabilidade.

## 1. Visão
Construir uma plataforma modular de produção audiovisual assistida por inteligência artificial, integrando desenvolvimento Full Stack, agentes especializados e edição cinematográfica. O Reflexos do Sucesso será o primeiro usuário e laboratório de validação. A longo prazo, a plataforma poderá atender outros criadores e equipes como SaaS.

## 2. Missão
Reduzir o trabalho repetitivo da produção sem comprometer originalidade, rigor editorial ou controle criativo. Despertar pela reflexão, ensinar pelo conhecimento e transformar pela consciência.

## 3. Problema e oportunidade
A produção exige pesquisa, roteirização, revisão, narração, busca de materiais, edição e publicação. A fragmentação dessas tarefas aumenta retrabalho, custos e tempo. O sistema deverá centralizar informações, preservar decisões e conectar etapas por contratos de dados, permitindo automação gradual e rastreável.

## 4. Objetivos
- Padronizar a produção e preservar a identidade editorial.
- Reduzir tempo e retrabalho por vídeo, sem sacrificar qualidade.
- Integrar agentes especializados com responsabilidades delimitadas e aprovação humana.
- Desenvolver competências em programação, APIs, dados, testes e arquitetura por meio do projeto.
- Construir um portfólio profissional e validar uma oportunidade comercial recorrente.

## 5. Usuários
Inicialmente: criador e operador do Reflexos do Sucesso. Futuramente: criadores independentes, pequenas equipes audiovisuais e agências. A expansão depende da validação de necessidades externas.

## 6. Escopo do MVP
O MVP recebe um tema ou briefing e entrega um roteiro revisado e um storyboard cinematográfico. Não pretende substituir um editor de vídeo.

### Requisitos funcionais
| ID | Requisito | Prioridade |
|---|---|---|
| RF-01 | Receber tema, pilar editorial, formato e duração desejada | Essencial |
| RF-02 | Pesquisar o conceito e registrar fontes verificáveis, distinguindo evidência de hipótese | Essencial |
| RF-03 | Gerar roteiro original com gancho natural, conceito, exemplo, aplicação, reflexão e CTA contextualizada | Essencial |
| RF-04 | Revisar fatos, coerência, naturalidade, duração estimada e conformidade editorial | Essencial |
| RF-05 | Permitir revisão, rejeição e aprovação humana antes da entrega final | Essencial |
| RF-06 | Gerar storyboard por trecho, com sugestões visuais, enquadramento, movimento, transições e termos de busca | Essencial |
| RF-07 | Registrar versões, estado da produção, fontes e decisões | Essencial |
| RF-08 | Exportar roteiro e storyboard em formato legível e reutilizável | Essencial |
| RF-09 | Registrar consumo de serviços, erros e custos quando disponíveis | Essencial |

### Fluxo de referência
Briefing → Pesquisa → Roteirização → Revisão → Aprovação humana → Storyboard → Aprovação final → Exportação.

Se uma revisão reprovar a saída, devolver à etapa responsável com motivos explícitos. Limitar tentativas automáticas para evitar ciclos e custos excessivos. A separação exata dos agentes será definida em AGENTS.md; etapas não implicam necessariamente um agente separado.

### Critérios de aceite
- Um briefing completo gera roteiro e storyboard sem exigir reconstrução manual do fluxo.
- Afirmações factuais relevantes têm fontes registradas; incertezas são sinalizadas.
- Roteiro respeita as regras editoriais e tem estimativa de duração, posteriormente conferida na narração real.
- Storyboard cobre todos os trechos do roteiro aprovado e sinaliza materiais cujas licenças ainda precisam ser verificadas.
- Aprovação, alterações e falhas ficam registradas; nenhuma publicação ocorre automaticamente.

## 7. Requisitos não funcionais
| ID | Requisito |
|---|---|
| RNF-01 | Modularidade: separar interface, regras, orquestração, persistência e integrações. |
| RNF-02 | Manutenibilidade: código versionado, documentação, contratos de dados e testes dos fluxos críticos. |
| RNF-03 | Segurança: segredos fora do código, acesso mínimo necessário, validação de entradas e proteção de dados. |
| RNF-04 | Confiabilidade: tratamento de erros, reexecução controlada e preservação de resultados aprovados. |
| RNF-05 | Custos: limites configuráveis por execução, registro de consumo e confirmação para operações onerosas. |
| RNF-06 | Desempenho: evitar dependência de processamento audiovisual pesado no computador local durante o MVP. |
| RNF-07 | Portabilidade: encapsular provedores de IA para reduzir dependência de um fornecedor. |
| RNF-08 | Rastreabilidade: identificar versão de saída, fontes, decisões humanas e etapas executadas. |
| RNF-09 | Direitos autorais: registrar origem e situação de licenciamento dos materiais; não presumir autorização de uso. |
| RNF-10 | Qualidade: testes de regressão editorial e técnica com exemplos reais do canal. |

## 8. Identidade editorial
Quatro pilares: filosofia e estoicismo; psicologia e comportamento humano; neurociência e consciência; Maquiavel e inteligência estratégica. Um conceito central por vídeo, linguagem humana, gancho curioso sem promessa enganosa e reflexão aplicável. Não inventar citações ou atribuições. Estética cinematográfica, sombria, preto e dourado e personagem recorrente quando pertinente. Vídeos curtos preferencialmente acima de 60 segundos, com duração medida após a narração. As regras detalhadas pertencem a EDITORIAL_SKILL.md.

## 9. Fora do escopo inicial
Geração automática de voz, banco de mídia integrado, renderização completa, sincronização de áudio, legendas e efeitos, publicação automática, análise de métricas via plataformas, cobrança, gestão multiempresa e aplicativo móvel. Esses itens são possibilidades futuras, não compromissos do MVP. Sugestões de cenas fazem parte do MVP; criação ou aquisição automática dos arquivos não.

## 10. Evolução do produto
1. MVP editorial: roteiro e storyboard revisados.
2. Pré-produção: integração de voz, catálogo de mídia e licenciamento.
3. Produção audiovisual: sincronização, legendas, animações por código e renderização assistida.
4. Operação: organização de projetos, métricas e melhoria editorial baseada em resultados.
5. Comercialização: contas, isolamento de dados, cobrança, suporte e validação com clientes externos.

Cada fase deve ser condicionada aos resultados da anterior. O ROADMAP.md definirá entregas e dependências.

## 11. Indicadores de sucesso
Metas preliminares, sujeitas à medição da linha de base; não representam resultados já alcançados.

| Indicador | Medição | Meta inicial proposta |
|---|---|---|
| Tempo de pré-produção | Mediana do briefing ao storyboard aprovado | Redução de 30% frente ao fluxo manual |
| Aceitação editorial | Roteiros aprovados com no máximo uma rodada de correções / total | ≥ 80% |
| Rastreabilidade factual | Roteiros com fontes para afirmações relevantes / total | 100% |
| Confiabilidade | Execuções concluídas sem falha técnica não recuperada / total | ≥ 95% |
| Controle de custo | Custo variável por pacote aprovado | Dentro de teto a definir |
| Controle humano | Entregas finais com aprovação registrada / total | 100% |

Validar inicialmente com pelo menos dez produções representativas, comparando formatos semelhantes. Retenção, visualizações e receita são indicadores secundários, influenciados por fatores externos; não há garantia de viralização ou monetização.

## 12. Potencial comercial
Proposta de valor: transformar um briefing em pré-produção audiovisual organizada, verificável e alinhada à identidade de cada criador. Diferencial a validar: união de rigor editorial, storyboard, controle humano e automação audiovisual progressiva, em vez de apenas gerar texto.

Hipóteses de receita: assinatura por volume de projetos, créditos para operações de maior custo e planos para equipes. Antes de precificar, medir custos de IA, armazenamento, renderização, infraestrutura, suporte, impostos e taxas de pagamento. Margem de contribuição por cliente = receita líquida menos custos variáveis atribuíveis.

Estratégia: validar internamente; demonstrar antes/depois; entrevistar criadores; testar pilotos com usuários externos; medir disposição a pagar e recorrência; somente então investir em infraestrutura SaaS. Não há pesquisa de mercado ou demanda comercial comprovada nesta versão.

## 13. Riscos e mitigação
| Risco | Mitigação |
|---|---|
| Alucinações e citações falsas | Pesquisa documentada, revisão e aprovação humana |
| Conteúdo genérico | Regras editoriais versionadas e exemplos de referência |
| Custo imprevisível | Orçamento por execução, limites e monitoramento |
| Complexidade prematura | Fluxo simples, módulos pequenos e expansão por evidência |
| Dependência de fornecedores | Adaptadores de integração e formatos de dados próprios |
| Direitos autorais e privacidade | Verificação de licenças, minimização de dados e controles de acesso |
| Hardware limitado | Priorizar pré-produção leve; processamento pesado somente após avaliação |
| Falta de demanda comercial | Pilotos e entrevistas antes de investimento em SaaS |

## 14. Governança documental
- `PROJECT.md`: visão, requisitos, escopo e critérios de sucesso.
- `ARCHITECTURE.md`: componentes, dados, interfaces, infraestrutura e decisões técnicas.
- `AGENTS.md`: responsabilidades, entradas, saídas, permissões e mecanismos de revisão dos agentes.
- `EDITORIAL_SKILL.md`: identidade e padrões editoriais e visuais.
- `ROADMAP.md`: fases, prioridades, marcos e critérios de avanço.

A conversa `00 — Central de planejamento` coordena decisões estratégicas no Projeto ChatGPT Reflexos AI Studio. Quando houver repositório, manter os documentos sob controle de versão e registrar mudanças relevantes. Divergências devem ser resolvidas explicitamente, não por alteração silenciosa de escopo.

## 15. Decisões pendentes
Escolha da stack, modelo de IA, orquestração, persistência, formato de exportação, orçamento por produção, política de retenção de dados e condições de comercialização. As metas numéricas desta versão são propostas, não decisões previamente aprovadas. Não é necessário contratar APIs pagas nem implementar todos os agentes antes de validar o fluxo básico.

## 16. Histórico
- 0.1.0 — definição inicial com base nas diretrizes do projeto e nas decisões recuperadas da central de planejamento; aguardando aprovação.

- 0.2.0 — 30/11/2026: consolidação integral dos requisitos RF-01 a RF-09 e RNF-01 a RNF-10, com classificação de decisões, dependências documentais e condições de implementação. Nenhum requisito removido; nenhuma integração ou funcionalidade declarada implementada.

## 17. Registro de decisões aprovadas e diretrizes vigentes

A classificação abaixo considera aprovadas somente as diretrizes expressamente estabelecidas pelo responsável no contexto disponível. A aprovação formal da totalidade do PROJECT.md v0.1.0 não está demonstrada. Portanto, o escopo detalhado e os requisitos das seções 6 e 7 são preservados como baseline proposta, sem rebaixar as diretrizes expressas pelo responsável.

| ID | Decisão / diretriz vigente | Fundamentação | Impacto |
|---|---|---|---|
| DA-01 | Integrar programação, inteligência artificial e edição cinematográfica em um sistema multiagente | Objetivo principal do projeto | Orienta visão e evolução |
| DA-02 | Automatizar progressivamente a produção do Reflexos do Sucesso | Objetivo principal do projeto | Prioriza problemas reais do canal |
| DA-03 | Arquitetura modular, escalável e de fácil manutenção | Diretriz permanente | Limita acoplamento e complexidade |
| DA-04 | Começar por um MVP e evoluir progressivamente | Diretriz permanente | Impede expansão prematura |
| DA-05 | Preservar identidade editorial e visual do canal | Diretriz permanente e skill editorial estabelecida | Condiciona roteiros e storyboard |
| DA-06 | Manter aprovação humana nas etapas críticas | Diretriz permanente | Impede autonomia irrestrita |
| DA-07 | Ensinar fundamentos de programação em cada implementação | Diretriz permanente | Vincula produto e formação Full Stack |
| DA-08 | Controlar custos, qualidade, segurança e desempenho | Diretriz permanente | Exige limites e avaliação operacional |
| DA-09 | Documentar decisões e manter coerência entre documentos, agentes e funcionalidades | Diretriz permanente | Exige rastreabilidade e gestão de mudanças |
| DA-10 | Considerar comercialização futura como SaaS | Diretriz permanente | Orienta extensibilidade sem exigir SaaS no MVP |
| DA-11 | Evitar complexidade desnecessária | Diretriz permanente | Favorece implementação incremental |
| DA-12 | Conteúdo educacional organizado nos quatro pilares, com conceito específico, gancho natural, explicação correta, exemplo, aplicação, reflexão e CTA coerente | Skill editorial estabelecida em 19/11/2026 | Orienta pesquisa, roteirização e revisão |

A aprovação de uma diretriz não implica aprovação de uma tecnologia, orçamento, métrica ou desenho técnico específico que a operacionalize.

## 18. Registro de propostas pendentes

As propostas abaixo permanecem abertas até confirmação explícita. Os requisitos originais não devem ser descartados ou ampliados silenciosamente durante a implementação.

| ID | Proposta ou decisão pendente | Referência / condição para aprovação |
|---|---|---|
| DP-01 | Delimitar MVP ao briefing, pesquisa, roteiro revisado e storyboard aprovado, com exportação; manter edição e publicação fora do MVP | Seções 6 e 9; confirmar baseline funcional |
| DP-02 | Adotar RF-01 a RF-09 e seus critérios de aceite | Seção 6; validar com exemplos reais |
| DP-03 | Adotar RNF-01 a RNF-10 como requisitos não funcionais | Seção 7; detalhar critérios verificáveis na arquitetura |
| DP-04 | Fluxo sequencial com retorno em caso de reprovação e duas aprovações humanas | Seção 6; confirmar transições no WORKFLOW.md |
| DP-05 | Metas de redução de tempo de 30%, aceitação editorial de 80%, rastreabilidade factual de 100%, confiabilidade de 95% e aprovação final registrada de 100% | Seção 11; estabelecer linha de base e definições de medição |
| DP-06 | Piloto com pelo menos dez produções representativas | Seção 11; confirmar amostra e formatos |
| DP-07 | Teto de custo por execução e por pacote aprovado, política de autorização de despesas | Seções 7, 11 e 15; definir orçamento antes de chamadas pagas |
| DP-08 | Stack, linguagem, frameworks, modelos de IA, provedores, banco de dados e infraestrutura | ARCHITECTURE.md; comparar alternativas e restrições |
| DP-09 | Separação exata de agentes, contratos, permissões e orquestração | AGENTS.md e WORKFLOW.md; evitar um agente por etapa sem justificativa |
| DP-10 | Limites de tentativas, intervalos de reexecução, eventos, estados e campos complementares | WORKFLOW.md; definir comportamento em falhas |
| DP-11 | Formato e estrutura do pacote de exportação | RF-08; validar uso na edição manual |
| DP-12 | Política de retenção de dados, acesso, licenciamento e descarte | RNF-03 e RNF-09; documentar antes de ampliar integrações |
| DP-13 | Implementar contratos, persistência e agentes simulados antes de integrações pagas | Contexto disponível do roadmap e auditoria I11; conferir documento integral antes de ratificar |
| DP-14 | Cronograma, horas, marcos e metas complementares | ROADMAP.md; aprovar capacidade e dependências |
| DP-15 | Ordem detalhada das fases futuras, incluindo voz, mídia, renderização, métricas e SaaS | Seções 9 e 10; condicionar a resultados de cada fase |
| DP-16 | Segmentos externos, assinaturas, créditos, planos de equipe, preços e condições de comercialização | Seção 12; validar demanda, custos e disposição a pagar |
| DP-17 | Hierarquia e conciliação formal entre MASTER_PLAN.md e documentos técnicos | **Aprovada em 15/12/2026:** MASTER_PLAN.md v0.1 adotado como referência estratégica principal; planejamento central histórico não recuperado; lacuna registrada em DECISION_LOG.md |

## 19. Integração documental e rastreabilidade

A organização abaixo complementa, sem substituir, a governança da seção 14. A hierarquia formal foi definida pela DP-17, aprovada em 15/12/2026: MASTER_PLAN.md v0.1 é a referência estratégica principal. Essa hierarquia não aprova automaticamente propostas técnicas nem substitui a autoridade dos documentos especializados em seus domínios.

| Documento | Responsabilidade | Relação com PROJECT.md |
|---|---|---|
| MASTER_PLAN.md | Referência estratégica principal: missão, visão, objetivos, prioridades e direção do produto | Orienta os demais documentos; não substitui requisitos, contratos, ADRs ou regras operacionais |
| PROJECT.md | Definição do produto, escopo, requisitos, critérios de sucesso e decisões | Base de rastreabilidade de requisitos |
| ARCHITECTURE.md | Arquitetura, módulos, contratos, dados, infraestrutura e decisões técnicas | Implementar RF e RNF sem expandir escopo implicitamente |
| AGENTS.md | Agentes, responsabilidades, entradas, saídas, permissões e revisão | Relacionar cada responsabilidade aos RF correspondentes |
| WORKFLOW.md | Fluxo, estados, transições, aprovações, erros, tentativas e exportação | Operacionalizar RF-01 a RF-09 e critérios de aceite |
| EDITORIAL_SKILL.md | Regras editoriais e visuais, exemplos e padrões de qualidade | Operacionalizar RF-02 a RF-06 e RNF-10 |
| ROADMAP.md | Sequência de implementação, prioridades e marcos | Planejar entrega dos requisitos e critérios de avanço |

### 19.1. Matriz inicial de rastreabilidade

Esta matriz é uma proposta de organização, não evidência de testes executados. Cada verificação deverá ter resultado registrado durante a implementação.

| Requisito | Evidência esperada |
|---|---|
| RF-01 | Briefing válido aceito; entradas inválidas sinalizadas |
| RF-02 | Pesquisa com fontes registradas e distinção entre evidência e hipótese |
| RF-03 | Roteiro contendo elementos editoriais exigidos |
| RF-04 | Revisão com critérios explícitos e correções rastreáveis |
| RF-05 | Rejeição e aprovação registradas; exportação final condicionada à aprovação |
| RF-06 | Storyboard cobre roteiro aprovado, incluindo orientações e termos de busca |
| RF-07 | Histórico recuperável de versões, estados, fontes e decisões |
| RF-08 | Pacote final legível e reutilizável na produção |
| RF-09 | Registros de consumo, custos disponíveis e falhas |
| RNF-01 | Revisão das fronteiras entre módulos e dependências |
| RNF-02 | Repositório versionado, contratos documentados e testes críticos |
| RNF-03 | Verificação de segredos, permissões e validação de entradas |
| RNF-04 | Cenários de falha e reexecução preservando artefatos aprovados |
| RNF-05 | Teste de limites de consumo e autorização de operações onerosas |
| RNF-06 | Execução do MVP sem renderização pesada local |
| RNF-07 | Integrações encapsuladas e substituíveis conforme contrato |
| RNF-08 | Associação de resultados a versões, fontes, decisões e etapas |
| RNF-09 | Origem e situação de licença registradas; pendências sinalizadas |
| RNF-10 | Regressão editorial e técnica com exemplos do canal |

### 19.2. Controle de mudanças

Proposta de procedimento: registrar alteração, motivação, impacto sobre requisitos, agentes, fluxo, custos e critérios de aceite; obter aprovação quando houver mudança de escopo ou decisão estratégica; atualizar documentos afetados e histórico de versão. Preservar IDs existentes para evitar perder rastreabilidade. Divergências não resolvidas devem ser explicitadas antes de implementar as partes afetadas.

## 20. Estado real e ressalvas da consolidação

- **Documentação disponível no repositório:** MASTER_PLAN.md v0.1 (adotado por DP-17), PROJECT.md v0.2.1 (esta revisão), ARCHITECTURE.md v0.1.0, AGENTS.md v0.1.0, WORKFLOW.md v0.2.1 (revisão candidata, não aprovada), EDITORIAL_SKILL.md v1.0.0, ROADMAP.md v0.1.0 e relatórios de auditoria.
- **Lacuna histórica:** o planejamento central anterior não foi recuperado. A decisão DP-17 registra a adoção do MASTER_PLAN.md v0.1 como referência estratégica substituta, sem alegar reprodução ou equivalência com o documento ausente.
- **Conciliação pendente:** os documentos existentes foram inventariados e confrontados na auditoria geral. Permanecem correções cruzadas e decisões técnicas pendentes, especialmente contratos, persistência, workflow, segurança, custos, piloto e métricas.
- **Implementação:** não foi inspecionado repositório de código nem executado teste de software. Todos os requisitos e critérios deste documento descrevem o produto pretendido, não funcionalidades comprovadamente entregues.
- **Próximo marco de governança:** sincronizar ARCHITECTURE.md, AGENTS.md, WORKFLOW.md, EDITORIAL_SKILL.md e ROADMAP.md com a hierarquia aprovada; resolver inconsistências críticas e ratificar ADRs/contratos antes de aprovar a baseline técnica. A versão 0.2.1 é uma revisão documental, não uma nova versão do software.

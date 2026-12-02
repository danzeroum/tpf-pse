---
title: "PSE Suite — Governança como Código para Privacidade, Segurança e Ética por Design"
subtitle: "Projeto Técnico · Intervenção, Monitoramento e Avaliação, Riscos e Anexos (v10)"
author: "Daniel Lau Pereira Soares — Pós-Graduação em Arquitetura e Engenharia de Software, FIA Online"
lang: pt-BR
toc-title: "Sumário"
---

> **Base deste documento.** Texto derivado de `tpf-pse/docs/10-proposta-solucao-plano-piloto.md` (seções de escopo, implantação, cronograma, papéis e critérios mantidas), com as seções de Intervenção, Monitoramento e Avaliação, Riscos e Anexos atualizadas para os modelos BPMN/DMN de `pse-suite/docs/processos` (v0.22.0, `main`, na época da v9; P3 e DMN-4 atualizados em `main` b5ed2a6 — versão atual v0.24.0, ramo principal, sem release) e para o mapeamento sugerido do `common-controls` (v0.2.0).
>
> **Regra de leitura.** A PSE Suite emite fatos técnicos que podem ser ligados a controles por um mapeamento externo e versionado, a validar pelo auditor; o check prova só a parte técnica. É uma prática, não um selo — e ausência de evidência não é evidência de ausência.

> **Nota metodológica sobre prazos:** a duração de doze semanas utilizada neste documento é uma **estimativa de planejamento proposta pelo autor do TPF**, definida para fins de detalhamento do cronograma da intervenção. Ela **não corresponde a nenhum prazo oficial fixado pela FIA** para a disciplina ou para a entrega do Trabalho Prático Final. O calendário real de desenvolvimento, submissão e entrega deve ser confirmado diretamente no Campus Digital e ajustado conforme a orientação recebida; as fases e atividades abaixo podem ser comprimidas, estendidas ou reorganizadas sem prejuízo da lógica do piloto.

# 1. Intervenção (proposta de solução)

Propõe-se implantar a PSE Suite em um projeto-piloto controlado como prática de governança como código. A solução introduz verificações técnicas versionadas no ciclo de desenvolvimento para produzir laudos rastreáveis sobre evidências selecionadas de privacidade, segurança e ética por design.

A solução não substitui testes de segurança, auditorias, avaliações jurídicas, gestão de riscos, revisão de arquitetura ou aprovação humana. Seu papel é automatizar uma primeira camada de observação de artefatos versionados, registrar o contexto da execução e encaminhar itens relevantes para triagem humana. O piloto inicia em modo observação, sem bloqueio automático de pull requests; eventual bloqueio de um subconjunto de regras só deve ser avaliado após calibração e aprovação explicita dos responsáveis.

## 1.1 Processos da prática (BPMN 2.0)

Os diagramas abaixo são as renderizações originais (bpmn-js) dos arquivos `.svg` do repositório, sem redesenho. Os modelos editáveis estão no Anexo A.

### P0 · Visão geral — início, meio e fim

![P0 · visão geral (docs/processos/P0_visao_geral.svg)](anexos/diagramas/P0_visao_geral.png){width=100%}

Mostra a prática inteira em três raias (equipe do repositório; esteira de CI + PSE Suite + common-controls; revisão, privacidade e governança). **Início** é preparar (versão fixada, baseline sem bloquear); **meio** é gerar evidência (P1) e triar (P2); **fim** é corrigir, registrar exceção (P3), calibrar a régua (P4), traduzir para controles (P5) e decidir Go/No-Go a partir dos indicadores.

### P1 · Ciclo de evidência a cada mudança

![P1 · ciclo de evidência (docs/processos/P1_ciclo_evidencia.svg)](anexos/diagramas/P1_ciclo_evidencia.png){width=100%}

A cada pull request, merge ou agendamento, a esteira orquestra e a PSE Suite é uma tarefa automática: entra o código, sai o laudo ligado ao commit e ao `catalog_hash`, com a autoprova em paralelo e o gate decidido pela DMN-1. **No piloto (fase de observação), o caminho de bloqueio fica desligado**: o laudo informa, mas não trava o merge.

### P1.1 · Por dentro do comando `pse`

![P1.1 · executar a PSE (docs/processos/P1_1_executar_pse.svg)](anexos/diagramas/P1_1_executar_pse.png){width=100%}

Detalha a execução: validação da entrada (recusa com exit 30), Trabalho A fora do piloto, execução dos checks, montagem do laudo, sanitização e veredito. Foi derivado de `pse/cli.py` e `pse/engine/runner.py`.

### P2 · Triagem humana dos achados

![P2 · triagem (docs/processos/P2_triagem.svg)](anexos/diagramas/P2_triagem.png){width=100%}

Cada achado é lido no contexto e classificado em um de cinco estados (DMN-2). O prazo de **5 dias úteis** é um temporizador do próprio processo: vencido, o achado é escalonado ao responsável — é a meta de 90% de triagem no prazo desenhada dentro do processo. Toda decisão é registrada no log de triagem (base do process mining).

### P3 · Exceção e aceite de risco

![P3 · exceção com vencimento e autoridade independente (docs/processos/P3_excecao.svg, main b5ed2a6)](anexos/diagramas_v10/P3_excecao.png){width=100%}

Um achado confirmado sem correção imediata vira pedido de exceção completo, com aprovação independente e data de vencimento; a autoridade independente (raia própria) emite a autorização com validade. No vencimento, se a exceção não foi redecidida, a autoridade reprova, a autorização expira e a esteira trava sozinha; a redecisão é por escrito (nada é apagado) e a renovação volta ao pedido. A decisão de passagem está na DMN-4.

**Caso real de uso.** A prática proposta não depende de disciplina individual. Em um caso real de uso, uma exceção aceita com prazo venceu sem decisão; a esteira passou a bloquear automaticamente e permaneceu bloqueada até que a exceção fosse redecidida por escrito, com nova justificativa e data, e uma autoridade independente reemitisse a autorização. Isso demonstra três princípios do modelo: exceções têm vencimento, quem é auditado não se autoatesta, e toda decisão deixa rastro.

*Relação com normas:* O caso aplica dois princípios presentes no material de referência: segregação de funções (ISO/IEC 27002:2022, controle 5.3) — quem é auditado não emite a própria autorização — e tratamento de riscos com decisão registrada (ABNT NBR ISO/IEC 27701:2025, cláusula 6.1.3, projeto em consulta nacional), em que uma exceção aceita tem dono, justificativa e prazo. A ausência de segregação em equipes pequenas é tratada pelo próprio material de auditoria como achado; por isso, aqui ela é declarada como risco aceito e datado. O processo e a decisão estão modelados no P3 e na DMN-4.

### P4 · Calibrar e publicar a régua

![P4 · calibrar e publicar a régua (docs/processos/P4_calibrar_publicar_regua.svg)](anexos/diagramas/P4_calibrar_publicar_regua.png){width=100%}

Padrões de falso positivo e lacunas viram "buraco honesto" declarado ou um check novo com mutação e testes; segue-se release, manifesto no common-controls e atualização da versão fixada no consumidor — a nova régua chega ponta a ponta.

### P5 · Traduzir para controles, perfis e GRC

![P5 · tradução para controles e GRC (docs/processos/P5_traducao_controles_grc.svg)](anexos/diagramas/P5_traducao_controles_grc.png){width=100%}

O laudo vira *evidence bundle*, avaliado contra controles comuns (DMN-3) e projetado nos perfis ISO 27001, ISO 27701, NIST, LGPD e OWASP (sugestão de analista, a validar); o resultado sai em OSCAL Assessment Results e num plano para a ferramenta de GRC em modo de simulação (*dry-run*). O parecer é sempre do auditor.

## 1.2 Entradas, transformação e saídas de cada etapa

| Etapa | Entradas | Transformação | Saídas |
|---|---|---|---|
| **Início · Preparar** | Repositório-piloto autorizado, sem dado real; pin da PSE (`requirements-qa.txt`); `pse-config.yaml`; catálogo de dados e manifesto de terceiros (opcionais) | Instalar a versão fixada; modo `pse_inventory`; baseline sem bloquear | Baseline; configuração versionada; job no CI |
| **Meio · P1 Gerar evidência** | Commit (PR, merge ou agendamento); régua fixada | Ler sem executar; 58 checks; laudo com proveniência; sanitização; veredito; SARIF | Laudo ligado ao commit + `catalog_hash`; exit code; apontamentos no PR |
| **Meio · P2 Triar** | Achados (regra, arquivo:linha, base legal, pré-classe) | Julgamento humano (DMN-2); prazo de 5 dias úteis | Estado por achado; registro no log de triagem |
| **Fim · P3 Exceção** | Achado confirmado sem correção imediata | Pedido completo → aprovação independente → registro com vencimento | Exceção ativa ou correção |
| **Fim · P4 Calibrar** | Padrões de falso positivo e buracos | Buraco honesto **ou** check + mutação + testes → release → manifesto no common-controls → pin | Nova régua em uso, ponta a ponta |
| **Fim · P5 Traduzir** | Laudo | evidence bundle → controles (DMN-3) → perfis ISO/NIST/LGPD/OWASP → OSCAL → plano GRC | OSCAL AR; plano dry-run; parecer do auditor |
| **Fim · Decidir** | Log de eventos; custos | Indicadores (rastreabilidade 100%, triagem no prazo ≥ 90%) | Go / No-Go / Go condicionado |

*Fonte: `pse-suite/docs/processos/README.md`.*

## 1.3 Decisões (DMN 1.3)

As quatro tabelas abaixo foram extraídas diretamente dos arquivos `.dmn` do repositório (DMN-4 da `main` b5ed2a6).

### DMN-1 · Veredito do laudo

**DMN-1 · Veredito do laudo (exit code e gate)** · política de acerto `FIRST` (a primeira regra que casar vale)

| # | Se | Então | Anotação |
|---|---|---|---|
| 1 | Entrada inválida ou laudo fora do schema?: `true` | Exit code: `30`; Gate do CI: `"bloqueia"` | Precedência 30: recusa de execução |
| 2 | Entrada inválida ou laudo fora do schema?: `false`; Qtd. CRÍTICO: `> 0` | Exit code: `10`; Gate do CI: `"bloqueia"` | CRÍTICO sempre bloqueia (fail-closed) |
| 3 | Entrada inválida ou laudo fora do schema?: `false`; Qtd. CRÍTICO: `0`; Qtd. indeterminados: `> 0` | Exit code: `20`; Gate do CI: `"bloqueia"` | Indeterminado bloqueia igual a violação |
| 4 | Entrada inválida ou laudo fora do schema?: `false`; Qtd. CRÍTICO: `0`; Qtd. indeterminados: `0`; Qtd. ALTO: `> 0`; Branch: `"main"` | Exit code: `11`; Gate do CI: `"bloqueia"` | Política do consumidor (CODEOWNERS): ALTO bloqueia no main |
| 5 | Entrada inválida ou laudo fora do schema?: `false`; Qtd. CRÍTICO: `0`; Qtd. indeterminados: `0`; Qtd. ALTO: `> 0`; Branch: `not("main")` | Exit code: `11`; Gate do CI: `"avisa"` | Política do consumidor: ALTO só avisa em feature branch |
| 6 | Entrada inválida ou laudo fora do schema?: `false`; Qtd. CRÍTICO: `0`; Qtd. indeterminados: `0`; Qtd. ALTO: `0` | Exit code: `0`; Gate do CI: `"passa"` | Conforme ao que a régua alcança — não é conformidade legal |

### DMN-2 · Estado de triagem (com a correspondência 3 classes → 5 estados)

**DMN-2 · Estado de triagem de um achado** · política de acerto `FIRST` (a primeira regra que casar vale)

| # | Se | Então | Anotação |
|---|---|---|---|
| 1 | Alcance do check no arquivo: `"fora de alcance"` | Estado: `"Fora de alcance"`; Próximo passo: `"registrar motivo"` | Linguagem sem parser, arquivo ilegível ou fora do escopo |
| 2 | Tipo de achado: `"ausência de artefato"` | Estado: `"Ausência de evidência"`; Próximo passo: `"verificar controle externo ou registrar lacuna"` | Ex.: catálogo de dados, modelo de consentimento, DPA |
| 3 | O código faz o que a regra descreve?: `"não"` | Estado: `"Possível falso positivo"`; Próximo passo: `"revisão manual + enviar padrão ao P4"` | Ex.: URL do próprio projeto no User-Agent |
| 4 | Depende de informação de outro dono?: `true` | Estado: `"Dependente de contexto"`; Próximo passo: `"encaminhar ao dono e registrar resposta"` | Ex.: o alvo processa dado real em produção? |
| 5 | O código faz o que a regra descreve?: `"sim"`; Depende de informação de outro dono?: `false` | Estado: `"Confirmado no escopo"`; Próximo passo: `"corrigir, exceção (P3) ou aceitar"` | Violação real no código analisado |
| 6 | O código faz o que a regra descreve?: `"incerto"` | Estado: `"Dependente de contexto"`; Próximo passo: `"encaminhar ao dono e registrar resposta"` | Incerteza honesta não vira confirmação |

**Correspondência entre a pré-classificação da suíte (3 classes, sugestão) e os 5 estados de decisão humana:**

A suíte (`docs/reconhecimento/`) pré-classifica em 3 classes; a revisora decide em 5 estados (DMN-2):

| Pré-classe da suíte (sugestão) | Estados finais mais comuns |
|---|---|
| VIOLAÇÃO-PROVÁVEL | Confirmado no escopo · Dependente de contexto |
| FALSO-POSITIVO-PROVÁVEL | Possível falso positivo (→ P4) |
| INCERTO | Dependente de contexto · Ausência de evidência |
| (estado do check: fora de alcance/indeterminado) | Fora de alcance |

### DMN-3 · Estado de um controle comum

**DMN-3 · Estado de um controle comum (common-controls)** · política de acerto `FIRST` (a primeira regra que casar vale)

| # | Se | Então | Anotação |
|---|---|---|---|
| 1 | Bundle bloqueado?: `true` | evaluation-state: `"blocked"`; OSCAL target.status.state: `"not-satisfied"` | Hash, versão/commit/catalog_hash fora do fixado ou schema |
| 2 | Bundle bloqueado?: `false`; Alguma evidência obrigatória failed?: `true` | evaluation-state: `"not_satisfied"`; OSCAL target.status.state: `"not-satisfied"` | reason: fail |
| 3 | Bundle bloqueado?: `false`; Alguma evidência obrigatória failed?: `false`; Alguma passed?: `true`; Alguma indeterminada/ausente/vencida/planejada?: `true` | evaluation-state: `"partially_satisfied"`; OSCAL target.status.state: `"not-satisfied"` | reason: other |
| 4 | Bundle bloqueado?: `false`; Alguma evidência obrigatória failed?: `false`; Alguma passed?: `false` | evaluation-state: `"indeterminate"`; OSCAL target.status.state: `"not-satisfied"` | skipped/errored/not_assessed/ausente/vencida/planejada |
| 5 | Bundle bloqueado?: `false`; Alguma evidência obrigatória failed?: `false`; Alguma passed?: `true`; Alguma indeterminada/ausente/vencida/planejada?: `false`; Controle active?: `true` | evaluation-state: `"satisfied"`; OSCAL target.status.state: `"satisfied"` | Toda evidência obrigatória passed e fresca |
| 6 | Bundle bloqueado?: `false`; Alguma evidência obrigatória failed?: `false`; Alguma passed?: `true`; Alguma indeterminada/ausente/vencida/planejada?: `false`; Controle active?: `false` | evaluation-state: `"indeterminate"`; OSCAL target.status.state: `"not-satisfied"` | Controle planned não pode ser satisfeito |

### DMN-4 · Pode passar? (exceção no prazo × autorização válida × emissor independente)

**DMN-4 · Pode passar? (exceção com prazo e autorização independente)** · política de acerto `FIRST` (a primeira regra que casar vale)

| # | Se | Então | Anotação |
|---|---|---|---|
| 1 | Emitida pela autoridade independente?: `false` | Resultado: `"trava e acusa"` | Autorização escrita por quem é auditado: achado próprio, mesmo que também esteja vencida |
| 2 | Toda exceção aceita está no prazo (ou não há exceção)?: `false` | Resultado: `"trava"` | Exceção vencida sem decisão volta a ser lacuna; a autoridade deixa de emitir |
| 3 | A autorização (atestado) está dentro da validade?: `false` | Resultado: `"trava"` | Autorização expirada bloqueia do mesmo modo que ausente |
| 4 | Toda exceção aceita está no prazo (ou não há exceção)?: `true`; A autorização (atestado) está dentro da validade?: `true`; Emitida pela autoridade independente?: `true` | Resultado: `"passa"` | Única combinação que libera |

A PSE Suite não tem válvula de exceção no código: a DMN-4 é travada contra o princípio (só "sim, sim, sim" passa; emissor indevido sempre acusa), e a implementação viva fica no projeto consumidor e na autoridade independente (`docs/processos/README.md`, seção "Caso real por trás do P3 e da DMN-4").

## 1.4 Arquitetura operacional

A implantação proposta utiliza cinco componentes:

1. Repositório piloto: código-fonte, configurações e documentação sob controle de versão.
2. PSE Suite versionada: pacote da ferramenta e catálogo de checks identificados por versão e `catalog_hash`.
3. Pipeline de CI/CD: gatilhos em pull requests, merges na branch principal e execução agendada.
4. Laudo sanitizado: resultado versionado ou armazenado como artefato do pipeline, associado ao commit analisado.
5. Triagem humana: processo responsável por classificar, priorizar, justificar exceções e encaminhar ações corretivas.

Fluxo proposto:

```text
Pull request ou execução agendada
  -> preparação do ambiente isolado
  -> registro de commit, versão da suite e catalog_hash
  -> execução estática da PSE Suite
  -> geração de laudo sanitizado e resumo
  -> classificação inicial dos achados
  -> triagem humana dos itens relevantes
  -> registro de ação corretiva, exceção justificada ou encerramento
  -> consolidação periódica de indicadores
```

Os comandos e integrações reais de CI/CD devem ser definidos e validados durante a Fase 1 do piloto, a partir da interface e das capacidades efetivamente documentadas da PSE Suite, evitando descrever comandos ou parâmetros hipotéticos.

# 2. Plano de implantação

## 2.1 Escopo do piloto

### Critérios obrigatórios

- Repositório Git ativo, com responsável técnico disponível e autorização explícita para o piloto.
- Projeto não crítico, sem necessidade de acessar produção, credenciais reais ou dados pessoais reais.
- Stack compatível com as capacidades documentadas da PSE Suite.
- Pipeline de CI/CD existente ou viável de configurar no período do piloto.

### Critérios desejáveis

- Código predominantemente em linguagem com cobertura já demonstrada nas avaliações exploratórias.
- Documentação, manifestos ou configurações que permitam avaliar evidências técnicas.
- Histórico de pull requests para observar a integração no fluxo real de trabalho.

### Critério condicional

- Presença de artefatos de API, pipeline de dados ou IA, conforme o pilar (privacidade, segurança ou ética) que se pretenda priorizar no piloto.

### Exclusões

Selo de conformidade, decisão jurídica, testes de invasão, testes dinâmicos de segurança, testes em produção e validação de controles inteiramente externos ao repositório.

## 2.2 Processo de implantação

As fases abaixo são descritas em semanas relativas ao início do piloto, apenas para fins de sequenciamento lógico. Elas devem ser recalibradas conforme o cronograma real definido junto à instituição e ao orientador.

### Fase 1 — Preparação e baseline

- Selecionar o repositório e obter autorização do responsável técnico.
- Registrar escopo, branch padrão, stack, responsáveis e exclusões.
- Fixar versão da PSE Suite e registrar `catalog_hash`.
- Executar baseline sem bloquear entregas.
- Classificar resultados iniciais em confirmado no escopo, possível falso positivo, ausência de evidência, dependente de contexto, não aplicável ou fora de alcance.
- Definir critérios de severidade e responsáveis pela triagem.

### Fase 2 — Integração observável

- Implementar workflow de CI com execução em pull requests e na branch principal, em modo observação.
- Publicar o laudo sanitizado como artefato do pipeline, sem persistê-lo automaticamente em branch pública.
- Exibir no pull request apenas um resumo, sem expor trechos sensíveis.
- Validar reprodutibilidade: mesmo commit, mesma versão e mesmo catálogo devem produzir resultados equivalentes, ressalvadas variações do ambiente.

### Fase 3 — Calibração e triagem

- Revisar periodicamente os achados novos ou modificados.
- Documentar falsos positivos, exceções e limitações de escopo.
- Ajustar regras, documentação de contexto ou configuração de execução quando cabível.
- Não suprimir achados sem justificativa registrável.
- Avaliar se algum controle exige evidência complementar fora do repositório.

### Fase 4 — Consolidação e decisão

- Consolidar métricas de rastreabilidade, operação, triagem e calibração.
- Realizar revisão com engenharia, segurança e, quando aplicável, privacidade ou governança.
- Definir quais checks permanecem em modo observação e quais podem ser candidatos futuros a alerta ou bloqueio, mediante nova aprovação.
- Produzir relatório de encerramento do piloto, playbook operacional e decisão de continuidade (Go, No-Go ou Go condicionado).

## 2.3 Cronograma ilustrativo

O cronograma abaixo utiliza doze semanas apenas como referência de planejamento. Ajuste as colunas conforme o prazo institucional confirmado.

| Entrega | Início | Integração | Calibração | Encerramento |
|---|---|---|---|---|
| Escopo, papéis e baseline | X |  |  |  |
| Proveniência e configuração da ferramenta | X | X |  |  |
| Integração ao CI/CD (modo observação) |  | X |  |  |
| Laudos sanitizados e resumo de PR |  | X | X | X |
| Triagem e calibração |  |  | X | X |
| Monitoramento de indicadores |  | X | X | X |
| Relatório final, playbook e decisão Go/No-Go |  |  |  | X |

## 2.4 Papéis e responsabilidades

| Papel | Responsabilidades |
|---|---|
| Patrocinador técnico | Aprovar escopo, remover impedimentos e decidir sobre a continuidade após o piloto |
| Responsável de engenharia | Integrar ao CI/CD, manter configuração e assegurar qualidade da execução |
| Responsável pelo repositório | Fornecer contexto arquitetural e priorizar correções |
| Revisor de segurança/privacidade | Avaliar itens que exigem conhecimento especializado ou contexto externo ao código |
| Mantenedor da PSE Suite | Versionar catálogo, corrigir defeitos, documentar limites e publicar mudanças |
| Equipe de desenvolvimento | Corrigir itens priorizados, fornecer contexto e registrar exceções justificadas |

Em equipe reduzida, uma pessoa pode acumular papéis, desde que a decisão sobre exceções relevantes tenha revisão independente sempre que possível.

## 2.5 Critérios de triagem

| Estado | Significado operacional | Ação esperada |
|---|---|---|
| Confirmado no escopo | Há evidência suficiente de que o item exige tratamento técnico | Criar ação corretiva, aceitar risco formalmente ou justificar exceção |
| Possível falso positivo | O padrão foi localizado, mas a interpretação exige contexto adicional | Revisar manualmente e registrar decisão |
| Ausência de evidência | O artefato esperado não foi localizado no escopo analisado | Verificar se o controle existe fora do repositório ou criar documentação |
| Dependente de contexto | A conclusão depende de operação, arquitetura ou processo externo | Encaminhar ao responsável adequado, sem classificar como falha automática |
| Não aplicável | O check não corresponde ao tipo ou escopo do repositório | Registrar motivo e reavaliar se o escopo mudar |
| Fora de alcance | O requisito não pode ser observado por análise estática | Tratar em processo complementar, se necessário |


# 3. Indicadores e critérios de sucesso

| Indicador | Definição | Uso |
|---|---|---|
| Rastreabilidade de execução | Proporção de execuções com commit, versão da suite e `catalog_hash` registrados | Meta de 100%, por ser requisito estrutural |
| Operação do pipeline | Proporção de execuções de CI concluídas com sucesso | Acompanhar e investigar falhas |
| Taxa de triagem | Itens relevantes classificados dentro do prazo combinado | Meta de referência de 90%, ajustável ao contexto |
| Tempo de primeira triagem | Tempo entre geração do laudo e primeira classificação humana | Acompanhar tendência; meta de referência de até 5 dias úteis |
| Distribuição de estados | Proporção entre confirmado, falso positivo, ausência de evidência, não aplicável e fora de alcance | Indicador de calibração; sem meta universal |
| Cobertura aplicável | Checks aplicáveis executados por pilar e artefato | Medir baseline e evolução; não exigir todos os pilares no mesmo piloto |
| Impacto no pipeline | Variação de duração do pipeline após a integração | Medir e comparar com baseline |
| Continuidade | Decisão registrada ao final do piloto | Go, No-Go ou Go condicionado, com justificativa |
| Exceções vencidas sem decisão | Exceções cujo prazo venceu sem redecisão registrada | **Meta = 0** |
| Autorização de proteção (atestado) válida | Proporção do tempo em que a autorização emitida pela autoridade independente está válida | **Meta = 100% do tempo**; renovação automática antes do vencimento |


As metas de **100% de rastreabilidade** e **90% de triagem no prazo** passam a ser medidas a partir do log de eventos (seção 4.2), e não por contagem manual.

# 4. Monitoramento e Avaliação

## 4.1 Rotina

- A cada execução: verificar sucesso do workflow, disponibilidade do laudo e registro de proveniência.
- Periodicamente: triar itens novos, atualizar severidade e registrar decisões.
- Em ciclos de consolidação: revisar exceções, avaliar ruído e decidir sobre ajustes de configuração.
- Ao final do piloto: comparar baseline e encerramento quanto a rastreabilidade, proporção de itens triados, distribuição de estados, tempo de resposta, principais lacunas e percepção qualitativa dos participantes sobre utilidade e custo operacional.


## 4.2 Process mining: processo real × processo desenhado

O monitoramento usa *process mining* sobre duas fontes já produzidas pela prática: os **laudos** (JSON `laudo-pse-1.0`, um por execução) e o **registro de triagem** no formato `docs/processos/event-log.schema.json` (JSON Lines, um evento por linha). O log é gerado pelo comando `pse eventlog` a partir dos laudos e do registro de triagem, sem nome de pessoa nem texto livre.

- **Caso** = um achado (`case_id` = impressão do achado).
- **Atividades**: detectado, triado, escalonado, corrigido, exceção (registrada/vencida), resolvido — e reaberto, quando volta.
- **Atributos**: `timestamp`, `actor` (papel, nunca nome), `commit`, `suite_version`, `catalog_hash`, `check_id`, `state`.

Com o log, compara-se o processo **real** ao **desenhado** (P2, P3):

| Medida | Como sai do log | Uso |
|---|---|---|
| Tempo até a triagem | `triado − detectado`, em dias úteis | Meta de referência ≤ 5 dias úteis |
| Triagem no prazo | casos com `triado` em ≤ 5 dias úteis ÷ casos detectados | **Meta ≥ 90%** |
| Rastreabilidade | laudos com quíntupla completa (suite, versão, commit, `catalog_hash`, schema) ÷ execuções | **Meta 100%** |
| Retrabalho | casos com mais de um `triado` ou com `reaberto` | Sinal de critério de triagem ambíguo |
| Reincidência | mesma impressão de achado reaparece após `corrigido` | Sinal de correção superficial |
| Desvios do modelo | sequências fora do P2 (ex.: `resolvido` sem `triado`; prazo vencido sem `escalonado`) | Ajustar processo ou treinamento |
| Exceções vencidas sem decisão | casos com `exceção-vencida` sem nova decisão registrada | **Meta = 0** |
| Autorização válida | intervalos com autorização vigente ÷ tempo total do piloto | **Meta = 100%**; renovação antes do vencimento |

A ferramenta é livre (por exemplo, uma biblioteca aberta de process mining); o essencial é que o log seja versionado junto com os laudos.

# 5. Riscos e mitigação

| Risco | Efeito potencial | Mitigação |
|---|---|---|
| Falsos positivos | Ruído e fadiga de alertas | Modo observação inicial, triagem humana e calibração baseada em evidência |
| Ausência de contexto | Interpretação incorreta de artefatos | Estados explícitos de dependência de contexto e encaminhamento ao responsável |
| Bloqueio prematuro de merge | Atraso de entrega e resistência da equipe | Não bloquear no piloto; avaliar bloqueio apenas após calibração e aprovação |
| Exposição em artefatos de laudo | Vazamento de trechos ou metadados sensíveis | Sanitização, controle de acesso e retenção definida; evitar branch pública automática |
| Deriva de versão | Resultados não comparáveis ao longo do tempo | Registrar versão, `catalog_hash` e mudanças de configuração |
| Escopo excessivo | Piloto longo e indicadores pouco úteis | Limitar a um repositório e a controles selecionados |
| Leitura como selo de conformidade | Decisão indevida baseada apenas em automação | Declaração explícita de limites e revisão humana obrigatória |
| Mapeamento ISO/NIST lido como conformidade | Auditor ou gestão tratam um vínculo sugerido como item atendido | Carimbo "parcial, a validar" (`technical-partial`) em todo vínculo; itens de perfil aparecem como "tocados", **nunca como satisfeitos** automaticamente; o fechamento de um item é sempre do auditor |
| Responsável único | A revisão por uma segunda pessoa não é possível | Permanece **risco aceito com data**; mitigação: autoridade independente automatizada + redecisão obrigatória no vencimento da exceção (ver ISO/IEC 27002:2022, 5.3) |
| PSE Suite no ramo principal sem versão publicada (release) recente | Consumidor sem versão fixa e rastreável | A versão no ramo principal é a v0.24.0, sem release/tag publicada desde a v0.3.0; condição para o Go condicionado: publicar a release e fixar a versão no consumidor |

# 6. Recursos e viabilidade

O piloto requer um repositório, executor de CI, acesso para publicar artefatos de build, ambiente compatível com a PSE Suite e disponibilidade limitada de pessoas para integração e triagem. A adoção inicial deve priorizar infraestrutura já disponível; custos adicionais devem ser avaliados apenas se retenção de laudos, observabilidade ou integração corporativa exigirem serviços específicos.

Estimativa preliminar de esforço, independente da duração total do piloto e a ser ajustada após a seleção do repositório:

| Atividade | Esforço estimado |
|---|---|
| Seleção, escopo e baseline | 8 a 12 horas |
| Integração inicial ao CI/CD | 12 a 20 horas |
| Configuração, sanitização e documentação | 8 a 16 horas |
| Triagem periódica durante o piloto | 2 a 4 horas por semana de execução |
| Consolidação final e roadmap | 8 a 12 horas |


# 7. Sustentabilidade e roadmap

- **Curto prazo:** consolidar CI/CD, exceções (P3), retenção e sanitização dos laudos; instrumentar o log de eventos.
- **Médio prazo:** perfis de tradução ISO/NIST mantidos fora da régua (**já em piloto** no common-controls: 20 controles comuns; perfis ISO 27001, ISO 27701, NIST PF, NIST CSF, LGPD e OWASP); calibração contínua da régua (P4).
- **Longo prazo:** exportação em formatos-padrão — **SARIF no PR (já existe**, `pse sarif`) e **OSCAL para o auditor (piloto**, `OSCAL_ASSESSMENT_RESULTS`) — e integração com ferramentas de GRC (P5, hoje em *dry-run*).

Cada etapa depende de uma decisão Go / No-Go / Go condicionado.

# 8. Resultado esperado

Ao final do piloto, espera-se dispor de uma prática operacional reproduzível para geração de evidências técnicas em repositórios, com limites documentados, participação humana na interpretação, indicadores de funcionamento e uma decisão fundamentada sobre continuidade, ajuste ou expansão da PSE Suite.


# Referências

ABNT — ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. **ABNT NBR ISO/IEC 27701:2025** — projeto de revisão (Projeto em Consulta Nacional, ABNT/CB-021, dez. 2025; não tem valor normativo). Cláusula 6.1.3, Tratamento de riscos de privacidade (p. 13 do PDF; itens f) e g), p. 15). Arquivo "NBR 27701 2025 Consulta Nacional.pdf", acervo do curso.

ISO — INTERNATIONAL ORGANIZATION FOR STANDARDIZATION; IEC. **ISO/IEC 27002:2022** — Segurança da informação, segurança cibernética e proteção da privacidade — Controles de segurança da informação. Controle 5.3, Segregação de funções (correspondência na ISO/IEC 27001:2013: A.6.1.2), segundo a planilha "Controles 27001-27701-27017-27018.xlsx", aba "Referência 27002-2022", ID 3, acervo do curso.

ISO; IEC. **ISO/IEC 17021-1** — requisito 9.1.14 (decisão tomada por pessoa ou grupo que não participou da auditoria), conforme citado no material do curso Auditor Líder ISO/IEC 27701, Módulo 5, p. 30.

MATERIAL DO CURSO AUDITOR LÍDER ISO/IEC 27701. Módulo 2 — Auditando requisitos, p. 46 (exercício: poucos colaboradores compartilham tarefas sem segregar atividades); Módulo 3, p. 111 ("Há segregação adequada de funções?"); Módulo 4, p. 9, slide 8 ("6.1.3 — Como os riscos são tratados?"); Módulo 5 — Terceira parte, p. 30 (segregação na decisão). Acervo `danzeroum/trilha-analista-privacidade`, pasta `acervo/apostilaGRC/`.

BRASIL. Lei nº 13.709, de 14 de agosto de 2018 — Lei Geral de Proteção de Dados Pessoais.

UNIÃO EUROPEIA. Regulamento (UE) 2016/679 — General Data Protection Regulation.

CAVOUKIAN, Ann. Privacy by Design: The 7 Foundational Principles. 2009.

OWASP. API Security Top 10 · Top 10 · Top 10 for LLM Applications (citados no catálogo da PSE Suite em S-01, S-02, S-09, S-10, S-11 e S-17).

DANZEROUM. **PSE Suite** — `docs/processos`: P3_excecao.bpmn e DMN4_pode_passar.dmn (e P0–P5, DMN-1 a DMN-4). GitHub, 2026. Ramo principal, commit b5ed2a6 (v0.24.0, sem release publicada).

DANZEROUM. **common-controls** — controles comuns e perfis (sugestão de analista a validar). GitHub, 2026.

DANZEROUM. **tpf-pse** — manifesto, relatórios A/B/C, matrizes e evidências. GitHub, 2026.

# Anexos

## Anexo A · Modelos BPMN e DMN

Repositório: <https://github.com/danzeroum/pse-suite/tree/main/docs/processos> (abrem no bpmn.io / Camunda Modeler e no dmn.io).

| Arquivo | Conteúdo |
|---|---|
| `P0_visao_geral.bpmn` | Visão geral: início, meio e fim |
| `P1_ciclo_evidencia.bpmn` | Ciclo de evidência a cada mudança |
| `P1_1_executar_pse.bpmn` | Por dentro do comando `pse` |
| `P2_triagem.bpmn` | Triagem humana, 5 estados, prazo de 5 dias úteis |
| `P3_excecao.bpmn` | Exceção com aprovação independente, vencimento, autoridade independente e redecisão (atualizado na `main` b5ed2a6) |
| `P4_calibrar_publicar_regua.bpmn` | Calibrar e publicar a régua |
| `P5_traducao_controles_grc.bpmn` | Tradução para controles, perfis, OSCAL e GRC |
| `DMN1_veredito.dmn` · `DMN2_triagem.dmn` · `DMN3_avaliacao_controle.dmn` · `DMN4_pode_passar.dmn` | Tabelas de decisão (4): veredito, triagem, estado de controle e DMN-4 · Pode passar? (exceção no prazo × autorização válida × emissor independente) |
| `event-log.schema.json` | Log de eventos para process mining |

## Anexo B · Planilha de mapeamento sugerido

`anexos/mapeamento_sugerido_58_checks_v10.xlsx` — 58 checks → controle comum, ISO/IEC 27001:2022, ISO/IEC 27701:2025, NIST Privacy Framework, NIST CSF 2.0, LGPD e OWASP.

> **Mapeamento sugerido pelo catálogo do common-controls; validar com o auditor.** Não é conformidade nem atesta qualquer item; cada vínculo cobre só a parte técnica. Fonte: `danzeroum/common-controls`, `profiles/_source/analyst-suggestion.yaml`. ISO/IEC 27701:2025: numeração do projeto ABNT em consulta nacional; conferir na versão publicada.

# Roteiro v10 (revisado) — TPF PSE Suite (≈24.83 min na voz sintética · 43 blocos · 54 páginas no PPTX)

> Formato: título · páginas do PPTX · início–fim (duração). `<pausa>` = ~1 s. Notas marcadas como "não falada" não entram no tempo.

## PSE Suite  ·  p. 1 · 0:00–0:26 (27 s)

Boa apresentação. Sou Daniel Lau Pereira Soares, e este é o meu Trabalho Prático Final, um Projeto Técnico da pós-graduação em Arquitetura e Engenharia de Software da FIA. A proposta: implantar, em caráter piloto, a PSE Suite, uma prática de governança como código para privacidade, segurança e ética por design. Nos primeiros minutos, você terá o essencial do projeto. O restante é detalhe e prova.

## Um detector de metais para o código  ·  pp. 2–5 · 0:26–1:27 (61 s)

Antes dos detalhes, a ideia inteira em um minuto. Pense em um detector de metais na praia. O repositório de software é a praia: milhares de linhas de código, escritas por muitas pessoas, ao longo do tempo. A PSE Suite passa por cada linha, como o detector, procurando cinquenta e oito sinais específicos de risco à privacidade, à segurança e à ética. Por exemplo: o CPF de um cliente gravado sem máscara em um registro de log. Quando encontra um sinal, ela apita: anota o arquivo, a linha e a regra em um laudo. Mas o apito não é a resposta final. Como na praia, pode ser um tesouro ou uma tampinha: quem cava e decide é uma pessoa. E, se o detector não apita, isso não prova que não há nada enterrado: ele só procura onde consegue ler. Agora, de volta ao todo: cada vez que o código muda, a análise roda de novo, e cada laudo fica ligado à versão exata do código e da régua usada. É isso que este projeto propõe implantar. Agora, como isso acontece na prática.

## Dois repositórios e um comando  ·  p. 6 · 1:27–2:29 (61 s)

Na prática, como isso acontece? São dois repositórios e um comando. De um lado, o repositório da PSE Suite: é a régua. Ele guarda as cinquenta e oito regras, de privacidade, segurança e ética. Por exemplo: um CPF gravado no log, uma senha escrita no código, um cookie de rastreamento antes do consentimento, dados enviados a um serviço externo sem registro, ou uma decisão automática sem revisão humana. Guarda também os padrões que essas regras procuram, o motor que lê o código, mais de oitocentos testes que provam que a régua funciona, e o manifesto, que é a identidade de cada versão. Do outro lado, o repositório da equipe, que vai ser analisado. Os dois são clonados, ou seja, copiados, para um ambiente isolado: o computador de quem analisa, ou a esteira automática da equipe. Ali, um único comando manda a PSE Suite ler o código da equipe, sem executar nada. O resultado é um laudo, que uma pessoa revisa e decide.

## O projeto inteiro em um quadro  ·  pp. 7–11 · 2:29–4:02 (93 s)

Antes dos detalhes, o projeto inteiro em um quadro. Se você guardar só este slide, já terá a maior parte da apresentação. Primeiro, o problema. As evidências de privacidade, segurança e ética estão espalhadas pelo repositório, e um arquivo ausente, sozinho, não prova nada. Atacar isso é relevante e viável, começando com um único repositório, sem dados reais, e com metas claras. Segundo, a solução. A PSE Suite é uma régua de cinquenta e oito regras fixas, que lê o código e escreve um laudo. No exemplo que vou mostrar, ela achou três riscos, que sumiram depois da correção. E cada laudo carrega a impressão digital da régua, e declara o que não alcança. Terceiro, a prova. Dos oito problemas plantados de propósito, ela achou sete. Em três projetos públicos reais, se adaptou ao perfil de cada um. E dezessete dos trinta e três apitos exigiram julgamento humano: por isso, quem decide é a pessoa. Quarto, a implantação. A ferramenta roda na esteira automática da equipe, em quatro fases e doze semanas, sem bloquear ninguém, com metas de cem por cento de rastreabilidade e noventa por cento de triagem no prazo, por cerca de nove mil e seiscentos reais. E quinto, o resultado e o pedido: uma prática reproduzível, e não um selo. Por isso, peço três decisões: validar a proposta, regularizar o release, e aprovar o repositório-piloto. O restante detalha e prova cada coluna deste quadro, na mesma ordem.


---

# PARTE 1 — Por que agir?  ·  p. 12 · 4:02–4:15 (13 s)

Agora, os detalhes, coluna por coluna. Parte um, a primeira coluna do quadro: por que agir? Em três passos: o problema, por que vale a pena resolvê-lo, e para quem e para quê.

## A evidência está espalhada em seis lugares  ·  p. 13 · 4:15–5:06 (52 s)

Uma revisora de privacidade recebe uma pergunta simples: onde está a evidência de que este sistema protege o CPF dos clientes e registra o consentimento? Para responder, ela precisa abrir seis lugares diferentes: o código, a configuração, as dependências, os pipelines, a infraestrutura e a documentação. E ainda perguntar a quem conhece o histórico. O cenário é ilustrativo, mas o padrão é real: controles de privacidade, segurança e ética não ficam centralizados, e a resposta depende de busca manual e de memória. A PSE Suite nasce para reduzir essa opacidade, não para substituir o julgamento humano. E o seu histórico também é incremental: na versão zero ponto três, o catálogo tinha trinta checks, vinte e nove implementados; na versão zero ponto vinte, cinquenta e oito, todos implementados.

## Um arquivo ausente não é, sozinho, uma falha  ·  p. 14 · 5:06–5:46 (39 s)

Disso nasce a pergunta-problema deste projeto: como estruturar e implantar, em um projeto-piloto, uma prática de governança como código capaz de gerar evidências técnicas rastreáveis sobre controles selecionados? Há uma condição essencial: respeitar o que uma análise estática do código consegue, de fato, afirmar. Por exemplo, se um arquivo esperado não aparece no repositório, essa ausência pode significar três coisas: uma lacuna de evidência, uma característica legítima da arquitetura, ou um controle que existe, mas fora do escopo analisado. Por isso, a unidade de valor é a evidência contextualizada para triagem, e não um veredito de conformidade.

## O projeto é relevante, viável e aplicável  ·  p. 15 · 5:46–6:25 (39 s)

Por que este projeto merece ser feito? Por três razões. Relevância: torna a evidência menos dependente de buscas improvisadas e da memória de poucas pessoas, como a da revisora. Viabilidade: já existe um corpus público e reproduzível, com commits congelados, laudos sanitizados e registros de proveniência, que mostro na parte três. E aderência ao Projeto Técnico: é uma intervenção prescritiva, com escopo, responsáveis, cronograma, custos, riscos e um critério explícito de decisão. Com um limite claro: a solução não substitui auditoria, selo de conformidade ou parecer jurídico.

## O piloto começa pequeno: um repositório, sem dados reais  ·  p. 16 · 6:25–7:07 (42 s)

Quem participa? Diretamente, quem opera e interpreta a prática: quem desenvolve, a pessoa responsável pela engenharia e pelo repositório, quem revisa segurança e privacidade, como a nossa revisora, e quem mantém a suíte. Indiretamente, a liderança técnica, as áreas de privacidade e compliance, a auditoria e o GRC, que é a gestão de governança, risco e conformidade, e as futuras equipes. E onde? Em um único repositório Git ativo e não crítico, autorizado, com CI existente ou viável, e sem dados pessoais reais, credenciais ou acesso à produção. O objetivo é aprender com segurança antes de qualquer expansão.

## Cada objetivo é respondido em uma parte  ·  p. 17 · 7:07–7:49 (42 s)

O objetivo geral é propor a implantação piloto da PSE Suite, de forma operacional e mensurável. Os objetivos específicos são cinco, e cada um é respondido em uma parte desta apresentação. Caracterizar a ferramenta e mapear controles, checks, evidências e limites: parte dois. Sistematizar o corpus como prova de viabilidade: parte três. Integrar a prática ao ciclo de desenvolvimento: parte quatro. E definir a triagem humana, o plano-piloto e o roadmap: partes três a cinco. As metas aparecem na parte quatro: proveniência completa em cem por cento das execuções, e triagem no prazo em pelo menos noventa por cento dos casos.

### ▣ Parte 1: há um problema real, e um caminho seguro para atacá-lo  ·  p. 18 · 7:49–8:00 (11 s)

Resumindo, a primeira coluna do quadro está demonstrada: o problema é real, vale a pena atacá-lo, e o piloto começa pequeno. Agora: como a solução funciona?


---

# PARTE 2 — Como funciona?  ·  p. 19 · 8:00–8:12 (11 s)

Parte dois, a segunda coluna do quadro: como a solução funciona? Em três passos: a régua, um exemplo real, e a confiança e os limites do resultado.

## A régua tem 58 regras, em 3 pilares e 5 domínios  ·  p. 20 · 8:12–8:49 (37 s)

A PSE Suite é a régua do detector: cinquenta e oito checks implementados. Cada check pertence a um pilar, privacidade, segurança ou ética, e a um ou mais domínios do sistema: frontend, API, backend, dados e inteligência artificial. Esta matriz mostra onde as regras se concentram. Os três checks do exemplo que vem a seguir estão marcados: dois de privacidade, no backend, e um de ética, sobre decisão automatizada. O produto tem três modos de operação, mas o piloto usa apenas um: o inventário estático, que só lê o código, sem tocar em nenhum sistema.

## As 58 regras são arquivos: abrindo as pastas  ·  pp. 21–25 · 8:49–9:33 (45 s)

Como isso fica, na prática, dentro do repositório? Esta é a página do projeto no GitHub. Na raiz, a pasta pse guarda o código da régua; tests, os testes; e cada manifesto, a identidade de uma versão. Abrindo pse, aparecem checks, com as regras; data, com os padrões que elas procuram; e engine, o motor que lê o código. Dentro de checks, uma pasta por pilar: vinte e duas regras de privacidade, vinte e duas de segurança e catorze de ética. São as cinquenta e oito. E dentro de privacidade, um arquivo por regra. Este é o P-01, o do CPF no log. Cada regra é um arquivo pequeno e legível: diz o que procura, por quê, e a base legal.

## Não é só CPF: 9 exemplos do que as regras procuram  ·  p. 26 · 9:33–10:26 (53 s)

E o que, exatamente, essas cinquenta e oito regras procuram? Não é só CPF. Aqui estão nove exemplos, três de cada pilar. Em privacidade: um CPF ou e-mail gravado no log; um cookie de rastreamento que começa a funcionar antes de a pessoa clicar em aceito; ou um dado pessoal guardado no navegador, ou na própria URL. Em segurança: trocar o número na URL e conseguir ver o cadastro de outra pessoa; uma senha ou chave de acesso escrita no código; ou dados enviados para um serviço externo que ninguém registrou. Em ética: uma decisão automática sobre a pessoa, sem revisão humana; uma recusa sem explicar o motivo; ou dados pessoais enviados no prompt de um modelo de inteligência artificial. Cada regra é uma pergunta objetiva desse tipo, ligada a uma base legal. O catálogo completo está no repositório.

## Regras fixas: lê, aplica, anota, e a pessoa decide  ·  p. 27 · 10:26–11:08 (42 s)

Como o detector funciona por dentro? Ele não é um agente de inteligência artificial que interpreta o código livremente. É um programa com regras fixas: para o mesmo código e a mesma régua, o resultado é sempre o mesmo. Primeiro, lê os arquivos do repositório, sem executar nada. Segundo, aplica as cinquenta e oito regras; cada regra é uma pergunta objetiva, como: este log recebe um CPF sem máscara? Terceiro, escreve um laudo com o arquivo, a linha, a regra, a base legal e o trecho já mascarado. E, no quarto passo, uma pessoa lê o laudo e decide. É o detector do primeiro minuto: ele apita, mas quem cava e decide é a pessoa.

## O exemplo foi montado para mostrar três riscos comuns  ·  p. 28 · 11:08–11:51 (43 s)

Antes do exemplo, por que ele é assim, e não outro. Montei um cadastro fictício de clientes, com uma análise de crédito: uma situação comum em lojas, bancos e fintechs. Em catorze linhas, ele reúne três riscos frequentes. Um dado pessoal gravado no log. Uma chave de pseudonimização escrita no código. E uma decisão de crédito automática, sem revisão humana. Os dois primeiros são riscos de privacidade, e o terceiro é um risco ético. Cada um corresponde a um artigo da LGPD e a uma regra concreta da PSE Suite, que pode ser aberta e conferida no repositório. Os dados são fictícios, e o código fica disponível para qualquer pessoa repetir o teste.

## A régua lê o que o código faz, não as palavras  ·  p. 29 · 11:51–12:27 (36 s)

Agora sim, o exemplo, rodado de verdade. Este é o código analisado. Na linha quatro, uma chave de pseudonimização está escrita no próprio código: quem lê o repositório consegue reidentificar as pessoas. Na linha sete, o log registra o CPF sem máscara. A regra não procura a palavra CPF: ela verifica o que a chamada de log recebe. Se o valor passar por uma função de mascaramento, não há alerta. Na linha dez, uma função nega crédito de forma totalmente automática. E o comentário prometendo revisão humana não conta: só conta uma chamada que realmente executa.

## Corrigido o código, os três apitos críticos somem  ·  p. 30 · 12:27–13:16 (49 s)

Este é o trecho real do laudo, gerado em dois centésimos de segundo. É isso que a revisora passaria a receber: a regra, a severidade, o arquivo, a linha, a base legal e uma recomendação. Na primeira execução, três achados críticos, e o pipeline seria bloqueado. Corrigi o código: a chave foi para uma variável de ambiente, o CPF passou a ser mascarado, e a recusa de crédito foi enviada para revisão humana. Na segunda execução, os três achados críticos desapareceram. Mas a ferramenta continua apontando que não encontrou o catálogo de dados nem o modelo de consentimento. Isso não é acusação: esses documentos podem existir fora do repositório. É a triagem humana que decide. Repare, no fim do laudo, no bloco de identificação. Ele é o próximo assunto.

## Cada laudo carrega a impressão digital da régua  ·  p. 31 · 13:16–14:04 (49 s)

Esse bloco é o que torna o laudo rastreável: a quíntupla de proveniência. Ela registra o nome da suíte, a versão, o commit analisado, que é uma fotografia do código naquele instante, o hash do catálogo e a versão do formato do laudo. O hash funciona como a impressão digital da régua: se a versão é a mesma e o hash muda, a régua mudou. Na autoprova, cinquenta e oito mutações canônicas, com zero falhas; e, na versão zero ponto vinte usada no corpus, oitocentos e nove testes aprovados e dez pulados. Há uma pendência que declaro: o corpus usou a versão zero ponto vinte, mas as tags públicas no GitHub chegam só à zero ponto três. Antes da operação, isso deve ser resolvido: publicando a tag, ou adotando commit, hash e manifesto como identificação oficial.

## O detector não alcança produção, pessoas ou contratos  ·  p. 32 · 14:04–14:38 (34 s)

Para fechar esta parte, o limite do detector, que também é parte da solução. Dentro do alcance está o conteúdo versionado: código, configuração, dependências, pipelines e documentação. Fora dele estão a produção, os sistemas a jusante, os processos, as pessoas e os contratos. Por isso, o piloto não é auditoria, selo, parecer jurídico, pentest nem prova de conformidade. Um exemplo concreto: sem observar os sistemas a jusante, afirmar que a revogação de consentimento é efetiva seria produzir aparência de cobertura, e não evidência.

## Do apito ao controle do auditor  ·  p. 33 · 14:38–15:24 (45 s)

Para quem serve o laudo? Para três públicos. Quem desenvolve vê o apito no próprio pull request. A revisora de privacidade recebe a evidência em vez de procurá-la. E o auditor? Ele não fala em P-01: fala em controle. Por isso, a régua fica neutra, e a tradução é feita fora dela, no common-controls, que já tem um piloto: vinte controles comuns e perfis para ISO 27001, ISO 27701, NIST e LGPD. Aqui estão os três checks do exemplo. É um mapeamento sugerido, a validar: o check prova só a parte técnica do controle, e o auditor ganha um ponto de partida para conferir, não um veredito. E, quando a norma muda, troca-se o mapeamento, não a régua.

### ▣ Parte 2: regras fixas, um exemplo real e limites claros  ·  p. 34 · 15:24–15:35 (12 s)

Resumindo, a segunda coluna: regras fixas, um exemplo que funciona, e limites declarados. Mas o exemplo foi montado. Funciona em repositórios reais?


---

# PARTE 3 — Funciona de verdade?  ·  p. 35 · 15:35–15:49 (13 s)

Parte três, a terceira coluna do quadro: funciona de verdade? Três perguntas: o detector apita quando deve? Como se comporta em repositórios reais? E o que a pessoa faz com o apito?

## O detector achou 7 de 8 problemas plantados de propósito  ·  p. 36 · 15:49–16:37 (48 s)

A primeira pergunta: o detector apita quando deve? É como testar um detector de fumaça apertando o botão de teste: plantamos o problema e vemos se ele acha. Os problemas foram plantados em cópias descartáveis do FastETL, um projeto público que apresento em seguida. O registro completo está no repositório do TPF. Um CPF fictício dentro de um log foi detectado como crítico, na linha exata. Uma credencial fictícia também, assim como um serviço de terceiro inventado e um hash de CPF tratado como anônimo. E um arquivo compactado, que a ferramenta não lê, foi declarado fora de alcance, em vez de ela fingir que o leu. Sete das oito mutações foram detectadas exatamente como projetado; na oitava, a causa foi rastreada e documentada.

## Três repositórios públicos, escolhidos por critério  ·  p. 37 · 16:37–17:27 (50 s)

De onde vêm os repositórios reais, e por que estes? O alvo A é a API do Programa de Gestão, usada no teletrabalho do governo federal: representa sistemas que recebem e devolvem dados por uma API. O alvo B é o FastETL, um conjunto de plugins de pipelines de dados, mantido pelo Ministério da Gestão e Inovação: representa sistemas que movem dados entre bancos e planilhas. O alvo C é o LlamaFactory, um framework popular de ajuste fino de modelos de linguagem. Ele entrou porque os dois primeiros não têm inteligência artificial, e, sem ele, as regras de ética não seriam testadas. Todos são públicos, em Python, analisáveis sem executar nada, e fixados em um commit. E a escolha foi registrada antes da execução, nunca por parecer ter mais falhas.

## A régua se adapta ao perfil de cada repositório  ·  p. 38 · 17:27–18:05 (38 s)

Com a mesma régua congelada, o que aconteceu com os cinquenta e oito checks em cada um? Cada barra mostra o que aconteceu com os cinquenta e oito checks. Na API e no pipeline, dezoito checks executaram; os demais foram marcados como não aplicáveis ou dependentes de contexto, sempre com o motivo. No framework de IA, a guarda de ética se abriu sozinha, e vinte e cinco checks executaram, sem nenhuma mudança na suíte. A régua se adapta ao perfil do repositório. Cada execução levou entre dois e trinta e dois segundos. E os números não são ranking: mostram a aplicabilidade e os limites do instrumento.

## Metade dos apitos eram tampinhas: a pessoa decide  ·  p. 39 · 18:05–18:55 (49 s)

A terceira pergunta: o que a pessoa faz com o apito? Um caso real, no FastETL. No alvo B, a mesma regra, a que procura serviços de terceiros sem registro, apontou quatro trechos. Em três, a revisão confirmou integrações reais: autenticação e API de nuvem, e uma API de planilhas. Tesouros. No quarto, o endereço era só o link do próprio projeto na identificação do cliente HTTP: um alarme falso. Uma tampinha. E uma senha em um arquivo de testes foi rebaixada pela própria suíte para severidade média, com a dúvida registrada. No corpus inteiro, dezessete dos trinta e três achados foram classificados como possíveis alarmes falsos. A ferramenta encontra; a pessoa, com contexto, decide.

## A triagem: cinco estados e um prazo de cinco dias úteis  ·  p. 40 · 18:55–19:32 (37 s)

Para que essa decisão seja consistente, a triagem segue um processo. Cada apito termina em um de cinco estados: confirmado no escopo, possível falso positivo, ausência de evidência, dependente de contexto, ou fora de alcance. E há um prazo: cinco dias úteis. Se ele vence, o achado é escalonado ao responsável. É a meta de noventa por cento no prazo, desenhada dentro do processo. Se houver uma frase para levar desta apresentação, é esta. <pausa> Ausência de evidência não é evidência de ausência. O detector que não apita não prova que a praia está vazia.

### ▣ Parte 3: funciona, se adapta, e precisa de gente  ·  p. 41 · 19:32–19:44 (12 s)

Resumindo, a terceira coluna: o detector acha o que foi plantado, se adapta a cada repositório, e metade dos apitos precisou de uma pessoa. Agora, como colocar isso para rodar?


---

# PARTE 4 — Como implantar?  ·  p. 42 · 19:44–19:54 (10 s)

Parte quatro, a quarta coluna do quadro: como implantar? Em três passos: onde e quando roda, como medir e proteger, e quanto custa.

## O processo: preparar, gerar evidência, tratar e aprender  ·  p. 43 · 19:54–20:20 (26 s)

Como isso roda no dia a dia? O processo tem começo, meio e fim. No começo, a régua é fixada, sem bloquear nada. No meio, a cada mudança, entra o código, sai o laudo, e a pessoa decide. No fim, exceções, calibração e tradução para o auditor. Na fase de observação do piloto, o caminho de bloqueio fica desligado: o laudo informa, mas não trava o merge.

## Exceção com prazo: quando vence, trava  ·  p. 44 · 20:20–21:30 (69 s)

Um caso real mostra a regra funcionando. Pense no bilhete de saída da escola: a coordenação dá um bilhete com validade; o porteiro só deixa passar com bilhete válido e carimbado pela coordenação, e o aluno não pode carimbar o próprio. Venceu, a porta fecha sozinha; para reabrir, pede de novo, explica o motivo e recebe um bilhete novo. Em agosto de dois mil e vinte e seis, duas lacunas de proteção viraram exceção, com prazo até três de novembro: com um único responsável, não há segunda pessoa para revisar. O prazo venceu sem decisão. No dia quatro, o fiscal independente passou a reprovar; no dia sete, a autorização expirou, e a esteira travou. Nada foi liberado por esquecimento. Pode passar? Só com a exceção no prazo e a autorização válida, dada por quem fiscaliza; escrita pelo dono, ou por uma IA, ela seria acusada. Em dois de dezembro, as exceções foram redecididas por escrito, com nova data, e a autorização voltou. Nada foi apagado. Ninguém, nem o autor, libera sem a autoridade independente. E a segunda revisão segue como risco aceito, com data.

> *Nota do apresentador (não falada):* Na norma: segregação de funções (27002, 5.3) e tratamento de riscos (27701, 6.1.3).

## Quatro fases em doze semanas, sem bloquear ninguém  ·  p. 45 · 21:30–21:38 (8 s)

São quatro fases, em doze semanas: preparar, integrar, calibrar e consolidar, sempre sem bloquear merges.

## Medimos a prática, não a segurança do sistema  ·  p. 46 · 21:38–22:07 (29 s)

Como saber se o piloto está funcionando? Medindo a prática, e não a segurança do sistema. A primeira meta é de rastreabilidade: cem por cento das execuções com a impressão digital completa. A segunda é de triagem no prazo: noventa por cento, com a primeira triagem em até cinco dias úteis. A cobertura nunca será apresentada como percentual de conformidade. E a avaliação final leva a uma de três decisões: Go, No-Go, ou Go condicionado.

## Cada risco conhecido tem uma resposta  ·  p. 47 · 22:07–22:27 (21 s)

Cada risco conhecido tem uma resposta. Começar só observando, para não bloquear merges; sanitizar os laudos; tratar os falsos positivos na triagem; congelar a régua contra a deriva de versão; repetir a delimitação, para não ser lido como selo; e resolver a divergência de release antes de institucionalizar o piloto.

## O piloto custa cerca de R$ 9.600, a recalibrar  ·  p. 48 · 22:27–23:02 (35 s)

Quanto custa? Um cenário ilustrativo. Implantação: trinta e duas horas, a cento e oitenta reais por hora: cinco mil, setecentos e sessenta reais. Triagem: seis horas por mês, por três meses: três mil, duzentos e quarenta. E seiscentos reais de reserva para CI e armazenamento. Licença zero, por ser open source. Total: nove mil e seiscentos reais. A recalibrar para o repositório-piloto, porque o custo real está na preparação e na triagem humana, não na execução, que leva segundos.

### ▣ Parte 4: roda na esteira, é medido, e custa pouco  ·  p. 49 · 23:02–23:11 (9 s)

Resumindo, a quarta coluna: roda na esteira, é medido, e custa pouco. Resta o que esperar, e o que peço.


---

# PARTE 5 — O que esperar e o que peço?  ·  p. 50 · 23:11–23:18 (7 s)

Parte cinco, a quinta coluna do quadro: o que esperar, as fontes, e o meu pedido.

## O resultado é uma prática, não um selo de conformidade  ·  p. 51 · 23:18–23:30 (12 s)

O resultado esperado não é um selo: é uma prática reproduzível, com laudos rastreáveis, limites explícitos, triagem documentada, indicadores e uma decisão fundamentada.

## Depois do piloto, cada passo depende de evidência  ·  p. 52 · 23:30–23:53 (23 s)

Depois do piloto, a expansão depende de evidência. No curto prazo, consolidar a operação. No médio prazo, os perfis de tradução para ISO e NIST, mantidos fora da régua, que já estão em piloto. No longo prazo, formatos-padrão: SARIF no pull request, que já existe, e OSCAL para o auditor, em piloto, com integração às ferramentas de GRC.

## As fontes: lei, Privacy by Design, OWASP e os repositórios  ·  p. 53 · 23:53–24:07 (14 s)

As fontes: a LGPD e o regulamento europeu, o Privacy by Design, os dois repositórios, e a OWASP, já citada em seis checks do catálogo. ISO e NIST entram por mapeamento externo, a validar.

## De volta ao quadro: agora completo e demonstrado  ·  p. 54 · 24:07–24:49 (43 s)

Voltamos ao quadro do início, agora com cada coluna demonstrada. Com o piloto, a revisora deixa de procurar em seis lugares: recebe um laudo rastreável, com os indícios, os limites e o estado de cada achado. A contribuição não é transformar análise estática em selo de conformidade. É reduzir a opacidade: mostrar onde o detector apitou, onde não pôde decidir, e onde não alcança. Por isso, como prometi no início, peço três decisões. Validar esta proposta de Projeto Técnico. Regularizar a rastreabilidade do release antes da operação. E aprovar a seleção do repositório-piloto, para que as doze semanas comecem. <pausa> Obrigado.


---

**Total:** 24:49 (24.83 min) · **páginas:** 54

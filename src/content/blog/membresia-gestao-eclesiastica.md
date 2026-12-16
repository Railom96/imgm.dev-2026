---
title: 'Membresia: tecnologia a serviço da gestão eclesiástica'
description: 'Membresia: gestão eclesiástica integrada com secretaria, tesouraria e tarefas. Conheça os cuidados com segurança, LGPD e auditoria.'
pubDate: '2026-12-16'
updatedDate: '2026-12-16'
heroImage: '../../assets/membresia-cover.png'
tags: ['Membresia', 'Gestão eclesiástica', 'Segurança', 'Desenvolvimento']
category: 'Projetos'
---

Uma secretaria precisa conseguir responder a perguntas simples: qual cadastro está atualizado? Quem pode alterar uma informação? Como a próxima gestão vai encontrar o histórico da igreja?

Quando as respostas dependem de várias planilhas, documentos físicos e da memória de uma única pessoa, a rotina fica mais difícil. Desenvolvi o **Membresia**, pela **Linka Projects**, para ajudar a transformar esse trabalho em uma administração mais organizada. A **IEADSAN** é a primeira igreja a utilizar a plataforma, publicada em produção em dezembro de 2026.

**Membresia — Tecnologia a serviço da igreja.** Uma plataforma integrada que reúne secretaria, tesouraria e organização administrativa, com foco em segurança, privacidade e transparência. Mais organização para a administração e mais tempo para cuidar de pessoas.

Minha vivência na secretaria se combina à experiência profissional com tecnologia e gestão de identidades e acessos (IAM). Essa perspectiva orientou decisões sobre contas individuais, permissões e responsabilização. O produto se apoia em cinco pilares: segurança da informação, apoio à adequação à LGPD, rastreabilidade, gestão integrada e continuidade administrativa.

## O problema por trás do projeto

Planilhas são úteis, mas sua multiplicação cria versões concorrentes. Um telefone muda em um arquivo e continua antigo em outro; um cadastro é repetido; uma troca de secretaria interrompe o acesso ao histórico. Compartilhar um documento inteiro também pode dar a alguém mais acesso do que seu trabalho exige.

O Membresia nasceu de uma necessidade concreta da secretaria da igreja da qual faço parte. O desafio foi reunir informações e rotinas em uma aplicação web, com contas individuais e responsabilidades definidas. A tecnologia serve a esse propósito: facilitar o trabalho de quem cuida da administração, sem perder de vista as pessoas representadas em cada registro.

## Conhecendo o Membresia

Os recursos abaixo estão implementados na versão 1.0.1 implantada. Isso descreve a disponibilidade do software; não significa que todas as rotinas já tenham sido homologadas pelos usuários em seu trabalho diário.


<figure>
<a href="/images/membresia/dashboard.webp" target="_blank" rel="noopener" aria-label="Ampliar: Painel semanal com indicadores e blocos de aniversários e eventos"><img src="/images/membresia/dashboard.webp" alt="Painel semanal com indicadores e blocos de aniversários e eventos" loading="lazy" decoding="async" style="width:100%;height:auto" /></a>
<figcaption>Dashboard administrativo: visão da semana, membros ativos, aniversários, eventos e tarefas. Captura fornecida pelo autor em 16/12/2026. Clique na imagem para ampliar.</figcaption>
</figure>

### Cadastro e histórico dos membros

A plataforma permite cadastrar, buscar e atualizar membros, consultar uma ficha com informações cadastrais e eclesiásticas e realizar exclusão lógica. A consulta centralizada reduz a necessidade de procurar dados em arquivos separados.

Para a transição das planilhas, existe importação CSV com validação de campos e verificação de duplicidade de CPF e número no rol. A operação é transacional: se uma linha for inválida, o arquivo não é parcialmente gravado. Isso ajuda a evitar uma migração incompleta e difícil de conferir.

Também é possível emitir e imprimir carteirinhas com fotografia protegida por controle de acesso. A proposta é apoiar uma necessidade prática da secretaria, mantendo a foto vinculada ao cadastro.


<figure>
<a href="/images/membresia/membros.webp" target="_blank" rel="noopener" aria-label="Ampliar: Lista de membros vazia com busca e importação CSV"><img src="/images/membresia/membros.webp" alt="Lista de membros vazia com busca e importação CSV" loading="lazy" decoding="async" style="width:100%;height:auto" /></a>
<figcaption>A secretaria concentra pesquisa, cadastro e importação de membros em uma mesma área. Clique na imagem para ampliar.</figcaption>
</figure>

<figure>
<a href="/images/membresia/cadastro-membro.webp" target="_blank" rel="noopener" aria-label="Ampliar: Parte inicial do formulário de cadastro de membro sem dados preenchidos"><img src="/images/membresia/cadastro-membro.webp" alt="Parte inicial do formulário de cadastro de membro sem dados preenchidos" loading="lazy" decoding="async" style="width:100%;height:auto" /></a>
<figcaption>O cadastro organiza identificação, congregação, cargo e situação. Recorte da captura original, sem a barra do sistema operacional. Clique na imagem para ampliar.</figcaption>
</figure>

### Visão da semana, calendário e tarefas

O painel reúne aniversariantes, eventos e tarefas da semana. Um calendário mensal navegável apresenta eventos, enquanto o quadro Kanban permite criar, editar e movimentar tarefas. Esses recursos ajudam a tornar visíveis os compromissos e o andamento do trabalho administrativo.

Os eventos podem registrar categoria, departamento, responsável, local, início, término e situação. Esses campos ajudam a contextualizar cultos, reuniões e outros compromissos. No Kanban, prioridades, responsáveis e prazos ajudam a distribuir e acompanhar tarefas.

<figure>
<a href="/images/membresia/novo-evento.webp" target="_blank" rel="noopener" aria-label="Ampliar: Formulário vazio para cadastrar evento com categoria, local e responsável"><img src="/images/membresia/novo-evento.webp" alt="Formulário vazio para cadastrar evento com categoria, local e responsável" loading="lazy" decoding="async" style="width:100%;height:auto" /></a>
<figcaption>Cadastro de evento: informações organizadas para apoiar o planejamento. Clique na imagem para ampliar.</figcaption>
</figure>

<figure>
<a href="/images/membresia/calendario.webp" target="_blank" rel="noopener" aria-label="Ampliar: Tela do calendário de dezembro de 2026 sem eventos"><img src="/images/membresia/calendario.webp" alt="Tela do calendário de dezembro de 2026 sem eventos" loading="lazy" decoding="async" style="width:100%;height:auto" /></a>
<figcaption>Navegação mensal do calendário. A captura mostra o estado sem eventos, sem simulação de programação. Clique na imagem para ampliar.</figcaption>
</figure>

### Organização financeira

O módulo financeiro reúne contas, categorias, ofertas, dízimos, saídas, estornos e despesas recorrentes, além de exportação CSV. Organizar esses registros em um fluxo comum facilita a consulta e a conferência pela equipe autorizada. O sistema apoia a administração financeira; a responsabilidade pela conferência e pelos procedimentos contábeis continua com a igreja e seus profissionais.

O painel financeiro apresenta saldo consolidado, entradas, saídas e resultado do mês, saldos por conta e próximos vencimentos. Contas e categorias organizam os lançamentos; despesas recorrentes apoiam o acompanhamento de compromissos repetidos.

<figure>
<a href="/images/membresia/financeiro.webp" target="_blank" rel="noopener" aria-label="Ampliar: Painel financeiro com valores zerados e sem lançamentos"><img src="/images/membresia/financeiro.webp" alt="Painel financeiro com valores zerados e sem lançamentos" loading="lazy" decoding="async" style="width:100%;height:auto" /></a>
<figcaption>Tesouraria: visão de saldos, resultado mensal, vencimentos e histórico. Os valores exibidos estão zerados. Clique na imagem para ampliar.</figcaption>
</figure>

### Usuários e responsabilidades

As funções de Administrador, Secretaria e Tesouraria podem ser combinadas conforme as responsabilidades de cada pessoa. A administração de usuários e a trilha de auditoria ajudam a acompanhar acessos e operações sem depender de uma senha compartilhada.


<figure>
<a href="/images/membresia/autenticacao.webp" target="_blank" rel="noopener" aria-label="Ampliar: Tela de autenticação com e-mail e senha vazios"><img src="/images/membresia/autenticacao.webp" alt="Tela de autenticação com e-mail e senha vazios" loading="lazy" decoding="async" style="width:100%;height:auto" /></a>
<figcaption>Contas individuais sustentam o controle de acesso e a identificação do responsável pelas operações. Clique na imagem para ampliar.</figcaption>
</figure>

## Segurança e privacidade desde a concepção

Um cadastro eclesiástico exige cuidado: além de identificação e contato, pode revelar vínculo religioso. Por isso, segurança precisa fazer parte da rotina e da implementação.

O Membresia utiliza autenticação com sessões revogáveis, senhas protegidas por hash e troca obrigatória de senhas temporárias. Há controles contra tentativas abusivas de autenticação, proteção de cookies de sessão e verificações contra requisições indevidas.

As permissões são verificadas no servidor. Os perfis permitem distribuir responsabilidades segundo o princípio do menor privilégio: cada pessoa deve receber o acesso necessário para sua função. A auditoria oferece rastreabilidade de operações; na importação de membros, por exemplo, registra a quantidade importada sem incluir CPF ou RG no evento de auditoria.

A implantação foi validada com HTTPS, banco de dados sem exposição pública e credenciais de banco com privilégios restritos. Os registros operacionais também documentam backups criptografados, cópia independente e restauração em ambiente isolado. Esses cuidados tornam a recuperação verificável, mas exigem acompanhamento contínuo: a cópia externa depende da disponibilidade do equipamento responsável por recebê-la.

Nenhum mecanismo isolado elimina riscos. Contas individuais, revisão de permissões, atualização do ambiente e minimização de dados continuam essenciais. A orientação operacional é não registrar informações íntimas, médicas ou de aconselhamento pastoral em observações. Esses controles demonstram cuidado com privacidade, sem constituir uma declaração de conformidade integral com a LGPD.

O bloqueio de uma conta e a alteração de suas funções revogam sessões anteriores. Isso ajuda a retirar acessos quando as responsabilidades mudam. As entradas são validadas no servidor, e os controles de autorização não dependem apenas do que aparece na tela. Os registros de implantação documentam monitoramento e atualização do ambiente, além de backups automatizados; a continuidade desses cuidados exige operação acompanhada.

## LGPD para igrejas: controles e responsabilidades

A LGPD alcança registros digitais e físicos. Vínculo religioso e informações de saúde merecem especial atenção por sua natureza sensível. Planilhas descentralizadas, computadores pessoais, mensagens, compartilhamento indiscriminado, senhas coletivas e papéis sem controle dificultam limitar acessos, localizar cópias e recuperar informações.

O Membresia apoia uma administração mais cuidadosa por meio de perfis, validação no servidor, contas individuais, auditoria e recuperação por backups. Essa abordagem aproxima as decisões de desenvolvimento de Privacy by Design e Security by Design: considerar privacidade e segurança desde a concepção, sem atribuir ao produto uma certificação.

Minimização também exige escolhas da igreja: a existência de um campo não torna seu preenchimento necessário. Colete apenas informações justificadas para a finalidade. Perfis permitem separar secretaria e tesouraria, mas funções combinadas precisam de revisão; o modelo atual é global, e a segregação por congregação permanece planejada.

HTTPS protege o trânsito e os backups são criptografados. Isso não comprova criptografia de todos os dados em repouso no banco ativo. A exclusão lógica preserva registros e não equivale à eliminação definitiva. Não foi identificado um fluxo completo de retenção automática ou um portal para exercício de direitos: a igreja precisa definir prazos, responsáveis e procedimentos para receber e atender solicitações.

Na [Lei nº 13.709/2018, em sua fonte oficial](https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm), o art. 5º define dados pessoais e sensíveis; o art. 6º orienta finalidade, necessidade e prevenção; o art. 11 estabelece hipóteses para tratar dados sensíveis. Os arts. 18, 37 e 46 tratam, respectivamente, de direitos dos titulares, registros das operações de tratamento e medidas de segurança. Cabe à igreja definir bases legais e processos adequados. Uma trilha técnica não substitui o registro legal das atividades de tratamento, e o software não garante conformidade integral.

## Auditoria, transparência e rastreabilidade

A trilha de auditoria registra usuário responsável, data e horário, ação, tipo de entidade, identificador do registro afetado e resumo. O código contém registros para criação, atualização e exclusão lógica de membros, importações, eventos e tarefas, criação de usuários, bloqueios, alterações de funções e operações de senha. Entrada e saída autenticadas também geram eventos; isso não significa registrar toda tentativa de login malsucedida na mesma trilha.

Na tesouraria, criação e estorno de lançamentos e operações de contas, categorias e despesas recorrentes possuem chamadas de auditoria. O histórico financeiro permite consultar lançamentos com filtros; a trilha administrativa contextualiza ações de usuários; logs técnicos servem ao diagnóstico do serviço. São instrumentos diferentes e complementares.

A consulta administrativa apresenta os 20 eventos mais recentes e exige perfil de administrador. Não foi encontrada interface para editar a trilha. Isso não constitui garantia de imutabilidade contra administradores do banco. O modelo registra resumos e não guarda, de forma geral, valores anteriores e posteriores de cada campo; algumas operações também não gravam a alteração e a auditoria na mesma transação. Portanto, a trilha não deve ser apresentada como um registro forense completo ou infalível.

**Exemplo hipotético:** ao investigar uma inconsistência cadastral, o administrador pode identificar a ação registrada, seu horário e responsável para orientar a conferência. Não poderá pressupor que a trilha reconstrua cada valor antigo. Essa rastreabilidade apoia prestação de contas, responsabilização individual e continuidade entre gestões, em conjunto com procedimentos de conferência.

## Arquitetura e tecnologias

A aplicação utiliza **Next.js e React**, executados em **Node.js**, com **PostgreSQL** para persistência e **Prisma** para acesso aos dados e migrações. A validação de entradas utiliza Zod. A implantação é organizada com contêineres e proxy HTTPS.

Em termos simplificados, o navegador se comunica por HTTPS com a aplicação; o servidor autentica a pessoa, verifica suas permissões e acessa o banco privado. O navegador não recebe acesso direto ao banco.

Essa organização concentra as regras no servidor e mantém as alterações de estrutura do banco versionadas. Contêineres ajudam a reproduzir a execução, enquanto as migrações tornam as mudanças explícitas. A arquitetura oferece uma base para manutenção e evolução; capacidade de crescimento deve ser avaliada com medições e testes conforme o uso aumentar.

## Do desenvolvimento à produção

O caminho envolveu implementar as rotinas, revisar permissões, preparar a infraestrutura e validar a aplicação antes da abertura pública. O histórico do projeto registra testes automatizados, verificações com banco de dados, testes de fluxos de acesso e ensaios de recuperação.

A publicação incluiu validação de certificados, redirecionamento para HTTPS, disponibilidade da aplicação e comunicação com o banco. O proprietário confirmou a troca da senha inicial e o fluxo de sair e entrar novamente em produção.

A entrada em operação começou com um cenário de poucos usuários. A validação em aparelho móvel físico e a conferência da exportação CSV pela secretaria ficaram pendentes nos registros de encerramento. Explicitar essas etapas faz parte de tratar a implantação como um processo acompanhado, sem confundir teste técnico com aceitação humana.

## O que muda para a igreja

Centralizar cadastros, tarefas e registros financeiros pode reduzir buscas manuais e inconsistências entre arquivos. Perfis de acesso dão maior controle sobre quem consulta e altera informações. Rotinas documentadas e dados organizados ajudam a preservar a memória institucional quando pessoas e gestões mudam.

Esses são benefícios esperados da organização proporcionada pela plataforma, sem uma promessa de economia mensurada. O resultado depende também da qualidade dos dados, da capacitação das equipes e da adoção de procedimentos consistentes.

## O futuro do Membresia

O calendário mensal já faz parte da versão implantada. A **ampliação da agenda e do calendário eclesiástico** está documentada no planejamento da Fase 2 e ainda não deve ser entendida como funcionalidade entregue. A evolução depende do detalhamento das necessidades e da avaliação das rotinas reais da igreja.

## Tecnologia a serviço da administração

Construir o Membresia foi conectar desenvolvimento de software a uma necessidade próxima: dar à secretaria uma ferramenta organizada, com responsabilidades claras e cuidado com as informações. O trabalho continua no acompanhamento da operação e na evolução orientada pelo uso.

Se você é pastor, secretário, tesoureiro ou administrador e deseja conhecer o Membresia, entre em contato pelo [e-mail profissional disponível no site](mailto:israelmessias96@gmail.com) ou pelo [LinkedIn](https://www.linkedin.com/in/israelmessias96/). Podemos conversar sobre as necessidades da sua igreja e apresentar a proposta da plataforma.

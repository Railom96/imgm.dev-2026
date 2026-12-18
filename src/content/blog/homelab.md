---
title: 'Meu Homelab em 2026: produtividade, self-hosting e simplificação da infraestrutura'
description: 'A evolução do meu Homelab para o computador principal com Zorin OS, Second Brain e Komga, com persistência local e foco em privacidade.'
pubDate: 'Jul 22 2026'
updatedDate: 'Dec 18 2026'
heroImage: '../../assets/homelab.png'
---

Um Homelab é um ambiente pessoal para aprender, experimentar e hospedar aplicações. Para mim, ele conecta o aprendizado de Linux, infraestrutura e desenvolvimento a necessidades reais: organizar informações, consultar minha biblioteca e manter autonomia sobre os dados.

## A evolução da infraestrutura

O notebook dedicado da configuração anterior foi descontinuado. Agora concentro os serviços no meu computador principal, com Zorin OS. Pi-hole, WireGuard e Nextcloud deixaram de fazer parte dessa estrutura.

O objetivo passou a ser manter soluções úteis no cotidiano. Essa simplificação também traz uma escolha prática: a disponibilidade dos serviços acompanha o funcionamento do computador que uso diariamente.

## Hardware e sistema operacional

A verificação de dezembro de 2026 identificou:

- Zorin OS 18.2, da família Ubuntu;
- AMD Ryzen 5 4600G, com 6 núcleos e 12 threads;
- aproximadamente 16 GB de RAM;
- armazenamento NVMe de aproximadamente 477 GiB para o sistema;
- disco de dados de aproximadamente 932 GiB, formatado em ext4.

As capacidades acima são as reportadas pelo sistema. Identificadores dos discos e endereços da rede foram omitidos.

## Second Brain

O Second Brain é uma aplicação que desenvolvi para reunir organização pessoal e informação em um dashboard local. A base atual utiliza Node.js 22, TypeScript, React, Vite, Tailwind e PostgreSQL. O banco usa uma imagem com pgvector; isso, isoladamente, não significa que a busca semântica esteja ativa.

A aplicação e o PostgreSQL estavam saudáveis no momento da auditoria. O código implementa dashboard administrativo, histórico de relatórios, API de recebimento de relatórios e um modo de exibição contínua em `/display`.

As integrações implementadas incluem Gmail e Google Calendar em modo de leitura, clima com Open-Meteo e cotações com AwesomeAPI. Há importação de notificações de tarefas do ChatGPT recebidas por e-mail. Isso depende do conteúdo disponível na notificação e não garante recuperar o relatório completo. A existência dessas integrações no código não comprova que todas tenham sincronizado com sucesso nesta auditoria.

O modo de exibição foi projetado para mostrar resumos, como horários ocupados e contagens, sem apresentar o conteúdo completo das mensagens. Ainda assim, deve ser tratado como uma página acessível aos dispositivos que alcançam o serviço. A área administrativa exige autenticação; o projeto documenta sessões HttpOnly e SameSite, proteção da API por chave e sanitização de Markdown.

O Compose separa a rede interna do banco da rede de serviços e não publica uma porta do PostgreSQL no host. Os dados do banco ficam em volume Docker; o arquivo pessoal usa uma montagem separada. Uma etapa de pré-verificação impede a inicialização quando o armazenamento esperado não está disponível.

Existem scripts para backup criptografado do PostgreSQL e teste de restauração em ambiente temporário. A auditoria desta atualização não executou uma restauração nem confirmou um agendamento recorrente desses scripts. Worker, Telegram e Ollama pertencem a etapas anteriores do projeto e não estão ativos no Compose atual.

O ganho de produtividade está em reduzir a dispersão entre fontes. Os próximos passos são validar as integrações em uso, revisar o acesso ao painel e comprovar periodicamente a recuperação dos dados.

## Komga

O Komga organiza minha biblioteca pessoal de livros, mangás e quadrinhos. Na auditoria, o container estava ativo com a versão 1.30.3.

A configuração atual separa os dados da aplicação, graváveis, das bibliotecas montadas somente para leitura. O container executa com usuário sem privilégios de administrador, remove capabilities e impede a aquisição de novos privilégios. Sua porta publicada pelo Docker fica em loopback; o acesso por outros dispositivos passa por um intermediário Node no host. Esse serviço verifica a origem da conexão e os cabeçalhos de host e origem, separa acessos de visitante e administrador e filtra rotas. A revisão do código confirma esses mecanismos, mas não substitui testes completos de bloqueio e das permissões das contas.

## Jellyfin

O Jellyfin faz parte do projeto de biblioteca multimídia pessoal e permite organizar e reproduzir conteúdos sob meu controle. A configuração disponível utiliza bibliotecas somente para leitura e diretórios separados para configuração e cache.

É importante registrar o estado observado: o container configurado com a imagem `jellyfin/jellyfin:12.3` estava parado na verificação de dezembro. Portanto, esta atualização não o apresenta como serviço operacional. A imagem configurada também não substitui a confirmação da versão de uma aplicação em execução. Restabelecer e verificar sua operação é um próximo passo, sem alterar as bibliotecas originais.

## Arquitetura atual

O diagrama distingue os serviços ativos da configuração preservada do Jellyfin. Não representa regras de firewall ou acessibilidade externa que não tenham sido comprovadas.

![Arquitetura do Homelab em dezembro de 2026](/images/homelab-2026.svg)

Clientes locais acessam o Second Brain pelo host e os serviços de mídia por um proxy HTTP Node executado como serviço de usuário do systemd. Esse proxy está ativo mesmo com o upstream Jellyfin parado. No Docker Desktop, o Second Brain se conecta ao PostgreSQL pela rede interna; os arquivos persistem em volume e montagem de armazenamento. As integrações externas do dashboard dependem de credenciais privadas. O Komga mantém configuração persistente e lê a biblioteca sem permissão de escrita.

## Segurança e privacidade

Credenciais reais, tokens OAuth, bancos, backups e bibliotecas pessoais não pertencem aos repositórios de reprodução. Os exemplos devem usar caminhos genéricos e variáveis de ambiente, sem identificar a rede doméstica.

As medidas verificadas no Compose incluem separação da rede do banco, persistência explícita e bibliotecas de mídia somente para leitura. No Second Brain, a autenticação e o tratamento de relatórios fazem parte da aplicação. Isso não equivale a uma certificação de segurança: firewall, exposição externa, permissões efetivas e restauração continuam exigindo validação específica.

## Aprendizados e próximos passos

A evolução do Homelab reforçou a importância de observar o ambiente em funcionamento, distinguir configuração de disponibilidade e tratar persistência e recuperação como partes do projeto.

Os próximos passos são validar o acesso dos dispositivos clientes, revisar a proteção das portas no host, testar restaurações e recuperar a operação do Jellyfin. Novas funcionalidades só fazem sentido quando os serviços existentes são úteis, compreensíveis e sustentáveis no dia a dia.

---
title: 'Meu Homelab em 2026: produtividade, privacidade e evolução da infraestrutura'
description: 'Meu estudo de caso de self-hosting com Zorin OS, Second Brain, Komga e Jellyfin: desenvolvimento, persistência, integração de APIs e aprendizados de segurança.'
pubDate: 'Jul 22 2026'
updatedDate: 'Dec 18 2026'
heroImage: '../../assets/homelab.png'
---

Meu Homelab começou como um laboratório para aprender infraestrutura e se tornou parte da minha rotina. Nele, conecto administração de sistemas, desenvolvimento de software e organização pessoal a necessidades concretas: reunir informações, cuidar das minhas bibliotecas digitais e manter autonomia sobre meus dados.

Hoje, considero esse ambiente um estudo de caso em evolução. Este artigo documenta a infraestrutura pessoal que mantenho, as decisões que tomei e os pontos que ainda preciso melhorar. O código e as configurações dos serviços permanecem privados.

## De um computador dedicado ao meu computador principal

Na primeira fase, utilizei um computador dedicado para experimentar vários serviços, incluindo Pi-hole, WireGuard e Nextcloud. Essa estrutura foi descontinuada.

Passei a concentrar os serviços atuais no meu computador principal com Zorin OS. A mudança simplificou a manutenção e me ajudou a priorizar aplicações que utilizo no cotidiano. Também tornou explícita uma limitação: quando desligo ou reinicio o computador, a disponibilidade do Homelab acompanha essa decisão.

## Hardware, sistema operacional e armazenamento

O levantamento de dezembro de 2026 confirmou a seguinte base:

- Zorin OS 18.2;
- AMD Ryzen 5 4600G, com 6 núcleos e 12 threads;
- aproximadamente 16 GB de memória RAM;
- armazenamento NVMe de aproximadamente 477 GiB para o sistema;
- disco de dados de aproximadamente 932 GiB, em ext4.

Essas capacidades são as reportadas pelo sistema. Mantenho os identificadores dos dispositivos, os caminhos particulares e os endereços da rede fora desta documentação.

Uso Docker Desktop e Docker Compose para declarar os serviços, suas dependências, redes e persistência. Essa organização facilita entender onde ficam os dados e quais componentes precisam estar disponíveis antes de iniciar uma aplicação.

## Second Brain: desenvolvimento aplicado à minha produtividade

O Second Brain é a aplicação que desenvolvi para reunir informações e organização pessoal em um dashboard local. É a parte do Homelab em que mais trabalho desenvolvimento de software, modelagem de dados e integração de APIs.

A aplicação utiliza Node.js, TypeScript e PostgreSQL no backend, com React, Vite e Tailwind na interface. A imagem do banco inclui pgvector, mas a presença dessa extensão não significa que a busca semântica esteja ativa na arquitetura atual.

### Dashboard, relatórios e automações

O código implementa um painel administrativo, histórico de relatórios, recebimento de relatórios por API e um modo de exibição contínua. A interface centraliza informações que, de outra forma, ficariam dispersas entre diferentes ferramentas.

As integrações existentes incluem Gmail e Google Calendar com escopos de leitura, previsão do tempo via Open-Meteo e cotações via AwesomeAPI. Também implementei a importação de notificações de tarefas do ChatGPT recebidas por e-mail. Essa automação depende do conteúdo disponível na mensagem: uma notificação incompleta não permite garantir a recuperação do relatório integral.

O backend atualiza caches em intervalos definidos e a interface consulta esses resultados periodicamente. Quando uma fonte falha, o sistema preserva o último resultado e sinaliza desatualização. Isso me permite tratar falhas de integração sem apresentar informação inventada como atual.

A existência dessas funcionalidades no código é verificável. Já a sincronização bem-sucedida de todas as contas externas não foi confirmada nesta revisão. No momento da verificação, a aplicação e o PostgreSQL estavam ativos e saudáveis.

![Tela de autenticação do Second Brain, sem sessão ou dados pessoais](/images/homelab-second-brain.webp)

*Captura real da tela de entrada, em sessão sem autenticação. Não inclui e-mails, calendário ou relatórios pessoais.*

### Dados e privacidade

A área administrativa exige autenticação. O projeto utiliza sessões com atributos HttpOnly e SameSite, chave para recebimento de relatórios pela API e sanitização de Markdown na interface.

O modo de exibição contínua apresenta resumos reduzidos, como horários ocupados e contagens. Ele é acessível sem autenticação aos dispositivos que alcançam o serviço; por isso, considero o controle de acesso à rede parte importante da sua utilização.

O PostgreSQL fica em uma rede Docker interna, sem porta publicada no host. O banco persiste em volume próprio, enquanto o arquivo pessoal utiliza uma montagem separada. Uma pré-verificação de armazenamento condiciona a inicialização à disponibilidade do local esperado.

Worker, Telegram e Ollama pertencem a fases anteriores e não estão ativos no Compose atual. Validar as integrações em uso e comprovar periodicamente a recuperação dos dados fazem parte dos próximos passos.

## Komga: minha biblioteca digital pessoal

Utilizo o Komga para organizar e consultar livros, mangás e quadrinhos. Trata-se de uma aplicação de terceiros; minha contribuição está na integração com o ambiente local, configuração da persistência, permissões e manutenção.

Separo os dados graváveis de configuração da biblioteca de arquivos, montada somente para leitura. Dessa forma, a aplicação pode manter seu catálogo sem receber permissão para modificar os arquivos originais da biblioteca.

O container estava ativo na revisão. Ele executa com usuário sem privilégios administrativos, capabilities removidas e proteção contra aquisição de novos privilégios. O acesso pela rede local passa por um intermediário no host, separado da publicação Docker em loopback.

![Tela de autenticação do Komga sem usuário conectado ou biblioteca visível](/images/homelab-komga.webp)

*Captura real sem autenticação, preservando a privacidade do catálogo e dos usuários.*

## Jellyfin: autonomia sobre minha biblioteca multimídia

O Jellyfin é o componente escolhido para organizar minha biblioteca multimídia e permitir reprodução por diferentes dispositivos clientes. Também é uma aplicação de terceiros, integrada e administrada por mim.

A configuração preservada separa configuração, cache e bibliotecas de mídia. Os arquivos de mídia são montados somente para leitura, mantendo os originais fora do alcance de escrita da aplicação.

Há uma distinção importante entre a arquitetura planejada e o estado observado: o container pessoal do Jellyfin estava parado nesta revisão. Portanto, não apresento sua reprodução ou disponibilidade como validadas. Retomar sua operação exige uma atividade própria de diagnóstico. Não reiniciei o serviço para produzir este artigo e não incluo uma captura que sugira funcionamento atual.

## Arquitetura e operação

![Arquitetura real do Homelab, com serviços ativos, persistência e Jellyfin parado](/images/homelab-2026.svg)

O Second Brain utiliza sua aplicação e o PostgreSQL no Docker Desktop. Os serviços de mídia são acessados por uma camada HTTP em Node.js no host, gerenciada como serviço de usuário do systemd. Essa camada permanece ativa mesmo quando o Jellyfin está parado.

O intermediário verifica a origem da conexão e os cabeçalhos de host e origem, distingue acessos de visitante e administrador e filtra rotas. Esses mecanismos estão presentes no código; isso não substitui uma validação completa de permissões, firewall e possíveis caminhos de acesso.

A persistência fica separada do ciclo de vida dos containers: volume para o banco, diretórios de configuração das aplicações e armazenamento das bibliotecas. Excluir ou recriar um container não deve ser confundido com autorização para remover seus dados persistentes.

### Monitoramento e recuperação

Acompanho o estado dos containers e os health checks existentes do Second Brain e do PostgreSQL. O dashboard também registra falhas e desatualização das fontes. Não descrevo essa combinação como uma plataforma completa de observabilidade.

O Second Brain possui scripts para backup criptografado do PostgreSQL e teste de restauração em ambiente temporário. Nesta revisão, não executei uma restauração nem confirmei um agendamento recorrente. A existência dos scripts não comprova que a recuperação esteja garantida. Testar essa recuperação é uma prioridade operacional.

## Segurança como trabalho contínuo

Minha abordagem combina controle de acesso, separação de redes, persistência explícita, bibliotecas somente para leitura e proteção das credenciais. Os arquivos locais de ambiente dos três projetos têm permissões restritas ao proprietário.

Também utilizo auditoria de dependências e detecção de segredos como apoio à revisão manual. Uma ferramenta não cobre todos os riscos: uma configuração pode não conter uma senha e ainda assim revelar informações pessoais. Por isso, revisei separadamente o conteúdo, as imagens e o diagrama deste artigo.

A revisão identificou dependências que exigem tratamento posterior. Os detalhes e o plano de remediação ficam em relatório privado. Não apliquei atualizações ao ambiente pessoal durante esta atividade e não considero o ambiente livre de vulnerabilidades.

## Aprendizados e próximos passos

Manter esse Homelab me permite exercitar Linux e administração de sistemas, Docker e redes, desenvolvimento de software, integração de APIs, bancos de dados e automação. Ao relacionar auditoria, privacidade e manutenção ao desenvolvimento, também aprofundo práticas de segurança e DevSecOps.

Aprendi a distinguir código implementado de integração validada, container ativo de serviço utilizável e backup disponível de recuperação comprovada. Essas diferenças ajudam a tomar decisões com base no funcionamento real do ambiente.

Meus próximos passos são revisar as dependências em uma atividade separada, testar restaurações, validar o acesso pelos dispositivos clientes e diagnosticar o Jellyfin. O Homelab continua sendo uma infraestrutura pessoal e privada, além de um espaço de aprendizado contínuo e experimentação tecnológica.

<style>
@media (max-width: 600px) {
  article:has(img[src="/images/homelab-2026.svg"]) .title h1 {
    font-size: 2rem;
    line-height: 1.15;
  }
  article:has(img[src="/images/homelab-2026.svg"]) .prose h2 {
    font-size: 1.6rem;
    line-height: 1.25;
  }
}
</style>

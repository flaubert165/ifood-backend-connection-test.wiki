# **Detalhes Solução**

LINK PARA A APLICAÇÃO NO AMAZON AWS:

[http://ec2-52-14-243-141.us-east-2.compute.amazonaws.com:9000/ui](http://ec2-52-14-243-141.us-east-2.compute.amazonaws.com:9000/ui)

APIS e FRONTEND - AMAZON EC2; (no cenário ideal os arquivos estáticos do front end ficariam no AMAZON S3, apenas simplifiquei)
BANCO DE DADOS - AMAZON RDS;

## **Como executar os serviços:**

## No IntelliJ acesse:

1. Ao baixar o código, com o IntelliJ instalado importe o projeto;
1. Acesse Menu "Run" > "Edit Configurations" > "Add New Configuration";
1. Escolha uma aplicação do tipo  "Play2 App";
1. Basta renomear a configuração e na opção "Play2 Module" escolher o "ifood-backend-connection-test";
1. Clique em "OK" para salvar e sair;
1. Para executar com as configurações recém parametrizadas, acesse o Menu "Run" > "Run...", selecione a configuração em questão e o suas APIs serão inicializadas.

**OBS: Para o banco de dados, disponibilizei o script do schema e tabelas em: [flaubert165/ifood-backend-connection-test/tree/master/database](https://github.com/flaubert165/ifood-backend-connection-test/tree/master/database).**

### Tecnologias Utilizadas:

### Back-end

### ARQUITETURA/CAMADAS:

* **business**: Onde estão organizados os serviços (regras de negócio) da minha aplicação;
* **domain.entities**: Onde estão as entidades de domínio da minha aplicação;
* **domain.dto.input**: Onde estão os DTOs(Data Transfer Objects) de entrada (requisições);
* **domain.dto.output**: Onde estão os DTOs(Data Transfer Objects) de saída (respostas); 
* **domain.enums**: Onde estão os Enums;
* **exceptions**: Onde estão as exceptions customizadas;
* **infrastructure**: Componentes de mais baixo nível, por exemplo, minha classe de conexão com o banco de dados e o MqttService, que gerencia todo o fluxo do paho mqtt client e distribuo essas funcionalidades para o resto do sistema;
* **infrastructure.repositories**: Onde estão os repositórios (contratos/interfaces) e o módulo da camada de persistência, onde injeto minhas dependências;
* **presentation**: Todo o fluxo de apresentação está nessa pasta (controllers e seus actions) e o módulo da camada de apresentação, onde injeto minhas dependências;
* **presentation.controllers**: Onde estão os controllers/actions de cada rota;
* **presentation.filters**: Onde está a classe que faz a configuração do CORS;
* **utils**: Onde estão classes/helpers que são úteis a todas as camadas do sistema;
* **conf**: Onde estão meus arquivos de configuração da aplicação (application.conf) e documentação rotas das minhas APIs(routes) e arquivos de internacionalização de mensagens (messages.properties);
* **conf.infrastructure.repositories**: Onde estão Arquivos XML de mapeamento do MyBatis (ORM);

### Linguagem:

1. Java
* Justificativa: Compatibilidade com o Play Framework, também é uma das linguagens que mais domino e a própria é utilizada por vocês até onde sei.

### Restful APIs

1. Play! Framework
* Justificativa: Trabalho com o Play Framework faz algum tempo e acho incrível a flexibilidade dele, me atraiu bastante quando comecei a estudar Scala. O Play! me possibilita programar de forma assíncrona para lídar com a grande massa de dados/requisições (o Play tem seu core assíncrono), é um framework "não-bloqueante" o que funciona como uma luva para arquitetura em micro serviços, nesse caso a interoperabilidade com Java também ajudou na escolha. Todos os benchmarks de velocidade, tem um bom suporte para tratamento de erros, tem ótimo suporte para web sockets dentre outros fatores...

* Ressalva: Para melhorar ainda mais a perfomance das minhas APIs, pensei unir o [gRPC](https://grpc.io/docs/quickstart/java.html) ao Play!,mas preferi não adicionar para não comprometer o tempo.

### Injeção de Dependências:

1. Guice (DI)
* Justificativa: Feito pela Google, sintaxe fácil e já utilizei várias vezes. 

### Autenticação:

1. JWT (Java Web Tokens)
* Justificativa: Padrão quando se fala em autenticação em micro serviços. Mesmo não tendo isolado o servidor de autenticação como recomendam as melhores práticas para arquitetura REST, utilizei da forma mais simples como foi sugerido.

### Programação Reativa

1. RxJava (ReactiveX)
* Justificativa: Foi essencial para trabalhar com as requisições e escutar os canais que passavam pelo broker MQTT. Sou apaixonado por expressões lambda e a possibilidade que elas dão.. 

**Considerações do Back-end**
* KeepAlive no servidor: Tanto no client quanto nas APIs foram configuradas para todas as suas requisições/respostas sejam keep-alive, com o timeout de 2 minutos, conforme requisito, porém não implantei uma task que monitorasse o ping do servidor para o client, apenas o contrário. Poderia também ter usado o [KeepAliveManager.java](https://github.com/grpc/grpc-java/blob/master/core/src/main/java/io/grpc/internal/KeepAliveManager.java) do [gRPC](https://grpc.io/docs/quickstart/java.html) da Google.
PS: ADICIONADO O KEEP ALIVE NO SERVIDOR COM UM OBSERVABLE RXJAVA QUE VERIFICA O QUANTO TEMPO SE PASSOU DESDE A ÚLTIMA REQUISIÇÃO;

* Scheduler para atualizar o Status dinamicamente: Conforme requisito, todos os restaurantes podem agendar indisponibilidade e para atender isso, deveria ter implantado uma task que verificasse a cada x minutos se algum de seus restaurantes havia entrado no horário agendado para atualizar seu status, só após verificação e análise constatei também que deixei de implantar tal funcionalidade. Os status apenas são alterados a cada consulta (no caso de refresh na página ou primeiro acesso) ou em caso de timeout (idle/keep-alive) via broker;

PS: ADICIONADO O KEEP ALIVE NO SERVIDOR COM UM OBSERVABLE RXJAVA QUE VERIFICA A CADA 10 MINUTOS SE EXISTE AGENDAMENTO PARA UM DETERMINADO RESTAURANTE E SE ESTÁ NA HORA DE MUDAR SEU STATUS;

* DDD/TDD: Utilizo TDD em meu desenvolvimento, porém pelo tempo apertado deixei acabei deixando o TDD de lado e perdendo um pouco dos princípios do DDD conforme análise que fiz agora.

### Banco de dados:

1. MyBatis (ORM)
* Justificativa: Mesmo percebendo agora que NÃO utilizei o Apache Ignite, a escolha pelo ORM MyBatis foi proposital, pois ele de seus mapeamentos serem SUPER simples de fazer, existe um projeto de integração com o Apache Ignite que é o [MyBatis Ignite](http://www.mybatis.org/ignite-cache/index.html), vou tentar utilizá-la depois;

1. MySQL
* Justificativa: Pela interoperabilidade com o MyBatis e pelo simples fato de já ter instalado na minha máquina, gostaria de utilizar um banco NoSQL (MongoDB ou o próprio DynamoDB da Amazon) nesse case, porém o tempo apertou.

**OBS: Para o banco de dados, disponibilizei o script do schema e tabelas em: [flaubert165/ifood-backend-connection-test/tree/master/database](https://github.com/flaubert165/ifood-backend-connection-test/tree/master/database).**

### Front-end

1. AngularJS 5
* Justificativa: Escolhi pela fluência que já possuo no framework, reatividade (toda a interface do angular é feita através de Observables), na facilidade e produtividade que o mesmo proporciona.

1. TypeScript
* Justificativa: Interoperabilidade com AngularJS, apenas pelo padrão mesmo.

1. RxJS (ReactiveX)
* Justificativa: Mesma justificativa de utilizar o RxJava.

1. Ng-Idle
* Justificativa: Atender o requisito onde o usuário não interage, monitorando se ele interagiu com o sistema nos últimos dois minutos;

1. Ng-KeepAlive
* Justificativa: Atender o requisito que intercepta possíveis problemas de comunicação, enviando os pings do client para o server. 

**PS: Deveria ter implantado um recurso similar no backend, através de um scheduler para maior confiabilidade, porém o tempo apertou e resolvi apenas implementar via client.**

**Considerações do Front-end**
* Idle/KeepAliveService: Criei o monitoramento de pings e eventos para saber se o usuário interagiu com o sistema nos últimos dois minutos, porém fiz isso de uma forma não adequada por falta de tempo, coloquei o mesmo código em cada componente. Em um outro cenário eu criaria um serviço isolado e reutilizaria o mesmo no appComponent.

* confections/queries: Nomeclatura que uso para organizar a estrutura de meu projeto. Confections = Componentes de criação e atualização de entidades. Queries = Geralmente componentes de listagem e filtragem de registros.

### Infraestrutura

### Broker MQTT (Realtime):

1. RabbitMQ (MQTT)
* Justificativa: Realizar a atualização do painel de restaurantes on/off/indisponiveis de forma REALTIME, onde as requisições via MQTT são bem mais leves que a HTTP, sem sobrecarregar o servidor de APIs com o auxílio da gerencia do broker e também para atender redes de largura da banda limitada e de alta latência que é o caso de nossa telefonia móvel, caso um client mobile precise acessar essas apis e ter o status e atualizações realtime dos restaurantes. Também utilizei para criar um canal que escuta requisições para realizar o logout do usuário, caso receba timeout (idle/keepalive). 

**PS: Poderia ter utilizado mais segurança na configuração do broker utilizando usuário e senha, mas fiz da forma mais simples possível. Também poderia ter utilizado em vários outros pontos da aplicação para melhoria de fluxo, mas como foi proposta, fiz tudo da forma mais simples possível.**

PS: ADICIONEI SEGURANÇA ADICIONAL AO CLIENT MQTT VIA ACESSO COM CREDENCIAIS;

1. Paho MQTT Client
* Justificativa: Cliente mais utilizado no mercado. Possui várias features que facilitam bastante o trabalho.

## RESUMO DA SOLUÇÃO

1. Tela de Login;
* Autenticação do usuário;

1. Tela Home (com duas sessões);

* Sessão do Restaurante - Redireciona para a tela de listagem de agendamentos (histórico), onde o gestor do restaurante pode cadastrar/deletar agendamentos de indisponibilidade;

* Sessão Gerencial - Redireciona para a tela onde são listados todos os usuário, seus status e quantidade de tempo que passaram offline (são ranqueados pelo tempo offline acumulado do que possui menos tempo offline para o que possui mais tempo offline. Quem possui menos tempo encabeça a lista e quem possui mais tempo offline fica no final da lista). Os na medida em que os usuário fazem login/logout ficam on/off, o status vai sendo alterado em realtime através de mensagens trocadas pelo broker, sem necessidade de uma nova requisição via APIs (ou de refresh na página);

## CONSIDERAÇÕES GERAIS

* Ressalva: Para melhorar ainda mais a perfomance das minhas APIs, pensei unir o [gRPC](https://grpc.io/docs/quickstart/java.html) ao Play!,mas preferi não adicionar para não comprometer o tempo.

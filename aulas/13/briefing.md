Briefing para produção audiovisual e de conteúdo
Aula Completa
2026.2



Professor: Luan Tavares Lourenço
Disciplina: Frontend


Aula:
1☐ 2☐ 3☐ 4☐ 5☐ 6☐ 7☐ 8☐ 9☐ 10☐ 11☐ 12☐ 13☒ 14☐ 15☐ 16☐


Título da aula:

Arquitetura Cloud


Opção do TA:  Vídeo ☐Texto ☒

1 - Introdução

Esta é a **última aula** da disciplina, e ela é **diferente das outras**: é uma **resenha**. **Não cai na Prova 2** (a prova é a entrega do projeto em grupo) e não tem código novo. O objetivo é **conversar** sobre o que fica de tudo o que construímos: onde esse sistema vive quando sai do `docker compose` e vai para a **nuvem**, o que acontece quando o uso **cresce**, o que **quebra** primeiro e quanto isso **custa**.

A tese é a mesma da Aula 12: **quem tem o repertório de servidores entende nuvem mais fácil**. Nuvem não é um assunto novo, é **o mesmo desenho com outro endereço**. O que vocês montaram ao longo do semestre já tem todas as peças: um servidor para os estáticos (Nginx), um para a API (Express), um para os túneis (WebSocket), um para o trabalho pesado (worker), um para a IA (MCP), os dados em volta (Postgres, Redis, Elasticsearch, RabbitMQ), duas redes (fronteira e dados) e observabilidade (Prometheus e Grafana). Na nuvem, **cada caixa desse desenho vira um serviço de um provedor**, e as decisões de arquitetura continuam as mesmas.

A aula tem sete movimentos. Primeiro, **o que é nuvem** (e por que ela é "o computador de outra pessoa"). Segundo, o **mapa do `docker-compose` para a nuvem**, peça por peça. Terceiro, as **redes**: fronteira e dados viram sub-redes pública e privada. Quarto, **escalabilidade**, com exemplos do **nosso código**: o que permite ter várias réplicas e o que impede. Quinto, **disponibilidade, falhas e custo**. Sexto, **decisões e custo de reversão**: gerenciado x próprio, *serverless* x container, o risco de ficar preso a um provedor. Sétimo, a **resenha**: perguntas para a turma debater e os próximos passos de carreira.

Alguns conceitos vêm da aula de **Arquitetura de Software de Engenharia de Software** (a escalabilidade vertical e horizontal e o **custo de reversão**). Aqui eles voltam **aplicados ao projeto do curso**.

2 - Nuvem É o Computador de Outra Pessoa

2.1 - O Que É Nuvem

**Nuvem** é usar **computadores de um provedor** (AWS, Google Cloud, Azure...) pela internet, em vez de comprar, instalar e manter os seus. Por baixo, é **servidor, disco e rede em data centers**, como em qualquer outro lugar. O que muda é o **modelo de uso**:

- **Sem capital adiantado**: não se compra hardware, **paga-se pelo uso** (por hora, por requisição, por GB, por token).
- **Em minutos**: criar um servidor, um banco ou uma fila é uma chamada de API.
- **Elástica**: aumenta e diminui conforme a demanda.
- **Você deixa de operar** parte da pilha (energia, rede física, às vezes até o sistema operacional).

Vocês **já usam nuvem** no curso, sem ter dado esse nome: o **site da disciplina** é um conjunto de arquivos num bucket **S3**, entregue por uma distribuição do **CloudFront** (cache espalhado pelo mundo), e publicado com `aws s3 sync` mais uma invalidação de cache. E o `@ia` do chat chama a LLM no **AWS Bedrock**: um **provedor** (Aula 12) é nuvem.

2.2 - Quanto Você Gerencia: IaaS, PaaS, FaaS, SaaS

A nuvem se vende em **camadas**. Quanto mais para baixo, mais você controla (e mais você opera):

| Modelo | O que você recebe | Você cuida de | Exemplo |
| --- | --- | --- | --- |
| **IaaS** | máquina virtual, disco, rede | sistema operacional, runtime, app, atualizações | EC2 |
| **PaaS / containers** | plataforma que roda o seu container | a imagem e o código | ECS com Fargate, Elastic Beanstalk |
| **FaaS (*serverless*)** | roda a **função** quando há requisição | só o código da função | Lambda |
| **SaaS** | o produto pronto | só usar | Gmail, Slack |

**Serverless não é "sem servidor"**: é "sem servidor **para você** operar". Cobra-se por execução, escala a zero e liga sozinho, mas tem **partida a frio** (*cold start*), tempo máximo por execução e menos controle.

2.3 - Responsabilidade Compartilhada

A segurança na nuvem é dividida: o provedor cuida **da** nuvem (data center, hardware, a rede física); **você** cuida do que roda **na** nuvem (suas senhas, suas permissões, seu código, quais portas ficam abertas, quem acessa o banco). Quase todo vazamento de dados em nuvem vem de **configuração do cliente** (um bucket público, um banco com a porta aberta para o mundo), e não de falha do provedor.

2.4 - Regiões e Zonas de Disponibilidade

- **Região**: um conjunto de data centers numa área geográfica (por exemplo, `sa-east-1`, em São Paulo). Escolher a região perto dos usuários **diminui a latência**; e a lei (como a **LGPD**) pode exigir que certos dados **fiquem no país**.
- **Zona de disponibilidade (AZ)**: um data center (ou grupo deles) **isolado** dentro da região. Distribuir o sistema por **mais de uma AZ** é como ele sobrevive à queda de um prédio.
- **CDN (como o CloudFront)**: copia os arquivos para **pontos de presença** espalhados pelo mundo, e o usuário baixa do mais perto.

3 - Do `docker-compose` para a Nuvem

3.1 - O Mapa Peça por Peça

Cada caixa do projeto tem um **equivalente gerenciado**. O que muda é **quem opera**:

| No projeto (`docker-compose`) | Na nuvem (AWS) | O que muda |
| --- | --- | --- |
| Nginx + `public-volume` (estáticos do Vite) | **S3 + CloudFront** | sem servidor para os estáticos; cache nas bordas |
| `nodeweb`, `nodewebsocket`, `nodemcp` | **ECS com Fargate** (containers) ou **Lambda** | você entrega a imagem; o provedor roda e escala |
| `nodeworker` (uma fila por container) | **ECS** ou **Lambda** ligada a uma fila | o escalonamento pode seguir o **tamanho da fila** |
| RabbitMQ | **Amazon MQ** (RabbitMQ gerenciado) ou **SQS** | sem operar o broker |
| Postgres | **RDS** (PostgreSQL) | backup, *failover* e patches pelo provedor |
| Redis | **ElastiCache** | cache gerenciado |
| Elasticsearch | **OpenSearch Service** | cluster gerenciado |
| Prometheus + Grafana | **CloudWatch**, ou Prometheus e Grafana gerenciados | métricas e alarmes prontos |
| `JWT_SECRET` no `.env` | **Secrets Manager** | segredo fora do código e da imagem, com rotação |
| imagens Docker | **ECR** (registro de imagens) | o lugar onde a imagem fica para o ECS buscar |
| `@ia` chamando a LLM | **Bedrock** | já é nuvem hoje |

Repare que **nenhuma decisão de arquitetura mudou**: o websocket continua só distribuindo, o pesado continua indo para o worker pela fila, o banco continua escondido, a regra continua no Service. **A nuvem troca quem opera cada peça, não o desenho.**

3.2 - As Duas Redes Viram Sub-Redes

No projeto, a `edge-network` é a **fronteira** e a `data-network` é a **rede de dados**, e o banco fica **sem `ports:`**. Na nuvem, o mesmo conceito tem nomes de rede de verdade:

| No projeto | Na nuvem | Regra |
| --- | --- | --- |
| `edge-network` (fronteira) | **sub-rede pública** da VPC | aceita tráfego da internet, por um balanceador (ALB) ou CloudFront |
| `data-network` (dados) | **sub-redes privadas** da VPC | **sem rota direta da internet** |
| Nó que está nas duas (ponte) | a aplicação, na sub-rede privada, atrás do balanceador | recebe da fronteira, consulta os dados |
| Banco sem `ports:` | **Security Group** do banco que só aceita o Security Group da aplicação | ninguém de fora, nem o balanceador, fala com o banco |

```text
internet --> [ ALB / CloudFront ]      (sub-rede pública)
                    |
                    v
             [ API · websocket ]       (sub-rede privada · SG: só aceita o ALB)
                    |
                    v
      [ RDS · ElastiCache · OpenSearch ]   (sub-rede privada · SG: só aceita a API)
```

Um **Security Group** é um firewall por recurso, com regras de entrada (quem pode chegar e em qual porta). A regra do banco é **"aceito conexão na porta 5432 apenas de quem estiver no grupo da API"**, e é a tradução direta de "só quem está na `data-network` alcança o banco". **Banco em sub-rede pública com a porta aberta** é a versão em nuvem do `ports: - "5432:5432"` esquecido no compose.

3.3 - O Que Vira Código (IaC)

No `docker-compose.yml`, a infraestrutura **é um arquivo versionado**: `docker compose up` recria tudo. Na nuvem, o equivalente chama-se **IaC** (*Infrastructure as Code*): **Terraform**, **CloudFormation**, **CDK**, **Serverless Framework**. A ideia é a mesma, e a razão também: **o que não está em código não se reproduz**.

Uma história real de um projeto do professor: um recurso criado **à mão no console** do provedor (uma configuração de CORS) foi **apagado por um deploy** que recriou a distribuição, e a produção quebrou ("blocked by CORS policy"). A lição: **configuração feita à mão no console não sobrevive a deploy**. Ou ela vira código, ou alguém precisa lembrar de refazê-la toda vez. E **depois de qualquer deploy, verifica-se de verdade** (testar com o cabeçalho `Origin`), em vez de concluir "no ar" só porque o comando terminou sem erro.

4 - Escalabilidade

4.1 - Vertical e Horizontal

**Escalabilidade** é continuar funcionando bem **quando a carga cresce**. Como vimos em Engenharia de Software (Aula 13), há dois caminhos:

| | Escala vertical | Escala horizontal |
| --- | --- | --- |
| Ideia | um servidor **maior** | **mais** servidores (réplicas) |
| Vantagem | simples, não muda o código | passa do limite de uma máquina |
| Limite | o maior servidor que existe | coordenar as partes |
| Exige | pouca mudança | sistema que **não guarde estado** em uma máquina só |

O maior servidor ainda é **um só**: continua sendo **ponto único de falha**. Por isso a nuvem empurra para o horizontal, com um **balanceador** distribuindo as requisições entre as réplicas. E a pergunta do arquiteto passa a ser: **"o meu sistema aguenta ter duas cópias?"**

4.2 - O Que Já Permite Réplicas no Nosso Projeto

O projeto foi desenhado, **sem a gente dizer**, para tolerar réplicas em vários pontos:

- **JWT em cookie**: a API **não guarda sessão** em memória. Qualquer réplica valida o mesmo cookie com o mesmo `JWT_SECRET`. Se a sessão fosse um objeto na memória de um servidor, o usuário "perderia o login" ao cair na outra réplica.
- **Websocket com exchange *fanout* e fila dinâmica** (Aula 10): cada servidor websocket cria **a sua fila** ligada ao exchange e entrega a mensagem **aos clientes dele**. Por isso um cliente conectado na réplica 1 recebe a mensagem de quem está na réplica 2. **A presença** (quem está online) também **circula pelo exchange**, justamente porque cada réplica só conhece os próprios sockets.
- **Worker com fila**: vários workers podem consumir **a mesma fila**; o RabbitMQ entrega cada mensagem a **um** deles (*consumidores concorrentes*).
- **Dados fora da aplicação**: Postgres, Redis e Elasticsearch são serviços à parte; as réplicas da API só **consultam**.

O experimento da aula (a sala acompanha): subir **duas réplicas do websocket** e ver a mensagem chegando às duas abas.

```bash
# sobe 2 containers do websocket (o alias nodewebsocket_host passa a apontar para os dois)
docker compose up -d --scale nodewebsocket-container=2

# confere as duas réplicas de pé
docker compose ps nodewebsocket-container
```

Se uma aba ficar reconectando ou perder a conexão, **esse é exatamente o ponto da aula**: o Socket.IO começa em *long-polling* e só depois sobe para WebSocket; se as requisições da mesma conexão caírem em réplicas diferentes, a conexão quebra. A solução em produção é **sticky session** (o balanceador manda o mesmo cliente sempre para a mesma réplica) ou forçar o transporte `websocket`. **Escalar tem pegadinhas que só aparecem quando se escala.**

4.3 - O Que Impede: Estado em Memória

Olhe o Event `chat:message` do projeto: o limite de perguntas ao `@ia` (10 por minuto, por IP) é guardado num **`Map` na memória do processo** (`askedByIp`). Com **uma** réplica, funciona. Com **três**, cada réplica tem o **seu** `Map`:

| | 1 réplica | 3 réplicas |
| --- | --- | --- |
| Quem conta | o único `Map` | **três `Map` separados** |
| Limite por IP | 10 por minuto | **até 30 por minuto** (10 em cada réplica) |
| O gasto no Bedrock | controlado | **triplicado, sem aviso** |

A correção é **tirar o estado da memória do processo** e guardá-lo num lugar **compartilhado**: o **Redis**, que o projeto já tem, com um contador por IP e um TTL de 60 segundos. **A regra é a mesma (10 por minuto), mas agora vale para o sistema inteiro.**

Outros estados que impedem escalar, e que aparecem em qualquer projeto:

- **Arquivos em disco local**: as fotos do DW ficam em `storage/users`, dentro de **um** container. A segunda réplica **não as enxerga**. A saída é um armazenamento compartilhado (volume, ou o **S3**).
- **Cache local em memória**: cada réplica tem o seu e eles divergem. A saída é o Redis.
- **Tarefas agendadas dentro da aplicação**: com duas réplicas, a mesma tarefa roda **duas vezes**. A saída é um agendador só, ou um Command disparado de fora.
- **Conexões de websocket**: o estado é a conexão aberta. A saída é o *sticky session* e a **fila dinâmica no exchange**, que o projeto já usa.

**Regra de ouro:** para escalar na horizontal, o processo precisa ser **descartável**: pode morrer e nascer outro igual **sem perder nada**.

4.4 - Cada Entrypoint Escala Sozinho

O projeto é um **monólito modular**: **o mesmo código**, **cinco processos** (`_web.js`, `_websocket.js`, `_worker.js`, `_command.js` e `_mcp.js`). Isso é uma vantagem de escala: **cada entrypoint escala separadamente**, na quantidade de que precisa.

| Gargalo | O que escalar | O que **não** precisa mudar |
| --- | --- | --- |
| Muitas requisições HTTP | réplicas do `nodeweb` | o worker, o websocket |
| Muitos clientes de chat | réplicas do `nodewebsocket` | a API, os Jobs |
| Fila `sync-elastic` crescendo | workers **dessa fila** | a fila `save-message` |
| Muitas perguntas à IA | workers da fila `assistant` | o resto |

Isso é o que **microsserviços** prometem (escalar por parte), mas **sem o custo** de ter vários repositórios, vários deploys e a rede entre eles. Quando o monólito modular **deixa de bastar** é uma decisão futura, e ela é **barata de tomar** porque as fronteiras já existem (unidades de execução e Services separados).

4.5 - A Fila É um Amortecedor

Num **pico** (todo mundo se cadastra no mesmo minuto), uma API que faz tudo na hora **cai**. Uma API que só **despacha o Job** responde rápido: o pico **vira fila**, em vez de virar erro. Os workers drenam **no ritmo deles**, e, se a fila crescer demais, **sobe-se mais workers** na mesma fila, em vez de aumentar a API.

Quem decide **quando** subir mais workers é o **autoscaling**: escalar automaticamente por uma **métrica** (CPU, requisições por segundo, **tamanho da fila**). **As métricas que o Prometheus coleta (Aula 11) são o combustível do autoscaling**: sem observabilidade não há como escalar de forma automática nem sensata.

4.6 - O Banco É o Último a Escalar

A parte **sem estado** (API, websocket, worker) escala bem: é só ligar mais cópias. O **banco** guarda o estado e **não se replica de graça**. Por isso, quando o sistema cresce, o gargalo quase sempre é o banco, e a ordem das providências costuma ser:

1. **Cache** (Redis) para tirar leituras repetidas do banco.
2. **Índice de busca** (Elasticsearch) para tirar buscas pesadas do banco.
3. **Réplicas de leitura**: cópias do banco só para consultas.
4. **Escala vertical** do banco (um maior).
5. **Particionar** os dados (*sharding*), o último recurso, e o mais caro.

Cada passo **aumenta a complexidade**. Como vimos em Engenharia de Software, **não otimize cedo demais** (a otimização prematura é a raiz de todo o mal), **mas também não feche portas sem saber**: ter o cache e o índice como peças separadas é deixar a porta aberta.

5 - Disponibilidade, Falhas e Custo

5.1 - Os Noves

**Disponibilidade** é o percentual do tempo em que o sistema responde. Cada "nove" a mais custa **muito** mais:

| Disponibilidade | Tempo fora do ar por ano | Tempo por mês |
| --- | --- | --- |
| 99% | cerca de 3 dias e 15 horas | cerca de 7 horas |
| 99,9% | cerca de **8 horas e 45 minutos** | cerca de 44 minutos |
| 99,99% | cerca de **52 minutos** | cerca de 4 minutos |
| 99,999% | cerca de **5 minutos** | cerca de 26 segundos |

Perguntar **"qual disponibilidade o cliente realmente precisa?"** é uma pergunta de arquitetura **e** de dinheiro: sair de 99,9% para 99,99% exige redundância em mais de uma AZ, *failover* automático e muito mais gente de plantão.

5.2 - Ponto Único de Falha

Um **SPOF** (*single point of failure*) é a peça cuja queda derruba o sistema. No projeto do curso, **cada um tem um**: um único container do Postgres, um único RabbitMQ, um único Nginx, um único servidor MCP. A resposta da nuvem é **redundância**: duas réplicas da API, um banco com **standby em outra AZ** (*Multi-AZ*), um balanceador na frente. Cada redundância **custa** e **traz complexidade**, então a pergunta é sempre: **quanto custa a queda desta peça, comparado a quanto custa evitá-la?**

5.3 - Backup, RPO e RTO

- **RPO** (*Recovery Point Objective*): **quantos dados você aceita perder**, medido em tempo. "RPO de 5 minutos" quer dizer que o backup mais recente tem, no máximo, 5 minutos de atraso.
- **RTO** (*Recovery Time Objective*): **quanto tempo você aceita ficar fora** até voltar. "RTO de 1 hora" quer dizer voltar em até uma hora.

Backup **que nunca foi restaurado** não é backup: é esperança. O teste de restauração faz parte do backup.

5.4 - Custo

A nuvem cobra **pelo uso**, e **cada serviço cobra de um jeito**:

| Serviço | Cobra por |
| --- | --- |
| Máquina virtual, banco gerenciado | **hora** ligada (mesmo sem uso) |
| Lambda | **requisição** e tempo de execução |
| LLM no Bedrock | **token** de entrada e de saída |
| S3 | **GB** guardado e requisições |
| Saída de dados para a internet | **GB** transferido |

Duas lições práticas: **esqueceu ligado, pagou** (um banco ou uma instância deixados no fim de semana), e **custo é requisito de arquitetura** (o `@ia` com limite por usuário existe porque cada pergunta custa). **Alertas de orçamento** (como o AWS Budgets) existem para o susto chegar **antes** da fatura. Para quem está aprendendo, os provedores costumam oferecer créditos ou uma camada gratuita (confira as condições vigentes) e vale **sempre** configurar o alerta antes de criar o primeiro recurso.

6 - Decisões e Custo de Reversão

6.1 - O Critério

Como vimos em Engenharia de Software: o que torna uma decisão **arquitetural** é o **custo de voltar atrás**. Trocar o nome de uma variável custa segundos; trocar o banco depois de um ano em produção custa meses. Em nuvem, o custo de reversão tem **um nome próprio**: ***lock-in***, o quanto você fica **preso** ao provedor.

6.2 - Gerenciado ou Próprio

| | Postgres no container (próprio) | RDS (gerenciado) |
| --- | --- | --- |
| **Quem opera** | você (backup, patch, *failover*) | o provedor |
| **Custo em dinheiro** | menor | maior |
| **Custo em tempo de gente** | maior | menor |
| **Portabilidade** | alta: é o Postgres de sempre | alta **se** você usar só SQL padrão |
| **Risco de lock-in** | baixo | cresce com recursos exclusivos do provedor |

A mesma lógica vale para o resto: **filas** (RabbitMQ próprio x SQS, que é um serviço exclusivo da AWS e **prende mais**), **busca** (Elasticsearch x OpenSearch), **LLM** (modelo no provedor x modelo em casa, como na Aula 12). **Nenhum é melhor sempre**: cada um **troca um custo por outro**.

6.3 - Serverless ou Container

| | Container (ECS/Fargate) | Serverless (Lambda) |
| --- | --- | --- |
| **Bom para** | processo longo (websocket, worker, MCP), tráfego constante | tráfego irregular, tarefas curtas e pontuais |
| **Custo** | paga enquanto está ligado | paga por execução (zero sem uso) |
| **Limite** | você gerencia a escala | tempo máximo por execução e partida a frio |
| **Websocket** | funciona (conexão longa) | exige um serviço de conexões à parte |

**Repare que o nosso projeto é, em boa parte, de processos longos** (websocket, workers que ficam consumindo fila, MCP), o que os faz casar melhor com **containers**. A API HTTP seria candidata a serverless, se o tráfego for irregular. **A natureza de cada entrypoint decide**, não a moda.

6.4 - Repertório e Reversibilidade

Duas ideias para levar. Primeiro, **repertório**: o arquiteto conhece as opções (o que cada uma resolve e o que cobra) e **sabe que elas existem** (aula de Engenharia de Software). Segundo, **tornar a decisão barata de reverter**: usar Postgres e SQL padrão, manter o Dockerfile portável, ter a regra de negócio nos Services, **não** nos Controllers. Foi o que o projeto fez ao longo do semestre, e é o que permite dizer "a gente roda em qualquer lugar".

7 - Resenha

7.1 - Perguntas para Debater

A segunda metade da aula é **conversa**. Não há resposta certa: o que importa é **justificar**. Cada pergunta tem de ser respondida pensando em **custo, risco e custo de reversão**.

1. **Vale migrar** o Postgres do container para o RDS **agora**, num MVP com 50 usuários? E com 50 mil?
2. O **`@ia` do chat** ficaria no Bedrock ou numa LLM própria, numa máquina da faculdade? Quem paga, quem opera, e o que acontece se o provedor sair do ar?
3. **Onde está o gargalo** do nosso sistema se todos os alunos da sala entrarem no chat ao mesmo tempo? E se todos cadastrarem um usuário ao mesmo tempo?
4. **O que você escalaria primeiro**: a API, o websocket, os workers ou o banco? Por quê?
5. **Monólito modular** (nosso projeto) ou **microsserviços**: o que justificaria separar o `_websocket.js` num serviço à parte?
6. Você tem **R$ 100 por mês** e um projeto novo: o que você sobe na nuvem e o que você **não** sobe?
7. O cliente pede **99,99%**. O que você **responde**, antes de dizer sim?
8. **Lock-in** é sempre ruim? Quando vale **ficar preso** a um provedor?
9. **Configuração manual no console**: quando é aceitável, e o que você faz para não perdê-la no próximo deploy?

7.2 - Carreira e Próximos Passos

Como a aula não cai na prova, vale a conversa sobre o que **fazer com isso**:

- **Certificações de entrada** ajudam a organizar o estudo: na AWS, por exemplo, o **Cloud Practitioner** (visão geral) e o **Solutions Architect - Associate** (arquitetura). Servem de **roteiro de estudo**, mais do que de enfeite de currículo.
- **Aprenda fazendo**: pegue o **projeto da Prova 2** e desenhe como ele ficaria na nuvem (o diagrama é exatamente o mapa da seção 3). Um projeto no seu GitHub, com **diagrama de arquitetura e README que roda**, vale mais que dizer "conheço AWS".
- **Comece barato e seguro**: crie a conta, **ative o alerta de orçamento antes de tudo**, use sempre o menor recurso e **apague o que não usa mais**.
- **Aprenda IaC cedo**: um arquivo que recria o ambiente ensina mais do que dez cliques no console.
- **O repertório vem de cada assunto**: arquitetura não é uma matéria à parte, é o que sobra quando você entende **servidores, redes, dados e custos** de verdade. O curso foi construído para isso.

Questões do TA:

QUESTÃO 1

Sobre os modelos de serviço em nuvem, é correto afirmar que:

A) No IaaS o provedor cuida do sistema operacional e do código da aplicação, e o cliente só usa o resultado.

B) O SaaS é o modelo em que o cliente mais controla a infraestrutura, inclusive o hardware.

C) No FaaS (*serverless*, como o Lambda) o cliente entrega **só o código da função**, paga **por execução** e não opera o servidor, mas convive com limites como a **partida a frio** e o tempo máximo de execução.

D) *Serverless* significa que **não existe servidor** em nenhum ponto da execução.

E) No PaaS o cliente precisa instalar e atualizar o sistema operacional de cada máquina.

Gabarito: C

Misturar as alternativas? ( x) Sim (  ) Não


QUESTÃO 2

No projeto do curso, o banco fica **sem `ports:`** e só alcançável por quem está na `data-network`. Qual é a tradução desse desenho para a nuvem?

A) Colocar o banco numa sub-rede pública, com a porta aberta para a internet, protegido apenas por uma senha forte.

B) Colocar o banco no mesmo servidor do balanceador, para os dois compartilharem a rede.

C) Usar uma sub-rede privada sem rota direta da internet e deixar o banco **aberto para qualquer recurso da mesma VPC**.

D) Deixar o banco desligado e ligá-lo manualmente quando a aplicação precisar.

E) Colocar o banco em **sub-rede privada**, com um **Security Group que aceita conexão apenas do Security Group da aplicação**; a aplicação (a "ponte") fica atrás do balanceador, que está na sub-rede pública.

Gabarito: E

Misturar as alternativas? ( x) Sim (  ) Não


QUESTÃO 3

O Event `chat:message` guarda o limite de perguntas ao `@ia` (10 por minuto, por IP) num `Map` na memória do processo. Ao escalar o websocket para **3 réplicas**, o que acontece, e qual é a correção?

A) Nada muda: o `Map` é compartilhado entre as réplicas automaticamente pelo Docker.

B) Cada réplica passa a ter o **seu próprio `Map`**, e o limite efetivo por IP pode chegar a **30 por minuto**; a correção é **tirar o contador da memória do processo** e guardá-lo num lugar compartilhado, como o **Redis**, com TTL de 60 segundos.

C) O limite cai para 3 por minuto, porque as réplicas dividem o valor entre si.

D) O `Map` é apagado a cada nova réplica, e o limite deixa de existir; a correção é desligar o limite.

E) O problema só existe com a API HTTP, nunca com o websocket.

Gabarito: B

Misturar as alternativas? ( x) Sim (  ) Não


QUESTÃO 4

A fila `sync-elastic` cresce durante um pico de cadastros, e a API continua respondendo rápido. Qual é a providência correta para **drenar** a fila mais depressa?

A) Aumentar a quantidade de **réplicas da API**, pois ela é quem consome a fila.

B) Apagar a fila e pedir aos usuários que cadastrem de novo.

C) Trocar o RabbitMQ pelo Postgres, que não tem fila.

D) Subir **mais workers consumindo a mesma fila**: o RabbitMQ entrega cada mensagem a **um** deles (consumidores concorrentes), e só o worker dessa fila precisa escalar, sem mexer na API.

E) Fazer a API esperar o Job terminar antes de responder, para a fila não crescer.

Gabarito: D

Misturar as alternativas? ( x) Sim (  ) Não


QUESTÃO 5

Um cliente exige disponibilidade de **99,9%** ao ano. Aproximadamente quanto tempo fora do ar isso permite?

A) Cerca de **8 horas e 45 minutos** por ano.

B) Cerca de 52 minutos por ano.

C) Cerca de 3 dias e 15 horas por ano.

D) Cerca de 5 minutos por ano.

E) Nenhum tempo: 99,9% significa que o sistema nunca cai.

Gabarito: A

Misturar as alternativas? ( x) Sim (  ) Não


QUESTÃO 6

Sobre a escolha entre **Postgres no container** e **RDS** (gerenciado) num projeto novo, a afirmação mais adequada é:

A) O RDS é sempre a melhor escolha, porque banco gerenciado não tem nenhuma desvantagem.

B) O Postgres no container é sempre a melhor escolha, porque custo em dinheiro é o único critério que importa.

C) Cada opção **troca um custo por outro**: o RDS tira da equipe a operação (backup, *failover*, patches) e cobra mais em dinheiro; o container custa menos em dinheiro e mais em tempo de gente; e o **custo de reversão** (*lock-in*) é menor quando se usa **apenas SQL padrão**, que funciona nas duas.

D) Não é possível migrar de um para o outro, porque o formato dos dados é diferente.

E) A escolha não importa, porque o custo de reversão do banco é sempre baixo.

Gabarito: C

Misturar as alternativas? ( x) Sim (  ) Não

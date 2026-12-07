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

Esta é a **última aula** da disciplina, e ela é **diferente das outras**: é uma **resenha**. **Não cai na Prova 2** (a prova é a entrega do projeto em grupo) e não tem código novo. O objetivo é **conversar** sobre o que fica de tudo o que construímos: onde esse sistema vive quando sai do `docker compose` e vai para a **nuvem**, o que acontece quando o uso **cresce**, quanto isso **custa** e o que muda na profissão quando a IA escreve o código.

A tese é a mesma da Aula 12: **quem tem o repertório de servidores entende nuvem mais fácil**. Nuvem não é um assunto novo, é **o mesmo desenho com outro endereço**. O que vocês montaram ao longo do semestre já tem todas as peças: um servidor para os estáticos (Nginx), um para a API (Express), um para os túneis (WebSocket), um para o trabalho pesado (worker), um para a IA (MCP), os dados em volta (Postgres, Redis, Elasticsearch, RabbitMQ), duas redes (fronteira e dados) e observabilidade (Prometheus e Grafana). Na nuvem, **cada caixa desse desenho vira um serviço de um provedor**, e as decisões de arquitetura continuam as mesmas.

A aula tem oito movimentos. Primeiro, **o que é nuvem** (o "computador de outra pessoa"). Segundo, o **mapa do `docker-compose` para a nuvem**, peça por peça. Terceiro, as **redes**: fronteira e dados viram sub-redes pública e privada. Quarto, **escalabilidade**, com exemplos do **nosso código**. Quinto, **custo**. Sexto, **arquitetura x engenharia**: o que torna uma decisão arquitetural e por que as duas andam juntas. Sétimo, **Tech Lead x PO**, os dois chapéus de quem decide o produto e a construção. Oitavo, a **resenha sobre IA**: com a máquina escrevendo código, **codar menos e saber mais** de arquitetura e de engenharia.

Os conceitos de arquitetura, engenharia, Tech Lead e PO vêm da aula de **Arquitetura de Software de Engenharia de Software** e voltam aqui **aplicados ao projeto do curso** e ao tema da IA.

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

5 - Custo na Nuvem

5.1 - Cada Serviço Cobra de um Jeito

A nuvem cobra **pelo uso**, e **cada serviço cobra de um jeito**:

| Serviço | Cobra por |
| --- | --- |
| Máquina virtual, banco gerenciado | **hora** ligada (mesmo sem uso) |
| Lambda | **requisição** e tempo de execução |
| LLM no Bedrock | **token** de entrada e de saída |
| S3 | **GB** guardado e requisições |
| Saída de dados para a internet | **GB** transferido |

5.2 - Duas Lições Práticas

**Esqueceu ligado, pagou** (um banco ou uma instância deixados no fim de semana), e **custo é requisito de arquitetura** (o `@ia` com limite por usuário existe porque cada pergunta custa). **Alertas de orçamento** (como o AWS Budgets) existem para o susto chegar **antes** da fatura. Para quem está aprendendo, os provedores costumam oferecer créditos ou uma camada gratuita (confira as condições vigentes) e vale **sempre** configurar o alerta antes de criar o primeiro recurso.

6 - Arquitetura x Engenharia

6.1 - Arquitetura: As Decisões Difíceis de Mudar

Uma definição prática, de **Martin Fowler** e **Ralph Johnson**: **arquitetura é o conjunto de decisões que são difíceis de mudar depois**. Não é o desenho bonito num slide: é a resposta para "como o sistema se divide, onde ficam as fronteiras, quem fala com quem, qual banco, síncrono ou assíncrono, onde mora a regra de negócio".

O critério que separa uma decisão de arquitetura de uma decisão qualquer é o **custo de reversão**: **quanto custa voltar atrás?** Trocar o nome de uma variável custa segundos; trocar o banco depois de um ano em produção custa meses. Em nuvem, o custo de reversão tem um nome próprio: ***lock-in***, o quanto você fica **preso** ao provedor.

```text
custo de
reversão
   ^
   |                                  * banco de dados
   |                          * divisão em serviços
   |                  * fronteiras entre módulos
   |          * estrutura de pastas
   |  * nome de variável
   +--------------------------------------------------> impacto no sistema
```

Boa parte do trabalho de arquitetura é **transformar decisões irreversíveis em reversíveis**, ou **adiar** as irreversíveis até saber mais. Foi o que o projeto fez ao longo do semestre: Postgres e SQL padrão, Dockerfile portável, regra de negócio nos Services (não nos Controllers). É isso que permite dizer "a gente roda em qualquer lugar".

6.2 - Arquitetura Não é Só Juntar Tecnologias

Dois alunos podem juntar exatamente as mesmas tecnologias, e só um estar fazendo arquitetura: **aquele que sabe por que escolheu e quanto custaria desfazer**. Quem apenas monta faz **integração**; quem projeta faz **arquitetura**. Cada escolha tem um preço em cinco frentes:

| Critério | Pergunta |
| --- | --- |
| **Custo** | Quanto custa construir e quanto custa operar? |
| **Reversibilidade** | Quanto custa voltar atrás? |
| **Escalabilidade** | O que acontece quando o uso crescer? |
| **Segurança** | O que um atacante (ou um erro) consegue alcançar? |
| **Manutenção** | A equipe consegue entender e mudar isso daqui a um ano? |

Um exemplo do nosso projeto: **Postgres no container ou RDS?** O container custa menos dinheiro e mais tempo de gente (backup, patch, *failover* são seus); o RDS faz o contrário; e o custo de reversão é baixo nas duas **se** você usar só SQL padrão. **Nenhuma é melhor sempre: cada escolha troca um custo por outro**, e quem sabe os cinco critérios consegue justificar a sua.

6.3 - Engenharia: a Base Sólida

Engenharia e arquitetura **não são disciplinas separadas**: são dois pontos de um mesmo espectro de decisões.

- **Engenharia** é o corpo de princípios que permite construir software com qualidade: algoritmos e complexidade, estruturas de dados, orientação a objetos, acoplamento e coesão, controle de versão, testes, ambiente de trabalho.
- **Arquitetura** é a **aplicação desses princípios às decisões estruturais**, as que têm trade-offs reais e são difíceis de desfazer.

| | Engenharia | Arquitetura |
| --- | --- | --- |
| Tipo de decisão | Local, do dia a dia | Estrutural, global |
| Se errar... | Conserto em dias | Conserto em meses |
| Horizonte | Otimiza o presente | Otimiza o futuro |
| Pergunta típica | "Como implemento isso bem?" | "Como organizo isso para poder mudar depois?" |
| No nosso projeto | `createEvent`, um Service pequeno, um Dockerfile | Cinco entrypoints, duas redes, fila entre API e worker |

**Engenharia é a base sólida; arquitetura é saber juntar as peças com critério.** Como o engenheiro mecânico, que não aprende "a montar um motor" mas termodinâmica e resistência dos materiais, o profissional de software que sabe os princípios projeta coisas que ainda nem existem; o framework da vez é só o modelo do motor.

6.4 - Por Que os Dois Andam Juntos

- A arquitetura **emerge** das micro-decisões de engenharia acumuladas, **querendo ou não**. Quem não decide a estrutura acaba tendo uma, só que por acidente.
- **Engenharia sem visão arquitetural** gera muito código bom dentro de uma estrutura ruim.
- **Arquitetura sem engenharia** gera diagramas bonitos que o código não respeita. E quando o diagrama diz uma coisa e o sistema faz outra, **o sistema ganha**.

Na engenharia clássica ninguém projeta uma ponte sem pensar em carga, fadiga e fator de segurança. Em software, as perguntas equivalentes são: **o que acontece quando isso quebra? Quanta carga aguenta? O que estou travando com essa escolha? Quanto custaria desfazer?** Foram exatamente as perguntas das seções 3, 4 e 5 desta aula.

7 - Tech Lead x PO: os Dois Chapéus

7.1 - Só os Termos

Metodologias ágeis, como o Scrum, organizam o trabalho em equipe, e esta aula **não vai explicar nenhuma**. Usamos apenas alguns **termos**, como **PO** (*Product Owner*), porque ajudam a nomear o que um profissional de software faz além de programar. O **Tech Lead** não é um papel do Scrum: é um papel comum nas equipes, e vale olhar os dois lado a lado.

| | PO (Product Owner) | Tech Lead |
| --- | --- | --- |
| Pergunta | O **quê** e **por quê**? | **Como**? |
| Ouve | O cliente e o negócio | O time e o código |
| Decide | O que entra no MVP e a prioridade | A arquitetura e a engenharia |
| Cuida de | Critério de aceite e valor entregue | Qualidade e do que é difícil de mudar |
| Com o time | Prioriza e recorta | Revisa e destrava |

Em muitos times (e em muitos projetos pequenos, como o de vocês na Prova 2) **as duas coisas acontecem ao mesmo tempo**: é preciso decidir o que o produto deve ser e como ele deve ser construído.

7.2 - O Chapéu do PO

- **Domínio:** a área de conhecimento do negócio (varejo, saúde, educação). O código de uma loja não é sobre `if` e `for`: é sobre **pedido, frete, estoque, devolução**. Linguagem e framework se aprendem em semanas; **a regra de negócio do cliente leva meses e não está em lugar nenhum além da cabeça das pessoas do negócio**. Quem entende o domínio sabe **o que perguntar** e **o que o cliente esqueceu de dizer**.
- **DDD** (Eric Evans, 2003): o modelo do software deve refletir o modelo do negócio. Três ideias: **linguagem ubíqua** (cliente e time usam as mesmas palavras, e elas são os nomes das classes), **contexto delimitado** ("cliente" do financeiro não é o "cliente" do suporte) e **regra de negócio no domínio**, em um lugar só.
- **Spec:** o texto que diz **o que o software deve fazer**: a regra, **exemplos de entrada e saída**, o que está fora do escopo e o critério de aceite. Uma IA, como uma equipe nova, **executa o que está escrito, e não o que estava na sua cabeça**: spec vaga vira código plausível e errado. Teste é spec executável.
- **MVP** (Eric Ries): a menor versão que já **entrega valor real** e permite **aprender com o uso**. Não é a versão quebrada nem "tudo, só que mais rápido": é um **recorte**, e recortar exige conversar. A pergunta-chave: **"se isso ficar de fora na primeira entrega, o negócio para?"**
- **Prazo:** estimativa é **faixa, não ponto** ("de 4 a 6 semanas"); a incerteza diminui com o avanço do projeto (cone da incerteza, Steve McConnell); **mais gente não acelera um projeto atrasado** (Lei de Brooks); e, se o prazo aperta, **o escopo cede**, não a qualidade escondida.

```text
domínio (o que o cliente precisa) --> spec (o que combinamos)
        --> código (você ou IA) --> teste (a prova de que bate)
```

7.3 - O Chapéu do Tech Lead

- **Repertório de arquitetura:** conhecer as opções (o que cada uma resolve e o que cobra) e **saber que existem**: arquitetura orientada a eventos (os nossos Events, Jobs e filas), DDD, desenvolvimento guiado por spec. Sem repertório, só se usa o que já se conhece.
- **Escalabilidade e custo:** é o chapéu de toda esta aula: o que vira réplica, o que impede escalar, o que a nuvem cobra e o que custa desfazer.
- **Equipe, código limpo e Git:** o Tech Lead **revisa e destrava**. Código que outra pessoa entende, Pull Request com revisão e decisões registradas valem mais do que um código esperto que só o autor lê.
- **Terminal e servidores:** quem dominou o terminal, o Docker, as redes e os logs consegue **diagnosticar** quando algo quebra (a base da Aula 12 e das anteriores).
- **Automação:** o que se faz duas vezes vira script, pipeline ou IaC (seção 3.3). Automatizar sem entender o que se automatiza é a armadilha da seção 8.2.

8 - Resenha: IA, Codar Menos e Saber Mais

8.1 - Escrever Código Ficou Barato

Sintaxe, código repetitivo e o framework da moda estão virando **commodity**: uma ferramenta de IA gera em segundos o que levava horas. Isso não torna o programador inútil; muda **onde está o valor**. O que continua escasso é:

- **Entender o problema** que o cliente realmente tem (que quase nunca é o que ele disse na primeira conversa).
- **Decidir a estrutura** do sistema: fronteiras, quem fala com quem, o que é caro de mudar depois.
- **Julgar** o que foi gerado: está certo, é seguro, cabe no sistema, a equipe consegue manter?

**Quem tem base consegue avaliar, corrigir e direcionar o que a IA produz; quem não tem apenas aceita ou rejeita no escuro.** A tese da resenha: **codar menos, mas saber mais de arquitetura e de engenharia.**

| | Antes | Cada vez mais |
| --- | --- | --- |
| Tempo gasto | Digitando | Entendendo, decidindo, revisando |
| Gargalo | Escrever | Saber o que pedir e o que aceitar |
| Habilidade valorizada | Sintaxe | Julgamento e domínio do negócio |
| Erro típico | Bug de digitação | Estrutura errada que "funciona" |

Um código é **escrito uma vez e lido muitas**. Com a IA, uma pessoa passa a **revisar** muito mais código do que escreve; quem não sabe ler com critério (acoplamento, nomes, responsabilidades, riscos) vira o gargalo ou deixa passar o erro.

8.2 - A Ironia da Automação

Desde 1983 (Lisanne Bainbridge, *Ironies of Automation*): **quanto mais um processo é automatizado, menos as pessoas sabem sobre ele**. O projetista automatiza o que consegue e deixa para a pessoa o **resíduo**: as exceções e os casos difíceis. A pessoa perde a prática, e quando o sistema falha quem assume precisa ser **melhor do que antes**, justamente quando está menos treinada. A base **é perecível**: forma-se fazendo e perde-se deixando de fazer. Por isso a disciplina faz terminal, Git e Docker na mão: o modelo mental se forma **fazendo**, e a automação entra depois, sobre algo que você entende.

8.3 - Opinião do Professor: a IA Não Vai Nivelar o Conhecimento

Ouve-se muito que a IA vai **nivelar** o conhecimento: se todos têm a mesma ferramenta, todos passam a saber o mesmo. **O professor discorda**, e isso é uma opinião, não um consenso: vale discutir.

A história é o primeiro sinal de que a tese é fraca: a promessa **já foi feita** com o buscador, a calculadora, a planilha, os fóruns. Se acesso à informação nivelasse o conhecimento, ele já estaria nivelado há décadas. **Acesso não é conhecimento.** Dois motivos para a IA tender a **ampliar** a diferença:

- **A pessoa vira "proxy" de informação:** a resposta passa por você, mas **não fica** com você. Sem esforço, erro e repetição não se forma conhecimento: muita gente com respostas na mão e pouco conhecimento acumulado (é a ironia da automação aplicada ao estudo; lembra o *Google Effects on Memory*, de Sparrow, Liu e Wegner, 2011).
- **A IA devolve o que você pede, e o que você pede depende do que você sabe:** a IA é o seu **prompt**, e direcionar exige repertório.

```prompt
# pedido vago: a IA devolve um sistema qualquer
faz um sistema de chat

# pedido dirigido: quem sabia o que pedir recebe outra coisa
crie o Event chat:typing no padrão do createEvent, sem estado em memória,
para funcionar com 3 réplicas do websocket (contador no Redis com TTL)
```

A IA recombina o que já existe e **não é criativa**; a decisão e a criação continuam com a pessoa. Ela é um **multiplicador**: quem tem base ganha alavanca; quem não tem ganha a **ilusão de competência**, que é pior, porque não avisa quando está errada. Para ser justo: a IA reduz barreiras de verdade e explica de dez jeitos até um funcionar. O que separa os dois lados é **usá-la como professor ou como proxy**.

8.4 - O Cão de Guarda do Produto

Com a IA escrevendo mais código, **sobra tempo para o produto**, e é aí que os dois chapéus da seção 7 aparecem de verdade: **ouvir o cliente e melhorar o produto** (PO), **escolher a melhor arquitetura e engenharia** para implementá-lo (Tech Lead) e **cobrar terceiros e dependências externas** (uma biblioteca, uma API, um fornecedor) até entregarem, sem prejudicar o produto.

8.5 - Perguntas para Debater

A segunda metade da aula é **conversa**. Não há resposta certa: o que importa é **justificar**.

1. **Se todo mundo tem a mesma ferramenta, o que faz o resultado ser diferente?**
2. O que **você** deixaria a IA escrever sozinha no projeto da Prova 2, e o que **não** deixaria? Por quê?
3. Qual **decisão** do nosso projeto é a mais difícil de mudar (custo de reversão)? E qual você tornou barata de mudar?
4. Postgres no container ou RDS num **MVP com 50 usuários**? E com **100 mil**?
5. **Onde está o gargalo** se toda a sala entrar no chat ao mesmo tempo? O que você escalaria primeiro?
6. Você prefere o chapéu de **PO** ou de **Tech Lead**? Dá para vestir os dois ao mesmo tempo?
7. O cliente pede um prazo impossível. O que **você** corta: escopo, qualidade ou prazo?
8. A ironia da automação: o que **você** precisa continuar fazendo na mão para não perder a base?

8.6 - Carreira e Próximos Passos

- **Aprenda fazendo**: pegue o **projeto da Prova 2** e desenhe como ele ficaria na nuvem (o diagrama é o mapa da seção 3). Um projeto no seu GitHub, com **diagrama de arquitetura e README que roda**, vale mais que dizer "conheço AWS".
- **Certificações de entrada** (na AWS, o **Cloud Practitioner** e o **Solutions Architect - Associate**) servem de **roteiro de estudo**, mais do que de enfeite de currículo.
- **Comece barato e seguro**: **alerta de orçamento antes de tudo**, o menor recurso, e apague o que não usa.
- **Escreva spec, revise código, pergunte "quanto custa desfazer?"**: é o que a IA não faz por você.
- **O repertório vem de cada assunto**: arquitetura é o que sobra quando você entende **servidores, redes, dados e custos** de verdade. O curso foi construído para isso.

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

Segundo a definição de Fowler e Johnson usada na aula, o que torna uma decisão **arquitetural**, e como isso se liga à engenharia?

A) Ser uma decisão tomada por quem tem o cargo de arquiteto, independentemente do impacto.

B) Ser uma decisão sobre qual **framework** está na moda no momento.

C) Ser uma decisão que **só aparece em diagramas**, nunca no código.

D) Ser uma decisão **difícil de mudar depois** (alto **custo de reversão**); a arquitetura é a aplicação dos princípios de engenharia a essas decisões estruturais, e a falta de uma decide a estrutura **por acidente**.

E) Ser uma decisão **barata de reverter**, como o nome de uma variável.

Gabarito: D

Misturar as alternativas? ( x) Sim (  ) Não


QUESTÃO 6

Sobre os "dois chapéus" **PO** e **Tech Lead** e o papel da IA na profissão, a afirmação mais adequada é:

A) O PO decide **como** o sistema é construído, e o Tech Lead decide **o que** entra no MVP.

B) Com a IA escrevendo código, a **spec** deixa de importar, porque a máquina descobre sozinha o que o cliente quer.

C) A IA **nivela** o conhecimento: com a mesma ferramenta, quem estudou e quem não estudou chegam ao mesmo resultado.

D) O PO cuida do **quê e por quê** (domínio, spec, MVP, prazo) e o Tech Lead do **como** (arquitetura, engenharia, equipe); como a IA devolve o que se pede, **quem tem base e repertório direciona e revisa melhor**, e a IA funciona como multiplicador do que a pessoa já sabe.

E) O Tech Lead só escreve código, e o PO só conversa com o cliente, sem nenhuma relação com a arquitetura.

Gabarito: D

Misturar as alternativas? ( x) Sim (  ) Não

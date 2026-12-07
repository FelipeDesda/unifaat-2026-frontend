# Arquitetura Cloud

**TF da Aula 13 · Frontend · UNIFAAT 2026.2 · Prof. Luan Lourenço**

Este arquivo é a descrição do TF. Link deste TF (por extenso):
https://github.com/luan-tavares/unifaat-2026-frontend/tree/main/aulas/13

**Prazo de entrega: a definir** (o professor informa em aula).

---

## Objetivo

A Aula 13 foi uma **resenha**: levamos o desenho do projeto para a **nuvem** e
conversamos sobre **escalabilidade, custo, arquitetura x engenharia, Tech Lead x PO e IA**.
Não há código neste TF: são **5 perguntas dissertativas** para você mostrar que
entendeu o raciocínio de arquitetura. **O TF não faz parte da Prova 2** (a prova é a
entrega do projeto em grupo, com regras próprias de entrega).

Releia o `briefing.md` desta aula antes de responder (mapa do `docker-compose`
para a nuvem, redes, escalabilidade, custo, arquitetura x engenharia, Tech Lead x PO, IA).

## O que o TF pede

Responda **com as suas palavras**, de **5 a 10 linhas** cada uma, **citando o
projeto do curso** (nomes de containers, entrypoints, Events, Jobs, filas),
não exemplos genéricos.

### 1. Do `docker-compose` para a nuvem

Escolha **4 peças** do `docker-compose.yml` do projeto (por exemplo, `nginx`,
`nodeworker`, `postgres`, `redis`). Para cada uma, diga **qual serviço gerenciado
da nuvem a substituiria** e **o que deixa de ser responsabilidade da sua equipe**.
Depois diga **uma coisa que continua sendo sua responsabilidade**, mesmo com o
serviço gerenciado.

### 2. Fronteira e dados

Explique como a `edge-network` e a `data-network` seriam representadas na nuvem
(VPC, sub-redes e Security Groups). Diga **quem aceita conexão de quem** e **por
que o banco não pode ficar numa sub-rede pública**, mesmo com senha forte.

### 3. O estado que impede escalar

O Event `chat:message` guarda o limite de perguntas ao `@ia` num `Map` em memória
(`askedByIp`). Explique **o que acontece** com **3 réplicas** do websocket e
**como corrigir**, dizendo qual peça da arquitetura você usaria e por quê.
Cite **mais um** estado em memória ou em disco de qualquer projeto que também
impediria escalar.

### 4. Arquitetura, engenharia e os dois chapéus

Escolha **uma decisão** do projeto do curso (por exemplo, separar a fila entre a API e o
worker, ou o banco na `data-network`). Diga **por que ela é arquitetural** (custo de
reversão) e **quais dos cinco critérios** (custo, reversibilidade, escalabilidade,
segurança, manutenção) ela troca por quais. Depois explique **o que é engenharia e o que
é arquitetura nessa mesma decisão** e responda: **que perguntas faria o PO e que
perguntas faria o Tech Lead** sobre ela?

### 5. IA: codar menos e saber mais

Você discorda ou concorda que **a IA vai nivelar o conhecimento**? Defenda a sua posição
com **um exemplo do projeto** (um pedido vago x um pedido dirigido à IA, como "faz um
chat" x "crie um Event sem estado que funcione com 3 réplicas"). Diga **o que você deixaria
a IA escrever** e **o que você mesmo faria** (spec, revisão, decisão), e o que a **ironia
da automação** diz sobre a sua própria prática.

## Regras de resposta

- ✅ Respostas **com as suas palavras** e **ligadas ao projeto do curso**
- ✅ Pode (e deve) mostrar o **raciocínio**: o que ganha, o que paga
- ❌ Resposta genérica, que serviria para qualquer sistema, perde pontos
- ❌ Não commitar `.env`, `node_modules` nem credenciais

## Como entregar

A branch **tem que se chamar `RA-tf-13`**: o seu RA, `-tf-` e o número do TF
com 2 dígitos. Exemplo para o RA `1234567`: `1234567-tf-13`.

**Sem a branch com esse nome, o TF vale ZERO.**

1. Fazer o **fork** do repositório do professor e clonar o **seu fork**
   (veja a documentação "Fluxo Git do aluno").
2. Atualizar o `main` e criar a branch do TF a partir dele:

```sh
git switch main
git pull --ff-only upstream main
git switch -c 1234567-tf-13
```

3. Na **raiz do repositório**, criar um diretório com **exatamente o mesmo nome da
   branch**, só com o `tf.md`:

```text
1234567-tf-13/
└── tf.md
```

4. Criar o `tf.md` com o seu **nome**, o seu **RA**, o seu **GitHub** (link do
   perfil, por extenso) e as **5 respostas**:

```text
Nome: Maria da Silva
RA: 1234567
GitHub: https://github.com/maria-silva

1. Do docker-compose para a nuvem
...

2. Fronteira e dados
...

3. O estado que impede escalar
...

4. Arquitetura, engenharia e os dois chapéus
...

5. IA: codar menos e saber mais
...
```

5. Commitar e enviar para o **seu fork**:

```sh
git add -A
git commit -m "TF-13"
git push -u origin 1234567-tf-13
```

6. Abrir o **Pull Request no repositório do professor**
   (`luan-tavares/unifaat-2026-frontend`). O PR **nasce no repositório do
   professor** (o *base*) e traz a sua branch do **seu fork** (o *head*).

   **Pelo navegador** (troque `SEU-USUARIO` pelo seu usuário do GitHub):

```text
https://github.com/luan-tavares/unifaat-2026-frontend/compare/main...SEU-USUARIO:1234567-tf-13?expand=1
```

   **Ou pelo terminal** (GitHub CLI):

```sh
gh pr create \
  --repo luan-tavares/unifaat-2026-frontend \
  --base main \
  --head SEU-USUARIO:1234567-tf-13 \
  --title "TF-13 · 1234567 · Maria da Silva" \
  --body-file 1234567-tf-13/tf.md
```

   - **Título do PR:** `TF-13 · RA · Nome`
   - **Descrição:** o conteúdo do seu `tf.md`
   - **Conferir:** a página do PR mostra `luan-tavares:main ← SEU-USUARIO:1234567-tf-13`

O PR nunca será mergeado: o professor o fecha depois de corrigir. A entrega
termina no Pull Request: **não há formulário**.

## Como conferir antes de entregar

- A branch no GitHub se chama `RA-tf-13` (com o **seu** RA) e existe o diretório
  de mesmo nome com o `tf.md`
- O `tf.md` tem **nome, RA e GitHub** e as **5 respostas**, numeradas
- Cada resposta **cita o projeto do curso** (containers, Events, Jobs, filas)
- A resposta 3 diz **o que acontece com 3 réplicas** e **qual peça corrige**
- A resposta 4 usa **uma decisão real do projeto** e separa **arquitetura de engenharia**
- A resposta 5 **defende uma posição** sobre a IA com **um exemplo do projeto**

## Regras gerais

- ✅ Uma branch por TF, com o nome `RA-tf-13`
- ✅ Entrega por Pull Request **aberto no repositório do professor** (título `TF-13 · RA · Nome`)
- ❌ Não commitar no `main`, nem fazer merge do PR

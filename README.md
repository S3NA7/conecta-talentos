# Conecta Talentos

![Status](https://img.shields.io/badge/status-pronto%20para%20defesa-1f5fbf)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-0b2a63)
![Licença](https://img.shields.io/badge/licen%C3%A7a-acad%C3%AAmica-5b9b1f)
![Testes](https://img.shields.io/badge/testes-159%20aprovados-1a7f37)

**Rede social profissional com busca de mentores.** Aplicação em Python e Streamlit que usa
MongoDB, Redis e Neo4j ao mesmo tempo, cada um no papel em que é mais forte (persistência poliglota).

![Python](https://img.shields.io/badge/Python-3.11-23272e)
![Streamlit](https://img.shields.io/badge/Streamlit-1.67-23272e)
![MongoDB](https://img.shields.io/badge/MongoDB-8.0-00684a)
![Redis](https://img.shields.io/badge/Redis-8.2-c6302b)
![Neo4j](https://img.shields.io/badge/Neo4j-5.26-0b5cad)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-23272e)

A mesma documentação, formatada para leitura e impressão, está em
[`docs/documentacao.html`](docs/documentacao.html) e
[`docs/Conecta_Talentos_Documentacao.pdf`](docs/Conecta_Talentos_Documentacao.pdf).

## Equipe

Projeto final da disciplina **Implementação de Bancos de Dados NoSQL**.
Professor: Ricardo Roberto de Lima. Estudo de Caso 02: Rede Social Profissional e Plataforma de
Talentos/Mentoria.

Cada integrante é responsável por uma parte do sistema: estuda o código dela, responde às perguntas
da arguição sobre ela e narra o trecho da demonstração em que ela aparece. Detalhes do que cada um
estuda em [`docs/divisao-da-equipe.md`](docs/divisao-da-equipe.md).

| Integrante | Responsabilidade | Arquivos principais |
|---|---|---|
| **Flávia** | MongoDB: documentos, esquema e anexos | `mongo_service.py`, `carga_mongo.py` |
| **Eduardo** | Redis: sessão, presença, notificações e cache | `redis_service.py`, `carga_redis.py`, `presenca_notificacoes.py` |
| **Joalisson** | Neo4j: grafo, Cypher e recomendação | `neo4j_service.py`, `carga_neo4j.py`, `rede_mentores.py`, `grafo.py` |
| **Arthur** | Orquestrador: integração entre os três bancos | `orquestrador.py`, `erros.py`, `disjuntor.py` |
| **Paulo** | Interface Streamlit: telas, login e painel Bastidores | `Inicio.py`, `estado.py`, `entrada.py`, `feed_perfil.py`, `bastidores.py` |
| **Luis** | Infraestrutura, carga de dados e testes | `docker-compose.yml`, `Dockerfile`, `config.py`, `carga_inicial.py`, `tests/` |

## Índice

1. [Sobre o projeto](#1-sobre-o-projeto)
2. [Por que cada dado está em cada banco](#2-por-que-cada-dado-está-em-cada-banco)
3. [Funcionalidades](#3-funcionalidades)
4. [Stack tecnológica](#4-stack-tecnológica)
5. [Arquitetura](#5-arquitetura)
6. [Requisitos e rastreabilidade](#6-requisitos-e-rastreabilidade)
7. [Casos de uso](#7-casos-de-uso)
8. [Modelo de dados](#8-modelo-de-dados)
9. [Consistência entre bancos e tratamento de falhas](#9-consistência-entre-bancos-e-tratamento-de-falhas)
10. [Segurança](#10-segurança)
11. [Referência de consultas](#11-referência-de-consultas)
12. [Testes e validação](#12-testes-e-validação)
13. [Estrutura de pastas](#13-estrutura-de-pastas)
14. [Como executar](#14-como-executar)
15. [Instruções de uso e roteiro da demonstração](#15-instruções-de-uso-e-roteiro-da-demonstração)
16. [Limitações e trabalhos futuros](#16-limitações-e-trabalhos-futuros)
17. [Referências](#17-referências)

---

## 1. Sobre o projeto

O **Conecta Talentos** é uma rede social profissional voltada a encontrar mentores. A pessoa monta
um perfil rico, publica na linha do tempo, se conecta com outras e descobre por quem a rede dela
chega até alguém que domina o que ela quer aprender.

O problema escolhido tem três tipos de dado com necessidades diferentes, e isso justifica três bancos:

- **Dado que precisa durar e tem forma variável:** perfis, posts, anexos e histórico de notificações.
- **Dado quente, pequeno, que muda a cada segundo:** quem está online, sessões e contador de notificações.
- **Dado que é feito de ligações:** quem conhece quem, quem sabe o quê e quem trabalhou onde.

Cada tela tem um painel recolhível, **Bastidores: o que cada banco fez**, que lista os comandos que
a última ação enviou a cada banco, com o tempo de cada um. É assim que a demonstração mostra os três
bancos trabalhando ao mesmo tempo, como o enunciado pede.

O design completo está em [`docs/design.md`](docs/design.md). O roteiro da apresentação e as
perguntas prováveis da arguição estão em [`docs/guia_da_defesa.md`](docs/guia_da_defesa.md).

## 2. Por que cada dado está em cada banco

| Banco | O que guarda | Por que ele |
|---|---|---|
| **MongoDB** | perfis (experiências, formação, certificações), posts com curtidas e comentários, anexos (GridFS) e o histórico de notificações | documentos de forma variável, lidos inteiros, sem JOIN; é o dado que precisa durar |
| **Redis** | sessões com prazo de validade, presença online, contador e lista curta de notificações, cache | dado quente, pequeno, que muda a cada segundo e pode ser perdido sem prejuízo; operações atômicas em memória |
| **Neo4j** | rede de conexões, habilidades, histórico profissional, interesses de aprendizado | as perguntas são sobre caminhos ("como chego nessa pessoa?"); percorrer vizinhos custa o mesmo qualquer que seja o tamanho da base (*index-free adjacency*) |

> **Chave que liga os três bancos:** o `id` do usuário (`u001`, `u002`...). É o `_id` no MongoDB,
> a propriedade `id` do nó `:Pessoa` no Neo4j e o sufixo das chaves no Redis (`notif:nao_lidas:u001`).

## 3. Funcionalidades

### Entrada

- Login com e-mail e senha; cadastro de nova conta.
- Modo demonstração: "Entrar como..." troca de usuário sem digitar senha, pelo mesmo fluxo de login.
- Barra lateral com o usuário logado, o sininho de notificações e o estado de cada banco (conectado ou fora do ar).

### Tela 1: Feed e Perfil

- Feed com os meus posts e os das minhas conexões; a bolinha de "online" de cada autor vem do Redis.
- Publicar post com texto, tags e anexo (PNG, JPEG ou PDF, até 5 MB, guardado no GridFS).
- Curtir e comentar; "tags em alta" calculadas por agregação e guardadas em cache por 60 s.
- Perfil com resumo, experiências, formação, certificações; habilidades, empresas e número de conexões vêm do grafo.
- Editar perfil: dados básicos, experiências, formação, certificações, habilidades com nível de 1 a 5 e disponibilidade para mentoria.

### Tela 2: Presença e Notificações

- Indicadores de quantos estão online, notificações não lidas e sessões ativas.
- Lista de profissionais online e offline, com "visto por último há...".
- Notificações recentes (Redis) e histórico (MongoDB); botão "Marcar todas como lidas".
- Minhas sessões, com tempo restante e botão "Encerrar".
- Atualização automática a cada 5 s, sem recarregar a página (`st.fragment`).
- Simulador para a demonstração: coloca usuários de exemplo online e gera notificações.

### Tela 3: Rede e Mentores

- Graus de separação: o caminho até uma pessoa, desenhado no grafo e em texto ("Você → Eduarda → Marina: 2 graus"), com o caso "não há caminho".
- Minha rede: grafo interativo até o 2º grau e lista por grau.
- Buscar mentores: escolho o que quero aprender e recebo mentores ordenados, cada um com o porquê; botões "Conectar" e "Pedir mentoria".
- Pessoas que talvez você conheça (amigos de amigos) e "Quem domina uma habilidade?".

## 4. Stack tecnológica

| Tecnologia | Versão | Finalidade |
|---|---|---|
| Python | 3.11 | linguagem da aplicação, da carga e dos testes |
| Streamlit | 1.67.0 | interface web e orquestração das telas |
| pymongo | 4.20.0 | driver oficial do MongoDB, inclusive GridFS |
| redis-py | 8.1.0 | cliente oficial do Redis |
| neo4j (driver) | 6.4.1 | driver oficial do Neo4j, protocolo Bolt |
| pyvis | 0.3.2 | desenho do grafo da rede, funcionando sem internet |
| Pillow | 13.0.0 | conferência de que o anexo é mesmo uma imagem |
| python-dotenv | 1.2.2 | leitura do arquivo `.env` |
| pytest | 9.2.0 | testes automatizados, com o `AppTest` do Streamlit para as telas |

| Serviço (Docker Compose) | Imagem | Porta (só 127.0.0.1) |
|---|---|---|
| `mongo` | `mongo:8.0` | 27017 |
| `redis` | `redis:8.2-alpine` | 6379 |
| `neo4j` | `neo4j:5.26-community` | 7474 (Browser), 7687 (Bolt) |
| `carga` | `conecta-talentos:local` | nenhuma: roda uma vez e termina |
| `app` | `conecta-talentos:local` (`python:3.11-slim`) | 8501 |
| `mongo-express`, `redisinsight` | opcionais, perfil `ferramentas` | 8081, 5540 |

## 5. Arquitetura

A aplicação segue a arquitetura obrigatória do enunciado: o Streamlit é o orquestrador central e fala
diretamente com os três bancos pelos drivers oficiais. Por dentro, o código tem três camadas.

```
                 navegador (http://127.0.0.1:8501)
                                |
                +---------------+----------------+
                |   Streamlit: app/Inicio.py     |   páginas em app/paginas/
                |   Feed e Perfil | Presença e   |   (não importam drivers)
                |   Notificações | Rede e        |
                |   Mentores | painel Bastidores |
                +---------------+----------------+
                                |
                +---------------+----------------+
                | app/servicos/orquestrador.py   |   um método por ação que cruza bancos
                +----+-----------+-----------+---+
                     |           |           |
              MongoService  RedisService  Neo4jService   uma classe por banco
                     |           |           |
                  MongoDB      Redis       Neo4j          containers do Docker Compose
                  :27017       :6379    :7474 / :7687
```

| Camada | Onde | Regra |
|---|---|---|
| Páginas | `app/paginas/`, `app/componentes/` | só interface; nunca importam driver de banco |
| Orquestrador | `app/servicos/orquestrador.py` | um método por ação de negócio que envolve mais de um banco; a persistência poliglota fica explícita aqui |
| Serviços | `app/servicos/*_service.py` | uma classe por banco, no formato do item 3.2 do enunciado: driver no construtor, `close()`, um método por consulta, parâmetros em vez de texto montado |

### Fluxo de login

```
Navegador          Streamlit / Orquestrador          MongoDB        Redis
    |-- e-mail e senha -->|                                |              |
    |                     |-- usuarios.find_one(email) --->|              |
    |                     |<-- documento com senha_hash ---|              |
    |                     |   confere PBKDF2 (compare_digest)             |
    |                     |-- HSET sessao:{token} + EXPIRE 1800 --------->|
    |                     |-- SADD usuario:{id}:sessoes, ZADD presenca -->|
    |<-- token na sessão da aba                                           |
    |-- cada clique ----->|-- valida token e renova o TTL --------------->|
```

### Fluxo "Publicar post" (toca os três bancos)

| Ordem | Banco | Comando | Papel |
|---|---|---|---|
| 1 | MongoDB | GridFS `put` (se houver anexo) e `posts.insert_one` | ação principal |
| 2 | Redis | `DEL cache:tags_em_alta` | invalida o cache |
| 3 | Neo4j | `MATCH (:Pessoa {id:$id})-[:CONECTADO_COM]-(outra)` | descobre quem notificar |
| 4 | MongoDB + Redis | `notificacoes.insert_many`, `INCR notif:nao_lidas:{id}`, `LPUSH` + `LTRIM` | efeito colateral (melhor esforço) |

### Todos os fluxos que cruzam bancos

| Ação | MongoDB | Redis | Neo4j |
|---|---|---|---|
| Login | busca usuário, confere senha | cria sessão com TTL, marca presença | não participa |
| Cadastro | insere perfil | não participa | cria nó `:Pessoa` |
| Publicar post | post, anexo e notificações | contador e lista de cada conexão; invalida cache das tags | busca minhas conexões |
| Conectar | notificação | contador do outro; invalida cache | cria o relacionamento |
| Abrir perfil | perfil, se não estiver em cache | cache-aside; presença | habilidades e nº de conexões |
| Montar feed | posts dos ids recebidos | presença dos autores | ids das conexões |
| Editar experiência | `$push` / `$pull` | apaga cache do perfil | cria ou remove `TRABALHA_EM` |
| Editar título | `usuarios` e `posts.autor` | apaga cache do perfil | atualiza `:Pessoa.titulo` |
| Sair | não participa | apaga sessão, remove presença | não participa |

## 6. Requisitos e rastreabilidade

### Requisitos funcionais

Cada requisito aponta o teste automatizado que o comprova (pasta `tests/`).

| Código | Requisito | Critério de aceitação | Teste que comprova |
|---|---|---|---|
| RF01 | Cadastrar conta | a conta existe no MongoDB e no Neo4j; e-mail repetido é recusado sem deixar nó órfão no grafo | `test_cadastro_grava_nos_dois_bancos`, `test_cadastro_com_email_repetido_nao_deixa_no_orfao` |
| RF02 | Autenticar usuário | login válido cria sessão com TTL e presença; credencial inválida é recusada | `test_login_cria_sessao_e_presenca`, `test_login_invalido` |
| RF03 | Manter perfil estendido | experiências, formação e certificações entram e saem do documento; experiência também vira relacionamento no grafo | `test_perfil_flexivel_push_e_pull`, `test_experiencia_vai_para_mongo_e_grafo` |
| RF04 | Publicar post com anexo | post salvo com tags normalizadas; anexo PNG, JPEG ou PDF no GridFS; entrada inválida recusada | `test_publicar_normaliza_tags_e_notifica_conexoes`, `test_publicar_com_anexo`, `test_publicar_recusa_entradas_invalidas` |
| RF05 | Curtir e comentar | curtir alterna; comentar notifica o autor | `test_curtir_alterna_e_comentar`, `test_comentar_notifica_autor_e_pedir_mentoria_notifica_mentor` |
| RF06 | Montar feed | mostra só os meus posts e os das minhas conexões | `test_feed_so_tem_conexoes_e_eu` |
| RF07 | Exibir presença online/offline | está online quem deu sinal nos últimos 90 s; sinal vencido sai da lista | `test_presenca_expira_pela_janela`, `test_painel_presenca_limpa_sinal_vencido` |
| RF08 | Gerenciar sessões ativas | sessão expira, renova o TTL a cada uso e pode ser encerrada | `test_sessao_expira_e_some_da_lista`, `test_validar_renova_ttl`, `test_encerrar_ultima_sessao_marca_offline` |
| RF09 | Contar notificações não lidas | contador sobe em tempo real e zera ao marcar como lidas; lista recente limitada a 20 | `test_notificacoes_contador_e_lista_limitada`, `test_notificacoes_e_marcar_lidas` |
| RF10 | Conectar pessoas | conexão é única, sem direção, e notifica uma vez só | `test_conectar_e_idempotente_e_sem_direcao`, `test_conectar_notifica_uma_vez_so` |
| RF11 | Calcular graus de separação | menor caminho correto; "sem caminho" e pessoa inexistente tratados | `test_menor_caminho`, `test_sem_caminho_e_pessoa_inexistente` |
| RF12 | Recomendar mentores | ordem por pontuação, com o porquê; funciona sem conexões e sem interesses | `test_mentores_pontuacao_e_ordem`, `test_mentores_sem_conexoes_e_sem_interesses` |
| RF13 | Sugerir conexões | amigos de amigos, ordenados por conexões em comum | `test_sugerir_conexoes` |
| RF14 | Mostrar os bastidores | cada ação lista os comandos enviados aos três bancos, com tempo | `test_acoes_aparecem_no_registro_com_os_tres_bancos` |

### Requisitos não funcionais

| Código | Requisito | Critério de aceitação | Onde é garantido |
|---|---|---|---|
| RNF01 | Persistência poliglota | cada dado no banco adequado à sua natureza (seção 2) | `orquestrador.py` |
| RNF02 | Subida em um comando | `docker compose up -d --build` sobe bancos, carga e aplicação, nessa ordem | `docker-compose.yml` (healthcheck e `depends_on`) |
| RNF03 | Tolerância a banco fora do ar | banco parado vira aviso na tela, nunca traceback; depois de uma falha, 10 s sem nova tentativa | `BancoIndisponivel`, `disjuntor.py`; testes `test_*_fora_do_ar_*` |
| RNF04 | Senha nunca em texto puro | banco guarda só `pbkdf2$sal$hash`, 100.000 iterações, sal aleatório | `seguranca.py`; `test_buscar_usuario_nao_devolve_senha` |
| RNF05 | Consulta sem injeção | todo Cypher usa `$parâmetros`; texto com aspas não quebra a consulta | `neo4j_service.py`; `test_habilidade_com_aspas_usa_parametros` |
| RNF06 | Tempo real | painel de presença atualiza sozinho a cada 5 s | `presenca_notificacoes.py` |
| RNF07 | Carga reprodutível e segura | a carga sempre gera o mesmo conteúdo; recusa banco remoto sem `--confirmar-remoto` | `carga_inicial.py`, `enderecos_sao_locais`; `tests/test_carga.py` |
| RNF08 | Acesso só local | todas as portas publicadas apenas em 127.0.0.1 | `docker-compose.yml` |

### Atendimento ao enunciado

O resumo do enunciado está no Anexo A de [`docs/design.md`](docs/design.md).

| Exigência do enunciado | Onde é atendida |
|---|---|
| Python, Streamlit, MongoDB, Redis e Neo4j; Streamlit conectado diretamente aos três | `app/Inicio.py` e `app/servicos/` (drivers oficiais) |
| Código organizado e comentado, com `requirements.txt` ou Docker Compose | os dois; três camadas com comentários em português |
| Scripts de criação de coleções, índices e carga nos três bancos | `scripts/carga_inicial.py` e as três cargas; `criar_esquema` nos serviços |
| Item 3.1: `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`, `NEO4J_DATABASE` | `.env.example` e `app/config.py`; seção [Neo4j AuraDB](#usar-o-neo4j-auradb-em-vez-do-container) |
| Item 3.2: classe de serviço com driver, `close()` e consultas parametrizadas | `Neo4jService`; `MongoService` e `RedisService` seguem o mesmo formato |
| MongoDB: perfil estendido, posts e anexos multimídia | coleções `usuarios`, `posts`; GridFS |
| Redis: presença, sessões e contador de não lidas | `presenca:online`, `sessao:{token}`, `notif:nao_lidas:{id}` |
| Neo4j: `CONECTADO_COM`, `POSSUI_HABILIDADE`, `TRABALHA_EM` e `shortestPath` | `conectar`, `definir_habilidade`, `registrar_trabalho`, `menor_caminho` |
| Três telas mínimas | `feed_perfil.py`, `presenca_notificacoes.py`, `rede_mentores.py` |
| Demonstração com as chamadas nos três bancos | painel Bastidores em todas as telas |
| Defesa oral, todos aptos a responder | [`docs/guia_da_defesa.md`](docs/guia_da_defesa.md) e [`docs/divisao-da-equipe.md`](docs/divisao-da-equipe.md) |

## 7. Casos de uso

| Código | Caso de uso | Ator | Bancos envolvidos |
|---|---|---|---|
| UC01 | Criar conta | Visitante | MongoDB, Neo4j |
| UC02 | Entrar no sistema | Profissional | MongoDB, Redis |
| UC03 | Editar perfil, habilidades e disponibilidade para mentoria | Profissional | MongoDB, Redis, Neo4j |
| UC04 | Publicar post com anexo | Profissional | MongoDB, Redis, Neo4j |
| UC05 | Curtir e comentar post | Profissional | MongoDB, Redis |
| UC06 | Acompanhar presença e notificações | Profissional | Redis, MongoDB |
| UC07 | Encerrar uma sessão ativa | Profissional | Redis |
| UC08 | Ver graus de separação até alguém | Profissional | Neo4j |
| UC09 | Buscar mentor e pedir mentoria | Profissional | Neo4j, MongoDB, Redis |
| UC10 | Conectar-se a outra pessoa | Profissional | Neo4j, MongoDB, Redis |
| UC11 | Sair | Profissional | Redis |

## 8. Modelo de dados

### MongoDB, banco `conecta_talentos`

**Coleção `usuarios`**: a validação `$jsonSchema` exige só `nome`, `email` e `titulo`; o resto é livre
(esquema flexível com garantia mínima). Índice único em `email`.

```json
{
  "_id": "u007",
  "nome": "Marina Albuquerque",
  "email": "marina@exemplo.com",
  "senha_hash": "pbkdf2$<sal>$<hash>",
  "titulo": "Engenheira de Dados Sênior",
  "resumo": "...",
  "localizacao": { "cidade": "João Pessoa", "estado": "PB" },
  "experiencias": [ { "empresa": "DataNorte", "cargo": "Engenheira de Dados",
                      "inicio": "2021-03", "fim": null, "tecnologias": ["Python", "Spark"] } ],
  "formacao": [ { "instituicao": "UNIPÊ", "curso": "Ciência da Computação", "nivel": "Graduação" } ],
  "certificacoes": [ { "nome": "MongoDB Associate Developer", "emissor": "MongoDB", "ano": 2024 } ],
  "criado_em": "ISODate"
}
```

**Coleção `posts`**: `autor` é uma cópia pequena do autor (padrão *extended reference*), para montar o
feed sem buscar cada perfil. Curtidas e comentários são embutidos porque pertencem ao post e são lidos
com ele. Índices `{autor_id: 1, criado_em: -1}`, `{criado_em: -1}` e `{tags: 1}`.

```json
{
  "_id": "ObjectId",
  "autor_id": "u007",
  "autor": { "nome": "Marina Albuquerque", "titulo": "Engenheira de Dados Sênior" },
  "texto": "...",
  "tags": ["dados", "carreira"],
  "anexos": [ { "arquivo_id": "ObjectId (GridFS)", "nome": "grafico.png", "tipo": "image/png", "tamanho": 48213 } ],
  "curtidas": ["u002", "u015"],
  "comentarios": [ { "autor_id": "u002", "autor_nome": "...", "texto": "...", "criado_em": "ISODate" } ],
  "criado_em": "ISODate"
}
```

**Anexos:** GridFS (`fs.files` e `fs.chunks`), porque um documento tem limite de 16 MB e o arquivo não
precisa ser lido junto com o post. O post guarda só a referência.

**Coleção `notificacoes`**: histórico durável. Índice `{usuario_id: 1, criado_em: -1}` e índice TTL de
30 dias em `criado_em`, que apaga sozinho o que é antigo.

```json
{ "_id": "ObjectId", "usuario_id": "u007", "tipo": "conexao | post | curtida | comentario | mentoria",
  "de": { "id": "u002", "nome": "..." }, "texto": "...", "lida": false, "criado_em": "ISODate" }
```

### Redis, chaves

| Chave | Tipo | Conteúdo | Expira |
|---|---|---|---|
| `sessao:{token}` | HASH | `usuario_id`, `nome`, `login_em`, `ultimo_acesso` | 30 min, renovado a cada uso |
| `usuario:{id}:sessoes` | SET | tokens ativos do usuário | não expira |
| `presenca:online` | ZSET | membro = id, score = horário do último sinal | limpeza por score (janela de 90 s) |
| `presenca:visto` | HASH | id → horário em que foi visto por último | não expira |
| `notif:nao_lidas:{id}` | STRING | contador (`INCR`, zera ao ler) | não expira |
| `notif:recentes:{id}` | LIST | últimas 20 notificações em JSON (`LPUSH` + `LTRIM`) | não expira |
| `cache:perfil:{id}` | STRING | JSON do perfil vindo do MongoDB | 5 min; apagado ao editar o perfil |
| `cache:tags_em_alta` | STRING | resultado da agregação das tags | 60 s; apagado ao publicar |

- **Por que ZSET na presença:** com o horário como score, "quem está online" vira uma consulta por faixa (`ZREVRANGEBYSCORE`), sem varrer chaves.
- **Por que `INCR` no contador:** é atômico; duas notificações ao mesmo tempo nunca se perdem.
- **Cache-aside:** a aplicação lê o cache; se faltar, lê o MongoDB e grava no cache. O painel Bastidores mostra "cache HIT" ou "cache MISS".
- **Login em pipeline:** HASH, EXPIRE, SADD e ZADD vão juntos numa transação do Redis.

### Neo4j, grafo

```
(:Pessoa {id, nome, titulo, mentor, anos_experiencia})
(:Habilidade {nome, categoria})
(:Empresa {nome, setor})

(:Pessoa)-[:CONECTADO_COM {desde}]->(:Pessoa)            gravado num sentido, lido sem direção
(:Pessoa)-[:POSSUI_HABILIDADE {nivel: 1..5}]->(:Habilidade)
(:Pessoa)-[:TRABALHA_EM {cargo, desde, ate}]->(:Empresa)  ate nulo = emprego atual
(:Pessoa)-[:QUER_APRENDER]->(:Habilidade)                 extensão: critério da recomendação
```

- **Constraints de unicidade:** `Pessoa.id`, `Habilidade.nome`, `Empresa.nome` (cada uma cria também um índice). Índice em `Pessoa.nome`.
- **`QUER_APRENDER`** foi acrescentado ao modelo do enunciado: sem ele, "recomendar mentor" não teria critério.
- **`nome` e `titulo`** são cópia mínima do MongoDB, para desenhar o grafo sem ir ao outro banco. `titulo` é editável e serve de exemplo de propagação de dado duplicado.

## 9. Consistência entre bancos e tratamento de falhas

Não existe transação que cubra três bancos diferentes. O orquestrador segue duas regras, sempre as mesmas:

1. **Dado que existe em dois bancos fica igual nos dois.** Grava primeiro no MongoDB (fonte da
   verdade); se o Neo4j falhar, desfaz a gravação do MongoDB (compensação) e recusa a ação com
   mensagem clara.
2. **Efeito colateral nunca desfaz a ação principal.** Notificação, contador, presença e cache são
   "melhor esforço": se falharem, a ação continua valendo e a tela mostra um aviso.

| Situação | O que acontece | Teste |
|---|---|---|
| Cadastro: Neo4j falha depois do MongoDB gravar | documento removido do MongoDB; cadastro recusado | `test_cadastro_desfaz_mongo_se_neo4j_falhar` |
| Editar título com Neo4j fora do ar | título volta ao valor anterior no MongoDB; edição recusada | `test_titulo_volta_se_neo4j_falhar` |
| Publicar com Neo4j fora do ar | post salvo; conexões não notificadas; aviso | `test_neo4j_fora_post_e_salvo_sem_notificar` |
| Conectar com Redis fora do ar | conexão mantida; aviso de que não foi possível notificar | `test_redis_fora_conexao_e_mantida_com_aviso` |
| Feed com Neo4j fora do ar | mostra só os meus posts, com aviso | `test_neo4j_fora_feed_mostra_so_meus_posts_com_aviso` |
| Cache corrompido | conta como MISS e lê do MongoDB | `test_cache_do_perfil_que_nao_e_objeto_conta_como_miss` |
| Neo4j subindo ou parando | tratado como fora do ar, sem traceback | `test_neo4j_iniciando_ou_parando_vira_BancoIndisponivel` |

**Disjuntor:** depois de uma falha de conexão, o serviço passa 10 s sem tentar de novo. A primeira tela
com o banco parado ainda espera alguns segundos; as seguintes respondem na hora, com o aviso.

## 10. Segurança

| Tema | Como o projeto trata |
|---|---|
| Senha | PBKDF2-HMAC-SHA256 da biblioteca padrão, 100.000 iterações, sal aleatório de 16 bytes por senha; comparação com `hmac.compare_digest` para não vazar informação pelo tempo de resposta |
| Sessão | token aleatório; dados da sessão só no Redis, com expiração de 30 min sem uso; o usuário vê e encerra as próprias sessões |
| Injeção | Cypher sempre com `$parâmetros`; o único valor fixado no texto é o limite de saltos, um inteiro do próprio código (`_fixar`), porque o Cypher não aceita parâmetro ali |
| Anexo | só PNG, JPEG ou PDF, até 5 MB, com o conteúdo conferido (não só a extensão) |
| Segredos | senhas e endereços vêm do `.env`, que não vai para o repositório; o modelo é o `.env.example` |
| Rede | portas publicadas só em 127.0.0.1 |
| Dados | a carga e os testes apagam dados, por isso se recusam a rodar contra banco remoto sem confirmação explícita |

```python
# app/servicos/seguranca.py
ITERACOES = 100_000

def gerar_hash(senha: str) -> str:
    sal = os.urandom(16)
    return f"pbkdf2${sal.hex()}${_derivar(senha, sal).hex()}"

def conferir_senha(senha: str, senha_hash: str) -> bool:
    formato, sal_hex, hash_hex = senha_hash.split("$")
    ...
    return hmac.compare_digest(_derivar(senha, sal), esperado)
```

## 11. Referência de consultas

O projeto não expõe API REST: o Streamlit chama os serviços diretamente. Esta seção faz o papel de
referência, com as consultas principais de cada banco.

### Neo4j: graus de separação (`menor_caminho`)

```cypher
MATCH (a:Pessoa {id: $origem}), (b:Pessoa {id: $destino})
MATCH caminho = shortestPath((a)-[:CONECTADO_COM*..6]-(b))
RETURN [n IN nodes(caminho) | {id: n.id, nome: n.nome, titulo: n.titulo}] AS pessoas,
       length(caminho) AS graus
```

### Neo4j: recomendação de mentores (`recomendar_mentores`)

```cypher
MATCH (eu:Pessoa {id: $id})
MATCH (m:Pessoa)-[ph:POSSUI_HABILIDADE]->(h:Habilidade)
WHERE m.mentor = true AND m <> eu AND ph.nivel >= 4 AND h.nome IN $habilidades
WITH eu, m, collect({nome: h.nome, nivel: ph.nivel}) AS habilidades, avg(ph.nivel) AS nivel_medio
OPTIONAL MATCH caminho = shortestPath((eu)-[:CONECTADO_COM*..6]-(m))
OPTIONAL MATCH (eu)-[:CONECTADO_COM]-(comum:Pessoa)-[:CONECTADO_COM]-(m)
...
RETURN m.id, m.nome, habilidades, graus, em_comum, via,
       3 * size(habilidades) + nivel_medio + em_comum - coalesce(graus, 6) AS pontuacao
ORDER BY pontuacao DESC, nome ASC LIMIT $limite
```

A pontuação favorece quem domina mais habilidades desejadas, com nível mais alto, mais amigos em
comum e menos graus de distância. Cada resultado traz o porquê: as habilidades, os graus e o primeiro
intermediário ("via").

### Redis: comandos por ação

| Ação | Comandos |
|---|---|
| Login | `HSET sessao:{token} ...`, `EXPIRE sessao:{token} 1800`, `SADD usuario:{id}:sessoes {token}`, `ZADD presenca:online {agora} {id}`, `HSET presenca:visto {id} {agora}` |
| Cada clique | `HSET sessao:{token} ultimo_acesso {agora}`, `EXPIRE sessao:{token} 1800` |
| Quem está online | `ZREMRANGEBYSCORE presenca:online -inf ({agora - 90}` (limpa sinal vencido), depois `ZREVRANGEBYSCORE presenca:online +inf {agora - 90}` |
| Nova notificação | `INCR notif:nao_lidas:{id}`, `LPUSH notif:recentes:{id} {json}`, `LTRIM notif:recentes:{id} 0 19` |
| Marcar como lidas | `SET notif:nao_lidas:{id} 0` |
| Perfil | `GET cache:perfil:{id}`; se faltar, `SET cache:perfil:{id} {json} EX 300` |

### MongoDB: tags em alta

```javascript
db.posts.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", total: { $sum: 1 } } },
  { $sort: { total: -1, _id: 1 } },
  { $limit: 8 }
])
```

Mais consultas prontas para a arguição, com o comando de abrir cada shell, estão em
[`docs/guia_da_defesa.md`](docs/guia_da_defesa.md), seção 5.

## 12. Testes e validação

> Todos os resultados abaixo foram medidos de fato, em 26/11/2026, numa máquina Windows 11 com os
> bancos no Docker. Nenhum número desta seção é estimado.

### Estratégia

| Tipo | Como | Arquivos |
|---|---|---|
| Serviço (integração com o banco real) | cada serviço contra o banco do Docker, com os dados de exemplo, cujas respostas são conhecidas | `test_mongo_service.py`, `test_redis_service.py`, `test_neo4j_service.py` |
| Orquestração | fluxos que cruzam bancos, inclusive compensação e banco fora do ar | `test_orquestrador.py`, `test_disjuntor.py` |
| Interface | as três telas abertas com o `AppTest` do Streamlit | `test_app.py`, `test_pagina_*.py` |
| Infraestrutura | carga, configuração, trava de banco remoto, registro do painel Bastidores | `test_carga.py`, `test_config.py`, `test_registro.py`, `test_bastidores.py` |
| Sistema (navegador) | roteiro da demonstração executado com Playwright num Chromium sem janela | execução fora de `tests/` |

### Resultado da suíte automatizada

```
> .venv\Scripts\python -m pytest -q
159 passed in 380.78s (0:06:20)
```

### Teste de sistema no navegador

| ID | Cenário | Resultado esperado | Status |
|---|---|---|---|
| TS01 | entrar como Ana Beatriz Lima pelo modo demonstração | tela inicial com o nome dela na barra lateral | Passou |
| TS02 | ver o contador de não lidas | "3 não lidas" na barra lateral | Passou |
| TS03 | publicar um post e abrir o painel Bastidores | post no feed; MongoDB, Redis e Neo4j listados no painel | Passou |
| TS04 | abrir a aba Perfil | experiências, formação e habilidades visíveis | Passou |
| TS05 | abrir Presença e Notificações | indicador online, não lidas e "Minhas sessões" | Passou |
| TS06 | graus de separação até Marina e até José; buscar mentores | "Você → Eduarda → Marina: 2 graus"; José sem caminho; mentores listados | Passou |
| TS07 | erros no console do navegador e tracebacks na tela | nenhum | Passou |

### Subida do ambiente

| Verificação | Resultado |
|---|---|
| `docker compose up -d --build` a partir do zero (sem imagem local) | imagem construída uma vez; `carga` terminou com código 0; `app` no ar |
| Correção aplicada em 26/11/2026 | antes, `carga` e `app` construíam a mesma imagem em paralelo e a primeira subida falhava com "already exists" |

## 13. Estrutura de pastas

```
conecta-talentos/
├── docker-compose.yml        bancos + carga + app (+ perfil "ferramentas")
├── Dockerfile                imagem da aplicação (python:3.11-slim)
├── requirements.txt          versões fixadas
├── .env.example              modelo do .env (endereços, senhas, MODO_DEMO)
├── .streamlit/config.toml    tema e limite de upload (5 MB)
├── app/
│   ├── Inicio.py             ponto de entrada: login, barra lateral, navegação
│   ├── config.py             lê o .env; constantes e trava de endereço local
│   ├── estado.py             serviços e usuário logado de cada aba
│   ├── paginas/
│   │   ├── entrada.py                login, cadastro e "Entrar como..."
│   │   ├── feed_perfil.py            Tela 1: Feed e Perfil
│   │   ├── presenca_notificacoes.py  Tela 2: Presença e Notificações
│   │   └── rede_mentores.py          Tela 3: Rede e Mentores
│   ├── componentes/          bastidores.py, cartoes.py, grafo.py
│   └── servicos/
│       ├── mongo_service.py  redis_service.py  neo4j_service.py
│       ├── orquestrador.py   ações que cruzam bancos e a regra de consistência
│       ├── registro.py       o que alimenta o painel Bastidores
│       ├── disjuntor.py      pausa de 10 s depois de uma falha de conexão
│       ├── seguranca.py      hash de senha (PBKDF2)
│       └── erros.py          BancoIndisponivel, ErroDeNegocio, EmailJaCadastrado
├── scripts/
│   ├── dados_exemplo.py      dados fictícios, uma fonte só para os três bancos
│   ├── carga_mongo.py  carga_redis.py  carga_neo4j.py
│   └── carga_inicial.py      roda as três (com a trava de banco remoto)
├── tests/                    pytest + AppTest (159 testes)
└── docs/
    ├── design.md                       design aprovado
    ├── guia_da_defesa.md               roteiro da demo, perguntas prováveis, consultas prontas
    ├── divisao-da-equipe.md            responsabilidade de cada integrante
    ├── documentacao.html               esta documentação, formatada
    └── Conecta_Talentos_Documentacao.pdf  esta documentação, em PDF
```

## 14. Como executar

### Pré-requisitos

- **Docker Desktop** aberto, com Docker Compose (testado com Docker 29).
- Para rodar os testes ou o Streamlit fora do container: **Python 3.11**.
- Portas 8501, 27017, 6379, 7474 e 7687 livres.

Nada depende de internet depois que as imagens foram baixadas.

### Subir tudo (um comando)

Na primeira vez, crie o `.env` a partir do modelo. Ele traz as senhas do Neo4j e da demonstração e já
funciona como está:

```bash
cp .env.example .env              # PowerShell: Copy-Item .env.example .env
```

Depois, sempre:

```bash
docker compose up -d --build
docker compose ps -a
```

O que acontece, nesta ordem:

1. `mongo`, `redis` e `neo4j` sobem e o Compose espera os três ficarem `healthy`.
2. `carga` roda `python scripts/carga_inicial.py --se-vazio` e termina. Na primeira vez, cria coleções,
   validação, índices e constraints e carrega os dados de exemplo. Nas próximas, como o MongoDB já tem
   usuários, não apaga nada e só escreve `Carga ignorada: o banco já tem dados.`
3. `app` (Streamlit) sobe só depois que a `carga` terminou com código 0.

Só o serviço `app` constrói a imagem `conecta-talentos:local`; a `carga` usa a mesma imagem
(`pull_policy: never`). Os três bancos aparecem `(healthy)`, a `carga` aparece `Exited (0)` e o `app`
aparece `Up (healthy)`. Abra **http://127.0.0.1:8501**.

| Comando | Para quê |
|---|---|
| `docker compose logs carga` | ver o resumo da carga (quantos usuários, posts, conexões...) |
| `docker compose logs -f app` | acompanhar o log do Streamlit |
| `docker compose restart app` | reiniciar só a aplicação; os dados continuam |
| `docker compose stop` | parar tudo sem apagar nada |
| `docker compose down` | remover os containers; os dados ficam nos volumes |
| `docker compose down -v` | remover containers **e volumes** (apaga os dados; o próximo `up` recarrega tudo) |

O Compose entrega `TZ` (fuso horário) aos containers `app` e `carga`, com padrão `America/Fortaleza`
(UTC-3); sem ele, os horários da tela sairiam em UTC. Para outro fuso, defina a variável só para o
comando do Compose (`$env:TZ = "America/Manaus"` no PowerShell). Não deixe essa variável definida num
terminal em que você vai rodar o Streamlit na máquina, nem a ponha no `.env`: no Windows, um nome de
fuso no ambiente faz o Python local mostrar os horários em UTC.

### Desenvolver (bancos no Docker, Streamlit na máquina)

```powershell
docker compose up -d mongo redis neo4j     # só os bancos
python -m venv .venv
.venv\Scripts\Activate.ps1                 # no Git Bash: source .venv/Scripts/activate
pip install -r requirements.txt
python scripts/carga_inicial.py            # apaga e recarrega os dados de exemplo
streamlit run app/Inicio.py
```

Se o container `app` estiver no ar, ele já ocupa a porta 8501: pare-o antes (`docker compose stop app`)
ou use outra porta (`streamlit run app/Inicio.py --server.port 8502`).

Fora do Docker a aplicação lê o `.env`, que aponta para `127.0.0.1`. Usamos `127.0.0.1` e não
`localhost` de propósito: no Windows, `localhost` tenta IPv6 primeiro e cada primeira conexão
esperava 2 segundos.

### Rodar os testes

```powershell
.venv\Scripts\python -m pytest -q
```

> **Atenção:** os testes rodam sobre os mesmos bancos da demonstração e **recarregam os dados de
> exemplo** no começo e no fim. Tudo o que foi criado pela aplicação (contas, posts, conexões,
> notificações) é apagado. Os testes se recusam a rodar se algum endereço não for local.

### Carga inicial e a trava de banco remoto

`python scripts/carga_inicial.py` apaga os três bancos e recria tudo: coleções com validação
`$jsonSchema`, índices (inclusive o TTL das notificações), constraints do grafo e os dados de exemplo.
O conteúdo é sempre o mesmo: 30 pessoas, 53 conexões, 25 habilidades, 12 empresas, 33 empregos,
40 posts, 3 imagens no GridFS e 3 notificações não lidas para a Ana. Mudam só o sal de cada hash de
senha, os bytes exatos das imagens geradas e os horários, calculados a partir do momento da carga.

| Opção | Efeito |
|---|---|
| (nenhuma) | apaga e recarrega os três bancos |
| `--se-vazio` | não faz nada se o MongoDB já tiver usuários (é o que o Compose usa) |
| `--confirmar-remoto` | permite rodar contra bancos que não são locais |

**Trava de segurança:** como a carga apaga dados, ela só roda direto quando os três endereços são
locais (`localhost`, `127.0.0.1`, `::1` ou os nomes dos containers `mongo`, `redis`, `neo4j`). Se algum
apontar para fora, o script para e só continua com `--confirmar-remoto`. A verificação está em
`enderecos_sao_locais` (`app/config.py`).

Para recarregar os dados com tudo rodando no Docker:

```powershell
docker compose run --rm carga python scripts/carga_inicial.py
```

### Variáveis de ambiente (`.env`)

| Variável | Exemplo | Para quê |
|---|---|---|
| `MONGO_URI` | `mongodb://127.0.0.1:27017` | endereço do MongoDB |
| `MONGO_DB` | `conecta_talentos` | nome do banco |
| `REDIS_URL` | `redis://127.0.0.1:6379/0` | endereço do Redis |
| `NEO4J_URI` | `bolt://127.0.0.1:7687` | endereço do Neo4j (item 3.1 do enunciado) |
| `NEO4J_USERNAME`, `NEO4J_PASSWORD`, `NEO4J_DATABASE` | ver `.env.example` | credenciais do Neo4j |
| `MODO_DEMO` | `1` | liga o "Entrar como..." |
| `SENHA_DEMO` | ver `.env.example` | senha dos 30 usuários de exemplo |

### Usar o Neo4j AuraDB em vez do container

O enunciado aceita Neo4j local ou no AuraDB. As quatro variáveis do item 3.1 ficam no `.env`:

```
NEO4J_URI=neo4j+s://<sua-instancia>.databases.neo4j.io
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=<senha da instância>
NEO4J_DATABASE=neo4j
```

O Aura funciona **só no modo "Desenvolver"**: Streamlit fora do Docker, com o `.env` apontando para o
Aura e o MongoDB e o Redis no Docker. No modo "Subir tudo" ele não é suportado, porque o
`docker-compose.yml` fixa `NEO4J_URI=bolt://neo4j:7687` para os serviços `app` e `carga`.

A carga recusa endereços remotos e só continua com `--confirmar-remoto`. **Cuidado: com essa opção a
carga APAGA todos os dados daquela instância do Aura** (e também o MongoDB e o Redis locais) antes de
gravar os dados de exemplo. Os testes nunca rodam contra o Aura.

### Endereços

Todas as portas são publicadas só em `127.0.0.1`: ninguém de fora desta máquina acessa.

| O quê | Endereço | Observação |
|---|---|---|
| Aplicação | http://127.0.0.1:8501 | |
| Neo4j Browser | http://127.0.0.1:7474 | usuário `neo4j`, senha em `NEO4J_PASSWORD`; conectar em `bolt://127.0.0.1:7687` |
| MongoDB | `mongodb://127.0.0.1:27017` | banco `conecta_talentos`, sem senha |
| Redis | `redis://127.0.0.1:6379/0` | sem senha |
| Mongo Express | http://127.0.0.1:8081 | só com o perfil `ferramentas` |
| Redis Insight | http://127.0.0.1:5540 | só com o perfil `ferramentas` |

**Ferramentas opcionais** para olhar os dados por fora durante a demonstração:

```powershell
docker compose --profile ferramentas up -d mongo-express redisinsight    # sobe as duas
docker compose --profile ferramentas stop mongo-express redisinsight     # para as duas
```

Dar o nome dos dois serviços evita reiniciar o `app`, o que desconectaria quem estiver com a aplicação
aberta. O Mongo Express abre direto no banco `conecta_talentos`. O Redis Insight pede, na primeira
abertura, que você aceite os termos de uso; a conexão `conecta-talentos` (host `redis`, porta `6379`)
já vem configurada pelo Compose.

## 15. Instruções de uso e roteiro da demonstração

### Como entrar

Os 30 usuários de exemplo têm e-mail `primeiro-nome@exemplo.com`, sem acento, e todos usam a senha de
demonstração da variável `SENHA_DEMO` do `.env.example`.

Com `MODO_DEMO=1` (o padrão), a tela de entrada tem o bloco **"Modo demonstração"**: escolha uma pessoa
em **"Entrar como..."** e clique em **"Entrar como esta pessoa"**. Ele passa pelo mesmo login do
formulário. Contas criadas na aba **"Criar conta"** têm senha própria e entram pelo formulário.

| Pessoa | E-mail | Por que é útil na demonstração |
|---|---|---|
| Ana Beatriz Lima | `ana@exemplo.com` | júnior; quer aprender Neo4j, Machine Learning e Kubernetes; começa com 3 notificações |
| Bruno Carvalho | `bruno@exemplo.com` | conexão da Ana; bom para a segunda aba do navegador |
| Marina Albuquerque | `marina@exemplo.com` | mentora sênior, com emprego anterior no histórico |
| Otávio Lucena | `otavio@exemplo.com` | estagiário; quer aprender React, Node.js e Docker |
| José Tavares | `jose@exemplo.com` | sem conexões: mostra o caso "não há caminho" |

### Roteiro (cerca de 5 minutos)

| Passo | O que fazer | Banco em destaque | Quem narra |
|---|---|---|---|
| 1 | entrar como Ana | MongoDB + Redis | Paulo |
| 2 | feed e o cache das tags em alta | MongoDB + Redis | Paulo |
| 3 | perfil e o cache do perfil (MISS, depois HIT) | MongoDB | Flávia |
| 4 | Bruno publica na segunda aba; o sininho da Ana sobe | Redis | Eduardo |
| 5 | marcar notificações como lidas | Redis + MongoDB | Eduardo |
| 6 | graus de separação até Marina e até José | Neo4j | Joalisson |
| 7 | buscar mentores e conectar | Neo4j + os três | Joalisson |
| 8 | sair | Redis | Paulo |

Em cada passo, abra o painel **Bastidores** para mostrar os comandos enviados a cada banco. O roteiro
detalhado, com o que dizer em cada passo, está em [`docs/guia_da_defesa.md`](docs/guia_da_defesa.md),
seção 2.

### Antes da apresentação

```powershell
docker compose ps -a                                           # tudo saudável
docker compose run --rm carga python scripts/carga_inicial.py  # dados de exemplo limpos
```

## 16. Limitações e trabalhos futuros

### Limitações conhecidas (decisões conscientes)

- **O nome não é editável.** Ele está copiado em posts, comentários, notificações, sessão e grafo. O título é editável e serve de exemplo de propagação de dado duplicado.
- **Recarregar a página (F5) desconecta.** O token fica na sessão da aba do Streamlit; a sessão no Redis expira em 30 minutos sem uso ou pode ser encerrada pela tela de Presença.
- **A senha do Neo4j não pode ter espaço, aspas nem `$`**, porque entra no comando de healthcheck do Compose. O Neo4j só grava a senha na primeira vez que o volume é criado: depois de trocar `NEO4J_PASSWORD`, é preciso `docker compose down -v` (que apaga os dados).
- **Projeto didático, não preparado para produção:** sem HTTPS, sem recuperação de senha, MongoDB e Redis sem autenticação (portas abertas só para esta máquina).
- **Neo4j AuraDB** funciona só com o Streamlit fora do Docker.

### Trabalhos futuros

- Sessão que sobrevive ao F5 (token em cookie seguro).
- Autenticação no MongoDB e no Redis, e HTTPS.
- Edição do nome com propagação para todas as cópias.
- Algoritmos do Neo4j Graph Data Science (por exemplo, centralidade para achar as "pontes" da rede).
- Notificações em tempo real por Redis Pub/Sub no lugar da atualização a cada 5 s.

## 17. Referências

- SADALAGE, Pramod J.; FOWLER, Martin. **NoSQL Distilled: A Brief Guide to the Emerging World of Polyglot Persistence**. Addison-Wesley, 2012.
- ROBINSON, Ian; WEBBER, Jim; EIFREM, Emil. **Graph Databases**. 2. ed. O'Reilly, 2015.
- KLEPPMANN, Martin. **Designing Data-Intensive Applications**. O'Reilly, 2017.
- MONGODB. **MongoDB Manual**: Schema Validation, Indexes, TTL Indexes, GridFS, Aggregation Pipeline.
- REDIS. **Redis Documentation**: Data Types (Hash, Set, Sorted Set, List, String), EXPIRE, Pipelines e Transactions.
- NEO4J. **Cypher Manual**: shortestPath, MERGE, Constraints.
- STREAMLIT. **Streamlit Documentation**: Session State, Fragments, AppTest.
- OWASP FOUNDATION. **Password Storage Cheat Sheet**.

---

**Conecta Talentos**: rede social profissional e plataforma de mentoria.
Projeto final da disciplina Implementação de Bancos de Dados NoSQL.

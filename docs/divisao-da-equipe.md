# Divisão da equipe: quem responde por qual parte

Cada pessoa é **dona** de uma parte: estuda o código dela até conseguir explicar cada linha,
responde as perguntas da arguição sobre ela e narra o trecho da demonstração em que ela aparece.

A matriz de avaliação dá 30% à defesa oral, e as perguntas são **individuais**. Por isso, além da
própria parte, todo mundo precisa dominar o tronco comum do fim deste documento.

## Resumo

| Pessoa | Parte | Peso na avaliação que mais toca |
|---|---|---|
| Flávia | MongoDB: documentos, esquema e anexos | Modelagem de dados (20%) |
| Eduardo | Redis: sessão, presença, notificações e cache | Modelagem de dados (20%) |
| Joalisson | Neo4j: grafo, Cypher e recomendação | Modelagem e Cypher (20%) |
| Arthur | Orquestrador: integração entre os três bancos | Integração arquitetural (25%) |
| Paulo | Interface Streamlit: telas, login e painel Bastidores | Aplicação Streamlit (25%) |
| Luis | Infraestrutura, carga de dados e testes | Aplicação e entrega (25%) |

---

## Flávia: MongoDB

**Arquivos**
- `app/servicos/mongo_service.py`: coleções `usuarios`, `posts` e `notificacoes`, GridFS
- `scripts/carga_mongo.py`
- `docs/design.md`, seção 6.1 (modelo do MongoDB)

**O que estudar**
- Por que perfil e post são documento: forma variável (experiências, formação, certificações),
  lidos inteiros, sem JOIN
- Curtidas e comentários **embutidos** no post, e não em coleção separada: quando embutir e
  quando referenciar
- Validação com `$jsonSchema` na criação da coleção
- Índices: o único em `email` e o TTL das notificações (`expireAfterSeconds`)
- GridFS: por que anexo não vai dentro do documento (limite de 16 MB por documento)

**Na arguição:** `docs/guia_da_defesa.md`, perguntas da seção "MongoDB" e consultas `mongosh` da
seção 5.

**Na demonstração:** passo 3 (Perfil e o cache do perfil), explicando a parte do MongoDB.

---

## Eduardo: Redis

**Arquivos**
- `app/servicos/redis_service.py`
- `scripts/carga_redis.py`
- `app/paginas/presenca_notificacoes.py` (a tela que lê o Redis)
- `docs/design.md`, seção 6.2 (chaves do Redis)

**O que estudar**
- Cada estrutura e o motivo da escolha:
  - ZSET `presenca:online` (score = horário, então "quem está online" é um intervalo)
  - HASH `sessao:{token}` com TTL e SET `usuario:{id}:sessoes`
  - STRING `notif:nao_lidas:{id}` com `INCR` (atômico, sem condição de corrida)
- TTL e renovação da sessão a cada uso (`EXPIRE` em pipeline)
- Cache de leitura do perfil e das tags: quando é apagado (invalidação) e quando expira sozinho
- Por que esse dado pode ser perdido sem prejuízo, e por que o histórico de notificações também
  fica no MongoDB

**Na arguição:** `docs/guia_da_defesa.md`, perguntas da seção "Redis" e comandos `redis-cli` da
seção 5.

**Na demonstração:** passos 4 e 5 (o Bruno publica, a Ana vê o sininho subir, depois "marcar
como lidas").

---

## Joalisson: Neo4j

**Arquivos**
- `app/servicos/neo4j_service.py`
- `scripts/carga_neo4j.py`
- `app/paginas/rede_mentores.py` e `app/componentes/grafo.py` (desenho da rede com pyvis)
- `docs/design.md`, seção 6.3 (modelo do grafo)

**O que estudar**
- O modelo:
  - `(:Pessoa)-[:CONECTADO_COM]->(:Pessoa)`
  - `-[:POSSUI_HABILIDADE {nivel}]->(:Habilidade)`
  - `-[:TRABALHA_EM]->(:Empresa)`
  - `-[:QUER_APRENDER]->`
- Conexão gravada num sentido só e lida sem direção (`-[:CONECTADO_COM]-`)
- `shortestPath` em `menor_caminho`: graus de separação e o caso "não há caminho"
- `recomendar_mentores`: habilidade desejada, caminho até o mentor e amigos em comum
- `MERGE` contra `CREATE`, constraints de unicidade e Index-Free Adjacency (o conceito que o
  enunciado cita)
- Por que o limite de saltos (`*..6`) não aceita `$parâmetro` (função `_fixar`)

**Na arguição:** `docs/guia_da_defesa.md`, perguntas da seção "Neo4j" e consultas Cypher da seção 5.
É a parte com mais perguntas prováveis.

**Na demonstração:** passos 6 e 7 (graus de separação, mentores e "Conectar").

---

## Arthur: orquestrador e integração

**Arquivos**
- `app/servicos/orquestrador.py`: um método por ação que cruza bancos
- `app/servicos/erros.py` e `app/servicos/disjuntor.py`
- `docs/design.md`, seções 5 (arquitetura), 8 (fluxos que cruzam os três bancos) e
  9 (tratamento de erros)

**O que estudar**
- Persistência poliglota: a tabela "Por que este dado está neste banco"
  (`docs/guia_da_defesa.md`, seção 3)
- O `id` do usuário como chave que liga os três bancos (`_id`, propriedade `id`, sufixo de chave)
- `publicar_post` e `conectar`, linha a linha: qual banco é a ação principal e qual é efeito
  colateral
- Regra de consistência e compensação: o que acontece quando um banco falha no meio da ação
- Disjuntor: por que, depois de uma falha, a aplicação espera 10 s antes de tentar de novo

**Na arguição:** `docs/guia_da_defesa.md`, perguntas da seção "Arquitetura e consistência". Vale
25% da nota.

**Na apresentação:** o bloco "Arquitetura e modelagem", abrindo com o desenho das três camadas
(páginas, orquestrador, serviços).

---

## Paulo: interface Streamlit

**Arquivos**
- `app/Inicio.py` (entrada, barra lateral, navegação) e `app/estado.py`
- `app/paginas/entrada.py` (login, cadastro, "Entrar como…") e `app/paginas/feed_perfil.py`
- `app/componentes/bastidores.py`, `app/componentes/cartoes.py` e `app/servicos/registro.py`
- `app/servicos/seguranca.py` (hash de senha PBKDF2)
- `docs/design.md`, seção 7 (telas)

**O que estudar**
- Modelo de execução do Streamlit: o script roda de novo a cada clique; `st.session_state`,
  `st.rerun()` e `st.fragment` (a tela de presença atualiza sozinha a cada 5 s)
- Por que as páginas não importam driver de banco
- Como o painel Bastidores registra cada comando e o tempo dele (`registro.py`)
- Banco fora do ar vira aviso na tela, e não traceback (`BancoIndisponivel`)
- Login: senha com PBKDF2 e sal, token de sessão no Redis

**Na arguição:** `docs/guia_da_defesa.md`, perguntas da seção "Aplicação e testes" que falam de
tela e de sessão.

**Na demonstração:** conduz o navegador. Faz os passos 1, 2 e 8 (login, feed e cache das tags,
sair) e passa a narração para o dono de cada banco nos outros passos.

---

## Luis: infraestrutura, carga e testes

**Arquivos**
- `docker-compose.yml` e `Dockerfile`
- `app/config.py` (leitura do `.env` e trava de banco remoto)
- `scripts/carga_inicial.py` e `scripts/dados_exemplo.py`
- `tests/` (159 testes, `pytest` e `AppTest`)
- `docs/design.md`, seções 10 (execução e entrega) e 11 (testes)

**O que estudar**
- Ordem de subida no Compose: healthcheck dos bancos, `carga` com `--se-vazio`, `app` só depois
  da carga terminar com código 0
- Por que só o `app` constrói a imagem e a `carga` usa `pull_policy: never` (correção de
  26/11/2026)
- Trava de segurança da carga: `enderecos_sao_locais` e `--confirmar-remoto`
- Os dados de exemplo: 30 pessoas, 53 conexões, 40 posts; quem é útil para a demonstração
- O que os testes cobrem, como rodam contra os bancos do Docker e por que recarregam os dados

**Na arguição:** `docs/guia_da_defesa.md`, seção 1 (antes de começar) e perguntas da seção
"Aplicação e testes" sobre entrega e testes.

**Na apresentação:** abre com a introdução e o problema de negócio (Estudo de Caso 02) e garante
o ambiente no ar antes de começar (`docker compose ps -a` com tudo saudável).

---

## Tronco comum: todo mundo precisa saber

1. Explicar em uma frase o papel de cada banco no projeto e por que ele é o certo para aquele dado.
2. Contar o fluxo "Publicar post" de ponta a ponta:
   - MongoDB grava o post
   - Redis apaga o cache das tags
   - Neo4j diz quem são as conexões
   - MongoDB e Redis gravam e contam as notificações
3. Abrir o painel Bastidores e ler o que cada banco fez.
4. Subir o projeto com `docker compose up -d --build` e saber o que fazer se uma parte falhar.

## Como estudar a própria parte

1. Ler a seção do `docs/design.md` indicada.
2. Ler o código da parte, linha a linha, com a aplicação aberta para ver o efeito na tela.
3. Rodar os testes da parte. O Compose precisa estar no ar. Exemplo:
   `.venv\Scripts\python -m pytest tests/test_neo4j_service.py -q`.
4. Responder em voz alta as perguntas da seção correspondente do guia, sem olhar a resposta.
5. Trocar de dupla com outra pessoa e fazer perguntas sobre a parte dela.

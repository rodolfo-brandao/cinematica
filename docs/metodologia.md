# 3 Metodologia

Esta pesquisa é aplicada e de caráter experimental. Desenvolveu-se o Cinematica, sistema que responde a perguntas em linguagem natural sobre um grafo de conhecimento de cinema, e o sistema foi usado como ambiente controlado para comparar dois modelos de linguagem na consulta fundamentada (*grounded*) a grafos. A solução tem três camadas: um pipeline offline que constrói o grafo a partir de bases públicas, um agente de raciocínio que consulta o grafo por meio de ferramentas e uma interface de acesso (Figura 1).

Figura 1. Arquitetura geral do Cinematica. [Inserir o artboard "Visão geral" de `docs/canvas/`.]

## 3.1 Fontes de dados

A base primária são os conjuntos de dados não comerciais do IMDb (https://datasets.imdbws.com), obtidos em [DATA DO SNAPSHOT] e usados apenas para fins acadêmicos, conforme a licença. Foram empregados quatro arquivos: `title.basics` (metadados de títulos), `title.ratings` (avaliações), `title.principals` (vínculos entre pessoas e títulos) e `name.basics` (dados de pessoas).

Os atributos que o IMDb não fornece (sinopse, palavras-chave, produtoras, idiomas, países de produção, franquias e dados financeiros) vieram da API pública do The Movie Database (TMDb). As duas bases são ligadas pelo identificador do IMDb (`tconst`), consultado no endpoint `/find` do TMDb.

## 3.2 Construção do corpus

O corpus foi construído por um pipeline em Python com cinco etapas sequenciais.

Na compilação, os arquivos `.tsv.gz` são lidos linha a linha, em streaming, sem que nenhum precise ser carregado inteiro em memória. Ficam apenas os registros com `titleType = movie`; curtas-metragens, séries e episódios são descartados. Os quatro arquivos são indexados pelo identificador do filme, e só se retêm as pessoas que aparecem em algum filme.

No enriquecimento, os filmes são processados em lotes de 500, e cada lote é gravado como um arquivo JSONL independente (*shard*). O TMDb é consultado de forma assíncrona, com no máximo 20 requisições simultâneas, que é o limite da própria API. Falhas transitórias (HTTP 429 e 5xx) são repetidas até quatro vezes, com espera exponencial entre 1 e 30 segundos. Os lotes derivam da lista ordenada de identificadores, de modo que um lote corresponde sempre aos mesmos filmes e os já gravados são ignorados nas execuções seguintes. O processo pode, assim, ser interrompido e retomado, ou executado em sessões parciais.

Na consolidação, os *shards* são concatenados em ordem determinística num único arquivo. A gravação é atômica: o conteúdo vai primeiro para um arquivo temporário e só depois é movido para o destino, e uma interrupção no meio do processo não corrompe o resultado.

Na carga, os registros entram no Neo4j em lotes de 1.000, sempre com a operação `MERGE`. Reexecutar a carga sobre a mesma entrada, ou sobre uma entrada ampliada, não duplica nós nem relações.

Na vetorização, as sinopses são convertidas em vetores densos pelo modelo `nomic-embed-text`, executado localmente via Ollama, e armazenadas no próprio nó do filme. A etapa processa somente filmes ainda sem vetor e também pode ser retomada.

O corpus resultante está descrito na Tabela 1.

Tabela 1. Composição do corpus consolidado

| Indicador | Valor | % dos filmes |
| --- | ---: | ---: |
| Filmes | 751.556 | 100,0 |
| Com avaliação no IMDb | 347.439 | 46,2 |
| Correspondidos no TMDb | 382.224 | 50,9 |
| Com sinopse (vetorizáveis) | 352.589 | 46,9 |
| Com palavras-chave | 149.192 | 19,9 |
| Pertencentes a uma franquia | 18.678 | 2,5 |
| Vínculos de elenco e equipe | 8.639.752 | — |
| Pessoas distintas | 2.410.658 | — |

Fonte: elaborado pelo autor a partir do arquivo consolidado. Os anos vão de 1894 a 2032; os posteriores ao snapshot correspondem a lançamentos anunciados.

## 3.3 Modelagem do grafo

O grafo segue o modelo de grafo de propriedades rotuladas, com `Movie` como nó central, identificado pelo `tconst`. Cada dimensão relevante para consultas relacionais virou um nó próprio: `Person`, `Genre`, `Language`, `Country`, `ProductionCompany`, `Keyword` e `Collection`. Com isso, uma pergunta como "quais diretores trabalharam com determinado diretor de fotografia" se resolve por travessia direta no grafo.

As relações entre `Person` e `Movie` são tipadas pela categoria de participação registrada no IMDb (`director` gera `DIRECTED`, `actor` gera `ACTED_IN`, e assim por diante), em dez tipos específicos, além de `WORKED_ON` como categoria residual. O nono rótulo, `Review`, é criado sob demanda pelo agente (Seção 3.5).

O banco mantém restrições de unicidade sobre os identificadores de cada rótulo e índices de texto completo sobre nomes de pessoas e títulos de filmes. Esses índices sustentam a resolução de entidades com tolerância a variações de grafia e de caixa.

O grafo tem dois sistemas de avaliação independentes, o do IMDb (`average_rating`, `num_votes`) e o do TMDb (`vote_average`, `vote_count`), e isso afetou o projeto do agente. Uma nota alta com poucos votos não indica aclamação, por isso a descrição do esquema entregue ao modelo instrui que critérios como "bem avaliado" sejam combinados a um volume mínimo de votos.

## 3.4 Busca semântica

Perguntas temáticas, como "filmes sobre memória e luto", não se traduzem bem em filtros estruturais. Para elas, criou-se um índice vetorial de 768 dimensões sobre os embeddings das sinopses. A similaridade entre o vetor da consulta $\mathbf{q}$ e o de cada sinopse $\mathbf{d}$ é o cosseno:

$$\text{sim}(\mathbf{q}, \mathbf{d}) = \frac{\mathbf{q} \cdot \mathbf{d}}{\lVert \mathbf{q} \rVert \, \lVert \mathbf{d} \rVert}$$

Indexação e consulta usam o mesmo modelo de embedding, o que mantém os dois vetores no mesmo espaço. A busca devolve os dez filmes mais próximos e alcança apenas os 46,9% do corpus que têm sinopse.

## 3.5 Arquitetura do agente

O agente é um grafo de estados implementado na biblioteca LangGraph, com cinco estágios, cada um correspondente a uma chamada ao modelo de linguagem (Figura 2).

Foram avaliados dois modelos: o `claude-sonnet-5`, da Anthropic, e o `nemotron-3.5-super-vl`, da NVIDIA, este acessado pelo OpenRouter. Ambos são chamados pela mesma interface, a API Messages da Anthropic, e rodam com o mesmo agente, as mesmas ferramentas e os mesmos prompts.

Figura 2. Pipeline do agente. [Inserir o artboard "Pipeline do agente" de `docs/canvas/`.]

1. Planejamento (`plan`): classifica a pergunta como de múltiplos saltos (travessia), analítica (agregação ou ordenação), temática (semântica) ou híbrida, e lista as entidades nomeadas a resolver.
2. Resolução (`resolve`): associa cada pessoa ou filme mencionado ao nó canônico correspondente por busca em texto completo, devolvendo até cinco candidatos com atributos de desambiguação, como ano de nascimento ou de lançamento.
3. Consulta (`query`): executa um ciclo de uso de ferramentas de até oito iterações, em que o modelo escreve consultas Cypher, observa resultados ou erros e corrige as consultas.
4. Verificação (`verify`): avalia se as linhas recuperadas satisfazem todas as restrições da pergunta.
5. Composição (`compose`): redige a resposta final apenas com os fatos presentes nas linhas verificadas.

O controle de qualidade depende do roteamento após a verificação. Um resultado aprovado segue para a composição. Um resultado reprovado volta ao estágio de consulta com a justificativa da reprovação, em até três tentativas; esgotado o limite, o fluxo vai para um nó de contingência (`fallback`), que devolve uma resposta padrão informando que não foi encontrada resposta confiável, sem compor nada a partir de dados não verificados. Antes de chamar o modelo, a verificação aplica uma regra determinística: resultado vazio é reprovado sem custo de inferência.

O agente tem oito ferramentas (Quadro 1). Quatro leem o grafo; as outras quatro acessam o TMDb sob demanda, e duas delas gravam o resultado no grafo.

Quadro 1. Ferramentas disponíveis ao agente

| Ferramenta | Tipo | Função |
| --- | --- | --- |
| `get_schema` | Leitura do grafo | Fornece rótulos, propriedades e relações reais do grafo |
| `resolve_entity` | Leitura do grafo | Resolve nomes livres em nós canônicos |
| `run_cypher` | Leitura do grafo | Executa consultas Cypher somente leitura |
| `vector_search` | Leitura do grafo | Recupera filmes semanticamente próximos de um tema |
| `search_external_movie` | Consulta externa | Busca no TMDb um filme ausente do grafo |
| `ingest_movie` | Escrita no grafo | Incorpora esse filme ao grafo |
| `fetch_reviews` | Consulta externa | Obtém resenhas públicas do TMDb (até 20, truncadas em 2.000 caracteres) |
| `save_movie_sentiment` | Escrita no grafo | Persiste o julgamento de sentimento formulado pelo modelo |

Fonte: elaborado pelo autor.

As ferramentas externas tratam perguntas sobre filmes fora do corpus e sobre a recepção do público. Nas perguntas de recepção, o próprio modelo lê as resenhas e emite um rótulo (positivo, misto ou negativo), uma pontuação entre −1 e 1 e uma justificativa, que ficam gravados no grafo. Como se trata de um julgamento do modelo sobre uma amostra de resenhas, sem rigor estatístico, a descrição do esquema orienta que as respostas baseadas nesse dado venham com ressalva.

## 3.6 Mecanismos de fundamentação e robustez

O modelo escreve consultas contra um banco de dados real, e por isso as salvaguardas foram organizadas em camadas.

A ferramenta `run_cypher` só lê. Uma lista de bloqueio rejeita cláusulas de escrita, a consulta é validada com `EXPLAIN` antes de executar, e a sessão do banco opera em modo de leitura, que é a garantia definitiva. As únicas vias de escrita são as ferramentas dedicadas do Quadro 1.

Os erros voltam ao modelo como informação para correção, sem interromper o ciclo. Isso vale para erros de sintaxe ou de execução do Cypher, para avisos do planejador do Neo4j (por exemplo, rótulos ou relações inexistentes, que de outro modo produziriam um resultado vazio sem nenhum sinal) e para argumentos inválidos ou inventados nas chamadas de ferramentas.

Os resultados entregues ao modelo também passam por tratamento. São limitados a 50 linhas, os vetores de embedding são removidos (uma consulta que devolva nós completos poderia ocupar centenas de milhares de tokens) e os tipos temporais do banco são convertidos para texto padronizado.

## 3.7 Instrumentação e protocolo de avaliação

Cada execução registra em log a pergunta, cada chamada de ferramenta com argumentos e resultado (número de linhas, erro ou avisos), o veredito de cada verificação, o número de tentativas de consulta e se a resposta final foi verificada ou caiu na contingência. As métricas de avaliação são calculadas a partir desses registros.

[DESCREVER O PROTOCOLO: conjunto de N perguntas e sua distribuição entre as categorias multi-hop, analítica, temática e de sentimento; critério de correção da resposta (por exemplo, avaliação manual contra gabarito); métricas adotadas, como taxa de respostas verificadas, taxa de contingência, número médio de tentativas, número de chamadas de ferramentas e latência; e número de repetições por modelo.]

## 3.8 Interface e ambiente de execução

O agente é exposto por uma API REST em FastAPI, com um único endpoint (`POST /query`) que recebe a pergunta e devolve a resposta. A API não guarda estado entre requisições, e cada pergunta é processada isoladamente. Uma interface web em Angular permite enviar perguntas em formato de conversa.

O Neo4j rodou em contêiner Docker. [INFORMAR versão do Neo4j, sistema operacional e configuração de hardware.] O código-fonte está em [URL DO REPOSITÓRIO], e o corpus consolidado foi publicado no Kaggle (`rodolfobrandao95/cinematica-enriched-movies`).

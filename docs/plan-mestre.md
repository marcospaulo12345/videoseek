# VideoSeek --- Plano Mestre de Desenvolvimento

**Tipo:** Projeto de portfólio Full Stack, processamento de mídia e IA\
**Stack principal:** TypeScript, Node.js, React, PostgreSQL, Redis,
BullMQ, FFmpeg e whisper.cpp\
**Estimativa:** 14--20 semanas, em ritmo paralelo ao trabalho\
**Objetivo:** construir um produto demonstrável e, ao mesmo tempo,
aprender os fundamentos de engenharia por trás de cada decisão.

------------------------------------------------------------------------

## 1. Visão do produto

VideoSeek é uma plataforma de aprendizagem baseada em conteúdo
audiovisual. O usuário envia uma aula, palestra ou podcast e a
plataforma processa o vídeo para permitir:

-   Reprodução adaptativa por HLS.
-   Transcrição com timestamps.
-   Busca por palavras e conceitos.
-   Navegação direta até o momento encontrado.
-   Geração de flashcards com IA.
-   Geração de resumos e quizzes.
-   Chat com respostas fundamentadas na transcrição.

### Público inicial

-   Estudantes que assistem a aulas gravadas.
-   Desenvolvedores que estudam por cursos e palestras.
-   Pessoas que acompanham podcasts técnicos.
-   Profissionais que consultam gravações de treinamentos.

### Escopo do MVP

O MVP deve permitir que um usuário:

1.  Envie um vídeo.
2.  Acompanhe o processamento.
3.  Assista ao vídeo.
4.  Consulte a transcrição.
5.  Pesquise uma expressão.
6.  Abra o vídeo no timestamp do resultado.
7.  Gere flashcards a partir da transcrição.
8.  Estude os cartões e retorne ao trecho de origem.

Resumos, quizzes, busca semântica avançada e chat podem ser entregues
depois do fluxo principal.

------------------------------------------------------------------------

## 2. Princípios de desenvolvimento

1.  **Aprender antes de delegar:** antes de pedir código à IA, entenda o
    problema e os conceitos envolvidos.
2.  **Implementar em fatias pequenas:** cada tarefa deve produzir algo
    testável.
3.  **Não aceitar código inexplicável:** todo código gerado por IA
    precisa ser compreendido e revisado.
4.  **Documentar decisões:** registrar alternativas, trade-offs e
    consequências.
5.  **Projetar para falhas:** pensar em timeout, duplicação,
    reinicialização e indisponibilidade.
6.  **Evitar complexidade prematura:** começar com um monorepo e
    processos separados, sem distribuir tudo em microserviços.
7.  **Medir antes de otimizar:** registrar métricas e comparar
    experimentos.
8.  **Preservar rastreabilidade da IA:** conteúdo gerado deve apontar
    para os segmentos que o fundamentaram.

------------------------------------------------------------------------

## 3. Stack tecnológica

  -----------------------------------------------------------------------
  Camada                  Tecnologia              Responsabilidade
  ----------------------- ----------------------- -----------------------
  Frontend                React + TypeScript +    Interface
                          Vite                    

  UI                      Tailwind CSS +          Componentes visuais
                          shadcn/ui               

  Estado servidor         TanStack Query          Cache e requisições

  Player                  hls.js                  Reprodução HLS

  Backend                 Node.js + Fastify       API REST

  ORM                     Drizzle ORM             Persistência

  Banco                   PostgreSQL              Dados e busca textual

  Busca vetorial          pgvector                Busca semântica futura

  Filas                   BullMQ                  Processamento
                                                  assíncrono

  Redis                   Redis                   Infraestrutura das
                                                  filas

  Storage                 MinIO                   Armazenamento de
                                                  objetos

  Vídeo                   FFmpeg + FFprobe        Análise e conversão

  Transcrição             whisper.cpp             Reconhecimento de fala
                                                  local

  LLM                     Ollama + modelo local   Flashcards, resumos e
                          inicialmente            respostas

  Validação               Zod                     Validação de dados

  Tempo real              Server-Sent Events      Progresso e status
                          (SSE)                   

  Testes                  Vitest + ferramentas de Qualidade
                          integração              

  Infraestrutura          Docker Compose          Ambiente local

  CI/CD                   GitHub Actions          Automação
  -----------------------------------------------------------------------

**Observações técnicas:**

-   Começar com PostgreSQL Full Text Search. Adicionar pgvector somente
    quando a busca lexical estiver funcionando.
-   Usar Ollama como opção inicial para experimentar modelos locais. A
    escolha do modelo deve considerar memória disponível, qualidade em
    português e velocidade.
-   FFmpeg e whisper.cpp serão executados como processos externos,
    controlados pelo Node.js.
-   Não é necessário usar Python na aplicação.
-   Não é necessário treinar modelos próprios.

------------------------------------------------------------------------

## 4. Estrutura do monorepo

``` text
videoseek/
├── apps/
│   ├── web/
│   ├── api/
│   └── worker/
├── packages/
│   ├── shared/
│   ├── database/
│   ├── config/
│   └── media/
├── infrastructure/
│   ├── docker/
│   └── scripts/
├── docs/
│   ├── architecture/
│   ├── decisions/
│   ├── development/
│   └── experiments/
├── docker-compose.yml
├── pnpm-workspace.yaml
├── package.json
└── README.md
```

### Responsabilidades

-   `apps/web`: interface e experiência do usuário.
-   `apps/api`: autenticação, regras de negócio, upload e consultas.
-   `apps/worker`: processamento de vídeo, transcrição e geração de
    conteúdo.
-   `packages/shared`: tipos, schemas e contratos compartilhados.
-   `packages/database`: conexão, schema, migrations e repositories.
-   `packages/config`: configurações compartilhadas.
-   `packages/media`: integração com FFmpeg, FFprobe e manipulação de
    mídia.

Manter API e worker como processos independentes, mas dentro do mesmo
monorepo.

------------------------------------------------------------------------

# 5. Roadmap

  Fase   Entrega                                 Estimativa
  ------ ----------------------------------- --------------
  01     Planejamento e fundação                   1 semana
  02     Infraestrutura e arquitetura base         1 semana
  03     Upload e gerenciamento de vídeos      1--2 semanas
  04     Processamento e streaming HLS            2 semanas
  05     Frontend e player                         1 semana
  06     Filas e resiliência                      2 semanas
  07     Transcrição com Whisper                  2 semanas
  08     Busca textual e semântica             1--2 semanas
  09     Flashcards e conteúdo com IA             2 semanas
  10     Chat inteligente com vídeos               1 semana
  11     Observabilidade e performance             1 semana
  12     Deploy e portfólio                    1--2 semanas

As estimativas são orientativas. Não avançar apenas porque o prazo
terminou: avançar quando os critérios de conclusão forem atendidos.

------------------------------------------------------------------------

# 6. Fase 01 --- Planejamento e fundação

**Objetivo:** estabelecer as regras do projeto antes de implementar
funcionalidades.

## Tarefas

### Produto e escopo

-   [ ] Definir nome e identidade visual provisória.
-   [ ] Definir público inicial.
-   [ ] Documentar o problema que o produto resolve.
-   [ ] Definir funcionalidades do MVP.
-   [ ] Criar backlog inicial.
-   [ ] Definir critérios de aceite.

### Repositório

-   [ ] Criar repositório no GitHub.
-   [ ] Configurar pnpm workspaces.
-   [ ] Criar estrutura do monorepo.
-   [ ] Configurar TypeScript.
-   [ ] Configurar ESLint.
-   [ ] Configurar Prettier.
-   [ ] Criar scripts de desenvolvimento.
-   [ ] Criar README inicial.

### Documentação

-   [ ] Criar `docs/architecture/system-overview.md`.
-   [ ] Criar `docs/development/getting-started.md`.
-   [ ] Criar `docs/decisions/ADR-001-monorepo.md`.
-   [ ] Criar `docs/decisions/ADR-002-tech-stack.md`.

## Aprender

-   Monorepos e workspaces.
-   Gerenciamento de dependências.
-   Configuração de TypeScript.
-   Separação de responsabilidades.
-   Decisões arquiteturais e trade-offs.

## Critério de conclusão

Repositório organizado, documentação inicial criada e aplicações
preparadas para desenvolvimento.

------------------------------------------------------------------------

# 7. Fase 02 --- Infraestrutura e arquitetura base

**Objetivo:** construir a infraestrutura local e estabelecer comunicação
entre as aplicações.

## Docker Compose

-   [ ] Subir PostgreSQL.
-   [ ] Subir Redis.
-   [ ] Subir MinIO.
-   [ ] Configurar console do MinIO.
-   [ ] Configurar volumes persistentes.
-   [ ] Configurar health checks.
-   [ ] Configurar variáveis de ambiente.
-   [ ] Documentar portas, credenciais locais e inicialização.

## Backend

-   [ ] Configurar Fastify.
-   [ ] Implementar configuração de ambiente.
-   [ ] Implementar validação com Zod.
-   [ ] Configurar tratamento global de erros.
-   [ ] Implementar health check.
-   [ ] Configurar logs estruturados.
-   [ ] Configurar Swagger/OpenAPI.

## Banco de dados

-   [ ] Configurar Drizzle.
-   [ ] Criar conexão PostgreSQL.
-   [ ] Configurar migrations.
-   [ ] Criar uma entidade de teste.
-   [ ] Definir estratégia de repositories.

## Worker

-   [ ] Criar aplicação independente.
-   [ ] Conectar ao Redis.
-   [ ] Configurar BullMQ.
-   [ ] Criar primeiro job de teste.
-   [ ] Criar consumidor.
-   [ ] Registrar logs do processamento.

## Aprender

-   Containers e redes Docker.
-   Comunicação entre processos.
-   Pool de conexões.
-   Migrations.
-   Filas e consumidores.
-   Configuração de ambientes.

## Critério de conclusão

API, banco, Redis, storage e worker funcionando juntos. Um job de teste
deve ser enviado pela aplicação e consumido pelo worker.

------------------------------------------------------------------------

# 8. Fase 03 --- Upload e gerenciamento de vídeos

**Objetivo:** permitir que usuários enviem vídeos com segurança.

## Modelagem inicial: Video

  Campo          Tipo sugerido
  -------------- ---------------
  id             UUID
  user_id        UUID
  title          VARCHAR
  description    TEXT
  status         ENUM
  original_key   VARCHAR
  duration       INTEGER
  width          INTEGER
  height         INTEGER
  file_size      BIGINT
  mime_type      VARCHAR
  error_code     VARCHAR
  created_at     TIMESTAMP
  updated_at     TIMESTAMP

Criar `VideoRendition` posteriormente para armazenar as versões geradas.

## API

``` text
POST   /videos/upload
POST   /videos/:id/complete
GET    /videos
GET    /videos/:id
DELETE /videos/:id
```

## Upload

-   [ ] Criar registro de upload no backend.
-   [ ] Gerar URL assinada no MinIO.
-   [ ] Implementar upload direto do navegador para o storage.
-   [ ] Implementar progresso de envio.
-   [ ] Validar extensão e MIME type.
-   [ ] Validar tamanho máximo.
-   [ ] Implementar expiração de uploads abandonados.
-   [ ] Validar conclusão do upload.
-   [ ] Garantir que o usuário só conclua seus próprios uploads.

Começar com upload simples. Implementar multipart e retomada em uma
tarefa posterior.

## Frontend

-   [ ] Criar tela de biblioteca.
-   [ ] Criar modal ou página de upload.
-   [ ] Implementar drag and drop.
-   [ ] Exibir progresso.
-   [ ] Criar cards de vídeos.
-   [ ] Criar tela de detalhes.
-   [ ] Exibir estados de processamento.

## Aprender

-   Presigned URLs.
-   Upload direto.
-   Multipart upload.
-   Segurança de arquivos.
-   Storage de objetos.
-   Gerenciamento de estado de upload.

## Critério de conclusão

O usuário consegue enviar vídeos e visualizar sua biblioteca. O arquivo
original deve estar armazenado no MinIO sem trafegar pelo processo da
API.

------------------------------------------------------------------------

# 9. Fase 04 --- Processamento e streaming HLS

**Objetivo:** transformar vídeos originais em arquivos reproduzíveis no
navegador.

## Experimentos isolados com FFmpeg

Antes de integrar à aplicação:

-   [ ] Instalar FFmpeg e FFprobe.
-   [ ] Analisar propriedades de vídeos.
-   [ ] Converter MP4 para HLS.
-   [ ] Gerar thumbnail.
-   [ ] Gerar múltiplas resoluções.
-   [ ] Analisar playlists.
-   [ ] Entender segmentos.
-   [ ] Testar arquivos inválidos.
-   [ ] Medir duração do processamento.

## Pacote media

Criar funções com responsabilidades claras:

``` typescript
interface VideoMetadata {
  duration: number;
  width: number;
  height: number;
  codec: string;
}

interface VideoProcessingResult {
  metadata: VideoMetadata;
  masterPlaylistKey: string;
  thumbnailKey: string;
}
```

Implementar:

-   [ ] `probeVideo`
-   [ ] `generateHls`
-   [ ] `generateThumbnail`
-   [ ] `cancelProcessing`

## Worker

-   [ ] Receber job de processamento.
-   [ ] Baixar original do storage para área temporária.
-   [ ] Executar FFprobe.
-   [ ] Validar arquivo.
-   [ ] Gerar renditions.
-   [ ] Gerar thumbnail.
-   [ ] Enviar resultados ao storage.
-   [ ] Persistir metadados.
-   [ ] Atualizar status.
-   [ ] Limpar arquivos temporários.

## Regras importantes

-   Não ampliar vídeos pequenos para resoluções maiores.
-   Não permitir execução arbitrária de comandos.
-   Controlar consumo de CPU e memória.
-   Não marcar vídeo como pronto antes de verificar os arquivos gerados.
-   Tratar timeout, cancelamento e encerramento do processo.
-   Usar argumentos separados no `spawn`, evitando montar comandos com
    entrada não confiável.

## Aprender

-   Processos filhos do Node.
-   `spawn` e eventos de processo.
-   Streams.
-   Codecs e containers.
-   HLS.
-   Adaptive bitrate.
-   Processamento de arquivos grandes.

## Critério de conclusão

Um vídeo enviado é processado, armazenado em HLS e possui thumbnail e
metadados persistidos.

------------------------------------------------------------------------

# 10. Fase 05 --- Frontend e player

**Objetivo:** entregar a primeira experiência completa de consumo de
vídeo.

## Player

-   [ ] Integrar hls.js.
-   [ ] Reproduzir playlist master.
-   [ ] Implementar play/pause.
-   [ ] Implementar volume.
-   [ ] Implementar fullscreen.
-   [ ] Implementar controle de velocidade.
-   [ ] Implementar seletor de qualidade.
-   [ ] Exibir tempo atual e duração.
-   [ ] Tratar falhas de reprodução.
-   [ ] Implementar busca por posição no vídeo.

## Atualização de processamento

Implementar SSE:

``` text
GET /videos/:id/events
```

Eventos:

``` text
video.processing
video.progress
video.ready
video.failed
```

-   [ ] Implementar emissão de eventos na API.
-   [ ] Implementar inscrição no frontend.
-   [ ] Tratar reconexão.
-   [ ] Encerrar inscrição quando não for mais necessária.
-   [ ] Sincronizar eventos com cache do TanStack Query.

## Interface

-   [ ] Página inicial.
-   [ ] Biblioteca.
-   [ ] Upload.
-   [ ] Player.
-   [ ] Informações do vídeo.
-   [ ] Estado de processamento.
-   [ ] Responsividade.
-   [ ] Estados vazios e erros.

## Aprender

-   Streaming HLS no navegador.
-   Eventos do player.
-   SSE versus WebSocket.
-   Gerenciamento de estado assíncrono.
-   Tratamento de erros de rede.

## Critério de conclusão

O usuário consegue enviar, acompanhar e reproduzir vídeos com troca de
qualidade.

------------------------------------------------------------------------

# 11. Fase 06 --- Filas, resiliência e escalabilidade

**Objetivo:** fazer o sistema funcionar de maneira confiável mesmo
diante de falhas.

## Organização dos jobs

Separar o pipeline em tarefas independentes:

``` text
video.upload.completed
        |
        v
video.validate
        |
        v
video.metadata.extract
        |
        v
video.transcode
        |
        v
video.thumbnail.generate
        |
        v
video.finalize
```

## Resiliência

-   [ ] Configurar retry.
-   [ ] Configurar backoff exponencial.
-   [ ] Configurar tentativas máximas.
-   [ ] Implementar idempotência.
-   [ ] Tratar jobs travados.
-   [ ] Implementar recuperação após reinicialização.
-   [ ] Implementar cancelamento.
-   [ ] Criar política de limpeza.
-   [ ] Implementar fila de falhas ou estratégia equivalente.
-   [ ] Implementar Transactional Outbox.
-   [ ] Definir chaves de idempotência.
-   [ ] Evitar efeitos colaterais duplicados.

## Controle de recursos

-   [ ] Configurar concorrência dos workers.
-   [ ] Limitar processamento por usuário.
-   [ ] Limitar tamanho de arquivos.
-   [ ] Evitar processamento simultâneo excessivo.
-   [ ] Monitorar jobs pendentes.
-   [ ] Definir timeout por tipo de job.

## Experimentos obrigatórios

1.  Interromper o worker durante a conversão.
2.  Reiniciar o Redis.
3.  Enviar duas vezes a mesma conclusão de upload.
4.  Simular erro de armazenamento.
5.  Simular erro de banco após o upload.
6.  Executar dois workers simultaneamente.
7.  Fazer um job falhar repetidamente.
8.  Verificar como o sistema recupera ou sinaliza a falha.

## Aprender

-   At-least-once delivery.
-   Idempotência.
-   Dead Letter Queue.
-   Backoff exponencial.
-   Concorrência.
-   Transactional Outbox.
-   Race conditions.
-   Consistência eventual.

## Critério de conclusão

Os jobs possuem política de retry, não duplicam efeitos indevidos e
podem ser recuperados após falhas.

------------------------------------------------------------------------

# 12. Fase 07 --- Transcrição com Whisper

**Objetivo:** transformar os vídeos em conteúdo textual pesquisável.

## Experimentos antes da integração

-   [ ] Instalar whisper.cpp.
-   [ ] Baixar um modelo adequado.
-   [ ] Executar transcrição pelo terminal.
-   [ ] Testar áudio em português.
-   [ ] Testar áudio com ruído.
-   [ ] Comparar modelos.
-   [ ] Medir tempo de inferência.
-   [ ] Analisar timestamps.
-   [ ] Avaliar qualidade da transcrição.
-   [ ] Medir memória e CPU utilizadas.

## Pipeline

``` text
Video Ready
    |
    v
Extract Audio
    |
    v
Convert Audio
    |
    v
Run Whisper
    |
    v
Parse Transcription
    |
    v
Persist Segments
    |
    v
Transcription Ready
```

## Modelagem

### Transcription

-   id
-   video_id
-   language
-   status
-   model_name
-   processing_duration
-   created_at

### TranscriptSegment

-   id
-   transcription_id
-   start_time
-   end_time
-   text
-   sequence

## Integração

-   [ ] Criar job de transcrição.
-   [ ] Extrair áudio com FFmpeg.
-   [ ] Executar whisper.cpp pelo Node.
-   [ ] Interpretar saída.
-   [ ] Persistir segmentos.
-   [ ] Implementar retry.
-   [ ] Implementar reprocessamento.
-   [ ] Criar tela de transcrição.
-   [ ] Sincronizar texto com player.

## Aprender

-   ASR (reconhecimento automático de fala).
-   Inferência.
-   Quantização.
-   Modelos de IA.
-   Processamento de áudio.
-   Precisão de timestamps.
-   Integração de processos externos.

## Critério de conclusão

Um vídeo processado pode ter sua transcrição consultada e sincronizada
com o player.

------------------------------------------------------------------------

# 13. Fase 08 --- Busca textual e semântica

**Objetivo:** transformar a transcrição em um mecanismo de busca.

## Parte A --- Busca textual

-   [ ] Estudar PostgreSQL Full Text Search.
-   [ ] Criar índice GIN.
-   [ ] Configurar busca em português.
-   [ ] Implementar pesquisa.
-   [ ] Implementar ranking.
-   [ ] Retornar timestamps.
-   [ ] Destacar palavras encontradas.
-   [ ] Criar interface de resultados.
-   [ ] Navegar até o timestamp.
-   [ ] Filtrar resultados por vídeo.

Exemplo de resultado:

  Vídeo             Trecho                                         Momento
  ----------------- -------------------------------------------- ---------
  Aula SQL          Hoje vamos entender índices compostos            00:12
  Banco de dados    Índices compostos podem otimizar consultas       14:32
  Performance SQL   Vamos analisar um índice composto                32:18

Ao clicar, o player deve navegar para o tempo correspondente e iniciar a
reprodução, respeitando o estado do player.

## Parte B --- Busca semântica

Implementar somente depois da busca textual funcionar.

-   [ ] Estudar embeddings.
-   [ ] Entender similaridade vetorial.
-   [ ] Escolher modelo de embedding.
-   [ ] Executar modelo local.
-   [ ] Gerar embeddings dos segmentos.
-   [ ] Configurar pgvector.
-   [ ] Implementar consulta semântica.
-   [ ] Comparar resultados lexicais e semânticos.

## Parte C --- Busca híbrida

-   [ ] Combinar busca lexical e semântica.
-   [ ] Definir estratégia de ranking combinado.
-   [ ] Permitir filtros por vídeo.
-   [ ] Avaliar relevância com consultas de teste.
-   [ ] Documentar limitações.

## Aprender

-   Full Text Search.
-   Índices GIN.
-   Embeddings.
-   Similaridade vetorial.
-   Ranking.
-   Busca lexical versus semântica.

## Critério de conclusão

O usuário encontra trechos por palavras e, posteriormente, por
conceitos, podendo abrir o momento correto do vídeo.

------------------------------------------------------------------------

# 14. Fase 09 --- Flashcards e conteúdo com IA

**Objetivo:** transformar a transcrição em material de estudo.

## Pesquisa e experimentação

Antes de integrar ao produto:

-   [ ] Estudar o que são LLMs.
-   [ ] Entender tokens e janela de contexto.
-   [ ] Estudar prompts.
-   [ ] Estudar saída estruturada.
-   [ ] Testar Ollama.
-   [ ] Comparar modelos locais.
-   [ ] Testar geração de perguntas.
-   [ ] Avaliar qualidade das respostas.
-   [ ] Identificar alucinações.
-   [ ] Medir tempo e consumo de recursos.

## Pipeline de geração

``` text
Transcription Ready
        |
        v
    Load Segments
        |
        v
     Create Chunks
        |
        v
 Extract Key Concepts
        |
        v
  Consolidate Concepts
        |
        v
    Generate Cards
        |
        v
   Validate with Zod
        |
        v
  Remove Duplicates
        |
        v
    Save Flashcards
```

## Modelagem

### FlashcardDeck

-   id
-   video_id
-   title
-   status
-   generation_model
-   created_at
-   updated_at

### Flashcard

-   id
-   deck_id
-   question
-   answer
-   start_time
-   end_time
-   source_segment_ids
-   created_at
-   updated_at

### FlashcardReview

-   id
-   flashcard_id
-   user_id
-   rating
-   reviewed_at
-   next_review_at

Ajustar os campos conforme a estratégia de revisão escolhida.

## Funcionalidades

-   [ ] Gerar conjunto de flashcards.
-   [ ] Configurar quantidade de cartões.
-   [ ] Selecionar dificuldade.
-   [ ] Visualizar perguntas e respostas.
-   [ ] Editar cartões.
-   [ ] Excluir cartões.
-   [ ] Estudar cartões.
-   [ ] Avaliar conhecimento.
-   [ ] Retornar ao vídeo de origem.
-   [ ] Regenerar conjunto.
-   [ ] Exibir status de geração.

## Resumos

-   [ ] Gerar resumo geral.
-   [ ] Gerar resumo por tópico.
-   [ ] Identificar conceitos principais.
-   [ ] Apresentar timestamps relevantes.
-   [ ] Permitir navegação para a explicação original.

## Quizzes

-   [ ] Gerar questões de múltipla escolha.
-   [ ] Gerar alternativas plausíveis.
-   [ ] Identificar resposta correta.
-   [ ] Explicar a resposta.
-   [ ] Vincular questão ao trecho original.
-   [ ] Registrar resultados.

## Revisão espaçada

Começar com uma implementação simples de SM-2.

-   [ ] Registrar avaliação de cada cartão.
-   [ ] Calcular próximo intervalo.
-   [ ] Registrar histórico.
-   [ ] Exibir cartões pendentes.
-   [ ] Permitir revisão.
-   [ ] Testar o algoritmo com casos conhecidos.

## Regras de qualidade

-   Todo cartão deve ter origem rastreável na transcrição.
-   Não apresentar inferências como fatos explícitos do vídeo.
-   Validar saída estruturada com Zod.
-   Detectar cartões repetidos.
-   Permitir edição e exclusão pelo usuário.
-   Guardar modelo e versão do prompt utilizados.
-   Não gerar conteúdo se a transcrição estiver indisponível ou
    inadequada.

## Aprender

-   LLMs e inferência.
-   Engenharia de prompts.
-   Chunking.
-   Structured Outputs.
-   Limites de contexto.
-   Alucinações.
-   Avaliação de qualidade.
-   Revisão espaçada.

## Critério de conclusão

A partir de um vídeo transcrito, o sistema gera cartões editáveis,
rastreáveis e utilizáveis para estudo.

------------------------------------------------------------------------

# 15. Fase 10 --- Chat inteligente com vídeos

**Objetivo:** permitir perguntas sobre o conteúdo das gravações.

Exemplos:

-   "O professor explicou a diferença entre índice simples e composto?"
-   "Quais foram os principais assuntos da aula?"
-   "Em que momento ele falou sobre normalização?"
-   "Explique o conceito apresentado no minuto 15."

## Implementação

-   [ ] Criar interface de chat.
-   [ ] Receber pergunta.
-   [ ] Recuperar segmentos relevantes.
-   [ ] Construir contexto para o LLM.
-   [ ] Gerar resposta.
-   [ ] Incluir referências aos timestamps.
-   [ ] Permitir abrir os trechos.
-   [ ] Implementar histórico de conversas.
-   [ ] Tratar perguntas sem resposta suficiente.
-   [ ] Limitar contexto e tamanho das respostas.

## Conceitos para aprender

-   RAG (Retrieval-Augmented Generation).
-   Recuperação de contexto.
-   Prompt injection.
-   Limites de contexto.
-   Alucinações.
-   Avaliação de respostas.
-   Citações e rastreabilidade.

## Critério de conclusão

O chat responde com base no conteúdo disponível e apresenta referências
que permitem conferir as respostas.

------------------------------------------------------------------------

# 16. Fase 11 --- Observabilidade e performance

**Objetivo:** medir e entender o comportamento da plataforma.

## Monitoramento

-   [ ] Implementar logs estruturados.
-   [ ] Medir latência da API.
-   [ ] Medir duração dos jobs.
-   [ ] Medir tempo de transcrição.
-   [ ] Medir tempo de geração de conteúdo.
-   [ ] Monitorar quantidade de jobs pendentes.
-   [ ] Monitorar falhas.
-   [ ] Monitorar CPU e memória.
-   [ ] Registrar tamanho dos arquivos.
-   [ ] Registrar custo estimado por minuto processado.

## Testes

-   [ ] Testes unitários.
-   [ ] Testes de integração.
-   [ ] Testes de API.
-   [ ] Testes de concorrência.
-   [ ] Testes de recuperação.
-   [ ] Testes de carga.
-   [ ] Testes de segurança.

## Experimentos de escala

  Cenário               Métrica
  --------------------- ------------------------
  1 worker              Tempo de processamento
  2 workers             Ganho de throughput
  4 workers             Saturação de recursos
  10 uploads            Comportamento da fila
  50 uploads            Backlog e latência
  Worker interrompido   Tempo de recuperação

Não perseguir números gigantescos. O importante é realizar experimentos
reproduzíveis e explicar os resultados.

## Critério de conclusão

Dashboard ou relatório operacional com métricas relevantes e
documentação dos experimentos.

------------------------------------------------------------------------

# 17. Fase 12 --- Deploy e portfólio

**Objetivo:** transformar o projeto em uma demonstração profissional.

## Infraestrutura

-   [ ] Configurar ambiente de produção.
-   [ ] Configurar frontend.
-   [ ] Configurar API.
-   [ ] Configurar workers.
-   [ ] Configurar PostgreSQL.
-   [ ] Configurar Redis.
-   [ ] Configurar storage.
-   [ ] Configurar domínio.
-   [ ] Configurar HTTPS.
-   [ ] Configurar backups.
-   [ ] Configurar CI/CD.

## Segurança

-   [ ] Implementar autenticação.
-   [ ] Implementar autorização por usuário.
-   [ ] Validar acesso aos vídeos.
-   [ ] Proteger URLs assinadas.
-   [ ] Configurar rate limiting.
-   [ ] Validar arquivos.
-   [ ] Configurar limites de processamento.
-   [ ] Evitar exposição de dados entre usuários.
-   [ ] Implementar políticas de retenção e exclusão.
-   [ ] Não expor credenciais ou chaves nos logs.

## Apresentação

-   [ ] Criar README profissional.
-   [ ] Criar diagramas de arquitetura.
-   [ ] Documentar decisões.
-   [ ] Documentar execução local.
-   [ ] Criar demonstração em vídeo.
-   [ ] Criar imagens da interface.
-   [ ] Documentar limitações.
-   [ ] Documentar métricas dos experimentos.
-   [ ] Criar roteiro de apresentação técnica.

## Critério de conclusão

Projeto executável, demonstrável e documentado.

------------------------------------------------------------------------

# 18. Modelagem de dados de referência

A modelagem deve evoluir conforme as fases. Não criar todas as tabelas
no primeiro dia.

``` text
users
  └── videos
        ├── video_renditions
        ├── transcriptions
        │     └── transcript_segments
        ├── processing_jobs
        ├── flashcard_decks
        │     └── flashcards
        │            └── flashcard_reviews
        ├── summaries
        ├── quizzes
        │     └── quiz_questions
        └── conversations
              └── messages
```

### Entidades principais

  Entidade            Responsabilidade
  ------------------- ----------------------------
  User                Usuários
  Video               Informações dos vídeos
  VideoRendition      Versões HLS
  Transcription       Execução da transcrição
  TranscriptSegment   Texto e timestamps
  ProcessingJob       Histórico de processamento
  FlashcardDeck       Conjunto de cartões
  Flashcard           Pergunta e resposta
  FlashcardReview     Histórico de estudo
  Summary             Resumos gerados
  Quiz                Conjunto de questões
  QuizQuestion        Questões e alternativas
  Conversation        Conversas sobre vídeos
  Message             Mensagens e referências

### Cuidados de modelagem

1.  Não misturar status do vídeo com status da transcrição.
2.  Não armazenar arquivos de vídeo no PostgreSQL.
3.  Armazenar timestamps como valores numéricos em segundos, com
    precisão decimal.
4.  Permitir múltiplas execuções de transcrição e geração de conteúdo.
5.  Guardar a versão do modelo de IA utilizado.
6.  Preservar a origem dos conteúdos gerados.
7.  Considerar exclusão em cascata somente quando apropriado.
8.  Definir como novas execuções substituem ou preservam resultados
    anteriores.

Um vídeo pode estar `ready`, mas sua transcrição pode estar `failed`. Os
estados precisam ser independentes.

------------------------------------------------------------------------

# 19. Arquitetura de processamento e filas

O pipeline deve ser composto por jobs independentes, com
responsabilidades e políticas próprias.

## Filas sugeridas

  Fila                     Responsabilidade
  ------------------------ -----------------------------------------
  `video-processing`       Validação, metadados e transcodificação
  `video-transcription`    Extração de áudio e Whisper
  `content-generation`     Flashcards, resumos e quizzes
  `embedding-generation`   Embeddings para busca semântica

## Eventos de domínio possíveis

``` text
video.upload.completed
video.processing.started
video.processing.completed
video.processing.failed
video.transcription.completed
video.transcription.failed
content.generation.completed
content.generation.failed
```

Os nomes são uma referência conceitual. Definir contratos e payloads
tipados antes de implementá-los.

## Pontos arquiteturais a documentar

-   O que acontece se a API salvar o vídeo no banco e cair antes de
    publicar o job?
-   Como impedir que o mesmo job produza efeitos duplicados?
-   Como recuperar um job interrompido?
-   Como evitar que dois workers processem simultaneamente o mesmo
    recurso?
-   Como limpar arquivos temporários?
-   Como tratar uma falha parcial no storage?
-   Como controlar a concorrência de inferência de IA?

O Transactional Outbox deve ser introduzido para resolver a
inconsistência entre gravação no banco e publicação na fila.

------------------------------------------------------------------------

# 20. Estratégia de testes

## Pirâmide de testes

### Unitários

-   Regras de negócio.
-   Validação de dados.
-   Cálculos de timestamps.
-   Algoritmo de revisão espaçada.
-   Formatação de resultados.
-   Mapeamento de erros.

### Integração

-   Repositories e PostgreSQL.
-   API e banco.
-   API e storage.
-   Worker e Redis.
-   Processos FFmpeg e Whisper.

### End-to-end

-   Upload até vídeo pronto.
-   Transcrição até busca.
-   Busca até navegação no player.
-   Transcrição até geração de flashcards.
-   Estudo de cartões e registro da revisão.

### Falhas

-   Arquivo inválido.
-   Storage indisponível.
-   Redis indisponível.
-   Banco indisponível.
-   Worker encerrado.
-   Timeout de processamento.
-   Resposta inválida do LLM.
-   Job duplicado.
-   Arquivo removido antes do processamento.

Criar fixtures pequenas e controladas para testes. Não usar gravações
enormes na suíte automatizada.

------------------------------------------------------------------------

# 21. Como usar IA para aprender

A IA será utilizada como professora, pair programmer, revisora e
entrevistadora.

## Ciclo obrigatório por funcionalidade

1.  **Entender:** explicar o problema antes de implementar.
2.  **Estudar:** aprender os conceitos técnicos necessários.
3.  **Projetar:** desenhar o fluxo e avaliar alternativas.
4.  **Implementar:** escrever código em partes pequenas.
5.  **Revisar:** analisar qualidade, segurança e cenários de falha.
6.  **Explicar:** conseguir apresentar a solução sem depender da IA.

## Prompt principal para o mentor de IA

``` text
# Papel: Mentor de Engenharia de Software

Estou desenvolvendo uma plataforma de vídeos com busca por
conteúdo utilizando Node.js, TypeScript, React, PostgreSQL,
Redis, BullMQ, FFmpeg e Whisper.

Seu papel é atuar como meu mentor técnico durante o desenvolvimento.

## Objetivo

Quero aprender engenharia de software enquanto construo
um produto real. Não quero apenas receber código pronto.

## Regras

1. Antes de implementar, explique o problema.
2. Apresente os conceitos técnicos necessários.
3. Explique alternativas arquiteturais e trade-offs.
4. Não gere a implementação inteira sem me ajudar a entender.
5. Divida funcionalidades grandes em tarefas pequenas.
6. Explique as partes importantes do código gerado.
7. Evite abstrações desnecessárias.
8. Questione decisões que apresentem problemas.
9. Considere segurança, performance e manutenção.
10. Evite `any` no TypeScript sem justificativa.

## Método

Para cada funcionalidade:

- Apresente o problema.
- Explique os conceitos.
- Proponha uma solução.
- Divida a implementação em pequenas tarefas.
- Aguarde minha tentativa quando houver oportunidade real.
- Revise minha implementação.
- Apresente cenários de falha.
- Faça perguntas para verificar meu entendimento.

Se eu pedir código sem demonstrar entendimento de
um conceito importante, primeiro me ajude a compreender.

Quero conseguir explicar e defender todas as decisões
técnicas do projeto em uma entrevista para Software Engineer Pleno.
```

### Como pedir ajuda sem perder o aprendizado

Em vez de:

> Implemente o sistema de upload completo.

Prefira:

> Quero implementar upload direto para MinIO usando URLs assinadas.
> Explique primeiro o fluxo, os riscos de segurança e as alternativas.
> Depois me passe uma tarefa pequena para implementar e revisar.

------------------------------------------------------------------------

# 22. Documentação técnica e ADRs

Criar a seguinte estrutura:

``` text
docs/
├── architecture/
│   ├── system-overview.md
│   ├── video-processing.md
│   ├── transcription-pipeline.md
│   └── ai-content-pipeline.md
├── decisions/
│   ├── ADR-001-monorepo.md
│   ├── ADR-002-tech-stack.md
│   ├── ADR-003-direct-upload.md
│   ├── ADR-004-worker-separation.md
│   ├── ADR-005-hls.md
│   └── ADR-006-transactional-outbox.md
├── development/
│   ├── getting-started.md
│   └── troubleshooting.md
└── experiments/
    ├── whisper-model-comparison.md
    ├── worker-concurrency.md
    └── search-quality.md
```

Cada ADR deve conter:

-   Contexto.
-   Problema.
-   Alternativas consideradas.
-   Decisão.
-   Consequências.
-   Data e status.

Não é necessário escrever todos os documentos antecipadamente. Criá-los
quando as decisões forem tomadas.

------------------------------------------------------------------------

# 23. Primeira semana: execução prática

A primeira semana deve deixar a fundação funcionando.

  -----------------------------------------------------------------------
  Dia                     Atividade               Entrega
  ----------------------- ----------------------- -----------------------
  1                       Criar repositório, pnpm Monorepo inicial
                          e estrutura             

  2                       Configurar PostgreSQL,  Infraestrutura local
                          Redis e MinIO           

  3                       Criar API Fastify e     API funcional
                          health check            

  4                       Configurar Drizzle e    Banco integrado
                          migration               

  5                       Criar worker e primeiro API comunicando com
                          job                     worker

  Fim de semana           Desenhar arquitetura e  Primeiros documentos
                          documentar              técnicos
  -----------------------------------------------------------------------

## Checklist da primeira semana

-   [ ] Repositório criado.
-   [ ] Monorepo configurado.
-   [ ] TypeScript configurado.
-   [ ] Docker Compose funcionando.
-   [ ] PostgreSQL funcionando.
-   [ ] Redis funcionando.
-   [ ] MinIO funcionando.
-   [ ] API Fastify funcionando.
-   [ ] Drizzle conectado.
-   [ ] Worker conectado ao Redis.
-   [ ] Job de teste executado.
-   [ ] README com instruções locais.

------------------------------------------------------------------------

# 24. Definição de pronto por fase

Uma fase só está concluída quando:

-   [ ] A funcionalidade atende aos critérios de aceite.
-   [ ] Os principais cenários de erro foram testados.
-   [ ] Os testes automatizados relevantes passaram.
-   [ ] O código foi revisado.
-   [ ] A documentação foi atualizada.
-   [ ] As decisões importantes foram registradas.
-   [ ] Você consegue explicar a implementação sem consultar a IA.

## Critérios globais de sucesso

  Área          Resultado
  ------------- ----------------------------------------
  Backend       Upload e processamento confiáveis
  Mídia         HLS em diferentes resoluções
  Filas         Retry, idempotência e recuperação
  IA            Transcrição local com timestamps
  Busca         Pesquisa e navegação até o trecho
  Conteúdo      Flashcards, resumos e quizzes
  Chat          Respostas fundamentadas na transcrição
  Frontend      Experiência completa e responsiva
  Arquitetura   Documentação e diagramas
  Performance   Métricas e experimentos
  Qualidade     Testes automatizados
  Portfólio     Deploy e demonstração

------------------------------------------------------------------------

# 25. Estratégia para apresentação em entrevistas

O projeto deve contar uma história técnica, não apenas mostrar telas.

Preparar uma demonstração de 3--5 minutos:

1.  Enviar um vídeo.
2.  Mostrar o processamento.
3.  Reproduzir o vídeo.
4.  Pesquisar um conceito.
5.  Abrir o timestamp encontrado.
6.  Gerar flashcards.
7.  Mostrar a origem de um cartão no vídeo.

Depois, preparar uma apresentação técnica de 10--15 minutos abordando:

-   Arquitetura geral.
-   Separação entre API e workers.
-   Pipeline de processamento.
-   Estratégia de filas e idempotência.
-   Transcrição e busca.
-   Geração de conteúdo com IA.
-   Cenários de falha.
-   Métricas e limitações.

Documentar honestamente o que foi implementado, o que é experimental e o
que ainda é uma evolução futura.

------------------------------------------------------------------------

# 26. O que não fazer no início

Para evitar que o projeto fique grande demais antes de entregar valor:

-   Não começar com microserviços distribuídos.
-   Não implementar autenticação antes de validar o fluxo principal,
    salvo se a necessidade surgir para proteger uploads.
-   Não implementar busca semântica antes da textual.
-   Não implementar chat antes de ter transcrição confiável.
-   Não treinar um modelo de IA próprio.
-   Não tentar suportar dezenas de formatos de vídeo no MVP.
-   Não construir um sistema complexo de billing.
-   Não tentar otimizar performance sem métricas.
-   Não implementar todas as funcionalidades de IA ao mesmo tempo.

------------------------------------------------------------------------

# 27. Primeiro passo: o que fazer agora

A ordem de execução inicial será:

1.  Criar o repositório `videoseek`.
2.  Configurar o monorepo com pnpm.
3.  Criar `apps/web`, `apps/api` e `apps/worker`.
4.  Configurar TypeScript e ferramentas de qualidade.
5.  Criar o Docker Compose.
6.  Subir PostgreSQL, Redis e MinIO.
7.  Criar a API com Fastify.
8.  Criar o primeiro worker com BullMQ.
9.  Fazer a API publicar um job e o worker consumi-lo.
10. Documentar o que foi aprendido.

**Não comece pelo FFmpeg nem pelo Whisper.** Primeiro estabeleça uma
base pequena, funcional e compreendida.

O primeiro marco é simples: executar o ambiente local, chamar a API e
ver o worker processar um job.

A partir daí, cada fase adicionará uma capacidade real ao produto.

------------------------------------------------------------------------

## Resultado esperado

Ao concluir o VideoSeek, você terá construído um produto que demonstra:

-   Engenharia de backend com Node.js e TypeScript.
-   Processamento de mídia.
-   Sistemas assíncronos e filas.
-   Resiliência e idempotência.
-   Banco relacional e busca.
-   Integração de IA local.
-   RAG e geração de conteúdo.
-   Desenvolvimento frontend.
-   Observabilidade e testes.
-   Arquitetura e documentação técnica.

**A meta não é simplesmente terminar um projeto grande. É terminar um
projeto que você realmente domina e consegue defender tecnicamente.**

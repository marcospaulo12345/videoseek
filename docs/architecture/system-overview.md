# Visão Geral da Arquitetura — VideoSeek

Este documento apresenta a arquitetura alvo do VideoSeek e como os componentes interagem ao longo do pipeline principal do MVP.

## Diagrama de alto nível

```text
                       ┌────────────────────────────────────┐
                       │         apps/web (React)           │
                       │  Upload · Player HLS · Busca · IA  │
                       └──────────┬─────────────┬───────────┘
                                  │             │
            Upload direto (PUT)   │             │ REST API + SSE (progresso)
            via Presigned URL     │             │
                                  ▼             ▼
                        ┌─────────────┐   ┌───────────────┐
                        │    MinIO    │   │   apps/api    │
                        │ (S3 Local)  │◄──┤   (Fastify)   │
                        └──────▲──────┘   └──┬─────────┬──┘
                               │             │         │
           Download original / │      Leitura/Escrita  │ Publica jobs
           Upload HLS & thumb  │             │         │
                               │             ▼         ▼
                               │      ┌────────────┐ ┌───────┐
                               │      │ PostgreSQL │ │ Redis │
                               │      │ (FTS/pgvec)│ │BullMQ │
                               │      └──────▲─────┘ └───┬───┘
                               │             │           │
                               │      Persiste status,   │ Consome jobs
                               │      metadados,         │
                               │      segmentos e cards  │
                               │             │           ▼
                        ┌──────┴─────────────┴─────────────────┐
                        │         apps/worker (BullMQ)         │
                        │  ┌─────────┐ ┌───────────┐ ┌──────┐  │
                        │  │ FFmpeg  │ │whisper.cpp│ │Ollama│  │
                        │  └─────────┘ └───────────┘ └──────┘  │
                        └──────────────────────────────────────┘
```

## Responsabilidades dos módulos

- **`apps/web`**: interface do usuário, upload com barra de progresso, player adaptativo (`hls.js`), consulta e busca na transcrição, e estudo de flashcards.
- **`apps/api`**: regras de negócio, geração de URLs assinadas (MinIO), validação de entrada (Zod), persistência de estado, consultas de busca e envio de eventos em tempo real via SSE. **Não** trafega binários de vídeo nem executa transcodificação/IA.
- **`apps/worker`**: processo independente que consome filas BullMQ para validar e transcodificar vídeos (HLS + thumbnail), extrair áudio e transcrever com `whisper.cpp`, gerar embeddings e produzir flashcards/resumos via LLM.
- **`packages/shared`**: tipos, contratos de eventos/jobs, schemas Zod e utilitários puros compartilhados.
- **`packages/database`**: conexão PostgreSQL, schemas Drizzle, migrations e repositories.
- **`packages/media`**: wrappers seguros em torno de `FFmpeg` e `FFprobe` usando `spawn` com argumentos isolados.
- **`packages/config`**: configurações compartilhadas de build e compilação (ex.: `tsconfig.base.json`).

## Fluxo principal do MVP

1. **Solicitação de upload:** o frontend chama `POST /videos/upload`; a API cria o registro do vídeo e devolve uma **Presigned URL** do MinIO.
2. **Upload direto:** o navegador envia o arquivo diretamente ao MinIO sem passar pelo processo da API.
3. **Confirmação:** o frontend chama `POST /videos/:id/complete`; a API valida a existência do objeto e enfileira o processamento no Redis/BullMQ (evoluindo para _Transactional Outbox_ na Fase 06).
4. **Processamento de vídeo:** o worker baixa o arquivo para diretório temporário, valida com FFprobe, gera playlist/segmentos HLS e thumbnail, envia os artefatos ao MinIO, limpa arquivos temporários e atualiza o PostgreSQL.
5. **Acompanhamento em tempo real:** o frontend escuta `GET /videos/:id/events` (SSE) e sincroniza o estado da tela.
6. **Transcrição:** com o vídeo pronto, o worker extrai o áudio, executa `whisper.cpp` e salva os segmentos com `start_time` e `end_time` (em segundos decimais).
7. **Busca e navegação:** o usuário pesquisa termos (PostgreSQL Full Text Search com índice GIN; posteriormente busca híbrida com `pgvector`) e clica no resultado para posicionar o player no timestamp exato.
8. **Flashcards rastreáveis:** o worker gera cartões a partir de chunks da transcrição, valida a saída com Zod e persiste o vínculo (`source_segment_ids`, `start_time`, `end_time`) para permitir retornar ao trecho original do vídeo.

## Princípios arquiteturais chave

- **Estados independentes:** o status do vídeo (`ready`/`failed`) é separado do status da transcrição e da geração de conteúdo — um vídeo pode estar pronto para reprodução mesmo que a transcrição precise ser reprocessada.
- **Processamento resiliente:** jobs desenhados para _at-least-once delivery_ com retries, backoff exponencial, timeouts e chaves de idempotência.
- **Rastreabilidade da IA:** todo flashcard, resumo ou resposta de chat deve referenciar explicitamente os segmentos da transcrição que o fundamentaram.

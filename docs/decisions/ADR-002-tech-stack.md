# ADR-002: Escolha da Stack Tecnológica

- **Status:** Aceito
- **Data:** 2026-12-30

## Contexto

O VideoSeek combina desenvolvimento Web Full Stack, processamento assíncrono de mídia (transcodificação HLS e extração de áudio), busca textual/semântica e recursos de IA generativa. Além de entregar um produto demonstrável, o projeto tem objetivo explícito de aprendizado profundo de engenharia de software — priorizando ferramentas com fundamentos claros, controle local (sem custos obrigatórios de nuvem/APIs externas no MVP) e boa aderência ao mercado.

## Problema

Definir uma stack coesa que suporte streaming de vídeo, filas resilientes, reconhecimento de fala local e LLMs, evitando:

- Trocar de linguagem sem necessidade (ex.: manter um backend paralelo em Python apenas para chamar modelos).
- Complexidade de infraestrutura desproporcional ao estágio do projeto.
- Dependência rígida de APIs pagas para desenvolver e experimentar.

## Decisões por camada e alternativas consideradas

| Camada         | Escolha                                                           | Alternativas consideradas                        | Motivo principal                                                                                                                                              |
| -------------- | ----------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Linguagem      | **TypeScript (`~6.0.0`) + Node.js 20**                            | Python para IA/worker, Go                        | Linguagem única ponta a ponta com tipagem estrita (`strict` + `noUncheckedIndexedAccess`). Fixado em `~6.0.0` pela compatibilidade com `typescript-eslint@8`. |
| API HTTP       | **Fastify + Zod**                                                 | Express, NestJS                                  | Performance, suporte nativo a TypeScript, baixo boilerplate e controle explícito da arquitetura (sem a "mágica" de DI do NestJS).                             |
| Banco & ORM    | **PostgreSQL + Drizzle ORM**                                      | Prisma, MongoDB                                  | Modelo relacional adequado às entidades do domínio; Drizzle mantém proximidade com SQL real e facilita índices GIN e `pgvector`.                              |
| Busca inicial  | **PostgreSQL Full Text Search (GIN)** antes de **pgvector**       | Elasticsearch, pgvector desde o início           | Menos componentes para operar no MVP e base sólida para medir ganho real da busca semântica/híbrida depois.                                                   |
| Filas          | **BullMQ + Redis**                                                | RabbitMQ, Kafka, SQS                             | Retries, backoff exponencial, concorrência e atrasos prontos com infra leve em Docker; adequado ao volume do projeto.                                         |
| Object Storage | **MinIO**                                                         | Filesystem local, AWS S3 direto                  | Compatível com API S3 (suporta presigned URLs e upload direto no ambiente local) sem custo na fase de desenvolvimento.                                        |
| Mídia e ASR    | **FFmpeg/FFprobe + whisper.cpp** via processos filhos             | Serviços pagos (Mux, OpenAI Whisper API), Python | Execução local sem custo recorrente e aprendizado direto sobre `child_process.spawn`, streams, codecs, HLS e inferência local.                                |
| LLM inicial    | **Ollama (modelos locais)**                                       | OpenAI/Anthropic API direto                      | Permite experimentar prompts, structured outputs e limites de contexto localmente sem custo por token.                                                        |
| Tempo real     | **Server-Sent Events (SSE)**                                      | WebSockets, polling                              | Atualizações de progresso de vídeo são unidirecionais (servidor → cliente); SSE é mais simples sobre HTTP padrão.                                             |
| Frontend       | **React + Vite + Tailwind + shadcn/ui + TanStack Query + hls.js** | Next.js                                          | SPA simples acoplada a uma API REST dedicada, evitando complexidade de SSR/RSC onde o foco é experiência interativa de player e estudo.                       |

## Consequências

### Positivas

- **Ecossistema unificado em TypeScript:** reduz troca de contexto e facilita compartilhamento de schemas Zod entre API, worker e frontend.
- **Ambiente 100% executável localmente:** PostgreSQL, Redis, MinIO, FFmpeg, `whisper.cpp` e Ollama rodam sem depender de cartão de crédito ou provedores externos.
- **Migração simples para produção em nuvem:** MinIO fala o protocolo S3 (compatível com AWS S3 / Cloudflare R2), e a camada de LLM pode ser abstraída para trocar Ollama por provedores hospedados se necessário.
- **Aderência didática:** Drizzle + SQL explícito, `spawn` de processos e SSE expõem os fundamentos de engenharia em vez de escondê-los.

### Negativas e trade-offs aceitos

- **Limitação de hardware local para IA e mídia:** `whisper.cpp`, FFmpeg e Ollama disputam CPU/RAM na máquina local; modelos maiores podem ser lentos sem GPU dedicada.
- **Redis como backend de fila:** exige configuração cuidadosa de persistência (AOF/RDB) e padrão Transactional Outbox (Fase 06) para evitar perda ou inconsistência de jobs entre banco e fila.
- **Gerenciamento manual de processos externos:** controlar FFmpeg e `whisper.cpp` a partir do Node exige atenção rigorosa a timeouts, cancelamento, vazamento de processos filhos, segurança de argumentos (`spawn` sem shell) e limpeza de arquivos temporários.
- **Versão do TypeScript travada em `~6.0.0`:** até o `typescript-eslint` oferecer suporte oficial ao TS 7+, mantemos TS 6.0 para preservar o ecossistema de lint funcionando sem dois compiladores paralelos.

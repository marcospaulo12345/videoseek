# VideoSeek

Plataforma de aprendizagem baseada em conteúdo audiovisual com streaming adaptativo (HLS), transcrição com timestamps, busca por palavras e conceitos, navegação direta para o trecho do vídeo e geração de material de estudo com IA rastreável.

> **Status do projeto:** Fase 01 (Fundação do monorepo e documentação inicial). A infraestrutura local com Docker Compose (PostgreSQL, Redis e MinIO), API Fastify e Worker BullMQ serão adicionados na Fase 02.

## Escopo do MVP

1. Enviar um vídeo (upload direto para object storage).
2. Acompanhar o status do processamento em tempo real.
3. Assistir ao vídeo via streaming adaptativo HLS.
4. Consultar a transcrição sincronizada com timestamps.
5. Pesquisar termos na transcrição e pular direto para o momento exato no player.
6. Gerar flashcards com IA a partir da transcrição, preservando o link para o trecho de origem.

## Stack principal

| Camada            | Tecnologia                                                               |
| ----------------- | ------------------------------------------------------------------------ |
| Frontend          | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, hls.js |
| Backend           | Node.js 20, TypeScript, Fastify, Zod, Server-Sent Events (SSE)           |
| Dados             | PostgreSQL, Drizzle ORM, Full Text Search (e pgvector em fase posterior) |
| Filas e cache     | Redis, BullMQ                                                            |
| Storage           | MinIO (compatível com S3)                                                |
| Mídia e IA local  | FFmpeg, FFprobe, whisper.cpp, Ollama                                     |
| Qualidade e infra | ESLint, Prettier, Vitest, Docker Compose, GitHub Actions                 |

## Estrutura do monorepo

```text
videoseek/
├── apps/
│   ├── web/           # Interface React + player HLS
│   ├── api/           # API REST Fastify, upload, consultas e SSE
│   └── worker/        # Processamento assíncrono (FFmpeg, Whisper, IA)
├── packages/
│   ├── shared/        # Tipos, schemas Zod e utilitários compartilhados
│   ├── database/      # Conexão PostgreSQL, schema Drizzle, migrations e repositories
│   ├── config/        # Configurações compartilhadas (tsconfig base, etc.)
│   └── media/         # Integração isolada com FFmpeg e FFprobe
├── infrastructure/
│   ├── docker/        # Arquivos de containers e infraestrutura local
│   └── scripts/       # Scripts auxiliares de setup e experimentos
└── docs/
    ├── architecture/  # Visão do sistema e pipelines
    ├── decisions/     # Architecture Decision Records (ADRs)
    ├── development/   # Guias de ambiente local e troubleshooting
    └── experiments/   # Benchmarks e experimentos técnicos
```

## Primeiros passos

Pré-requisitos: **Node.js 20+**, **pnpm 9.12+** e **Docker / Docker Compose**.

```bash
# Instalar dependências do workspace
pnpm install

# Rodar checagem completa (typecheck + lint + formatação)
pnpm check

# Executar a API em modo inicial
pnpm --filter @videoseek/api start
```

Veja instruções completas em [docs/development/getting-started.md](./docs/development/getting-started.md).

## Documentação

- [Visão geral da arquitetura](./docs/architecture/system-overview.md)
- [Guia de desenvolvimento local](./docs/development/getting-started.md)
- [ADR-001: Monorepo com pnpm workspaces e processos separados](./docs/decisions/ADR-001-monorepo.md)
- [ADR-002: Escolha da stack tecnológica](./docs/decisions/ADR-002-tech-stack.md)

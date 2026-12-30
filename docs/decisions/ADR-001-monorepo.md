# ADR-001: Monorepo com pnpm Workspaces e Processos Separados

- **Status:** Aceito
- **Data:** 2026-12-30

## Contexto

O VideoSeek é composto por três aplicações distintas (`web`, `api` e `worker`) que precisam compartilhar contratos de dados (tipos TypeScript, schemas de validação Zod), camada de persistência (`database`) e utilitários de mídia (`media`). Ao mesmo tempo, o processamento de vídeo (FFmpeg), transcrição (`whisper.cpp`) e geração de conteúdo com IA são tarefas pesadas em CPU/memória que não podem bloquear ou degradar o servidor HTTP.

## Problema

Como organizar o código de múltiplas aplicações e bibliotecas internas de forma a:

1. Evitar duplicação de tipos e contratos entre frontend, API e worker.
2. Evitar sobrecarga operacional de versionar e publicar pacotes entre vários repositórios.
3. Manter isolamento de execução e de falhas entre requisições HTTP e processamento pesado de mídia.
4. Não introduzir complexidade prematura de ferramentas ou microserviços distribuídos no início do projeto.

## Alternativas consideradas

### 1. Polyrepo (um repositório por aplicação/biblioteca)

- **Prós:** Deploys e controle de acesso independentes por time.
- **Contras:** Toda mudança em um contrato compartilhado exige versionar, publicar e atualizar dependências em vários repositórios, desacelerando um projeto mantido por uma pessoa/time pequeno.

### 2. Monólito em processo único

- **Prós:** Simplicidade máxima de deploy inicial.
- **Contras:** Tarefas pesadas de FFmpeg/Whisper competem por CPU, memória e disco com o servidor Fastify, aumentando latência para todos os usuários e elevando o risco de derrubar a API inteira (OOM) por causa de um único vídeo problemático.

### 3. Monorepo com Turborepo ou Nx desde o Dia 1

- **Prós:** Cache local/remoto de builds e orquestração avançada de grafos de tarefas.
- **Contras:** Camada extra de configuração antes de existir gargalo real de build ou dezenas de pacotes.

### 4. Monorepo com pnpm Workspaces e processos independentes (escolhida)

- **Prós:** Mudanças atômicas entre `apps/*` e `packages/*`, resolução estrita de dependências (sem _phantom dependencies_), fronteiras explícitas por pacote via `"exports"`, e separação de runtime entre `api` e `worker`.
- **Contras:** Exige disciplina para não acoplar camadas indevidamente e pode exigir ferramentas de cache (como Turborepo) caso o build cresça muito no futuro.

## Decisão

Adotar um **monorepo usando `pnpm workspaces`** com separação explícita entre:

- `apps/`: unidades executáveis e implantáveis (`web`, `api`, `worker`), sendo `api` e `worker` executados como **processos separados**.
- `packages/`: bibliotecas internas consumidas via protocolo `workspace:*` (`shared`, `database`, `config`, `media`), com encapsulamento garantido pelo campo `"exports"` no `package.json`.

No estágio inicial, pacotes TypeScript internos são consumidos diretamente a partir de `src/index.ts` (modo JIT com `tsx` no backend/worker e Vite no frontend), com validação estrita centralizada via `tsc --noEmit` (`pnpm typecheck`).

## Consequências

### Positivas

- Alterações em contratos compartilhados (`packages/shared`) são verificadas imediatamente em toda a base no mesmo commit.
- Falhas ou picos de CPU/RAM no `worker` não derrubam a `api` nem travam requisições HTTP.
- `api` (I/O-bound) e `worker` (CPU-bound) podem escalar de forma independente.
- O `pnpm` elimina _phantom dependencies_ ao isolar o `node_modules` de cada pacote.
- Baixo custo de setup inicial, com caminho claro para adotar Turborepo futuramente se necessário.

### Negativas e trade-offs aceitos

- **Risco de acoplamento acidental:** como tudo está no mesmo repositório, é preciso disciplina (e revisão) para impedir que `apps/web` importe pacotes exclusivos de servidor (`packages/database`, `packages/media`).
- **CI sem cache avançado inicialmente:** comandos recursivos (`pnpm -r`) rodam em todos os pacotes; em repositórios grandes isso exigirá `--filter` baseado em diff do Git ou cache dedicado.
- **Pacotes JIT exigem etapa de empacotamento/build antes de produção:** embora acelere o desenvolvimento com `tsx`, o empacotamento final para produção precisará compilar ou fazer bundle dos pacotes internos explicitamente.

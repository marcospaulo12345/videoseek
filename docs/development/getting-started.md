# Guia de Desenvolvimento Local

Este guia descreve como configurar e validar o ambiente de desenvolvimento do **VideoSeek**.

## Pré-requisitos

- **Node.js:** `20.x` (testado com `v20.20.0`)
- **pnpm:** `9.12.0` (definido em `packageManager` no `package.json` raiz)
- **Docker e Docker Compose:** necessários a partir da Fase 02 para subir PostgreSQL, Redis e MinIO localmente

Verifique suas versões locais:

```bash
node -v
pnpm -v
docker --version
docker compose version
```

## Instalação

```bash
git clone https://github.com/marcospaulo12345/videoseek.git
cd videoseek
pnpm install
```

## Comandos disponíveis

Na raiz do monorepo:

| Comando             | Descrição                                                                      |
| ------------------- | ------------------------------------------------------------------------------ |
| `pnpm typecheck`    | Executa `tsc --noEmit` em todos os pacotes do workspace                        |
| `pnpm lint`         | Executa o ESLint (Flat Config) em todo o repositório                           |
| `pnpm format`       | Formata os arquivos com Prettier                                               |
| `pnpm format:check` | Verifica se todos os arquivos seguem o padrão do Prettier                      |
| `pnpm check`        | Roda `typecheck`, `lint` e `format:check` em sequência (use antes de commitar) |

Para executar um pacote específico via filtro do pnpm:

```bash
# Executar a API uma vez
pnpm --filter @videoseek/api start

# Executar a API em modo watch (recarrega ao salvar)
pnpm --filter @videoseek/api dev
```

## Convenções do repositório

- **Sem `any` implícito ou explícito:** TypeScript configurado com `"strict": true` e `"noUncheckedIndexedAccess": true`, e ESLint com `"@typescript-eslint/no-explicit-any": "error"`.
- **Encapsulamento de pacotes internos:** importe apenas os entrypoints declarados em `"exports"` no `package.json` de cada pacote em `packages/*` (ex.: `import { APP_NAME } from "@videoseek/shared"`).
- **Variáveis de ambiente:** nunca versione arquivos `.env`; mantenha `.env.example` atualizado quando novas variáveis forem introduzidas.

## Infraestrutura local (próximo passo — Fase 02)

As instruções de `docker compose up`, portas locais, credenciais de desenvolvimento e configuração do `.env` serão adicionadas aqui assim que o `docker-compose.yml` for criado na Fase 02.

# CLAUDE.md — Flowise Codebase Guide

This document describes the structure, conventions, and workflows of the Flowise repository for AI assistants working in this codebase.

---

## Overview

**Flowise** is an open-source low-code platform for building LLM-powered workflows and AI agents. It exposes a drag-and-drop canvas UI that connects "nodes" (AI models, tools, vector stores, memory, etc.) into executable chatflows and agent flows.

- **Version**: 3.0.13
- **License**: Custom (see `LICENSE.md`); `agentflow` package is Apache-2.0
- **Homepage**: https://flowiseai.com

---

## Repository Structure

This is a **pnpm monorepo** managed by **Turborepo**.

```
Flowise/
├── packages/
│   ├── server/          # Node.js/Express backend (main API server)
│   ├── ui/              # React frontend (Vite)
│   ├── components/      # LangChain node integrations (the "nodes" library)
│   ├── agentflow/       # Embeddable React component for agent workflow visualization
│   └── api-documentation/  # OpenAPI/Swagger docs
├── docker/              # Docker Compose files and Dockerfile
├── assets/              # Static assets (icons, images)
├── i18n/                # Internationalization files
├── metrics/             # Metrics configuration
├── pnpm-workspace.yaml  # pnpm workspace config
├── turbo.json           # Turborepo pipeline config
└── package.json         # Root package with shared scripts
```

---

## Package Details

### `packages/server` — Backend API

- **Package name**: `flowise`
- **Framework**: Express.js + TypeORM
- **Language**: TypeScript (compiled to `dist/`)
- **CLI**: oclif-based (`flowise start`, `flowise worker`)
- **Entry point**: `src/index.ts`
- **Port**: Default `3000` (configurable via `PORT` env var)

Key source directories:
```
src/
├── commands/         # oclif CLI commands (start, worker, user)
├── controllers/      # Express route handlers (one per resource)
├── database/
│   ├── entities/     # TypeORM entities (ChatFlow, ChatMessage, Credential, Tool, etc.)
│   └── migrations/   # DB migration files per engine (sqlite, postgres, mysql, mariadb)
├── enterprise/       # EE features (SSO, RBAC, workspaces, billing)
├── middlewares/      # Express middleware (error handling, etc.)
├── queue/            # BullMQ queue (PredictionQueue, UpsertQueue, QueueManager)
├── routes/           # Express router definitions
├── services/         # Business logic layer
├── utils/            # Shared utilities (logger, SSE, rate limiting, XSS, etc.)
├── index.ts          # App bootstrap
├── DataSource.ts     # TypeORM DataSource setup
├── NodesPool.ts      # Loads and caches node modules from components package
├── CachePool.ts      # In-memory cache management
└── Interface.ts      # Shared TypeScript interfaces
```

**Key architecture concepts:**
- `NodesPool` loads all nodes from `flowise-components` at startup into memory
- `AbortControllerPool` tracks in-flight prediction requests
- Queue mode (`MODE=queue`) uses BullMQ + Redis for distributed prediction processing
- Enterprise features are in `src/enterprise/` and gated by license key

### `packages/ui` — Frontend

- **Package name**: `flowise-ui`
- **Framework**: React 18 + Vite
- **UI Library**: Material UI (MUI v5)
- **State management**: Redux Toolkit + React-Redux
- **Flow canvas**: ReactFlow
- **Language**: JavaScript (JSX) — no TypeScript in UI

Key source directories:
```
src/
├── api/              # Axios API client functions (one file per resource)
├── assets/           # Static assets
├── hooks/            # Custom React hooks
├── layout/           # App shell layout components
├── menu-items/       # Sidebar navigation config
├── routes/           # React Router route definitions
├── store/            # Redux store, reducers, actions
├── themes/           # MUI theme configuration
├── ui-component/     # Reusable UI components
├── utils/            # Frontend utilities
└── views/            # Page-level components
    ├── agentflows/
    ├── agentflowsv2/
    ├── canvas/       # Main chatflow canvas editor
    ├── chatflows/
    ├── chatmessage/
    ├── credentials/
    ├── datasets/
    ├── docstore/
    ├── evaluations/
    └── marketplaces/
```

**Dev server port**: Default `8080` (set `VITE_PORT` in `packages/ui/.env`)

### `packages/components` — Node Integrations

- **Package name**: `flowise-components`
- **Language**: TypeScript
- **Purpose**: All LangChain-based node integrations. Each "node" is a TypeScript class implementing the `INode` interface.

Node categories (under `nodes/`):
```
nodes/
├── agentflow/        # AgentFlow v2 nodes (Start, LLM, Agent, Tool, Condition, Loop, etc.)
├── agents/           # LangChain agents
├── analytic/         # Analytics integrations (LangFuse, LangSmith, etc.)
├── cache/            # Cache implementations
├── chains/           # LangChain chains
├── chatmodels/       # LLM chat models (OpenAI, Anthropic, Ollama, etc.)
├── documentloaders/  # Document loaders (PDF, CSV, web scraper, etc.)
├── embeddings/       # Embedding models
├── engine/           # LlamaIndex engines
├── graphs/           # Graph-based agents (LangGraph)
├── llms/             # Text completion LLMs
├── memory/           # Memory implementations
├── moderation/       # Content moderation
├── multiagents/      # Multi-agent orchestration
├── outputparsers/    # Output parsers
├── prompts/          # Prompt templates
├── recordmanager/    # Record managers for vector stores
├── responsesynthesizer/ # LlamaIndex response synthesizers
├── retrievers/       # Retrieval implementations
├── sequentialagents/ # Sequential agent nodes
├── speechtotext/     # Speech-to-text integrations
├── textsplitters/    # Text splitters
├── tools/            # Tool integrations (web search, APIs, etc.)
├── utilities/        # Utility nodes (CustomFunction, SetVariable, etc.)
└── vectorstores/     # Vector store integrations (Pinecone, Chroma, etc.)
```

**Node interface** (all nodes must implement `INode` from `src/Interface.ts`):
```typescript
interface INode extends INodeProperties {
  credential?: INodeParams
  inputs?: INodeParams[]
  output?: INodeOutputsValue[]
  loadMethods?: { [key: string]: (nodeData: INodeData, options?: ICommonObject) => Promise<INodeOptionsValue[]> }
  init?(nodeData: INodeData, input: string, options?: ICommonObject): Promise<any>
  run?(nodeData: INodeData, input: string, options?: ICommonObject): Promise<string | ICommonObject>
}
```

**Important**: Changes to `packages/components` require a full `pnpm build` — hot reload does NOT pick them up.

### `packages/agentflow` — Embeddable Agent Flow Component

- **Package name**: `@flowiseai/agentflow`
- **Framework**: React + Vite (built as library)
- **License**: Apache-2.0
- **Purpose**: Standalone embeddable React component for rendering/editing agent workflows
- **Output**: ESM + UMD bundles in `dist/`

Structure:
```
src/
├── atoms/            # Jotai atoms for state
├── core/             # Core types, node-catalog, node-config, theme, validation
├── features/         # Feature modules (canvas, generator, node-editor, node-palette)
├── infrastructure/   # API client, utilities
├── Agentflow.tsx     # Main exported component
└── index.ts          # Package entry point
```

### `packages/api-documentation` — API Docs

- OpenAPI/Swagger documentation for the Flowise REST API
- Served by the server when running

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend | Node.js 18/20, Express.js, TypeScript |
| ORM | TypeORM |
| Databases | SQLite (default), PostgreSQL, MySQL, MariaDB |
| Queue | BullMQ + Redis |
| Frontend | React 18, Vite, MUI v5, ReactFlow, Redux Toolkit |
| AI/LLM | LangChain.js, LlamaIndex, LangGraph |
| Build | Turborepo + pnpm workspaces |
| Testing | Jest, Supertest (backend), React Testing Library (frontend) |
| Linting | ESLint + Prettier |
| Git hooks | Husky + lint-staged |

---

## Development Workflow

### Prerequisites

- **Node.js**: `>=18.15.0 <19.0.0 || ^20`
- **pnpm**: `^10.26.0` — install with `npm i -g pnpm`

### Initial Setup

```bash
cd Flowise
pnpm install      # Install all dependencies
pnpm build        # Build all packages (required before first run)
```

### Development Mode

```bash
pnpm dev          # Start all packages in watch mode (parallel)
```

- UI hot-reloads at `http://localhost:8080`
- Server reloads via `nodemon`
- **Components changes require a manual rebuild**: `cd packages/components && pnpm build`

### Environment Variables

Create `.env` files based on `.env.example`:
- `packages/server/.env` — Server config (port, database, storage, auth, etc.)
- `packages/ui/.env` — Set `VITE_PORT` (default 8080)

Key server env vars:
- `PORT` — HTTP port (default: 3000)
- `DATABASE_TYPE` — `sqlite` | `mysql` | `postgres` (default: sqlite)
- `DATABASE_PATH` — SQLite file location (default: `~/.flowise`)
- `SECRETKEY_PATH` — Encryption key location
- `STORAGE_TYPE` — `local` | `s3` | `gcs` | `azure` (default: local)
- `MODE` — `queue` for distributed mode (requires Redis)
- `DEBUG` — Enable verbose component logs

### Production Build & Start

```bash
pnpm build        # Build everything
pnpm start        # Start the production server
```

---

## Build System

Turborepo orchestrates builds with dependency ordering:

```json
{
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "dev": { "cache": false }
  }
}
```

- `components` must build before `server` (server imports `flowise-components`)
- `ui` builds to `packages/ui/build/` (served as static files by server)
- Individual package builds: `cd packages/<name> && pnpm build`

### Useful Scripts

```bash
pnpm build                  # Build all packages
pnpm build-force            # Clean + force rebuild everything
pnpm dev                    # Dev mode (all packages)
pnpm test                   # Run all tests
pnpm test:coverage          # Tests with coverage
pnpm lint                   # ESLint all files
pnpm lint-fix               # ESLint with auto-fix
pnpm format                 # Prettier format
pnpm clean                  # Remove dist/ in all packages
pnpm nuke                   # Remove dist/ AND node_modules (full reset)
```

---

## Testing

### Backend Tests (Jest)

```bash
cd packages/server
pnpm test                   # jest --runInBand --detectOpenHandles --forceExit
```

### Component Tests (Jest)

```bash
cd packages/components
pnpm test
pnpm test:coverage
```

### Agentflow Tests (Jest + JSDOM)

```bash
cd packages/agentflow
pnpm test
pnpm test:coverage
```

### E2E Tests (Cypress)

```bash
cd packages/server
pnpm e2e                    # Start server + run Cypress
pnpm cypress:open           # Open Cypress UI
```

---

## Database & Migrations

TypeORM is used with migration-based schema management.

**Generate a new migration:**
```bash
cd packages/server
pnpm typeorm:migration-generate -- -n MigrationName
```

**Run migrations:**
```bash
pnpm typeorm:migration-run
```

**Revert last migration:**
```bash
pnpm typeorm:migration-revert
```

Migration files live in `src/database/migrations/{sqlite,postgres,mysql,mariadb}/` — each database engine has its own set. When adding a new entity field, create migrations for **all four** engines.

---

## Code Conventions

### TypeScript / JavaScript

- **Formatter**: Prettier with these settings:
  - `printWidth: 140`
  - `singleQuote: true`
  - `jsxSingleQuote: true`
  - `trailingComma: "none"`
  - `tabWidth: 4`
  - `semi: false`
- **Linter**: ESLint (see root `.eslintrc` / package-level configs)
- Pre-commit hooks run `eslint --fix` on staged files via lint-staged

### Backend Patterns

- **Controllers** handle HTTP request/response, delegate to **Services**
- **Services** contain business logic and call TypeORM repositories
- Routes are registered in `src/routes/` and composed in the main router
- Middleware follows Express conventions; auth middleware is in `enterprise/middleware/`
- Use `logger` from `src/utils/logger.ts` for logging (not `console.log`)

### Creating a New Node (Components Package)

1. Create a directory under the appropriate category in `packages/components/nodes/`
2. Implement the `INode` interface from `src/Interface.ts`
3. Define `label`, `name`, `type`, `icon`, `version`, `category`, `baseClasses`
4. Implement `init()` for initialization, `run()` for execution
5. Export the class as default
6. Rebuild components: `pnpm build` in `packages/components`

Example node skeleton:
```typescript
import { INode, INodeData, INodeParams } from '../../../src/Interface'

class MyNode implements INode {
    label: string
    name: string
    version: number
    type: string
    icon: string
    category: string
    baseClasses: string[]
    inputs: INodeParams[]

    constructor() {
        this.label = 'My Node'
        this.name = 'myNode'
        this.version = 1.0
        this.type = 'MyNode'
        this.icon = 'my-node.svg'
        this.category = 'utilities'
        this.baseClasses = [this.type]
        this.inputs = []
    }

    async init(nodeData: INodeData, input: string): Promise<any> {
        // initialization logic
    }
}

module.exports = { nodeClass: MyNode }
```

### Frontend Patterns (UI Package)

- Components are `.jsx` files (no TypeScript in UI)
- API calls go through `src/api/` modules (one per resource)
- Global state via Redux store in `src/store/`
- Use MUI components and the project theme from `src/themes/`
- Page components live in `src/views/`
- Shared reusable components in `src/ui-component/`

### Branch Naming

Per `CONTRIBUTING.md`:
- Feature branches: `feature/<feature-name>`
- Bug fix branches: `bugfix/<bugfix-name>`

---

## Docker

```bash
# Basic single-container
docker compose -f docker/docker-compose.yml up -d

# Queue mode (server + worker + Redis)
docker compose -f docker/docker-compose-queue-source.yml up -d
```

Environment variables are passed via `.env` file in `docker/`.

---

## Queue / Worker Mode

For high-throughput deployments, Flowise supports a distributed queue architecture:

- `MODE=queue` — Server enqueues predictions to BullMQ
- A separate **worker** process (`pnpm start-worker`) dequeues and processes them
- Requires Redis (`REDIS_URL` or individual `REDIS_HOST`/`REDIS_PORT` vars)
- Optional BullMQ dashboard: `ENABLE_BULLMQ_DASHBOARD=true`

---

## Enterprise Features

Located in `packages/server/src/enterprise/`. Features include:
- SSO (Auth0, GitHub, Google, OpenID Connect)
- RBAC (role-based access control)
- Multi-workspace support
- Audit logging
- Stripe billing integration
- Custom email templates (Handlebars)

Enterprise features require `FLOWISE_EE_LICENSE_KEY` env var.

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `packages/server/src/index.ts` | Express app bootstrap |
| `packages/server/src/NodesPool.ts` | Loads nodes from components at startup |
| `packages/server/src/DataSource.ts` | TypeORM DataSource configuration |
| `packages/server/src/Interface.ts` | Core TypeScript interfaces |
| `packages/components/src/Interface.ts` | Node interface definitions |
| `packages/components/src/handler.ts` | Node execution handler |
| `packages/ui/src/store/` | Redux state management |
| `packages/ui/src/api/` | API client functions |
| `packages/agentflow/src/Agentflow.tsx` | Embeddable agentflow component |
| `turbo.json` | Turborepo build pipeline |
| `pnpm-workspace.yaml` | Workspace package definitions |

---

## Common Issues & Tips

1. **After modifying `packages/components`**, always run `pnpm build` in that package — changes are NOT picked up by hot reload.

2. **Database migrations** must be created for all four DB engines (sqlite, postgres, mysql, mariadb) when changing entities.

3. **Node version**: Use Node 18 or Node 20. Node 19 is explicitly excluded.

4. **pnpm version**: Use pnpm v10. The `pnpm-lock.yaml` is committed and should not be manually edited.

5. **Security**: The `httpSecurity.ts` in components and server-side `HTTP_DENY_LIST` / `HTTP_SECURITY_CHECK` env vars control HTTP security for custom nodes. Do not bypass these without understanding the implications.

6. **Encryption key**: Credentials are AES-encrypted using a key stored at `SECRETKEY_PATH`. Do not change or lose this key in production — it will make existing credentials unreadable.

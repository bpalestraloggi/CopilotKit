# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

**CopilotKit** is a framework for building deeply-integrated AI assistants and agents that work alongside users inside applications. It provides:
- React components and hooks for conversational UI
- Backend runtime for handling AI interactions
- CoAgents: in-app LangGraph-based agents with state management
- Support for generative UI, structured autocomplete, and RAG (frontend knowledge bases)
- Multi-language support: JavaScript/TypeScript (monorepo) + Python SDK

**Key Use Cases**: Form-filling assistants, state machine-based chatbots, data exploration copilots, and agent-driven workflows.

## Project Structure

### Top-Level Layout

- **`CopilotKit/`** – Main monorepo containing all TypeScript/JavaScript packages
- **`sdk-python/`** – Python SDK for integrating CopilotKit with LangGraph/LangChain backends
- **`examples/`** – 20+ demo applications (copilot-form-filling, coagents-travel, coagents-research-canvas, etc.)
- **`docs/`** – Next.js + Fumadocs documentation site
- **`infra/`** – AWS CDK infrastructure for deployment
- **`registry/`** – Component registry / showcase web app
- **`community/`** – Community-contributed demos and content
- **`assets/`** – Logos, banners, promotional materials

### Monorepo Architecture (TypeScript)

**Build Tool**: Turborepo v2 + pnpm v9 workspace

**CopilotKit/packages/** contains:
- **`react-core`** – Core React hooks (`useCopilotChat`, `useCopilotAction`, `useCopilotReadable`, `useCoAgent`, etc.)
- **`react-ui`** – Pre-built UI components (`CopilotPopup`, `CopilotSidebar`, etc.)
- **`react-textarea`** – AI-powered textarea component
- **`runtime`** – Backend runtime for handling copilot actions, state, and LangGraph integration
- **`runtime-client-gql`** – GraphQL client for runtime communication
- **`sdk-js`** – Standalone JavaScript SDK (for non-React environments)
- **`shared`** – Shared types, utilities, and constants

**CopilotKit/utilities/** contains reusable configs:
- **`tsconfig`** – Base TypeScript config (strict mode enabled for most packages)
- **`eslint-config-custom`** – Shared ESLint config
- **`tailwind-config`** – Shared Tailwind CSS config

**CopilotKit/pnpm-workspace.yaml** defines packages across `examples/*`, `packages/*`, and `utilities/*`.

### Python SDK

**Location**: `/sdk-python/`

**Build Tool**: Poetry (Python 3.10+)

**Purpose**: Provides Python bindings for LangGraph agents, LangChain tools, and FastAPI endpoints. Supports optional CrewAI integration.

**Key Modules**:
- `copilotkit/langgraph_agent.py` – LangGraph executor (keep in sync with TypeScript `remote-lg-cloud-action.ts` per dangerfile rules)
- `copilotkit/` – Main package with FastAPI utilities and integrations

## Development Workflow

### Prerequisites
- **Node.js**: 20.x or later
- **pnpm**: v9.x (install globally: `npm i -g pnpm@^9`)
- **Turbo**: v2.x (install globally: `npm i -g turbo@2`)
- **Python**: 3.10+ (for sdk-python work)

### Common Commands

```bash
# From CopilotKit/ directory (where turbo.json lives)

# Install all dependencies
pnpm install

# Build all packages (respects dependency order)
turbo run build

# Build a single package
turbo run build --filter="@copilotkit/react-core"

# Start dev servers (all packages in watch mode, concurrency: 14)
turbo run dev

# Start a specific package in dev mode
turbo run dev --filter="@copilotkit/react-core"

# Run linting across all packages
turbo run lint

# Check types
turbo run check-types

# Format code (Prettier: .ts, .tsx, .md)
pnpm run format

# Check formatting
pnpm run check-prettier

# Run tests
turbo run test

# Run tests for one package
turbo run test --filter="@copilotkit/react-core"

# Clean all build artifacts
turbo clean

# Full rebuild from scratch
pnpm run freshbuild
```

### Commit Message Convention

Follow the format: `<type>(<package>): <subject>`

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`

**Example**: `fix(react-core): handle missing action parameters`

**Example**: `feat(runtime): add GraphQL schema generation`

Branch naming: `docs/123-title`, `feat/123-title`, `fix/123-title`

### Pre-commit Hooks

Husky is configured to run:
```bash
cd CopilotKit && pnpm run precommit
```

This generates auto-generated documentation files before committing. If you see pre-commit failures, run `pnpm run docs` manually.

## Testing & Linting

### Test Framework
**Jest** v29 is used across most packages. Config examples:
- `packages/react-core/jest.config.js`
- `packages/runtime/jest.config.js`

### TypeScript Strictness
- Most packages use strict mode enabled
- `runtime/tsconfig.json` has `"strict": false` (legacy support)
- Base config at `utilities/tsconfig/base.json` targets ES2017 + DOM

### Linting
- **ESLint**: Custom config in `CopilotKit/.eslintrc.js` (extends `eslint-config-custom`)
- **Prettier**: `.prettierrc` (includes Tailwind CSS plugin)

## Code Review & Release Process

### Pull Request Rules
1. **All PRs require review** by the CopilotKit team
2. **Branch names must follow convention** (see above)
3. **Commit messages must be structured** (see above)
4. **CodeRabbit** auto-reviews all PRs (profile: "chill", no request-changes on drafts)
5. **Danger.js** enforces synchronization: if you modify `sdk-python/copilotkit/langgraph_agent.py`, you must also update `CopilotKit/packages/runtime/src/lib/runtime/remote-lg-cloud-action.ts` (or vice versa)

### Automatic Merge
**Kodiak** is configured for:
- Squash merge strategy (single commit per PR)
- Requires "automerge" label to merge
- Auto-deletes branch on merge
- Optimistic updates + prioritize ready-to-merge

### Version Management
**Changesets** (`.changeset/` directory) are used for version bumping. Maintainers manage releases via GitHub Actions.

### Renovate
Renovate auto-updates dependencies:
- Enabled for core packages in `CopilotKit/packages/**`
- Enabled for examples (CopilotKit packages only)
- Disabled for most other deps (manual review)
- Poetry support enabled for `sdk-python/`

## Documentation

**Site**: `/docs/` – Next.js + Fumadocs

**Commands**:
```bash
pnpm run dev      # Start dev server (port 3000)
pnpm run build    # Build static site
pnpm run start    # Start production server
```

**Auto-generated**: `pnpm run docs` generates API docs from TypeScript comments (run before commit).

## Important File Patterns

### Adding a New Package

1. Create `CopilotKit/packages/<new-package>/`
2. Add `package.json` with proper `@copilotkit/<name>` namespace
3. Extend `tsconfig` from `../../utilities/tsconfig/base.json`
4. Add to pnpm workspace (automatic if in `packages/` folder)
5. Turbo picks it up automatically

### Exposing Types & APIs

Packages use **dual exports** (CommonJS + ESM):
```json
"exports": {
  ".": {
    "import": "./dist/index.mjs",
    "require": "./dist/index.js",
    "types": "./dist/index.d.ts"
  }
}
```

Always re-export from index files for clean public APIs.

### Runtime Integration
The `runtime` package and `runtime-client-gql` have a special Turbo task:
- `@copilotkit/runtime#generate-graphql-schema` runs before building runtime-client-gql
- GraphQL schema is auto-generated, synced via codegen

## Special Automation & Tooling

### GitHub Actions Workflows
- **`ci.yml`** – Runs on every PR/main push (tests on Node 18.x + 20.x)
- **`quality.yml`** – Linting, type checking
- **`danger.yml`** – Enforces commit/file rules
- **`release.yml`** – Publishes to npm (changesets)

### Danger.js
Located in `dangerfile.js`, enforces:
- **Python/TypeScript sync rule**: Modifying LangGraph executor in one language must update the other

### CodeRabbit Config (`.coderabbit.yaml`)
- Auto-review enabled (no changes requested on drafts)
- "Chill" profile (constructive, not blocking)
- High-level summaries included

## Key Architecture Notes

### Frontend State Management (react-core)
- `useCopilotChat()` – Headless chat state (messages, append, setMessages)
- `useCopilotAction()` – Register actions with parameters, handlers, and optional generative UI renders
- `useCopilotReadable()` – Expose app state to copilot (RAG/context)
- `useCoAgent()` – Share state with LangGraph agents (bi-directional)
- `useCoAgentStateRender()` – Stream agent state back to UI for intermediate updates

### Backend Runtime (runtime)
- Handles action execution, state persistence, and LangGraph orchestration
- Exposes GraphQL API for frontend communication
- Supports streaming responses and intermediate state updates
- LangGraph agents can be local or cloud-hosted

### CoAgents Pattern
- Frontend and backend share state via `agentState`
- Agents defined in LangGraph (Python or JS) run asynchronously
- `renderAndWaitForResponse()` enables human-in-the-loop approval flows
- Intermediate state can be streamed back via `emitIntermediateState` config

### Generative UI
- Actions can include a `render()` function for progressive rendering
- Supports both streaming results and step-by-step state updates
- Examples: spreadsheet fills, document generation, step-by-step processes

## Testing & Debugging

### Running Specific Tests
```bash
cd CopilotKit/packages/react-core
pnpm test -- --testNamePattern="useCopilotChat"

# Or via Turbo
turbo run test --filter="@copilotkit/react-core"
```

### Build Debugging
- Check Turbo cache: `turbo run build --no-cache`
- View task graph: `turbo run build --graph`
- Stream output: Turbo uses `"ui": "stream"` in turbo.json

### Python SDK Testing
```bash
cd sdk-python
poetry run pytest
```

## Naming & Code Conventions

### Hook Naming
All React hooks follow the `use*` pattern:
- `useCopilotChat` – Chat state
- `useCopilotAction` – Action registration
- `useCopilotReadable` – Context exposure
- `useCoAgent` – Agent state sharing
- `useCoAgentStateRender` – Agent state rendering

### Package Naming
All public packages use the `@copilotkit/` scope:
- `@copilotkit/react-core`
- `@copilotkit/react-ui`
- `@copilotkit/runtime`

Python: `copilotkit` (simple namespace)

### Action Parameter Types
Actions use strongly-typed parameters with `type`, `description`, and `attributes`:
```typescript
parameters: [
  {
    name: "rows",
    type: "object[]",
    attributes: [
      { name: "cells", type: "object[]", ... }
    ]
  }
]
```

## Common Troubleshooting

### Build Fails
- Run `pnpm install --frozen-lockfile`
- Ensure Node 20.x+
- Check Turbo cache: `turbo clean && turbo run build`

### Type Errors
- Some packages intentionally have `"strict": false` (runtime, for legacy support)
- Always extend the shared tsconfig at `utilities/tsconfig/base.json`

### Test Failures
- Tests run in isolation; check for missing mocks
- Jest used throughout; check `jest.config.js` in each package

### Pre-commit Hook Fails
- Run `cd CopilotKit && pnpm run docs` to regenerate API docs
- This is required before committing

### Python/TypeScript Sync Issues
- Danger.js checks: modifying one requires updating the other
- Compare `sdk-python/copilotkit/langgraph_agent.py` with `CopilotKit/packages/runtime/src/lib/runtime/remote-lg-cloud-action.ts`

---

**Last Updated**: Based on codebase state at 2026-05-16

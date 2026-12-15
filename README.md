# Engineering Portfolio — Diego Amador

Personal software engineering and architecture portfolio built with **React 19**, **TypeScript**, **Vite**, **Tailwind CSS v4**, **TanStack Router**, and **TanStack Query**.

## Documentation & Specs (`docs/`)

Structured using Spec-Driven Architecture practices:
- [`docs/PROJECT_MAP.md`](./docs/PROJECT_MAP.md) — File tree, routes, components, and data flow
- [`docs/SPECS.md`](./docs/SPECS.md) — Scope, active features, and product guidelines
- [`docs/DECISIONS.md`](./docs/DECISIONS.md) — Architecture Decision Records (ADRs)
- [`docs/CHANGELOG.md`](./docs/CHANGELOG.md) — Chronological engineering log

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React
- **Routing & State:** TanStack Router, TanStack Query
- **Code Quality:** Oxlint, TypeScript strict build (`tsc -b`)

## Local Development

```bash
pnpm install
pnpm dev      # Start Vite dev server
pnpm lint     # Run oxlint
pnpm build    # Type-check and build production bundle
```

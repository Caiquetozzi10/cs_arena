# CS Arena

**Competitive platform for Counter-Strike teams.** Find opponents, organize 5v5 matches, track performance and build a competitive history across CS2 and CS:GO.

> Project status: foundation / MVP planning. This repository is the source of truth for implementation.

## Product principles

- Team-versus-team matchmaking only in the initial release; no solo queue.
- Five starters per team, with optional substitutes.
- Separate profiles, ratings, maps and statistics for CS2 and CS:GO.
- Official match records must be auditable; players cannot directly edit confirmed results.
- Responsive web first, then PWA, followed by mobile apps.
- Real-money features remain disabled until legal, compliance and operational approval.

## Planned stack

- Web: React, TypeScript, Vite, Tailwind CSS and accessible UI primitives.
- API: Node.js, TypeScript and NestJS.
- Data: PostgreSQL, with Supabase services where appropriate.
- Realtime and jobs: WebSockets, Redis and BullMQ.
- Demo analysis: isolated Python workers; CS2 and CS:GO parsers are treated separately.
- Quality: Vitest/Jest, Playwright, API integration tests and GitHub Actions.

## Repository layout

```
apps/
  web/                 # React web application
  api/                 # NestJS API
services/
  demo-worker/         # Python demo processing workers
packages/
  shared/              # Shared contracts and schemas
  config/              # Shared tooling configuration
infra/                 # Local development and deployment infrastructure
docs/                  # Product, architecture and engineering decisions
```

## Getting started

The application workspaces are being introduced incrementally. See [docs/architecture/overview.md](docs/architecture/overview.md) and [docs/roadmap.md](docs/roadmap.md) for the current technical baseline and delivery sequence.

## Security

Never commit secrets, API keys, Steam credentials or production data. Copy environment examples to local environment files and use managed secret storage for deployed environments. Report security issues privately to the repository owner.

## License

All rights reserved unless and until a license is added to this repository.

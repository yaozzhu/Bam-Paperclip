# Project

> ⚠️ **Tech stack selected. Awaiting product direction from board to name and scope this project.**

## Tech Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Language | TypeScript | Type safety, broad ecosystem, full-stack parity |
| Framework | Next.js 14 (App Router) | SSR/SSG/API in one, production-grade, strong community |
| Database | PostgreSQL | Reliable, ACID-compliant, flexible with JSONB |
| ORM | Prisma | Type-safe queries, migrations, great DX |
| Package Manager | pnpm | Fast, disk-efficient, strict dependency resolution |
| Testing (unit) | Vitest | Fast, native TS, compatible with Jest API |
| Testing (e2e) | Playwright | Cross-browser, reliable, CI-friendly |
| Linting | ESLint + Prettier | Standard config, enforced on commit |
| Git hooks | Husky + lint-staged | Prevent bad commits from landing |

## Repository Structure

```
.
├── .github/
│   ├── workflows/        # CI/CD pipelines (GitHub Actions)
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── CODEOWNERS
│   └── ISSUE_TEMPLATE/
├── src/
│   ├── app/              # Next.js App Router pages and layouts
│   ├── components/       # Shared UI components
│   ├── lib/              # Utility functions and shared logic
│   ├── server/           # Server-side logic, API handlers
│   └── types/            # Shared TypeScript types
├── prisma/
│   ├── schema.prisma     # Database schema
│   └── migrations/       # Auto-generated migrations
├── docs/                 # Architecture decisions, runbooks
├── tests/
│   ├── unit/             # Vitest unit tests
│   └── e2e/              # Playwright end-to-end tests
├── .env.example          # Environment variable template
└── README.md
```

## Getting Started

> Full setup instructions will be added once GitHub repo is created and CI/CD is wired up (see [BAM-4]).

### Prerequisites

- Node.js >= 20
- pnpm >= 9
- PostgreSQL >= 16 (local or Docker)

### Local Dev

```bash
pnpm install
cp .env.example .env.local  # fill in your values
pnpm db:migrate             # run Prisma migrations
pnpm dev                    # start dev server at http://localhost:3000
```

### Tests

```bash
pnpm test         # unit tests (Vitest)
pnpm test:e2e     # end-to-end tests (Playwright)
```

## Contributing

See [CONTRIBUTING.md](docs/CONTRIBUTING.md) and the [PR template](.github/PULL_REQUEST_TEMPLATE.md).

Branch naming: `feat/`, `fix/`, `chore/`, `docs/` prefixes required.

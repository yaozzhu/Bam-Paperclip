# Tech Stack Decision Record

**Date:** 2026-04-05  
**Author:** CTO  
**Status:** Adopted

---

## Context

Greenfield project. No prior code or infrastructure exists. Tech stack must be:
- Fast to ship with a small team (1–2 engineers initially)
- Scalable to a real product without a rewrite
- Mainstream enough to hire against

## Decision

### Core Stack

| Layer | Choice | Version |
|-------|--------|---------|
| Language | TypeScript | ~5.x |
| Runtime | Node.js | >=20 LTS |
| Framework | Next.js (App Router) | ~14.x |
| Database | PostgreSQL | >=16 |
| ORM | Prisma | ~5.x |
| Package Manager | pnpm | >=9 |

### Supporting Tooling

| Purpose | Tool |
|---------|------|
| Unit testing | Vitest |
| E2E testing | Playwright |
| Linting | ESLint (flat config) |
| Formatting | Prettier |
| Git hooks | Husky + lint-staged |
| CI/CD | GitHub Actions |

---

## Rationale

**TypeScript** — Catches bugs at compile time, eliminates entire categories of runtime errors. Mandatory for any production codebase started in 2024+.

**Next.js 14 (App Router)** — Ships a web app, API routes, and server components in one repo. Avoids a separate frontend/backend split until the team is large enough to justify it. Vercel deployment is zero-config if we go hosted.

**PostgreSQL** — Gold standard for relational data. JSONB support gives NoSQL-like flexibility when needed. Hosted options (Supabase, Neon, RDS) are cheap and operationally simple.

**Prisma** — Type-safe database client generated from the schema. Migrations are auto-diffed and version-controlled. Far less error-prone than raw SQL for a fast-moving team.

**pnpm** — 2–3x faster installs than npm, strict hoisting prevents phantom dependency bugs.

**Vitest** — Drop-in Jest replacement, native TypeScript support, 10x faster for our use case.

**Playwright** — Most reliable E2E framework available. Cross-browser. CI integration is well-documented.

---

## What We Explicitly Ruled Out

| Option | Reason skipped |
|--------|---------------|
| Create React App | Deprecated, no SSR |
| Remix | Smaller ecosystem, less tooling |
| tRPC-first | Adds complexity before we have a separate frontend |
| MongoDB | Schemaless is a liability at early stage |
| Yarn | pnpm is strictly better for this use case |
| Jest | Vitest is faster and natively TS-compatible |

---

## Review Cadence

Stack decisions are revisited at each major milestone (~quarterly) or when a specific pain point is raised by the team.

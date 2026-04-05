# Deployment Runbook

**Last updated:** 2026-04-05  
**Owner:** CTO

---

## Overview

Two environments: **staging** and **production**.  
Deployment platform: **Vercel** (zero-config for Next.js).  
Database: **PostgreSQL** hosted on Supabase (or Neon/RDS — see provider notes below).

| Environment | URL | Auto-deploy | Trigger |
|-------------|-----|-------------|---------|
| Staging | `https://staging.yourapp.com` | Yes | Push to `main` |
| Production | `https://yourapp.com` | No | GitHub Release or manual workflow |

---

## Development Workflow

```
feature/your-feature-name
        ↓
      Pull Request → CI runs (lint + type-check + unit tests + build)
        ↓
      Code Review (at least 1 approval required)
        ↓
    Merge to main → Auto-deploy to staging
        ↓
   Manual smoke test on staging
        ↓
  Create GitHub Release → Auto-deploy to production
```

### Branch naming

| Prefix | Use case |
|--------|----------|
| `feature/` | New features |
| `fix/` | Bug fixes |
| `chore/` | Tooling, config, deps |
| `docs/` | Documentation only |

See `docs/CONTRIBUTING.md` for full conventions.

---

## Environment Variables

### Strategy

- **Secrets** (sensitive): stored in GitHub Secrets, injected at deploy time. Never logged, never in `.env`.
- **Variables** (non-sensitive config): stored in GitHub Variables. Safe to view in logs.
- **Local dev**: copy `.env.example` → `.env.local`. Never commit `.env.local`.

### Required secrets per environment

| Secret | Description | Staging | Production |
|--------|-------------|---------|------------|
| `DATABASE_URL` | PostgreSQL connection string | `STAGING_DATABASE_URL` | `PROD_DATABASE_URL` |
| `NEXTAUTH_SECRET` | Auth signing key (generate with `openssl rand -base64 32`) | `STAGING_NEXTAUTH_SECRET` | `PROD_NEXTAUTH_SECRET` |
| `VERCEL_TOKEN` | Vercel deploy token | shared | shared |
| `VERCEL_ORG_ID` | Vercel org | shared | shared |
| `VERCEL_PROJECT_ID` | Vercel project | shared | shared |

### Required variables per environment

| Variable | Description |
|----------|-------------|
| `STAGING_APP_URL` | e.g. `https://staging.yourapp.com` |
| `PROD_APP_URL` | e.g. `https://yourapp.com` |

### Adding a new environment variable

1. Add it to `.env.example` with a placeholder value and comment.
2. Add it to the relevant GitHub Secret or Variable (Settings → Secrets / Variables → Actions).
3. Reference it in `.github/workflows/deploy.yml` under the appropriate `env:` block.
4. Document it in this table.

---

## Initial Setup (One-time)

### 1. Create Vercel project

```bash
# Install Vercel CLI if needed
pnpm add -g vercel

# Link project (run from repo root)
vercel link
```

Save the `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` from the Vercel dashboard as GitHub Secrets.

### 2. Provision databases

**Staging:**
```bash
# Example using Supabase CLI
supabase projects create yourapp-staging --region us-east-1
# Copy the connection string → STAGING_DATABASE_URL
```

**Production:**
```bash
supabase projects create yourapp-prod --region us-east-1
# Copy the connection string → PROD_DATABASE_URL
```

### 3. Configure GitHub Environments

Go to: **GitHub repo → Settings → Environments**

Create two environments:
- `staging` — no protection rules
- `production` — require approval from at least 1 reviewer

### 4. Set branch protection on `main`

Go to: **GitHub repo → Settings → Branches → Add rule for `main`**

- Require pull request before merging
- Require status checks: `lint`, `unit-tests`, `build`
- Require branches to be up to date before merging
- Require 1 approving review
- Dismiss stale reviews on new push

---

## Deploying to Production

### Normal release path

1. Ensure `main` is green (all CI checks passing).
2. Go to **GitHub → Releases → Draft a new release**.
3. Create a tag: `v<major>.<minor>.<patch>` (e.g., `v1.0.0`).
4. Write release notes.
5. Publish release → GitHub Actions triggers `deploy-production` job.
6. Monitor the Actions run. If it fails, see **Rollback** below.

### Manual / emergency deploy

```bash
# Trigger via GitHub Actions UI
# Go to: Actions → Deploy → Run workflow → select 'production'
```

Or via CLI:
```bash
gh workflow run deploy.yml -f environment=production
```

---

## Database Migrations

Migrations run automatically before each deployment.

**Manual migration (if needed):**
```bash
# Staging
DATABASE_URL=<staging-url> pnpm db:migrate

# Production
DATABASE_URL=<prod-url> pnpm db:migrate
```

**Generate a new migration after schema change:**
```bash
pnpm db:migrate:dev --name describe-your-change
```

Commit the generated migration file alongside the schema change. Never hand-edit migration files.

---

## Rollback

### Application rollback

Vercel keeps the last 3 successful deployments. To roll back:

```bash
vercel rollback --yes
```

Or from the Vercel dashboard: **Deployments → find previous → Promote to Production**.

### Database rollback

Prisma does not auto-generate down migrations. If a migration needs to be reverted:

1. Write a new migration that undoes the change.
2. Deploy it as a regular migration.
3. Never `prisma migrate reset` on production.

---

## Monitoring & Alerts

| Signal | Tool | Who gets alerted |
|--------|------|-----------------|
| Failed deploy | GitHub Actions → email | CTO |
| Uptime / error rate | Add Vercel Analytics or Sentry | TBD |
| Slow queries | Supabase Dashboard | TBD |

Set up [Vercel deployment notifications](https://vercel.com/docs/deployments/notifications) for Slack or email alerts.

---

## Local Development

```bash
# 1. Clone the repo
git clone <repo-url>
cd <repo-name>

# 2. Install dependencies
pnpm install

# 3. Set up local env
cp .env.example .env.local
# Edit .env.local with your local Postgres URL

# 4. Run migrations
pnpm db:migrate:dev

# 5. Start the dev server
pnpm dev
```

### Running tests locally

```bash
# Unit tests (watch mode)
pnpm test:unit

# Unit tests (single run + coverage)
pnpm test:unit:ci

# E2E tests (requires running app + DB)
pnpm test:e2e

# E2E tests with UI
pnpm test:e2e:ui
```

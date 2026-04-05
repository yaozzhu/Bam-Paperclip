# Contributing Guide

## Workflow

1. Create a branch from `main` using the naming convention:
   - `feat/short-description` — new features
   - `fix/short-description` — bug fixes
   - `chore/short-description` — maintenance, deps, config
   - `docs/short-description` — documentation only

2. Make your changes. Keep PRs small and focused (one logical change per PR).

3. Run checks locally before pushing:
   ```bash
   pnpm lint
   pnpm type-check
   pnpm test
   ```

4. Open a PR against `main`. Fill in the PR template completely.

5. At least one CODEOWNER approval is required to merge.

6. Merge via **Squash and Merge**. The PR title becomes the commit message.

## Branch Protection (main)

- Direct pushes to `main` are blocked.
- All CI checks must pass before merge.
- At least 1 approving review required.
- Stale approvals are dismissed on new commits.

## Commit Messages

Format: `type: short description`

Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`

Example: `feat: add user authentication flow`

## Code Style

- ESLint and Prettier are enforced via Husky pre-commit hook.
- Run `pnpm format` to auto-fix formatting before committing.

## Environment Setup

See [README.md](../README.md) for local dev setup.

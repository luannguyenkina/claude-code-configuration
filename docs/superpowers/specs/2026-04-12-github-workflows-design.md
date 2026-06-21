# GitHub Workflows Design — next-nest-monorepo

## Context

The next-nest-monorepo (Turborepo: Next.js + NestJS) has no CI/CD workflows. This design establishes a complete GitHub Actions pipeline covering PR quality gates, automated testing, and production deployment.

**Deployment targets:**
- Frontend (Next.js): Vercel (auto-deploy via GitHub integration)
- Backend (NestJS): Separate host (Railway / AWS / Docker)
- Database: Prisma with PostgreSQL

**Branching:** main + feature branches. PRs merge to main. Merge to main = auto-deploy to production.

---

## Workflow Files

```
.github/workflows/
├── pr-checks.yml          # PR quality gates
├── deploy-backend.yml     # Auto-deploy NestJS on merge to main
└── e2e.yml                # E2E tests on PR + nightly
```

Note: Frontend deployment is handled by Vercel's GitHub integration (no workflow needed).

---

## 1. PR Checks (`pr-checks.yml`)

**Trigger:** `pull_request` to `main` (opened, synchronize, reopened)

**Jobs (run in parallel, Turborepo-filtered to affected packages):**

| Job | Command | Purpose |
|-----|---------|---------|
| lint | `turbo run lint --filter=...[origin/main]` | Code style, ESLint |
| typecheck | `turbo run typecheck --filter=...[origin/main]` | TypeScript compilation |
| unit-tests | `turbo run test --filter=...[origin/main]` | Jest unit tests |
| build | `turbo run build --filter=...[origin/main]` | Verify it compiles |

**Environment:**
- `runs-on: ubuntu-latest`
- Node.js 22 (LTS)
- pnpm with caching
- Turborepo remote cache (optional)

**Branch protection rules (GitHub Settings):**
- Require all 4 status checks to pass before merge
- Require PR review (1 approval minimum)
- Require branch to be up-to-date with main

**Workflow structure:**

```yaml
name: PR Checks
on:
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # needed for Turborepo diff
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run lint --filter=...[origin/main]

  typecheck:
    runs-on: ubuntu-latest
    steps:
      # same setup steps
      - run: pnpm turbo run typecheck --filter=...[origin/main]

  unit-tests:
    runs-on: ubuntu-latest
    steps:
      # same setup steps
      - run: pnpm turbo run test --filter=...[origin/main]

  build:
    runs-on: ubuntu-latest
    steps:
      # same setup steps
      - run: pnpm turbo run build --filter=...[origin/main]
```

---

## 2. Deploy Backend (`deploy-backend.yml`)

**Trigger:** `push` to `main` with path filter

```yaml
on:
  push:
    branches: [main]
    paths:
      - 'apps/api/**'
      - 'packages/database/**'
      - 'packages/shared/**'
```

**Jobs (sequential):**

| Step | What | Why |
|------|------|-----|
| 1. Build | `turbo run build --filter=apps/api` | Compile NestJS |
| 2. Migrate | `prisma migrate deploy` | Apply pending DB migrations |
| 3. Deploy | Deploy to host | Push built app to production |
| 4. Health check | `curl $BACKEND_URL/health` | Verify deployment works |
| 5. Notify | Post to Slack/Discord | Alert team on success/failure |

**Secrets needed:**
- `DATABASE_URL` — production database connection
- Deploy credentials (varies by host: Railway token, AWS credentials, etc.)
- `SLACK_WEBHOOK_URL` (optional)

**Workflow structure:**

```yaml
name: Deploy Backend
on:
  push:
    branches: [main]
    paths:
      - 'apps/api/**'
      - 'packages/database/**'
      - 'packages/shared/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run build --filter=apps/api

      # Database migration
      - run: pnpm --filter database prisma migrate deploy
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      # Deploy (example: Railway)
      # - uses: railwayapp/deploy@v1
      #   with:
      #     service: api
      #     token: ${{ secrets.RAILWAY_TOKEN }}

      # Health check
      - run: |
          sleep 30
          curl --fail --retry 5 --retry-delay 10 ${{ vars.BACKEND_URL }}/health

      # Notify (optional)
      # - uses: slackapi/slack-github-action@v2
      #   with:
      #     webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
      #     payload: '{"text": "Backend deployed to production"}'
```

---

## 3. E2E Tests (`e2e.yml`)

**Triggers:**
- `pull_request` to `main` (if web or api files changed)
- `schedule: cron '0 2 * * *'` (nightly regression check)

**Jobs:**

| Step | What |
|------|------|
| 1. Setup | Install deps, build apps |
| 2. Start services | Start NestJS API + seed test DB |
| 3. Run Playwright | Execute e2e tests with sharding |
| 4. Upload artifacts | Test report, screenshots on failure |

**Workflow structure:**

```yaml
name: E2E Tests
on:
  pull_request:
    branches: [main]
    paths:
      - 'apps/web/**'
      - 'apps/api/**'
      - 'packages/**'
      - 'playwright.config.*'
  schedule:
    - cron: '0 2 * * *'

jobs:
  e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 30

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run build

      # Setup test database
      - run: pnpm --filter database prisma migrate deploy
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
      - run: pnpm --filter database prisma db seed
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test

      # Start backend
      - run: pnpm --filter api start &
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
          PORT: 4000

      # Install Playwright browsers
      - run: pnpm exec playwright install --with-deps chromium

      # Run e2e tests
      - run: pnpm exec playwright test
        env:
          BASE_URL: http://localhost:3000
          API_URL: http://localhost:4000

      # Upload test results
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 14

      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-screenshots
          path: test-results/
          retention-days: 7
```

---

## 4. Frontend Deployment (Vercel)

No workflow file needed. Handled by Vercel's GitHub integration:

| Event | Vercel Behavior |
|-------|----------------|
| PR opened/updated | Preview deployment (unique URL per PR) |
| Merge to main | Production deployment |
| Rollback | Via Vercel dashboard or `vercel rollback` |

**Setup:** Connect the repo in Vercel dashboard → Settings → Git → set root directory to `apps/web`.

---

## 5. Pipeline Summary

```
Feature Branch                         main
    │                                   │
    ├─ PR opened ──────────────────────►│
    │   ├─ pr-checks.yml               │
    │   │  ├─ lint (affected)          │
    │   │  ├─ typecheck (affected)     │
    │   │  ├─ unit tests (affected)    │
    │   │  └─ build check             │
    │   ├─ e2e.yml (if web/api changed)│
    │   └─ Vercel preview deploy       │
    │                                   │
    ├─ All checks pass ──► Merge ──────►│
    │                                   ├─ Vercel auto-deploys frontend
    │                                   ├─ deploy-backend.yml (if api changed)
    │                                   │  ├─ build NestJS
    │                                   │  ├─ prisma migrate deploy
    │                                   │  ├─ deploy to host
    │                                   │  └─ health check + notify
    │                                   │
    │                           Nightly ├─ e2e.yml (scheduled regression)
```

---

## 6. GitHub Repository Settings

Configure these in GitHub → Settings → Branches → Branch protection rules for `main`:

- [x] Require a pull request before merging
- [x] Require approvals (1 minimum)
- [x] Require status checks to pass: `lint`, `typecheck`, `unit-tests`, `build`
- [x] Require branches to be up to date before merging
- [x] Do not allow bypassing the above settings

---

## 7. Secrets & Variables

| Name | Type | Purpose |
|------|------|---------|
| `DATABASE_URL` | Secret | Production Postgres connection string |
| `BACKEND_URL` | Variable | Production backend URL for health checks |
| `RAILWAY_TOKEN` (or equivalent) | Secret | Backend deploy credentials |
| `SLACK_WEBHOOK_URL` | Secret | Deploy notifications (optional) |
| `TURBO_TOKEN` | Secret | Turborepo remote cache (optional) |
| `TURBO_TEAM` | Variable | Turborepo team name (optional) |

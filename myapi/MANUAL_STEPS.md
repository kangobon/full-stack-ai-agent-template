# Manual setup steps for myapi

The generator created the code. These are the **one-time external setup steps**
that can't be automated — accounts to create, keys to copy, services to provision.

> Skip ahead to "After every deploy" at the bottom for things you'll re-do
> regularly. Items above are one-time per environment.

---

## Secrets

```bash
cp backend/.env.example backend/.env
```

Then in `backend/.env`:

- [ ] **`SECRET_KEY`** — replace with a fresh value: `openssl rand -hex 32`
- [ ] **`API_KEY`** — replace with a fresh value: `openssl rand -hex 32`

These are used to sign JWTs and authenticate service-to-service calls. Rotate at every environment promotion (dev → staging → prod each get their own).


## PostgreSQL

- [ ] Provision a PostgreSQL ≥ 14 instance (local: `docker compose up -d db`; managed: Neon / Supabase / RDS / Cloud SQL).
- [ ] Set `DATABASE_URL` in `.env` to the **async** connection string: `postgresql+asyncpg://user:pass@host:5432/dbname`.
- [ ] Run migrations: `cd backend && uv run alembic upgrade head`.

## OpenAI

- [ ] Create API key at https://platform.openai.com/api-keys.
- [ ] Set `OPENAI_API_KEY` in `.env`.
- [ ] (Optional) Set spending limit on OpenAI dashboard to avoid surprise bills.

## RAG (pgvector)

- [ ] Run `CREATE EXTENSION vector;` against your Postgres database (already added to migration `0007`).

- [ ] (Optional) Ingest seed documents: `uv run myapi rag-ingest /path/to/file.pdf --collection docs`.

## Redis

- [ ] Local: `docker compose up -d redis` (already in compose file).
- [ ] Managed: Upstash / Redis Cloud / ElastiCache. Set `REDIS_URL` in `.env`.

## Transactional email

- [ ] Sign up at https://resend.com.
- [ ] Verify your sending domain (DNS DKIM/SPF records).
- [ ] Create API key → set `RESEND_API_KEY` in `.env`.
- [ ] Set `EMAIL_FROM=noreply@yourdomain.com` (must be on verified domain).

## Sentry

- [ ] Create project at https://sentry.io/.
- [ ] Copy DSN → set `SENTRY_DSN` in `.env`.
- [ ] (Optional) Configure release tracking in CI by setting `SENTRY_RELEASE` to git SHA before deploy.

## Logfire (Pydantic observability)

- [ ] Create account at https://logfire.pydantic.dev.
- [ ] Run `uv run logfire auth` once locally to bootstrap.
- [ ] Get write token → set `LOGFIRE_TOKEN` in `.env` for non-local environments.

## Kubernetes deploy

- [ ] Build + push images: see `docs/deploy.md` → Kubernetes section.
- [ ] Create cluster secret from `.env`: `kubectl create secret generic app-secrets --from-env-file=backend/.env`.
- [ ] Update image tags in `k8s/deployment.yaml`.
- [ ] Apply: `kubectl apply -f k8s/`.

---

## After every deploy

- [ ] Run database migrations: `alembic upgrade head` (CI step or post-deploy job).
- [ ] Smoke test `/api/v1/health` returns `{"status": "ok"}`.
- [ ] Frontend loads, login → dashboard flow works.
- [ ] Logs flowing to your aggregator.

---

## Where to find more

- `ENV_VARS.md` — exhaustive env var reference
- `docs/deploy.md` — platform-specific deployment recipes
- `SECURITY.md` — security model + production hardening checklist
- `CONTRIBUTING.md` — dev environment setup
- `docs/architecture.md` — codebase layered architecture rules

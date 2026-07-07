# PagePilot AI

Facebook Page management SaaS — manage multiple Meta accounts and hundreds of Pages from one dashboard, using the official Meta Graph API.

This repo currently contains **Milestone 0 — Foundation**: monorepo scaffold, Docker Compose infra, Prisma schema, a bootable NestJS API (health check + Auth: register/login/JWT + Meta OAuth callback stub), and a bootable Next.js frontend (login + dashboard placeholder).

## Stack
Next.js · NestJS · PostgreSQL/Prisma · Redis · BullMQ · S3-compatible storage · Docker

## Getting started (local dev)

```bash
# 1. Install dependencies
npm install

# 2. Copy env file and fill in secrets (Meta App ID/Secret, JWT secrets, encryption key)
cp .env.example .env

# 3. Start infra (Postgres, Redis, MinIO)
docker compose -f docker/docker-compose.yml up postgres redis minio -d

# 4. Generate Prisma client and run migrations
npm run prisma:generate
npm run prisma:migrate

# 5. Run the API and Web app (in separate terminals)
npm run dev:api    # http://localhost:4000/api/v1  (Swagger: /api/docs)
npm run dev:web    # http://localhost:3000
```

## Full Docker (API + Web + infra together)

```bash
docker compose -f docker/docker-compose.yml up --build
```

## Project structure

```
apps/api      → NestJS backend (feature modules, Prisma schema)
apps/web      → Next.js frontend (App Router, Tailwind, dark theme)
packages/     → shared TypeScript types used by both apps
docker/       → Dockerfiles + docker-compose.yml
```

## Roadmap
See `PagePilot-AI-Architecture.md` for the full system design, database schema, API contract, and the milestone-by-milestone build plan. Next up: **Milestone 1 — Auth & Workspaces (RBAC)**.

## Meta Platform compliance
All Page data is fetched exclusively through the official Meta Graph API using permissions the app has been approved for. No scraping, no unofficial endpoints, no bypassing of Meta's platform restrictions.

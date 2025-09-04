# Lifestyle Compass — Monorepo Boilerplate

This is a lightweight boilerplate for **Lifestyle Compass** (monorepo):
- `apps/api` — minimal NestJS-like backend scaffold (TypeScript + Prisma schema)
- `apps/mobile` — Expo React Native (TypeScript) minimal app with Dashboard/Health/Finance screens
- `packages/shared` — shared types (optional)

See `docs/` for quick setup notes.

## Quick start (local)
Requirements: Node 18+, pnpm, Docker (for Postgres)

1. Install dependencies (root):
```bash
npm i -g pnpm
pnpm install
```
2. Start Postgres (example):
```bash
docker run --name lifestyle-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e POSTGRES_DB=lifestyle -p 5432:5432 -d postgres:16
```
3. Setup API env and migrate (apps/api):
```bash
# edit apps/api/.env with DATABASE_URL
cd apps/api
pnpm prisma generate
pnpm prisma migrate dev --name init
pnpm run start:dev
```
4. Run mobile:
```bash
cd apps/mobile
pnpm install
pnpm start
```

This is a starter skeleton. Customize auth, CI, and hosting as needed.

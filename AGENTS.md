## Project

**FlowBoard**

A real-time collaborative Kanban board that demonstrates mastery of WebSockets, presence systems, CRDTs, and complex frontend interactions. Built as a portfolio project that impresses recruiters in 30 seconds via a demo mode with simulated bot collaborators -- no second user required.

**Core Value:** A recruiter opens the URL and sees live collaboration (colored cursors, simultaneous card editing, drag-and-drop sync) within 5 seconds, without signing up.

### Constraints

- **Timeline**: Solo developer, 6-8 weeks (~80-100 hours). The dual WebSocket integration and demo bot choreography each have sharp edges that will eat debugging time.
- **Tech stack**: NestJS + React + PostgreSQL + Redis + Prisma (decided). See `design-doc.md` for the full stack table.
- **Deployment**: Oracle Cloud VM (API + PostgreSQL + Redis, `docker-compose.prod.yml`) + Vercel (frontend). The backend has been stopped since 2026-08-03: do not start it unless Camilo asks. `.github/workflows/deploy.yml` starts it over SSH on a push to `main` that touches `apps/api/**`, `packages/shared/**`, `Dockerfile`, `docker-compose.prod.yml` or `pnpm-lock.yaml`; the remote only has `master`, so do not create `main` or retarget the workflow unless he asks. A push to `master` deploys the web app to Production through Vercel. Docker Compose for local dev.
- **Code quality**: Recruiters will open random source files. Clean, well-typed code with consistent patterns is a hard constraint.
- **Design**: Dark-only theme per `DESIGN.md`. No light mode toggle.

## Stack

pnpm 10 workspaces + Turborepo 2 (`apps/api`, `apps/web`, `packages/shared`). Versions are the majors declared in the `package.json` files.

- API: NestJS 11, `@nestjs/jwt` 11 + Passport (`passport-jwt`), class-validator
- Database: PostgreSQL 16, Prisma 7 (`@prisma/adapter-pg`); Redis 7 via ioredis 5
- Board sync: Socket.io 4 (`@nestjs/platform-socket.io`, `socket.io-client`)
- Card editing sync: Yjs 13 + y-websocket 3 (client provider), served by a custom `ws` handler in the API
- Web: React 19, Vite 8, TypeScript 5.7+, react-router 7
- Editor: TipTap 3 (`@tiptap/react`, `starter-kit`, `extension-collaboration`, `@tiptap/y-tiptap`)
- Drag and drop: `@dnd-kit/react` 0.3 + `@dnd-kit/helpers`
- State: Zustand 5 (UI), TanStack Query 5 (server), Yjs (card descriptions)
- Styling and motion: Tailwind CSS 4, `motion` 12
- Tests: Jest 30 (API), Vitest 4 (declared in shared, no script)

## Commands

Package manager is pnpm (`pnpm-lock.yaml`). Run from the repo root unless noted.

- Install: `pnpm install`
- Local services (PostgreSQL + Redis): `docker compose up -d`
- Env: `cp .env.example apps/api/.env`
- Dev: `pnpm dev` (web on :5173)
- Build: `pnpm build` (web runs `tsc -b && vite build`; API runs `nest build`)
- Lint: `pnpm lint`
- Test: `pnpm test` (only the API defines it: Jest, unit + e2e specs, one worker because e2e suites share a database)
- Typecheck: no dedicated script; `tsc -b` runs inside the web build
- Database (from `apps/api`): `npx prisma db push`, `npx prisma db seed`, `npx prisma migrate deploy`, `npx prisma generate`

## Critical Version Gotchas

1. **Prisma 7**: generator provider is `prisma-client` (not `prisma-client-js`) and an explicit `output` is required (`apps/api/src/generated/prisma`, git-ignored). Connection URL lives in `prisma.config.ts`, and the client uses a driver adapter.
2. **motion**: renamed from `framer-motion`. Import from `motion/react`, never `framer-motion`.
3. **@dnd-kit**: new React API (0.x, can still change). Never import the legacy `useSortable` from `@dnd-kit/sortable` or `DndContext` from `@dnd-kit/core`; use `DragDropProvider` and `useSortable` from `@dnd-kit/react/sortable`.
4. **Zustand 5**: `persist` no longer stores the initial state automatically; call `setState` explicitly after creating the store.
5. **Tailwind CSS 4**: no `tailwind.config.js`. Configure in CSS (`@import "tailwindcss"`, `@theme`).
6. **y-websocket 3**: major jump from v2. It is used only as the client `WebsocketProvider`; the Yjs server is custom code in `apps/api`.

Full rationale and alternatives: `docs/stack-research.md`.

## Skill routing

Visual decisions live in `DESIGN.md` (dark-only, tokens, typography, motion); read it before any UI change.

# CLAUDE.md

Guidance for Claude Code (claude.ai/code) at the **repo root**.

## Layout

pnpm workspace (`apps/*`) with two packages:

- `apps/frontend/` — React 19 PWA. See `apps/frontend/CLAUDE.md` for app-specific guidance.
- `apps/sync/` — Node + TypeScript Automerge sync server (WebSocket, SQLite by default, Postgres opt-in). See `apps/sync/CLAUDE.md`.

## When to Work in Which Directory

- Touching React UI, components, hooks, stores, PWA config → `cd apps/frontend` first, then read `apps/frontend/CLAUDE.md`.
- Touching the sync server, its storage adapters or its Dockerfile → `cd apps/sync`, then read `apps/sync/CLAUDE.md`.
- Touching `docker-compose.yml`, GitHub workflows, `docs/`, `plans/`, root README/ROADMAP → stay at the root.

## Documentation Structure

- **`GLOSSARY-MAP.md`** → `apps/frontend/GLOSSARY.md`, `apps/sync/GLOSSARY.md` — the domain glossary. What the words mean. Read before naming anything.
- **`docs/adr/`** — system-wide decisions and why they were made. `apps/frontend/docs/adr/` holds frontend-only ones.
- **`CLAUDE.md`** (here, and one per app) — how to work here: commands, tooling, conventions.
- **`docs/agents/`** — configuration the engineering skills read. Not project documentation.
- **`apps/frontend/docs/design/reconciled-2026-09-17/`** — the design: radius, spacing, colour, type
  and every screen. Start at its `DESIGN-SYSTEM.md`. Read before writing UI.
  `handoff-2026-09-07/` beside it is the frozen original handoff, superseded and not built from.
- **`plans/archived/`** — history, not current state. See `plans/README.md`.

**Write documentation as a snapshot of the current state.** No migration notes, no "previously X,
now Y", no deprecation banners, no version history — git holds that. When something changes,
rewrite the affected docs so they read as if the new state had always been true, and delete what
no longer applies rather than marking it superseded. `docs/adr/` is the one exception: an ADR
records why a decision was made, so it keeps its context. This applies to every `CLAUDE.md`,
`GLOSSARY.md` and doc under `docs/`.

For anything touching the Automerge store or sync, read the `automerge` skill first.

## Tooling

- Use `pnpm` (never `npm` or `yarn`).
- Prefer running package commands from inside the app directory: `cd apps/frontend && pnpm dev`.
- The root `package.json` has workspace-wide passthroughs that fan out to every app: `pnpm dev` (parallel), `pnpm build`, `pnpm lint`, `pnpm test`. Use these when you want both apps at once; use the app directory when you want one.

## Docker

- Each app builds from its own directory via its own `Dockerfile`.
- `docker-compose.yml` at the root orchestrates two services: `app` (frontend, port 8080) and `sync` (sync server, port 4000, `sync-data` volume).
- `VITE_SYNC_SERVER_URL` is baked into the frontend **at build time** (Vite), set from a root `.env`. Absent → the app runs local-only on IndexedDB.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`MrModest/reisenotiz`), managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles, each label string equal to its name (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Multi-context: a root `GLOSSARY-MAP.md` pointing at per-app `GLOSSARY.md` files, with root and per-app `docs/adr/`. See `docs/agents/domain.md`.

# Social-Pulse · LOF (Postiz fork)

> **Social-Pulse** is LOF's self-hosted **social-media scheduling & analytics**
> product. It is a **fork of [Postiz](https://github.com/gitroomhq/postiz-app)**
> (`gitroomhq/postiz-app`), maintained for **Lab of Future (LOF)**.

This document is the **LOF-specific** companion to the upstream Postiz docs. The
original project's `README.md`, `LICENSE`, `CCLA.md`, `ICLA.md`, and `SECURITY.md`
are preserved as-is — see them for product features and the full license.

> ⚖️ **License — AGPL-3.0.** Postiz is licensed under the GNU Affero GPL v3 (see
> [`LICENSE`](LICENSE)). This fork inherits AGPL-3.0: the original copyright and
> license are kept intact, and any LOF modifications and the corresponding source
> remain available under the same terms. Upstream attribution: Gitroom / Postiz.

---

## Where it sits in the LOF fleet

```mermaid
flowchart TD
  CEO["CEO / leadership"] --> AD["admin-dash<br/>(company hub — sees every product)"]
  AD -. "iframe + health dot" .-> SP
  SP["<b>Social-Pulse</b> (this repo · Postiz fork)<br/>NestJS API · Vite frontend · Temporal"]
  SP --> PG[("PostgreSQL<br/>(postiz-db)")]
  SP --> REDIS[("Redis")]
```

- **Standalone model** — Social-Pulse runs its **own** Postgres + Redis and has
  its **own** authentication. It is **not** a `lof-platform` member (it does not
  share the platform identity DB), unlike Time-Wise / Sync-flow / Student-Feedback.
- The CEO hub (`admin-dash`) surfaces it as the **SOCIAL PULSE** tile by URL —
  no code coupling.

## Architecture (upstream Postiz)

A pnpm monorepo:

| Path | What |
|---|---|
| `apps/backend` | NestJS API |
| `apps/frontend` | Vite + React UI |
| `apps/orchestrator` | Temporal workflows (background jobs) |
| `apps/commands` | CLI / maintenance commands |
| `apps/extension` | browser extension |
| `apps/sdk` | client SDK |
| `libraries/*` | shared services (NestJS / React) |

Stack: NestJS · Next/Vite (React) · Prisma (PostgreSQL) · Temporal · Redis ·
Resend (email). Full details: upstream [`README.md`](README.md) and
[`CLAUDE.md`](CLAUDE.md).

## Running it (self-hosted)

It is already run via Docker in the LOF environment (`postiz`, `postiz-postgres`,
`postiz-redis`).

```bash
cp .env.example .env        # fill DATABASE_URL, REDIS_URL, JWT_SECRET, FRONTEND_URL …
docker compose -f docker-compose.yaml up -d
```

- Configuration reference: <https://docs.postiz.com/configuration/reference>
- `.env` is gitignored — never commit real secrets. `.env.example` lists every key
  (social-platform OAuth, Cloudflare R2, Stripe, etc.); all are placeholders.

## Hub / module contract (for `admin-dash`)

| Requirement | Status |
|---|---|
| Reachable URL (tile target) | ✅ runs in Docker; give the hub its URL |
| Health endpoint | Postiz exposes its own; wire one into `projects.json` |
| Framing allowed (no `X-Frame-Options`) | ⏳ verify Postiz's frontend headers before embedding |
| Embed mode (hide own chrome when framed) | ⏳ not implemented upstream |
| SSO via LOF platform token | ⏳ Postiz has its own auth (OAuth/local) — out of scope for now |

When live behind a URL, that URL goes into `admin-dash`'s `projects.json`
(derived from the fleet manifest) — no hub code changes.

## Fork notes

- **Submodule not vendored:** upstream references a `public-api` submodule
  (`libraries/plugins/src/list/public-api` → `gitroomhq/public-api`). It was not
  checked out in the source snapshot, so it is **not** included here. To restore:
  `git submodule add git@github.com:gitroomhq/public-api.git libraries/plugins/src/list/public-api`.
- **CI:** upstream `.github/workflows` are included. If you don't want them running
  under `laboffuture`, disable Actions in the repo settings.
- **Updating from upstream:** add Postiz as a remote and merge/rebase
  (`git remote add upstream https://github.com/gitroomhq/postiz-app.git`).

---

LOF additions © Lab of Future. Upstream Postiz © Gitroom, under AGPL-3.0.

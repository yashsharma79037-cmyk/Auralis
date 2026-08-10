# AURALIS

A premium, self-hosted music streaming platform. Original brand, original code — liquid-glass UI, real quality tiers (Data Saver → Hi-Res), synchronized lyrics, collaborative playlists, FlowMix transitions, and a recommendation engine built on your own listening data.

> The product name is configurable: set `NEXT_PUBLIC_APP_NAME` / `APP_NAME` in your environment. `packages/config/src/brand.ts` is the single source of truth.

## Status — built in phases, honestly

This repository is being built phase by phase. Every phase ships working, reviewable code; nothing is a dead button. The table below maps the master spec to phases.

| Phase | Scope | Spec sections | Status |
|---|---|---|---|
| 1 | Foundation: monorepo, full DB schema, env, Docker dev stack, docs, brand/quality config | 3, 5, 14 (model), all data models | ✅ this drop |
| 2 | API core: auth (JWT + refresh rotation), catalog, library/favorites, playlists + collab WebSockets, Postgres trigram search | 5, 10, 27, 29–32 | ⏳ |
| 3 | Media: FFmpeg ingest worker (probe → variants → loudness/BPM analysis), signed-URL streaming with range requests + entitlements | 15–16, 18 (server side), 21 (analysis) | ⏳ |
| 4 | Web shell: Next.js app, liquid-glass design system (GlassPanel/Card/Modal/Sidebar/Player/Menu/Popover), navigation, Home/Search/Library/Album/Artist pages | 2, 4, 6–8, 33–36 | ⏳ |
| 5 | Player engine: global Zustand + Web Audio graph, queue, gapless preload, crossfade, normalization, EQ, shortcuts, Media Session, mini + full Now Playing, synced lyrics | 12–13, 17–19, 21–23, 27 | ⏳ |
| 6 | Intelligence: recommendation v1 (affinity + exploration), charts, radio, autoplay, onboarding | 9, 28, 37–39 | ⏳ |
| 7 | Frontier: PWA offline downloads, FlowMix, Auralis Sing (stems for self-hosted tracks), lyric translation/romanization adapters, AI search adapter, MusicKit integration, CI, tests | 11, 20, 24–26, 26, 38 (live), 45+ | ⏳ |

## Monorepo layout

```
auralis/
├── apps/
│   ├── web/        Next.js 15 PWA (Phase 4+)
│   ├── api/        NestJS REST + WebSocket gateway (Phase 2+)
│   └── worker/     BullMQ + FFmpeg media pipeline (Phase 3+)
├── packages/
│   ├── database/   Prisma schema + client  ← complete
│   ├── config/     brand, quality tiers, feature flags  ← complete
│   ├── types/      shared zod schemas/DTOs (grows with API)
│   ├── ui/         glass design system (Phase 4)
│   ├── audio/      playback engine (Phase 5)
│   └── eslint-config/
├── infrastructure/docker/
├── docs/
└── docker-compose.yml   Postgres 16 + Redis 7 + MinIO
```

## Quickstart (dev)

Requirements: Node 20+, pnpm 9+, Docker.

```bash
cp .env.example .env          # fill in secrets
docker compose up -d          # postgres, redis, minio
pnpm install
pnpm --filter @auralis/database prisma:generate
pnpm --filter @auralis/database prisma:migrate   # creates schema + pg_trgm
```

MinIO console: http://localhost:9001 (create buckets `auralis-masters` (private) and `auralis-audio` (private, served via signed URLs)).

## Non‑negotiable principles

- **Truthful quality badges.** A variant can never claim more fidelity than its master. An MP3 source will never produce a "Lossless" badge — enforced in the worker and encoded in `AudioSource.isLossless`.
- **Legal media only.** No scraping, no DRM circumvention, no proxying third-party streams, no unlicensed lyrics. Apple Music integrates only through official MusicKit (see `docs/musickit.md`); Apple audio plays through Apple's player, never through our storage.
- **No fake UI.** Every control that ships is wired end-to-end.
- **Vendor-neutral.** Storage, translation, AI search, and live radio sit behind adapter interfaces; deployment targets are env-driven (see `docs/deployment.md`).

## Documentation

- `docs/architecture.md` — services, data flow, streaming + ingest design
- `docs/database.md` — model guide for the schema
- `docs/api.md` — planned endpoint surface (implemented per phase)
- `docs/deployment.md` — Vercel + Railway/Fly + Neon + Upstash + R2 mapping
- `docs/musickit.md` — optional Apple Music account integration

## License

MIT — see `LICENSE`.

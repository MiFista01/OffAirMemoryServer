# Off-Air Memory — Server

NestJS API for **Off-Air Memory**: archive of childhood TV channels (Cartoon Network, Nickelodeon, Jetix, Adult Swim). Scans a media folder, stores channels / cartoons / episodes, builds a daily on-air schedule, encodes the current slot to HLS with ffmpeg, and serves the Angular TV frontend.

Frontend repo: [OffAirMemoryWWW](https://github.com/MiFista01/OffAirMemoryWWW).

## Quick start

Needs **Bun**, **MariaDB**, **ffmpeg** and **ffprobe** on `PATH`.

```powershell
bun install
# copy .env.example → .env and fill DB_*, MEDIA_ROOT, STREAM_ROOT, JWT_KEY
bun run start:dev
```

- API: `http://localhost:3000/api`
- Swagger (develop only): `http://localhost:3000/docs`
- HLS: `http://localhost:3000/stream/...` when `NGINX_ON=false`
- Media files: `http://localhost:3000/media/...` (from `MEDIA_ROOT`)
- App static: `http://localhost:3000/static/...`

Create the empty database first (`DB_NAME`, default `off_air_memory`). TypeORM syncs tables; it does not create the database.

## Environment

See [`.env.example`](./.env.example) and [`.env.production.example`](./.env.production.example). Required at boot: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_NAME`, `FRONT_URL`, `API_NAME`, `JWT_KEY`, `PROJECT_STATUS`, `MEDIA_ROOT`, `STREAM_ROOT`. Deploy/production also require `SESSION_SECRET`.

| Variable | Purpose |
|----------|---------|
| `DB_*` | MariaDB connection |
| `MEDIA_ROOT` | Root of the cartoon library (e.g. `X:/`) |
| `STREAM_ROOT` | Directory where ffmpeg writes HLS (e.g. `./stream-out`) |
| `SCAN_ON_BOOT` | Run media scan on process start (`false` in watch mode) |
| `NGINX_ON` | `false`: Nest serves `/stream`. `true`: nginx serves HLS from disk |
| `JWT_KEY` / `TOKEN_TIME` | Auth cookies |
| `SESSION_SECRET` | Express session (required in deploy/production) |
| `FRONT_URL` | Angular origin for CORS (comma-separated list allowed) |
| `PROJECT_STATUS` | `develop` \| `deploy` \| `production` (`deploy`/`production` = hardened) |
| `AIR_TZ` | Station timezone (default `Europe/Tallinn`) |
| `AIR_WINDOW_START` / `AIR_TIME_HOURS` | On-air window (defaults `08:00`, 15 hours) |
| `FFMPEG_*` | Encoder path, hardware (`none` / `vaapi` / `qsv`), video/audio args |
| `STREAM_IDLE_TTL_SEC` | Stop encode when nobody heartbeats |

## Media layout on disk

```
MEDIA_ROOT/
  cartoon-network/
    adventure-time/
      s1/1.mp4
      specials/SomeMovie.mp4
  nickelodeon/
  jetix/
  adult-swim/
```

Episode files: `1.mp4` / `.mkv` / `.webm` / `.avi` under `sN/` or `specials/`.

- Scan: `POST /api/media/scan` · status: `GET /api/media/status`
- Re-probe durations: `POST /api/media/durations/reprobe`

## Playback

The TV client does not play source files directly. For a channel slug it calls:

- `GET /api/stream/:slug/start` — start or reuse HLS
- `GET /api/stream/:slug/status` — poll until playable (`?ensure=1` starts encode if on air)
- `GET /api/stream/:slug/heartbeat` — keep ffmpeg alive while watching
- `DELETE /api/stream/:slug/stop`

Schedule / guide:

- `GET /api/schedule-day/guide/today` — EPG for the air day
- `GET /api/schedule-day/channel/slug/:slug` — today's playlist for one channel
- `POST` or `GET /api/schedule-day/create-day-schedule` — build today's playlists

Air day and “now” always use `AIR_TZ`, not the viewer's browser timezone.

## Main modules

| Path | Role |
|------|------|
| `auth/` | Login / logout / cookie JWT |
| `resources/user/` | User, profile, credentials |
| `resources/channels/` | Channel, cartoon, episode + media scan |
| `resources/schedule-day/` | Daily playlist (`ScheduleDay` / `ScheduleItem`) |
| `resources/broadcast/` | Holiday tags and calendar windows |
| `resources/stream/` | ffmpeg HLS, dual-slot, Socket.IO status |
| `resources/air-history/` | What already aired |
| `db/` | TypeORM MariaDB + SQLite (JWT blacklist) |
| `jwt/` | Tokens + blacklist |

## Scripts

```powershell
bun run start:dev      # SWC watch
bun run build          # SWC build → dist/
bun run start:prod     # node dist/main.js
bun run docs:typedoc
bun run docs:compodoc
```

Swagger UI: `/docs` while the server is running in develop.

## Documentation tools

### Swagger
With server running in develop: [http://localhost:3000/docs](http://localhost:3000/docs)

### TypeDoc
```powershell
bun run docs:typedoc
start docs/typedoc/index.html
```

### Compodoc
```powershell
bun run docs:compodoc
```

## Deployment

Local / PM2:

1. Set `.env` / `.env.production` (`MEDIA_ROOT` and `STREAM_ROOT` must be visible to the process; ffmpeg on `PATH`).
2. `bun install && bun run build`
3. PM2: `pm2 start ecosystem.config.js` (`off-air-memory-server`)

Docker on the NAS (images, volumes, MariaDB network): see `DOCKER.md` in the parent workspace and [`deploy/README.md`](./deploy/README.md). Live nginx for the www container is `www/nginx.conf`; [`deploy/nginx.conf`](./deploy/nginx.conf) is the matching draft.

When `NGINX_ON=true`, nginx proxies `/api`, `/media`, `/static`, `/socket.io/` to Nest and serves `/stream` from the shared HLS volume.

## Tech stack

- NestJS, TypeScript, TypeORM
- MariaDB (channels / schedule / users) · SQLite (token blacklist)
- ffmpeg / ffprobe (scan durations + HLS)
- Winston, Throttler, Helmet, Swagger, Socket.IO
- Package manager: Bun (also works with npm/pnpm)

## Architecture notes

- **`DefaultCRUDService`** — shared CRUD / search / pagination
- **Global `AuthGuard`** — cookie JWT; `@Public()` for open routes (scan, schedule, stream, guide)
- **Schedule** — one playlist per channel per air day; encode follows `durationSec` from the window start
- **HLS** — dual-slot folders (`/{channel}/a|b/`); idle TTL stops ffmpeg when heartbeats stop
- **Broadcast tags** — holiday boost/exclude rules (franchise chronology lives on `ChannelCartoon.franchiseKey` / `eraOrder`)

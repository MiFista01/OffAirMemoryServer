# Deploy Off-Air Memory

Live nginx for the www container: [`../../www/nginx.conf`](../../www/nginx.conf).  
This folder keeps a matching draft: [`nginx.conf`](./nginx.conf).

Images are built from the parent workspace (`server/` + `www/`). Full NAS notes: `DOCKER.md` next to those folders.

Quick start:

1. `docker compose -f docker-compose.build.yml build`
2. `docker save offair-server:latest offair-www:latest -o offair-images.tar` → NAS → `docker load`
3. Set real `DB_*` / `JWT_KEY` / `SESSION_SECRET` / `FRONT_URL` in `docker-compose.yml`
4. `docker compose up -d`

HLS: Nest writes to `STREAM_ROOT` (`/data/stream`); nginx in the www container reads the same volume. `NGINX_ON=true`.

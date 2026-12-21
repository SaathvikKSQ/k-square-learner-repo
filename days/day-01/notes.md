# Day 1 notes: making the ClaimDesk image production-ready

## Before state (the starter image)

The starter Dockerfile was a single `FROM python:3.12` stage with `COPY . .` and
`pip install -r requirements.txt` on top of the full base image.

Measured on the machine (Docker Desktop, Windows):

| Check | Starter image (`claimdesk:before` / `claimdesk:latest`) |
|---|---|
| Size | **1.75 GB** |
| Runs as | `root` (`docker run --rm claimdesk:latest whoami` → `root`) |
| HEALTHCHECK | none (`docker inspect` → `Healthcheck: none`) |
| Files shipped | everything in the build context (`COPY . .`: app, tests, k8s, etc.) |
| Base image | `python:3.12` — full Debian with compiler toolchain, docs, pip cache left behind |
| Build strategy | single stage |

Why this is not production-ready:

- **Size:** 1.75 GB means slow pushes/pulls to the registry and slow pod starts in
  Kubernetes. Most of it is stuff the app never runs: build tools, docs, pip cache,
  tests and k8s manifests copied by `COPY . .`.
- **Root user:** if the app is exploited (e.g. a bad dependency), the attacker is
  root inside the container. Production should always run as a normal user.
- **No HEALTHCHECK:** Docker (and later Kubernetes) cannot tell whether uvicorn is
  actually serving; a hung process would look "Up".
- **`COPY . .`:** whatever happens to be in the folder (tests, `.git`, caches) ends
  up in the image, bloating it and risking leaking files.

## Changes made

1. **Multi-stage build** (`claims-app/Dockerfile`):
   - Stage 1 (`python:3.12-slim AS build`): copy only `requirements.txt` and install
     into a separate folder: `RUN pip install --no-cache-dir --prefix=/install -r requirements.txt`.
   - Stage 2 (`python:3.12-slim`): `COPY --from=build /install /usr/local` brings over
     only the installed packages. Build tools and pip cache stay behind in stage 1 and
     are never shipped.
2. **Small base image:** `python:3.12-slim` in both stages instead of the full `python:3.12`.
3. **Only the files the app needs are copied:** `COPY app ./app` and
   `COPY scripts ./scripts` instead of `COPY . .`.
4. **`.dockerignore`** (new file next to the Dockerfile) so junk never even reaches
   the build context: `.git`, `tests/`, `k8s/`, `__pycache__/`, `*.pyc`.
5. **Non-root user:** `RUN useradd --create-home appuser` then `USER appuser`.
6. **HEALTHCHECK** hitting `/health` (the slim image has no curl, so it uses Python):

   ```dockerfile
   HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)" || exit 1
   ```

7. Kept the last line (`CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]`) as it was.

## After state (the fixed image, `claimdesk:day1`)

| Check | Fixed image (`claimdesk:day1`) |
|---|---|
| Size | **252 MB** (was 1.75 GB → **~86% smaller**, about 7x) |
| Runs as | `appuser` (`docker run --rm claimdesk:day1 whoami` → `appuser`) |
| HEALTHCHECK | present (`docker inspect` → CMD-SHELL python urllib check on `/health`) |
| Files shipped | only `/app/app` and `/app/scripts` (verified with `ls /app` in the image) |
| Base image | `python:3.12-slim` |
| Build strategy | two stages (build + run) |

## Proof it still works

Rebuilt the image and replaced the running container (same command as before, only
the image tag changed):

```
docker stop claimdesk-app && docker rm claimdesk-app
docker run -d --name claimdesk-app --network claimdesk-net -p 8000:8000 \
  -e DATABASE_URL=postgresql://claims:claims@claimdesk-postgres:5432/claims \
  -e APP_ENV=dev claimdesk:day1
```

- `docker ps` shows `claimdesk-app  claimdesk:day1  Up (health: starting)` — Docker is now
  actually running the HEALTHCHECK.
- `GET /health` → `{"status":"ok"}`
- `GET /ready` → `{"status":"ready"}` (database reachable)
- `GET /claims` → still returns the claim created earlier (id 1, Priya Nair) — data and
  behaviour unchanged; only the image got smaller and safer.
- `docker exec claimdesk-app whoami` → `appuser` (the running container is non-root too).

## Why the image shrank so much

| Cause | Saved roughly |
|---|---|
| `python:3.12` → `python:3.12-slim` base (no gcc/make toolchain, no docs) | ~1 GB |
| pip cache + pip temp files (`--no-cache-dir`) | tens of MB |
| `COPY . .` → only `app/` and `scripts/` (+ `.dockerignore`) | small but keeps junk out forever |
| Single stage → multi-stage (build stage discarded) | whatever stage 1 needed that stage 2 doesn't |

## What I learned

- Multi-stage builds are about *copying the result*, not the tools: build in one image,
  copy `/install` into a clean one.
- The base image choice matters more than anything else: slim cut ~1 GB on its own.
- `.dockerignore` protects the build context — without it, `COPY . .` happily ships tests,
  git history and caches.
- Non-root + HEALTHCHECK cost three lines but change what production can safely assume.
- Ordering matters for cache: copying `requirements.txt` and installing before copying
  the code means dependency layers are reused when only code changes.


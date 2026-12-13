# Running StudyAthon with Docker

This project has two runtime pieces:

- `agent` — FastAPI + Google ADK backend (`StudyAthon/agent`, port `8000`)
- `web` — static Expo web export served by nginx (`StudyAthon`, port `8080`)

The Expo mobile app (iOS/Android) is **not** run in Docker; use Expo locally for that.

## Prerequisites

- Docker + Docker Compose
- A Gemini API key (Google AI Studio)

## 1. Configure the app

Create the single env file (it is gitignored) and set your key:

```bash
cp StudyAthon/.env.example StudyAthon/.env
# edit StudyAthon/.env and set GOOGLE_API_KEY=...
```

The same file configures the Expo app. The `agent` service reads it through
`env_file`. Compose does not use it for `${...}` substitution by default, so pass
`--env-file StudyAthon/.env` when you want the web build URL to come from it.

## 2. Build and run

From the repository root:

```bash
docker compose up --build
```

Or, to source `EXPO_PUBLIC_AGENT_API_URL` from the single env file:

```bash
docker compose --env-file StudyAthon/.env up --build
```

`docker compose up -d` works on its own: the `agent` service reads
`StudyAthon/.env` through `env_file`. Use `--build` on the first run and after
source changes, because `up` only builds images that do not already exist. If you
change `EXPO_PUBLIC_AGENT_API_URL`, rebuild with
`docker compose --env-file StudyAthon/.env up --build -d` so the new URL is baked
into the web bundle.

Services:

- Backend health: http://localhost:8000/health
- Web app: http://localhost:8080

## Notes / gotchas

- **`EXPO_PUBLIC_AGENT_API_URL` is baked in at web build time.** The web image defaults
  to `EXPO_PUBLIC_AGENT_API_URL=http://localhost:8000` (see `docker-compose.yml`), which
  works when you open the web app from the same machine. To build the local Docker
  stack with the value from `StudyAthon/.env`, use
  `docker compose --env-file StudyAthon/.env up --build`. If you deploy the web app for
  other users, rebuild the `web` image with a backend URL reachable from their browsers,
  e.g.:

  ```bash
  docker compose build --build-arg EXPO_PUBLIC_AGENT_API_URL=https://your-api.example.com web
  ```

- **Never put `GOOGLE_API_KEY` in an `EXPO_PUBLIC_*` variable.** The key lives in the
  shared `StudyAthon/.env`, but only the backend (`agent`) container receives it via
  `env_file`. Expo inlines only `EXPO_PUBLIC_*` values, and `.env` is excluded from the
  web build context.

- **CORS:** the backend currently allows all origins for local/dev use (`agent/server.py`).
  Restrict `allow_origins` before exposing it publicly.

- **Study sessions are in-memory.** Restarting the `agent` container clears active study
  sessions (this is an existing app limitation).

- **Gemini free-tier quota:** ingestion is expensive (~4 model requests per run). A
  `502` / "out of model quota" from the backend usually means quota, not a container issue.

## Useful commands

```bash
# Run in background
docker compose up --build -d

# View logs
docker compose logs -f agent
docker compose logs -f web

# Stop
docker compose down
```

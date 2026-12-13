# Running StudyAthon with Docker

This project has two runtime pieces:

- `agent` — FastAPI + Google ADK backend (`StudyAthon/agent`, port `8000`)
- `web` — static Expo web export served by nginx (`StudyAthon`, port `8080`)

The Expo mobile app (iOS/Android) is **not** run in Docker; use Expo locally for that.

## Prerequisites

- Docker + Docker Compose
- A Gemini API key (Google AI Studio)

## 1. Configure the backend

Create the backend env file (it is gitignored) and set your key:

```bash
cp StudyAthon/agent/.env.example StudyAthon/agent/.env
# edit StudyAthon/agent/.env and set GOOGLE_API_KEY=...
```

Alternatively, export `GOOGLE_API_KEY` in your shell before running Compose.

## 2. Build and run

From the repository root:

```bash
docker compose up --build
```

Services:

- Backend health: http://localhost:8000/health
- Web app: http://localhost:8080

## Notes / gotchas

- **`EXPO_PUBLIC_AGENT_API_URL` is baked in at web build time.** The web image is built
  with `EXPO_PUBLIC_AGENT_API_URL=http://localhost:8000` (see `docker-compose.yml`).
  This works when you open the web app from the same machine. If you deploy the web
  app for other users, rebuild the `web` image with a backend URL reachable from their
  browsers, e.g.:

  ```bash
  docker compose build --build-arg EXPO_PUBLIC_AGENT_API_URL=https://your-api.example.com web
  ```

- **Never put `GOOGLE_API_KEY` in an `EXPO_PUBLIC_*` variable.** The key stays in the
  backend (`agent`) container only.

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

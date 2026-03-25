# Hermes + Honcho Connection (Local Setup)

## What it is
Hermes can use Honcho (cross-session user memory) via the Honcho integration toolset.
When Hermes runs with the `honcho` toolset enabled, it connects to the Honcho API (HTTP) and then uses Honcho tools like:
- `honcho_profile`
- `honcho_search`
- `honcho_context`
- `honcho_conclude`

If the Honcho API is unreachable you will see errors like `Honcho init failed: Connection refused`.

## Where configuration comes from

### 1) Hermes config (whether Honcho is enabled + what base URL it wants)
- File: `~/.hermes/config.yaml`
- Keys (example):
  - `honcho.enabled: true`
  - `honcho.base_url: http://localhost:<PORT>`

### 2) Honcho SDK config (what base URL the SDK actually uses)
Hermes/Honcho calls go through the Honcho Python SDK. The SDK resolves its base URL using:
1. `$HERMES_HOME/honcho.json` (instance-local, optional)
2. `~/.honcho/config.json` (global)
3. Environment variables (fallback)

- File: `~/.honcho/config.json`
- Keys (example):
  - `baseUrl: http://localhost:<PORT>`

Important: if `~/.honcho/config.json` already has a `baseUrl`, it will usually override `~/.hermes/config.yaml`.

### 3) Local Honcho server settings (what model Honcho uses + background behavior)
This is inside your local Honcho application checkout:
- Directory: `~/honcho-server/`
- File: `./.env`

Key examples:
- Model selection:
  - `SUMMARY_MODEL`
  - `DERIVER_MODEL`
  - `REPRESENTATION_MODEL`
  - `DIALECTIC_LEVELS__<level>__MODEL`
- Background “dreaming” (often the cause of always-on LLM usage):
  - `DREAM_ENABLED` (set to `false` to reduce constant calls)

## What must be running (“full Honcho application”)
For a working local Honcho integration you typically need these services:
1. `database` (Postgres + pgvector)
2. `redis`
3. `api` (Honcho HTTP API)
4. `deriver` (background worker that generates representations/summaries)

In your local setup this is managed by:
- `~/honcho-server/docker-compose.yml`

## Recommended commands (local Docker)

### Bring everything up (API + background worker)
```bash
cd ~/honcho-server
docker compose up -d database redis api deriver
```

### Verify Honcho is reachable
Try:
```bash
curl -v --connect-timeout 2 http://localhost:<PORT>/
```
Then run:
```bash
hermes honcho status
```

In the interactive CLI you can also run **`/honcho`** — same information as `hermes honcho status`, plus whether Honcho is active on the current chat agent.

### Reduce “always-on” LLM usage
If you want Honcho to call the LLM only when it has explicit work:
- Disable background dreams (recommended; controlled via `DREAM_ENABLED=false` in `~/honcho-server/.env`)
- Optionally run only the API (no deriver):
  ```bash
  docker compose up -d database redis api
  ```
  This can delay/skip background memory refresh, but avoids continuous background LLM usage.

## Port changes (avoid conflicts)
If you change the Honcho API port in `~/honcho-server/docker-compose.yml`:
- Update `~/.honcho/config.json` `baseUrl`
- Update `~/.hermes/config.yaml` `honcho.base_url`

Otherwise Hermes will still connect to the old port and you’ll get `Connection refused`.

In your current local setup (this configuration pass):
- Honcho API is exposed on `http://localhost:18000`
- Hermes/Honcho SDK base URLs were updated to match
- Background dreaming was disabled via `DREAM_ENABLED=false` to reduce always-on LLM usage

## Troubleshooting checklist
1. `connection refused`: confirm the Honcho API container is running and that Hermes base URL port matches.
2. Hermes points to one port, SDK points to another:
   - check `~/.honcho/config.json` `baseUrl`
   - check `~/.hermes/config.yaml` `honcho.base_url`
3. LLM usage “always on”:
   - ensure `DREAM_ENABLED=false` (and/or stop `deriver` if you want minimal background work)


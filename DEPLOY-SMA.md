# Nezha — Tester Env Deployment Notes

Upstream: https://github.com/nezhahq/nezha
Fork: https://github.com/sma-rl-dev/nezha
Baseline: upstream tag v2.3.12, SHA `e202c2d9caee8e930dce89d53e12536e360e8b7d`
Branch: `tester-env-baseline`

## Quick Start

Run from the submodule root (`apps/nezha`):

```bash
./tester-env deploy    # Build image from source, start container, create admin user
./tester-env seed      # Populate with deterministic seed data
./tester-env verify    # Check seeded state
./tester-env reset     # Clean slate (container + volume, not image)
```

Other commands: `seed-verify-minimal`, `stop`, `logs`, `status`, `help`.
`--run-id <id>` / `RUN_ID` scopes container and volume names only.
`IMAGE_TAG` env (set by `scripts/rl-env`) overrides the image name; manual runs use `tester-env-nezha:dev`.
`RUN_ID` is never baked into the image name.

## Build (source_build, passed)

- Editable source built via `Dockerfile.tester-env` (golang:1.26-bookworm builder):
  go mod cache layer, `script/fetch-frontends.sh` for admin
  `nezhahq/admin-frontend@v2.3.6` + user `hamster1963/nezha-dash-v2@v2.4.2` + themes,
  `swag init`, then `CGO_ENABLED=1 go build -trimpath -buildvcs=false -tags go_json ./cmd/dashboard`.
- Image `tester-env-nezha:dev` (~271MB).
- Serves at `http://localhost:18180` (browser MCP: `http://host.docker.internal:18180/`).
- Credentials `admin` / `admin` via first-run bootstrap on empty SQLite DB.
- GeoIP DB is a 5-byte stub (release fetches the real DB with `IPINFO_TOKEN`); startup verified working with stub, no crash.
- Dashboard alone shows empty/offline servers until agents connect; CRUD oracle is the state-change proof.

## Browser smoke (browser_smoke, passed — cited from handoff)

- Browser-checker logged in as `admin` / `admin` at `/dashboard/login`.
- Created Notifier `smoke-2026-09-15`, visible in `/dashboard/notification` table (ID 1).

## Reset (reset, passed)

- `./tester-env reset` stops + removes the container and removes volume `nezha-data`.
- `reset` does NOT remove the image.
- `reset` -> `deploy` -> fresh DB + login + oracle PASS again; deterministic.

## Seed + verify (data_seed, passed — cited from handoff)

Deterministic seed (`./tester-env seed`):

- 2 notifiers: `ops-webhook-primary`, `ops-webhook-backup`
- 2 groups: `ops-oncall` (both notifiers), `ops-backup` (backup only)
- 3 alert rules: `high-cpu-warning` (enabled), `memory-critical` (enabled),
  `server-offline-watch` (disabled)
- 3 services: `storefront-site` (HTTP, type 1), `gateway-ping` (ICMP, type 2),
  `api-tcp-probe` (TCP, type 3)

`./tester-env verify` asserts exact names/counts/enable flags/types plus
non-null `fail_trigger_tasks`, `recover_trigger_tasks`, `skip_servers` via API.

- Two `reset` -> `deploy` -> `seed` -> `verify` cycles PASS.
- Browser-checker confirmed all names visible at `/dashboard/notification`,
  `/dashboard/notification-group`, `/dashboard/alert-rule`
  (Enable true/true/false), `/dashboard/service` with no error pages.
- Seed fix note: payloads must include explicit `fail_trigger_tasks:[]`,
  `recover_trigger_tasks:[]`, `skip_servers:{}`, `ignore:{}` and a valid
  `notification_group_id`, otherwise the prebuilt admin bundle crashes
  reading `.join` of null.

## Reset path detail

- State lives in the named volume (`nezha-data`, or `nezha-data-<run-id>`)
  mounted at `/dashboard/data` (SQLite `data/sqlite.db`).
- Reset = `docker stop` + `docker rm` + `docker volume rm`; redeploy recreates
  a clean DB; `admin` / `admin` bootstrap recurs deterministically.

## Ports / env

- Default host port `18180` (container 8008), override with `PORT` / `--port`.
- Container: `tester-env-nezha` (or `tester-env-nezha-<run-id>`).
- `IMAGE_TAG` overrides image name; `RUN_ID` scopes container/volume only.

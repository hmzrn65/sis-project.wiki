# Orchestration

`docker-compose.yml` is forbidden by the assignment. Everything is plain Bash
under `scripts/`, with shared configuration in `scripts/lib.sh`.

## Scripts

| Script | What it does |
|---|---|
| `lib.sh` | defaults, `.env` parser, Docker helpers |
| `start.sh` | network, database, image, app container, `pg_isready`, schema |
| `stop.sh` | removes both containers, keeps the volume |
| `reset.sh` | removes containers, volume and network (`--force` skips the prompt) |
| `status.sh` | read-only health report; non-zero if something is unhealthy |
| `push.sh` | builds, smoke-tests and pushes `v1.0` and `latest` |
| `check-env.sh` | diagnoses a fresh Ubuntu VM |

All scripts start with `set -euo pipefail` and pass `shellcheck`.

## start.sh

1. Create `sis-net` if it does not exist.
2. Create or start `sis-db` on the named volume.
3. Wait until `pg_isready` accepts connections (up to 60 s).
4. Build the application image if it is missing (`SIS_FORCE_BUILD=1` rebuilds).
5. Create or start `sis-app` with the libpq environment.
6. Run `sis init` to create the schema.

Running it twice is safe:

```text
==> Network sis-net already exists
==> Database container sis-db is already running
==> PostgreSQL is ready
==> Application image hmzrn/sis-project-app:v1.0 already exists
==> Application container sis-app is already running
==> SIS is ready. Try: ./sis list
```

## Persistence

```bash
./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu
./scripts/stop.sh      # containers removed, volume kept
./scripts/start.sh
./sis get --id 1001    # still there
```

`reset.sh` is destructive and asks for confirmation; CI uses `--force`.

## CLI wrapper

`./sis` is a thin wrapper:

```bash
exec docker exec "${APP_CONTAINER_NAME}" sis "$@"
```

The CLI never reads stdin, so `-i` is intentionally omitted: `docker exec -i`
would consume the caller's remaining input when `./sis` is used in a loop or a
piped script.

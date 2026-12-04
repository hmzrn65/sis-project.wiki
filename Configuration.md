# Configuration

All settings live in `.env` (see `.env.example`). Values exported by the shell
take precedence over the file, and the file takes precedence over built-in
defaults. The file is **parsed**, not `source`d, so it cannot execute code and
does not overwrite the caller's environment.

```bash
cp .env.example .env
# edit POSTGRES_PASSWORD
```

| Variable | Default | Purpose |
|---|---|---|
| `POSTGRES_USER` | `sis` | database user |
| `POSTGRES_PASSWORD` | — | required in `.env` |
| `POSTGRES_DB` | `sis` | database name |
| `POSTGRES_IMAGE` | `postgres:16-alpine` | official image; `postgres:latest` also works |
| `NETWORK_NAME` | `sis-net` | private bridge network |
| `VOLUME_NAME` | `sis-db-data` | named volume holding `PGDATA` |
| `DB_CONTAINER_NAME` | `sis-db` | database container |
| `APP_CONTAINER_NAME` | `sis-app` | application container |
| `DOCKERHUB_USER` | `hmzrn` | account used by `push.sh` |
| `IMAGE_NAME` | `sis-project-app` | Docker Hub repository |
| `IMAGE_TAG` | `v1.0` | version tag |
| `SIS_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARN`, `ERROR` |
| `SIS_LOG_FILE` | unset | optional log file inside the container |
| `SIS_FORCE_BUILD` | `0` | set to `1` to rebuild on `start.sh` |

## Precedence example

```bash
# .env says postgres:16-alpine, but the exported value wins:
POSTGRES_IMAGE=postgres:latest ./scripts/start.sh
```

## PostgreSQL client variables

The application reads the standard libpq variables (`PGHOST`, `PGPORT`,
`PGUSER`, `PGPASSWORD`, `PGDATABASE`), which `start.sh` injects into the app
container. `PGCONNECT_TIMEOUT` is set so an unreachable database fails quickly.

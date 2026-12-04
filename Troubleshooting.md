# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Cannot connect to the Docker daemon` | Start Docker; add your user to the `docker` group and log in again: `sudo usermod -aG docker "$USER"` |
| `PostgreSQL did not become ready` | `docker logs sis-db`. A changed `POSTGRES_PASSWORD` on an existing volume is the usual cause: `./scripts/reset.sh --force` |
| `password authentication failed` | The volume was created with another password; reset it |
| `port is already allocated` | The database port is not published, so this is a leftover container: `./scripts/status.sh` |
| `permission denied: ./scripts/start.sh` | `chmod +x scripts/*.sh sis` |
| `error while loading shared libraries: libpqxx` | Use the Docker image, or install `libpqxx-dev` locally |
| `./sis` exits 134 after printing the result | libpqxx 7.10.0 static-destruction bug; see below |

## libpqxx 7.10.0 on Ubuntu 26.04

The integration binary can abort **after** all tests pass:

```text
11/11 tests passed.
free(): double free detected in tcache 2
```

This is a static-destruction bug in libpqxx 7.10.0, not in the application.
Reproduced in an `ubuntu:26.04` container with `libpqxx-dev` 7.10.0; the same
code passes with 6.4.5 (22.04) and 7.8.1 (24.04).

The CI workflow pins `ubuntu-22.04`, matching the runtime image. If you build
natively on 26.04, use the Docker image or install libpqxx 7.8.x.

## Reset everything

```bash
./scripts/reset.sh --force
docker rmi hmzrn/sis-project-app:v1.0 2>/dev/null || true
./scripts/start.sh
```

## Health check

```bash
./scripts/status.sh
```

It reports the network, volume, both containers, database connectivity and the
schema row count, and exits non-zero if something is unhealthy.

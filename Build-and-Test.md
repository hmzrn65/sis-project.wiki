# Build and test

## Native build (Ubuntu 22.04 or newer)

```bash
sudo apt-get install -y build-essential cmake pkg-config libpqxx-dev
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j"$(nproc)"
```

The project is tested with:

| Environment | libpqxx | Result |
|---|---|---|
| Ubuntu 22.04 | 6.4.5 | build + all tests pass |
| Ubuntu 24.04 | 7.8.1 | build + all tests pass |
| Ubuntu 26.04 | 7.10.0 | tests pass, but libpqxx aborts at exit (see below) |

## Unit tests

Validation only; no database is needed:

```bash
ctest --test-dir build --output-on-failure -R unit
# or
./build/sis_unit_tests
```

Current result: **19/19 checks passed**.

## Integration tests

They need a real PostgreSQL and are skipped unless `SIS_INTEGRATION=1`:

```bash
docker run -d --name sis-test-db \
  -e POSTGRES_USER=sis -e POSTGRES_PASSWORD=sis_password -e POSTGRES_DB=sis_test \
  -p 5432:5432 postgres:16-alpine

SIS_INTEGRATION=1 PGHOST=127.0.0.1 PGUSER=sis PGPASSWORD=sis_password \
PGDATABASE=sis_test ./build/sis_integration_tests
```

Current result: **11/11 tests passed**. The suite covers schema idempotency,
CRUD, filtering, partial updates, duplicate id/email and rollback after a failed
insert.

## CI

`.github/workflows/ci.yml` has four jobs:

1. **shellcheck** — every script and the `sis` wrapper.
2. **build-and-test** — CMake build, unit tests, then integration tests against
   a PostgreSQL 16 service.
3. **docker-image** — multi-stage image build and smoke test.
4. **end-to-end** — `start.sh` twice, CRUD, `stop.sh` + `start.sh` persistence,
   then `reset.sh`.

The runner is pinned to **`ubuntu-22.04`**, the same release as the runtime
image. The `ubuntu-latest` image moved to 26.04, whose libpqxx 7.10.0 has a
static-destruction double free that aborts the process after `main()` returns.
Pinning keeps CI reproducible and matches the assignment VM.

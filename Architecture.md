# Architecture

```
        host                          private bridge network: sis-net
 ┌──────────────────┐              ┌──────────────────────────────────────┐
 │  ./sis list      │  docker exec │  sis-app (custom C++ image)          │
 │  ./scripts/*.sh  │ ───────────► │  /usr/local/bin/sis                  │
 └──────────────────┘              │  env: PGHOST=sis-db, PGUSER=sis, ... │
                                   └───────────────┬──────────────────────┘
                                                   │ libpqxx / libpq
                                   ┌───────────────▼──────────────────────┐
                                   │  sis-db (postgres:16-alpine)         │
                                   │  volume: sis-db-data                 │
                                   └──────────────────────────────────────┘
```

## Containers

- **`sis-db`** — official PostgreSQL image. The port is **not** published to the
  host; only containers on `sis-net` can reach `sis-db:5432`.
- **`sis-app`** — the custom image. It runs `sleep infinity` and every CLI call
  is executed with `docker exec`. The container is long-lived, so `start.sh`
  stays idempotent and CRUD calls pay no container startup cost.

## Persistence

`sis-db-data` is a named volume mounted at `/var/lib/postgresql/data`.
`PGDATA` is set explicitly to `/var/lib/postgresql/data/pgdata`, so the same
volume also works with PostgreSQL 18+ images, which changed the default path.

`stop.sh` removes the containers but keeps the volume. `reset.sh` removes the
volume too.

## C++ layers

| Layer | Files | Responsibility |
|---|---|---|
| Model | `include/sis/student.hpp` | `Student` record |
| Errors | `include/sis/errors.hpp` | `SisError` hierarchy and exit codes |
| Validation | `validation.*` | id, name, department, email rules |
| Logging | `logger.*` | UTC timestamps, level filtering |
| Data access | `database.*` | libpqxx, transactions, schema bootstrap |
| CLI | `cli.*` | argument parsing and help |
| Application | `app.*`, `main.cpp` | dispatch and exit-code mapping |

## Schema

`db/schema.sql` is the single source of truth. CMake embeds it into the binary
at configure time, and `Database::ensure_schema()` executes it on every command.
`CREATE TABLE IF NOT EXISTS` makes this idempotent.

```sql
CREATE TABLE IF NOT EXISTS students (
    id          BIGINT       PRIMARY KEY CHECK (id > 0),
    name        VARCHAR(100) NOT NULL CHECK (length(btrim(name)) > 0),
    surname     VARCHAR(100) NOT NULL CHECK (length(btrim(surname)) > 0),
    department  VARCHAR(100) NOT NULL CHECK (length(btrim(department)) > 0),
    email       VARCHAR(254) NOT NULL UNIQUE CHECK (position('@' IN email) > 1),
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

## Transactions and errors

Every write runs inside a `pqxx::work` transaction. If an exception leaves the
scope before `commit()`, libpqxx rolls back. A duplicate id or email is caught
as `pqxx::unique_violation` and mapped to `ConflictError` (exit code 5).

| Code | Meaning |
|---|---|
| 0 | success |
| 2 | usage / validation |
| 3 | not found |
| 4 | database |
| 5 | conflict |
| 1 | unexpected |

# FAQ

**Why two containers?**
The assignment requires the official PostgreSQL image and a custom application
image. It also separates their lifecycles: the database can be upgraded without
rebuilding the CLI.

**Why not `docker-compose`?**
It is explicitly forbidden. Orchestration is plain Bash in `scripts/`, which
also makes every step visible and reviewable.

**Why does the app container run `sleep infinity`?**
It is a long-lived execution target. Every command runs with `docker exec`, so
there is no container startup cost and `start.sh` stays idempotent.

**Why is the database port not published?**
Isolation and a smaller attack surface. Only `sis-net` members can reach
`sis-db:5432`; use `docker exec -it sis-db psql ...` for inspection.

**Named volume or bind mount?**
A named volume is managed by Docker, independent of host paths and free of
permission problems. `stop.sh` keeps it; `reset.sh` deletes it.

**How is data persistence proven?**
`stop.sh` removes both containers but keeps the volume. After `start.sh`,
`./sis get --id 1001` returns the same record. CI repeats this end-to-end.

**Where are transactions used?**
Every read and write uses `pqxx::work`. The destructor rolls back if `commit()`
was not reached, so an exception cannot leave a partial row.

**How is SQL injection prevented?**
All values go through `exec_params` (`$1`, `$2`, ...). User input is never
concatenated into SQL.

**What happens on a duplicate email?**
The `UNIQUE` constraint raises `unique_violation`, which is mapped to
`ConflictError` and exit code 5. The database is the final authority, so a
check-then-insert race cannot create duplicates.

**Why is validation duplicated in C++ and SQL?**
C++ gives immediate, friendly errors; SQL constraints protect the data even if
another client writes to the table.

**How does the schema get created?**
`db/schema.sql` is embedded into the binary by CMake. `ensure_schema()` runs it
on every command and `CREATE TABLE IF NOT EXISTS` makes it idempotent.

**Why `BIGINT` for the id?**
Student numbers can exceed 2 billion, and `BIGINT` costs nothing extra.

**Why lower-case emails?**
Normalization for uniqueness. Most providers treat the local part
case-insensitively, and the `UNIQUE` constraint then behaves consistently.

**What do the exit codes mean?**
`0` success, `2` usage/validation, `3` not found, `4` database, `5` conflict,
`1` unexpected. Scripts can branch on the category.

**Where do logs go?**
`stderr`, with UTC ISO 8601 timestamps. `SIS_LOG_FILE` optionally writes to a
file; `SIS_LOG_LEVEL` filters. `stdout` is reserved for data.

**Why are error messages in English?**
Code, documentation and commit messages are English; the presentation is
Turkish. Keeping the codebase in one language avoids mixed messages.

**Unit vs integration tests?**
Unit tests cover validation and need no database. Integration tests run against
real PostgreSQL and verify SQL, constraints and rollback.

**Does CI repeat the grader's steps?**
Yes: `start.sh` twice, CRUD, persistence across `stop.sh`, and `reset.sh`, plus
shellcheck, native tests and an image build.

**Why is CI pinned to Ubuntu 22.04?**
It matches the runtime image and the assignment VM. The 26.04 runner ships
libpqxx 7.10.0, which has a static-destruction double free after `main()`.

**What was the hardest part?**
The libpqxx 6.4 vs 7.x API difference and the PostgreSQL 18 `PGDATA` change.
Both were found by testing against real environments.

**What would you improve?**
Add CI in week one, and add a connection pool plus authentication for
multi-user use.

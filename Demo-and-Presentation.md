# Demo and presentation

Full material is in the repository:

- [Slides (Turkish)](https://github.com/hmzrn65/sis-project/blob/develop/docs/presentation/SUNUM.md)
- [Demo script](https://github.com/hmzrn65/sis-project/blob/develop/docs/presentation/DEMO.md)
- [Q&A](https://github.com/hmzrn65/sis-project/blob/develop/docs/presentation/QA.md)

## Five-minute demo

```bash
cd ~/sis-project
./scripts/status.sh
./scripts/start.sh                       # second run: idempotent
./sis add --id 2001 --name Zeynep --surname Arslan --dept AI --email zeynep@school.edu
./sis list
./sis list --dept AI
./sis update --id 2001 --dept CSE --email zeynep.arslan@school.edu
./sis get --id 2001
./sis get --id 9999; echo "exit=$?"       # 3
./scripts/stop.sh
./scripts/start.sh
./sis get --id 2001                       # data survived
```

## Talking points

1. **Two containers** — official PostgreSQL + custom C++ image.
2. **Private network** — the database port is not published.
3. **Named volume** — data survives `stop.sh`; `reset.sh` removes it.
4. **No compose** — `start.sh` is idempotent and waits with `pg_isready`.
5. **Transactions** — a failed write rolls back; duplicates map to exit code 5.
6. **Validation in two layers** — C++ for fast feedback, SQL constraints as the
   final authority.
7. **Tests and CI** — 19 unit checks, 11 integration tests, four CI jobs.
8. **Release** — `v1.0` image on Docker Hub and a tagged GitHub release.

## Before the presentation

- [ ] `./scripts/status.sh` is green
- [ ] demo data is loaded
- [ ] GitHub Actions page is open and green
- [ ] Docker Hub page is open
- [ ] terminal font is large enough
- [ ] screenshots of the demo are available as a backup

# SIS — Student Information System

A Dockerized C++17 command-line application that manages student records in
PostgreSQL. Two containers, a private bridge network, a named volume and plain
Bash orchestration — no `docker-compose`.

| | |
|---|---|
| **Course** | CENG 303 — System Programming, Term Project |
| **Student** | Hamza EREN — 240304304 |
| **Repository** | <https://github.com/hmzrn65/sis-project> |
| **Image** | <https://hub.docker.com/r/hmzrn/sis-project-app> |

## Quick links

- [Architecture](Architecture)
- [Build and test](Build-and-Test)
- [Orchestration](Orchestration)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
- [Demo and presentation](Demo-and-Presentation)
- [FAQ](FAQ)
- [Week 1](Week-1) · [Week 2](Week-2) · [Week 3](Week-3)

## Quick start

```bash
git clone https://github.com/hmzrn65/sis-project.git
cd sis-project
cp .env.example .env
# set POSTGRES_PASSWORD in .env
./scripts/start.sh
./sis list
```

`start.sh` is idempotent: running it twice is safe and is part of the
acceptance test.

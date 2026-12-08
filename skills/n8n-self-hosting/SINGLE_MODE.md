# Single / regular mode

One n8n process handles everything: the editor UI, the REST API, triggers/timers, and it
**executes workflows in-process** (Code nodes go to its runner sidecar). Simplest to run and reason about. Template:
`assets/docker-compose.single.yml`.

## What you get

- `caddy` — public reverse proxy, automatic HTTPS (80/443).
- `n8n` — the single process; data in the `n8n_data` volume (`/home/node/.n8n`).
- `task-runners` — the `n8nio/runners` sidecar (same tag as n8n) that runs Code nodes,
  JavaScript and Python. See `TASK_RUNNERS.md`.
- **SQLite** by default (the DB file lives in `n8n_data`). No separate database container.
- `local_files` on the host, mounted at `/home/node/.n8n-files` — the only folder the
  Read/Write Files node may use by default.

## Is single mode the right call?

Good fit: one user or a small team, light-to-moderate execution volume, you value simple ops
and simple backups. The whole instance is one volume to back up.

Outgrow it when: executions queue up behind each other, long/heavy runs block the UI, or you
need to scale across CPU cores or machines. That's **queue mode** (`QUEUE_MODE.md`).

## SQLite vs Postgres in single mode

These are the only two supported databases — MySQL/MariaDB support ended in 2.0. Postgres
support covers the two newest majors (**17, 18**) plus **16** for compatibility, until
PostgreSQL 19.1 ships (expected February 2027):
<https://docs.n8n.io/deploy/host-n8n/configure-n8n/choose-n8ns-database>.

- **SQLite (default, template):** zero extra moving parts; back up by snapshotting the
  `n8n_data` volume. Great for most single-instance installs.
- **Postgres (optional upgrade):** more robust under write pressure, and what n8n's own 3.0
  notes point teams and production instances to. If you know you'll move to queue mode soon,
  starting on Postgres now avoids a later SQLite→Postgres migration. To use it, copy the
  `postgres` service from the queue template — `postgres:${POSTGRES_IMAGE_TAG}` (18 for new
  installs), the `PGDATA=/var/lib/postgresql/data` pin, `init-data.sh` and the healthcheck —
  and set on n8n:
  `DB_TYPE=postgresdb`, `DB_POSTGRESDB_HOST=postgres`, `DB_POSTGRESDB_DATABASE`,
  `DB_POSTGRESDB_USER`, `DB_POSTGRESDB_PASSWORD`. Everything else stays the same.

## Migrating SQLite → Postgres later

There's no in-place switch. n8n now ships a whole-database path: `export:entities` writes
every entity type (users, projects, workflows, credentials, tags, variables, data tables…) from
one database type and `import:entities` loads it into another (SQLite ↔ Postgres) — prefer it
over the per-type export, which leaves users and projects behind. The CLI runs **inside the
container as the `node` user**:

```bash
# on SQLite (stop traffic first; execution history is excluded unless you add the flag):
docker compose exec -u node n8n n8n export:entities --outputDir=/home/node/.n8n/entities
# point n8n at the new, empty Postgres (same N8N_ENCRYPTION_KEY!), start it once so the schema
# exists, then:
docker compose exec -u node n8n n8n import:entities --inputDir=/home/node/.n8n/entities --truncateTables true
```

The older per-type commands still work, e.g. for moving only workflows and credentials:

```bash
docker compose exec -u node n8n n8n export:workflow --backup --output=/home/node/.n8n/backup/
docker compose exec -u node n8n n8n export:credentials --all --output=/home/node/.n8n/creds.json
# after pointing n8n at Postgres:
docker compose exec -u node n8n n8n import:workflow --separate --input=/home/node/.n8n/backup/
docker compose exec -u node n8n n8n import:credentials --input=/home/node/.n8n/creds.json
```

Credentials export **encrypted by default** — they only re-import under the **same
`N8N_ENCRYPTION_KEY`**, so keep the key unchanged across the migration. (`--decrypted` exists
but writes plaintext secrets to disk — avoid it unless that's explicitly wanted, and shred the
file after.) Plan a short maintenance window. CLI reference:
<https://docs.n8n.io/deploy/host-n8n/configure-n8n/use-the-command-line>.

## Resource notes

A single instance runs comfortably on a small box (≈2 GB RAM for light use, including the runner
sidecar, which idles at little but spawns a runner process per active language). Heavy Code-node
or binary work wants more headroom. `N8N_DEFAULT_BINARY_DATA_MODE=filesystem` (the regular-mode
default, set explicitly in the template) keeps big files on disk under `~/.n8n/storage`.

## Verify

```bash
docker compose ps                       # caddy + n8n + task-runners Up
docker compose exec n8n wget -qO- http://localhost:5678/healthz   # n8n itself up (internal)
docker compose logs n8n | grep 'Registered runner'                 # launcher-javascript + launcher-python
docker compose logs caddy | grep -i 'certificate obtained'        # cert issued (first boot: ~1–2 min)
curl -fsS --retry 5 --retry-delay 10 https://<fqdn>/healthz       # public; retry covers ACME delay
```

A first-boot TLS failure usually means the cert hasn't issued yet, not that n8n is down. Then open
`https://<fqdn>` and create the owner account immediately (first visitor becomes the owner).

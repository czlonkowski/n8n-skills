# Upgrading: n8n 2.x → 3.x, and Postgres majors

Two upgrades that are easy to get wrong because each one is forward-only. The routine
"bump the patch version" update lives in `DAY2.md`; this file is for the jumps. The
recipes below were run end to end on production instances — a queue-mode instance
(main + 3 workers, ~4.8 GB Postgres, 2.49 → 3.5.4 and Postgres 16 → 18) and a
single-mode instance on a host without sudo (Postgres 16 → 18). Where something
was not verified, it says so.

## 0. Gate: read the live version first

```bash
cd <DATA_FOLDER>
docker compose ps --format '{{.Service}}\t{{.Image}}\t{{.Status}}'
docker compose exec n8n n8n --version
```

Read the version from the running containers, not from notes or memory: instances get
updated by other people. Then route:

- **2.x** → section 1 before anything else. Never re-apply this skill's templates to a
  2.x box; they assume 3.x (for example `N8N_WEBHOOK_URL`, runner sidecars, no
  `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS`).
- **3.x** → patch/minor updates are `DAY2.md`. For a Postgres major, see section 2.
- **1.x** → go to the latest 2.x first and follow the 2.0 breaking-changes guide
  (<https://docs.n8n.io/2-0-breaking-changes/>). Out of scope here.

## 1. n8n 2.x → 3.x

Official sources: the breaking-changes list
(<https://docs.n8n.io/changelog/v30-breaking-changes.md>) and the migration tool
(<https://docs.n8n.io/changelog/v30-migration-tool.md>).

### 1a. Run the Migration Report on 2.x, and read it critically

**Settings → Migration Report** on the 2.x instance lists workflow issues (removed nodes,
changed behaviour) and instance issues (env vars, deployment). It is **not shown on
3.x from 3.5.0**, so run it, and export the CSV, *before* you upgrade.

- **The counts overstate the impact.** The report flags every workflow that contains an
  affected node, including dead ones. Cross-check each rule against reality: is the
  workflow active, and when did it last run? In practice most removed-node hits were in
  workflows that were inactive or idle for months, and nothing needed rewriting.
- **Unpublish dead workflows that contain removed nodes** before upgrading. A published
  workflow with a removed node does not activate on 3.x startup: its trigger stops and
  it logs an error at every boot. Removed nodes include Function, Function Item, Item
  Lists, Cron, Interval, Read/Write Binary File(s), AI Agent v1, the old OpenAI node and
  the HTTP Request Tool. Live workflows that use them need their replacements first.
- **"Always Output Data" on multi-output nodes (If, Switch) changed.** It used to add an
  empty item to the first output even when another output had data, so both branches
  could fire. In 3.x it adds one only when *every* output is empty. Check every flagged node whose error branch matters, and
  smoke-test those workflows after the upgrade.
- **Chat Hub is off by default** (the `chat-hub` module; removed in 4.0). Its data stays
  in the DB. Check whether anyone still uses it before deciding to re-enable it via
  `N8N_ENABLED_MODULES`.
- **Slack:** the Slack API credential now needs a Signing Secret, or published Slack
  Trigger workflows stop activating.
- **Instance rules** (SSRF ranges, compression limits, unverified packages, storage
  rename, import-from-URL) are answered by grepping the compose/`.env` (table in 1b).
- Going to the latest 2.x patch first is sensible, but no source requires a specific
  2.x release. A direct 2.49 → 3.5.4 jump worked.

### 1b. Fix the environment before the first 3.x boot

n8n 3.x logs each deprecated variable at startup. Clear them in advance:

| Variable / default | What changed in 3.x | Action |
|---|---|---|
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | Gone; manual runs always go to workers in queue mode | Delete it (main **and** workers) |
| `N8N_RUNNERS_ENABLED` | No-op since 2.0 | Delete it |
| `WEBHOOK_URL` | Replaced by `N8N_WEBHOOK_URL` (≥ 2.30); old name is a deprecated fallback | Rename it |
| `N8N_RUNNERS_MODE` unset / `internal` | Internal mode deprecated, still the default | Move to external runners (`TASK_RUNNERS.md`) |
| `N8N_RUNNERS_TASK_TIMEOUT` | Default 300 s → **60 s** | If Code nodes run longer, set it on n8n **and** the sidecars before upgrading |
| `N8N_DEFAULT_BINARY_DATA_MODE=default` | In-memory mode removed | `filesystem` (single) or `database` (queue) |
| `N8N_DB_PING_TIMEOUT`, `N8N_WORKFLOW_TAGS_DISABLED`, `N8N_PRE_EXECUTE_ERROR_CREATES_EXECUTION`, `N8N_MIGRATE_FS_STORAGE_PATH` | Removed | Delete them (`DB_PING_TIMEOUT_MS` replaces the first) |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | Default `true` → `false` | Set `true` only if you rely on unverified community nodes |
| Compression node limits | 256 MiB decompressed, 1000 zip entries | Raise via `N8N_COMPRESSION_NODE_MAX_*` if a workflow needs it |
| SSRF protection | Larger built-in block list (when enabled) | Allowlist internal hosts via `N8N_SSRF_ALLOWED_*`, keep `default` in the block list |
| Content Security Policy | Enforced by default | Make sure the reverse proxy adds no CSP header or injected scripts of its own |
| Encryption-key rotation | On by default | Nothing to set; back up first (1c). `N8N_ENCRYPTION_KEY` stays required and identical everywhere |

**Storage directory.** `~/.n8n/binaryData` is renamed to `~/.n8n/storage` on first start.
With the whole `/home/node/.n8n` mounted as one volume (the templates) this is automatic.
If something mounts `.n8n/binaryData` separately, remount it at `.n8n/storage` (or set
`N8N_STORAGE_PATH`). If both directories exist, n8n refuses to start until you merge them.

**Runners** move with n8n: bump the `n8nio/runners` tag to exactly the same version. If a
`.env` pins the runner tag in its own variable, that is the line people forget.

### 1c. Back up — and know that rollback means restore

Make the backup set before touching anything:

1. A Postgres dump (`DAY2.md`; `pg_dump -Fc` is fine while n8n runs), checked by listing
   it: copy it into the container and run `pg_restore -l` on the file (see the stdin
   gotcha in section 2).
2. Timestamped copies of `.env` and `docker-compose.yml` (`.bak-<date>-pre-v3`).
3. A VM/provider snapshot if the host offers one.

**There is no clean downgrade after the first 3.x boot.** Migrations are forward-only, and
key rotation writes credentials in a format 2.x can't read. Rolling back means the old
image tag *plus* restoring the pre-upgrade dump.

### 1d. Run the upgrade

```bash
cd <DATA_FOLDER>
# set N8N_IMAGE_TAG (and any separate runner tag) to the 3.x version in .env, then:
docker compose pull                       # pre-pull so the downtime is only the restart
docker compose config -q
docker compose up -d --remove-orphans
docker compose logs -f n8n                # watch the migrations
```

- **Don't interrupt the migrations.** The log shows `Migrations in progress, please do NOT
  stop the process`, then `Finished migration …` lines, then `Editor is now accessible`.
  Workers wait for the main. Downtime was 2–3 minutes in practice.
- **`restart: always` / `unless-stopped` trap.** If you combine the upgrade with a host
  reboot, or stop the stack and reboot before `up -d`, Docker restarts the *old*
  containers from the old image. Remove them first (`docker compose rm -sf` for the n8n,
  worker and runner services) or run `up -d` before rebooting.
- **Moving to the 3.x queue template renames workers** (`n8n-worker` → `n8n-worker-1/2`).
  `--remove-orphans` is what stops the old replicas, which would otherwise keep pulling
  jobs without a runner sidecar.

### 1e. Verify

- `/healthz` and the editor answer on the public URL; `/healthz/readiness` locally.
- The startup **deprecation warning block** is your remaining to-do list: it should be
  empty, or contain only items you chose to keep.
- `docker compose logs n8n n8n-worker-1 | grep 'Registered runner'` shows a JavaScript and
  a Python runner for **every** n8n process.
- New executions since the restart, by status: errors at zero, and no `offer expired` /
  task-request timeouts in any container's logs.
- The number of active workflows matches the pre-upgrade count, minus the dead ones you
  unpublished.
- **Filter logs by time** (`docker compose logs --since <timestamp>`): containers that
  weren't recreated still show pre-upgrade lines. Workers print a long list of workflows
  that "could not be activated" at startup; that is noise, not an error count.
- **Before blaming the upgrade for a failing workflow, check when it started failing.** In
  practice the one failure that turned up had started the day before, on 2.x.
- **A smoke test without a Code node proves nothing about the runners.** Run one Code
  node, JavaScript and Python if you use Python, through the stack.

## 2. Postgres major upgrade (e.g. 16 → 18)

n8n supports the two newest Postgres majors (**17 and 18**) plus one for compatibility
(**16**, until PostgreSQL 19.1 ships, expected February 2027). n8n 3.5.4 says so at every
boot: `Postgres 16 is outside the supported range and receives compatibility support
only`. Docs: <https://docs.n8n.io/deploy/host-n8n/configure-n8n/choose-n8ns-database>.
Go straight to **18**, which is what n8n's own reference compose uses, rather than 17.

**Never bump the Postgres image on the existing volume.** The server refuses to start on
another major's data directory (`database files are incompatible with server`). And
**never delete the volume to "fix" that**: it is the database. The template makes the
major an explicit `.env` value (`POSTGRES_IMAGE_TAG`) for exactly this reason.

### 2a. Preflight

```bash
cd <DATA_FOLDER>
docker compose exec postgres sh -c 'cat "$PGDATA/PG_VERSION"'              # current major
docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Atc "select pg_size_pretty(pg_database_size(current_database()))"'
df -h .                                                                    # room for the dump + a second copy of the DB
```

- You need free disk for the dump **and** the new data directory, while the old volume
  stays. Bloat doesn't come along: a 4.8 GB database restored as 2.7 GB, because about
  2 GB was dead space in `execution_data`. Don't run `VACUUM FULL` first.
- **Collation warning** (`database … has a collation version mismatch`, after an OS/image
  change): fix it with n8n stopped, before the dump, using
  `REINDEX DATABASE <db>; ALTER DATABASE <db> REFRESH COLLATION VERSION;`. It took ~16 s
  on 5 GB.
- **Optional rehearsal** on a large DB: restore a fresh dump into a throwaway
  `postgres:18` container started with `--network none`, and time it. Measured: dump
  ~4 min and restore ~3.5 min for 5 GB, so the real window was 9 minutes.
- Executions parked on Wait nodes survive the move. Only *running* executions are lost,
  so stop at a quiet moment.

### 2b. Dump, switch, restore

```bash
cd <DATA_FOLDER>
# 1. stop everything that talks to the DB (n8n, workers, runners, caddy)
docker compose config --services | grep -E '^(n8n|caddy)' | xargs docker compose stop

# 2. dump roles + the database (custom format)
docker compose exec -T postgres sh -c 'pg_dumpall -U "$POSTGRES_USER" --globals-only' > pg-globals-$(date +%F).sql
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > n8n-db-$(date +%F).dump
docker compose stop postgres

# 3. point at a NEW volume and the new major (the old volume stays as rollback)
cp docker-compose.yml docker-compose.yml.bak-$(date +%F)-pre-pg18
cp .env .env.bak-$(date +%F)-pre-pg18
#    .env:                POSTGRES_IMAGE_TAG=18
#    docker-compose.yml:  volumes → db_storage → name: db_storage_pg18
#    (keep PGDATA=/var/lib/postgresql/data on the postgres service — postgres:18
#     otherwise writes to /var/lib/postgresql/18/docker, outside the mounted volume)

# 4. start the new server alone; init-data.sh recreates the non-root role
docker compose up -d postgres

# 5. restore roles, then the data — from a FILE inside the container (see gotcha)
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres' < pg-globals-$(date +%F).sql
docker compose cp n8n-db-$(date +%F).dump postgres:/tmp/n8n.dump
docker compose exec postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" -j 4 /tmp/n8n.dump'
docker compose exec postgres sh -c 'vacuumdb -U "$POSTGRES_USER" -d "$POSTGRES_DB" --analyze-in-stages'
```

- **Expected restore errors:** only `role "…" already exists` (and possibly
  `schema "public" already exists`). Anything else, stop and read it.
- **`pg_restore -j` cannot read stdin.** Piping the dump in fails with
  `input file is too short (read 0, expected 5)`. It's harmless, nothing is written, but
  copy the file into the container instead. The same applies to `pg_restore -l`.
- Long steps over SSH: run them under `systemd-run --unit=pgdump --collect …` or `tmux`
  so a dropped connection doesn't kill the dump.

### 2c. Verify, then start n8n

- Table count and exact row counts for the tables that matter (`workflow_entity`,
  `credentials_entity`, `execution_entity`) match the old server. A per-table count
  comparison of old vs new showed zero differences in both real runs.
- The non-root role can log in; extensions (`plpgsql`, `uuid-ossp`) are present.
- `docker compose up -d --remove-orphans`. Then the n8n log no longer shows the
  Postgres-16 warning, and section 1e's execution checks pass.

### 2d. Rollback and cleanup

- **Rollback** = restore the two `.bak` files and `docker compose up -d`. You are back on
  the untouched old volume. That's lossless only until n8n writes to the new database;
  after that, rolling back drops those writes.
- Keep the old volume, the dump and any snapshot for at least a week. Delete them only
  with the owner's go-ahead (`docker volume rm db_storage` is irreversible).
- Single mode on SQLite has no Postgres to upgrade. Single mode with the optional
  Postgres service uses the same recipe.

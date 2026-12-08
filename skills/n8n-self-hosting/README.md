# n8n Self-Hosting Skill

Expert guidance for a coding agent to deploy a **production self-hosted n8n 3.x** end-to-end onto
a fresh Linux VM — Docker Compose behind a **Caddy** reverse proxy with automatic HTTPS, Code
nodes in external **task-runner** sidecars — in either **single/regular mode** or **queue mode**
(main + Redis + Postgres 18 + worker/runner pairs), plus the essential Day-2 operations (update,
back up, restore) and the forward-only upgrades (n8n 2.x → 3.x, Postgres 16 → 18).

This is the one **deployment/ops** skill in the pack. The other skills are about *building*
workflows through the n8n-mcp MCP server; this one is about *standing up the server* they run on.
It does not touch the workflow-building router or hooks — it triggers on its own description when
someone wants to self-host n8n.

---

## What it does

Takes a bare Ubuntu/Debian box with SSH access to a running, TLS-secured n8n:

1. **Asks single vs queue first** (the architectures differ).
2. Collects inputs — domain, TLS email, timezone, SSH target.
3. Preflights DNS + ports (the #1 cause of "it won't get a cert").
4. Installs Docker, lays down the project, **generates fresh secrets on the box**.
5. Brings the stack up behind Caddy and verifies the cert + reachability.
6. Hands off with update/backup/restore guidance.

It is opinionated toward **secure defaults that exceed a naive install**: the encryption key is
set explicitly (not auto-generated), internal ports (5678/5432/6379) are never published,
telemetry is off, Code-node `process.env` access is blocked, Code nodes run in an isolated
runner sidecar, the image version is pinned, and execution data is pruned.

---

## Two modes

| | Single / regular | Queue |
|---|---|---|
| Processes | one n8n + runner sidecar | main + N workers, each with a runner sidecar |
| Services | n8n + runners + Caddy (SQLite) | n8n + workers + runners + Redis + Postgres 18 + Caddy |
| Executes | in the main process | on workers, in parallel |
| For | one user, light/moderate load | high volume, horizontal scale |

---

## Skill Activation

Activates when the user wants to:
- Self-host / install / deploy / provision n8n on their own server, VPS, or VM
- Set up n8n with Docker Compose, a reverse proxy, or SSL/HTTPS
- Run n8n in queue mode / with workers / scale n8n
- Update, back up, restore, or harden a self-hosted n8n
- Upgrade n8n 2.x → 3.x (Migration Report, deprecated env vars) or Postgres 16 → 17/18
- Make Python Code nodes work on self-hosted n8n (task runners in external mode)

**Not** for n8n Cloud, and not for building workflows (that's the rest of the pack).

**Example queries**:
- "Deploy n8n to my fresh Hetzner box at n8n.mycompany.com, queue mode."
- "Install self-hosted n8n with Docker and HTTPS on this Ubuntu server."
- "Set up n8n with workers so it can handle a lot of executions."
- "How do I back up and update my self-hosted n8n?"
- "Upgrade our n8n from 2.49 to 3.x and move Postgres off 16."
- "My Python Code node says 'Python runner unavailable: Python 3 is missing from this system'."

---

## File Structure

### SKILL.md
The end-to-end orchestrator: mode selection, secret-hygiene rules, inputs, the numbered deploy
flow, verification, and "what not to do."

### Reference files
- **SINGLE_MODE.md** — single-instance specifics, SQLite vs Postgres, when/how to graduate to queue.
- **QUEUE_MODE.md** — queue architecture, worker/runner pairs and concurrency, the shared encryption key, binary data (`database` mode; licensed S3/Azure), webhook processors, multi-main licensing.
- **SECURITY.md** — secret generation, the encryption-key rules, and the full hardening checklist.
- **TASK_RUNNERS.md** — task runners in external mode (built into both templates): one `n8nio/runners` sidecar per n8n process, converting an older internal-mode compose, module allowlists (`/etc/n8n-task-runners.json`), verification and failure signatures.
- **DAY2.md** — updating the image, changing settings, backing up (key + volume + Postgres), and restoring.
- **UPGRADE.md** — n8n 2.x → 3.x and Postgres major upgrades, written from real production migrations: Migration Report triage, the env-var change table, dump/restore into a new volume, verification and rollback.

### assets/
Secret-free templates the agent copies to the box:
- `docker-compose.single.yml`, `docker-compose.queue.yml`
- `Caddyfile` (domain-free; driven by `.env`)
- `.env.single.example`, `.env.queue.example` (placeholder values only)
- `init-data.sh` (Postgres non-root user bootstrap for queue mode)

---

## Security posture

Every shipped file is **secret-free and domain-free**. Real secrets only ever exist in a `.env`
on the target box (mode 600), referenced as `${VAR}`. The skill instructs the agent to generate
fresh secrets per box, never reuse an encryption key or `.env` across instances, redact values
when inspecting, and keep internal services off the public interface.

---

## Version

**Version**: 2.0.0 — rebuilt for **n8n 3.x** (checked against n8n 3.5.4 source and docs):
external task runners on by default in both templates (internal mode is deprecated), queue workers
as explicit worker/runner pairs, `N8N_WEBHOOK_URL`, no `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` /
`N8N_RUNNERS_ENABLED`, Postgres 18 with the `PGDATA` pin and an explicit `POSTGRES_IMAGE_TAG`,
the version pinned for both images, the file-node mount moved to `~/.n8n-files`, and a new
`UPGRADE.md` built from two real 2.x/3.x → 3.5.4 migrations (Postgres 16 → 18 included).
Previously 1.2.0 — task runners in external mode (`TASK_RUNNERS.md`), verified on a live n8n 2.38.5 box: the
`n8nio/runners` sidecar that Python Code nodes need, one sidecar per queue worker, Python/JS module
allowlists via the launcher config, and upgrading n8n and the runners together.
Previously 1.1.0 — realigned with the restructured official hosting docs
([docs.n8n.io/deploy/host-n8n](https://docs.n8n.io/deploy/host-n8n)): queue-mode binary data
moved to `database` mode (filesystem is unsupported in queue mode), SSRF protection, encryption-key
rotation, task-runner isolation modes, owner pre-provisioning, CLI backup/export, and monitoring
endpoints, with deep links to the docs for the uncommon paths.
**Compatibility**: n8n **3.x** (templates are not for 2.x — see `UPGRADE.md`); Docker Engine +
Compose v2 on a Debian/Ubuntu host; n8n official images (`docker.n8n.io/n8nio/n8n` +
`n8nio/runners`, same tag); Postgres 17/18; Caddy 2 for automatic TLS.

---

**Remember**: pick the mode first, preflight DNS + ports, generate fresh secrets on the box, and
back up the encryption key off-box — a database without its key is undecryptable.

# Task runners & Python Code nodes

Code nodes (JavaScript and Python) execute inside **task runners**, not in the n8n process. Both
templates run them in **external mode**: an `n8nio/runners` sidecar next to every n8n process.
This file explains that layout, how to allowlist modules, how to verify it, and how to convert
an older compose that still runs internal mode.
Official guide: <https://docs.n8n.io/deploy/host-n8n/configure-n8n/set-up-task-runners>.

## Why external mode is the default here

- **Internal mode is deprecated since n8n 3.0** and will be removed. It is still the default
  when `N8N_RUNNERS_MODE` is unset, and n8n logs a deprecation warning at every boot.
- **Python.** The official `n8nio/n8n` image ships no Python 3. In internal mode n8n launches the
  runners as its own child processes, so every Python Code node fails with:
  `Python runner unavailable: Python 3 is missing from this system`.
  JavaScript keeps working in internal mode (Node is in the image), which is why this surprises
  people. No env var fixes it inside the n8n container; the sidecar does.
- **Isolation.** Internal mode runs user code as the same user, on the same host, as n8n: code
  that escapes the sandbox can read the database, the encryption key and stored credentials.
  The docs call task runners the only isolation layer between workflow code and n8n.

## How the pieces fit

- **Every n8n process is a task broker.** It listens on port `5679`, inside the Docker network
  only — never publish it. `N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0` is required, because the
  default `127.0.0.1` is unreachable from the sidecar.
- **The sidecar (`n8nio/runners`)** holds a launcher plus the JavaScript runner and the Python
  runner. The launcher connects to its broker, starts runner processes on demand and stops them
  after `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` (default 15 s) idle.
- **One sidecar per broker.** A launcher connects to exactly one broker. Single mode: one
  sidecar (`task-runners`). Queue mode: one for the main (`n8n-runner`) and one per worker
  (`n8n-worker-N-runner`), each with `N8N_RUNNERS_TASK_BROKER_URI` pointing at *its* process.
  This matches n8n's own reference compose (`n8n-io/n8n-hosting`, `withPostgresAndWorker`).
- **The runner version must equal the n8n version.** Both templates drive the two images from
  `N8N_IMAGE_TAG`. The image lives on **Docker Hub** (`n8nio/runners`); there is no
  `docker.n8n.io/n8nio/runners`. Variants: `-debian` (glibc, for vendor libraries) and
  `-distroless`.
- **Shared secret.** `N8N_RUNNERS_AUTH_TOKEN` must be identical on n8n and on every sidecar
  (generate it with `openssl rand -hex 32`, `SECURITY.md`). The templates refuse to render
  without it.
- **External mode moves every Code node, JavaScript included,** into the sidecar. JS module
  allowlists move with it (see "Allowlisting modules").
- **The launcher config** is `/etc/n8n-task-runners.json` inside the sidecar. It decides which env
  vars reach each runner (`allowed-env`) and pins some values (`env-overrides`).
- **Task timeout: 60 s by default since 3.0** (was 300 s). A Code node that runs longer is killed.
  If workflows legitimately need more, set `N8N_RUNNERS_TASK_TIMEOUT` on n8n **and** on the
  sidecars (both templates carry it commented out). The launcher passes it through to the
  runners.

## Converting an older compose (internal mode, or one shared runner)

Typical on instances set up before 3.0. Read `UPGRADE.md` first if the instance is still 2.x.

1. Generate `N8N_RUNNERS_AUTH_TOKEN` into `.env`.
2. Add to n8n (queue: to the shared `x-n8n-env` anchor, so main **and** workers get it):
   `N8N_RUNNERS_MODE=external`, `N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0`,
   `N8N_RUNNERS_AUTH_TOKEN=${N8N_RUNNERS_AUTH_TOKEN}`. Delete `N8N_RUNNERS_ENABLED`, which is a
   no-op.
3. Add the sidecar(s) exactly as in the matching template, one per n8n process.
4. Queue mode with `deploy.replicas` / `--scale`: replace the replicated `n8n-worker` with
   explicit `n8n-worker-N` + `n8n-worker-N-runner` pairs (copy them from the template), then
   `docker compose config -q && docker compose up -d --remove-orphans`. Without
   `--remove-orphans` the old replicas keep pulling jobs and their Code nodes time out.
5. If the old setup set `NODE_FUNCTION_ALLOW_BUILTIN` / `_EXTERNAL` on n8n, move those values
   into the sidecar's launcher config (next section). On the n8n container they no longer do
   anything.

Expect a few seconds of downtime while n8n is recreated.

## Allowlisting modules

**Python: every import is blocked by default**, even `json` or `datetime`. The image's launcher
config pins `N8N_RUNNERS_STDLIB_ALLOW` and `N8N_RUNNERS_EXTERNAL_ALLOW` to empty strings. The
code is rejected before it runs:

```
Security violations detected
Line 1: Import of standard library module 'datetime' is disallowed. Allowed stdlib modules: none
```

Setting those vars on the sidecar container does nothing: the `env-overrides` win, and the docs
say to set them in the config file. The recipe:

```bash
cd <DATA_FOLDER>
# 1. copy the default from the SAME image version you run
docker run --rm --entrypoint cat n8nio/runners:<tag> /etc/n8n-task-runners.json > n8n-task-runners.json
# 2. edit the "python" runner's env-overrides, e.g.
#    "N8N_RUNNERS_STDLIB_ALLOW": "json,datetime,re,math,statistics,hashlib,base64,urllib,collections,itertools,functools,uuid,zoneinfo,decimal"
# 3. mount it read-only on EVERY sidecar (the commented `volumes:` lines in the template —
#    in queue mode, on the `x-runner` anchor), then:
docker compose config -q && docker compose up -d --force-recreate <runner service(s)>
```

- A module entry includes its submodules (`urllib` allows `import urllib.parse`). `*` allows the
  whole standard library, including `os`, `sys`, `subprocess` and `socket`, so don't use it on a
  shared instance.
- **Third-party packages** (`pandas`, `numpy`, …) need a custom image:
  `FROM n8nio/runners:<tag>` +
  `RUN cd /opt/runners/task-runner-python && uv pip install pandas`. Then list them in
  `N8N_RUNNERS_EXTERNAL_ALLOW`. If a package imports modules you haven't listed, set
  `N8N_RUNNERS_ALLOW_TRANSITIVE_IMPORTS=true`, but only for packages you trust. (Extra **npm**
  packages for the JS runner: the image has `pnpm`, not `npm`.)
- **Builtins:** `eval, exec, compile, open, input, breakpoint, getattr, object, type, vars,
  setattr, delattr, hasattr, dir, memoryview, __build_class__, globals, locals` are removed by
  default. Code that calls one fails at runtime with `name 'eval' is not defined`. Dunder attribute
  access (`x.__class__`) and `__import__()` are rejected before execution
  (`Security violations detected`). The deny list is `N8N_RUNNERS_BUILTINS_DENY`.
- **JavaScript:** in external mode `NODE_FUNCTION_ALLOW_BUILTIN` / `NODE_FUNCTION_ALLOW_EXTERNAL`
  are also `env-overrides` in this file, on the `javascript` runner. The image default is `crypto`
  / `moment`. Set them there, not on the n8n container.

The Python *language* rules this imposes (only `_items`/`_item`, bracket access, return shapes)
belong to workflow authors — the `n8n-code-python` skill covers them.

## Verify

```bash
docker compose ps                                    # n8n + runner sidecar(s) Up, same tag
docker compose logs n8n | grep 'Registered runner'   # → "launcher-javascript" AND "launcher-python"
                                                     # queue: repeat for n8n-worker-1, n8n-worker-2, …
docker compose logs task-runners | tail -5           # (queue: n8n-worker-1-runner, …)
```

At startup, `Waiting for task broker…` and, while idle, `Waiting for launcher's task offer to be
accepted…` are normal INFO lines, not errors.

Smoke test: a workflow with a Code node set to **Python** containing
`return [{"json": {"items": len(_items)}}]`, plus a JavaScript one. In queue mode run it from the
editor, so it executes on a worker. The first run after the sidecar has been idle takes ~1–2 s
(runner cold start); later runs take ~0.4 s. A test workflow **without** a Code node proves
nothing about the runners.

| Symptom | Cause |
|---|---|
| `Python runner unavailable: Python 3 is missing from this system` | The process that executed is still in internal mode. Queue mode: check the **worker** env, not just the main. |
| Code nodes wait ~60 s, then fail | No runner is connected to that broker: token mismatch, wrong `N8N_RUNNERS_TASK_BROKER_URI`, broker still on `127.0.0.1`, runner/n8n version mismatch, or a queue worker without its own sidecar (replicas / `--scale`, or an orphaned old worker). |
| Code node killed after exactly 60 s of work | The 3.x task timeout. Raise `N8N_RUNNERS_TASK_TIMEOUT` on n8n and the sidecar. |
| `Security violations detected` / `Import of … is disallowed` | Module not in the launcher-config allowlist (see above). |
| `name 'open' is not defined` (or another builtin) | Builtin deny list, working as intended. |
| Deprecation warning about `N8N_RUNNERS_MODE` at boot | Still internal mode (unset counts). Convert as above. |

## Upgrades

- Bump the shared tag, then `docker compose pull && docker compose up -d`. n8n and the runners
  must move together. A `.env` that pins the runner tag in a separate variable is the line
  people forget.
- If you mounted a custom `n8n-task-runners.json`, diff it against the **new** image's default
  before switching. A newer launcher may add `allowed-env` entries or runner args that your
  stale copy would silently drop.

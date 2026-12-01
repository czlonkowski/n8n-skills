# Sub-workflow patterns

Choose how the caller groups items, split a capability whose input contracts diverge, and dispatch independent jobs with separate completion tracking.

---

## Batch and per-item calls

**Run once with all items** (`mode: once`) sends the items that reach **Execute Sub-workflow** to a single child run. Use a direct call when the child works on the whole set. If a child expects one item per run, loop in the caller so that the child keeps its single-item contract.

For example, `Customer: build monthly summary` takes one item containing a customer's orders and emits one summary. Calling it directly with 50 customer items gives its grouping node all 50. A batch-size-1 caller loop makes 50 child calls, each with one customer's orders.

### Configure the caller loop

1. Add **Loop Over Items** (`n8n-nodes-base.splitInBatches`, version 3) with `batchSize: 1`. Redirect the old call's incoming connections to the loop.
2. Connect the **loop** output (`main[1]`) to **Execute Sub-workflow** with `mode: once`. Connect the call's main output back to Loop Over Items.
3. Connect the **done** output (`main[0]`) to the old call's downstream nodes.

This export fragment shows the two nodes and their connections. Replace the child workflow ID and retain its input mappings. `Input` and `Continue` stand for existing upstream and downstream nodes.

```json
{
  "nodes": [
    {
      "name": "Loop Over Items",
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "parameters": {
        "batchSize": 1,
        "options": { "reset": "={{ $node[\"Loop Over Items\"].context[\"done\"] ?? false }}" }
      }
    },
    {
      "name": "Execute Sub-workflow",
      "type": "n8n-nodes-base.executeWorkflow",
      "typeVersion": 1.4,
      "parameters": {
        "source": "database",
        "workflowId": { "__rl": true, "value": "<child-workflow-id>", "mode": "id" },
        "mode": "once",
        "options": { "waitForSubWorkflow": true }
      },
      "alwaysOutputData": true
    }
  ],
  "connections": {
    "Input": {
      "main": [[{ "node": "Loop Over Items", "type": "main", "index": 0 }]]
    },
    "Loop Over Items": {
      "main": [
        [{ "node": "Continue", "type": "main", "index": 0 }],
        [{ "node": "Execute Sub-workflow", "type": "main", "index": 0 }]
      ]
    },
    "Execute Sub-workflow": {
      "main": [[{ "node": "Loop Over Items", "type": "main", "index": 0 }]]
    }
  }
}
```

- **Re-entry.** Loop Over Items retains state within an execution. If an outer loop sends another item set after done, Reset uses the previous `done` state to start a fresh batch. Use the loop's actual name in the expression. With Reset off, a later set can go straight to done without a child invocation.
- **Successful empty results.** A waiting call that returns zero items can leave the loop without feedback. The migration sets **Always Output Data** (`alwaysOutputData: true` on the call node) so an empty item returns to the loop. Done includes these placeholders alongside results. Review how downstream actions handle them, or define a child return contract that always produces an item.

### Migrating legacy per-item calls

n8n 2.43.8 includes the [v3 Migration Report rule](https://github.com/n8n-io/n8n/blob/n8n%402.43.8/packages/cli/src/modules/breaking-changes/rules/v3/execute-workflow-each-mode.rule.ts) `execute-workflow-each-mode-v3` for legacy `mode: each`. The [automatic rewrite](https://github.com/n8n-io/n8n/blob/n8n%402.43.8/packages/cli/src/modules/breaking-changes/migrations/execute-workflow-each-to-loop.migration.ts) wraps the call in this loop. The [migration service](https://github.com/n8n-io/n8n/blob/n8n%402.43.8/packages/cli/src/modules/breaking-changes/breaking-changes.migration.service.ts) saves it as an unpublished version named **Automated node migration**.

Review and test the draft before publishing, including empty results, error paths, retry behavior and expressions that read outputs across runs. For example, the call's error output keeps its existing edges and may stop feedback into the loop. Read aggregated results from done instead of an expression that refers only to the last call. If you manage workflows through exports, generators, or n8n MCP edits, apply the same change in that source and publish through your usual deployment process.

---

## Splitting by input shape

**Principle:** when one capability has multiple input paths whose contracts *genuinely* differ, split into one outer sub-workflow per contract, all calling a shared downstream sub-workflow for the common work.

The forcing function is structural in n8n: on a single Execute Workflow Trigger, **passthrough** (required for binary, and the only option when the sub-workflow takes no inputs) and **Define Below** (required for typed inputs that agents and structured callers can fill) are mutually exclusive. You can't have both on one trigger, so divergent contracts can't share one cleanly.

Common cases where contracts genuinely differ:

- **Binary vs non-binary input** (the canonical one — typed fields are JSON-only).
- **Sync vs async paths** with different return contracts.
- **Different auth schemes per path.**

If the body opens with a top-level IF/Switch on *which input shape arrived*, that branch is the seam where two sub-workflows want to separate.

### The reflexive mistake

Faced with two divergent input shapes, the reflex is:

1. Pick passthrough (most permissive — it supports binary).
2. Branch internally on a flag.
3. Accept the loss of typed inputs.

Why it's wrong:

- The workflow can't be exposed as a clean agent tool — passthrough has no `$fromAI` schema.
- Body-shape branches accumulate ("in case A this field is set, in case B it's empty…").
- A future third input shape means *more* branching, not a clean third sub-workflow.

### The fix: N+1 sub-workflows

For N divergent input contracts, build **N+1** sub-workflows: one *outer* per contract, plus one *shared downstream* for the common work. Each outer does its input-specific prep — validation, fetching, normalization, hashing, extraction — and calls the shared core with a normalized shape. The shared core has a single typed input contract and knows nothing about which outer called it.

### Worked example

A "process this paper" capability that arrives either as an external ID *or* as a user-uploaded PDF:

```
Subworkflow: Process Paper from External ID
  Trigger: Define Below { arxivId: string, source: string }
    → [validate ID, dedup, fetch metadata, download PDF, extract text]
    → [Execute Workflow → "Subworkflow: Summarize and Store Paper"]
        with { arxivId, title, authors, body, source, ... }

Subworkflow: Process Paper from Uploaded PDF
  Trigger: Passthrough   (required — binary flows through)
    → [hash binary for a synthetic ID, dedup, extract text]
    → [Execute Workflow → "Subworkflow: Summarize and Store Paper"]
        with { arxivId: "<synthetic>", title, body, source: "upload", ... }

Subworkflow: Summarize and Store Paper           ← the shared core
  Trigger: Define Below { arxivId, title, body, source, ... }
    → [LLM with structured output → Data Table insert → Return result]
```

The "pull" path (look up by ID) and the "push" path (data already in hand, here as binary) each get their own typed-or-passthrough trigger, and converge on one typed core. Add a third input shape later and you add a third outer — not a third branch.

The pattern generalizes: any time a capability has both a pull path (look up by ID) and a push path (caller already holds the data, including binary or a template), the split applies. For the binary-handling specifics, see **n8n-binary-and-data**; for wiring the typed outer as an agent tool, **n8n-agents**.

---

## Nonwaiting dispatch

Use the same caller loop with `mode: once` and set `options.waitForSubWorkflow: false`. Each call submits one child run and returns its input item to the loop. Done means dispatch completed. Child runs may overlap according to the instance's execution setup and limits.

When the caller needs child status or results, track completion separately. For example, have each child write its result to a Data Table and poll it from the caller (see **n8n-mcp-tools-expert** for `n8n_manage_datatable`).

### The pattern

1. **Stage.** Insert one "in progress" row per job, keyed by a run ID and a per-job sub-key.
2. **Dispatch.** Use Loop Over Items with `batchSize: 1` and call Execute Sub-workflow with `mode: once` and `options.waitForSubWorkflow: false`. Return the call output to the loop.
3. **Each sub-workflow.** Does its work, then updates *its* row — `status: completed` / `error`, plus output.
4. **Poll.** From the dispatch loop's done output, start a status poll:
   - Get all rows for this run ID.
   - If all rows are in a terminal status → exit and aggregate.
   - Else if the runtime cap is exceeded → mark the rest `timeout` and exit.
   - Else → Wait N seconds, loop back to the Get.

```
[Source: N items]
  → [Data Table: insert N rows, status = "inProgress"]
  → [Loop Over Items: batchSize 1]
      ├── loop [1] → [Execute Sub-workflow: once, waitForSubWorkflow false] → back to loop
      └── done [0] → [Data Table: get rows for this run]
                       → [IF all terminal?]
                           ├── Yes → continue, aggregate
                           └── No  → [IF under runtime cap?]
                                      ├── Yes → [Wait N s] → back to the Get
                                      └── No  → [mark remaining rows as timed out] → continue
```

If a sub-workflow crashes without updating its row, the poll sees `inProgress` past the runtime cap and times it out — so a dead job can't hang the loop forever.

### When it earns its place

- **Long per-item work** (LLM calls, large media, slow APIs) that benefits from decoupling dispatch from completion.
- **Independent jobs** that can each complete or fail without affecting the others.
- **You can afford eventual consistency** — the poll loop adds latency by design.

### When it's the wrong tool

- **Short per-item work** (under a second or two): default per-item iteration is simpler.
- **Latency doesn't matter:** the extra complexity and fragility isn't worth it.
- **Jobs depend on each other's output or completion order matters:** keep `waitForSubWorkflow: true` so each item completes before the next starts.

Pair the per-job error handling (the row's `error` status) with **n8n-error-handling** so a failed job is recorded, not just silently absent.

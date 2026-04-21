# Operations

How to run the Claude Agents system in practice — when to use what, how to debug, how to extend, and how to evolve safely.

---

## Execution Modes

Three invocation patterns, in order of increasing system engagement:

### 1. Single-agent mode

Load one agent as the system prompt, hit it with a task. Skip the orchestration layer entirely.

```bash
claude --system-prompt engineering/backend-architect.md \
  "Design the rate-limiting middleware for our API"
```

**Use when:**
- The task cleanly fits one domain
- You don't need formal tracing, governance gates, or memory
- You want the fastest possible response
- You're prototyping / exploring

**Skips:** Validator, Governor, Critic, Memory, Supervisor. The agent returns a response directly.

**Trade-off:** No audit log, no quality gate, no budget enforcement. Not for production-impacting actions.

### 2. Orchestrated mode (recommended default)

Load the Orchestrator. It pulls in Planner, Validator, Governor, Critic, Synthesizer, Supervisor, and Memory as needed.

```bash
claude --system-prompt orchestration/orchestrator.md \
  "Build and launch our dark mode feature for mobile — design through deployment"
```

**Use when:**
- Task is multi-domain or multi-step
- Output will affect users or production
- You want traceability, governance, and review
- Workflow may run for minutes or longer

**What happens:** Orchestrator classifies, dispatches Planner if needed, validates + governance-checks every step, runs Critic on the aggregate, returns the final output with a trace_id.

### 3. Replay / debug mode

Given a `trace_id`, reconstruct what happened without re-executing.

```bash
claude --system-prompt orchestration/incident-reviewer.md \
  "Produce a post-mortem for trace_id TR-20260422-3F91"
```

**Use when:** Investigating a failure, validating that a change would have altered a past outcome, or building an eval from a real workflow.

---

## Budget Modes

Every workflow declares a `budget.mode`. Pick based on the task:

| Mode | Wall time | When to use |
|------|-----------|-------------|
| `fast` | < 30s | Simple lookups; clarifying questions; single-agent quick tasks |
| `standard` | < 5 min | Default for most work; balanced depth and speed |
| `deep` | unbounded | Novel problems; high-stakes decisions; research tasks |

`fast` skips optional self-checks and delegation; `deep` enables exhaustive memory retrieval and cross-check.

Set mode via intake:
```bash
# Standard is default; explicit mode:
claude --system-prompt orchestration/orchestrator.md \
  --mode deep \
  "Research whether we should migrate from Postgres to DuckDB for analytics"
```

---

## When to Use Which Orchestration Agent

You usually only invoke `orchestrator.md` directly. The others are invoked by it.

But for specific scenarios:

| Goal | Agent to load |
|------|---------------|
| Decompose a complex task without executing | `planner.md` |
| Review a produced artifact for quality | `critic.md` |
| Check a proposed action against policy | `governor.md` |
| Recover state from a paused workflow | `context-curator.md` (rehydrate) |
| Produce a post-mortem for a failure | `incident-reviewer.md` |
| Search memory for relevant context | `retriever.md` |

---

## Starting a New Workflow

```
┌────────────────────────────────────────────────────────────┐
│ 1. Define objective                                        │
│    One sentence: "At the end, we have [concrete result]."  │
│                                                            │
│ 2. Assess budget                                           │
│    fast / standard / deep + max tokens + max wall time     │
│                                                            │
│ 3. Declare authority                                       │
│    What the workflow is allowed to do: publish? spend?     │
│                                                            │
│ 4. Dispatch to Orchestrator                                │
│    With the objective, budget, authority                   │
│                                                            │
│ 5. Monitor via trace_id                                    │
│    Orchestrator returns trace_id immediately;              │
│    use q:workflow-trace(trace_id) to watch progress        │
│                                                            │
│ 6. Receive final output                                    │
│    TaskResponse with deliverables, confidence, caveats     │
└────────────────────────────────────────────────────────────┘
```

---

## Debugging a Workflow

### Workflow returned `status: partial`

1. Read the `summary` for the one-paragraph overview.
2. Inspect `success_criteria_met` — which criteria did NOT meet?
3. Inspect `unresolved_questions` — what is blocking completion?
4. Decide: provide the missing input, or accept the partial output.

### Workflow returned `status: blocked`

The Supervisor paused it. Reasons visible in the trace:
- Awaiting human approval (Governor) → approve or deny via approval UI
- Awaiting clarification → answer the question, resume workflow
- External dependency → unblock externally, then resume

Resume via:
```bash
claude --system-prompt orchestration/orchestrator.md \
  --resume trace_id \
  --input "answer to clarification"
```

### Workflow returned `status: failed`

Supervisor determined the workflow cannot recover.
1. Run `q:workflow-trace(trace_id)` for the full event stream.
2. Look for the first `error` severity event.
3. Incident Reviewer has likely been auto-triggered; check `q:escalation-chain(task_id)`.
4. The post-mortem will have action items to prevent recurrence.

### Unexpected refusal

Governor denied a gated action. Inspect `q:policy-denials(time_range)`:
- Which action class?
- What evidence was missing?
- Is the refusal correct, or is there a policy gap?

If the refusal is correct, gather evidence and re-dispatch. If the policy is wrong, update `governor.md` via PR.

---

## Managing Context Growth

Long workflows (many sequential steps or large deliverables) risk context bloat. Strategies:

1. **Default**: Context Curator compresses older episodic content automatically.
2. **Explicit**: Dispatch `context-curator.md` with `operation: compress` between steps.
3. **Checkpoint**: Use `snapshot` + `rehydrate` operations to persist state across breaks.

Warning signs of context problems:
- Agent outputs becoming less relevant / more repetitive
- Budget.exceeded events
- Critic rejecting outputs for missing context

---

## Running Review Loops

For high-stakes outputs, build explicit review loops:

```
1. Dispatch producer agent (e.g., Content Creator)
2. Critic reviews the output
3. If revise → redispatch producer with Critic's critical_failures
4. If approved → proceed
5. If approved-with-conditions → apply conditions before shipping
6. If blocked → escalate to human; do not override
```

The Orchestrator handles this automatically when `require_review: true` is set or when risk_level triggers it. Manual loops for domain-specific review cycles.

---

## Adding a New Agent

See `CONTRIBUTING.md` for the template. Additional v3 requirements:

1. **Protocol compliance**: agent frontmatter must include `protocol: "3.0"` and `authority:` block.
2. **Scope declaration**: `Handles` and `Does NOT handle` lists must be specific.
3. **Registry**: agent name must be unique; matches `^[A-Z][a-zA-Z ]+$`.
4. **Tests**: at least 3 eval cases in `evals/<agent-name>.eval.md`.
5. **Governance**: if the agent performs any gated action class, the Approval Matrix must have a row for it.

Adding to the orchestration layer requires additional review: the agent's interactions with Supervisor, Governor, and the protocol must be clearly specified.

---

## Retiring / Replacing an Agent

1. Mark the agent's version as `deprecated` in frontmatter.
2. Update the agent registry — it's still valid, but warns.
3. Update `CLAUDE.md` routing table to point away from the deprecated agent.
4. Migrate any decision-log entries that reference the agent's outputs to the replacement's namespace.
5. After a grace period (30+ days), remove the agent file.

Never remove an agent without checking:
- Are there outstanding paused workflows referencing it?
- Is any decision-log entry authored by it still canonical?

---

## Evolving the Architecture

Major changes go through this process:

1. **RFC**: a design doc in the PR with the problem statement and proposed change.
2. **Incident trigger (if applicable)**: if the change fixes a recurring incident pattern, link the Incident Reviewer findings.
3. **Impact assessment**: which agents, protocols, or schemas change?
4. **Migration plan**: if the protocol version bumps, how do existing workflows handle the transition?
5. **Review**: at least 2 approvals (one for the architecture, one for the domain affected).
6. **Merge + version bump**: the relevant files bump their version.

Protocol-level changes bump the protocol version. Agents declare which protocol versions they speak; Validator enforces compatibility.

---

## Common Operational Scenarios

### Starting a product feature workflow

```bash
claude --system-prompt orchestration/orchestrator.md \
  --budget '{"mode":"standard","max_tokens":50000}' \
  --authority '{"may_publish":false,"may_spend":0}' \
  "Spec, implement, and test the notifications feature. Stop before deploy."
```

### Running a post-mortem on a failed workflow

```bash
claude --system-prompt orchestration/incident-reviewer.md \
  "Review trace TR-20260422-3F91. Produce a post-mortem."
```

### Adding a strategic decision to memory

```bash
# Decisions go to the decision-log via Governor or explicit agent work.
# Direct memory writes are rare; prefer routing through the owning agent.
claude --system-prompt orchestration/memory.md \
  --operation write-decision-log \
  --record '{"content":{"summary":"..."},"tags":[...]}'
```

### Asking for a tool/technology comparison

```bash
claude --system-prompt testing/tool-evaluator.md \
  "Compare Sentry vs Bugsnag for error monitoring. Include TCO."
```

This is single-agent mode; you'd go through Orchestrator if the evaluation needs to feed into a larger decision workflow.

---

## Operational Health Checklist (Weekly)

- [ ] Review `q:recent-errors(10080)` — are error categories concentrated in specific agents?
- [ ] Review `q:contradictions(10080)` — is memory hygiene holding?
- [ ] Review `q:policy-denials(10080)` — are denials concentrated on specific action classes (possible policy gap)?
- [ ] Review open incidents — all with active action items on track?
- [ ] Check memory growth — semantic records growing faster than expected?
- [ ] Review agent utilization — is any agent unused (candidate for retirement)?

---

## Scaling Considerations

The protocol is designed for workflows up to ~15 tasks. For larger:

- Use sub-planning: a parent plan step is itself a sub-plan.
- Checkpoint aggressively: the Curator's `snapshot` + `rehydrate` enable resuming long workflows.
- Offload synthesis: dedicated Synthesizer calls rather than inline merging.
- Parallelize: Planner should mark parallel_with wherever dependencies allow.

For high task volume (hundreds per hour):

- Run multiple Orchestrator instances with sharded workflow_ids.
- Trace Logger must be horizontally scalable; use an external storage backend if the in-memory implementation is a bottleneck.
- Consider Critic throttling via batch review mode.

---

## When Single-Agent Mode Is the Wrong Choice

Don't use single-agent mode for:
- Anything that will be published, shipped, or shown to users
- Decisions that will be referenced later (no decision-log entry created)
- Anything requiring evidence/citation verification
- Multi-domain tasks

Use orchestrated mode for those. The overhead is worth the guarantees.

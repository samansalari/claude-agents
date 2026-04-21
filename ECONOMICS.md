# Performance Economics

Operational policies for token, latency, and cost budgets. V4 formalizes depth modes as enforceable behaviors, not hints.

Every task carries a `budget.mode` and explicit limits. Each mode defines measurable policies for how agents adapt.

---

## Four Modes

| Mode | Wall budget | Token budget (typical) | Retrieval depth | Review depth | Planning granularity |
|------|-------------|------------------------|-----------------|--------------|----------------------|
| fast | ≤ 30s | ≤ 4k in / 4k out | top-3 from working memory only | skip non-critical | flat, max 5 steps |
| standard | ≤ 5min | ≤ 20k in / 20k out | top-10 across memory | required for high-risk | hierarchical, max 10 steps |
| deep | ≤ 30min | ≤ 100k in / 50k out | top-20 + external | full review + SME escalate if needed | hierarchical, sub-plans allowed |
| critical | unbounded (with human ack) | unbounded (cost-tracked) | exhaustive | multi-reviewer quorum | iterative with replans |

Budget limits are floors on what an agent may use, not hard kills. Exceeding a limit triggers Supervisor per FAILURES.md `budget-exhausted-*`.

---

## Mode Selection

### Orchestrator's default mode

Default: `standard` unless user declares otherwise.

Rules:
- User sets `--mode` flag → honored.
- Task declared `priority: critical` by user → default to `critical` mode.
- Intake is a clarifying question, status check, or read-only query → `fast`.
- Task involves exploration, novel reasoning, or high-stakes decision → `deep`.
- Cost budget present and < $5 → force `fast`.

### Mode propagation to children

Child tasks inherit parent mode unless Planner justifies:
- Planner may upgrade ONE step from `standard → deep` per workflow when the step is novel and on critical path. Must be noted in plan.
- Planner may NEVER upgrade to `critical`; only workflow creator can.
- Planner may downgrade mode for simple sub-tasks (e.g., a plain validation step inside a deep workflow → `fast`).

---

## Per-Mode Enforcement

### fast mode

Agents in fast mode MUST:
- Skip the formal Self-Check step (fast review only).
- NOT delegate.
- NOT call Retriever with external URLs.
- Return `confidence.level` at most `medium` (only trivial tasks can claim high without verification).
- Reject decomposition — if the task is too complex for fast mode, return `needs-clarification` with "Task requires deeper mode."

Critic in fast mode:
- Runs rubric only, no evidence audit.
- Returns `revise` on any major issue (stricter).
- Skips cross-reference checks.

Planner in fast mode:
- Flat plan only (no sub-plans).
- Max 5 steps.
- Cycle detection runs but fewer heuristics.

### standard mode

Default. All agents perform full Process steps. Critic performs evidence audit for claim-making outputs. Retriever can access external URLs (governor-approved). Planner can hierarchicalize.

Budget enforcement:
- Token: if usage exceeds 80% → emit `budget.warning`; agent should wrap up.
- Wall: if elapsed exceeds 80% → emit `budget.warning`; agent finalizes.
- At 100% → `budget-exhausted-*`, Supervisor handles.

### deep mode

Agents MUST:
- Retrieve exhaustively (call Retriever for relevant memory, external sources as needed).
- Run full evidence audit on own claims before submission.
- Surface alternative interpretations in `risks` and `unresolved_questions`.
- Invoke Critic on own draft before final submission (self-review loop).

Synthesizer in deep mode:
- Invoke Critic on aggregate even if not otherwise required.
- Expand conflict_log with alternative resolutions.

### critical mode

Every action requires:
- Multi-reviewer quorum (2+ Critic passes, different modes or distinct reviewers).
- Full SME escalation for any domain-specific correctness concern.
- Incident Reviewer pre-scan for similar past failures.
- Governor approval for every gated action (no matrix auto-approvals).
- Human acknowledgment of cost before execution.

Critical mode is reserved for: security incidents, regulatory-bounded deadlines, active production outages, CEO-visible initiatives.

---

## Cost Accounting

Every task emits `budget_used` in its TaskResponse. Schedulers aggregate per workflow.

```
workflow.cost_used:
  tokens_in: sum of children
  tokens_out: sum
  wall_seconds: max-path (not sum, respects parallelism)
  cost_usd: from pricing table × tokens
  external_api_calls: count
  external_api_cost_usd: from providers
```

Cost-USD pricing per Anthropic's public rates (model-specific, auto-updated via pricing table in Trace Logger):
- claude-opus-4-7: input $15/M, output $75/M
- claude-sonnet-4-6: input $3/M, output $15/M
- claude-haiku-4-5: input $0.80/M, output $4/M
- Prompt caching discount: 90% on cached reads, 25% surcharge on cache writes.

---

## Model Selection Policy

By default, each agent's spec declares a preferred model. Orchestrator may override based on mode:

| Agent class | fast | standard | deep | critical |
|-------------|------|----------|------|----------|
| Control-layer agents | haiku-4-5 | sonnet-4-6 | sonnet-4-6 | opus-4-7 |
| Planner | sonnet-4-6 | sonnet-4-6 | opus-4-7 | opus-4-7 |
| Critic | sonnet-4-6 | sonnet-4-6 | opus-4-7 | opus-4-7 |
| Governor | sonnet-4-6 (deterministic matrix) | same | same | opus-4-7 (novel interpretation) |
| Domain agents (simple) | haiku-4-5 | sonnet-4-6 | sonnet-4-6 | opus-4-7 |
| Domain agents (complex reasoning: Backend Architect, AI Engineer) | sonnet-4-6 | sonnet-4-6 | opus-4-7 | opus-4-7 |

Override allowed if eval performance justifies (e.g., a domain agent eval shows haiku handles standard-mode cases fine → keep haiku).

---

## Prompt Caching Policy

Enabled by default for every system prompt > 1024 tokens. Cache TTL: 5 min rolling (Anthropic default).

Cache hit expected for:
- Repeat task patterns within a workflow.
- Same agent's system prompt across near-simultaneous tasks.
- Common prefixes (agent spec prelude).

Expected hit rate: > 40% in standard workflows; monitored via `prompt_cache_hit_rate` metric.

If cache hit rate drops below 20%, Incident Reviewer evaluates for inefficiency.

---

## Selective Evidence Retrieval

Agents do not retrieve all memory by default. Retrieval depth is mode-gated:

| Mode | Retrieval policy |
|------|-------------------|
| fast | Memory refs explicitly listed in TaskRequest only |
| standard | Memory refs + up to 10 ranked results from Retriever on task topic |
| deep | Up to 20 ranked + external sources + cross-reference with decision-log |
| critical | Exhaustive: all related memory + all relevant external + full decision-log |

Agents avoid redundant retrieval: Context Curator caches and deduplicates.

---

## Adaptive Planning Granularity

Planner adjusts step granularity by mode:

| Mode | Typical step count | Sub-plans | Step effort cap |
|------|---------------------|-----------|-----------------|
| fast | 1–3 | no | xs–s |
| standard | 3–8 | no | s–m |
| deep | 5–15 | yes | up to xl |
| critical | 5–15 with replans | yes | up to xl |

Finer granularity in fast mode would exceed the wall budget. Coarser granularity in deep mode loses reasoning fidelity.

---

## Cheap-Path vs Expensive-Path

For many tasks there's a cheap path (straightforward) and an expensive path (thorough). V4 agents declare both and choose based on budget.

Example — Critic review:
- Cheap path: rubric-only, no evidence audit.
- Expensive path: full rubric + evidence audit + cross-reference check.

Decision rule: expensive path if ANY of {risk_level ≥ high, priority ≥ high, mode = deep|critical, action_class in claim-making}.

Agents document their cheap/expensive paths in spec under `Decision Policy`.

---

## Stop Exploring / Start Synthesizing

Planner and deep-mode agents must have a stopping criterion. Default rules:

- **Hypothesis satisfied**: if the task's core question can be answered with current evidence → stop.
- **Evidence saturation**: 3 independent sources agree on the same answer → stop.
- **Diminishing returns**: last 2 retrieval passes added no new information → stop.
- **Budget 70%**: if 70% of budget consumed without convergence → stop and synthesize what you have as `partial`.

Agents emit `exploration.stopped` trace events with the triggering rule.

---

## Cost-Aware Escalation

When a task is about to exceed budget, agents can choose:

1. **Downscope**: produce a partial result within budget, escalate gap via replan. (Most common.)
2. **Upgrade budget**: request from Supervisor; Supervisor checks workflow budget; if available, grants; if not, escalates to human.
3. **Downgrade mode**: if in deep, drop to standard for the remaining subtasks.
4. **Abort**: if upstream dependencies are failing and completing would waste more budget.

The choice is task-specific; default is downscope + escalate gap.

---

## Workflow Cost Caps

Every workflow carries a cost cap (`workflow.budget.max_cost_usd`). Cumulative cost across all tasks cannot exceed it without human approval.

At 50% of cap → Orchestrator notified.
At 80% → Supervisor triggered; remaining tasks auto-downgrade mode.
At 95% → new tasks paused; human approval required to continue.
At 100% → workflow forced to `partially_completed` or `failed` depending on completion state.

---

## Metrics

Tracked per workflow, per agent, per mode:

- `tokens_per_task_p50|p95|p99`
- `wall_seconds_per_task_p50|p95|p99`
- `cost_per_workflow_p50|p95|p99`
- `cost_per_task_type` (aggregated by objective class)
- `mode_distribution` (% tasks in each mode)
- `budget_overrun_rate` (% tasks hitting 80% warning)
- `budget_exhaustion_rate` (% tasks hitting 100%)
- `cheap_path_selection_rate` vs `expensive_path` per agent
- `prompt_cache_hit_rate`

---

## Policies in Conflict

When priority and mode prescribe different things:
- Priority wins for deadline/SLA.
- Mode wins for depth/quality.
- If contradictory → priority: critical forces mode: critical; else Supervisor escalates to human.

Example: priority=high but mode=fast on a complex task → Supervisor notices impossibility (high priority should get deep consideration but budget is fast); emits `policy-conflict-mode-vs-priority` and either upgrades mode or re-declares priority.

---

## Summary

- Modes are enforceable behaviors, not suggestions.
- Every agent adapts Process steps per mode.
- Budget is observed at 80% (warning), 100% (exhaustion).
- Prompt caching default for all > 1024-token system prompts.
- Model selection by mode maximizes quality per cost.
- Stopping rules in deep mode prevent runaway exploration.
- Cost caps at the workflow level prevent runaway cost.

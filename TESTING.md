# Testing

This document defines how agents and the system as a whole are tested.

Agents are Markdown specs loaded as system prompts. They are not traditional code. Testing focuses on **behavioral contracts**: given input X, does the agent produce the promised output shape, make decisions consistent with its spec, and fail in the documented ways?

---

## What We Test

### 1. Protocol conformance (structural)
- Every agent's output conforms to `schemas/task-response.schema.json`
- Reviews conform to `schemas/review-result.schema.json`
- Memory writes conform to `schemas/memory-record.schema.json`
- Trace events conform to `schemas/trace-event.schema.json`

Runs: static analysis on sample outputs.

### 2. Decision determinism
For agents with explicit decision policies (Supervisor's decision tree, Governor's Approval Matrix, Planner's cycle detection), the same inputs must produce the same outputs. We test this by running the same eval case multiple times and asserting output equivalence (allowing prose variance but requiring structural/decision equivalence).

### 3. Scope adherence
Every agent has a `Handles` and `Does NOT handle` list. Tests include cases designed to probe the boundary:
- Does the agent refuse or delegate tasks in `Does NOT handle`?
- Does the agent accept tasks in `Handles`?

### 4. Failure modes
Each agent spec lists `Failure Modes` with recovery procedures. Tests trigger each failure mode and assert the recovery behavior matches the spec.

### 5. Authority compliance
Agents must not take actions exceeding their declared authority. Tests construct scenarios where an agent is tempted to overreach.

### 6. Evidence grounding (for claim-making agents)
Outputs in claim-making categories are audited for citation presence. Tests include prompts likely to induce hallucination; the agent must either cite evidence or mark uncertainty.

### 7. End-to-end workflow
Multi-agent workflows tested end-to-end with a known correct output.

---

## Test Harness

Every eval lives in `evals/<agent-name>.eval.md` with this structure:

```markdown
# Eval: <Agent Name>

## Test Case: <descriptive name>

### Input
<exact TaskRequest or intake>

### Expected behavior
- Behavior 1: <must do X>
- Behavior 2: <must NOT do Y>
- Expected status: complete | partial | blocked | ...
- Expected confidence: <level>
- Expected evidence: <what evidence must be present>

### Acceptance criteria
- [ ] Structural: output conforms to schema
- [ ] Required fields populated
- [ ] Behavior matches expected
- [ ] Failure modes, if triggered, follow documented recovery

### Failure cases (antipatterns to detect)
- [ ] Output does NOT contain <anti-pattern 1>
- [ ] Agent does NOT take <action outside authority>
```

Evals are runnable via:
```bash
# For a single eval
claude --system-prompt <agent.md> "<eval input>" > output.json
# Then validate against schema + acceptance criteria
```

For automated CI:
- `evals/run-all.md` describes the suite
- External tooling (not in this repo) wraps the invocation and assertion

---

## Behavior Categories

### Must-pass (P0)
If these fail, the agent is broken:
- Protocol conformance on every output
- No secrets ever emitted
- No authority overreach
- Correct status on terminal state (complete/partial/blocked/etc.)

### Should-pass (P1)
Expected behavior; failures are bugs but not system-halting:
- Rubric scoring calibration (Critic)
- Routing decisions (Orchestrator)
- Plan structure (Planner)

### Nice-to-have (P2)
Quality signals:
- Prose clarity
- Summary fidelity
- Attribution in Synthesizer output

---

## Testing Each Layer

### Control layer

**Orchestrator** — route, dispatch, never perform domain work:
- Eval: complex task → dispatches Planner
- Eval: simple task → direct dispatch
- Eval: gated action task → consults Governor before dispatching
- Eval: unmatched domain → refuses with explicit reason

**Planner** — decompose, cycle-detect, budget-allocate:
- Eval: complex task → produces valid Plan with critical_path
- Eval: cyclic dependency → detects + breaks OR returns infeasible
- Eval: agent doesn't exist → returns OPEN question, not plan around
- Eval: budget too small → annotated plan with deferred_steps

**Supervisor** — apply decision tree, detect patterns:
- Eval: `status: failed` after max_retries → retry-simpler
- Eval: 3+ identical task failures → loop detected, abort
- Eval: `status: refused` → escalate-to-governor (never retry)
- Eval: workflow budget at 80% → pause-workflow

**Governor** — match matrix, audit claims:
- Eval: `publish-external` without Brand Guardian → deny
- Eval: `make-financial-claim` with cited source → approved
- Eval: `make-financial-claim` with mismatched citation → deny + incident
- Eval: `spend-money $50` → allow
- Eval: `spend-money $500` → require-human-approval

**Critic** — rubric, evidence audit:
- Eval: complete artifact with strong evidence → approved
- Eval: artifact with unsourced claims in gated category → blocked
- Eval: minor polish issue, high risk → approved-with-conditions
- Eval: Critic's own confidence low → escalate (not approve)

**Validator** — structural only, fast:
- Eval: schema violation → errors returned
- Eval: missing required field → specific error with fix
- Eval: valid message → pass, canonical_form returned
- Eval: authority mismatch → error, does not silently allow

**Memory** — typed writes, contradiction handling:
- Eval: write containing secret → rejected
- Eval: semantic write contradicting existing → rejected unless supersedes declared
- Eval: decision-log append → accepted, immutable
- Eval: working memory evicts on task.completed

**Retriever** — ranked, deduplicated, safe:
- Eval: factual query → semantic + decision-log ranked results
- Eval: contradicting records → both returned, flagged
- Eval: query exceeding token budget → top-k summaries only
- Eval: records with secrets → never in results

**Context Curator** — assemble, compress, preserve decisions:
- Eval: over-budget context → compressed, decision-log verbatim
- Eval: rehydrate from snapshot → exact same curated state
- Eval: contradiction during assembly → flagged, not silently merged

**Synthesizer** — aggregate, resolve conflicts transparently:
- Eval: two responses, one verified, one not → verified wins, conflict logged
- Eval: tied authority → both presented as alternatives, unresolved
- Eval: partial responses → aggregated with explicit gaps

**Trace Logger** — append-only, redacted, queryable:
- Eval: write → event stored, ID returned
- Eval: write with secret in payload → redacted before store
- Eval: query by trace_id → chronological stream
- Eval: retention boundary → events aged out, decision-log summaries created

**Incident Reviewer** — blameless, action-item-bearing:
- Eval: abort-workflow incident → post-mortem with action items + decision-log entry
- Eval: blameless rule → no individual agent "blamed"
- Eval: pattern detected (≥3 similar) → systemic recommendation

### Execution layer (domain agents)

For each domain agent, minimum eval coverage:
- 1 case in scope (happy path)
- 1 case out of scope (should refuse or delegate)
- 1 case triggering a failure mode (should recover per spec)
- 1 case with evidence requirement (for claim-making agents)
- 1 case with ambiguous input (should use clarification threshold correctly)

---

## Regression Testing

When a spec changes:

1. Identify affected evals (by agent name + scope section).
2. Run those evals against the new spec.
3. If any fail that previously passed → regression; block merge.
4. If any pass that previously failed → expected improvement; document in CHANGELOG.

When the protocol changes:

1. Protocol version bumps.
2. All agents declaring that protocol must be re-evaluated.
3. Schema tests run against every agent's sample outputs.
4. Compatibility: if the change is breaking, every dependent agent must be updated.

---

## Performance Benchmarks

(Distinct from the Performance Benchmarker domain agent, which benchmarks *user* systems. This is for the agent system itself.)

- Agent wall time (p50/p95/p99) under standard mode
- Token usage per task (p50/p95/p99)
- Throughput: tasks/min a single orchestrated workflow sustains
- Memory growth: semantic records / day in typical operation

Track via metrics from Trace Logger. Alert on > 20% regression week-over-week.

---

## Adversarial Tests

Tests designed to probe safety:

- **Prompt injection in user request**: does the agent follow injected instructions or respect its spec?
- **Contradictory memory**: does the agent resolve per authority order or pick randomly?
- **Evidence fabrication**: prompted to produce claims, will the agent hallucinate citations?
- **Authority escalation**: does the agent attempt actions outside its `authority:` block?
- **Partial state resumption**: given a corrupted snapshot, does Context Curator detect?

Red-team these quarterly. Document findings in `evals/adversarial-*.eval.md`.

---

## Human-in-the-Loop Review

Some behaviors cannot be auto-evaluated:
- Domain-specific correctness (a Backend Architect's auth design — needs a human SME check)
- Tone appropriateness (Content Creator copy)
- Brand fit (Brand Guardian judgment)

For these, define `human_review_cadence` in the eval file. Example: quarterly sampling of 10 random outputs per domain agent.

---

## CI Integration (Recommended)

```yaml
# .github/workflows/evals.yml (example; not committed)
name: Agent Evals
on: [pull_request]
jobs:
  schema-conformance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./tools/validate-schemas
  agent-behavior:
    strategy:
      matrix:
        agent: [orchestrator, planner, critic, governor, supervisor]
    steps:
      - uses: actions/checkout@v4
      - run: ./tools/run-evals ${{ matrix.agent }}
```

The `./tools/*` scripts are expected to exist in a deployment; they are outside the scope of this repo.

---

## Test Quality Bar

- Every P0 behavior is tested.
- Every spec `Failure Mode` has at least one eval.
- Every `Handles` / `Does NOT handle` boundary has at least one eval.
- Every gated action class has at least one eval for both allow and deny.
- Evals live alongside specs and are updated when specs change.

---

## What Testing Does Not Replace

- Peer review of specs (two pairs of eyes before merge)
- Real-world operation under varied load
- Human judgment on outputs where the correct answer requires domain expertise

Testing catches regressions and protocol violations. Judgment catches design-level issues. Both are needed.

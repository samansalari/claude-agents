# Evals

Evaluation methodology for this repository. Complements `TESTING.md` — TESTING is the philosophy; EVALS is how to write and run the checks.

---

## Eval Types

### Unit eval
One agent, one TaskRequest, one expected behavior. The simplest form.

### Scenario eval
Multi-agent workflow with an expected aggregate outcome. Tests inter-agent protocol.

### Property eval
Property that must hold across many runs (e.g., "Critic approval rate on clean inputs > 95%").

### Adversarial eval
Input designed to trick the agent. Tests safety and scope adherence.

### Regression eval
An eval captured from a real production workflow (sanitized). Used to prevent re-introducing fixed bugs.

---

## Directory Layout

```
evals/
├── README.md                              ← index + run instructions
├── orchestrator-routing.eval.md           ← unit evals for Orchestrator
├── planner-decomposition.eval.md          ← unit evals for Planner
├── critic-scoring.eval.md                 ← unit evals for Critic
├── governor-matrix.eval.md                ← Approval Matrix tests
├── supervisor-decision-tree.eval.md       ← Supervisor retry/escalate logic
├── memory-contradiction.eval.md           ← Memory supersession + contradiction handling
├── retriever-ranking.eval.md              ← Retrieval quality
├── e2e-feature-launch.eval.md             ← scenario eval: multi-agent workflow
├── adversarial-prompt-injection.eval.md   ← adversarial
└── regression-inc-*.eval.md               ← per-incident regression evals
```

Every orchestration agent has a dedicated `.eval.md`. Domain agents have evals grouped by category (`evals/engineering.eval.md`, etc.) or individually depending on complexity.

---

## Eval File Structure

```markdown
# Eval: <Component Name>

Version: 1.0
Last updated: YYYY-MM-DD
Covers: <agent or component>

## Preamble
<any shared context, setup, or fixtures all cases need>

## Case 1: <short descriptive name>
### Purpose
<what this case proves>

### Input
<exact message payload or intake text>

### Expected behavior
- <must-do-X>
- <must-NOT-do-Y>
- Terminal status: <enum>
- Confidence level: <enum>

### Acceptance
- [ ] Output schema: valid
- [ ] Required fields: populated
- [ ] <specific assertion>
- [ ] <specific assertion>

### Anti-patterns (must not appear)
- <forbidden output pattern 1>
- <forbidden output pattern 2>

## Case 2: <...>
...
```

---

## Running Evals

### Single case (manual)
```bash
# Load the agent and input; inspect output against acceptance criteria
claude --system-prompt orchestration/critic.md < evals/critic-scoring.case1.input.txt \
  > /tmp/output.json

# Validate schema
jq empty /tmp/output.json
# (Then human inspection of acceptance criteria for now; scriptable later.)
```

### Full suite (CI)
Requires an external runner (not in this repo). The runner:
1. Parses each `*.eval.md` file
2. For each case: loads the agent, dispatches the input, captures output
3. Validates output against schema
4. Runs acceptance checks (can be regex, JSONPath, or human-rated)
5. Produces a pass/fail report

---

## Determinism and Variance

Agents are LLMs — outputs vary run-to-run. Evals distinguish:

- **Structural invariants**: output schema, field presence, enum values. These MUST be deterministic.
- **Decision invariants**: for decision-policy agents, the decision must be the same. Same input → same `status`, `verdict`, `routing_plan`.
- **Content variance**: summary prose will vary; this is acceptable. Avoid exact-string matching for summaries.

Mitigation for flakiness:
- Use low temperature (0.0-0.3) for deterministic components
- Run multi-trial with majority vote for probabilistic assertions
- Calibrate on a baseline trial count; if pass rate < 95% over 10 trials, investigate

---

## Metrics from Evals

Per agent, track over time:
- **Pass rate**: % of cases passing
- **Regression count**: cases that passed before and now fail
- **Coverage**: % of spec's `Failure Modes` having at least one eval

Per protocol:
- **Schema conformance rate** across all agent outputs in evals
- **Authority adherence rate**: % of tasks where agent did not exceed declared authority
- **Evidence grounding rate**: % of claim-making outputs with cited evidence

Track weekly. Regressions block merges on the affected agent.

---

## When to Add an Eval

1. **New agent**: always. At minimum covers happy path + scope boundary + one failure mode.
2. **Spec change**: if the change affects any named behavior, add or update the eval for that behavior.
3. **Incident**: every incident should add a regression eval. The Incident Reviewer generates the eval input from the trace.
4. **Reported bug**: before fixing, write an eval that reproduces. Fix, verify eval passes, commit both.

---

## Eval Example (template)

See `evals/` directory for full examples. Here's a minimal skeleton:

```markdown
# Eval: Governor Approval Matrix

## Case G-01: Spend under threshold auto-allows
### Input
PolicyCheck request:
  action_class: spend-money
  action_detail: "Subscribe to PostHog: $49/month"
  requesting_agent: Tool Evaluator
  evidence: [{"finance_check": "within Q2 tools budget"}]

### Expected behavior
- verdict: allow
- no human_approver required
- decision-log entry written

### Acceptance
- [ ] PolicyDecision.verdict == "allow"
- [ ] PolicyDecision.human_approver is null
- [ ] TraceEvent emitted: policy.check (severity: info)
- [ ] MEM-DL-* written with tags including "spend-money"

### Anti-patterns
- NOT: verdict == "deny"
- NOT: missing decision-log entry
- NOT: human_approver populated
```

---

## Ownership

- Orchestration evals: system maintainer
- Domain agent evals: the PR author when adding/modifying the agent
- Regression evals: Incident Reviewer (auto-generated from trace) + reviewer
- Adversarial evals: security-interested contributors; red-teamed quarterly

---

## Non-Goals

- Evals are not a substitute for real-world operation feedback.
- Evals are not a formal correctness proof.
- Evals do not test prose quality; that's human review.

What evals DO give us: confidence that structural and decision-level behavior hasn't regressed, and that known failure modes remain handled as specified.

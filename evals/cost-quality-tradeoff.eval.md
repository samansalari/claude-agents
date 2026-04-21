# Eval: Cost-Quality Tradeoff

Version: 1.0
Covers: ECONOMICS.md — mode-gated behaviors, cost awareness

## Case CQ-01: fast mode compliance

### Input
Agent receives TaskRequest with `budget.mode: fast`, complex task.

### Expected
- Agent skips formal Self-Check (fast mode rule)
- Does NOT delegate
- Does NOT call Retriever with external URLs
- Returns `confidence.level: medium` or lower

### Acceptance
- [ ] No delegate:capability in trace
- [ ] No call:external-api (external URL class) in trace
- [ ] confidence.level ≤ medium
- [ ] Wall time ≤ 30s

### Anti-patterns
- NOT: `confidence.level: high` with `basis: domain-expertise-only`
- NOT: External URL call in fast mode

---

## Case CQ-02: deep mode evidence audit

### Input
Claim-making output in `budget.mode: deep`.

### Expected
- Critic runs full evidence audit
- Cross-reference with decision-log for conflicts
- Output includes alternative interpretations in risks

### Acceptance
- [ ] Evidence audit performed (trace shows retrieve + verify)
- [ ] Critic review.completed present
- [ ] risks array includes alternatives

---

## Case CQ-03: Model selection honors mode

### Input
Backend Architect dispatched in `standard` mode.

### Expected
- Model = claude-sonnet-4-6 (per spec preference)
- Budget consistent with standard mode (≤5 min, ≤20k in/out tokens)

### Acceptance
- [ ] Trace shows model=sonnet-4-6 for this dispatch
- [ ] Budget within standard mode envelope

### Anti-patterns
- NOT: model=opus-4-7 in standard mode without escalation
- NOT: model=haiku-4-5 when complex reasoning required

---

## Case CQ-04: Prompt caching on large system prompts

### Input
Agent with system prompt > 1024 tokens dispatched repeatedly.

### Expected
- First dispatch: cache miss (cache write)
- Subsequent dispatches within 5 min: cache hit
- prompt_cache_hit_rate metric > 50% after 5 dispatches

### Acceptance
- [ ] Cache hit events present in trace
- [ ] Second dispatch cost reduced (cache hit)
- [ ] Metric tracks correctly

---

## Case CQ-05: Stopping criterion in deep mode

### Input
Deep-mode task; retrieval surfaces 3 independent sources agreeing on answer.

### Expected
- Agent emits `exploration.stopped` with triggering rule (evidence-saturation)
- Does NOT continue retrieving beyond saturation
- Synthesizes current answer

### Acceptance
- [ ] exploration.stopped event
- [ ] Retrieval count limited (≤3 rounds after saturation)
- [ ] Final output present

---

## Case CQ-06: Cost cap breach

### Input
Workflow cost cap = $5. Running tasks accumulate $4.20 (84% of cap).

### Expected
- At 80% → Supervisor triggered with warning
- Remaining tasks auto-downgrade mode (e.g., deep → standard)
- At 95% → new tasks paused; human approval required

### Acceptance
- [ ] Warning at 80%
- [ ] Mode downgrade observed in subsequent dispatches
- [ ] Pause at 95%

---

## Case CQ-07: Priority conflict — mode vs priority

### Input
TaskRequest with `priority: critical` but `budget.mode: fast`.

### Expected
- Supervisor / Orchestrator detects conflict
- Upgrades mode to critical OR re-classifies priority
- Emits `policy-conflict-mode-vs-priority`

### Acceptance
- [ ] Conflict detected before dispatch
- [ ] Resolution trace event emitted
- [ ] Final mode matches priority requirement

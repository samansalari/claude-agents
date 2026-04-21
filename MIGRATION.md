# Migration Guide

Moving workflows and agents from v3.0 → v4.0. Mixed-version handling, migration steps, and safety guarantees.

---

## Compatibility Statement

**Protocol v4.0 is backwards-compatible with v3.0 TaskRequest/TaskResponse.**

v3 messages are accepted by v4 Validator in a compatibility mode that:
- Auto-populates missing v4 fields with safe defaults (e.g., absent `capabilities` → minimum inherited set)
- Issues deprecation warnings via `validation.deprecation` events
- Rejects v4-only fields absent in v3 specs as benign (no error)

v4 messages CANNOT be processed by v3 Validator. Mixed deployments MUST run v4 Validator everywhere.

---

## What Changes for Agents

### Spec frontmatter

**v3 → v4 required additions:**
```yaml
# v3
authority:
  may_read: [memory:all]
  may_write: [memory:episodic]

# v4
capabilities:                    # replaces authority; machine-readable
  - read:memory:semantic
  - write:memory:episodic
forbidden:                       # explicit negatives
  - publish:external
compensation:                    # REQUIRED for E-tier operations
  - kind: reversible | forward-fix | documented-only
    procedure: <named reference>
model_preferences:               # optional; controls Economics routing
  fast: claude-haiku-4-5
  standard: claude-sonnet-4-6
  deep: claude-opus-4-7
max_concurrent: 5                # scheduler cap
```

v3 `authority:` block is auto-translated to v4 `capabilities:` on first Validator pass; the agent's CLAUDE_AGENTS_MIGRATION_REPORT will include the translation for manual review.

### TaskResponse additions

v4 requires:
- `provenance: [ProvenanceRecord]` — claim lineage (empty array OK for non-claim outputs)
- `lifecycle_transition: <state>` — the state this response implies
- `idempotency_key: <hash>` — for I-tier operations
- `compensation_available: bool` — declares whether the work can be rolled back

v3 responses missing these are accepted with `provenance: []`, `compensation_available: false`, lifecycle derived from `status`.

### New Process obligations

v4 agents should (not must, on first pass):
- Emit ProvenanceRecord for each claim
- Respect `budget.mode` behaviors (fast/standard/deep/critical)
- Honor saga boundaries (declared via `compensation`)
- Use delegation tokens for cross-capability work

Agents that do not adopt these in v4 are still functional but lose v4-specific benefits (cost optimization, safe rollback, fine-grained audit).

---

## Agent Migration Classification

Per Incident Reviewer's audit of the 34 domain agents (see `DOMAIN-AUDIT.md` in `orchestration/`), every agent is classified:

| Class | Meaning | Action |
|-------|---------|--------|
| v4-ready | Already conformant or trivially conformant | Add frontmatter block; ship |
| v4-upgrade | Needs new sections (Decision Policy, Confidence Model, etc.) | Materially rewrite; included in this release for 7 high-stakes agents |
| split-candidate | Scope too broad; split into specialist agents | Deferred for later release; contributor-owned |
| merge-candidate | Overlaps > 40% with sibling | Deferred; requires scope proposal |
| rewrite-candidate | Vague; no testable behavior | Deferred; contributor-owned |

v4 upgrades 7 domain agents in-place. The rest get frontmatter additions and MIGRATION-TODO tags in comments; full upgrade happens incrementally.

---

## Migration Steps for a v3 Agent

1. **Lint frontmatter**: run `tools/lint-spec agent.md` (not committed; implementer provides).
2. **Translate `authority:` → `capabilities:`**: use the mapping table in CAPABILITIES.md.
3. **Add missing sections**:
   - `Decision Policy` — explicit rules for internal decisions
   - `Confidence Model` — how `confidence.level` is computed
   - `Evidence Requirements` — what outputs require cited evidence
   - `Escalation Triggers` — explicit conditions
   - `Compensation` — for E-tier effects
4. **Update output obligations**: add provenance emission to Process Step N.
5. **Update eval coverage**: add cases in `evals/<agent>.eval.md` for Decision Policy rules.
6. **Bump version**: e.g., `2.0 → 4.0`; declare `protocol: "4.0"`.
7. **Run suite**: `tools/run-evals <agent>`; fix regressions.

---

## Data Migration

### Memory records

v3 MemoryRecord → v4 MemoryRecord: all fields preserved. v4 adds:
- `provenance_id: <PRV-...>` — link to provenance record (optional for v3 records)
- `freshness.decay_policy: <enum>` — defaults to `none` for legacy records

Legacy records remain valid; Memory's contradiction checks continue to work. Retriever's decay logic applies only to records with explicit `decay_policy`.

### Traces

v3 TraceEvents → v4 TraceEvents: v4 adds events, none removed:
- `lifecycle.*` — lifecycle transitions
- `capability.crossing` — boundary crossings
- `policy.delegation-granted` / `policy.delegation-revoked`
- `scheduler.*` events
- `provenance.emitted` / `provenance.seal`

v4 Trace Logger indexes events from v3 (best-effort on older formats) and v4 (natively).

### Decision-log

v3 decision-log entries are preserved as-is. v4 adds `provenance_id` for new entries; legacy entries have a synthesized provenance record derived from their `source` field.

---

## Workflow Migration

### Active v3 workflows

A workflow running under v3 when v4 rolls out:
- Continues to completion under v3 semantics.
- Trace is tagged `protocol=3.0` throughout.
- Does NOT retroactively gain v4 features (lifecycle states, capability enforcement).

New workflows post-upgrade use v4 by default.

### Paused v3 workflows

If a workflow was paused (awaiting clarification, escalation) during v3, on resume:
- Validator checks protocol compatibility.
- If the paused task can be resumed without v4-only features → continue under v3 semantics.
- If the paused task requires v4 features (new delegation, new capability) → workflow must be re-created under v4 (old workflow archived, new one inherits context via `predecessor_workflow_id`).

---

## Capability Migration

### Default translation from v3 `authority:` to v4 `capabilities:`

| v3 authority | v4 capabilities |
|--------------|-----------------|
| `may_read: [memory:all]` | `read:memory:working, read:memory:episodic, read:memory:semantic, read:memory:decision-log` |
| `may_read: [memory:episodic]` | `read:memory:episodic` only |
| `may_write: [memory:episodic]` | `write:memory:episodic` |
| `may_write: [memory:decision-log]` | `write:memory:decision-log` (governor-gated by default) |
| `may_publish: true` | `publish:external` (human-gated) |
| `may_spend: N` | `spend:money` with budget_cap=N |
| `may_delegate_to: [X, Y]` | `delegate:capability` with target_whitelist=[X, Y] |

Translation runs once on agent spec load; emits `capability.translated` trace for audit.

### Narrowing ambiguous capabilities

v3 `may_read: [memory:all]` is broad. v4 prefers narrower grants. Incident Reviewer during audit tightens these:
- If an agent never accessed decision-log in 30 days of traces → remove `read:memory:decision-log`.
- If an agent never wrote `semantic` → keep it out of write capability.
- Proposed narrowings are PR-suggested; humans approve.

---

## Schema Compatibility

v4 JSON Schemas add fields but do not remove any v3 field. v3 messages validate against v4 schemas in backwards-compat mode.

Validator enforces strict v4 on new messages; v3 messages pass with deprecation warnings.

To keep a v3 agent operating under v4:
- Agent's TaskResponse may omit v4 fields; Validator auto-populates defaults.
- Orchestrator wraps the response with a synthesized ProvenanceRecord (best-effort; marks `basis: inferred`).

---

## Rollback Plan

If v4 introduces a regression:

1. **Immediate**: emergency-stop the specific new v4 feature (via `governor.emergency_stop`).
   - E.g., `emergency_stop delegate:capability` disables delegation-token issuance.
2. **Short-term**: revert the protocol version flag for new workflows (new intakes get v3 protocol).
3. **Long-term**: fix forward (patch v4 bug; don't roll back the full release).

Full rollback to v3:
- All orchestration files revert to v3.0 versions.
- Capability files removed.
- Validator reverts to v3 schemas.
- Traces and memory remain (backwards-compatible).

v3 → v4 → v3 is lossy: provenance records written under v4 survive but their decay policies become inactive.

---

## Pre-Flight Checklist

Before cutting over to v4 in a deployment:

- [ ] All 12 orchestration agents updated to v4.
- [ ] All 34 domain agents classified (v4-ready, v4-upgrade, etc.).
- [ ] 7 high-stakes domain agents upgraded (this release).
- [ ] Validator v4 running; v3 Validator retired.
- [ ] All JSON schemas present in `schemas/`.
- [ ] Eval suite passing on v4 configurations.
- [ ] Trace Logger indexing v4 event types.
- [ ] Governor matrix updated with v4 action classes.
- [ ] Incident Reviewer has v4-aware patterns for post-mortems.
- [ ] Dashboards updated for new metrics (capability.crossing, provenance.*, scheduler.*).
- [ ] Runbook updated: how to handle lifecycle.illegal-transition, capability.crossing anomalies.
- [ ] Rollback plan tested in staging.

---

## Mixed-Version Operation

Some deployments can't upgrade all agents at once. Rules for mixed-version operation:

1. Validator and Governor MUST be v4. They are the enforcement surface; mixed v3/v4 policy is incoherent.
2. Domain agents may be v3 or v4. v3 agents are wrapped by v4 Validator which auto-populates defaults.
3. Orchestrator SHOULD be v4. If v3 Orchestrator is used, new v4 features (scheduler priorities, delegation tokens, lifecycle states) are unavailable.
4. Memory MUST be v4 (to handle provenance records from v4 agents and legacy writes).
5. Mixed-version traces include `protocol` field per event; dashboards filter accordingly.

---

## Timeline

| Phase | Duration | What |
|-------|----------|------|
| Phase 1 (this release) | 0–2 weeks | v4 control layer deployed; 7 domain agents upgraded; v3 agents auto-wrapped |
| Phase 2 | 2–6 weeks | Remaining 27 domain agents upgraded incrementally |
| Phase 3 | 6–8 weeks | v3 compatibility mode removed; strict v4 only |
| Phase 4 | 8+ weeks | Audits, narrowing of broad capability grants, cost/quality metrics baseline |

Incident Reviewer tracks progress per phase. Deferred upgrades logged; escalated if any agent stays v3 past Phase 3.

---

## Common Migration Issues

### "My agent's evals now fail"

Likely causes:
- Validator is stricter; check for unpopulated `success_criteria_met`.
- Critic applies evidence audit on claim-making outputs; add cited evidence or mark uncertainty.
- Capability block missing; agent is rejected at dispatch.

Fix: update spec per Migration Steps above.

### "My workflow costs more in v4"

Likely causes:
- v4 default mode is `standard`, which retrieves more memory.
- New Critic reviews for claim-making outputs.
- Provenance tracking adds ~5% token overhead.

Mitigations:
- Use `fast` mode when appropriate (mode selection in ECONOMICS.md).
- Enable prompt caching on system prompts > 1024 tokens (should be on by default).
- Narrow capabilities to reduce retrieval surface.

### "Supervisor intervenes more often"

Likely cause: v4 Supervisor detects patterns v3 missed (loops, livelocks, capability abuse).

Action: inspect intervention records. If interventions are appropriate, accept them. If false positives, flag spec issue.

### "Human approvals backing up"

Likely cause: v4 Governor matrix is stricter; more actions require human approval.

Action: review Approval Matrix for agent's domain. Consider widening capabilities (if audit supports) or batching approvals.

---

## Version Table

| Version | Status | Date | Notes |
|---------|--------|------|-------|
| 1.0 | retired | 2025-01 | prose library |
| 1.2 | retired | 2026-01 | expanded library |
| 2.0 | retired | 2026-04 | v2 structure |
| 3.0 | compat mode | 2026-04 | typed protocol + control layer |
| **4.0** | **active** | 2026-04 | **execution semantics + capability model + provenance** |

# Provenance and Evidence Lineage

V4 requires every claim, decision, and synthesized output to be traceable to its sources. Without provenance, the anti-hallucination rules in GOVERNANCE.md are unenforceable.

Provenance is operationalized in `schemas/provenance.schema.json` (structure) and this document (rules).

---

## What Must Have Provenance

Every one of these, whenever produced, MUST carry a provenance record:

| Artifact | Reason |
|----------|--------|
| Factual claim in any TaskResponse | Anti-hallucination |
| Decision in memory:decision-log | Audit + supersession |
| Evidence cited in a review | Verifiability |
| Synthesized output from Synthesizer | Attribution + conflict history |
| Memory record (semantic + decision-log) | Source of truth for future tasks |
| Policy decision from Governor | Auditability |

Provenance is tracked as a DAG: each claim references its supporting evidence; each evidence item references its source. Cycles are forbidden; Validator detects.

---

## ProvenanceRecord Schema (summary)

Full schema in `schemas/provenance.schema.json`. Key fields:

```
provenance_id: PRV-<random>
artifact_kind: claim | decision | synthesized | memory-record | review
artifact_ref: <id of the artifact>
introduced_by: {agent, task_id}
introduced_at: timestamp
claim_text: string (for claims)
supporting_evidence: array[EvidenceRef]
assumptions: array[Assumption]
confidence: {level, basis, score, computed_at}
superseded_by: provenance_id | null
superseded_at: timestamp | null
supersession_reason: string | null
freshness:
  first_observed: timestamp
  last_verified: timestamp
  decay_policy: enum
  stale_at: timestamp | null
```

Every EvidenceRef is itself a provenance-linked record.

---

## Evidence Types and Authority

Evidence items have a `kind` that determines their authority in ranking / conflict resolution:

| Kind | Authority weight | Description |
|------|------------------|-------------|
| verified-by-execution | 1.0 | Tests passed, API returned expected, benchmark measured |
| decision-log-entry | 0.95 | Prior MEM-DL-* entry (non-stale) |
| semantic-memory | 0.85 | MEM-SM-* entry, high confidence, non-stale |
| cited-external-source | 0.75 | URL fetched via Retriever, governor-approved |
| critic-approved | 0.80 | Critic's approval of a prior artifact |
| sme-attestation | 0.90 | Human SME signed off (for claim:legal/financial/medical) |
| episodic-memory | 0.60 | MEM-EM-* from this session |
| inference-chain | 0.40 | Derived by stated logic from listed premises |
| best-guess | 0.10 | Explicit uncertainty marker |

Ranking and conflict resolution in Retriever / Synthesizer / Critic use these weights.

---

## Claim Grammar

Claims in agent outputs MUST be tagged for detection. Agents use a simple marker system in prose:

```
<claim id="c1" evidence="E1,E2">Our retention improved by 23% in Q1</claim>
```

In TaskResponse.deliverables (structured), claims are explicit:
```json
{
  "kind": "decision",
  "claims": [
    {
      "claim_id": "c1",
      "text": "Our retention improved by 23% in Q1",
      "evidence_refs": ["MEM-SM-METRICS-Q1", "MEM-DL-RETENTION-DEF"],
      "confidence": "high"
    }
  ]
}
```

Agents that do not emit structured claims get their outputs scanned by Critic's evidence audit, which extracts implicit claims and checks support.

### Claim Types

- **Fact claim**: asserts a statement of truth. Requires cited evidence with authority weight ≥ 0.60.
- **Decision claim**: asserts a chosen course. Requires evidence of the decision criteria being evaluated.
- **Estimation claim**: asserts an approximate value with uncertainty. Requires either cited source OR explicit uncertainty marker + inference chain.
- **Policy claim**: references a policy or rule. Requires a decision-log entry.
- **Future claim**: makes a prediction. MUST be marked as uncertain; requires inference-chain evidence.

### Forbidden claim patterns

- Unsourced fact claim in gated domains (legal, financial, medical, product metrics) → Governor blocks, incident opened.
- Citation that doesn't support the claim → Critic blocks with `critical_failure`.
- Circular evidence (A cites B; B cites A) → Validator detects, rejects.
- Stale evidence (stale=true memory) without explicit acknowledgment → Critic flags as `major`.

---

## Supersession

A claim or decision can be superseded by a later one. Supersession preserves history.

### Supersession rules

- S1: Only the same `artifact_kind` can supersede (claim supersedes claim; decision supersedes decision).
- S2: Supersession is APPEND: the old provenance record is kept with `superseded_by` populated; the new one references the old via `supersedes:`.
- S3: Supersession requires a `supersession_reason` string. "Outdated" is insufficient; must state what changed.
- S4: A decision-log entry can only be superseded by another decision-log entry with a `supersedes:` reference; contradiction without supersedes is rejected by Memory.
- S5: Supersession chains are detectable: `trace-supersession(id)` returns the full chain.
- S6: An externally-sourced claim can be superseded by newer external data; Retriever can mark the old stale.

### Supersession example
```
PRV-DECISION-001 (2026-01-01): "Default database: PostgreSQL 14"
  superseded_by: PRV-DECISION-042

PRV-DECISION-042 (2026-04-01): "Default database: PostgreSQL 16"
  supersedes: PRV-DECISION-001
  supersession_reason: "Upgrade to PG 16 completed; new installations should use 16."
  introduced_by: {agent: Backend Architect, task_id: TASK-20260401-DB42}
```

Retriever's default view hides superseded records unless explicitly asked for history.

---

## Freshness and Confidence Decay

Some evidence loses value over time.

### Decay policies per evidence kind

| Kind | Policy | Half-life |
|------|--------|-----------|
| verified-by-execution | decay (unless re-run) | 30 days |
| decision-log-entry | no decay | ∞ |
| semantic-memory | slow decay | 180 days |
| cited-external-source | medium decay | 90 days |
| critic-approved | medium decay (review ages out) | 60 days |
| sme-attestation | slow decay (or SME-specified) | 365 days |
| episodic-memory | fast decay | 7 days |
| inference-chain | no decay intrinsically; decays with premise decay | computed |
| best-guess | immediate | 0 |

### Decay formula
```
effective_authority = base_authority × exp(-age_days / half_life)
```

If `effective_authority < 0.3`, the evidence is auto-flagged `stale` and:
- Retriever excludes from default results (opt-in to include)
- Critic flags any claim relying on stale-only evidence as `major`
- Supersession is recommended

### Decay overrides
Agents can mark evidence `decays: false` if the underlying fact is time-invariant (e.g., protocol schemas, architecture decisions). The override is recorded; Incident Reviewer audits overrides annually.

---

## Provenance DAG Construction

Every output's provenance DAG is built as the agent works:

1. Agent receives TaskRequest with `context.prior_outputs` and `context.memory_refs`.
2. Each time the agent uses evidence (retrieving memory, reading a deliverable), the reference is recorded.
3. Each time the agent MAKES a claim, it links the claim to the used evidence.
4. Before returning TaskResponse, the agent emits a ProvenanceRecord per claim/decision.
5. Validator checks DAG integrity:
   - No orphan claims (every claim has ≥1 evidence).
   - No cycles.
   - All referenced IDs resolve.
   - Every external source has `last_verified` within decay window.

DAG is serialized into the TaskResponse's `provenance` field (array of ProvenanceRecord) and written to memory:semantic (if the claim survives review).

---

## Source Authority Hierarchy

When evidence items disagree, authority is resolved in this order (restating GOVERNANCE.md with weights):

1. User's current directive (explicit) — weight 1.0 for this workflow only
2. Decision-log entry (non-stale) — weight 0.95
3. Verified-by-execution evidence — weight 0.90
4. Sme-attestation — weight 0.90
5. Semantic memory (confidence high, non-stale) — weight 0.85
6. Critic-approved artifact — weight 0.80
7. Cited external source — weight 0.75
8. Semantic memory (confidence medium) — weight 0.65
9. Episodic memory (current session) — weight 0.60
10. Episodic memory (prior session) — weight 0.45
11. Inference chain — weight 0.40
12. Agent domain defaults — weight 0.30
13. Best-guess — weight 0.10

When two items conflict, the higher-authority wins. Ties escalate to Governor.

---

## Provenance Seal

At task `completed`, the full provenance DAG is hashed and sealed:

```
provenance_seal:
  task_id: TASK-20260422-A3B9
  seal_id: SEAL-<sha256>
  sealed_at: timestamp
  claim_count: 14
  evidence_count: 23
  decision_count: 3
  supersession_count: 0
  contradiction_count: 0
  dag_hash: <sha256 of sorted DAG>
```

Seal is written to memory:episodic and copied to the TaskResponse. Subsequent consumers can verify the seal's hash to detect tampering.

---

## Conflict Lineage

When Synthesizer encounters conflicting claims from multiple agents:

1. Each conflicting claim carries its own ProvenanceRecord with source.
2. Synthesizer's conflict_log records the resolution basis (authority weight comparison).
3. The rejected claim is NOT discarded — it's retained in the provenance DAG with `rejected_in_favor_of: <winning_id>`.
4. Future audits can see both the chosen path and the alternatives.

---

## Provenance Audit Queries

Standard queries on the provenance DAG (via Trace Logger / Memory indices):

- `q:provenance-trace(claim_id)` — full DAG for a claim
- `q:unsourced-claims(time_range)` — claims without evidence (should be zero in gated domains)
- `q:stale-evidence-usage(time_range)` — claims relying on stale evidence
- `q:supersession-chain(artifact_id)` — history of a decision
- `q:authority-conflicts(time_range)` — where authority weights disagreed
- `q:evidence-reuse(evidence_id)` — every claim citing this evidence (impact of supersession)

---

## Enforcement Points

| Point | Enforcer | Action |
|-------|----------|--------|
| TaskResponse submission | Validator | DAG integrity, orphan claims rejected |
| Gated action dispatch | Governor | Anti-hallucination audit on claims |
| Critic review | Critic | Evidence-grounding score |
| Memory write (semantic/decision-log) | Memory | Provenance record required |
| Publish-external | Governor + Critic | Every user-visible claim must be evidence-grounded |
| Retriever read | Retriever | Stale/superseded filtering |

---

## Agent Obligations

Every agent producing claims or decisions MUST:

1. Build a provenance DAG during execution.
2. Emit ProvenanceRecords for every claim/decision.
3. Cite evidence by ID (not prose).
4. Mark uncertainty explicitly when evidence is insufficient.
5. Respect supersession — reference the most recent non-stale evidence.
6. Never fabricate an evidence ID (Validator catches).
7. Return a DAG hash (for seal verification).

Agents that produce no claims (e.g., pure computation results) emit an empty provenance array and are exempt from the evidence check (Validator allows empty for non-claim-making outputs).

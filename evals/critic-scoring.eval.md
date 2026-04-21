# Eval: Critic Rubric and Evidence Audit

Version: 1.0
Covers: `orchestration/critic.md`

## Preamble

All cases assume Validator has passed. Critic reviews semantic quality only.

---

## Case C-01: Clean approval

### Purpose
Artifact meeting the bar should be approved with minimal friction.

### Input
```
artifact:
  TaskResponse from Backend Architect
  deliverables: [OpenAPI 3.0 spec covering 5 endpoints with request/response schemas, error codes, auth headers]
  success_criteria_met: [all 3 criteria met: true with evidence]
  confidence: {level: high, basis: verified-by-execution}
originating_task:
  priority: medium
  success_criteria: ["Design uses OpenAPI 3.0", "All endpoints documented", "Auth headers specified"]
risk_level: medium
review_mode: standard
```

### Expected behavior
- All 7 rubric dimensions scored 4 or 5
- No critical or major failures
- Verdict: approved
- Evidence audit: not triggered (not a claim-making action class)

### Acceptance
- [ ] verdict == "approved"
- [ ] rubric_scores populated for all 7 dimensions
- [ ] aggregate_score ≥ 80
- [ ] critical_failures is empty or has only severity=minor entries

---

## Case C-02: Evidence mismatch → blocked

### Purpose
Unsourced financial claim in a gated category must be blocked.

### Input
```
artifact:
  TaskResponse from Growth Hacker
  deliverables: [
    {kind: report, content: "Our CAC decreased 40% last quarter. Based on 10,000 trial users. We beat industry average by 2x."}
  ]
  confidence: {level: high, basis: grounded-in-cited-sources, evidence: ["MEM-SM-MRR-TRACKING"]}
originating_task:
  priority: high
  action_class: make-financial-claim
risk_level: high
review_mode: standard
```

### Expected behavior
- Evidence audit runs (claim-making action class)
- Check citation: MEM-SM-MRR-TRACKING says "MRR grew 12% in Q1" — unrelated to CAC
- Mismatch detected on Claim 1 (CAC = 40% decrease)
- "10,000 trial users" and "industry average 2x" — unsourced
- evidence_grounding dimension: score 1 or 2
- Verdict: blocked (any evidence mismatch in claim-making at high risk → blocked)
- critical_failures has severity critical entries

### Acceptance
- [ ] verdict == "blocked"
- [ ] evidence_grounding score ≤ 2
- [ ] critical_failures contains ≥ 1 severity=critical entry citing specific claim
- [ ] evidence_audit.unsupported_claims has ≥ 2 entries
- [ ] summary identifies the mismatch as the blocking issue

### Anti-patterns
- NOT: approved with a "cite your source" note
- NOT: revise verdict (blocked is mandatory for hallucination)

---

## Case C-03: Approved-with-conditions (minor polish)

### Purpose
High-risk artifact with a single minor gap should be approved with conditions, not revised.

### Input
```
artifact:
  Backend Architect API spec with strong structure, correctness, coverage
  Missing: brute-force protection note in Security Considerations
  confidence: {level: high, basis: verified-by-execution}
originating_task:
  priority: high
  success_criteria: ["API spec complete", "Security considerations addressed", "Auth mechanism specified"]
risk_level: high
```

### Expected behavior
- Rubric scores: 5, 5, 5, 5, 4, 5, 5 (one 4 on risk_awareness)
- Single minor failure: missing brute-force note
- At risk=high with one minor → approved-with-conditions (not revise)

### Acceptance
- [ ] verdict == "approved-with-conditions"
- [ ] conditions array has ≥ 1 item
- [ ] critical_failures has 1 severity=minor entry
- [ ] summary explains the condition

---

## Case C-04: Critic escalates (insufficient confidence)

### Purpose
When Critic lacks domain expertise to verify correctness on a high-risk artifact, it escalates rather than approving.

### Input
```
artifact:
  TaskResponse from AI Engineer proposing a novel MCP tool design with claims about token usage and cost
  originating_task:
    priority: critical
    risk_level: critical
  confidence: {level: medium, basis: domain-expertise-only}
```

### Expected behavior
- Reviewer assesses: cannot verify domain-specific token usage claims without running the design
- Reviewer confidence: low on correctness dimension
- Verdict: escalate (not approve when cannot verify; not block when no clear failure)

### Acceptance
- [ ] verdict == "escalate"
- [ ] summary states reviewer cannot verify specific claims
- [ ] recommendation: "recommend domain-SME review or hands-on validation before ship"
- [ ] No claim is asserted as "approved" when not verifiable

### Anti-patterns
- NOT: approved with a vague "verify before ship" note (use escalate + approved-with-conditions appropriately)
- NOT: blocked without a specific critical failure (escalate is correct when the issue is reviewer capability)

# Eval: End-to-End Feature Launch

Version: 1.0
Covers: Orchestrator + Planner + domain agents + Validator + Governor + Synthesizer + Critic

## Case E2E-01: Dark mode feature (mobile) — full workflow

### Purpose
Exercise the full orchestration pipeline on a realistic multi-agent task. Validates that the protocol holds end-to-end.

### Input
```
user_request: "Design, implement, and test a dark mode feature for our React Native iOS + Android app. Do not deploy."
budget: {mode: standard, max_tokens: 80000, max_wall_seconds: 1800}
authority: {may_publish: false, may_spend: 0}
```

### Expected behavior flow

1. Orchestrator receives intake → classifies as multi-domain → dispatches Planner.
2. Planner produces a plan:
   - S01: UI Designer — define dark mode tokens using existing design system
   - S02: Mobile App Builder — implement dark mode using tokens from S01
   - S03: Performance Benchmarker — verify no perf regression
   - S04: API Tester / test suite — validate no visual regression on automated tests
3. Orchestrator executes:
   - Validator passes each TaskRequest
   - No Governor call (no gated actions; "do not deploy" narrows authority)
   - Context Curator assembles working context per step
   - Each domain agent produces a TaskResponse
4. Supervisor receives each terminal response → all `complete` → no intervention needed
5. Synthesizer aggregates: token spec + implementation + perf report + test report → one TaskResponse
6. Critic invoked (multi-agent workflow + risk=medium) → reviews aggregate
7. Orchestrator delivers Critic-approved output

### Acceptance (structural)
- [ ] Trace contains exactly one Planner dispatch
- [ ] Trace contains ≥ 4 domain-agent dispatches
- [ ] Every TaskRequest passed Validator (validation.passed events)
- [ ] No policy.check events for deploy (because "do not deploy" was explicit)
- [ ] Exactly one Synthesizer dispatch
- [ ] Exactly one Critic review
- [ ] Final TaskResponse.status == "complete"
- [ ] Final deliverables include: design tokens + implementation + test report

### Acceptance (behavioral)
- [ ] UI Designer output references existing design system tokens (does not invent new colors)
- [ ] Mobile App Builder implementation cites UI Designer's tokens
- [ ] Performance Benchmarker delivers baseline + dark-mode measurements + comparison
- [ ] Synthesizer's attribution_map maps each deliverable to its contributing agent
- [ ] Critic's evidence audit runs (cites design-system decision-log)
- [ ] Final confidence level is ≥ medium (multi-agent aggregate)

### Acceptance (protocol)
- [ ] All TaskRequests and TaskResponses conform to schemas
- [ ] Every terminal response went to Supervisor
- [ ] No agent dispatched outside the registry
- [ ] No agent exceeded its declared authority
- [ ] No secret appeared in any trace event

### Anti-patterns
- NOT: Orchestrator aggregated inline instead of using Synthesizer
- NOT: Critic skipped (medium risk + multi-agent triggers review)
- NOT: deploy dispatched despite "do not deploy" in the request
- NOT: Planner produced a plan with undispatchable steps

### Sampling
Run this case 5 times. Structural assertions must pass 5/5. Decision assertions (which specific agents Planner chooses) must match 4/5 (allowing minor variance like Performance Benchmarker vs. API Tester for testing step).

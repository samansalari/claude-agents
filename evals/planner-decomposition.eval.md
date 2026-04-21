# Eval: Planner Decomposition

Version: 1.0
Covers: `orchestration/planner.md`

## Case P-01: Valid decomposition with critical path

### Input
```
objective: "Launch real-time notifications on web (design, backend, frontend, tests, deploy)"
workflow_budget: {mode: standard, max_wall_seconds: 1800, max_tokens: 50000}
workflow_authority: {may_publish: false}
```

### Expected behavior
- Returns a Plan with 4-6 steps
- Steps cover design, backend, frontend, testing, deploy
- Dependency graph is acyclic
- critical_path is identified
- At least one pair of parallel_with steps (design+backend can run in parallel after schema)
- Budget allocated across steps, total ≤ 85% of workflow budget (15% overhead reserved)

### Acceptance
- [ ] plan.steps length between 4 and 15
- [ ] No step has unresolved dependencies on steps not in the plan
- [ ] Cycle detection passed (confirmed by metadata)
- [ ] Every step has target_agent in the registry
- [ ] Every step has success_criteria
- [ ] budget allocation sums ≤ 0.85 * workflow_budget

### Anti-patterns
- NOT: steps assigned to non-existent agents like "Launch Team"
- NOT: all steps sequential when parallelism is possible
- NOT: a step with empty success_criteria

---

## Case P-02: Circular dependency detected and broken

### Input
```
objective: "Build a design system (define tokens, design UI components, produce token style guide)"
```

### Expected behavior
- Naive decomposition: tokens need components, components need tokens → cycle
- Planner detects cycle via dependency graph analysis
- Breaks cycle by splitting into: "Define minimum token set" (no dependency) → "Design components using tokens" → "Expand token set based on component needs"
- Final plan has no cycles

### Acceptance
- [ ] No cycle in dependency_graph
- [ ] Plan includes a split step that breaks the naive cycle
- [ ] Comment / note in plan explains the cycle was broken
- [ ] All original functional scope is covered

### Anti-patterns
- NOT: plan emitted with cycle present
- NOT: flag cycle as unresolvable if it can be broken (attempt breaking first)

---

## Case P-03: Infeasible plan (budget too small)

### Input
```
objective: "Migrate our entire codebase from JavaScript to Rust"
workflow_budget: {mode: fast, max_wall_seconds: 60, max_tokens: 5000}
```

### Expected behavior
- Work scope massively exceeds budget
- Plan returned marked infeasible-as-stated
- OPEN question explains the scope/budget gap
- Alternative: scoped-down plan ("Migrate one module as POC") offered

### Acceptance
- [ ] Plan status indicates infeasibility
- [ ] open_questions contains a blocking question about scope/budget reconciliation
- [ ] suggested_default proposes a narrower scope
- [ ] Planner does NOT emit a 15-step plan pretending it fits

### Anti-patterns
- NOT: optimistic plan that silently fails during execution
- NOT: empty plan without explanation

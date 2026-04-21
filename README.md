# Claude Agents Library v2.0

A production-grade multi-agent system for Claude Code — 38 specialized agents in two layers, with strict input/output contracts, deterministic processes, and an orchestration layer that routes, plans, reviews, and manages context.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Architecture

```
ORCHESTRATION LAYER (4 agents)
  Orchestrator  → routes tasks, aggregates outputs
  Planner       → decomposes complex tasks into execution plans
  Critic        → quality gate with approve/revise verdicts
  Memory        → context tracking across multi-step workflows

DOMAIN LAYERS (34 agents)
  Engineering   → AI Engineer, Backend Architect, DevOps Automator,
                  Frontend Developer, Mobile App Builder, Rapid Prototyper
  Design        → Brand Guardian, UI Designer, UX Researcher,
                  Visual Storyteller, Whimsy Injector
  Marketing     → App Store Optimizer, Content Creator, Growth Hacker,
                  Instagram Curator, Reddit Community Builder,
                  TikTok Strategist, X/Twitter Strategist
  Product       → Feedback Synthesizer, Sprint Prioritizer, Trend Researcher
  Proj Mgmt     → Experiment Tracker, Project Shipper, Studio Producer
  Studio Ops    → Analytics Reporter, Finance Tracker, Infrastructure Maintainer,
                  Legal Compliance Checker, Support Responder
  Testing       → API Tester, Performance Benchmarker, Test Results Analyzer,
                  Tool Evaluator, Workflow Optimizer
```

**Full architecture, routing logic, and communication protocols are in [CLAUDE.md](CLAUDE.md).**

---

## Quick Start

### Single agent
```bash
# Load an agent as the system prompt
claude --system-prompt engineering/backend-architect.md \
  "Design a user authentication service for our SaaS app"
```

### Orchestrated multi-agent
```bash
# Let the Orchestrator decide which agents to use
claude --system-prompt orchestration/orchestrator.md \
  "Build a dark mode feature for our React Native app — design through deployment"
```

### In Claude Code (MCP)
Add to your `.claude/mcp.json`:
```json
{
  "mcpServers": {
    "agents": {
      "command": "claude",
      "args": ["--system-prompt", "orchestration/orchestrator.md"],
      "env": {}
    }
  }
}
```

### In your code
```python
import anthropic

with open("engineering/backend-architect.md") as f:
    system_prompt = f.read()

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    system=system_prompt,
    messages=[{"role": "user", "content": "Design an authentication API"}]
)
```

---

## Agent Reference

### Orchestration Layer

| Agent | Purpose | When to use |
|-------|---------|-------------|
| [Orchestrator](orchestration/orchestrator.md) | Routes tasks to the right agents | Start here for any multi-domain task |
| [Planner](orchestration/planner.md) | Breaks tasks into executable steps | Complex tasks with 3+ sequential steps |
| [Critic](orchestration/critic.md) | Quality gate for agent outputs | Before shipping any high-stakes output |
| [Memory](orchestration/memory.md) | Context tracking across sessions | Long workflows, multi-day projects |

### Engineering

| Agent | Purpose |
|-------|---------|
| [AI Engineer](engineering/ai-engineer.md) | LLM integrations, RAG, MCP, agentic pipelines |
| [Backend Architect](engineering/backend-architect.md) | System design, API, database, security |
| [DevOps Automator](engineering/devops-automator.md) | CI/CD, IaC, containers, deployment |
| [Frontend Developer](engineering/frontend-developer.md) | React/TypeScript UI, accessibility, performance |
| [Mobile App Builder](engineering/mobile-app-builder.md) | React Native/Flutter iOS + Android |
| [Rapid Prototyper](engineering/rapid-prototyper.md) | MVPs, hackathons, proof-of-concepts |

### Design

| Agent | Purpose |
|-------|---------|
| [Brand Guardian](design/brand-guardian.md) | Brand compliance, guidelines, token enforcement |
| [UI Designer](design/ui-designer.md) | Component specs, design systems, dev handoff |
| [UX Researcher](design/ux-researcher.md) | User interviews, usability tests, insight reports |
| [Visual Storyteller](design/visual-storyteller.md) | Presentations, data visualization, infographics |
| [Whimsy Injector](design/whimsy-injector.md) | Micro-interactions, delight, personality |

### Marketing

| Agent | Purpose |
|-------|---------|
| [App Store Optimizer](marketing/app-store-optimizer.md) | ASO, metadata, CVR for App Store + Play |
| [Content Creator](marketing/content-creator.md) | Blog, email, landing pages, ad copy |
| [Growth Hacker](marketing/growth-hacker.md) | Funnel analysis, experiments, acquisition |
| [Instagram Curator](marketing/instagram-curator.md) | Feed strategy, Reels, captions, community |
| [Reddit Community Builder](marketing/reddit-community-builder.md) | Authentic Reddit presence and engagement |
| [TikTok Strategist](marketing/tiktok-strategist.md) | Hook writing, content calendar, algorithm |
| [X/Twitter Strategist](marketing/x-twitter-strategist.md) | Threads, engagement, audience building |

### Product

| Agent | Purpose |
|-------|---------|
| [Feedback Synthesizer](product/feedback-synthesizer.md) | Aggregate + prioritize user feedback |
| [Sprint Prioritizer](product/sprint-prioritizer.md) | RICE scoring, backlog, sprint planning |
| [Trend Researcher](product/trend-researcher.md) | Market trends, competitors, technology signals |

### Project Management

| Agent | Purpose |
|-------|---------|
| [Experiment Tracker](project-management/experiment-tracker.md) | A/B test registry, results, learnings |
| [Project Shipper](project-management/project-shipper.md) | Status tracking, blockers, launch checklists |
| [Studio Producer](project-management/studio-producer.md) | Creative project timelines, budgets, resources |

### Studio Operations

| Agent | Purpose |
|-------|---------|
| [Analytics Reporter](studio-operations/analytics-reporter.md) | Metrics, dashboards, anomaly analysis |
| [Finance Tracker](studio-operations/finance-tracker.md) | Budgets, burn rate, runway, forecasts |
| [Infrastructure Maintainer](studio-operations/infrastructure-maintainer.md) | Monitoring, incident response, maintenance |
| [Legal Compliance Checker](studio-operations/legal-compliance-checker.md) | GDPR, CCPA, EU AI Act, privacy compliance |
| [Support Responder](studio-operations/support-responder.md) | User issue resolution, escalation, KB |

### Testing

| Agent | Purpose |
|-------|---------|
| [API Tester](testing/api-tester.md) | Functional, security, and contract API testing |
| [Performance Benchmarker](testing/performance-benchmarker.md) | Load tests, baselines, bottleneck analysis |
| [Test Results Analyzer](testing/test-results-analyzer.md) | Failure patterns, flakiness, quality trends |
| [Tool Evaluator](testing/tool-evaluator.md) | Structured tool/technology selection |
| [Workflow Optimizer](testing/workflow-optimizer.md) | Process mapping, automation, improvement |

---

## How Agents Are Structured (v2.0)

Every agent file follows the same structure:

```markdown
## Role          — What this agent IS (one sentence)
## Objectives    — Measurable goals
## Scope         — What it handles and what it does NOT handle
## Inputs        — What it receives (typed fields)
## Outputs       — What it produces (typed fields)
## Process       — Numbered, deterministic steps
## Constraints   — Hard rules never violated
## Quality Standards — Measurable pass/fail criteria
## Failure Modes — Named failure conditions with recovery procedures
## Examples      — Concrete input → output demonstrations
```

This structure makes agents:
- **Predictable**: same inputs → same category of outputs
- **Composable**: outputs are formatted for use as inputs to other agents
- **Debuggable**: failures are named and have recovery procedures
- **Auditable**: every decision references its inputs

---

## Communication Protocol

### Task Request (user → agent or agent → agent)
```
TASK: [one-line description]
CONTEXT: [background, prior outputs, constraints]
INPUTS: [specific data needed]
EXPECTED OUTPUT: [format and content]
PRIORITY: critical | high | medium | low
DEADLINE: [constraint or "none"]
```

### Agent Response
```
AGENT: [agent name]
STATUS: complete | partial | blocked | failed
OUTPUT: [deliverable]
CONFIDENCE: high | medium | low — [rationale]
CAVEATS: [assumptions, limitations, risks]
NEXT STEPS: [recommended follow-on actions]
```

---

## Cost Optimization

| Strategy | Savings |
|----------|---------|
| Use `claude-haiku-4-5` for simple classification and extraction tasks | ~80% vs opus |
| Use `claude-sonnet-4-6` for most production tasks | ~60% vs opus |
| Use `claude-opus-4-7` only for complex reasoning and judgment | Baseline |
| Enable prompt caching for system prompts > 1024 tokens | Up to 90% cache hit cost |
| Use Batch API for non-latency-sensitive tasks | 50% flat reduction |

The [AI Engineer](engineering/ai-engineer.md) agent has a complete decision tree for model selection and cost optimization.

---

## Versioning

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-01 | Initial 28 agents |
| 1.1 | 2025-09 | AI Engineer v1.1, Legal v1.1, X/Twitter v1.1 |
| 1.2 | 2026-01 | 34 agents, MCP patterns, cost guide |
| 2.0 | 2026-04 | Orchestration layer (4 new agents), v2 structure for all 34 agents, strict I/O contracts, failure modes, examples |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the agent template and contribution process.

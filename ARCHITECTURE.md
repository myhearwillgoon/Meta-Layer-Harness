# Architecture — Meta Layer Harness

> **Purpose**: Deep-dive into the three-tier meta-cognitive architecture.  
> **Audience**: Engineers, architects, researchers.

---

## System Overview

Meta Layer Harness implements a **three-tier architecture** that separates task execution from oversight:

```
┌─────────────────────────────────────────────────────────┐
│  Level 3: Human Oversight Layer                          │
│  ┌─────────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │ HITL Workflows  │  │ Schema Approve│ │ Intervention│ │
│  └─────────────────┘  └──────────────┘  └────────────┘ │
└────────────────────────┬────────────────────────────────┘
                         │ escalation / approval
┌────────────────────────▼────────────────────────────────┐
│  Level 2: Meta-Cognitive Harness                         │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Observer (6 OPs)                                │   │
│  │  OP1: KB Metadata  OP2: Channel Metadata         │   │
│  │  OP3: Prompt Assembly  OP4: Rule Injection       │   │
│  │  OP5: Loop Health  OP6: User Correction Capture  │   │
│  └────────────────────┬─────────────────────────────┘   │
│                       │ events                           │
│  ┌────────────────────▼─────────────────────────────┐   │
│  │  Evaluator                                        │   │
│  │  Conflict Engine (4 types)  Confidence Calculator │   │
│  │  Impact Analysis  Prompt Logger                   │   │
│  └────────────────────┬─────────────────────────────┘   │
│                       │ alerts                           │
│  ┌────────────────────▼─────────────────────────────┐   │
│  │  Intervener                                       │   │
│  │  Output Markers  Conflict Alerts  Circuit Breaker │   │
│  │  Audit Queue                                      │   │
│  └──────────────────────────────────────────────────┘   │
└────────────────────────┬────────────────────────────────┘
                         │ dispatch / monitor
┌────────────────────────▼────────────────────────────────┐
│  Level 1: Object Level Agents                            │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Daemon (5-min tick)                              │   │
│  │  gather_events → load_goals → triage → dispatch   │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  Email Agent ─ Knowledge Agent ─ Reply Agent ─ Goal Agent│
└──────────────────────────────────────────────────────────┘
```

---

## Level 1: Object Level Agents

### Daemon (Orchestrator)

The Daemon is the heartbeat of the system — a 5-minute tick loop that:

1. **Gathers events** from all channels (email, messages, KB changes)
2. **Loads goals** from the goal store (hierarchical, with cascade completion)
3. **Triages** incoming events by priority and type
4. **Dispatches** to the appropriate agent

### Email Agent (3-Call Pipeline)

```
Input: Raw email
  │
  ├─ Call #1: Relevance Judgment
  │   Input: All 3,600 KB file names + email content
  │   Output: Top 3 relevant notes + routing decision
  │   Model: silra/glm-4.5 (~30K tokens)
  │
  ├─ Reverse Link Expansion
  │   Follow wiki-links from top 3 notes (up to 30 entries each)
  │
  ├─ Call #2: Query Generation
  │   Input: Email + relevant note summaries
  │   Output: 2 natural language search queries
  │   Model: silra/glm-4.5 (~5K tokens)
  │
  ├─ Vector Search
  │   Embed queries → SQLite vector store (30 hits × 2 = 60)
  │
  └─ Call #3: Analysis
      Input: Email + KB context + rules + goals + org chart
      Output: Analysis + draft reply + KB updates + fact check
      Model: silra/glm-4.5 (routine) or silra/qwen3.5-plus (complex)
```

### Other Agents

| Agent | Responsibility |
|-------|---------------|
| **Knowledge Agent** | KB writes (append_entry auto, create/rename/merge need HITL) |
| **Reply Agent** | Formats and sends draft replies |
| **Goal Agent** | Manages hierarchical goals, cascade completion |

---

## Level 2: Meta-Cognitive Harness

### Observer (6 Observation Points)

| OP | Monitors | Trigger |
|----|----------|---------|
| **OP1** | Knowledge base metadata | File changes, index updates |
| **OP2** | Communication channel metadata | New messages, channel switches |
| **OP3** | Prompt assembly | Before each LLM call |
| **OP4** | Rule injection | Rule application events |
| **OP5** | Loop health | Every daemon tick |
| **OP6** | User corrections | When user overrides agent output |

### Evaluator

**Conflict Detection Engine** — 4 conflict types:

| Type | Example | Detection |
|------|---------|-----------|
| **Numerical** | BTC position 8.2% vs 8.5% | Value comparison across sources |
| **Semantic** | "High risk" vs "Low risk" classification | Embedding similarity + rule check |
| **Temporal** | Outdated information superseded | Timestamp comparison |
| **Authority** | Junior vs senior staff conflicting info | Authority score comparison |

**Confidence Calculator**: Scores each agent decision 0–100 based on:
- Source authority scores
- Information freshness
- Cross-source agreement
- Rule coverage

**Impact Analysis**: Assesses blast radius of each decision:
- How many downstream processes affected?
- What's the rollback cost?
- Is there a human stakeholder?

### Intervener

| Component | Function |
|-----------|----------|
| **Output Markers** | Tags decisions by risk level (green/yellow/red) |
| **Conflict Alerts** | Notifies when conflicts detected |
| **Circuit Breaker** | Auto-pauses system when health < 60 |
| **Audit Queue** | Queues high-risk decisions for HITL review |

---

## Level 3: Human Oversight

| Component | Description |
|-----------|-------------|
| **HITL Workflows** | Approval gates for execute-level goals, KB writes |
| **Schema Approval** | Human reviews rule/schema changes |
| **Manual Intervention** | Emergency stop, manual override |

---

## Storage Layer

| Store | Format | Purpose |
|-------|--------|---------|
| **Knowledge Base** | 77 Markdown files | Domain knowledge |
| **Rule Store** | JSON + YAML | 124 target rules, 10 injection points |
| **Goal Store** | JSON | Hierarchical goals |
| **Vector Store** | SQLite + embeddings | Semantic search |
| **Decision Log** | JSONL | Audit trail |
| **Loop Health** | JSON | Daemon health metrics |

---

## Rule Injection Points

```
email.call1      → Before Call #1 relevance judgment
email.embed      → Before vector search
email.analysis   → Before Call #3 analysis
goals.creation   → When new goals created
goals.review     → During goal review
goals.replan     → When goals replanned
qa.relevance     → Before QA relevance check
qa.embed         → Before QA vector search
qa.answer        → Before QA answer generation
compose          → Before reply composition
```

---

## Design Principles

1. **Deterministic + Intelligent Hybrid**: Daemon loop is deterministic; agent internals use LLMs
2. **Observability by Design**: Observer injected at constructor level, not bolted on
3. **Graceful Degradation**: Circuit breaker prevents cascade failures
4. **Human in the Loop**: High-risk decisions always route to human approval
5. **Cost-Optimized**: Model routing by complexity (cheap model for routine, expensive for complex)

---

*For implementation details, see [tasks.md](tasks.md) and [requirements.md](requirements.md).*

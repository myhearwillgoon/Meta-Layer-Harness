# Meta Layer Harness

> **Production-grade AI Operations System with Meta-Cognitive Oversight**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status: Prototype](https://img.shields.io/badge/status-prototype-orange.svg)]()

A three-tier architecture that adds **meta-cognitive oversight** to AI agent systems — detecting conflicts, monitoring health, and enforcing human-in-the-loop controls before decisions reach production.

---

## 🎯 What Makes This Different

Most AI agent frameworks stop at the "object level" — agents that execute tasks. Meta Layer Harness adds two critical layers on top:

| Layer | Role |
|-------|------|
| **Level 1 — Object Level** | Task-executing agents (Email, Knowledge, Goal, Reply) |
| **Level 2 — Meta-Cognitive** | Observer → Evaluator → Intervener loop (6 observation points, conflict detection, circuit breaker) |
| **Level 3 — Human Oversight** | HITL approval workflows, schema approval, manual intervention |

**Result**: An AI system that *monitors itself*, flags conflicts, and routes high-risk decisions to humans — not just another agent orchestration tool.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│  Level 3: Human Oversight (HITL)                     │
│  Schema Approval · Intervention · Audit Queue        │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│  Level 2: Meta-Cognitive Harness                     │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐          │
│  │ Observer │→ │ Evaluator│→ │ Intervener│          │
│  │ (6 OPs)  │  │ (CE/CC/IA)│ │ (CB/HITL) │          │
│  └──────────┘  └──────────┘  └───────────┘          │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│  Level 1: Object Level Agents                        │
│                                                      │
│  Daemon (5-min tick) → Email · Knowledge · Reply · Goal │
└─────────────────────────────────────────────────────┘
```

### Key Components

| Component | Description |
|-----------|-------------|
| **3-Call Pipeline** | Relevance → Query Generation → Analysis (cost-optimized routing) |
| **Rule Engine** | 10 injection points, 124 target rules (20 implemented) |
| **Knowledge Base** | 77 Markdown files, SQLite index, wiki-links bidirectional graph |
| **Goal System** | Hierarchical goals with cascade completion (observe/draft/execute) |
| **6 Observation Points** | KB metadata, channel metadata, prompt assembly, rule injection, loop health, user corrections |
| **Conflict Detection** | 4 types: numerical, semantic, temporal, authority |
| **Circuit Breaker** | Auto-pauses when health < 60 |

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Language** | Python 3.10+ | Core harness implementation |
| **Runtime** | OpenClaw Gateway | Agent orchestration & heartbeat |
| **Knowledge** | Markdown + SQLite | 77 docs, wiki-link graph |
| **Rule Engine** | 10 injection points | 124 target rules (20 live) |
| **Observation** | 6 OP hooks | Meta-cognitive data collection |
| **Conflict** | 4-type detector | Numerical, semantic, temporal, authority |
| **Safety** | Circuit breaker | Auto-pause when health < 60 |

---

## 📐 Architecture (Mermaid)

```mermaid
flowchart TB
    subgraph Level3["Level 3: Human Oversight (HITL)"]
        SA["Schema Approval"]
        HI["Human Intervention"]
        AQ["Audit Queue"]
    end

    subgraph Level2["Level 2: Meta-Cognitive Harness"]
        subgraph Observer["Observer"]
            OP1["OP1: KB Metadata"]
            OP2["OP2: Channel Metadata"]
            OP3["OP3: Prompt Assembly"]
            OP4["OP4: Rule Injection"]
            OP5["OP5: Loop Health"]
            OP6["OP6: User Corrections"]
        end

        EV["Evaluator"] -->|"alerts"| CB["Circuit Breaker"]
        EV -->|"alerts"| CA["Conflict Alerts"]
        EV -->|"alerts"| AQ

        IN["Intervener"] -->|"mark output"| OM["Output Markers"]
    end

    subgraph Level1["Level 1: Object Level Agents"]
        DM["Daemon (5-min tick)"] -->|"gather_events"| TR["Triage"]
        TR -->|"dispatch"| AG1["Email Agent"]
        TR -->|"dispatch"| AG2["Knowledge Agent"]
        TR -->|"dispatch"| AG3["Goal Agent"]
        TR -->|"dispatch"| AG4["Reply Agent"]
    end

    OP1 & OP2 & OP3 & OP4 & OP5 & OP6 -->|"events"| EV
    DM -->|"events"| OP1 & OP2 & OP3 & OP4 & OP5 & OP6
    EV -->|"escalate"| SA
    SA -->|"approve/reject"| IN
    IN -->|"intervene"| DM
    CB -->|"pause"| DM
```

---

## 🚀 Quick Start

```bash
# 1. Clone and install
git clone <repo-url>
cd meta-layer-harness
pip install -r requirements.txt

# 2. Configure
cp .env.example .env
# Edit .env — add your SILRA_API_KEY

# 3. Run
python main.py tick       # Single daemon tick
python main.py health     # Loop health report
python main.py stats      # System statistics
python main.py webui      # HITL Web UI (port 8080)
```

---

## 📁 Directory Structure

```
meta-layer-harness/
├── agents/              # Object-level agents
│   ├── daemon.py        # 5-min tick orchestrator
│   ├── email_agent.py   # 3-call email pipeline
│   ├── knowledge_agent.py
│   ├── reply_agent.py
│   └── goal_agent.py
├── harness/             # Meta-cognitive layer
│   ├── observer.py      # 6 observation points
│   ├── evaluator.py     # Conflict detection + confidence
│   └── intervener.py    # Circuit breaker + HITL
├── pipeline/            # Call #1, #2, #3
├── knowledge-base/      # 77 Markdown KB files
├── rules/               # Rule engine + injection points
├── goals/               # Goal system
├── storage/             # SQLite index, vector store, decision log
├── webui/               # HITL Web UI
├── tests/               # Integration tests
├── docs/                # API, user, deployment docs
├── config/              # Silra API configuration
├── logs/                # Observation + decision logs
├── main.py              # Entry point
├── pyproject.toml       # Project configuration
└── requirements.txt     # Dependencies
```

---

## 🧠 Model Routing

| Pipeline Stage | Model | Purpose |
|----------------|-------|---------|
| Call #1 | `silra/glm-4.5` | Relevance judgment (~30K tokens) |
| Call #2 | `silra/glm-4.5` | Search query generation (~5K tokens) |
| Call #3 (routine) | `silra/glm-4.5` | Standard analysis |
| Call #3 (complex) | `silra/qwen3.5-plus` | Multi-party, regulatory, negotiation |

**Cost**: ~$0.50–$0.70 per email (vs. $16 in original Anthropic design)

---

## 📐 Design Documents

| Document | Purpose |
|----------|---------|
| [proposal.md](proposal.md) | Project background, goals, architecture overview |
| [requirements.md](requirements.md) | Functional + non-functional requirements |
| [design.md](design.md) | Detailed architecture design (Mermaid diagrams) |
| [tasks.md](tasks.md) | Implementation task breakdown |
| [AGENT_ARCHITECTURE_ANALYSIS.md](AGENT_ARCHITECTURE_ANALYSIS.md) | Agent design patterns analysis |

---

## 🔒 Security

- **API keys**: Never committed. Use `.env` (gitignored) or environment variables.
- **Sensitive data**: `.env.example` provided as template — never commit real keys.
- **Internal paths**: All paths sanitized for public release.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, coding standards, and PR process.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

*Built with the principle: AI systems should monitor themselves before they monitor us.* 🐉

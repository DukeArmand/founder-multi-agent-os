# Founder Multi-Agent OS

**An open-source architecture and starter blueprint for running a small business with a Chief-of-Staff agent, a few domain specialist bots, and a human who approves every irreversible step.**

This is the sanitized pattern behind a real setup where one founder runs several businesses with AI agents. Company names, financials, client details, credentials, infrastructure addresses and personal identifiers have been removed. What remains is the structure: how the agents are organized, how decisions reach the human, how runaway routines and token burn are contained, and how every agent shares one lean memory without context bloat.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## The problem this solves

A solo founder who adds "an AI agent for everything" quickly gets:

- agents that forget decisions between sessions, or re-read huge context files on every turn;
- scheduled routines that loop, duplicate work, and burn tokens or money;
- approval messages that are cryptic, buried, or impossible to answer from a phone;
- agents that send, publish, or spend before the founder has seen the work.

This blueprint addresses each of those with a simple, file-based design that works with any agent framework or orchestrator (for example n8n, Paperclip, or a hosted agent platform).

## System diagram

```mermaid
flowchart TB
    F[Founder<br/>phone or desktop]:::human

    subgraph OS[Founder Multi-Agent OS]
        COS[Chief of Staff agent<br/>priorities, briefs, routing,<br/>usage watch]:::core
        ECOM[E-commerce Growth Bot<br/>store, ads, email]:::spec
        B2B[B2B Consulting Revenue Bot<br/>offers, pipeline, proposals]:::spec
        CQA[Creative and QA layer<br/>brand rules, buyer-perception review]:::spec
        MEM[(Lean Git-backed<br/>shared memory<br/>START-HERE index + one file per project)]:::mem
        GATE{Human-in-the-loop<br/>approval gate}:::gate
        WD[Self-healing watchdog<br/>low-cost model, bounded runs]:::watch
    end

    EXT[External world<br/>customers, platforms, spend, publishing]:::ext

    F <-->|morning brief, decisions| COS
    COS -->|delegates scoped work| ECOM
    COS -->|delegates scoped work| B2B
    ECOM --> CQA
    B2B --> CQA
    CQA -->|finished draft| GATE
    ECOM -->|send, publish, spend| GATE
    B2B -->|send, publish, spend| GATE
    GATE -->|plain-English approval request| F
    F -->|Approve / Change / Not now| GATE
    GATE -->|approved only| EXT
    WD -.->|checks errors, loops, spend| OS
    WD -.->|only real problems| COS
    COS --- MEM
    ECOM --- MEM
    B2B --- MEM
    CQA --- MEM

    classDef human fill:#1f2937,color:#fff,stroke:#111
    classDef core fill:#2563eb,color:#fff,stroke:#1e40af
    classDef spec fill:#dbeafe,color:#111,stroke:#2563eb
    classDef mem fill:#ecfdf5,color:#111,stroke:#059669
    classDef gate fill:#fef3c7,color:#111,stroke:#d97706
    classDef watch fill:#f3f4f6,color:#111,stroke:#6b7280
    classDef ext fill:#fff,color:#111,stroke:#9ca3af,stroke-dasharray: 4 3
```

## 1. Chief-of-Staff + specialist topology

| Role | Owns | Does not do |
|---|---|---|
| **Chief of Staff** | Priorities, the weekday morning brief, routing work to specialists, tracking decisions waiting on the founder, watching usage | Heavy production work for one business |
| **E-commerce Growth Bot** | Store, paid ads, email flows, product pages for the online store | B2B outreach |
| **B2B Consulting Revenue Bot** | Consulting offers, pipeline research, proposal and profile drafts | Store operations |
| **Creative and QA layer** | Brand and design rules, a target-buyer perception review before anything is shown to the founder | Publishing anything |

Design rules that keep this lean:

- **Create a specialist only for recurring work that has its own sources, rules, and schedule.** One-off tasks stay with the Chief of Staff.
- **One owner per workstream.** Specialists report finished drafts up; they do not message the founder independently unless asked.
- **Prepare everything up to the final irreversible step automatically.** External sends, spending, and public publishing always stop at the approval gate.

See [`templates/agent-charter.yaml`](templates/agent-charter.yaml) for a fill-in charter per agent.

## 2. Human-in-the-loop approval gate

Approvals go to the founder's phone (Telegram in the reference setup) and are written for a human, not a log reader:

- plain English, with full context and the content itself inline;
- creatives shown as the image itself or one direct link to the asset;
- four simple replies: **Approve**, **Change**, **Not now**, or a free-text comment;
- a link to the underlying ticket only when truly necessary.

The workflow pauses on a "wait for reply" step, parses the founder's reply, and routes it. Nothing irreversible happens until the reply is **Approve**.

Template: [`templates/workflows/telegram-approval-gate.template.json`](templates/workflows/telegram-approval-gate.template.json) (n8n export with placeholder credentials).

## 3. Self-healing watchdog and token-efficiency guardrails

The watchdog is a small scheduled workflow that checks agent health: errored runs, repeated failures, routines firing more often than expected, and spend. It fixes only safe, known issues and otherwise reports to the Chief of Staff. It never messages the founder for routine "all clear" results.

Guardrails:

- **Model tiering.** Low-cost models for routine checks, classification, and formatting. Frontier reasoning models only for heavy synthesis, long-form writing, and code.
- **Bounded routines.** Every routine has an owner, a maximum run frequency, a timeout, and a cap on retries. A routine that exceeds its cap is paused, not retried forever.
- **Few routines.** Specialist bots start with zero scheduled routines; each one is added only when the founder approves it.
- **Watch the watcher.** The watchdog itself is capped, and a weekly light usage check-in asks the founder whether they want a review rather than running heavy checks unprompted.

Template: [`templates/workflows/watchdog.template.json`](templates/workflows/watchdog.template.json) and the limits in [`templates/routine-policy.yaml`](templates/routine-policy.yaml).

## 4. Lean Git-backed shared memory

All agents share one small, private, Git-tracked folder:

```
memory/
  START-HERE.md          # short index: goals, standing rules, list of project files
  projects/
    ecommerce.md         # one short file per workstream
    consulting.md
  waiting-on-founder.md  # open decisions, with dates
  archive/               # old material; never loaded unless asked
```

Rules:

1. Every agent reads `START-HERE.md` first, then **only the one project file it needs**.
2. The Chief of Staff owns edits to the index; specialists append to their own project file.
3. Files stay short. When a file grows, older detail moves to `archive/`.
4. Git gives history and diffs, so a bad memory edit can be rolled back.
5. The memory folder is private and local. It is never pushed to a public repository, and it never holds secrets.

See [`templates/memory/`](templates/memory/) for the starter structure.

## Repository layout

```
README.md
LICENSE
templates/
  agent-charter.yaml                         fill-in charter for any agent
  routine-policy.yaml                        routine caps, model tiering, watchdog limits
  workflows/
    telegram-approval-gate.template.json     n8n approval workflow (Approve / Change / Not now)
    watchdog.template.json                   n8n health-check watchdog
  memory/
    START-HERE.md                            shared index template
    projects/example-workstream.md           one workstream file
    waiting-on-founder.md                    open decisions
examples/
  approval-message.md                        a humanized approval request and replies
  morning-brief.md                           a weekday brief from the Chief of Staff
```

## Quick start

1. Copy `templates/memory/` to a private folder and fill in your goals and workstreams.
2. Write one `agent-charter.yaml` per agent: purpose, sources, rules, routine policy.
3. Import the two workflow templates into n8n, add your own Telegram and agent credentials, and replace every `__PLACEHOLDER__`.
4. Set routine caps in `routine-policy.yaml` before turning on any schedule.
5. Run for a week with the approval gate on every external action, then relax only where results are consistently right.

## License

[MIT](LICENSE)

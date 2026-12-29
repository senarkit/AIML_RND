<div align="center">

<img src="fde-roadmap/assets/hero-banner.svg" alt="Forward Deployed Engineering Roadmap — 13-Day Field & Agentic AI Guide" width="100%" />

<br />
<br />

[![Repo](https://img.shields.io/badge/AIML__RND-senarkit-0f172a?style=for-the-badge&logo=github)](https://github.com/senarkit/AIML_RND)
[![Branch](https://img.shields.io/badge/branch-LND%2Ffde--roadmap-312e81?style=for-the-badge)](https://github.com/senarkit/AIML_RND/tree/LND/fde-roadmap)
[![Curriculum](https://img.shields.io/badge/13%20days-3%20tracks-14b8a6?style=for-the-badge)](fde-roadmap/README.md)
[![Diagrams](https://img.shields.io/badge/visual-Mermaid%20%2B%20SVG-f59e0b?style=for-the-badge)](#architecture-of-the-roadmap)

<br />

**Various Research and Capability-Based Exercises per Branch**

<p>
  <a href="fde-roadmap/fde-day1-what-is-an-fde.md"><img src="https://img.shields.io/badge/🚀%20Start%20Day%201-6366f1?style=for-the-badge" alt="Start Day 1" /></a>
  <a href="fde-roadmap/README.md"><img src="https://img.shields.io/badge/📚%20Full%20Index-0f172a?style=for-the-badge" alt="Full Index" /></a>
  <a href="fde-roadmap/fde-day2-customer-discovery.md"><img src="https://img.shields.io/badge/🤝%20Lifecycle%20(2–7)-14b8a6?style=for-the-badge" alt="Customer Lifecycle" /></a>
  <a href="fde-roadmap/fde-day8-rag-vs-agent-harness.md"><img src="https://img.shields.io/badge/⚙️%20Tech%20Depth%20(8–13)-f59e0b?style=for-the-badge" alt="Technical Depth" /></a>
</p>

</div>

<img src="fde-roadmap/assets/divider.svg" alt="" width="100%" />

## At a Glance

| 🗓️ **13 Days** | 🧭 **3 Tracks** | 🗺️ **15 Mermaid Diagrams** | ⚖️ **50 / 50 Split** |
| :---: | :---: | :---: | :---: |
| Self-contained field notes with progress tracking & prev/next navigation | Foundation → Customer Lifecycle → Technical Depth | Custom Mermaid flows on every single day plus vector track graphics | Customer-facing judgement **+** production AI engineering |

> [!IMPORTANT]
> **The core thesis:** Enterprise AI rarely fails on model quality. It fails on unclear problems, inaccessible data, workflows nobody mapped, and systems nobody can operate after the builder leaves. This branch (`LND/fde-roadmap`) maps the complete **Forward Deployed Engineer (FDE)** playbook — from first discovery call to production harness.

<br />

<img src="fde-roadmap/assets/divider.svg" alt="" width="100%" />

## Three Tracks, One End-to-End Playbook

<p align="center">
  <img src="fde-roadmap/assets/tracks-showcase.svg" alt="Three Tracks: Foundation (Day 1), Customer Lifecycle (Days 2–7), and Technical Depth (Days 8–13)" width="100%" />
</p>

| Track | Days | What You'll Master | Jump In |
| :--- | :---: | :--- | :---: |
| 🟣 **Foundation** | `Day 01` | What an FDE owns vs Data Scientist, ML/AI/SW Engineer, Solutions Architect & Consultant; mindset and skills map | [Open Day 1 →](fde-roadmap/fde-day1-what-is-an-fde.md) |
| 🟢 **Customer Lifecycle** | `Days 02–07` | Discovery → scoping → POC sprint → pilot & shadow mode → handoff & monitoring → field feedback loop | [Open Day 2 →](fde-roadmap/fde-day2-customer-discovery.md) |
| 🟠 **Technical Depth** | `Days 08–13` | RAG vs agents, LLM patterns & fine-tuning, harness & memory, guardrails & observability, multi-agent orchestration, choosing a framework | [Open Day 8 →](fde-roadmap/fde-day8-rag-vs-agent-harness.md) |
| 📘 **Roadmap Index** | `All 13` | Reading order, one-line summaries, self-study checklist & mapping to a RAG / Agentic AI track | [Open Index →](fde-roadmap/README.md) |

<img src="fde-roadmap/assets/divider.svg" alt="" width="100%" />

## Architecture of the Roadmap

```mermaid
flowchart LR
    D1["<b>Day 1</b><br/>What Is an FDE?"]:::foundation --> L

    subgraph L["Track 1 · Customer Lifecycle (Days 2–7)"]
        direction LR
        D2["<b>Day 2</b><br/>Discovery"]:::lifecycle --> D3["<b>Day 3</b><br/>Scoping"]:::lifecycle --> D4["<b>Day 4</b><br/>POC"]:::lifecycle --> D5["<b>Day 5</b><br/>Pilot"]:::lifecycle --> D6["<b>Day 6</b><br/>Handoff"]:::lifecycle --> D7["<b>Day 7</b><br/>Feedback Loop"]:::lifecycle
    end

    L --> T

    subgraph T["Track 2 · Technical Depth (Days 8–13)"]
        direction LR
        D8["<b>Day 8</b><br/>RAG vs Agent"]:::tech --> D9["<b>Day 9</b><br/>LLM Patterns"]:::tech --> D10["<b>Day 10</b><br/>Harness"]:::tech --> D11["<b>Day 11</b><br/>Guardrails"]:::tech --> D12["<b>Day 12</b><br/>Multi-Agent"]:::tech --> D13["<b>Day 13</b><br/>Frameworks"]:::tech
    end

    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:2px,color:#134e4a
    classDef tech fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    style L fill:#f8fafc,stroke:#14b8a6,stroke-dasharray: 5 5,color:#0f172a
    style T fill:#f8fafc,stroke:#f59e0b,stroke-dasharray: 5 5,color:#0f172a
```

<img src="fde-roadmap/assets/divider.svg" alt="" width="100%" />

## Five Golden Rules from the Field

| # | Rule | Source |
| :---: | :--- | :---: |
| **01** | **Problem first, technology second.** *Ask the person who does the work before reaching for RAG or agents.* | [Day 2](fde-roadmap/fde-day2-customer-discovery.md) |
| **02** | **Scope before coding.** *Lock down out-of-scope items, baselines, costs, and risks before writing a single line.* | [Day 3](fde-roadmap/fde-day3-scoping-before-coding.md) |
| **03** | **Stop is a win.** *A two-week POC that kills a bad idea saves six months of wasted engineering.* | [Day 4](fde-roadmap/fde-day4-poc-sprint.md) |
| **04** | **Build for independence.** *Dumping code on GitHub isn't a handoff — the system must run without you.* | [Day 6](fde-roadmap/fde-day6-handoff-monitoring.md) |
| **05** | **Single agent first; harness always.** *The LLM provides intelligence; the harness makes it reliable in production.* | [Days 8–12](fde-roadmap/fde-day8-rag-vs-agent-harness.md) |

<br />

<details>
<summary><strong>📖 Expand complete 13-day syllabus</strong></summary>

<br />

| Day | Track | Module | One-Line Focus |
| :---: | :---: | :--- | :--- |
| **01** | 🟣 | [What Is an FDE?](fde-roadmap/fde-day1-what-is-an-fde.md) | The role, 7-role comparison, mindset, and skills map |
| **02** | 🟢 | [Customer Discovery](fde-roadmap/fde-day2-customer-discovery.md) | Problem before technology, stakeholders, baseline metrics |
| **03** | 🟢 | [Scoping Before Coding](fde-roadmap/fde-day3-scoping-before-coding.md) | Scope doc, Translation Ladder, minimal AI, cost & risk register |
| **04** | 🟢 | [The POC Sprint](fde-roadmap/fde-day4-poc-sprint.md) | ~2-week proof on real data: proceed, pivot, or stop |
| **05** | 🟢 | [The Pilot Phase](fde-roadmap/fde-day5-pilot-phase.md) | Real users, shadow mode, reliability, adoption, and trust |
| **06** | 🟢 | [Handoff & Monitoring](fde-roadmap/fde-day6-handoff-monitoring.md) | 4-part handoff kit, silent drift, 5 monitoring signals, HITL |
| **07** | 🟢 | [Field Feedback Loop](fde-roadmap/fde-day7-field-feedback-loop.md) | Noise vs signal and turning custom work into product features |
| **08** | 🟠 | [RAG vs AI Agent & Harness](fde-roadmap/fde-day8-rag-vs-agent-harness.md) | Fixed path vs runtime decisions; the 7-part harness |
| **09** | 🟠 | [LLM Patterns & Fine-Tuning](fde-roadmap/fde-day9-llm-patterns-rag-vs-finetuning.md) | 4 core patterns, RAG for knowledge, fine-tuning for behaviour |
| **10** | 🟠 | [Reasoning Loop & Memory](fde-roadmap/fde-day10-harness-reasoning-loop-memory.md) | Perceive–Reason–Act–Observe, least-privilege tools, context |
| **11** | 🟠 | [Guardrails & Observability](fde-roadmap/fde-day11-guardrails-observability-review.md) | 4 guardrails, execution traces, AI review loops, escalation |
| **12** | 🟠 | [Multi-Agent Orchestration](fde-roadmap/fde-day12-multi-agent-orchestration.md) | 5 patterns, production concerns, single agent first |
| **13** | 🟠 | [Choosing a Framework](fde-roadmap/fde-day13-choosing-agentic-framework.md) | Problem first, framework second, transferable fundamentals |

</details>

<br />

<img src="fde-roadmap/assets/divider.svg" alt="" width="100%" />

<div align="center">

### Ready to dive in?

**[Start Day 1: What Is an FDE? →](fde-roadmap/fde-day1-what-is-an-fde.md)** &nbsp;·&nbsp; **[View Full Index & Checklist](fde-roadmap/README.md)**

<sub>Each day is self-contained, but the sequence is the job: read Day 1 through Day 13 in order.</sub>

</div>

<div align="center">

![Day 8 of 13](https://img.shields.io/badge/Day%2008%20%2F%2013-0f172a?style=flat-square)
![Track: Technical Depth](https://img.shields.io/badge/Track-Technical%20Depth-f59e0b?style=flat-square)

# Forward Deployed Engineering — Day 8: RAG vs AI Agent & Harness Engineering

`▰▰▰▰▰▰▰▰▱▱▱▱▱` · **8 / 13** · [← Day 7](fde-day7-field-feedback-loop.md) · [📚 Index](README.md) · [Day 9 →](fde-day9-llm-patterns-rag-vs-finetuning.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Using an agent framework like LangGraph does **not** make a system agentic. What matters is **who decides the execution path** — you, in advance, or the system, at runtime.

```mermaid
flowchart TD
    subgraph NA["Non-Agentic · Fixed Path"]
        direction LR
        Q1["Question"]:::neutral --> R1["Retrieval"]:::lifecycle --> L1["LLM"]:::lifecycle --> A1["Answer"]:::outcome
    end

    subgraph AG["Agentic · System Decides at Runtime"]
        direction LR
        Q2["Goal"]:::neutral --> PLAN["Plan"]:::tech --> TOOL["Choose tools<br/>+ data"]:::tech --> REASON["Reason"]:::tech --> MEM["Memory"]:::foundation --> A2["Answer / action"]:::outcome
        REASON -->|"not done"| PLAN
    end

    AG --> HARNESS["<b>Harness Engineering</b><br/>tools · memory · context · guardrails ·<br/>observability · review · orchestration"]:::foundation

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef tech fill:#fffbeb,stroke:#f59e0b,stroke-width:1.8px,color:#78350f
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
    style NA fill:#f8fafc,stroke:#14b8a6,stroke-dasharray: 4 4,color:#0f172a
    style AG fill:#fffbeb,stroke:#f59e0b,stroke-dasharray: 4 4,color:#78350f
```

---

## Non-Agentic vs Agentic

| Dimension | Non-Agentic (e.g., Simple RAG) | Agentic System |
| :--- | :--- | :--- |
| **Execution path** | Fixed in advance: `Question → Retrieval → LLM → Answer` | System decides what to do next at runtime |
| **Example** | *"What is binary search?"* — retrieve course material, pass to LLM, generate answer | *"Analyse my DSA performance and make a personalised 7-day study plan."* |
| **Key decisions** | Pre-defined by the engineer | When/what data to fetch, weak topic identification, which questions to recommend per day |
| **Core components** | Question, retrieval, LLM, answer | Question, retrieval, tools, reasoning, memory, planning, LLM, answer |
| **Strength** | Predictable, constrained, often exactly right | Flexible for multi-step, open-ended goals |

---

## A Powerful Model Is Not an Agent

> [!TIP]
> Buying a Ferrari engine does not give you a Ferrari — you still need steering, brakes, wheels, and chassis. Likewise, a strong reasoning model alone is not production-ready.

---

## Harness Engineering

The operational infrastructure built around the model is the **harness**, and building it is **Harness Engineering**.

| Component | Purpose |
| :--- | :--- |
| **Tools** | APIs and actions the agent can take |
| **Memory** | State across steps and sessions |
| **Context management** | What goes into the model's context, and when |
| **Guardrails** | Limits on what the agent may do |
| **Observability** | Tracing and monitoring of agent behaviour |
| **AI review loops** | Checks on the agent's own output / actions |
| **Orchestration** | Coordinating steps, retries, and flow |

The harness is what handles failure: a wrong API call, an infinite loop, or the agent burning through the customer's token budget.

> [!IMPORTANT]
> **The LLM provides intelligence; the harness makes the agent reliable in production.**

---

## Engineering Judgement

Forcing an agent into every problem is not engineering. Judgement is knowing:

- where **simple RAG** is enough (e.g., *"What is binary search?"*), and
- where a **true agent** is warranted (e.g., a personalised 7-day study plan).

> [!NOTE]
> **One-line summary:** Agentic means the system decides its own path at runtime; and a model becomes a reliable production agent only through harness engineering — tools, memory, context, guardrails, observability, review loops, and orchestration.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 7: The Field Feedback Loop](fde-day7-field-feedback-loop.md) | [📚 Index](README.md) | [Day 9: LLM Patterns & Fine-Tuning →](fde-day9-llm-patterns-rag-vs-finetuning.md) |

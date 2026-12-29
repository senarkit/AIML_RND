<div align="center">

![Day 9 of 13](https://img.shields.io/badge/Day%2009%20%2F%2013-0f172a?style=flat-square)
![Track: Technical Depth](https://img.shields.io/badge/Track-Technical%20Depth-f59e0b?style=flat-square)

# Forward Deployed Engineering — Day 9: LLM Patterns, RAG vs Fine-Tuning

`▰▰▰▰▰▰▰▰▰▱▱▱▱` · **9 / 13** · [← Day 8](fde-day8-rag-vs-agent-harness.md) · [📚 Index](README.md) · [Day 10 →](fde-day10-harness-reasoning-loop-memory.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Not every AI problem needs a multi-agent system. *Don't take a sword to cut vegetables.* Understand the problem first — most enterprise AI problems are solved by **four simple LLM patterns**.

```mermaid
flowchart TD
    P["<b>Problem</b>"]:::neutral --> PAT{"Which pattern?"}:::decision
    PAT --> C["Classification"]:::lifecycle
    PAT --> E["Extraction"]:::lifecycle
    PAT --> S["Summarisation"]:::lifecycle
    PAT --> QA["Question answering"]:::lifecycle
    QA --> KNOW{"Model knows<br/>your content?"}:::decision
    KNOW -->|"No"| RAG["<b>RAG</b><br/>chunk → embed → vector DB<br/>→ retrieve → answer"]:::foundation
    RAG --> WRONG{"Answer wrong?"}:::decision
    WRONG -->|"First"| RET["<b>Check retrieval quality</b>"]:::warn
    WRONG -->|"Behaviour still off"| FT["<b>Prompt engineering</b><br/>→ then fine-tuning"]:::tech

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef decision fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b
    classDef warn fill:#fef2f2,stroke:#ef4444,stroke-width:1.8px,color:#7f1d1d
    classDef tech fill:#fef3c7,stroke:#d97706,stroke-width:1.8px,color:#78350f
```

---

## The 4 Simple LLM Patterns

No agent needed for these:

| # | Pattern | Example |
| :---: | :--- | :--- |
| **1** | **Classification** | Categorising student support tickets |
| **2** | **Extraction** | Pulling course name and amount out of a refund request |
| **3** | **Summarisation** | Summarising a thousand student reviews |
| **4** | **Question answering** | Answering *"What is recursion?"* |

---

## When the LLM Doesn't Know Your Content: RAG

If the model doesn't know the customer's course content, use **Retrieval-Augmented Generation**:

| Step | Action |
| :---: | :--- |
| **1** | **Chunk** the documents |
| **2** | Create **embeddings** |
| **3** | Index them in a **vector database** |
| **4** | **Retrieve** the relevant chunks for the question |
| **5** | Give them to the LLM and **answer** |

> [!WARNING]
> **Wrong answer? Check retrieval before fine-tuning.** First verify whether the right documents are even being retrieved — handing the model the wrong book and expecting the right answer is a retrieval problem, not a model problem.

---

## RAG vs Fine-Tuning: Different Problems

| Dimension | RAG | Fine-Tuning |
| :--- | :--- | :--- |
| **Gives the model** | **Knowledge** | Adapted **behaviour** |
| **Solves** | *"It doesn't know our content"* | *"It doesn't respond the way we need"* |

### Escalation Order

1. Try **prompt engineering** first.
2. Fine-tune **only** when prompting cannot achieve the required behaviour or quality.
3. Fine-tuning approaches to evaluate then:

| Approach | How It Works |
| :--- | :--- |
| **Full** | Train all model weights |
| **LoRA** | Train small adapter layers |
| **QLoRA** | Quantised base model + adapters |

---

## The Order That Matters

`1. Problem` → `2. Evaluation` → `3. Architecture`

Stop picking a technology first and then hunting for a problem to fit it.

> [!NOTE]
> **One-line summary:** Most enterprise AI is classification, extraction, summarisation, or Q&A; use RAG for knowledge, fine-tuning for behaviour, check retrieval before blaming the model — problem first, evaluation second, architecture last.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 8: RAG vs AI Agent & Harness](fde-day8-rag-vs-agent-harness.md) | [📚 Index](README.md) | [Day 10: Reasoning Loop & Memory →](fde-day10-harness-reasoning-loop-memory.md) |

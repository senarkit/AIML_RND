# Forward Deployed Engineering — Day 9: LLM Patterns, RAG vs Fine-Tuning

> Part of the [FDE Roadmap](README.md) — Day 9 of 13.

## Core idea

Not every AI problem needs a multi-agent system. Don't take a sword to cut vegetables. Understand the problem first — most enterprise AI problems are solved by four simple LLM patterns.

```mermaid
flowchart TD
    P["Problem"] --> PAT{"Which pattern?"}
    PAT --> C["Classification"]
    PAT --> E["Extraction"]
    PAT --> S["Summarisation"]
    PAT --> QA["Question answering"]
    QA --> KNOW{"Model knows<br/>your content?"}
    KNOW -->|"No"| RAG["RAG: chunk → embed →<br/>vector DB → retrieve → answer"]
    RAG --> WRONG{"Answer wrong?"}
    WRONG -->|"First"| RET["Check retrieval quality"]
    WRONG -->|"Behaviour still off"| FT["Prompt engineering →<br/>then fine-tuning"]
```

## The 4 simple LLM patterns

1. **Classification** — e.g., categorising student support tickets.
2. **Extraction** — e.g., pulling course name and amount out of a refund request.
3. **Summarisation** — e.g., summarising a thousand student reviews.
4. **Question answering** — e.g., answering "What is recursion?"

No agent needed for these.

## When the LLM doesn't know your content: RAG

If the model doesn't know the customer's course content, use **Retrieval-Augmented Generation**:

1. **Chunk** the documents.
2. Create **embeddings**.
3. Index them in a **vector database**.
4. **Retrieve** the relevant chunks for the question.
5. Give them to the LLM and **answer**.

## Wrong answer? Check retrieval before fine-tuning

If answers are wrong, do not jump to fine-tuning. First check whether the right documents are even being retrieved — handing the model the wrong book and expecting the right answer is a retrieval problem, not a model problem.

## RAG vs fine-tuning: different problems

| | RAG | Fine-tuning |
|---|---|---|
| Gives the model | **Knowledge** | Adapted **behaviour** |
| Solves | "It doesn't know our content" | "It doesn't respond the way we need" |

### Escalation order

1. Try **prompt engineering** first.
2. Fine-tune only when prompting cannot achieve the required behaviour or quality.
3. Fine-tuning approaches to evaluate then:
   - **Full** — train all weights.
   - **LoRA** — train small adapter layers.
   - **QLoRA** — quantised base model + adapters.

## The order that matters

1. **Problem**
2. **Evaluation**
3. **Architecture**

Stop picking a technology first and then hunting for a problem to fit it.

## One-line summary

Most enterprise AI is classification, extraction, summarisation, or Q&A; use RAG for knowledge, fine-tuning for behaviour, check retrieval before blaming the model — problem first, evaluation second, architecture last.

---

← [Forward Deployed Engineering — Day 8: RAG vs AI Agent & Harness Engineering](fde-day8-rag-vs-agent-harness.md) · [Index](README.md) · [Forward Deployed Engineering — Day 10: Harness Engineering (Reasoning Loop, Tools, Memory, Context)](fde-day10-harness-reasoning-loop-memory.md) →

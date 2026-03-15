# C4-Inspired System Context

This C4-inspired diagram shows the **system context** of practical LLM work.

```mermaid
flowchart LR
    U[User / operator]
    L[LLM assistant]
    D[Documentation repository]
    T[External tools and data]
    A[Artifacts: notes, prompts, code, diagrams]

    U -->|prompts, decisions, evaluation| L
    L -->|drafts, ideas, analysis| U
    U -->|stores and organizes| D
    D -->|reusable context| U
    U -->|invokes or consults| T
    T -->|evidence, execution, grounding| U
    L -->|produces candidate outputs| A
    U -->|curates and finalizes| A
    A -->|versioned outputs| D
```

## Interpretation

The important shift here is that effective AI use is not only a chat between user and model.
It is a system involving the operator, the model, tools, persistent documentation, and
artifacts.

Include in: 09-llm-workflows-and-agent-architectures.md
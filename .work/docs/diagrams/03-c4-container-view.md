# C4-Inspired Container View

This diagram shows the main containers inside a practical LLM workflow system.

```mermaid
flowchart TD
    subgraph Human Layer
        U[User / operator]
    end

    subgraph Interaction Layer
        C1[Conversation type selector]
        C2[Prompt pattern library]
        C3[Evaluation and refinement loop]
    end

    subgraph AI Layer
        M[LLM assistant]
    end

    subgraph Persistence Layer
        P1[Markdown docs]
        P2[Examples]
        P3[Diagrams]
        P4[Prompt snippets]
    end

    subgraph Tooling Layer
        X1[Search / retrieval]
        X2[Execution / code tools]
        X3[Project files / repositories]
    end

    U --> C1
    C1 --> C2
    C2 --> M
    M --> C3
    C3 --> C2
    C3 --> P1
    C3 --> P2
    C3 --> P3
    C3 --> P4
    U --> X1
    U --> X2
    U --> X3
    X1 --> C3
    X2 --> C3
    X3 --> C3
```

## Interpretation

The point of this view is to show that "chatting with the AI" sits inside a broader set of
containers that support selection, reuse, evaluation, and persistence.

Include in: 09-llm-workflows-and-agent-architectures.md
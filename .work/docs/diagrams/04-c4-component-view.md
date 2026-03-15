# C4-Inspired Component View

This diagram decomposes the workflow into functional components.

```mermaid
flowchart TD
    A[Task identification] --> B[Conversation type decision]
    B --> C[Prompt template selection]
    C --> D[Context assembly]
    D --> E[LLM interaction]
    E --> F[Output evaluation]
    F --> G[Refinement decision]
    G -->|iterate| C
    G -->|accept| H[Artifact creation]
    H --> I[Repository storage]
    I --> J[Future reuse]
```

## Interpretation

This is the most operational of the C4-inspired diagrams. It shows the individual
components that turn a chat into a reusable working system.

Incluede in: 10-ai-assisted-thinking-and-knowledge-work.md

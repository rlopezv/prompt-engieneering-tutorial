# Cognitive Workflow Diagram

This diagram shows the practical thinking loop used by strong LLM practitioners.

```mermaid
flowchart TD
    A[Problem or goal] --> B[Choose conversation type]
    B --> C[Select prompt pattern]
    C --> D[Generate output with LLM]
    D --> E[Evaluate quality]
    E --> F{Good enough?}
    F -- No --> G[Refine prompt, context, or scope]
    G --> C
    F -- Yes --> H[Convert output into artifact]
    H --> I[Store in notes, docs, repo, code, or checklist]
```

## Reading the diagram

The key lesson is that the LLM is not the whole process. The LLM is one stage inside a
broader workflow of direction, evaluation, and artifact creation.

Include in: 04-workflow-with-ai.md
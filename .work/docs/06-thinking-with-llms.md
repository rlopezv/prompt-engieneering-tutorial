# Thinking with LLMs (Advanced)

## Mental Models

Expert users treat LLMs as:

-   idea generators
-   reasoning partners
-   structure builders
-   critique engines

### Thinking Loop

problem → explore → generate ideas → structure → evaluate → refine →
artifact

------------------------------------------------------------------------

## Advanced Prompting Patterns

### Chain of Thought (CoT)

Encourage step‑by‑step reasoning.

Example:

"Think step by step before answering."

------------------------------------------------------------------------

### Tree of Thought (ToT)

Explore multiple reasoning paths before choosing.

------------------------------------------------------------------------

### ReAct (Reason + Act)

Reason → tool use → observation → reasoning.

------------------------------------------------------------------------

### Reflexion

Solution → self critique → improved solution.

------------------------------------------------------------------------

## Diagram --- Reasoning Loop

``` mermaid
flowchart TD
A[Problem] --> B[Generate reasoning]
B --> C[Evaluate paths]
C --> D[Choose best]
D --> E[Produce solution]
E --> F[Self critique]
F --> G[Refine]
```

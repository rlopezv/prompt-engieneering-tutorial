# AI LLM Workflow Playbook

A practical handbook for **working effectively with Large Language
Models (LLMs)**.

This repository provides a structured approach to:

-   understanding how conversations with LLMs work
-   selecting the right interaction strategy
-   using reusable prompt patterns
-   designing AI-assisted workflows
-   debugging prompts and outputs
-   working effectively with AI assistants such as **ChatGPT, Claude and
    Gemini**

The goal is to move beyond simple Q&A usage and develop a **systematic
workflow for thinking and building with AI**.

------------------------------------------------------------------------

# Why this repository exists

Most people interact with AI assistants using a simple pattern:

question → answer

While useful, this approach **limits the potential of LLMs**.

Expert users instead follow a workflow like:

problem → exploration → idea generation → structuring → evaluation →
refinement → artifact

This repository teaches that workflow.

------------------------------------------------------------------------

# Repository structure

flowchart TD

```mermaid
repo["ai-llm-workflow-playbook"]

repo --> readme["README.md"]
repo --> gitignore[".gitignore"]

repo --> docs

subgraph docs["docs/"]
    index["index.md"]

    c1["01-conversation-types.md"]
    c2["02-when-to-use-each.md"]
    c3["03-prompt-patterns.md"]
    c4["04-workflow-with-ai.md"]
    c5["05-debugging-prompts.md"]

    subgraph diagrams["diagrams/"]
        d1["01-cognitive-workflow.md"]
        d2["02-c4-system-context.md"]
        d3["03-c4-container-view.md"]
        d4["04-c4-component-view.md"]
        d5["05-workflow-map.md"]
    end

    subgraph examples["examples/"]
        e1["conversation-examples.md"]
    end
end
```

All documentation is located under `docs/` and is designed to be read
sequentially.

## Handbook Conceptual Map

The following diagram shows how the different chapters of this handbook connect.

```mermaid
flowchart TD

A["AI LLM Workflow Playbook"]

A --> B["Conversation Types"]
A --> C["Prompt Patterns"]
A --> D["AI Workflow"]
A --> E["Prompt Debugging"]
A --> F["Examples"]
A --> G["System Diagrams"]

B --> B1["Q&A"]
B --> B2["Brainstorming"]
B --> B3["Design Conversations"]
B --> B4["Debugging"]
B --> B5["Tutoring / Coaching"]

C --> C1["Role Prompting"]
C --> C2["Structured Prompts"]
C --> C3["Chain-of-Thought"]
C --> C4["Few-shot Prompting"]

D --> D1["Problem Exploration"]
D --> D2["Idea Generation"]
D --> D3["Structuring"]
D --> D4["Evaluation"]
D --> D5["Refinement"]
D --> D6["Artifact Creation"]

E --> E1["Diagnose Prompt Failures"]
E --> E2["Refine Instructions"]
E --> E3["Improve Output Quality"]

F --> F1["Conversation Examples"]
F --> F2["Prompt Examples"]

G --> G1["Cognitive Workflow"]
G --> G2["C4 System Context"]
G --> G3["Container View"]
G --> G4["Component View"]
G --> G5["Workflow Map"]
```

# LLM Interaction Lifecycle

This diagram represents the typical lifecycle when working effectively
with a Large Language Model (LLM).

Rather than treating AI interaction as a single prompt-response
exchange, the workflow is iterative and structured.

``` mermaid
flowchart TD

A[Problem or Goal]
B[Select Conversation Type]
C[Choose Prompt Pattern]
D[Generate AI Output]
E[Evaluate Output]
F{Output Good Enough?}
G[Refine Prompt or Context]
H[Produce Artifact]
I[Store Artifact in Docs / Code / Notes]

A --> B
B --> C
C --> D
D --> E
E --> F

F -- No --> G
G --> C

F -- Yes --> H
H --> I
```

------------------------------------------------------------------------

# Reading order

1.  docs/index.md\
2.  docs/01-conversation-types.md\
3.  docs/02-when-to-use-each.md\
4.  docs/03-prompt-patterns.md\
5.  docs/04-workflow-with-ai.md\
6.  docs/05-debugging-prompts.md\
7.  docs/diagrams/\*\
8.  docs/examples/conversation-examples.md

------------------------------------------------------------------------

# Key concepts covered

## Conversation Types

-   Q&A
-   Brainstorming
-   Design conversations
-   Debugging
-   Tutoring
-   Coaching
-   Agentic workflows

## Prompt Patterns

Reusable prompt structures including role prompting, structured prompts,
and reasoning prompts.

## AI Cognitive Workflow

problem → brainstorming → design → debugging → refinement → artifact

------------------------------------------------------------------------

# How to use this repository

Use it as:

1.  A **learning handbook**
2.  A **reference for daily AI work**
3.  A **foundation for building AI workflows**

------------------------------------------------------------------------

# License

MIT License

# 09 --- Advanced Prompt Patterns

This chapter introduces **advanced prompting techniques** used to
improve reasoning, planning and reliability when working with Large
Language Models (LLMs).

These patterns are commonly used in:

-   complex analysis
-   planning tasks
-   agent systems
-   research workflows
-   software engineering tasks

The goal is to move from simple prompting to **structured reasoning
workflows**.

------------------------------------------------------------------------

# 1. Chain-of-Thought (CoT)

Chain-of-Thought prompting encourages the model to reason step‑by‑step
before producing a final answer.

Instead of asking directly for a result, you ask the model to show its
reasoning process.

## Template

    Task:
    Solve the following problem.

    Instructions:
    Think through the problem step by step before giving the final answer.

    Problem:
    [INSERT PROBLEM]

## When to use

-   mathematical reasoning
-   planning problems
-   complex explanations
-   decision analysis

## Why it works

Breaking reasoning into steps reduces errors in multi‑stage problems.

------------------------------------------------------------------------

# 2. Self‑Consistency

Self‑consistency improves reliability by generating multiple reasoning
paths and selecting the most consistent result.

## Template

    Task:
    Solve the following problem.

    Instructions:
    Generate several possible reasoning paths and determine which solution
    is most consistent.

    Problem:
    [INSERT PROBLEM]

## When to use

-   difficult reasoning tasks
-   ambiguous problems
-   probabilistic reasoning

------------------------------------------------------------------------

# 3. ReAct (Reason + Act)

ReAct combines reasoning with tool usage.

The model alternates between:

Reason → Action → Observation → Reason

## Template

    Task:
    Solve the problem using reasoning and external tools if necessary.

    Process:
    1. Reason about the problem
    2. Decide on an action
    3. Observe the result
    4. Continue reasoning

    Problem:
    [INSERT PROBLEM]

## Example use cases

-   research workflows
-   web search
-   data analysis
-   agent systems

------------------------------------------------------------------------

# 4. Tree of Thoughts (ToT)

Tree‑of‑Thought expands Chain‑of‑Thought by exploring **multiple
reasoning paths** instead of just one.

## Template

    Task:
    Explore multiple possible approaches to solve the following problem.

    Instructions:
    1. Generate several possible reasoning paths
    2. Evaluate each path
    3. Select the most promising solution

    Problem:
    [INSERT PROBLEM]

## When to use

-   strategic planning
-   design problems
-   complex decision making

------------------------------------------------------------------------

# 5. Reflexion

Reflexion introduces **self‑critique** into the prompting process.

The model first generates an answer, then critiques its own output and
improves it.

## Template

    Step 1:
    Generate a solution to the following problem.

    Step 2:
    Critique the solution. Identify weaknesses.

    Step 3:
    Produce an improved version.

    Problem:
    [INSERT PROBLEM]

## Benefits

-   improves reasoning quality
-   catches mistakes
-   improves clarity

------------------------------------------------------------------------

# 6. Prompt Chaining

Prompt chaining breaks a large task into sequential prompts where each
step feeds the next.

## Example

    Step 1 — Identify key issues
    Step 2 — Analyze each issue
    Step 3 — Propose solutions
    Step 4 — Summarize recommendations

## When to use

-   document creation
-   research workflows
-   large analysis tasks

------------------------------------------------------------------------

# 7. Multi‑Agent Prompting

Multiple AI agents simulate different perspectives.

Example roles:

-   researcher
-   critic
-   planner
-   reviewer

## Template

    Agent 1 — Researcher:
    Generate information about the problem.

    Agent 2 — Analyst:
    Evaluate the research findings.

    Agent 3 — Reviewer:
    Identify weaknesses and propose improvements.

This pattern is common in **agent architectures**.

------------------------------------------------------------------------

# 8. Debate Prompting

Two simulated agents debate opposing viewpoints before producing a final
answer.

## Template

    Agent A:
    Argue in favor of the proposal.

    Agent B:
    Argue against the proposal.

    Moderator:
    Evaluate both arguments and produce a balanced conclusion.

------------------------------------------------------------------------

# 9. Retrieval‑Augmented Prompting

This pattern combines external knowledge retrieval with reasoning.

## Template

    Context:
    [DOCUMENTS OR DATA]

    Task:
    Answer the question using only the information in the context.

    Question:
    [INSERT QUESTION]

This pattern is used in **RAG (Retrieval Augmented Generation)
systems**.

------------------------------------------------------------------------

# 10. Evaluation Prompting

Use AI to evaluate AI outputs.

## Template

    Task:
    Evaluate the following output according to these criteria:

    Criteria:
    - correctness
    - clarity
    - completeness

    Output:
    [INSERT OUTPUT]

------------------------------------------------------------------------

# Diagram --- Advanced Prompting Workflow

``` mermaid
flowchart TD

Problem --> Reasoning
Reasoning --> MultiplePaths
MultiplePaths --> Evaluation
Evaluation --> Refinement
Refinement --> FinalAnswer
```

------------------------------------------------------------------------

# Key Insight

Advanced prompting is not about writing longer prompts.

It is about designing **structured reasoning workflows** that guide the
model toward reliable results.

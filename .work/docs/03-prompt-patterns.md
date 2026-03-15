# Prompt Patterns

## Introduction

A prompt pattern is a reusable structure for interacting with an LLM.

Beginners often improvise every prompt from scratch. That works sometimes, but it causes
inconsistency. Strong practitioners reuse patterns because patterns reduce cognitive load,
improve clarity, and make results more predictable.

## Universal prompt skeleton

A robust practical prompt often contains five elements:

```text
Role
Task
Context
Constraints
Output format
```

### Example

```text
Role: You are a senior AI systems editor.
Task: Help me design a practical handbook for learning prompt engineering.
Context: The handbook is for beginners who are becoming familiar with LLMs.
Constraints: Keep the structure simple, pedagogical, and reusable.
Output format: Provide a proposed table of contents with explanations.
```

Not every prompt needs all five elements, but this skeleton is an excellent default.

## Pattern 1 — Q&A

Use when you need a direct answer.

### Template

```text
What is [concept]?
Explain it for [audience].
Include [example / comparison / analogy].
```

### Example

```text
What is a context window?
Explain it for someone who is new to LLMs.
Include a simple analogy.
```

## Pattern 2 — Brainstorming

Use when you need divergence before selection.

### Template

```text
Give me [N] ideas for [problem].
Include unconventional options.
Do not filter or rank them yet.
```

### Example

```text
Give me 20 ideas for AI study exercises.
Include some unconventional options.
Do not rank them yet.
```

## Pattern 3 — Design conversation

Use when you need to co-build an artifact.

### Template

```text
Help me design [artifact].
Start by asking the questions needed to understand the problem well.
Then propose a first structure.
```

### Example

```text
Help me design a Git-ready repository for learning prompt engineering.
Start by asking what you need to know, then propose the structure.
```

## Pattern 4 — Debugging

Use when there is a failure.

### Template

```text
Here is what I expected:
[expected]

Here is what happened:
[actual]

Here is the context:
[relevant context]

Help me identify the root cause before proposing fixes.
```

### Why this works

It forces clarity between symptoms and diagnosis.

## Pattern 5 — Evaluation

Use when you already have options and need judgment.

### Template

```text
Compare the following options:
[options]

Use these criteria:
[criteria]

Recommend the strongest option and explain the trade-offs.
```

## Pattern 6 — Interview

Use when the AI should gather information from you.

### Template

```text
Interview me to gather the information needed to create [artifact].
Ask one question at a time.
Wait for my answer before continuing.
```

## Pattern 7 — Coaching

Use when you want the AI to improve your thinking rather than answer directly.

### Template

```text
Ask me questions to help me think through [issue].
Do not jump to advice too quickly.
Help me surface assumptions and trade-offs.
```

## Good pattern habits

- ask for one thing at a time
- separate generation from evaluation
- ask for explicit comparisons when choosing
- specify audience and output format
- use examples when style matters

## Practical takeaway

Prompt engineering becomes easier when you stop thinking in terms of isolated prompts and
start thinking in terms of reusable prompt patterns.

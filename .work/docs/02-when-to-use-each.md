# When to Use Each Conversation Type

## Introduction

Understanding the taxonomy is useful. Applying it in real work is what matters.

This document is the practical selector. Its purpose is to answer:

**Which conversation type should I use right now?**

## Fast decision guide

### If you need a direct explanation or fact

Use **Q&A**.

Typical prompts:

- What is retrieval-augmented generation?
- Explain top-p versus temperature.
- Summarize the difference between embeddings and reranking.

### If you want to learn a concept progressively

Use **Tutoring**.

Typical prompts:

- Teach me context windows from first principles.
- Explain function calling as if I am new to APIs.
- Walk me through a simple prompt evaluation setup.

### If you need options, angles, or ideas

Use **Brainstorming**.

Typical prompts:

- Give me 25 ways to use AI in internal workflows.
- Suggest several directions for a prompt engineering playbook.
- Explore unconventional options too.

### If you are building something complex

Use **Design conversation**.

Typical prompts:

- Help me design a repository for AI workflow documentation.
- Help me structure a learning handbook.
- Help me define a reusable prompt library.

### If something is broken or weak

Use **Debugging**.

Typical prompts:

- My prompt produces inconsistent answers. Help me diagnose why.
- The output format keeps drifting.
- The model does not follow my constraints.

### If you need structured self-reflection or decision support

Use **Coaching**.

### If the AI needs to gather structured information from you

Use **Interview**.

### If you want the AI to carry out a bounded sequence of steps

Use **Agentic workflow**.

## Typical sequences in real work

A major insight for effective LLM use is that tasks often require sequences, not a single mode.

### Sequence A — Problem solving

```text
brainstorming -> Q&A -> design -> debugging -> refinement
```

Use this when creating or improving something.

### Sequence B — Learning by building

```text
tutoring -> Q&A -> design -> debugging
```

Use this when learning a concept while applying it.

### Sequence C — Requirement gathering to artifact creation

```text
interview -> design -> refinement
```

Use this when you need the AI to gather information from you first.

## A practical decision tree

1. Do I mainly need information?
   - Yes -> Q&A
2. Do I mainly need understanding over time?
   - Yes -> Tutoring
3. Do I mainly need options before choosing?
   - Yes -> Brainstorming
4. Am I trying to build a structured output?
   - Yes -> Design
5. Is there an observable failure?
   - Yes -> Debugging
6. Do I need better thinking rather than direct answers?
   - Yes -> Coaching
7. Do I want the AI to collect information from me?
   - Yes -> Interview

## Common mistake

One of the most common errors is treating all work as Q&A.

For example, a prompt like:

> Design a complete evaluation workflow for prompt quality.

looks like a question, but it is not really Q&A. It is a **design task**. If you run it as
simple Q&A, the AI may answer quickly but shallowly. A better move is to start a design
conversation and let the solution emerge iteratively.

## Practical takeaway

Choosing the right conversation type is often more important than writing a clever prompt.


## Why Most People Use LLMs in Q&A Mode

One of the most important observations when studying how people use AI assistants
is that **most interactions fall into the Q&A pattern**: a question followed by a single answer.

There are several reasons for this.

### 1. Historical mental models

People approach AI systems with the mental models they already know.

Common analogies include:

- search engines
- documentation lookup
- question‑answer help systems

Because of this, users naturally start with prompts such as:

"What is X?"
"How does Y work?"
"What is the difference between A and B?"

These are all Q&A interactions.

### 2. Interface design

Most LLM interfaces resemble chat systems or messaging tools.

This reinforces the expectation that the interaction pattern is:

```
question → answer
```

Even when the system is capable of much more sophisticated workflows.

### 3. Cognitive simplicity

Q&A is cognitively simple.

It requires:

- no workflow design
- no iteration planning
- no evaluation criteria

This makes it the easiest way to start interacting with AI.

### Why This Limits the Potential of LLMs

Although Q&A is useful, relying on it exclusively creates several limitations.

#### Limited exploration

Q&A assumes the user already knows the correct question.
In many complex tasks, the real challenge is **exploring the problem space**, not answering a predefined question.

#### Premature convergence

Q&A encourages immediate answers.
However, strong workflows typically require:

1. generating multiple options
2. structuring them
3. evaluating trade‑offs
4. refining the result

#### Reduced collaboration

In Q&A mode the AI behaves like an encyclopedia.
In more advanced conversation modes the AI can act as:

- a brainstorming partner
- a design collaborator
- a diagnostic assistant
- a reflective coach

### The Shift in Mental Model

Moving beyond Q&A means shifting from:

```
question → answer
```

to:

```
problem
→ exploration
→ idea generation
→ structuring
→ evaluation
→ refinement
→ artifact
```

This shift is the core idea behind the workflow model used in this repository.

### Practical takeaway

Q&A is an excellent starting point, but **it should rarely be the entire interaction**.

Effective use of LLMs usually involves combining multiple conversation types,
such as:

```
brainstorming → Q&A → design → debugging → refinement
```

Learning to recognize when to move beyond Q&A is one of the key skills in
working effectively with AI.

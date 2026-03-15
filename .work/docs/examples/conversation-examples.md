# Conversation Examples

## Q&A example

**User**

What is a context window in an LLM? Explain it for a beginner and include an analogy.

**AI**

A context window is the amount of text the model can "see" at one time. It includes your
prompt, the conversation history, and any pasted content. A useful analogy is a desk with
limited space: if too many papers are spread out, older pages are no longer visible.

## Brainstorming example

**User**

Give me 15 ideas for practical prompt engineering exercises.
Include some unconventional ones and do not rank them yet.

**AI**

The AI returns a diverse list intended for exploration rather than judgment.

## Design conversation example

**User**

Help me design a Git repository for learning how to work with LLMs.
Start by asking the questions required to understand the goal.

**AI**

The AI begins by gathering the right inputs, then proposes a structure, then helps refine
it iteratively.

## Debugging example

**User**

My prompt should return JSON with four fields, but it often returns only two.

Expected:
All four fields.

Actual:
Two fields are often missing.

Prompt:
Analyze the input and return JSON with fields A, B, C, and D.

Help me identify the root cause before proposing fixes.

**AI**

The AI diagnoses likely causes such as ambiguity, ordering effects, and missing examples.

## Hybrid example

A real advanced workflow can look like this:

1. brainstorm repository structures
2. ask Q&A questions about prompt engineering concepts
3. design the final repository
4. debug weak prompts or confusing sections
5. refine the final handbook

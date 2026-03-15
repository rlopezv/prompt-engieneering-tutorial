# Debugging Prompts

## Introduction

Prompt failures are normal. They are not a sign that AI is useless. They are a sign that
the interaction needs diagnosis.

Prompt debugging is the discipline of identifying why the AI output is weak, inconsistent,
incorrect, incomplete, or misaligned.

## The core debugging loop

A reliable debugging loop is:

1. identify the symptom
2. hypothesize the cause
3. change one thing deliberately
4. test again
5. compare results

## Common prompt failures

### 1. The output is too vague

Possible causes:

- the task is underspecified
- the audience is not defined
- the requested output is too broad

Fix ideas:

- narrow the task
- specify audience
- ask for concrete examples
- constrain the answer format

### 2. The format is not followed

Possible causes:

- the format was implied instead of stated
- the format is complex without an example
- too many instructions compete with each other

Fix ideas:

- state the format explicitly
- provide a mini example
- reduce competing instructions

### 3. Important fields are missing

Possible causes:

- the AI is skipping parts it considers optional
- instructions are ambiguous
- there is no example showing full completeness

Fix ideas:

- describe each field explicitly
- require all fields
- add a worked example

### 4. The answer hallucinates facts

Possible causes:

- the task requires knowledge outside the provided context
- the prompt asks for precision without a grounding source
- the model is filling gaps plausibly

Fix ideas:

- request sources
- supply the source material
- ask the AI to mark uncertainty explicitly

### 5. The conversation degrades over time

Possible causes:

- too much context accumulation
- shifting goals
- mixed tasks in one thread

Fix ideas:

- summarize the state
- start a new thread
- split large tasks into phases
- move good outputs into files

## Debugging template

```text
My prompt is failing.

Expected:
[expected behavior]

Actual:
[actual behavior]

Prompt:
[prompt]

Context:
[relevant context]

Help me diagnose the likely causes in order of probability.
Then propose the smallest change to test first.
```

## A strong debugging habit

Do not change ten things at once.

Change one meaningful variable, test it, then compare. That is how you learn what actually
improves the prompt.

# HOW-TO-USE.md — Workflow guide for building the Prompt Engineering Learning Guide

> Read this before your first session. It explains everything
> you need to know to build the guide from scratch.

---

## What you have

This repository contains three files that work together
as a system for building a 15-level prompt engineering
learning guide using Claude:

| File | What it is | Do I edit it? |
|------|------------|---------------|
| `PROMPT.md` | The full authoring specification | No — never |
| `CHECKPOINT.md` | The session state tracker | Yes — after every session |
| `HOW-TO-USE.md` | This guide | No |

The guide itself (the 15 level files) does not exist yet.
You will generate it across 8 sessions with Claude.

---

## Before your first session

You need to make four decisions and write them down.
Open `CHECKPOINT.md` and fill in the "Filled placeholders"
section with your answers to these questions:

**1. Output language**
What language should the guide be written in?
Examples: English / Spanish / both (English primary,
Spanish translation per level)

**2. Tone**
How should it read?
Examples: practical and direct / conversational /
academic / friendly

**3. Depth**
How detailed should each level be?
Examples: introductory (short, accessible) /
intermediate (thorough, with nuance) /
expert (comprehensive, no hand-holding)

**4. Examples**
What kind of examples should be used?
Examples: real-world business cases / developer
and technical cases / abstract and general /
a mix of both

Also fill in at least one primary source under
"Primary sources" — this is the main reference
for prompt engineering content. A good default is:
- Anthropic documentation — https://docs.anthropic.com

Save `CHECKPOINT.md` once filled.

---

## How a session works

Every session follows the same five steps.

### Step 1 — Open a new conversation in Claude

Do not continue an old conversation. Always start fresh.
Context accumulates and degrades over long conversations —
a clean start keeps the output sharp.

### Step 2 — Paste Block 1 and Block 2

Open `PROMPT.md`. Select all. Copy. Paste into Claude.
Press Shift+Enter (new line without sending).
Open `CHECKPOINT.md`. Select all. Copy. Paste below
the prompt content. Now send.

The message you send looks like this:

```
[full contents of PROMPT.md]

---

[full contents of CHECKPOINT.md]
```

### Step 3 — Confirm before generating

Before asking Claude to generate anything, type:

> "Summarize what we are building and where this
> session starts."

Read the summary. If it matches what you expect,
say "correct, proceed." If anything is off, correct
it before moving on. This step prevents wasted output.

### Step 4 — Generate one level at a time

Ask Claude to generate the first level for this session.
Example:

> "Generate Level 0 following the full specification."

Read the output carefully. When you are satisfied,
say "approved, generate Level 1."

Do not ask for two levels at once. The approval step
between levels is where consistency problems get caught.

When approving, quickly check three things:
- Does the learning objective use a verb appropriate
  for this phase? (Levels 0–3: remember/understand/apply.
  Levels 4–9: analyze/evaluate. Levels 10–14: design/
  create/critique.)
- Does the entry criteria mention the correct prior level?
- Does "what comes next" make sense given what you know
  the following level covers?

If any of these are off, ask Claude to fix them before
approving.

### Step 5 — Close the session properly

Before closing, type:

> "Flag any terms introduced this session that need
> to appear in key terms of a future level, and any
> concepts marked for spiral revisiting. Then give
> me the updated checkpoint."

Copy the updated checkpoint Claude provides.
Open `CHECKPOINT.md`. Replace its contents with
the updated version. Save.

Copy the generated level content into the correct
files in your repository:
- Level 0 → `/guide/level-00-diagnostic/README.md`
- Level 1 → `/guide/level-01-mental-models/README.md`
- And so on.

Commit everything: the new level files and the
updated `CHECKPOINT.md`.

---

## Session plan

| Session | Levels | Approx. time |
|---------|--------|--------------|
| 1 | 0 and 1 | 45–60 min |
| 2 | 2 and 3 | 45–60 min |
| 3 | 4 and 5 | 45–60 min |
| 4 | 6 and 7 | 45–60 min |
| 5 | 8 and 9 | 45–60 min |
| 6 | 10 and 11 | 45–60 min |
| 7 | 12 and 13 | 45–60 min |
| 8 | 14 + index files | 60–90 min |

Total: approximately 7–8 hours across 2–3 weeks
at a comfortable pace.

---

## What to do if something goes wrong

**Claude ignores part of the specification**
Stop. Do not continue. Type:
> "You did not follow [specific section]. Please
> regenerate Level [N] strictly following [section]."

**Claude contradicts something from a prior level**
Stop. Note the contradiction. Type:
> "This contradicts [what was established in Level N].
> Which version is correct? Resolve the conflict
> before proceeding."

**The session runs long and responses get vague**
This means the context is saturating. Stop the session
early. Ask for the updated checkpoint. Start a new
conversation for the remaining level.

**You realize a prior level needs fixing**
Add a consistency flag to `CHECKPOINT.md`:
> ⚠️ Level N / Section X — [what needs to change and why]

At the start of the next session, resolve the flag
before generating new content.

**You want to change the style or depth mid-guide**
Update the filled placeholders in `CHECKPOINT.md`.
Add a note explaining the change. At the next session,
ask Claude to acknowledge the change before generating.

---

## Repository structure when complete

```
/
  PROMPT.md
  CHECKPOINT.md
  HOW-TO-USE.md
  /guide
    README.md
    CHANGELOG.md
    REFERENCES.md
    /level-00-diagnostic/README.md
    /level-01-mental-models/README.md
    /level-02-fundamentals/README.md
    /level-03-core-techniques/README.md
    /level-04-prompt-patterns/README.md
    /level-05-conversation-management/README.md
    /level-06-multimodal/README.md
    /level-07-domain-specific/README.md
    /level-08-iteration-evaluation/README.md
    /level-09-testing-cicd/README.md
    /level-10-auditability/README.md
    /level-11-advanced-architecture/README.md
    /level-12-production/README.md
    /level-13-security-ethics/README.md
    /level-14-collaboration/README.md
```

---

## Your checklist for session 1

- [ ] Read this guide in full
- [ ] Fill the 4 style parameters in CHECKPOINT.md
- [ ] Add at least one primary source in CHECKPOINT.md
- [ ] Save CHECKPOINT.md
- [ ] Open a new Claude conversation
- [ ] Paste PROMPT.md + CHECKPOINT.md as described
- [ ] Ask for a summary before generating
- [ ] Generate Level 0, review, approve
- [ ] Generate Level 1, review, approve
- [ ] Request updated checkpoint before closing
- [ ] Save Level 0 and Level 1 files to repository
- [ ] Update CHECKPOINT.md with the new version
- [ ] Commit all changes

You are ready to start.

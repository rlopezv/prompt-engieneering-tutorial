# WORKING-IN-CHAT.md — Guide for authoring this guide inside Claude or ChatGPT

This document explains how to manage the full development of this guide
using a chat-based AI tool (Claude, ChatGPT or similar) as the only
authoring environment — no API, no scripts, no automation.

---

## The core challenge

Chat tools have no memory between conversations. Every session starts
blank. The discipline that Git provides through branches and commits
must be replicated manually through checkpoints, naming conventions
and a consistent ritual.

There are three things that will go wrong if you improvise:

1. The model will lose context and generate content inconsistent
   with prior levels.
2. You will lose track of what has been approved, what is pending
   and what needs fixing.
3. The guide will accumulate silent inconsistencies that are hard
   to find and fix later.

This guide prevents all three.

---

## What you need before starting

### Your working folder (local or cloud)

Create a folder with this structure before session 1:

```
/project
  /sessions
    session-01/
    session-02/
    ...
  /approved
    level-00-diagnostic.md
    level-01-mental-models.md
    ...
  /pending-review
    [levels awaiting your approval]
  CHECKPOINT.md
  PROMPT.md
  ISSUES.md
```

`/sessions` — raw output from each chat session, saved as-is.
`/approved` — levels you have reviewed and accepted.
`/pending-review` — levels generated but not yet reviewed.
`CHECKPOINT.md` — current state (same file from AUTHORING/).
`PROMPT.md` — the authoring system (same file from AUTHORING/).
`ISSUES.md` — your running list of consistency problems to fix.

### Your tools

A text editor (VS Code, Obsidian, Notion, or even a Google Doc).
A way to copy-paste cleanly between the chat and your folder.
That is all.

---

## Session ritual — step by step

### Before opening the chat

1. Open `CHECKPOINT.md`. Read the current state section.
   Confirm which levels are done and which session you are on.
2. Open `ISSUES.md`. Check for any unresolved consistency flags.
   If there are flags, you will resolve them before generating
   new content this session.
3. Open `PROMPT.md`. Keep it open — you will copy it in full
   as the first message of the session.

### Opening the session

Start a new conversation. Never continue an old one.

Send two messages, in this order:

**Message 1 — the full authoring system:**
Copy the entire contents of `PROMPT.md` and paste it.
Send it alone, without anything else.

**Message 2 — the current checkpoint:**
Copy the entire contents of `CHECKPOINT.md` and paste it.
Add at the end:

> "Confirm you have read both blocks. Summarize what we are
> building, what has been completed, and what this session
> will produce. Do not generate any content until I approve
> your summary."

Read the summary. If anything is wrong, correct it before
proceeding. This is your last chance to catch a
misunderstanding before it becomes 800 words of wrong content.

### Resolving issues first

If `ISSUES.md` has unresolved flags, handle them before
generating new levels. Say:

> "Before we start new content, I need to fix an issue
> in a prior level. [Paste the issue description from ISSUES.md].
> Regenerate only the affected section."

Copy the corrected section. Update the approved level file.
Mark the issue as resolved in `ISSUES.md`.

### Generating content

Ask for one level at a time:

> "Generate Level 0 following the full specification."

Wait for the full output. Do not interrupt mid-generation.

When the output arrives, do not immediately ask for the next
level. Read it first.

### Reviewing output

For each generated level, check these five things before approving:

| Check | What to look for |
|-------|-----------------|
| Bloom's verb | Does the learning objective use the right verb for this phase? (Levels 0–3: remember/understand/apply. Levels 4–9: analyze/evaluate. Levels 10–14: design/create/critique.) |
| Entry criteria | Does it reference the correct prior level by name and number? |
| Key terms | Are all new terms defined? Are any terms used before being defined? |
| What comes next | Is it consistent with what you know the following level will cover? |
| Tips and warnings | Are any tips contradicting something established in a prior level? |

If any check fails, do not approve. Say:

> "There is an issue with [section]. [Describe the problem].
> Please fix only that section and resend it."

Do not ask for a full regeneration unless the whole level
is structurally wrong — partial fixes preserve the rest
of the good output.

### Approving a level

When satisfied, say:

> "Approved. Save Level [N] to memory for this session.
> Before generating the next level, flag any terms introduced
> in Level [N] that will need to appear in key terms of a
> future level."

Copy the approved content. Save it to `/approved/level-NN-title.md`.
Note any flagged terms in `CHECKPOINT.md` under "Handoff note".

Then ask for the next level:

> "Generate Level [N+1] following the full specification."

### Closing the session

After both levels are approved, say:

> "Session complete. Please give me:
> 1. The updated CHECKPOINT.md reflecting this session.
> 2. Any consistency flags for prior levels discovered
>    during this session.
> 3. Any spiral concepts introduced that must resurface
>    in future levels."

Copy the updated checkpoint. Replace the contents of your
local `CHECKPOINT.md` with it.

Add any consistency flags to `ISSUES.md` in this format:

```
## [Date] — Flagged during Session N
Level [N] / Section [X]
Problem: [description]
Status: unresolved
```

Save all approved level files to the repository.

---

## Managing the context window

The context window is the biggest practical constraint when
working in a chat tool. Here is how to manage it:

### Signs that context is saturating

- The model starts ignoring sections of the specification.
- Generated content contradicts something from earlier
  in the same session.
- Responses get shorter or more generic.
- The model "forgets" a term you defined two exchanges ago.

If you see any of these signs, stop. Do not try to push
through. Close the session, update the checkpoint, and
start a new conversation.

### Preventive measures

Never paste large amounts of additional context mid-session.
If you need to reference a prior level, paste only the
specific section you need, not the whole file.

Avoid long correction loops. If you have sent more than
three correction requests in a row for the same level,
close the session and restart. Something structural is
wrong and more prompting will not fix it.

Keep your messages short. The prompt and checkpoint already
consume a large portion of the context. Every word you add
after that reduces the space available for generation.

### When to split a session early

If the first level of a session runs unusually long
(many corrections, complex content), consider closing
after that single level rather than pushing to generate
the second. A clean level is worth more than two
degraded ones.

---

## Differences between Claude and ChatGPT

Both tools work with this workflow, but there are
practical differences to know:

### Memory

**ChatGPT** has an optional persistent memory feature.
If enabled, it may carry fragments of prior sessions into
new ones — this can help or confuse. Recommended: disable
memory for this project and rely entirely on the checkpoint.

**Claude** has no persistent memory by default in the
standard interface. Each session is fully blank.
The checkpoint is the only continuity mechanism.

### Context window size

Both tools have large context windows sufficient for this
workflow. The limiting factor is not window size but
output quality — long contexts make the model less precise,
not unable to respond.

### Instruction following

**Claude** tends to follow structured specifications
(like PROMPT.md) more literally and consistently.
It is less likely to improvise section names or reorder
content. Recommended for this project.

**ChatGPT** may be more creative in interpretation, which
can produce richer examples but also more structural drift.
If using ChatGPT, add this line to the end of your opening
message:

> "Follow the structure exactly as specified. Do not
> rename sections, reorder them, or add sections not
> defined in the specification."

### File handling

Both tools allow you to upload files. You can upload
`PROMPT.md` and `CHECKPOINT.md` as attachments instead
of pasting them as text. This saves context space.
Test this in your first session to confirm the tool
reads the uploaded files correctly before relying on it.

---

## ISSUES.md format

Keep this file throughout the project. It is your
quality control log.

```markdown
# ISSUES.md — Consistency log

## Open issues

### [Date] — Flagged during Session N
- Level: [N]
- Section: [X]
- Problem: [description]
- Status: unresolved

## Resolved issues

### [Date] — Resolved in Session N
- Level: [N]
- Section: [X]
- Problem: [description]
- Fix applied: [what was changed]
- Status: resolved
```

Review open issues at the start of every session.
Never carry more than two unresolved issues into a
new session — fix them first.

---

## Connecting to Git

Working in a chat tool does not mean abandoning Git.
The two workflows are compatible:

After each approved session, copy the generated level
files into your local repository and commit them
following the Git workflow in `AUTHORING/WORKFLOW.md`.

The chat tool is your drafting environment.
Git is your version control system.
The checkpoint is the bridge between them.

A practical cadence:

1. Draft in chat (one session = one or two levels approved)
2. Review locally (read the markdown files in your editor)
3. Commit to the `session/NN` branch
4. Merge to `develop` at the end of the session

---

## Quick reference card

| Situation | What to do |
|-----------|------------|
| Starting a session | New conversation. Paste PROMPT.md, then CHECKPOINT.md. Ask for summary. |
| Approving a level | Copy to /approved/. Note flagged terms in checkpoint. |
| Context saturating | Stop. Update checkpoint. Start new conversation. |
| Consistency flag found | Add to ISSUES.md. Resolve before generating new levels. |
| Session complete | Get updated checkpoint. Save files. Commit to Git. |
| Model drifts from spec | Stop. Restate the specific rule being broken. |
| Two+ failed corrections | Close session. Restart. Something structural is wrong. |

---

## Checklist for session 1

- [ ] Create local /project folder structure
- [ ] Copy PROMPT.md and CHECKPOINT.md into /project
- [ ] Create empty ISSUES.md
- [ ] Fill style parameters in CHECKPOINT.md
- [ ] Open a new conversation (Claude or ChatGPT)
- [ ] Send PROMPT.md as message 1
- [ ] Send CHECKPOINT.md as message 2 with summary request
- [ ] Confirm summary before generating
- [ ] Generate Level 0, review against the 5 checks, approve
- [ ] Generate Level 1, review against the 5 checks, approve
- [ ] Request updated checkpoint and flags before closing
- [ ] Save approved files to /approved/
- [ ] Update local CHECKPOINT.md
- [ ] Update ISSUES.md with any flags
- [ ] Commit to Git session branch

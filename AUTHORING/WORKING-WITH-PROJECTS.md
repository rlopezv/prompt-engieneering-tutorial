# WORKING-WITH-PROJECTS.md — Guide for authoring using Claude Projects or ChatGPT Projects

This document explains how to adapt the authoring workflow when using
the Projects feature available in Claude (claude.ai) or ChatGPT (Plus/Team/Enterprise).
Read this alongside `WORKING-IN-CHAT.md` — this guide covers only what changes
when Projects are available.

---

## What Projects change

Both tools offer a Projects feature that provides two capabilities
not available in standard conversations:

**Persistent instructions** — a system-level prompt that applies
automatically to every conversation opened inside the project.
This is where `PROMPT.md` lives permanently, without needing
to be pasted at the start of each session.

**Persistent files / knowledge** — documents uploaded to the project
that the model can reference across all conversations within it.
This is where `CHECKPOINT.md`, approved level files and `ISSUES.md`
can live, accessible without manual pasting.

Together, these two features eliminate the two-block opening ritual
and reduce the per-session overhead significantly.

---

## How to set up the project

### Step 1 — Create the project

In Claude: go to claude.ai, create a new Project, give it a name
(e.g. "Prompt Engineering Learning Guide").

In ChatGPT: go to chatgpt.com, create a new Project from the
sidebar, give it a name.

### Step 2 — Add the persistent instruction (Project Instructions)

This replaces pasting `PROMPT.md` at the start of every session.

Open the project settings and paste the full contents of `PROMPT.md`
into the instructions field. This content will be applied automatically
to every conversation you open inside the project.

**Important:** Both tools have a character limit on project instructions.
If `PROMPT.md` exceeds the limit, use this condensed version instead
and upload the full `PROMPT.md` as a project file:

```
You are an expert in prompt engineering and instructional design.
You are helping build a 15-level learning guide following the
specification in PROMPT.md (uploaded). Apply it exactly.
Before generating any level content, confirm you have read
PROMPT.md and the current CHECKPOINT.md. Ask me to confirm
the session target before proceeding.
```

### Step 3 — Upload project files

Upload these files to the project knowledge base:

| File | Purpose |
|------|---------|
| `PROMPT.md` | Full authoring specification (if too long for instructions) |
| `CHECKPOINT.md` | Current session state — update and re-upload after every session |
| `ISSUES.md` | Consistency flag log — update and re-upload when flags are added or resolved |

Do not upload approved level files to the project unless you
need the model to reference prior content for consistency checks.
The context window fills quickly — keep project files lean.

---

## How the session ritual changes

With Projects, the opening ritual simplifies to a single message:

> "Open CHECKPOINT.md. Summarize the current state and confirm
> the target for this session. Do not generate any content
> until I approve your summary."

You no longer need to paste `PROMPT.md` or `CHECKPOINT.md` —
the project provides them automatically. Everything else in the
session ritual remains the same.

---

## Key differences between Claude Projects and ChatGPT Projects

### Claude Projects

**What persists:** Project instructions and uploaded files.
Each conversation within the project starts with the instructions
applied and the files accessible.

**Memory:** Claude does not have persistent memory between
conversations by default, even inside a project. The model
reads the project files at the start of each conversation
but does not remember what was generated in prior conversations
unless it is captured in an uploaded file.

**Implication for this workflow:** After each session, update
`CHECKPOINT.md` locally and re-upload it to the project.
This is your continuity mechanism — the model reads the
updated checkpoint at the start of the next session and
knows exactly where to resume.

**File access:** Claude can reference uploaded files but
cannot edit them. You manage file versions locally and
re-upload when they change.

**Recommended approach:**
- `PROMPT.md` in project instructions (or as uploaded file if too long)
- `CHECKPOINT.md` uploaded and re-uploaded after every session
- `ISSUES.md` uploaded and re-uploaded when it changes
- One conversation per session — close and open a new one each time

### ChatGPT Projects

**What persists:** Project instructions, uploaded files,
and optionally persistent memory (if enabled).

**Memory:** ChatGPT's memory feature, when enabled inside
a project, can carry context forward between conversations
automatically. This is powerful but requires active management
— the model may remember things you want to override
or forget things you want to retain.

**Implication for this workflow:** If memory is enabled,
explicitly tell the model at the start of each session:

> "The authoritative state for this session is in CHECKPOINT.md.
> Ignore any memory that conflicts with it."

**File access:** ChatGPT can reference and quote from uploaded
files but cannot edit them directly.

**Recommended approach:**
- `PROMPT.md` in project instructions
- `CHECKPOINT.md` uploaded and re-uploaded after every session
- Memory enabled but always overridden by checkpoint on session start
- One conversation per session unless the session is very short

---

## What still does not change

Even with Projects, these rules from `WORKING-IN-CHAT.md` still apply:

**One conversation per session.** Projects persist files and
instructions across conversations, but a single conversation
still has a finite context window. Long conversations still
degrade. Start a new conversation for each authoring session.

**One level at a time.** The approval step between levels
is a quality gate, not an efficiency bottleneck. Do not skip it.

**Update CHECKPOINT.md after every session.** The project file
system does not update automatically. You must download or copy
the updated checkpoint, edit it locally, and re-upload it.
If you skip this step, the next session will start from stale state.

**ISSUES.md is still your responsibility.** The model will flag
consistency issues but will not maintain the issues log for you.
Update it manually after every session.

**Context saturation still happens.** A project does not expand
the context window — it just pre-fills part of it with instructions
and files. Watch for the same saturation signals described in
`WORKING-IN-CHAT.md` and close the session early if needed.

---

## Updated local folder structure

With Projects, the `/sessions` folder becomes less important
because the project retains the instruction context. But you
still need local copies of everything:

```
/project
  /approved
    level-00-diagnostic.md
    level-01-mental-models.md
    ...
  /pending-review
    [levels awaiting your approval]
  /project-files
    PROMPT.md           ← master copy, upload to project
    CHECKPOINT.md       ← update locally, re-upload after each session
    ISSUES.md           ← update locally, re-upload when it changes
  WORKING-IN-CHAT.md
  WORKING-WITH-PROJECTS.md
```

The `/project-files` folder is your local master. The project
tool holds the working copies. They must always be in sync.

---

## Re-upload checklist (end of every session)

- [ ] Copy the updated CHECKPOINT.md from the chat
- [ ] Replace the local `/project-files/CHECKPOINT.md`
- [ ] Delete the old CHECKPOINT.md from the project file list
- [ ] Upload the new CHECKPOINT.md to the project
- [ ] If ISSUES.md changed: repeat the same steps for ISSUES.md
- [ ] Save approved level files to `/approved/`
- [ ] Commit to Git following WORKFLOW.md

---

## Which approach degrades faster

Independent conversations degrade faster than Projects, and the reason
is structural: every independent session must paste `PROMPT.md` and
`CHECKPOINT.md` in full as the opening messages. That content consumes
a large portion of the context window before a single word of level
content is generated. The working space available for actual generation
is smaller from the very first message.

With Projects, the instructions and files live outside the conversation
context. The model loads them at initialization but they do not occupy
the same token budget as conversational content. The working context
window is effectively larger for the same amount of generated output.

**In practice for this guide:**

In an independent conversation, by the time you have pasted both blocks,
confirmed the summary, generated Level N and gone through two or three
correction cycles, you may already be at 40–50% of the context window
before starting Level N+1. The second level of the session is always
generated under more pressure than the first.

In a project conversation, that same point in the session leaves
significantly more headroom. The second level is generated under
conditions closer to those of the first.

**However — Projects are not immune**

The degradation pattern is the same, just delayed. A long project
conversation with many corrections, long outputs and back-and-forth
exchanges will still saturate. The difference is one of degree, not kind.

There is also a subtler risk specific to Projects: false confidence.
Because the project feels more stable — instructions always present,
files always accessible — there is a temptation to push conversations
longer than you should. Independent conversations impose a natural
discipline because you feel the constraint from the start. Projects
can lull you into staying in one conversation two or three levels too long.

**The honest ranking:**

Projects degrade more slowly and are the better choice for this guide.
But the single most effective protection against degradation in either
approach is the same: keeping conversations short and disciplined —
one or two levels per conversation, no exceptions, regardless of how
well the session seems to be going.

---

## When to use Projects vs standard chat

| Situation | Recommendation |
|-----------|----------------|
| Solo author, 8 sessions, no team | Claude or ChatGPT Projects |
| Multiple authors or reviewers | Standard chat + Git as the shared source of truth |
| You want maximum spec fidelity | Claude Projects (follows structured instructions more literally) |
| You want richer examples and variation | ChatGPT Projects |
| You hit the project instructions character limit | Upload PROMPT.md as a file, use condensed instructions |
| Sessions are running long and degrading | Switch to standard chat with manual paste — less pre-loaded context |

---

## Quick reference card

| Situation | What to do |
|-----------|------------|
| First session setup | Add PROMPT.md to project instructions. Upload CHECKPOINT.md and ISSUES.md. |
| Opening a session | New conversation inside the project. Ask for summary from CHECKPOINT.md. |
| Approving a level | Copy to /approved/. Note flagged terms in local CHECKPOINT.md. |
| Closing a session | Get updated checkpoint. Re-upload to project. Save files. Commit to Git. |
| CHECKPOINT.md out of sync | Always re-upload after every session — do not skip this step. |
| Model ignores the spec | Re-state the specific rule. Reference the section in PROMPT.md by name. |
| Context saturating | Close conversation. Start a new one inside the same project. |
| Conflict between memory and checkpoint | Tell the model: "The checkpoint is authoritative. Ignore conflicting memory." |

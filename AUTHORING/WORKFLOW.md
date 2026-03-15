# WORKFLOW.md — Git workflow for the Prompt Engineering Learning Guide

This document describes the branch strategy, conversation-to-branch mapping,
session timing, commit conventions and publishing milestones for building
and maintaining this guide.

---

## Authoring approaches and Git

The Git workflow described here is identical regardless of which authoring
approach you use. What changes between approaches is what happens *inside*
each conversation — not the branches, commits or merges.

### The two approaches

**Independent conversations** (documented in `WORKING-IN-CHAT.md`)
Each conversation starts completely blank. You paste `PROMPT.md` and
`CHECKPOINT.md` manually at the start of every conversation. The context
window fills faster because the specification consumes token budget
before any level content is generated.

**Claude Projects or ChatGPT Projects** (documented in `WORKING-WITH-PROJECTS.md`)
`PROMPT.md` lives permanently in the project instructions. `CHECKPOINT.md`
and `ISSUES.md` are uploaded as project files and refreshed after each
conversation. The context window degrades more slowly because the
specification does not consume conversational token budget.

### What is the same in both approaches

- One Git branch per conversation (`session/NN-levels-N-N`)
- One commit per approved level file
- One commit for the updated `CHECKPOINT.md` at the end
- The same merge strategy into `develop`
- The same publish milestones and tags on `main`

### What differs between approaches

| | Independent conversations | Projects |
|---|---|---|
| Opening ritual | Paste `PROMPT.md` + `CHECKPOINT.md` | Ask model to read `CHECKPOINT.md` from project files |
| Context budget | Smaller — spec consumes token budget | Larger — spec lives outside conversation context |
| Degradation speed | Faster | Slower — but not immune |
| CHECKPOINT.md update | Copy from chat, save locally | Copy from chat, save locally, re-upload to project |
| ISSUES.md update | Save locally | Save locally, re-upload to project |
| Fix conversations | Paste relevant spec section manually | Open short conversation inside the project |

### When to create the Git branch

In both approaches, create the session branch **before** opening the
conversation — not after. This ensures that if anything goes wrong
mid-conversation, the branch exists and partial work can be committed
to it without losing context.

```bash
# Always do this first, before opening the conversation
git checkout develop
git checkout -b session/NN-levels-N-N
# → then open the conversation
```

### When to commit

Commit **after** the conversation closes and you have reviewed the
generated files locally — not during the conversation. The conversation
is the drafting environment. Git is the record of what was accepted.

The only exception is a very long session where you want to save
intermediate progress: commit approved level files as they are accepted,
then commit the updated `CHECKPOINT.md` when the conversation closes.

---

## Branch strategy

```
main
└── develop
    ├── session/01-levels-0-1
    ├── session/02-levels-2-3
    ├── session/03-levels-4-5
    ├── session/04-levels-6-7
    ├── session/05-levels-8-9
    ├── session/06-levels-10-11
    ├── session/07-levels-12-13
    ├── session/08-level-14-index
    └── fix/level-N-section-X
```

**`main`** — published, stable content only. Every merge into main represents
a releasable state of the guide. Never commit directly to main.

**`develop`** — integration branch. All session branches merge here first.
Acts as the staging area where consistency across levels can be verified
before publishing.

**`session/NN-levels-N-N`** — one branch per authoring conversation.
Created from develop before opening the conversation, merged back into
develop after the conversation closes and files are reviewed locally.

**`fix/level-N-section-X`** — one branch per consistency fix. Created from
develop when a ⚠️ consistency flag needs to be resolved. Short-lived —
one dedicated fix conversation, then merged and deleted.

---

## Conversation-to-branch mapping

Each section below describes one conversation (session), the branch it
lives on, when to create and close the branch, what to commit, and
whether it triggers a publish to main.

---

### Conversation 1 — Levels 0 and 1

| Field | Value |
|-------|-------|
| Branch | `session/01-levels-0-1` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate and approve Level 0 and Level 1 |
| Phase | Foundation |
| Files to commit | `guide/level-00-diagnostic/README.md` |
| | `guide/level-01-mental-models/README.md` |
| | `AUTHORING/CHECKPOINT.md` (updated) |
| When to merge | After the conversation closes and files are reviewed locally |
| Merge into | `develop` |
| Publish to main? | Yes — Foundation phase complete |
| Tag | `v0.1.0` |

```bash
git checkout develop && git checkout -b session/01-levels-0-1
# → open conversation 1, generate Levels 0 and 1, close conversation
git add guide/level-00-diagnostic/README.md
git commit -m "content: add Level 0 — Diagnostic and entry point"
git add guide/level-01-mental-models/README.md
git commit -m "content: add Level 1 — Mental models and LLM intuition"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: update checkpoint after conversation 1"
git checkout develop
git merge --no-ff session/01-levels-0-1 -m "session: merge levels 0 and 1"
git branch -d session/01-levels-0-1
# publish Foundation phase
git checkout main
git merge --no-ff develop -m "release: Foundation phase complete (levels 0–1)"
git tag -a v0.1.0 -m "Foundation phase complete"
git push origin main --tags
git checkout develop
```

---

### Conversation 2 — Levels 2 and 3

| Field | Value |
|-------|-------|
| Branch | `session/02-levels-2-3` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate and approve Level 2 and Level 3 |
| Phase | Core skills |
| Files to commit | `guide/level-02-fundamentals/README.md` |
| | `guide/level-03-core-techniques/README.md` |
| | `AUTHORING/CHECKPOINT.md` (updated) |
| When to merge | After the conversation closes and files are reviewed locally |
| Merge into | `develop` |
| Publish to main? | No — wait for Core skills phase to complete (conversation 3) |

```bash
git checkout develop && git checkout -b session/02-levels-2-3
# → open conversation 2, generate Levels 2 and 3, close conversation
git add guide/level-02-fundamentals/README.md
git commit -m "content: add Level 2 — Fundamentals"
git add guide/level-03-core-techniques/README.md
git commit -m "content: add Level 3 — Core techniques"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: update checkpoint after conversation 2"
git checkout develop
git merge --no-ff session/02-levels-2-3 -m "session: merge levels 2 and 3"
git branch -d session/02-levels-2-3
```

---

### Conversation 3 — Levels 4 and 5

| Field | Value |
|-------|-------|
| Branch | `session/03-levels-4-5` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate and approve Level 4 and Level 5 |
| Phase | Core skills |
| Files to commit | `guide/level-04-prompt-patterns/README.md` |
| | `guide/level-05-conversation-management/README.md` |
| | `AUTHORING/CHECKPOINT.md` (updated) |
| When to merge | After the conversation closes and files are reviewed locally |
| Merge into | `develop` |
| Publish to main? | Yes — Core skills phase complete |
| Tag | `v0.2.0` |

```bash
git checkout develop && git checkout -b session/03-levels-4-5
# → open conversation 3, generate Levels 4 and 5, close conversation
git add guide/level-04-prompt-patterns/README.md
git commit -m "content: add Level 4 — Prompt patterns"
git add guide/level-05-conversation-management/README.md
git commit -m "content: add Level 5 — Conversation management"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: update checkpoint after conversation 3"
git checkout develop
git merge --no-ff session/03-levels-4-5 -m "session: merge levels 4 and 5"
git branch -d session/03-levels-4-5
# publish Core skills phase
git checkout main
git merge --no-ff develop -m "release: Core skills phase complete (levels 2–5)"
git tag -a v0.2.0 -m "Core skills phase complete"
git push origin main --tags
git checkout develop
```

---

### Conversation 4 — Levels 6 and 7

| Field | Value |
|-------|-------|
| Branch | `session/04-levels-6-7` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate and approve Level 6 and Level 7 |
| Phase | Engineering practice |
| Files to commit | `guide/level-06-multimodal/README.md` |
| | `guide/level-07-domain-specific/README.md` |
| | `AUTHORING/CHECKPOINT.md` (updated) |
| When to merge | After the conversation closes and files are reviewed locally |
| Merge into | `develop` |
| Publish to main? | No — wait for Engineering practice phase to complete |

```bash
git checkout develop && git checkout -b session/04-levels-6-7
# → open conversation 4, generate Levels 6 and 7, close conversation
git add guide/level-06-multimodal/README.md
git commit -m "content: add Level 6 — Multimodal prompting"
git add guide/level-07-domain-specific/README.md
git commit -m "content: add Level 7 — Domain-specific prompting"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: update checkpoint after conversation 4"
git checkout develop
git merge --no-ff session/04-levels-6-7 -m "session: merge levels 6 and 7"
git branch -d session/04-levels-6-7
```

---

### Conversation 5 — Levels 8 and 9

| Field | Value |
|-------|-------|
| Branch | `session/05-levels-8-9` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate and approve Level 8 and Level 9 |
| Phase | Engineering practice |
| Files to commit | `guide/level-08-iteration-evaluation/README.md` |
| | `guide/level-09-testing-cicd/README.md` |
| | `AUTHORING/CHECKPOINT.md` (updated) |
| When to merge | After the conversation closes and files are reviewed locally |
| Merge into | `develop` |
| Publish to main? | No — wait for Engineering practice phase to complete |

```bash
git checkout develop && git checkout -b session/05-levels-8-9
# → open conversation 5, generate Levels 8 and 9, close conversation
git add guide/level-08-iteration-evaluation/README.md
git commit -m "content: add Level 8 — Iteration, evaluation and debugging"
git add guide/level-09-testing-cicd/README.md
git commit -m "content: add Level 9 — Prompt testing and CI/CD"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: update checkpoint after conversation 5"
git checkout develop
git merge --no-ff session/05-levels-8-9 -m "session: merge levels 8 and 9"
git branch -d session/05-levels-8-9
```

---

### Conversation 6 — Levels 10 and 11

| Field | Value |
|-------|-------|
| Branch | `session/06-levels-10-11` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate and approve Level 10 and Level 11 |
| Phase | Engineering practice → Advanced and operational |
| Files to commit | `guide/level-10-auditability/README.md` |
| | `guide/level-11-advanced-architecture/README.md` |
| | `AUTHORING/CHECKPOINT.md` (updated) |
| When to merge | After the conversation closes and files are reviewed locally |
| Merge into | `develop` |
| Publish to main? | Yes — Engineering practice phase complete |
| Tag | `v0.3.0` |

```bash
git checkout develop && git checkout -b session/06-levels-10-11
# → open conversation 6, generate Levels 10 and 11, close conversation
git add guide/level-10-auditability/README.md
git commit -m "content: add Level 10 — Auditability and traceability"
git add guide/level-11-advanced-architecture/README.md
git commit -m "content: add Level 11 — Advanced architecture"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: update checkpoint after conversation 6"
git checkout develop
git merge --no-ff session/06-levels-10-11 -m "session: merge levels 10 and 11"
git branch -d session/06-levels-10-11
# publish Engineering practice phase
git checkout main
git merge --no-ff develop -m "release: Engineering practice phase complete (levels 6–10)"
git tag -a v0.3.0 -m "Engineering practice phase complete"
git push origin main --tags
git checkout develop
```

---

### Conversation 7 — Levels 12 and 13

| Field | Value |
|-------|-------|
| Branch | `session/07-levels-12-13` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate and approve Level 12 and Level 13 |
| Phase | Advanced and operational |
| Files to commit | `guide/level-12-production/README.md` |
| | `guide/level-13-security-ethics/README.md` |
| | `AUTHORING/CHECKPOINT.md` (updated) |
| When to merge | After the conversation closes and files are reviewed locally |
| Merge into | `develop` |
| Publish to main? | No — wait for final conversation |

```bash
git checkout develop && git checkout -b session/07-levels-12-13
# → open conversation 7, generate Levels 12 and 13, close conversation
git add guide/level-12-production/README.md
git commit -m "content: add Level 12 — Prompting in production"
git add guide/level-13-security-ethics/README.md
git commit -m "content: add Level 13 — Security, ethics and control"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: update checkpoint after conversation 7"
git checkout develop
git merge --no-ff session/07-levels-12-13 -m "session: merge levels 12 and 13"
git branch -d session/07-levels-12-13
```

---

### Conversation 8 — Level 14 and index files and appendices

| Field | Value |
|-------|-------|
| Branch | `session/08-level-14-index` |
| Created from | `develop` |
| When to create | Immediately before opening the conversation |
| Conversation target | Generate Level 14, all appendices (A–H), finalize guide/README.md, CHANGELOG.md and REFERENCES.md |
| Phase | Advanced and operational — guide complete |
| Files to commit | `guide/level-14-collaboration/README.md` |
| | `guide/appendices/appendix-a-glossary.md` |
| | `guide/appendices/appendix-b-pattern-catalogue.md` |
| | `guide/appendices/appendix-c-ai-assistants.md` |
| | `guide/appendices/appendix-d-templates-library.md` |
| | `guide/appendices/appendix-e-evaluation-rubrics.md` |
| | `guide/appendices/appendix-f-model-reference.md` |
| | `guide/appendices/appendix-g-further-reading.md` |
| | `guide/appendices/appendix-h-changelog-practitioners.md` |
| | `guide/README.md` (final index with all levels and appendices linked) |
| | `CHANGELOG.md` (complete version history) |
| | `REFERENCES.md` (all per-level sources consolidated) |
| | `AUTHORING/CHECKPOINT.md` (final state) |
| When to merge | After full review of Level 14, all appendices and all index files |
| Merge into | `develop` |
| Publish to main? | Yes — guide complete |
| Tag | `v1.0.0` |

```bash
git checkout develop && git checkout -b session/08-level-14-index
# → open conversation 8, generate Level 14 and appendices A–H, close conversation
git add guide/level-14-collaboration/README.md
git commit -m "content: add Level 14 — Collaboration and evolution"
git add guide/appendices/appendix-a-glossary.md
git commit -m "content: add Appendix A — Glossary"
git add guide/appendices/appendix-b-pattern-catalogue.md
git commit -m "content: add Appendix B — Prompt pattern catalogue"
git add guide/appendices/appendix-c-ai-assistants.md
git commit -m "content: add Appendix C — AI assistants overview"
git add guide/appendices/appendix-d-templates-library.md
git commit -m "content: add Appendix D — Prompt templates library"
git add guide/appendices/appendix-e-evaluation-rubrics.md
git commit -m "content: add Appendix E — Evaluation rubrics"
git add guide/appendices/appendix-f-model-reference.md
git commit -m "content: add Appendix F — Model reference card"
git add guide/appendices/appendix-g-further-reading.md
git commit -m "content: add Appendix G — Further reading by level"
git add guide/appendices/appendix-h-changelog-practitioners.md
git commit -m "content: add Appendix H — Changelog for practitioners"
git add guide/README.md
git commit -m "docs: finalize guide index with all levels and appendices"
git add CHANGELOG.md REFERENCES.md
git commit -m "chore: finalize changelog and references"
git add AUTHORING/CHECKPOINT.md
git commit -m "chore: final checkpoint — guide complete"
git checkout develop
git merge --no-ff session/08-level-14-index \
  -m "session: merge level 14, appendices A–H and index files"
git branch -d session/08-level-14-index
# publish complete guide
git checkout main
git merge --no-ff develop -m "release: guide complete — all 15 levels and appendices A–H"
git tag -a v1.0.0 -m "Guide complete — all 15 levels and appendices A–H"
git push origin main --tags
git checkout develop
```

---

## Fix conversations

When a ⚠️ consistency flag requires correcting a prior level, open a
dedicated fix conversation — separate from any session conversation.

A fix conversation is short and focused: paste only the relevant section
of `PROMPT.md` and the specific level file that needs correcting.
Do not generate new level content in a fix conversation.

```bash
# 1. Branch from develop
git checkout develop
git checkout -b fix/level-3-entry-criteria

# → open a dedicated fix conversation
# → paste only the relevant prompt spec section and the level to fix
# → apply the correction, close the conversation

# 2. Commit the fix
git add guide/level-03-core-techniques/README.md
git commit -m "fix: correct entry criteria in Level 3

Entry criteria incorrectly referenced Level 1 instead of Level 2.
Flagged during conversation 3."

# 3. Update ISSUES.md and CHANGELOG
git add AUTHORING/ISSUES.md CHANGELOG.md
git commit -m "chore: log fix for Level 3 entry criteria"

# 4. Merge back and clean up
git checkout develop
git merge --no-ff fix/level-3-entry-criteria \
  -m "fix: merge Level 3 entry criteria correction"
git branch -d fix/level-3-entry-criteria
git push origin --delete fix/level-3-entry-criteria
```

---

## Tagging strategy

| Tag | Milestone | Conversation | Levels covered |
|-----|-----------|--------------|----------------|
| `v0.1.0` | Foundation complete | After conversation 1 | 0–1 |
| `v0.2.0` | Core skills complete | After conversation 3 | 2–5 |
| `v0.3.0` | Engineering practice complete | After conversation 6 | 6–10 |
| `v1.0.0` | Guide complete | After conversation 8 | 0–14 |

---

## Commit message conventions

```
<type>: <short description>

<optional body — why, not what>
```

| Type | When to use |
|------|-------------|
| `content:` | Adding or updating level content |
| `fix:` | Resolving a consistency flag |
| `chore:` | CHECKPOINT, CHANGELOG, REFERENCES, ISSUES updates |
| `session:` | Merge commit closing a session branch |
| `release:` | Merge commit publishing to main |
| `docs:` | README, CONTRIBUTING or AUTHORING file changes |

---

## Full timeline at a glance

```
Conv  Branch                    Levels       Action after merge
────  ─────────────────────────  ───────────  ──────────────────
 1    session/01-levels-0-1      0, 1         → publish v0.1.0
 2    session/02-levels-2-3      2, 3         —
 3    session/03-levels-4-5      4, 5         → publish v0.2.0
 4    session/04-levels-6-7      6, 7         —
 5    session/05-levels-8-9      8, 9         —
 6    session/06-levels-10-11    10, 11       → publish v0.3.0
 7    session/07-levels-12-13    12, 13       —
 8    session/08-level-14-index  14 + index   → publish v1.0.0
 *    fix/level-N-section-X      (repairs)    —
```

---

## Visual summary

```
main    ──────○────────────────○──────────────────○─────────○── →
            v0.1.0           v0.2.0             v0.3.0   v1.0.0
              ↑                ↑                  ↑         ↑
develop ─○──○─╯─○──○──○──○────╯─○──○──○──○──○───╯─○──○───╯── →
          ↑  ↑   ↑  ↑  fix ↑   ↑  ↑  ↑  fix ↑    ↑  ↑
         c1 c1  c2 c3     c3  c4 c5 c5     c6    c7 c8
```

c = conversation. Each `○` on main is a tagged release.
Nothing skips develop on its way to main.

---

## Quick reference card

| Situation | Command |
|-----------|---------|
| Start a conversation | `git checkout -b session/NN-levels-N-N develop` |
| Commit a level | `git commit -m "content: add Level N — Title"` |
| Commit checkpoint | `git commit -m "chore: update checkpoint after conversation NN"` |
| Close a conversation | `git merge --no-ff session/NN develop` |
| Start a fix | `git checkout -b fix/level-N-section develop` |
| Close a fix | `git merge --no-ff fix/level-N-section develop` |
| Publish a phase | `git checkout main && git merge --no-ff develop` + tag |
| Tag a release | `git tag -a vX.Y.Z -m "description"` |
| Push tags | `git push origin main --tags` |

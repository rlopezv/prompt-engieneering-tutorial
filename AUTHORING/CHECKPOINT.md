# CHECKPOINT.md — Session state for the Prompt Engineering Learning Guide

> This file is dynamic. Update it at the end of every session.
> Paste its full contents as Block 2 at the start of every session,
> immediately after PROMPT.md.

---

## Session checkpoint

Date: [DATE]
Session: [N] of 8

---

### Current state

Levels completed: [LIST — e.g. none / Level 0, Level 1]
Current session target: Levels [N] and [N+1]
Repository path: /guide

---

### Filled placeholders

These values override the unfilled placeholders
in PROMPT.md above. Apply them to every level
generated in this session.

Style:
- Output language: [VALUE]
- Tone: [VALUE]
- Depth: [VALUE]
- Examples: [VALUE]

Primary sources:
- [SOURCE 1]
- [SOURCE 2]
- [SOURCE 3]

Constraints:
- [CONSTRAINT 1]
- [CONSTRAINT 2]

---

### Consistency flags

Unresolved updates required to previously generated
levels before proceeding. Resolve each one before
generating new content.

- [⚠️ Level N / Section X — what needs to change and why]
- None

---

### Spiral concepts pending

Concepts introduced in a completed level that must
resurface in a future level. Verify each one is
captured in the correct future level's entry criteria
or core concepts.

- [Concept] — introduced in Level [N] / [sub-topic]
  — resurfaces in Level [N+X]
- None

---

### Handoff note from last session

Terms introduced in the last session that need to
appear in the key terms of a future level.

- [Term] — needed in Level [N]
- None

---

### Completed level index

| Level | Title | File | Status |
|-------|-------|------|--------|
| 0 | Diagnostic and entry point | /level-00-diagnostic/README.md | pending |
| 1 | Mental models and LLM intuition | /level-01-mental-models/README.md | pending |
| 2 | Fundamentals | /level-02-fundamentals/README.md | pending |
| 3 | Core techniques | /level-03-core-techniques/README.md | pending |
| 4 | Prompt patterns | /level-04-prompt-patterns/README.md | pending |
| 5 | Conversation management | /level-05-conversation-management/README.md | pending |
| 6 | Multimodal prompting | /level-06-multimodal/README.md | pending |
| 7 | Domain-specific prompting | /level-07-domain-specific/README.md | pending |
| 8 | Iteration, evaluation and debugging | /level-08-iteration-evaluation/README.md | pending |
| 9 | Prompt testing and CI/CD | /level-09-testing-cicd/README.md | pending |
| 10 | Auditability and traceability | /level-10-auditability/README.md | pending |
| 11 | Advanced architecture | /level-11-advanced-architecture/README.md | pending |
| 12 | Prompting in production | /level-12-production/README.md | pending |
| 13 | Security, ethics and control | /level-13-security-ethics/README.md | pending |
| 14 | Collaboration and evolution | /level-14-collaboration/README.md | pending |

---

### Per-session ritual (reminder)

1. Open a new conversation in Claude.
2. Paste PROMPT.md in full (Block 1).
3. Paste this file in full (Block 2).
4. Ask: "Summarize what we are building and where
   this session starts." Confirm before generating.
5. Resolve any consistency flags before generating.
6. Generate one level at a time. Approve explicitly
   before moving to the next.
7. On approval, verify:
   (a) Bloom's verb matches the phase tier
   (b) Entry criteria references the correct prior level
   (c) "What comes next" is consistent with the
       following level
8. Before closing, ask:
   "Flag any terms introduced this session that need
   to appear in key terms of a future level, and any
   concepts marked for spiral revisiting."
9. Ask for the updated checkpoint before closing.
10. Save generated level files to the repository.
11. Commit all changes: level files + updated CHECKPOINT.md.

Session 8 additional steps:
12. After Level 14 is approved, generate appendices A–H
    in order. Approve each before proceeding to the next.
13. For Appendix F (Model reference card): verify current
    model specs with Perplexity before finalizing.
14. For Appendix H (Changelog): add first entry documenting
    the state of the field at time of publication.
15. Finalize guide/README.md, CHANGELOG.md and REFERENCES.md.

---

### Appendix status

| Appendix | Title | Status |
|----------|-------|--------|
| A | Glossary | pending |
| B | Prompt pattern catalogue | pending |
| C | AI assistants overview | pending |
| D | Prompt templates library | pending |
| E | Evaluation rubrics | pending |
| F | Model reference card | pending |
| G | Further reading by level | pending |
| H | Changelog for practitioners | pending |

---

### Next action

Fill the placeholders in the "Filled placeholders"
section above, then start Session 1:
Generate Level 0 following the full prompt spec.
Confirm understanding before proceeding.

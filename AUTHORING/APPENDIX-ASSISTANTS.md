# APPENDIX-ASSISTANTS.md — AI assistants: market overview and recommendations

This appendix covers the main AI assistants available as of early 2026,
their general strengths and limitations, and specific recommendations
for using each one with this guide's authoring workflow.

> **Note:** This field evolves rapidly. Capabilities, pricing and features
> change frequently. Treat this document as a starting point and verify
> current details at each provider's official site before making decisions.
> This file should be reviewed and updated with each major model release.

> **Note:** This file is part of the authoring system and is written
> for the person building this guide. A learner-facing version covering
> the same tools from a practitioner's perspective is generated in
> Session 8 as [`/guide/appendices/appendix-c-ai-assistants.md`](../guide/appendices/appendix-c-ai-assistants.md).
> The two files serve different audiences and should not be confused.

---

## Overview

As of 2026, the market has consolidated around four main general-purpose
assistants — Claude, ChatGPT, Gemini and Copilot — plus two specialized
tools worth knowing: Perplexity for research and Grok for real-time
information. Each has a distinct profile that makes it better suited for
certain tasks and workflows.

The honest starting point: no single assistant is best for everything.
Most experienced users in 2026 maintain accounts on two or three tools
and route tasks to the one best suited for each job.

---

## The main assistants

---

### Claude (Anthropic)

**General profile**

Claude is the recommended primary tool for this project. It is known
for following structured, detailed specifications more literally and
consistently than other assistants — which matters significantly when
working with a complex authoring system like `PROMPT.md`. It produces
clean, well-organized prose and handles long documents and multi-part
instructions with high fidelity.

**Strengths**
- Strong instruction following — closely adheres to structured specs,
  section names and formatting rules
- High-quality long-form writing — precise, well-structured prose
  with minimal filler
- Large context window — handles long conversations and documents well
- Consistent behavior — less creative drift than other tools, which
  is an advantage for template-driven work
- Projects feature — persistent instructions and file uploads across
  conversations (see `WORKING-WITH-PROJECTS.md`)

**Limitations**
- Less conversational creativity — responses tend toward precision
  over flair, which is a trade-off worth knowing
- No real-time web access by default in standard conversations
  (available via web search tool when enabled)
- Memory between conversations requires explicit checkpoint management
  unless using Projects

**Recommended plan for this project**
Claude Pro or Team — required for Projects feature and higher usage
limits. The free tier does not support Projects.

**Use for this project**
Primary authoring tool. All 8 conversations for level generation.
Fix conversations. Preferred over ChatGPT when strict spec adherence
is the priority.

**URL:** https://claude.ai

---

### ChatGPT (OpenAI)

**General profile**

ChatGPT is the most widely adopted general-purpose assistant globally.
It is highly versatile, handles a broad range of tasks well, and tends
to produce richer, more varied examples than Claude. It is a strong
alternative if you are already in the OpenAI ecosystem or find Claude's
outputs too terse.

**Strengths**
- Versatility — handles virtually any task type reliably
- Richer example generation — tends to produce more varied and
  creative worked examples, which can improve exercise quality
- Memory feature — optional persistent memory across conversations
  (requires management to avoid conflicts with checkpoint)
- Projects feature — persistent instructions and files, similar to
  Claude Projects
- Broad ecosystem — integrations with many third-party tools
- Strong coding assistance

**Limitations**
- More creative interpretation — may improvise section names or
  reorder content when following a detailed spec, requiring more
  correction prompts
- Memory can conflict with checkpoint state if not actively managed
  (see `WORKING-WITH-PROJECTS.md`)
- Faster degradation in long conversations than Claude when working
  with dense structured specifications

**Recommended plan for this project**
ChatGPT Plus ($20/month) — required for Projects, GPT-4 access and
higher usage limits.

**Use for this project**
Strong alternative to Claude. Add this line to every opening message
when using ChatGPT for level generation:
> "Follow the structure exactly as specified. Do not rename sections,
> reorder them, or add sections not defined in the specification."

If using ChatGPT Projects, explicitly disable or override memory at
the start of each conversation:
> "The authoritative state for this session is in CHECKPOINT.md.
> Ignore any memory that conflicts with it."

**URL:** https://chatgpt.com

---

### Gemini (Google)

**General profile**

Gemini is Google's assistant, tightly integrated with Google Workspace.
Its standout feature is the largest context window among the main
assistants (1M+ tokens as of 2026), which makes it exceptionally
capable for tasks involving very long documents. It is the natural
choice for users already working in Gmail, Google Docs and Google Drive.

**Strengths**
- Largest context window — 1M+ tokens, can handle very long
  documents in a single prompt
- Google Workspace integration — reads Gmail, Google Drive files,
  Google Docs natively
- Strong research capabilities — performs well on tasks requiring
  synthesis of large amounts of information
- Real-time information access — connected to current web data
- Competitive on general benchmarks

**Limitations**
- Weaker structured spec adherence — less reliable than Claude when
  following a detailed multi-section template like `PROMPT.md`
- Less suitable for the precise template-driven work this project
  requires
- Deep Google ecosystem dependency — full value only realized for
  Google Workspace users
- Projects-equivalent feature less mature than Claude or ChatGPT

**Recommended plan for this project**
Gemini Advanced ($20/month via Google One).

**Use for this project**
Not the primary recommendation for level generation due to weaker
spec adherence. Best suited as a secondary tool for specific tasks:
- Reviewing and checking consistency across multiple already-generated
  level files simultaneously (leverages the large context window)
- Research tasks when building the Resources and references section
  of each level
- Users whose primary environment is Google Workspace

**URL:** https://gemini.google.com

---

### Microsoft Copilot

**General profile**

Copilot is Microsoft's assistant, built on OpenAI models and deeply
integrated into Microsoft 365 (Word, Excel, PowerPoint, Outlook,
Teams). Its value proposition is productivity inside Microsoft tools
rather than general-purpose chat. It is the natural choice for users
whose primary work environment is Microsoft 365.

**Strengths**
- Deep Microsoft 365 integration — works natively inside Word, Excel,
  PowerPoint, Outlook and Teams
- Strong for document-based productivity tasks
- Enterprise-grade compliance and security features
- Familiar environment for Microsoft-heavy organizations

**Limitations**
- Not designed for open-ended, multi-turn authoring conversations
- Limited general-purpose conversational capability outside
  Microsoft tools
- Less suitable for the standalone chat-based authoring workflow
  this project requires
- Premium pricing tied to Microsoft 365 licensing

**Recommended plan for this project**
Copilot Pro ($20/month) or Microsoft 365 Copilot (enterprise).

**Use for this project**
Not recommended as the primary authoring tool for this guide.
Useful for peripheral tasks if you are in the Microsoft ecosystem:
- Formatting approved level files in Word before converting to
  markdown
- Reviewing guide content in Word with tracked changes
- Drafting CONTRIBUTING.md or README updates inside Word

**URL:** https://copilot.microsoft.com

---

### Perplexity

**General profile**

Perplexity is a research-focused assistant that retrieves and cites
current information from the web. Unlike general-purpose assistants,
it specializes in source-backed, up-to-date answers. It is not
designed for long-form content generation or template-following tasks.

**Strengths**
- Real-time, cited information retrieval
- Strong for research with verifiable sources
- Access to multiple underlying LLMs in Pro tier
- Particularly good for tracking fast-moving fields like AI

**Limitations**
- Not designed for structured content generation
- Cannot follow a complex multi-section authoring template reliably
- No Projects-equivalent feature for persistent instructions

**Use for this project**
Secondary research tool only. Best suited for:
- Building the Resources and references section of each level
  (finding current, citable sources for each topic)
- Verifying that techniques described in level content are still
  current and not superseded
- Keeping the guide updated as the field evolves (Level 14:
  Keeping current)

**URL:** https://perplexity.ai

---

### Grok (xAI)

**General profile**

Grok is xAI's assistant, notable for a very large context window
(2M tokens), low hallucination rate, and real-time access to
X/Twitter data. It is optimized for fast conversational use and
current information retrieval from social platforms.

**Strengths**
- Very large context window (2M tokens)
- Low hallucination rate among frontier models
- Real-time access to current information via X/Twitter
- Fast responses

**Limitations**
- Less suitable for complex structured authoring tasks
- Strongest value tied to X/Twitter ecosystem
- Less established than Claude or ChatGPT for template-driven work

**Use for this project**
Niche secondary tool. Potentially useful for:
- Checking current community discussion and practitioner consensus
  on specific prompt engineering topics (via X/Twitter access)
- Cross-checking outputs on topics prone to hallucination

**URL:** https://grok.com

---

## Comparison table

| Assistant | Spec adherence | Long-form writing | Context window | Projects | Real-time web | Best for this project |
|-----------|---------------|-------------------|----------------|----------|---------------|-----------------------|
| Claude | ★★★★★ | ★★★★★ | Large | Yes | Optional | Primary authoring tool |
| ChatGPT | ★★★★☆ | ★★★★★ | Large | Yes | Yes | Strong alternative |
| Gemini | ★★★☆☆ | ★★★★☆ | Very large (1M+) | Limited | Yes | Consistency review, research |
| Copilot | ★★★☆☆ | ★★★☆☆ | Large | No | Yes | Microsoft 365 tasks only |
| Perplexity | ★★☆☆☆ | ★★★☆☆ | Medium | No | Yes | References research |
| Grok | ★★★☆☆ | ★★★☆☆ | Very large (2M+) | No | Yes | Cross-checking, social trends |

---

## Recommended setup for this project

### Minimum setup (one tool)
Use Claude with a Pro plan. Configure a Project with `PROMPT.md`
in the instructions and `CHECKPOINT.md` uploaded as a file.
Follow `WORKING-WITH-PROJECTS.md` exactly.

### Recommended setup (two tools)
Primary: Claude — for all level generation conversations.
Secondary: Perplexity — for building the Resources and references
section of each level and keeping content current over time.

### Power setup (three tools)
Primary: Claude — all level generation.
Secondary: Perplexity — references and currency checks.
Tertiary: Gemini — consistency review across multiple levels
simultaneously, leveraging the large context window to read
several completed level files at once and flag contradictions.

---

## A note on tool evolution

This appendix reflects the state of the market in early 2026.
The field moves fast. Capabilities that differentiate tools today
may become table stakes within months. Two practical rules:

First, re-evaluate your tool choice at the start of each new phase
of the project (Foundation, Core skills, Engineering practice,
Advanced). A new model release may shift the recommendation.

Second, the authoring system in `PROMPT.md` is tool-agnostic.
If you switch tools mid-project, the only things that change are
the opening ritual and the Projects setup — the Git workflow,
the checkpoint format and the level structure remain identical.

---

## Using multiple assistants to complete the guide

No single assistant is optimal across all the tasks this project requires.
Each tool has a distinct strength profile and a distinct failure mode.
Deliberately routing tasks to the right tool produces better output with
less correction overhead than trying to force one tool to do everything.

### Why it makes sense

The project naturally decomposes into four task types that map cleanly
to different tool strengths:

| Task | Best tool | Reason |
|------|-----------|--------|
| Level generation — structure and spec adherence | Claude | Follows PROMPT.md most literally and consistently |
| Worked examples and exercise enrichment | ChatGPT | Produces richer, more varied practical examples |
| Resources and references per level | Perplexity | Real-time, cited, current sources |
| Cross-level consistency review | Gemini | Large context window reads multiple levels at once |
| Verifying currency of techniques | Perplexity or Grok | Real-time access to current practitioner consensus |

### The two-step pattern per conversation

Rather than generating everything with one tool, each authoring
conversation can follow a two-step pattern:

**Step 1 — Generate the structure with Claude**

Open the session conversation in Claude following the ritual in
`WORKING-WITH-PROJECTS.md` or `WORKING-IN-CHAT.md`. Generate the
full level following `PROMPT.md` — all sections, worked examples,
exercises, tips and references skeleton. Approve the structure.
Save the file locally. This is the authoritative draft.

**Step 2 — Enrich specific sections with ChatGPT (optional)**

If the worked examples or exercises feel thin or repetitive, take
the approved level file and paste it into ChatGPT with this prompt:

> "Here is a draft level from a prompt engineering learning guide.
> The structure and section names are fixed — do not change them.
> Improve only the worked examples and practice exercises to make
> them more varied, concrete and practical for a developer audience.
> Return only the improved sections, not the full file."

Manually merge the improved sections back into the Claude-generated
file. The Claude version remains the base — ChatGPT enriches it,
not replaces it.

**Step 3 — Fill references with Perplexity**

For each level, open Perplexity and ask:

> "What are the three to five best current resources (papers,
> documentation, tools or community references) for learning
> [level topic] in prompt engineering? Provide titles, URLs
> and a one-line description of each. Prioritize sources
> from 2024–2026."

Paste the results into the Resources and references section.
Verify each URL before committing.

**Step 4 — Consistency review with Gemini (per phase, not per level)**

At the end of each phase — after Foundation, Core skills,
Engineering practice and Advanced and operational — open a
single Gemini conversation and paste all completed levels for
that phase. Ask:

> "These are [N] levels from a prompt engineering learning guide.
> Review them for: (1) terminology inconsistencies — the same
> concept described differently across levels; (2) contradictions
> between tips or best practices; (3) broken cross-level references
> — where 'what comes next' in one level does not match 'entry
> criteria' in the next. List only genuine issues, not stylistic
> preferences."

Gemini's large context window makes this feasible where other
tools would truncate or lose track of earlier content. Log any
flagged issues in `AUTHORING/ISSUES.md` and resolve them in
fix conversations before publishing the phase to main.

### Recommended setups by investment level

**Minimum (one tool, one subscription)**
Claude Pro only. Generate everything in Claude. Accept that worked
examples may be less varied and reference research will require
manual web searches. Suitable for a fast first pass.

**Recommended (two tools)**
Claude Pro + Perplexity Pro. Claude handles all level generation.
Perplexity fills the references sections with current, citable
sources and handles currency checks at each phase boundary.
Best balance of quality and overhead for a solo author.

**Full (three tools)**
Claude Pro + Perplexity Pro + ChatGPT Plus. Add ChatGPT for
exercise enrichment on levels where the examples feel generic.
Use Gemini's free tier for phase-boundary consistency reviews
(the free tier has sufficient context window for this task).
Recommended if guide quality is the primary constraint.

### What does not change with multiple tools

The Git workflow is identical regardless of how many tools
contribute to a level. The branch, commit and merge strategy
in `WORKFLOW.md` stays the same. The conversation that produces
the final approved file — whichever tool that is — maps to the
session branch. Enrichment work in other tools is part of the
drafting process, not a separate Git event.

The checkpoint format does not change. `CHECKPOINT.md` tracks
which levels are approved and committed, not which tools were
used to produce them.

The authoring system does not change. `PROMPT.md` is
tool-agnostic. Switching tools between phases requires only
updating the opening ritual and Projects setup — nothing else.

### A practical rule for merging outputs

When combining outputs from multiple tools, always keep one
tool as the authoritative source for structure and one as the
source for content enrichment. Never merge two full level
files from different tools — the structural differences will
create inconsistencies that are hard to find and fix later.

The recommended split: Claude owns structure, ChatGPT enriches
examples. If you are unsure which version of a section to keep,
default to the Claude version. Spec adherence is harder to
repair than example variety.

---

## Pricing summary (early 2026)

| Tool | Free tier | Paid tier | Notes |
|------|-----------|-----------|-------|
| Claude | Yes (limited) | Pro ~$20/month | Projects requires paid plan |
| ChatGPT | Yes (limited) | Plus $20/month | Projects requires paid plan |
| Gemini | Yes (limited) | Advanced $20/month via Google One | |
| Copilot | Yes (basic) | Pro $20/month | Full value requires Microsoft 365 |
| Perplexity | Yes (limited) | Pro $20/month | |
| Grok | Yes (limited) | Premium via X subscription | |

> Pricing changes frequently. Verify at each provider's site before subscribing.

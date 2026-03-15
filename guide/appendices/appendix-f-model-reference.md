---
title: "Appendix F — Model reference card"
type: appendix
status: pending
generated_from: "Original research — not derived from level content"
session: "Generated in Session 8, reviewed and updated at each major model release"
---

# Appendix F — Model reference card

> **Status:** Not yet developed.
> This appendix is generated in Session 8 using current model documentation
> and benchmarks. Unlike other appendices, it is not derived from level
> content — it requires independent research at time of generation.
> It should be reviewed and updated at every major model release.
> See [`/AUTHORING/CHECKPOINT.md`](../../AUTHORING/CHECKPOINT.md) for
> the current session state.

---

## What this appendix contains

A concise, regularly updated reference card for the main language models
available to practitioners via API or chat interface. Focused on
information relevant to prompt engineering decisions: context window,
input modalities, known strengths and limitations, and recommended
use cases.

This appendix is primarily useful for developers who work via the API
or who need to choose between models for specific tasks.

Each entry includes:

- Model name and provider
- Model family and version
- Context window (input tokens)
- Supported input modalities (text, image, code, audio, documents)
- Output modalities
- Key strengths for prompt engineering
- Known limitations
- Recommended use cases
- API availability
- Approximate cost tier (budget / mid / premium)

---

## Models to cover

**Anthropic**
- Claude Opus (latest)
- Claude Sonnet (latest)
- Claude Haiku (latest)

**OpenAI**
- GPT-4 family (latest)
- o-series reasoning models (latest)

**Google**
- Gemini Pro (latest)
- Gemini Flash (latest)

**Meta (open source)**
- Llama 4 (latest)

**Other notable models**
- Mistral (latest)
- DeepSeek (latest)

---

## Important note on currency

Model capabilities, context windows, pricing and availability change
frequently. This appendix must be verified against official provider
documentation before relying on it for production decisions.

Update this appendix:
- At every major model release from any covered provider
- At minimum once every six months
- Whenever a level in the guide references model-specific behavior

---

## How it is generated

In Session 8, ask the model to:

> "Using current official documentation and benchmarks as of today,
> generate a model reference card for the models listed in Appendix F.
> Follow the entry format defined in the appendix. Note the date of
> generation prominently at the top. Flag any entries where the
> information may have changed since your knowledge cutoff."

Use Perplexity to verify current specifications before finalizing,
as model documentation changes more frequently than guide content.

---

> **Last updated:** [DATE — fill when generated]

---

*Content coming in Session 8.*

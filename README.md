# Prompt Engineering Learning Guide

A structured, repository-native learning guide for mastering prompt engineering,
designed for general practitioners and developers with basic AI knowledge.

---

## What this is

This repository contains a 15-level learning path that takes a learner from
zero knowledge of prompt engineering to a professional-level practice capable
of designing, evaluating, auditing, and maintaining prompt-based systems in
production.

The guide is built around established instructional design frameworks —
Bloom's Taxonomy, Kolb's Experiential Learning Cycle, and Bruner's Spiral
Curriculum — and applies them specifically to the craft of prompting large
language models.

Each level is a self-contained unit with clear learning objectives, core
concepts with worked examples, practice exercises, self-assessment tools,
and explicit links to the levels that follow.

---

## Who it is for

- **General practitioners** who use AI tools in their daily work and want
  to move beyond trial-and-error into deliberate, reproducible technique.
- **Developers with basic AI knowledge** who want to build reliable,
  maintainable prompt-based features and systems.

No prior knowledge of machine learning or NLP is required. Familiarity
with a chat-based AI tool (such as Claude, ChatGPT, or similar) is enough
to get started.

---

## Learning path overview

The guide is organized into four phases across 15 levels:

### Foundation
| Level | Title | Description |
|-------|-------|-------------|
| 0 | Diagnostic and entry point | Assess prior knowledge, select a learning track, set goals |
| 1 | Mental models and LLM intuition | Understand how language models work before writing a single prompt |

### Core skills
| Level | Title | Description |
|-------|-------|-------------|
| 2 | Fundamentals | Clarity, role, format, constraints and context framing |
| 3 | Core techniques | Few-shot, chain of thought, XML structure, task splitting |
| 4 | Prompt patterns | Reusable design patterns for common prompting scenarios |
| 5 | Conversation management | Context windows, breakpoints, state summaries, instruction types |

### Engineering practice
| Level | Title | Description |
|-------|-------|-------------|
| 6 | Multimodal prompting | Images, documents, code and structured data as inputs |
| 7 | Domain-specific prompting | Adapting technique to code, data, creative and regulated domains |
| 8 | Iteration, evaluation and debugging | Versioning, metrics, A/B testing and hallucination detection |
| 9 | Prompt testing and CI/CD | Automated test suites, regression testing and output validation |
| 10 | Auditability and traceability | Logging, decision trails, reproducibility and compliance |

### Advanced and operational
| Level | Title | Description |
|-------|-------|-------------|
| 11 | Advanced architecture | Prompt chaining, RAG, tool use, agentic and multi-agent systems |
| 12 | Prompting in production | Scale, cost, monitoring, fallbacks and environment management |
| 13 | Security, ethics and control | Injection attacks, guardrails, bias, ethics and responsible use |
| 14 | Collaboration and evolution | Prompt libraries, reviews, documentation and staying current |

---

## How to use this guide

Each level lives in its own folder under `/guide` and contains a single
`README.md` file. You can read them in order (standard track) or use the
diagnostic in Level 0 to determine a faster entry point (fast track).

Start here: [`/guide/level-00-diagnostic/`](./guide/level-00-diagnostic/)

---

## Repository structure

```
/
├── README.md               ← you are here
├── CONTRIBUTING.md         ← how to report issues or suggest improvements
├── CHANGELOG.md            ← version history of the guide
├── REFERENCES.md           ← full bibliography and framework sources
├── AUTHORING/
│   ├── PROMPT.md           ← authoring system used to generate this guide
│   ├── CHECKPOINT.md       ← session state for guide generation
│   └── HOW-TO-USE.md       ← workflow guide for contributors and authors
└── guide/
    ├── README.md           ← index, navigation and track selector
    ├── level-00-diagnostic/
    ├── level-01-mental-models/
    ├── level-02-fundamentals/
    ├── level-03-core-techniques/
    ├── level-04-prompt-patterns/
    ├── level-05-conversation-management/
    ├── level-06-multimodal/
    ├── level-07-domain-specific/
    ├── level-08-iteration-evaluation/
    ├── level-09-testing-cicd/
    ├── level-10-auditability/
    ├── level-11-advanced-architecture/
    ├── level-12-production/
    ├── level-13-security-ethics/
    └── level-14-collaboration/
```

---

## Status

This guide is currently under active development.

| Phase | Status |
|-------|--------|
| Foundation (levels 0–1) | Not started |
| Core skills (levels 2–5) | Not started |
| Engineering practice (levels 6–10) | Not started |
| Advanced and operational (levels 11–14) | Not started |

---

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for how to report gaps,
suggest improvements, or flag outdated content.

---

## License

See [`LICENSE`](./LICENSE). Fill in the license type, year and author
before publishing this repository publicly.

# Prompt Engineering Cookbook

This cookbook provides practical, reusable recipes for working with
LLMs.

Each recipe includes:

-   when to use it
-   prompt template
-   example
-   expected outcome

------------------------------------------------------------------------

## Recipe 1 --- Structured Summarization

### When to use

When you need consistent summaries across many documents.

### Prompt Template

Role: Expert analyst Task: Summarize the following content
Constraints: - maximum 5 bullet points - include key facts - avoid
speculation

### Example

Summarize this article for a technical audience.

### Outcome

Consistent and concise summaries.

------------------------------------------------------------------------

## Recipe 2 --- Idea Expansion

### When to use

Early exploration of a problem.

### Prompt Template

Give me 30 ideas related to \[problem\]. Include unconventional options.
Do not filter or rank.

### Outcome

Wide exploration of solution space.

------------------------------------------------------------------------

## Recipe 3 --- Comparative Analysis

### When to use

Choosing between alternatives.

### Prompt Template

Compare the following options using these criteria: - simplicity -
cost - scalability

Recommend the best option and explain trade-offs.

------------------------------------------------------------------------

## Recipe 4 --- Prompt Self-Improvement

### When to use

Improving prompt quality.

### Prompt Template

Here is my prompt:

\[Prompt\]

Improve it for clarity, reliability, and structure.

------------------------------------------------------------------------

## Recipe 5 --- Knowledge Extraction

### When to use

Extracting structured data from text.

### Prompt Template

Extract the following fields from the text: - entity - description - key
attributes

Return JSON.

------------------------------------------------------------------------

## Recipe 6 --- Reasoning Enhancement

### When to use

Complex reasoning tasks.

### Prompt Template

Think step by step before answering.

------------------------------------------------------------------------

## Recipe 7 --- Multi‑Perspective Analysis

### When to use

Strategic thinking or planning.

### Prompt Template

Analyze this problem from three perspectives: - technical - business -
user experience

------------------------------------------------------------------------

## Recipe 8 --- Iterative Refinement

### When to use

Improving drafts.

### Prompt Template

Critique this draft. Identify weaknesses. Rewrite a stronger version.

------------------------------------------------------------------------

## Recipe 9 --- Prompt Debugging

### When to use

Diagnosing failures.

### Prompt Template

Expected result: Actual result: Prompt: Context:

Diagnose the cause and propose fixes.

------------------------------------------------------------------------

## Recipe 10 --- Learning Mode

### When to use

Understanding a new topic.

### Prompt Template

Teach me \[topic\]. Explain step‑by‑step. Ask me questions to test
understanding.

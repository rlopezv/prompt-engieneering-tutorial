# 08 --- Prompt Templates and Best Practices

This chapter provides **reusable prompt templates** for the most common
tasks when working with Large Language Models (LLMs).

These templates incorporate widely accepted **prompt engineering best
practices** such as:

-   clear instructions
-   role prompting
-   structured prompts
-   explicit output formats
-   iterative refinement

The goal is not to memorize prompts but to develop **reusable
interaction patterns**.

------------------------------------------------------------------------

# 1. General Prompt Structure

A reliable prompt usually contains the following elements:

Role → Task → Context → Constraints → Output Format

Example template:

    Role: [Who the assistant should act as]

    Task:
    Describe clearly what you want the assistant to do.

    Context:
    Provide relevant information about the situation.

    Constraints:
    - length
    - style
    - audience
    - limitations

    Output Format:
    Explain exactly how the response should be structured.

------------------------------------------------------------------------

# 2. Research Prompt Template

Use when gathering information or understanding a topic.

    Role: You are a research assistant.

    Task:
    Explain the topic: [TOPIC]

    Context:
    This explanation is for [AUDIENCE].

    Constraints:
    - avoid jargon
    - explain clearly
    - provide examples

    Output Format:
    1. Short explanation
    2. Key concepts
    3. Practical implications

Best practices:

-   define the audience
-   request structured sections
-   avoid vague requests

------------------------------------------------------------------------

# 3. Brainstorming Prompt Template

Useful for idea generation.

    Role: You are a creative strategist.

    Task:
    Generate ideas for: [PROBLEM]

    Context:
    The goal is to explore many possibilities.

    Constraints:
    - generate at least 20 ideas
    - include unconventional ideas
    - avoid repeating concepts

    Output Format:
    Numbered list of ideas.

Best practices:

-   request quantity first
-   evaluate ideas later
-   encourage diversity

------------------------------------------------------------------------

# 4. Writing Prompt Template

Useful for reports, summaries, or content creation.

    Role: You are a professional writer.

    Task:
    Write a [TYPE OF TEXT]

    Context:
    Topic: [TOPIC]
    Audience: [AUDIENCE]

    Constraints:
    - tone: [formal / conversational]
    - length: [word limit]

    Output Format:
    Structured text with headings.

Best practices:

-   define audience
-   define tone
-   specify length

------------------------------------------------------------------------

# 5. Code Generation Prompt Template

Useful for programming tasks.

    Role: You are a senior software engineer.

    Task:
    Write code that solves the following problem:

    [PROBLEM DESCRIPTION]

    Constraints:
    - include comments
    - include error handling
    - follow best practices

    Output Format:
    1. code
    2. explanation
    3. example usage

Best practices:

-   describe the problem clearly
-   specify programming language
-   request explanation

------------------------------------------------------------------------

# 6. Analysis Prompt Template

Useful for evaluating options.

    Role: You are an expert analyst.

    Task:
    Analyze the following problem:

    [PROBLEM]

    Context:
    Relevant information:

    [DATA]

    Constraints:
    - identify strengths
    - identify weaknesses
    - propose recommendations

    Output Format:
    1. analysis
    2. risks
    3. recommendations

Best practices:

-   provide data
-   request reasoning
-   request structured output

------------------------------------------------------------------------

# 7. Prompt Improvement Template

Use AI to improve prompts.

    Role: You are a prompt engineering expert.

    Task:
    Improve the following prompt for clarity and effectiveness.

    Prompt:
    [YOUR PROMPT]

    Constraints:
    - make it more precise
    - structure it better
    - include best practices

    Output Format:
    1. improved prompt
    2. explanation of improvements

------------------------------------------------------------------------

# 8. Debugging Prompt Template

Useful when outputs are incorrect.

    Role: You are a debugging assistant.

    Task:
    Diagnose why the following prompt produced poor results.

    Prompt:
    [ORIGINAL PROMPT]

    Output:
    [MODEL OUTPUT]

    Constraints:
    - identify the cause of the issue
    - propose a better prompt

    Output Format:
    1. diagnosis
    2. improved prompt
    3. explanation

------------------------------------------------------------------------

# 9. Iterative Refinement Template

Use for improving outputs.

    Task:
    Review the following output and improve it.

    Output:
    [TEXT]

    Constraints:
    - remove redundancy
    - improve clarity
    - keep the same meaning

    Output Format:
    Improved version of the text.

------------------------------------------------------------------------

# 10. Prompt Design Checklist

Before sending an important prompt, check:

-   Have I clearly described the task?
-   Have I specified the audience?
-   Have I provided context?
-   Have I defined constraints?
-   Have I specified the output format?
-   Should the task be split into steps?

------------------------------------------------------------------------

# Key Insight

Prompt engineering is not about discovering a magical sentence.

It is about **using structured templates and iterative workflows** to
guide the model toward useful outputs.

# AI LLM Workflow Playbook --- Master Diagram

This diagram shows how all parts of the handbook connect conceptually.

``` mermaid
flowchart TD

A["AI LLM Workflow Playbook"]

A --> B["Conversation Types"]
A --> C["Prompt Patterns"]
A --> D["Prompt Templates"]
A --> E["Advanced Prompt Patterns"]
A --> F["Working with AI Assistants"]
A --> G["LLM Workflows"]
A --> H["Agent Architectures"]
A --> I["AI-Assisted Thinking"]
A --> J["Knowledge Artifacts"]

B --> B1["Q&A"]
B --> B2["Brainstorming"]
B --> B3["Design Conversations"]
B --> B4["Debugging"]
B --> B5["Tutoring"]

C --> C1["Role Prompting"]
C --> C2["Structured Prompts"]
C --> C3["Output Formatting"]
C --> C4["Few-shot Examples"]

D --> D1["Research Prompts"]
D --> D2["Writing Prompts"]
D --> D3["Coding Prompts"]
D --> D4["Analysis Prompts"]

E --> E1["Chain of Thought"]
E --> E2["ReAct"]
E --> E3["Tree of Thoughts"]
E --> E4["Reflexion"]
E --> E5["Prompt Chaining"]

F --> F1["ChatGPT"]
F --> F2["Claude"]
F --> F3["Gemini"]

G --> G1["Planning"]
G --> G2["Generation"]
G --> G3["Evaluation"]
G --> G4["Refinement"]

H --> H1["RAG Systems"]
H --> H2["Tool Use"]
H --> H3["Multi-Agent Systems"]
H --> H4["Orchestration"]

I --> I1["Exploration"]
I --> I2["Idea Generation"]
I --> I3["Structuring"]
I --> I4["Evaluation"]
I --> I5["Refinement"]

J --> J1["Documentation"]
J --> J2["Research Notes"]
J --> J3["Design Artifacts"]
J --> J4["Knowledge Base"]
```
Include in: README.md
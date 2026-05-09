## From Prompts to Pipelines: Thinking Like an Automation Designer
**Time**: 8 hours

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Modern_AI_Stack.png" width=900>

***

## Introduction

Every powerful automation begins not with a tool, but with a question: what is actually happening in this workflow,
and where is the human effort most replaceable? Module 1 is intentionally tool-light. Before you touch Claude
Cowork, n8n, or any agent framework, you need a mental model that will make every subsequent module
coherent. This module builds that model.

We begin by defining what an AI agent is — precisely, not loosely — and distinguishing it from a chatbot, a script,
or a search engine. We trace the agent loop (perceive → plan → act → observe) that underlies every automated
system you will build in this course, from a simple Cowork file-organization task to a multi-agent LangGraph
workflow. We then survey the full automation landscape — from no-code tools like n8n to orchestration
frameworks like LangChain and CrewAI — so that you can see the whole map before we begin exploring
individual territories.

The module's anchor activity is the Workflow Audit: a structured analysis of three repetitive tasks from your own
work or studies. You will return to this audit in every subsequent module, progressively automating, connecting,
and refining the workflows you identify here. Begin it thoughtfully.


***

### Topics Covered

* What is an AI agent? Precise definitions: perception, planning, action, and observation
* The agent loop: perceive → plan → act → observe — illustrated with real examples
* Prompts vs. pipelines: why automation requires a different mindset than a single conversation
* The anatomy of a workflow: triggers, tasks, conditional logic, tools, and outputs
* Identifying automation candidates: high-repetition, rule-based, and time-consuming tasks
* Overview of the automation landscape: no-code (n8n, Cowork), low-code (LangChain), and code-first
(custom Python agents)
* Introduction to key open-source frameworks: LangChain, LangGraph, CrewAI, Ollama — what each does
and when to use it
* What agents can and cannot do: setting realistic expectations and avoiding common over-automation
mistakes
* Introduction to the Claude Desktop app: Chat, Cowork, and Code tabs explained
* Key vocabulary: agent, pipeline, trigger, tool call, MCP, RAG, sandbox, orchestration, and 15+ additional
terms

***

## Learning Objectives for this Module

Based on the five module-specific skills, the fourteen learning activities, and the Bloom’s Taxonomy spiral established in the learning design document, the following ten learning objectives are the most pedagogically defensible for Module 1. They are written in ABCD format (Audience, Behavior, Condition, Degree) and grounded in the revised taxonomy action verbs of Anderson & Krathwohl (2001).

* **LO 1.1** Given the course glossary and foundational readings, you will **define** the term *AI agent* with sufficient precision to distinguish it from a chatbot, a rule-based automation script, and a direct API call — correctly classifying at least eight of ten example descriptions on the concept quiz.
* **LO 1.2** Without reference materials, you will **recall and label** the four stages of the agent loop — perceive, plan, act, and observe — and provide a one-sentence functional description of what occurs at each stage.
* **LO 1.3** Using the concepts of trigger, conditional logic, tool call, and output specification, you will **explain** why repeatable multi-step workflows require a fundamentally different design mindset than single-turn conversational prompting, in a written response of no fewer than 100 words.
* **LO 1.4** Given a list of ten automation tools (including n8n, Claude Cowork, LangChain, CrewAI, Ollama, and Claude Code), you will **classify** each into its correct paradigm — no-code, low-code, or code-first — and cite at least two distinguishing characteristics per paradigm in the completed comparison diagram.
* **LO 1.5** Drawing on course readings and lab observations, you will **summarize** at least three concrete, domain-specific limitations of current AI agents — including context window constraints, susceptibility to hallucination under uncertainty, and the inability to independently verify real-world states — and explain the practical implications of each limitation for workplace automation.
* **LO 1.6** Using the provided Workflow Mapping Template, you will **decompose** three real-world repetitive tasks from your own professional or academic practice into their canonical components — trigger, sequential steps with input/output formats, tools and resources required, conditional branches where applicable, and final deliverable — producing maps that are legible enough for peer execution without clarification.
* **LO 1.7** Applying the two-dimensional automation assessment framework, you will **score and rank** all three mapped workflows on the rule-based and high-stakes dimensions, producing a written justification of no fewer than 100 words per workflow that correctly employs course-specific vocabulary (rule-based, reversibility, blast radius, automation potential).
* **LO 1.8** Following the guided lab checklists, you will **operate** at least one of the following environments — Claude Desktop (Cowork tab) or an Ollama local model — to submit a structured task, review the agent’s output, and document the agent’s behavior in a structured Lab Log that records what you submitted, what was returned, and where the output required human verification.
* **LO 1.9** Given your top-ranked workflow from the audit, you will **compare** at least two automation paradigms across a minimum of three defined trade-off dimensions — cost, data governance, and user accessibility — and **justify** a paradigm selection in a written reflection of no fewer than 200 words, citing specific workflow characteristics as evidence for the recommendation.
* **LO 1.10** Using the self-assessment checklist and learning journal prompts, you will **evaluate** your own degree of mastery across the five module-specific skills, identify by name the skill where confidence is lowest, articulate the specific gap in observable terms, and propose one concrete action to address it before Module 2 begins.

***
<!--
<details open>
  <summary><strong>Learning Activities (Bloom's L1–L4) - Open to read</strong></summary>

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/M1_Learning_Activities.png" width=800>

</details>
-->
<br>

| **HANDS-ON PROJECT: Your Workflow Audit** |
| :-- |
| Identify three repetitive tasks from your actual job or studies that currently take more than 30 minutes per week. For each task, complete the workflow mapping worksheet: document the trigger (what starts it), the steps involved, the tools or files touched, and the final output. |
| Assess each task on two dimensions: (1) how rule-based it is — can each step be precisely specified? — and (2) how high-stakes a mistake would be — what is the cost of an error? Rank all three tasks by automation potential. |
| Write a 200-word reflection on which automation paradigm (no-code, low-code, or code-first) you believe is most appropriate for your top-ranked task, and why. You will return to this audit in every subsequent module. |

***
### Basic References

* [5-Day AI Agents Intensive Course](https://www.kaggle.com/learn-guide/5-day-agents). Google.
* [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents). Anthropic.
* [Building Effective Agents Cookbook - Jupyter Notebooks examples](https://github.com/anthropics/claude-cookbooks/tree/main/patterns/agents). Anthropic. 
* [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview). Anthropic.
* [Hugging Face: Models, Spaces & Datasets](https://huggingface.co/)
* [Introduction to Agents](https://www.kaggle.com/whitepaper-introduction-to-agents). Google.
* [LangChain: Introduction to Agents](https://docs.langchain.com/oss/javascript/langchain/agents)
* [n8n Official Documentation](https://docs.n8n.io/)
* [Ollama LLM Models](https://ollama.com/)
* [What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/docs/getting-started/intro). Anthropic.
* [YouTube: Guide to Agentic AI – Build a Python Coding Agent with Gemini](https://youtu.be/YtHdaXuOAks?si=056lozHd73-2RbIS). freeCodeCamp.

***

Created: 04/20/2026 (C. Lizarraga) <br>
Updated: 05/08/2026 (C. Lizárraga)


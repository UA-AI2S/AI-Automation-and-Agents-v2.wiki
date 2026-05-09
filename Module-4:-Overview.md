## Building Ai Agents: Claude Code, LangChain, LangGraph & CrewAI
**Time:** 8 hours

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Building_AIAgents_Two_Paths.png" width=900>

***

## Introduction

This is the most technically demanding module in the course, and it is structured to be accessible to learners
without a programming background. You will work in two parallel tracks: the Claude Code track, which lets you
direct an AI that writes and executes code on your behalf through a visual interface; and the Open-Source
Frameworks track, which introduces LangChain, LangGraph, and CrewAI through guided Jupyter Notebook labs
on Google Colab — a free, browser-based Python environment requiring no local installation.

LangChain is the foundational framework for building agents that call tools and use LLMs programmatically.
LangGraph extends LangChain with stateful, graph-based multi-agent workflows — the architecture behind most
production-grade agentic systems. CrewAI offers a higher-level abstraction for defining role-based multi-agent
teams (a Researcher agent, a Writer agent, a Critic agent) that collaborate on shared goals.

The module's capstone activity is a framework selection analysis: given the three workflows you audited in
Module 1, which tool would you choose for each, and why? This is a genuine Level 4 analytical task — there is no
single correct answer, and you will be evaluated on the quality of your reasoning, not its conclusion.


***

## Topics Covered

**Track A — Claude Code (Desktop App)**
* Tour of the Code tab: sessions, local vs. remote, diff view, and permission modes
* Permission modes: Ask (default), Auto Accept, and Plan mode — when to use each
* Starting a session: selecting a project folder, giving Claude your first task
* Reviewing changes: reading diffs, accepting and rejecting edits, leaving comments for Claude
* Non-developer use cases: bulk file renaming, CSV-to-Excel conversion, automated report formatting, chart
generation
* Using CLAUDE.md: giving Claude standing instructions about your project and preferences

**Track B — Open-Source Agent Frameworks**
* LangChain Agents and Tools: the ReAct pattern, tool definitions, and agent executors in Python
* Running LangChain agents with Ollama (free, local) as the LLM backend — no API costs
* Introduction to LangGraph: nodes, edges, state, and the StateGraph API
* Building a stateful multi-step agent graph with LangGraph: a research-and-summarize workflow
* Introduction to CrewAI: agents, tasks, roles, goals, and the Crew orchestration model
* CrewAI lab: defining a Researcher agent and a Writer agent working on a shared task
* Comparing frameworks: when to use LangChain, LangGraph, CrewAI, n8n, or Claude Code for a given
workflow
* Multi-agent design principles: specialization, delegation, inter-agent communication, and error recovery

***

## Learning Objectives

| Tier I — Units 1–2  (~2 Hours) |
| :-- |
| **LO 4.1:**  Define and classify the four primary multi-agent coordination architectures — hierarchical supervisor-worker, peer collaboration network, role-based sequential pipeline, and market-mechanism allocation — specifying the coordination assumptions, communication topology, characteristic failure modes, and representative use-case category for each pattern. |
| **LO 4.2:** Explain the state-sharing and message-passing mechanisms that enable inter-agent coordination in LangGraph's multi-agent implementation, tracing the lifecycle of a single task from supervisor delegation through specialist execution to result aggregation and final response generation. |
| **LO 4.3:** Identify and articulate the specific conditions under which multi-agent architectures provide demonstrable performance advantages over single-agent approaches — including tasks that exceed context window limits, require parallel execution, or benefit from adversarial critic agents — and the conditions under which they introduce counterproductive coordination overhead. |
| **Tier II — Units 3–4 (~4.5 Hours)** |
| **LO 4.4:** Implement a functional two-agent hierarchical system using LangGraph, with a supervisor agent that decomposes an input task and delegates sub-tasks to a specialist agent, demonstrating correct state schema definition, conditional routing logic, and result aggregation — and producing a logging output that traces the complete coordination sequence. |
| **LO 4.5:** Design and implement a minimum three-role agent pipeline — comprising researcher, analyst, and critic roles — for a defined complex task, specifying the input-output interface for each role, the information passed between roles, and the termination condition, and demonstrating the pipeline's execution on a provided task prompt. |
| **LO 4.6:**  Construct and execute a multi-agent workflow using AutoGen or CrewAI, demonstrating agent instantiation, role assignment, task handoff configuration, and termination logic — and producing a written comparison (minimum 200 words) of the implementation experience relative to the LangGraph approach used in **LO 4.4**. |
|  **Tier III —  Unit 5  (~1 Hour)** |
| **LO 4.7:** Analyze a provided multi-agent system execution log exhibiting at minimum two characteristic coordination failures using a structured four-dimension diagnostic rubric (task duplication, deadlock, contradiction, bottleneck), identifying the proximate architectural cause of each failure and proposing a specific structural intervention — not a prompt change — to remediate it. |
| **LO 4.8:** Compare the performance of a three-role multi-agent pipeline against a single advanced ReAct agent on a shared complex reasoning task, measuring and reporting task accuracy, total token consumption, wall-clock latency, and perceived output quality, and formulating a justified, evidence-based recommendation on whether multi-agent architecture is warranted for the specific task class tested. |
| **Tier IV — Units 4 and 6  (~0.5 Hour)** |
| **LO 4.9:**  Design a documented Multi-Agent System Architecture Specification (minimum 700 words) for a complex professional workflow of the student's choosing, specifying: (a) the coordination architecture pattern and its justification; (b) the agent role set with defined input-output interfaces; (c) the chosen orchestration framework and implementation rationale; (d) a minimum of two anticipated coordination failure modes and the structural mitigations designed to prevent them; and (e) the evaluation protocol — including metrics and baseline comparison — to determine whether the multi-agent approach outperforms a single-agent alternative. |


***

## HANDS-ON PROJECT

| Data Processing & Multi-Agent Pipeline |
| :-- |
| **Track A (Claude Code):** Use Claude Code in the Desktop app to build an automated data pipeline. Complete at least three steps: (1) ingest and clean a messy data file, (2) perform a basic analysis or transformation, (3) produce a formatted output (chart, summary table, or report). Use Plan mode first. Save your CLAUDE.md so the pipeline is reusable. | 
| **Track B (Open-Source):** Using the provided Google Colab notebooks, build a CrewAI Crew with at least two specialized agents (e.g., Researcher + Writer) that collaborate on a task from your workflow audit. Use Ollama as the LLM backend (free). Document the agent roles, goals, and the final output produced. All learners complete the Framework Selection Analysis as a standalone graded deliverable. |

***

## Curated Ressources

* [LangGraph Agent Orchestration](https://docs.langchain.com/oss/python/langgraph/overview)
* [CrewAI Multi-Agent Orchestration Documentation](https://docs.crewai.com/)
* [LangChain Documentation](https://docs.langchain.com/oss/python/langchain/overview)
* [Ollama: Running Local LLMs](https://ollama.com/)
* [Open AI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
* [Google Colab](https://colab.research.google.com/)

***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 05/09/2026 (C. Lizárraga)

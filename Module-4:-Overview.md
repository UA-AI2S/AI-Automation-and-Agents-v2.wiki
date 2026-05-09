## Building Ai Agents: Claude Code, LangChain, LangGraph & CrewAI
**Time:** 8 hours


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

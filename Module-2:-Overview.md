## No-Code Automation: Agent Reasoning Architectures and Tool Integration
**Time:** 8 hours

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/BuildingAIAutomationPipelines.png" width=900>

***

## Introduction
  
Module 2 is where theory becomes practice. You will build your first real automated pipelines using two
complementary no-code platforms: Claude Cowork, which is built into the Claude Desktop app and excels at
language-centric tasks like document generation and research synthesis; and n8n, a free, open-source workflow
automation platform with a visual canvas that lets you connect hundreds of applications without writing a line of
code.

A key design choice in this module is the deliberate pairing of a proprietary tool (Cowork) with an open-source
alternative (n8n). This is intentional: professional competence means being able to select and operate tools based
on organizational requirements, cost constraints, and data governance policies — not allegiance to any single
vendor. You will complete exercises in both tools and, in the case study activity, critically compare them on
dimensions that matter in real institutional deployments.

By the end of Module 2 you will have built at least one end-to-end automated pipeline and produced your first
Agent Instruction Log — a professional habit of documenting what instructions worked, what needed revision, and
where the agent made errors. This log will become a portfolio artifact.



***

## Topics Covered

* Getting started with Claude Cowork: granting folder access, giving tasks, reviewing and iterating on outputs
* What Cowork can do: research synthesis, file organization, document generation, formatted spreadsheets
and presentations
* Giving effective Cowork instructions: specificity, scope, checkpoints, and iterative refinement
* Connecting Claude to external services: Google Drive, Gmail, Slack, Google Calendar via the Connectors
menu
* Introduction to n8n: the visual canvas, nodes, triggers, and the community edition (free, self-hosted)
* Core automation logic: triggers, conditions, transformations, and actions — concepts applicable to any
platform
* Building a 3-node n8n workflow: trigger → data transformation → output to a destination
* When Cowork is not the right tool: recognizing tasks that require structured logic, local execution, or data
privacy
* Data governance primer: what information leaves your organization when you use cloud-based automation
tools production deployment considerations.

***

## Learning Objectives

| Tier 1 -  Units: 1-2 (~2 Hours) |
| :-- |
| **LO 2.1:** Define and distinguish the four primary LLM agent reasoning paradigms — Chain-of-Thought (CoT), ReAct (Reason + Act), Tree of Thoughts (ToT), and Language Agent Tree Search (LATS) — specifying their structural assumptions, inference-time computational requirements, and the categories of tasks for which each is theoretically best suited. |
| **LO 2.2:** Explain the mechanics of the ReAct (Reason + Act) interleaving pattern, tracing the sequence of thought generation, tool action invocation, and observation integration that constitutes a complete agent reasoning episode, including the conditions under which the loop terminates appropriately. |
| **LO 2.3:** Identify the functional components of a tool-calling agent architecture — specifically the LLM backbone, the tool registry, the action executor, and the memory module — and accurately describe the information flow between these components during a single task episode.|
| **Tier II — Units 3–4 (~4.5 Hours)** |
| **LO 2.4:** Implement a functional multi-tool ReAct agent using LangChain's AgentExecutor, integrating a minimum of two heterogeneous tool types (e.g., web search and Python REPL), demonstrating correct tool invocation, output parsing, and graceful error handling when a tool returns an unexpected response. |
| **LO 2.5:** Engineer a complete set of prompt components — including a system-level instruction, tool descriptions for at least two tools, and a minimum of one few-shot demonstration — that reliably direct a specified LLM agent toward a defined task goal, demonstrating evidence of iterative testing and revision.|
| **LO 2.6:** Construct an elementary stateful agent workflow using LangGraph, incorporating at least one conditional branching node whose routing logic is determined programmatically by the content or metadata of a preceding tool output, and demonstrating correct state schema definition and graph compilation.|
| **Tier III — Unit 5  (~1 Hour)** |
| **LO 2.7:**  Interpret and annotate a provided agent reasoning trace using a structured four-dimension rubric (logical coherence, tool appropriateness, efficiency of reasoning, termination quality), identifying at minimum three distinct deficiencies and proposing specific, actionable remediation strategies for each. |
| **LO 2.8:** Compare the empirical performance characteristics — including task accuracy, mean token consumption per episode, and average latency — of at least two reasoning architectures applied to a common benchmark task, and formulate justified, evidence-based conclusions about their relative suitability for three contrasting deployment scenarios. |
| **Tier IV — Units 4 and 6  (~0.5 Hour)** |
| **LO 2.9:**  Design a documented Architectural Specification Brief (minimum 500 words) for a domain-specific AI agent of the student's own choosing, articulating evidence-based rationale for: (a) the choice of reasoning architecture, (b) the tool set and tool description design, (c) the memory and state management strategy, and (d) the primary trade-offs accepted in exchange for the chosen design decisions, with explicit reference to the constraints of a defined deployment context.|


***

## HANDS-ON PROJECT
| Automated Office Productivity Pipeline |
| :-- |
| Choose one of the high-repetition tasks you identified in Module 1. Use Cowork or n8n to automate it end-to-end. |
| Example pipelines: (a) Cowork — grant access to a folder of meeting notes, instruct it to extract actionitems, assign owners, and produce a formatted follow-up email draft; (b) n8n — build a scheduled trigger that reads from a Google Sheet, filters rows by a condition, and writes a summary report to Google Drive. |
| Document your process in an Agent Instruction Log: record the instructions you gave, which worked on the first attempt, which needed revision, and what the agent got wrong. This log is a graded deliverable and a professional portfolio artifact. |


*** 

## Curated Resources

* [n8n Official Documentation](https://docs.n8n.io)
* [n8n Official YouTube Channel](https://www.youtube.com/@n8n-io)
* [Zapier University](https://learn.zapier.com)
* [Claude Cowork Documentation](https://docs.claude.ai)
* [Hugging Face Spaces](https://huggingface.co/spaces)

***

Created: 05/08/2026 (C. Lizárraga) <br>
Updated: 05/08/2026 (C. Lizárraga)
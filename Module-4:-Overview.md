## Multi-Agent Systems

**Time:** 8 hours

<!-- <p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Building_AIAgents_Two_Paths.png" width=900> -->

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Multi-Agent_Architectural_Decision_Flowchart.png" width=900>

*** 

<p><b>Presentation slides:</b> <a href="https://docs.google.com/presentation/d/1z0ogKUnDOAJaLmcJYqhFfjiYKKbH2-N-RoB2AoTeb78/edit?usp=sharing"><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module4_Intro.png" width=600"></a>

***

## a. Introduction

This module focuses on the design, implementation, and evaluation of multi-agent systems (MAS) — architectures where
specialized AI agents collaborate on tasks similarly to how humans work in teams. You will build a three-agent crew that plans birding trips, first in LangGraph and then in CrewAI, in a guided Jupyter notebook on Google Colab.

While multi-agent systems offer several advantages over single-agent designs (including parallelization, specialization, and built-in checks and balances), they come with trade-offs. Coordination overhead adds latency, increases token costs, and raises engineering complexity. A well-designed single agent will often outperform a poorly designed multi-agent system.

***

## b. Topics Covered

* Multi-agent coordination architectures and selecting among them
* LangGraph implementation of a role-based multi-agent crew
* Specifying agent roles and input–output interfaces
* Framework comparison: LangGraph vs. CrewAI (with AutoGen as a conceptual reference)
* Diagnosing coordination failures with the MAST taxonomy
* Comparing a multi-agent crew with a single agent

***

## c. Learning Objectives

* **Classify** the four coordination architectures and their characteristic failure points, and select one for a given task structure (LO 1)
* **Implement** a role-based crew in LangGraph, with shared state, nodes and edges, and a log of each agent's steps (LO 2)
* **Specify** each agent's role, tools, and instructions, and check the handoffs between agents (LO 3)
* **Compare** LangGraph and CrewAI on code readability, debugging, and fit for your own project (LO 4)
* **Diagnose** coordination failures using the MAST taxonomy and prescribe structural interventions (LO 5)
* **Evaluate** whether a multi-agent architecture is justified compared with a single agent with every tool, using output quality, agent steps, and coordination overhead (LO 6)


## d. Module 4 Checklist

| Chapter | Type | Primary LOs | Deliverable |
| :--: | :-- | :-- | :-- |
| **1** | Why Multi-Agent Systems Exist | LO 1, 6 | Chapter 1 Quiz |
| **2** | The Four Coordination Architecture Patterns | LO 1 | Chapter 2 Quiz |
| **3** | Orchestration Frameworks: LangGraph, AutoGen, and CrewAI | LO 2, 4 | Chapter 3 Quiz |
| **4** | Coordination Failure Taxonomy: : The MAST Framework
 | LO 5 | Chapter 4 Quiz |
| **5** | Evidence-Based Benchmarking | LO 6 | Chapter 5 Quiz |
| **Lab** | Guided Lab: A Bird Trip Crew in LangGraph | LO 2, 3, 6 | Colab notebook, Part 1 |
| **Project** | Hands-On Project: Framework Comparison | LO 4 | Same notebook, Part 2: the crew in CrewAI, log comparison, and three framework questions |
| **Discussion** | Multi-agent system outline for your domain | LO 1, 3, 5 | Discussion post + peer reply |


## e. Grade Weight Summary

| Grade Weight Summary |
| :-- |
| Chapter Quizzes (Units 1–5): 60% of module grade — 12% each |
| Guided Lab + Hands-On Project (one submitted notebook): 40% |
| Discussion Post + Peer Reply: Required for certificate; completion only (not weighted). Meaningful responses are expected |
| Self-Check Prompts | Ungraded practice |



***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 10/14/2026 (C. Lizárraga)

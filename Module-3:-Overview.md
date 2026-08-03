## AI with Memory & Integrations: MCP, LangChain Tools & Agent Memory

**Time:** 8 hours

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI_Agent_Memory_Integration.png" width=900>

## a. Introduction (~2 min)

Module 3 addresses one of the most important architectural questions in AI agent design: how does an agent
connect to the world, and how does it remember what it has done? The answer to the first question is tool use,
standardized through the Model Context Protocol (MCP). The answer to the second is memory — a concept that
encompasses short-term context, long-term vector storage, and episodic records of tool calls and agent actions.

We approach MCP as an open standard — not merely as a feature of the Claude Desktop app. You will read the
official MCP specification, understand its design goals, and compare it to LangChain's tool integration system,
which is the most widely used agent-tool interface in the open-source ecosystem. This comparative perspective
ensures that what you learn here transfers beyond any single product.

The Permission Log you began constructing during the Module 2 project grows significantly in this module. Every
integration you build — filesystem, email, calendar, vector database — requires an explicit access decision, and
every decision should be documented. This habit is both professionally valuable and a direct preparation for the
Module 5 responsible deployment capstone.


## b. Topics Covered (~2 min)
* What is the Model Context Protocol (MCP)? A plain-language explanation of the open standard for agent-
tool communication
* MCP architecture: hosts, clients, servers, and the tool call lifecycle
* Desktop Extensions in the Claude app: browsing, installing, and configuring MCP servers
* Web connectors vs. desktop extensions: what's the difference and when to use each
* **Parametric vs. non-parametric memory** — the foundational distinction between what a model knows from training and what it retrieves at runtime
* **Six-stage RAG pipeline** — document ingestion, text splitting, embedding, vector indexing, retrieval, and augmented generation as a structured engineering discipline
* **LangChain conversational memory types** — four memory architectures with distinct cost-fidelity trade-offs
* **Retrieval optimization** — chunking strategies, MMR vs. similarity search, metadata filtering, and context compression
* **RAGAS evaluation** — four quantitative metrics for diagnosing and prioritizing RAG failure modes



## c. Learning Objectives (~2 min)

+ Differentiate parametric and non-parametric memory in LLM systems.
+ Explain the stages of a Retrieval-Augmented Generation (RAG) pipeline.
+ Compare LangChain conversational memory types across key implementation
criteria.
+ Implement an end-to-end RAG pipeline using LangChain.
+ Configure a conversational agent with persistent memory.
+ Optimize a RAG pipeline using chunking and retrieval strategies.
+ Interpret RAG evaluation metrics to diagnose system performance.
+ Evaluate RAG system failures and recommend remediation strategies.
+ Design a memory architecture for a domain-specific conversational agent.


## d. Module Checklist (~1 min)

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module4_Units_Plan.png" width=700>

## e. Grade Weight Summary (~2 min)

| Grade Weight Summary |
| :-- |
| Coordination Failure Diagnosis Report (Unit 5 , Part A), 30% of module grade - summative |
| Comparative Evaluation Report (Unit 5, Part B), 25% of module grade - summative |
| Module Portfolio: Framework Comparison + Benchmark Table + MAS Outline (Unit 4), Portfolio grade - required artifact collection |
| Concept Quiz (Unit 2), formative only - 80% threshold gates Unit 3 access |
| Guided Lab Submission: Colab Notebook + Role Specification (Unit 3), formative - required to unlock Unit 4 |


***

Created: 05/09/2026 (C. Lizarraga) <br>
Updated: 05/09/2026 (C. Lizárraga)

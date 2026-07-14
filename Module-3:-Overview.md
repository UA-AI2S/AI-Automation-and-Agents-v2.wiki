## AI with Memory & Integrations: MCP, LangChain Tools & Agent Memory

**Time:** 8 hours

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI_Agent_Memory_Integration.png" width=900>

****

## Introduction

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

***

## Topics Covered
* What is the Model Context Protocol (MCP)? A plain-language explanation of the open standard for agent-
tool communication
* MCP architecture: hosts, clients, servers, and the tool call lifecycle
* Desktop Extensions in the Claude app: browsing, installing, and configuring MCP servers
* Web connectors vs. desktop extensions: what's the difference and when to use each
* LangChain Tools and Toolkits: the parallel open-source standard for agent-tool integration used in
production systems
* Building a multi-step integration: connecting calendar + email + a document store
* Agent memory architecture: three types
* Short-term memory: the context window — what fits, what doesn't, and why it matters
* Long-term memory: vector databases — embeddings, similarity search, and ChromaDB as a free open-
source vector store
* Episodic memory: tool call logs — how agents record and replay prior actions
* Data flow awareness: understanding what information leaves your machine and where it goes
* Permission scoping: the principle of minimal authority in practice
* Troubleshooting integrations: when tools don't respond, return errors, or produce unexpected results

***

## Learning Objectives

| Tier I — Units 1–2  (~2 Hours) |
| :-- |
| **LO 3.1:** Define and distinguish the two primary classes of LLM memory — parametric memory (knowledge encoded in model weights during training) and non-parametric memory (knowledge retrieved dynamically from external stores at inference time) — and explain why non-parametric memory is essential for agents operating on private, recent, or domain-specific information. |
| **LO 3.2:** Explain the end-to-end Retrieval-Augmented Generation pipeline by tracing the flow of information through its six functional stages — document ingestion, text splitting, embedding generation, vector store indexing, similarity retrieval, and augmented generation — identifying the design decision made at each stage and its downstream consequences for retrieval quality and answer fidelity. |
| **LO 3.3:**  Identify and compare the four principal LangChain conversational memory types — ConversationBufferMemory, ConversationSummaryMemory, ConversationEntityMemory, and VectorStoreRetrieverMemory — along four criteria: token cost per turn, fidelity of context retention, suitability to session length, and implementation complexity. |
| **Tier II — Units 3–4  (~4.5 Hours)** |
| **LO 3.4:**  Implement a functional end-to-end RAG pipeline using LangChain, integrating a document loader, a RecursiveCharacterTextSplitter, an OpenAI or open-source embedding model, a Chroma or FAISS vector store, and a RetrievalQA chain — demonstrating correct document ingestion and accurate context-grounded answer generation on a provided test document corpus. |
| **LO 3.5:** Configure a multi-turn conversational agent with memory persistence using at least two different LangChain memory types, demonstrating accurate context retention across a minimum of eight consecutive conversation turns and comparing the token consumption profile of each memory configuration. |
| **LO 3.6:** Optimize a provided baseline RAG pipeline by systematically varying at least two chunking strategies (e.g., fixed-size vs. semantic) and two retrieval methods (similarity search vs. MMR), recording the impact of each variation on retrieval precision and answer quality using a structured experiment log. |
| **Tier III — Unit 5 (~1 Hour)** |
| **LO 3.7:** Interpret the four RAGAS evaluation metrics — faithfulness, answer relevance, context precision, and context recall — for a provided RAG system test run, identifying which specific pipeline component (retriever, splitter, generator) is most likely responsible for each observed metric deficiency, supported by explicit reasoning grounded in the mechanics of each pipeline stage. |
| **LO 3.8:** Evaluate a deliberately degraded RAG system exhibiting at minimum two failure modes — hallucination, retrieval failure, context overflow, or semantic drift — by running a structured diagnostic protocol, producing a written evaluation report that ranks the severity of each failure and justifies a prioritized remediation plan with reference to specific pipeline configuration changes. |
| **Tier IV — Units 4 and 6  (~0.5 Hour)** |
| **LO 3.9:** Design a Memory Architecture Specification Brief (minimum 600 words) for a domain-specific conversational agent of the student's choosing, specifying: (a) the choice of memory type(s) and justification relative to session length and entity complexity; (b) the RAG pipeline configuration including embedding model, vector store, chunking strategy, and retrieval method; (c) the token budget management strategy; and (d) the evaluation protocol to be used post-deployment, with explicit reference to RAGAS or equivalent metrics. |

***

## HANDS-ON PROJECT

| Research Assistant Workflow with Live Integrations |
| :-- |
| Build a Cowork-powered research and reporting pipeline that connects to at least two external services.|
| Example: connect Gmail and Google Drive, then instruct Claude to (1) scan a specified email label for research requests, (2) search a Drive folder for relevant existing documents, (3) synthesize a response incorporating both sources, and (4) save a formatted report back to Drive with a bibliography. |
| n8n alternative: build an equivalent workflow using n8n nodes for Gmail, Google Drive, and a text-output step — achieving the same integration without a paid Claude subscription. |
| Document every permission you grant and why, creating a Permission Log entry for each service. Note the data residency of each service (where your data goes). This log is a graded deliverable that feeds directly into the Module 5 capstone audit. |

***

## Curated Resources

* [MCP Official Documentation](https://modelcontextprotocol.io/docs/getting-started/intro)
* [LangChain Tools](https://docs.langchain.com/oss/python/langchain/tools)
* [ChromaDB Documentation](https://docs.trychroma.com/docs/overview/introduction)
* [Perfect Workflow Orchestration](https://docs.prefect.io/v3/get-started)
* [Hugging Face: Embedding Models](https://huggingface.co/models?pipeline_tag=feature-extraction)



***

Created: 05/09/2026 (C. Lizarraga) <br>
Updated: 05/09/2026 (C. Lizárraga)

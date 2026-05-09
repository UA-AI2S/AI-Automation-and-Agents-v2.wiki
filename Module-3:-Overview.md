## AI with Memory & Integrations: MCP, LangChain Tools & Agent Memory

**Time:** 8 hours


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

## Welcome to the AI Automation and Agents Course (v2).

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI_Automation_Agents.png" width=900>

***

### Course Description

This course moves beyond individual [AI prompts](https://en.wikipedia.org/wiki/Prompt_engineering) into the world of [AI agents](https://en.wikipedia.org/wiki/AI_agent) and [automated workflows](https://en.wikipedia.org/wiki/Workflow) — systems
that can take actions, use tools, manage files, and complete multi-step tasks on your behalf. Learners will
progress from [no-code automation tools](https://en.wikipedia.org/wiki/No-code_development_platform) through to structured agent frameworks used in industry, gaining
transferable skills applicable to any organization or platform.

The course is structured around a layered tool strategy: early modules introduce accessible no-code and low-
code tools ([Claude Cowork](https://claude.com/product/cowork), [n8n](https://n8n.io/)) to build automation intuition, while later modules introduce the leading open-
source agent frameworks — [LangChain](https://www.langchain.com/), [LangGraph](https://www.langchain.com/langgraph), and [CrewAI](https://crewai.com/) — through guided [Jupyter Notebook labs](https://jupyter.org/) on
[Google Colab](https://colab.research.google.com/). Throughout, the emphasis remains practical and workforce-relevant.

The course closes with a dedicated capstone module on responsible agentic AI, grounded in published
frameworks including the [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework), 
covering how to deploy agents
safely, audit their behavior, and communicate automation policies to institutional stakeholders.

### Course Learning Outcomes

Upon successful completion of this course, learners will be able to:
1. Design a comprehensive AI agent system specification — selecting and justifying
the reasoning architecture, prompt engineering strategy, memory configuration,
retrieval pipeline, and multi-agent coordination pattern — that coherently addresses a
defined task structure, user population, and deployment context, and demonstrates
the architectural reasoning and computational thinking required by the course.
2. Implement functional, end-to-end AI agent pipelines — integrating tool registries,
vector embedding and retrieval systems, conversational memory modules, stateful
multi-agent workflows, and production observability instrumentation — using current
industry frameworks, with demonstrated correctness, modularity, and reproducibility.
3. Diagnose failures in AI agent systems by analyzing reasoning traces, RAGAS
evaluation outputs, multi-agent coordination logs, and observability dashboards —
attributing each observed deficiency to a specific architectural cause rather than a
surface symptom and proposing structurally grounded remediations with predicted
behavioral outcomes.
4. Evaluate an AI agent system’s production readiness against a multidimensional
framework — spanning task performance accuracy, tool and retrieval reliability,
coordination efficiency, token cost, latency, and safety behavior — formulating
evidence-based architectural recommendations and comparing multi-agent designs
against single-agent baselines to determine when added complexity is warranted.
5. Apply responsible AI governance frameworks — including the EU Artificial
Intelligence Act risk classification tiers and the NIST AI Risk Management Framework
— to produce the full set of accountability and compliance documentation required for
a production agent deployment: risk register, system card, incident response plan,
and data provenance statement, communicated with precision to both technical and
non-technical organizational stakeholders.

<!--
* Define and explain: core [AI agent concepts](https://en.wikipedia.org/wiki/AI_agent) — the agent loop, tool use, memory, orchestration, and multi-agent architectures (Bloom's L1–L2)
* Map and evaluate: real workplace workflows to identify automation opportunities and select appropriate
tools and frameworks (L2–L4)
* Build and deploy: no-code automation pipelines using [Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) and [n8n](https://docs.n8n.io/), connected to live external
services (L3)
* Configure and apply: the [Model Context Protocol (MCP)](https://en.wikipedia.org/wiki/Model_Context_Protocol) to integrate AI agents with filesystems, databases, and cloud APIs (L3)
* Develop and run: multi-agent systems using [LangChain](https://www.langchain.com/), [LangGraph](https://www.langchain.com/langgraph), and [CrewAI](https://docs.crewai.com/en/introduction) in Python-based [Jupyter
Notebook](https://jupyter.org/) environments (L3–L4)
* Analyze and compare: automation framework options — [no-code](https://en.wikipedia.org/wiki/No-code_development_platform), [low-code](https://en.wikipedia.org/wiki/Low-code_development_platform), and code-first — and justify
tool selection for a given workflow (L4)
* Audit and document: an AI workflow for safety, privacy, and reversibility, producing a responsible
deployment policy aligned to the [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) (L4)
-->

***

## Course Overview

| # | Module | Key Topics - Focus Area | Hours |
| :--: | :-- | :-- | :--: |
| 1 | [**From Prompts to Pipelines:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1) Thinking Like an Automation Designer |  Foundational agent theory; Four core properties of weak agency (autonomy, reactivity, pro-activeness, social ability); Belief-Desire-Intention (BDI) cognitive architecture; Rationality and the intentional stance; Introduction to LangChain and the ReAct loop | 8 hours |
| 2 | [**No-Code Automation:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-2:-Overview) Agent Reasoning Architectures and Tool Integration | Reasoning paradigms: Chain-of-Thought, ReAct, Tree of Thoughts, LATS; Tool integration and LangChain AgentExecutor; Prompt engineering for agent behavioral control; Stateful workflows with LangGraph; Architectural trade-off assessment | 8 hours| 
| 3 | [**AI with Memory & Integrations:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-3:-Overview) Memory Architectures and Retrieval-Augmented Generation| Parametric vs. non-parametric memory; RAG pipeline design (ingestion, embedding, retrieval, generation); Conversational memory types and management; Context window optimization and chunking strategies; RAG quality evaluation with RAGAS | 8 hours |
| 4 | [**Building AI Agents:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-4:-Overview) Multi-Agent Systems and Orchestration |  Multi-agent coordination architectures (hierarchical, peer, pipeline, market-based); Agent role specialization and interface design; Orchestration frameworks: LangGraph, AutoGen, CrewAI; Coordination failure analysis and remediation; Multi-agent vs. single-agent performance benchmarking |  8 hours |
| 5 | [**Responsible Agentic AI:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-5:-Overview) Production Deployment, Evaluation, and Responsible AI |  Production infrastructure for AI agent systems; Systematic evaluation frameworks and CI/CD pipelines; Observability and monitoring with LangSmith and OpenTelemetry; Responsible AI risk assessment (EU AI Act, NIST AI RMF); Governance documentation: system cards, risk registers, incident response plans | 8 hours |

***

Created: 04/20/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga).




## Welcome to the AI Automation and Agents Course (v2).

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI_Automation_Agents.png" width=900>

***

### Course Description

This course moves beyond individual [AI prompts](https://en.wikipedia.org/wiki/Prompt_engineering) into the world of [AI agents](https://en.wikipedia.org/wiki/AI_agent) and [automated workflows](https://en.wikipedia.org/wiki/Workflow): systems
that can take actions, use tools, manage files, and complete multi-step tasks on your behalf. Learners will
progress from foundational agent theory through to structured agent frameworks used in industry, gaining
transferable skills applicable to any organization or platform.

The course follows a layered progression. Module 1 builds the conceptual foundation: defining what agents are,
surveying the [no-code](https://en.wikipedia.org/wiki/No-code_development_platform)/low-code/code-first automation spectrum, and introducing [Claude Desktop](https://claude.ai/) for hands-on agent
interaction. Subsequent modules introduce the leading open-source agent frameworks ([LangChain](https://www.langchain.com/),
[LangGraph](https://www.langchain.com/langgraph), and [CrewAI](https://crewai.com/)) through guided [Jupyter Notebook labs](https://jupyter.org/) on [Google Colab](https://colab.research.google.com/), covering reasoning
architectures, tool integration, memory, retrieval-augmented generation, and multi-agent coordination.
Throughout, the emphasis remains practical and workforce-relevant.

The course closes with a dedicated module on responsible agentic AI, covering production deployment,
evaluation, observability, security (the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/)), and governance grounded in the
[EU AI Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) and the [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework).

### Course Learning Outcomes

Upon successful completion of this course, learners will be able to:
1. Design a comprehensive AI agent system specification, selecting and justifying
the reasoning architecture, prompt engineering strategy, memory configuration,
retrieval pipeline, and multi-agent coordination pattern for a defined task structure,
user population, and deployment context.
2. Implement functional, end-to-end AI agent pipelines that integrate tool registries,
vector embedding and retrieval systems, conversational memory modules, stateful
multi-agent workflows, and production observability instrumentation using current
industry frameworks.
3. Diagnose failures in AI agent systems by analyzing reasoning traces, RAGAS
evaluation outputs, multi-agent coordination logs, and observability dashboards,
attributing each deficiency to a specific architectural cause and proposing structurally
grounded remediations.
4. Evaluate an AI agent system’s production readiness across task accuracy, tool and
retrieval reliability, coordination efficiency, token cost, latency, and safety behavior,
formulating evidence-based recommendations and determining when multi-agent
complexity is warranted over single-agent designs.
5. Apply responsible AI governance frameworks (EU AI Act risk classification tiers,
NIST AI Risk Management Framework) to classify an agent system’s risk level,
specify mitigations and human oversight checkpoints, and produce accountability
documentation including model cards, system cards, risk registers, and incident
response plans.


***

## Course Overview

| # | Module | Key Topics | Hours |
| :--: | :-- | :-- | :--: |
| 1 | [**From Prompts to Pipelines:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1) Thinking Like an Automation Designer | The agent loop (perceive → plan → act → observe); Automation landscape: no-code, low-code, and code-first; Workflow anatomy and automation candidate identification; Introduction to Claude Desktop; Key vocabulary and realistic expectations | 8 hours |
| 2 | [**Agent Reasoning Architectures and Tool Integration**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-2:-Overview) | Reasoning paradigms: Chain-of-Thought, ReAct, Tree of Thoughts, LATS; Tool integration with LangChain; Prompt engineering for agent behavioral control; Reasoning trace evaluation; Architectural trade-off assessment | 8 hours |
| 3 | [**Total Recall:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-3:-Overview) Memory Architectures and Retrieval-Augmented Generation | Parametric vs. non-parametric memory; Six-stage RAG pipeline design; Conversational memory types and management; Retrieval optimization and context window management; RAG quality evaluation with RAGAS | 8 hours |
| 4 | [**Multi-Agent Systems**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-4:-Overview) | Multi-agent coordination architectures; LangGraph multi-agent implementation; Three-role agent pipeline design; Framework comparison: CrewAI vs. LangGraph; Coordination failure diagnosis and remediation | 8 hours |
| 5 | [**Responsible Agentic AI:**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-5:-Overview) Production Deployment, Evaluation, and Responsible AI | From prototype to production: technical debt and infrastructure; Multi-dimensional agent evaluation and CI/CD quality gates; Observability with LangSmith and OpenTelemetry; OWASP Top 10 for LLM and agentic applications; Responsible AI governance: EU AI Act, NIST AI RMF, human-in-the-loop | 8 hours |

***

Created: 04/20/2026 (C. Lizárraga) <br>
Updated: 08/28/2026 (M. Yung)




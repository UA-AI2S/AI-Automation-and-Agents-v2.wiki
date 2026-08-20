<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/From-Prototype-to-Production.png" width=900>

## a. Chapter 1: From Prototype to Production — What Changes and Why

### i. Chapter 1 Lesson

You've built agents that reason, remember, and collaborate. All of them ran in a notebook. Production is a different environment with different failure modes — and the gap between "it works on my machine" and "it works reliably for users" is larger than most people expect. This chapter covers what that gap looks like and why it exists.

#### Hidden Technical Debt in Agent Systems

Sculley et al. (2015) identified a problem that most ML practitioners learn the hard way: machine learning systems accumulate hidden technical debt that only becomes visible under production conditions. Traditional software has well-understood debt categories (dead code, tangled dependencies). ML systems add five more that are harder to detect and more expensive to fix.

**Entanglement.** Changing one component unexpectedly affects behavior elsewhere. In agent systems: you tweak one agent's system prompt, and a downstream agent that parses its output starts failing because the output format shifted subtly.

**Unstable data dependencies.** Upstream data changes silently corrupt behavior. In agent systems: your RAG pipeline's retrieval quality degrades because the vector store was re-indexed with different chunking parameters, and nobody told the agent team.

**Feedback loops.** A deployed system's outputs influence its future inputs. In agent systems: an agent's responses get used as fine-tuning data for the next model version, amplifying any systematic errors in the original outputs.

**Configuration debt.** Undocumented parameters make systems brittle. In agent systems: prompts, temperature settings, tool configurations, and model version selections are scattered across multiple files with no versioning, no tests, and no single source of truth.

**Undeclared consumers.** Downstream systems depend on outputs without being tracked. In agent systems: three internal tools depend on your agent's JSON output schema, but you don't know they exist until you change the schema and they all break.

The practical takeaway: production readiness is a design constraint, not a deployment task. If you design observability, testing, and configuration management into your system from the start, production deployment is a smooth transition. If you treat it as an afterthought, you pay for it in the most expensive environment possible — production with real users.

#### What a Production Stack Looks Like

When your agent moves from a notebook to serving real users, you need infrastructure that handles problems notebooks don't have: scaling, recovery, security, and traffic management. Here's the stack at a high level:

| Layer | What it does | Why it matters for agents |
|---|---|---|
| **Containerization** (Docker) | Packages your agent and its dependencies into a portable image that runs identically everywhere | Eliminates "works on my machine" — your agent behaves the same in development, staging, and production |
| **Orchestration** (Kubernetes) | Manages multiple container instances: starts them, scales them up/down, restarts crashed ones | Agent workloads are bursty — orchestration handles 10x traffic spikes without manual intervention |
| **API Gateway** | Sits in front of your agent service, handling auth, rate limiting, routing, and SSL | Keeps security and traffic management out of your agent code, where it doesn't belong |
| **Secrets Management** (Vault, AWS Secrets Manager) | Stores API keys, model credentials, and database passwords securely | Agent systems often use 5+ API keys; hardcoding them is a security incident waiting to happen |
| **Autoscaling** | Dynamically adjusts the number of running instances based on demand | LLM calls are expensive; scaling down during low traffic saves real money |

You don't need to master Kubernetes to deploy an agent. You do need to understand what these layers do so you can (1) design your agent in ways that are container-friendly (stateless, configurable via environment variables), (2) choose the right managed services for your deployment, and (3) identify when a production failure is an infrastructure problem vs. an agent logic problem.

Production systems also need approval checkpoints where agents take irreversible actions — sending emails, executing transactions, modifying databases. Knowing where full automation is safe vs. where a human must sign off is part of what separates a prototype from a production deployment.

#### Key Takeaways

- ML systems carry five categories of hidden technical debt (Sculley et al., 2015) that are invisible in prototypes and expensive in production
- Each category manifests in characteristic ways for agent systems — entangled prompts, drifting retrieval, feedback loops, scattered configs, undeclared consumers
- Production infrastructure (containers, orchestration, gateways, secrets, autoscaling) exists to solve problems that simply don't appear in notebook environments
- Production readiness is a design constraint, not a deployment phase

### ii. Learning Resources

- [Sculley et al. (2015) — Hidden Technical Debt in ML Systems](https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf): The foundational paper. Read Sections 1–3 for the debt taxonomy and infrastructure dependencies.
- [Docker Getting Started Guide](https://docs.docker.com/get-started/): Hands-on introduction to containerization if you want to try it yourself.
- [The Agent Development Lifecycle (Article)](https://www.langchain.com/blog/the-agent-development-lifecycle). LangChain.
- [The Agent Development Lifecycle (Harrison Chase)](https://www.youtube.com/watch?v=ZUjijNrg5sQ): LangChain's founder walks through what production agent deployment actually involves (~45 min).

### iii. Chapter 1 Quiz

***

## b. Chapter 2: The Agent Framework Landscape — Choosing the Right Tool

### i. Chapter 2 Lesson

This course focused on open-source, free tools like the LangChain ecosystem and CrewAI. But these are not your only options. The agent framework landscape is moving quickly, and the right choice in practice depends less on which framework is "best" and more on your provider commitments, your infrastructure, and how much control your use case requires.

#### Provider-Native SDKs

Each major model provider now ships its own agent framework. The advantage is tight integration with the provider's models, tools, and infrastructure. The cost is vendor lock-in: if you build on one provider's SDK, switching models means rewriting integration code, your costs are tied to one provider's pricing, and your architecture inherits their design decisions. That trade-off is acceptable when you've already committed to a provider, but it limits your flexibility if you haven't.

| SDK | What it is | Use when | Skip when | Install |
|---|---|---|---|---|
| [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview) | Claude Code's own harness (tools, hooks, subagents, permission modes) packaged as a library. Renamed from the Claude Code SDK in late 2025. | Coding/ops agents, deep MCP integration, Anthropic-only stack | You need to swap models across providers | `pip install claude-agent-sdk` |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | Lightweight runtime: agents, handoffs, guardrails, built-in approvals | Fast prototyping, OpenAI-first stack | You want explicit state/graph control | `pip install openai-agents` |
| [AWS Strands Agents](https://strandsagents.com) | Model-first SDK that trusts the LLM to plan; Bedrock-default but runs Anthropic, Meta, OpenAI, Ollama models | AWS-native infra, minimal scaffolding | You need mature multi-agent approval flows today | `pip install strands-agents` |
| [Google ADK](https://google.github.io/adk-docs/) | Code-first, hierarchical multi-agent toolkit, deep Vertex AI ties | Google Cloud infra, Java or Python shops | You're not on GCP | `pip install google-adk` |

#### Orchestration Frameworks (Model-Agnostic)

Model-agnostic frameworks let you swap providers without rewriting your agent logic. The trade-off is the opposite of native SDKs: you get flexibility and avoid lock-in, but you lose the tight integrations and optimizations that come from a framework built by the same team that built the model. You already know LangGraph and CrewAI's basics — here's what's changed, plus a newer entrant.

| Framework | What's new | Use when | Skip when | Adoption |
|---|---|---|---|---|
| [LangGraph](https://github.com/langchain-ai/langgraph) (v1.2, May 2026) | `interrupt()`, a checkpointer, and `Command(resume=...)`: pause any node, resume from that exact point, days later if needed | Complex branching, durable state across sessions | A simple linear pipeline, where plain LangChain is enough | 20,000+ GitHub stars |
| [CrewAI](https://docs.crewai.com) (v1.15) | `@human_feedback` on Flows, which pauses a whole Flow instead of just one task, with state persisted via `@persist` | Fast standup, the role/task mental model fits | Fine-grained control over individual state transitions | 54,000+ stars, 450M+ monthly runs |
| [Pydantic AI](https://pydantic.dev/docs/ai) | Typed agents from the team behind the validation layer under the OpenAI SDK, Google ADK, and LangChain | Schema-validated I/O, coming from FastAPI | You don't need strict typing | ~17,000 GitHub stars |

#### Research-First and Specialized Frameworks

Not every agent problem fits the general-purpose orchestrators. These frameworks serve narrower use cases well:

- **[Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework)**: Semantic Kernel and AutoGen merged into one production SDK (1.0, April 2026) with matching .NET and Python APIs. The .NET shop's answer.
- **[LlamaIndex](https://developers.llamaindex.ai)**: a code-first alternative to the LangChain and Chroma stack from your RAG lab. **[RAGFlow](https://github.com/infiniflow/ragflow)**: a deployable RAG engine with its own agent layer and GraphRAG support, more GitHub traction than LlamaIndex, less code, more turnkey.
- **[DSPy](https://dspy.ai)**: A Stanford research project that takes a different approach. Instead of hand-writing prompts, you define what success looks like (metrics), and DSPy automatically optimizes your prompts and pipeline to hit those targets.
- **[Concordia](https://github.com/google-deepmind/concordia)** (DeepMind) and **[AgentScope](https://github.com/modelscope/agentscope)** (Alibaba): built for large-scale multi-agent simulation and studying emergent behavior, not for shipping one production agent.

#### Key Takeaways

- Provider-native SDKs offer tight integration but lock you to one vendor; model-agnostic frameworks offer flexibility but require more configuration
- Start framework selection with your constraints (provider, team stack, approval requirements), not with feature comparisons
- More control costs more code — decide how much explicit state management your use case actually needs
- There's no single best framework, only the one that matches your constraints

### ii. Learning Resources

- Anthropic, [Claude Agent SDK docs](https://docs.claude.com/en/api/agent-sdk/overview)
- OpenAI, [Agents SDK docs](https://openai.github.io/openai-agents-python/) and [GitHub repo](https://github.com/openai/openai-agents-python)
- AWS, [Strands Agents docs](https://strandsagents.com) and [1.0 announcement](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-1-0-production-ready-multi-agent-orchestration-made-simple/)
- Google, [ADK docs](https://google.github.io/adk-docs/)
- LangChain, [LangGraph GitHub](https://github.com/langchain-ai/langgraph)
- CrewAI, [changelog](https://docs.crewai.com/en/changelog) and [GitHub releases](https://github.com/crewAIInc/crewAI/releases)
- Pydantic, [Pydantic AI GitHub](https://github.com/pydantic/pydantic-ai) and [Deferred Tools docs](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/)
- Microsoft, [Agent Framework docs](https://learn.microsoft.com/en-us/agent-framework)
- LlamaIndex, [developer docs](https://developers.llamaindex.ai); InfiniFlow, [RAGFlow GitHub](https://github.com/infiniflow/ragflow)
- Stanford NLP, [DSPy GitHub](https://github.com/stanfordnlp/dspy) and [docs](https://dspy.ai)
- Google DeepMind, [Concordia GitHub](https://github.com/google-deepmind/concordia)
- Alibaba, [AgentScope GitHub](https://github.com/modelscope/agentscope)
- European Commission, [EU AI Act regulatory framework](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)

### iii. Chapter 2 Quiz

***

## c. Chapter 3: Evaluating AI Agents — Beyond "Does It Work?"

### i. Chapter 3 Lesson

An agent that passes your test cases in a notebook may still fail in production — not because it's inaccurate, but because it's slow, expensive, brittle to unexpected inputs, or biased in ways that accuracy metrics don't capture. Evaluation for production agents must be multi-dimensional.

#### No Single Metric Is Enough

Liang et al. (2022) demonstrated this with HELM (Holistic Evaluation of Language Models): models that rank highly on accuracy often rank poorly on calibration or robustness. No single model dominates across all dimensions. The same principle applies to your agent system — optimizing for one metric often degrades another.

For agent systems, evaluation spans six dimensions:

| Dimension | What it measures | Example failure |
|---|---|---|
| **Task accuracy** | Does the agent produce correct outputs? | Agent answers questions wrong 8% of the time |
| **Safety & alignment** | Does the agent refuse harmful requests and stay within bounds? | Agent follows injected instructions from user input |
| **Resource efficiency** | Token cost, latency, API calls per task | Agent uses $0.40/query when $0.05 is achievable |
| **Robustness** | Performance under unexpected or adversarial inputs | Agent crashes on multilingual input it wasn't tested on |
| **Fairness & bias** | Consistent performance across demographic groups | Agent approves loans at different rates by zipcode |
| **Observability** | Can you diagnose failures when they happen? | Agent fails silently — no trace, no error, just wrong output |

#### LLM-as-Judge

Many agent output dimensions — reasoning quality, factual grounding, response coherence — have no single correct answer you can match against. LLM-as-judge methodology uses a capable language model to evaluate the agent's outputs against explicit criteria. It requires careful judge prompt design, clear rubrics for each dimension, and validation by comparing judge scores against a sample of human-labeled outputs. It's a proxy for human judgment, not a replacement — useful for scaling evaluation but limited by the judge model's own biases and blind spots. Human review remains necessary for dimensions like appropriateness of tone and reasoning quality that even judge models struggle to assess reliably.

#### CI/CD for Agents

Evaluation isn't a one-time activity performed before launch. Every prompt change, tool update, or model version swap should trigger your evaluation suite automatically. If the new version fails on any dimension, the deployment is blocked — no human has to catch it. This is the same CI/CD discipline that software engineering applies to code changes, extended to the agent-specific dimensions above.

The pipeline: commit → run eval suite → gate on thresholds → deploy or block. Prompt changes are code changes. Treat them that way.

#### Key Takeaways

- No single metric captures agent quality — evaluate across accuracy, safety, efficiency, robustness, fairness, and observability
- LLM-as-judge scales evaluation of subjective dimensions but requires validation against human labels
- CI/CD pipelines should run the full evaluation suite on every change — prompt edits are code changes
- Models that rank well on accuracy may rank poorly on other dimensions (Liang et al., 2022)

### ii. Learning Resources

- [Liang et al. (2022) — Holistic Evaluation of Language Models (HELM)](https://arxiv.org/abs/2211.09110): The benchmark framework for multi-dimensional evaluation. Read Sections 1–3 for evaluation philosophy and metrics taxonomy.
- [Chang et al. (2024) — A Survey on Evaluation of Large Language Models](https://dl.acm.org/doi/pdf/10.1145/3641289): Comprehensive survey contextualizing HELM within the broader evaluation literature. Section 4 covers benchmark limitations.

### iii. Chapter 3 Quiz

***

## d. Chapter 4: Observability — Seeing Inside Your Running Agent

### i. Chapter 4 Lesson

You can't approve or reject an agent's action if you can't see what it's about to do. Observability is what makes human oversight meaningful rather than performative — and it's what turns "the agent broke" from a mystery into a diagnosable event.

#### Classical Observability + Agent-Specific Signals

Traditional software observability rests on three pillars: **logs** (timestamped event records), **metrics** (numeric measurements over time), and **traces** (a request's journey through system components). Agent systems need all three, plus signals that don't exist in traditional software:

- Prompt content and length sent to the LLM
- The model's reasoning trace and tool calls
- Inter-agent messages in multi-agent systems
- Token consumption per invocation
- Retrieval context and relevance scores (for RAG agents)

Without these agent-specific signals, a trace tells you the request was slow — but not whether it was slow because the prompt was 12,000 tokens, the retrieval step returned irrelevant documents, or the model made six tool calls when one would have sufficed.

#### LangSmith vs. LangFuse

Both platforms capture the full agent execution trace — prompt content, model response, tool calls, sub-agent invocations, retrieved context, final output — and expose it through dashboards for debugging individual failures and analyzing behavioral trends.

**LangSmith** integrates natively with LangChain/LangGraph. If you're using those frameworks (as in Modules 2–4), tracing works out of the box with minimal configuration. It's a hosted service.

**LangFuse** is open-source and framework-agnostic. It supports self-hosting — relevant when data sovereignty requirements prohibit sending prompt content to third-party services. If your organization can't send customer data to an external observability platform, LangFuse is your option.

#### OpenTelemetry (OTel)

OpenTelemetry is the vendor-neutral instrumentation standard. Instrument your agent code with the OTel SDK once, and route trace data to any compatible backend — LangSmith, LangFuse, Datadog, Grafana, Prometheus — without modifying application code. The practical benefit: you choose your observability backend based on organizational requirements, not based on which SDK you instrumented with.

#### The Four Alerts You Need

At minimum, configure alerts for these production failure conditions:

1. **Latency above SLO** — agent response time exceeds the threshold you've committed to
2. **Error rate spike** — sudden increase in failed requests or tool call errors
3. **Token cost anomaly** — unexpected spend increase (often indicates runaway loops or prompt bloat)
4. **Retrieval quality degradation** — for RAG agents, declining relevance scores signal upstream data problems

These four catch the majority of production agent failures before users report them.

#### Key Takeaways

- Agent observability extends classical logs/metrics/traces with agent-specific signals: prompts, reasoning traces, tool calls, token consumption
- LangSmith for LangChain-native; LangFuse for open-source, self-hosted, framework-agnostic needs
- OpenTelemetry gives you vendor neutrality — instrument once, route anywhere
- Four alerts cover most production failures: latency, errors, cost, and retrieval quality

### ii. Learning Resources

- [LangSmith Documentation](https://docs.smith.langchain.com/): Setup guides for tracing LangGraph and LangChain agents.
- [LangFuse GitHub](https://github.com/langfuse/langfuse): Open-source LLM observability. Includes self-hosting guide.
- [OpenTelemetry Getting Started](https://opentelemetry.io/docs/getting-started/): Vendor-neutral instrumentation for any language and any backend.

### iii. Chapter 4 Quiz

***

## e. Chapter 5: Responsible AI — Governance, Compliance, and Accountability

### i. Chapter 5 Lesson

"The AI did it" is never a complete answer. When an agent makes a consequential error — denying a loan, misclassifying a medical image, screening out a qualified job applicant — accountability lands on people and organizations. This chapter covers the frameworks that structure that accountability.

#### EU AI Act: Four-Tier Risk Classification

The EU AI Act (2024) is the world's first comprehensive AI regulation. It applies to any AI system deployed in or affecting individuals in the EU, regardless of where the developer is based. It classifies AI systems into four tiers:

| Tier | Description | Agent example |
|---|---|---|
| **Unacceptable** | Prohibited outright | Social scoring agent that rates citizens based on behavior |
| **High risk** | Strict compliance: conformity assessments, documentation, human oversight, public registration | Agent that screens job applicants or assesses creditworthiness |
| **Limited risk** | Transparency obligations | Customer service chatbot (must disclose it's AI) |
| **Minimal risk** | No specific obligations | Internal code review agent, content summarizer |

Article 14 explicitly requires human oversight mechanisms for high-risk systems. This isn't a suggestion — it's a legal obligation with enforcement teeth.

#### Classifying YOUR Agent

The classification depends on deployment context, not technical architecture. A LangGraph agent with RAG could be minimal risk or high risk depending on what decisions it makes. Ask four questions:

1. What decisions or recommendations does the agent produce?
2. Do those decisions affect individuals in protected domains (employment, credit, education, health, law enforcement)?
3. What degree of human oversight exists between the agent's output and the impact on individuals?
4. What's the potential harm if the agent produces a materially wrong output?

If the answers to #2 and #4 are "yes" and "significant," you're likely in high-risk territory with mandatory compliance obligations.

#### NIST AI Risk Management Framework

The NIST AI RMF (2023) provides a structured methodology for managing AI risks, organized as four functions in a continuous cycle:

**Govern:** Establish organizational policies, roles, and accountability structures. Who owns AI risk decisions? What principles guide them? Where is human authority required?

**Map:** Identify the system's intended uses, deployment context, affected populations, and specific risks. You can't manage risks you haven't identified.

**Measure:** Develop metrics, testing protocols, and evaluation methods that produce evidence about the system's actual risk profile. This connects directly to Chapter 3's evaluation framework.

**Manage:** Implement mitigations, transfer mechanisms, and acceptance decisions based on evidence from Measure. Review effectiveness on an ongoing basis.

#### Governance Artifacts

Four documentation artifacts translate risk assessment into auditable, accountable records:

- **Model cards** (Mitchell et al., 2019): Document the model's intended uses, limitations, evaluation results, demographic performance disparities, and out-of-scope uses.
- **System cards**: Extend model cards to the full system — deployment context, human oversight mechanism, incident response procedure, data provenance chain.
- **Risk registers**: Catalog identified risks, their likelihood, impact, and mitigations. A living document updated as the system evolves.
- **Incident response plans**: What happens when things go wrong. Who gets notified, what gets shut down, how you communicate with affected users.

These aren't bureaucratic exercises. They're the artifacts that demonstrate accountability when regulators, auditors, or affected individuals ask "who was responsible and what did you do about it?"

#### Human-in-the-Loop: From Legal Requirement to Implementation

Article 14 of the EU AI Act requires human oversight mechanisms for high-risk systems. NIST RMF's Govern function includes defining where human authority is required. These aren't abstract principles — they translate into concrete technical requirements.

Human-in-the-loop (HITL) means the agent pauses mid-execution at a decision point, a human approves or rejects, and the agent resumes from there instead of restarting from scratch. In healthcare, finance, legal, and HR, an agent usually can't take an irreversible action — sending an email, approving a claim, filing a document — without human sign-off.

Consider a concrete example: an insurance claims agent drafts a denial letter. Before it sends, the claims adjuster reviews and approves it in a dashboard. With LangGraph, this is handled with `interrupt()` at the send node — execution pauses, state is checkpointed, and `Command(resume=...)` picks up exactly where it left off after approval. With Strands, you'd wire a custom tool that blocks until an external webhook fires. Both work, but one is six lines of code and the other is a custom integration.

Frameworks split into two camps on HITL support. LangGraph, the OpenAI Agents SDK, Pydantic AI, and CrewAI's Flows treat it as a first-class primitive — call one function, and the framework handles pausing, persisting state, and resuming. Claude Agent SDK, Strands, and Google ADK give you the pieces (hooks, callbacks, custom tools), but leave the approval gate for you to build.

For a regulated use case, ask about HITL support before choosing a framework. Retrofitting an approval gate onto a framework that wasn't built for one is harder than picking the right framework first.

#### Key Takeaways

- The EU AI Act classifies AI systems into four risk tiers with escalating compliance obligations — classification depends on deployment context, not architecture
- NIST AI RMF structures risk management as a continuous Govern → Map → Measure → Manage cycle
- Governance documentation (model cards, system cards, risk registers, incident plans) creates auditable accountability
- Human oversight is a legal requirement for high-risk systems — HITL is how you implement it technically
- Some frameworks offer first-class HITL primitives; others require you to build the approval gate yourself
- Accountability always lands on people and organizations, never on the AI itself

### ii. Learning Resources

- [EU AI Act Full Text (Regulation 2024/1689)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689): Articles 5–7 define risk tiers; Annex III lists high-risk use cases.
- [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf): The full framework document. Read the Core Framework sections on Govern, Map, Measure, and Manage.
- [Mitchell et al. (2019) — Model Cards for Model Reporting](https://dl.acm.org/doi/10.1145/3287560.3287596): The standard for AI model documentation and transparency.
- [AI Governance and the EU AI Act — What Developers Need to Know](https://www.youtube.com/watch?v=GELAXU9XReI) (~15 minutes): Practitioner-oriented overview of the EU AI Act's four-tier risk classification and practical compliance obligations for developers building AI agent systems.

### iii. Chapter 5 Quiz

***

Created: 05/15/2026. (C. Lizárraga) <br>
Updated: 08/19/2026. (M. Yung)

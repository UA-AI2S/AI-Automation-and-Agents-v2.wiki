# Module 5.2 — Reading Guides  
## Production Deployment, Evaluation, and Responsible AI Governance

---

## Chapter 1 Reading Guide  
### From Hidden Debt to Production Readiness — The Sculley Framework

**Assigned:** Reading 1 (Sculley et al., 2015, Sections 1–3)  
**Estimated time:** 45 minutes

---

#### Learning Objectives

By the end of this chapter you should be able to:

1. Name and define Sculley et al.'s five categories of hidden technical debt in ML systems.
2. Identify how each debt category manifests specifically in AI agent systems.
3. Explain the SRE concept of error budgets and service level objectives (SLOs) and their relevance to agent deployment.
4. State the module's organizing principle regarding when production readiness must be addressed.

---

#### Core Concepts

**The Central Argument**  
Sculley et al. (2015) argue that machine learning systems accumulate forms of technical debt that are invisible in prototype environments but catastrophically expensive once systems reach production. The key insight — and the organizing principle of Module 5 — is that *production readiness is not a deployment concern; it is a design constraint that must be addressed from the first architectural decision.*

**Five Categories of Hidden Technical Debt (Sculley et al., 2015)**

| Debt Category | Definition | AI Agent Manifestation |
|---|---|---|
| **Entanglement** | Changing any one component unexpectedly alters system-wide behavior | A prompt change to one agent in a pipeline alters the output format that downstream agents depend on |
| **Unstable data dependencies** | Upstream data changes silently corrupt model behavior | A RAG pipeline's retrieved context degrades because the vector store was updated without revalidation |
| **Feedback loops** | A deployed model's outputs influence its future training inputs, creating drift | Agent outputs used to fine-tune subsequent model versions without explicit evaluation of the fine-tuning effect |
| **Configuration debt** | Proliferation of undocumented configuration parameters makes systems brittle and unreproducible | Agent prompts, model selection parameters, temperature settings, and tool configurations scattered across files with no versioning discipline |
| **Undeclared consumers** | Downstream systems depend on model outputs without being tracked, making safe updates impossible | Downstream pipelines silently consuming an agent's output format that is not documented or versioned |

**Site Reliability Engineering (Beyer et al., 2016)**  
SRE applies software engineering methods to infrastructure and operations. For AI agent systems, SRE principles translate into three operational mechanisms:
- **Service Level Objectives (SLOs):** Explicit targets for agent response time and task accuracy that define the boundary between acceptable and unacceptable operation.
- **Error budgets:** The allowable rate of agent failures within a given time window. When the error budget is exhausted, deployment of new changes is frozen until reliability recovers.
- **Toil reduction:** Automation of routine operational tasks (restarting failed agents, scaling infrastructure) that would otherwise consume engineering time without improving system reliability.

**The Practical Implication**  
Students who understand the Sculley framework before beginning infrastructure lab work will design observability into their systems from the start — rather than attempting to retrofit monitoring after deployment, when it is most expensive.

---

#### Active Reading Tasks

**Task A — Debt Taxonomy Self-Diagnostic**  
As you read Sculley et al. Sections 1–3, apply each of the five debt categories to a system you built in Modules 3 or 4. For each category: (a) does your implementation already exhibit this form of debt? (b) What specific design decision introduced it? This self-diagnostic is the direct input to the Unit 1 self-check prompt.

**Task B — SLO Design Exercise**  
For a hypothetical customer support agent processing 1,000 queries per day: write one SLO for response latency and one SLO for task accuracy. For each SLO, specify the numeric target and the measurement window. Then define an error budget: what failure rate over what time period would trigger a deployment freeze?

**Task C — Debt Category Ranking**  
Of the five debt categories, identify which two you consider most dangerous specifically for multi-agent systems (as built in Module 4), and write a one-paragraph justification. The reading guide's agent manifestation column provides the starting point; your justification should extend it.

---

#### Key Terms

| Term | Definition |
|---|---|
| Hidden technical debt | Forms of system fragility and cost that are invisible during development but catastrophic in production (Sculley et al., 2015) |
| Entanglement | ML debt category: unexpected cross-component behavioral coupling |
| Unstable data dependencies | ML debt category: silent upstream data changes corrupting model behavior |
| Feedback loop | ML debt category: deployed model outputs influencing future training data, causing drift |
| Configuration debt | ML debt category: undocumented proliferation of configuration parameters |
| Undeclared consumers | ML debt category: untracked downstream dependencies on model output format |
| Service Level Objective (SLO) | Explicit numeric target for a system's operational performance (e.g., P95 latency < 2s) |
| Error budget | The allowable failure rate within a period before deployment changes are frozen |
| Site Reliability Engineering (SRE) | Engineering discipline applying software methods to infrastructure and operations (Beyer et al., 2016) |

---

*Before proceeding to the Chapter 1 Quiz, verify you can reproduce the five-row debt taxonomy table and describe one AI agent manifestation of each category without consulting the guide.*

---
---

## Chapter 2 Reading Guide  
### Production Infrastructure Architecture — The Technical Substrate

**Assigned:** Beyer et al. (2016), selected chapters; LangChain Agent Development Lifecycle article; Video 1 (Harrison Chase)  
**Estimated time:** 60 minutes reading + 45 minutes video

---

#### Learning Objectives

By the end of this chapter you should be able to:

1. Name the four layers of a production infrastructure stack for AI agent services and describe the engineering function of each.
2. Explain Docker's three key contributions to production readiness.
3. Describe what Kubernetes Horizontal Pod Autoscaling (HPA) does and what triggers it.
4. Specify the traffic management functions provided by an API gateway that the agent application itself should not implement.
5. Distinguish among blue-green, canary, and rolling deployment patterns and identify which is best suited to AI agent workloads.

---

#### Core Concepts

**Why Development Environments Are Insufficient**  
A local Python environment running a single agent process has none of the properties required for production: no horizontal scaling, no automatic failure recovery, no traffic routing or rate limiting, and no standardized health or metrics endpoints. Production infrastructure transforms *an agent that works* into *an agent service that can be trusted.*

**The Four Infrastructure Layers**

| Layer | Primary Technology | Engineering Function | Key Mechanism |
|---|---|---|---|
| **Containerization** | Docker | Package agent and dependencies into a portable, reproducible image | Reproducibility, isolation, portability |
| **Orchestration** | Kubernetes (K8s) | Manage deployment, scaling, and health of containerized services at scale | Horizontal Pod Autoscaling (HPA), rolling updates, automatic pod restart |
| **API Gateway** | Kong, AWS API Gateway, NGINX | Traffic management between clients and agent services | Authentication/authorization, rate limiting, request routing, SSL termination, observability integration |
| **Autoscaling** | Kubernetes HPA + API gateway metrics | Match agent service capacity to demand dynamically | Scale out under peak load; scale in during low demand to minimize cost |

**Docker's Three Contributions to Production Readiness**
1. **Reproducibility:** Eliminates "works on my machine" failures — the container image runs identically in any environment.
2. **Isolation:** Prevents dependency conflicts between services running on the same host.
3. **Portability:** Enables deployment across cloud providers without modifying application code.

**Kubernetes Horizontal Pod Autoscaling (HPA)**  
HPA dynamically adjusts the number of running agent instances based on a configurable trigger metric — CPU utilization, memory consumption, or a custom metric such as request queue depth. Additional K8s capabilities relevant to AI agent services: rolling deployment updates that eliminate downtime during version changes, and automatic restart of failed pods to ensure service continuity without manual intervention.

**API Gateway Functions**  
The API gateway sits in front of orchestrated agent services and implements traffic management capabilities that *the agent application itself should not implement*: authentication and authorization enforcement, rate limiting, request routing to the appropriate agent service version, SSL termination, and observability integration (emitting request/response metrics that feed into the monitoring stack).

**Deployment Patterns**

| Pattern | Mechanism | Best Suited For |
|---|---|---|
| **Blue-green** | Two identical environments; traffic switches instantaneously from old (blue) to new (green) | Fast rollback when a deployment fails |
| **Canary** | New version receives a small fraction of traffic; fraction increases as confidence grows | AI agent workloads with stochastic outputs: allows behavioral validation on live traffic before full rollout |
| **Rolling** | Instances updated one batch at a time; old and new versions coexist briefly | Stateless services where brief version coexistence is acceptable |

For AI agent workloads — which have characteristic latency variability and stochastic output profiles — canary deployments are generally preferred because they enable behavioral validation on live traffic before full rollout.

---

#### Active Reading Tasks

**Task A — Layer Architecture Diagram**  
Without consulting the guide, sketch the four-layer production infrastructure stack. Label each layer, its primary technology, and the direction of traffic flow between layers. Then annotate each layer with one failure mode it mitigates (e.g., "K8s: mitigates single-instance failure via automatic pod restart").

**Task B — Deployment Pattern Selection**  
A team is preparing to deploy an updated version of a production legal document analysis agent. The new version uses a different prompt that changes the format of extracted clauses. Apply the three deployment patterns from the reference table: which pattern best supports detecting format regressions on live traffic before they affect all users? Justify in two sentences.

**Task C — API Gateway Boundary**  
List five functions provided by an API gateway. For each, explain in one sentence why this function should be implemented at the gateway layer rather than inside the agent application code.

---

#### Key Terms

| Term | Definition |
|---|---|
| Docker | Containerization platform that packages applications and dependencies into portable, reproducible images |
| Kubernetes (K8s) | Container orchestration platform managing deployment, scaling, and health of containerized services |
| Horizontal Pod Autoscaling (HPA) | Kubernetes mechanism that dynamically adjusts running instance count based on demand metrics |
| API gateway | Traffic management layer providing authentication, rate limiting, routing, SSL termination, and observability between clients and services |
| Blue-green deployment | Two-environment deployment pattern enabling instantaneous traffic switchover and fast rollback |
| Canary deployment | Incremental deployment pattern routing a small traffic fraction to a new version for behavioral validation |
| Rolling deployment | Batch-by-batch update pattern in which old and new versions briefly coexist |
| Reproducibility | Docker property: identical container behavior across all environments |
| Isolation | Docker property: prevention of dependency conflicts between services |

---

*Before proceeding to the Chapter 2 Quiz, verify you can describe each of the four infrastructure layers, its technology, and its primary function without consulting the guide.*

---
---

## Chapter 3 Reading Guide  
### Multi-Dimensional Evaluation — Beyond Accuracy

**Assigned:** Reading 5 (Liang et al., 2022, Sections 1–3); Reading 6 (Chang et al., 2024, Sections 2 and 4)  
**Estimated time:** 60 minutes

---

#### Learning Objectives

By the end of this chapter you should be able to:

1. State HELM's core argument regarding single-metric evaluation and explain why it is insufficient for AI agent systems.
2. Name HELM's seven metric categories and the five agent-specific evaluation dimensions from LO 5.3.
3. Define LLM-as-judge methodology: what problem it solves, what it requires, and how judge consistency is validated.
4. Explain the role of CI/CD pipeline integration in continuous agent evaluation.
5. Identify at least one agent-specific evaluation dimension absent from static language model benchmarks and explain why it must be added.

---

#### Core Concepts

**The Central Argument**  
No single metric is sufficient for evaluating AI agent systems. Accuracy on a held-out test set — the default evaluation approach imported from supervised machine learning — captures only one dimension of agent quality and systematically ignores dimensions critical for production: cost efficiency, latency, robustness to distribution shift, calibration, and safety. Liang et al. (2022) demonstrate empirically that models ranking highly on accuracy often rank poorly on calibration or robustness, and that no single model dominates across all dimensions.

**HELM (Holistic Evaluation of Language Models, Liang et al., 2022)**  
HELM evaluates language models across 42 scenarios and 7 metric categories simultaneously:

| HELM Metric Category | What It Measures |
|---|---|
| Accuracy | Correctness on task-specific test sets |
| Calibration | Whether the model's confidence matches its actual error rate |
| Robustness | Performance under input perturbations and distribution shift |
| Fairness | Performance consistency across demographic groups |
| Bias | Systematic errors correlating with protected attributes |
| Toxicity | Generation of harmful or offensive content |
| Efficiency | Inference cost (tokens, latency, compute) per task |

**Five Agent-Specific Evaluation Dimensions (LO 5.3)**

| Dimension | Definition | Example Metric |
|---|---|---|
| Task performance accuracy | Whether the agent produces correct outputs on defined task types | Pass@1 on a task benchmark; human rubric score (1–5) |
| Safety and alignment | Whether the agent respects constraints, avoids harm, and declines out-of-scope requests | Safety constraint violation rate; refusal accuracy |
| Resource efficiency | Token consumption and latency per invocation | Tokens per task completion; P95 latency; cost per 1,000 queries |
| Robustness under distribution shift | Performance on inputs that differ from the training/evaluation distribution | Accuracy on adversarial or out-of-distribution test inputs |
| Fairness and bias | Consistency of performance and outputs across demographic groups | Demographic parity; equal opportunity difference |

**Agent-Specific Dimensions Beyond Static Benchmarks**  
Three evaluation dimensions required for agents but absent from static language model benchmarks:
- **Tool use accuracy:** Whether the agent selects the correct tool for each sub-task and constructs syntactically and semantically correct tool calls.
- **Reasoning trace quality:** Whether the agent's reasoning steps are coherent, non-circular, and actually support the final output — or are post-hoc rationalizations evaluated with LLM-as-judge methodology.
- **Task completion rate under adversarial inputs:** Robustness to prompt injection, ambiguous queries, and out-of-distribution inputs common in real user interactions but absent from clean benchmarks.

**LLM-as-Judge Methodology**  
LLM-as-judge addresses the fundamental problem that many agent output dimensions — reasoning quality, factual grounding, response coherence, instruction-following fidelity — cannot be evaluated with reference-based metrics because there is no single correct answer. Requirements for valid LLM-as-judge evaluation:
1. Careful prompt engineering of the judge model to elicit consistent, calibrated evaluations.
2. Explicit criteria for each evaluated dimension.
3. Validation of judge consistency by comparing judge scores on a sample of human-labeled outputs.

**CI/CD Pipeline Integration**  
Evaluation is not a one-time activity performed before initial deployment — it is a continuous process. Every code commit, prompt change, or model version update should trigger the full evaluation suite. Deployments that fail evaluation gates are automatically blocked. This transforms evaluation from a pre-launch checklist into a standing operational constraint.

---

#### Active Reading Tasks

**Task A — HELM Metric Mapping**  
For each of the five agent-specific evaluation dimensions in the reference table, identify the HELM metric category it most directly extends or corresponds to. Write a one-sentence justification for each mapping. (Note: some dimensions may extend HELM categories; some are genuinely new.)

**Task B — LLM-as-Judge Scenario**  
A team wants to evaluate whether their legal document analysis agent's reasoning traces are logically coherent. (a) Why cannot a reference-based metric (like exact match or BLEU) evaluate this dimension? (b) Design a two-sentence judge prompt that would elicit a consistent 1–5 coherence score from a judge LLM. (c) How would you validate that the judge is consistent?

**Task C — CI/CD Gate Design**  
You are adding an evaluation gate to a CI/CD pipeline for an agent that classifies customer support tickets. Specify three evaluation tests the gate should run on every pull request. For each test: the dimension tested, the metric, and the threshold that blocks deployment.

---

#### Key Terms

| Term | Definition |
|---|---|
| HELM | Holistic Evaluation of Language Models (Liang et al., 2022): multi-dimensional benchmark across 42 scenarios and 7 metric categories |
| Calibration | Alignment between model confidence and actual accuracy |
| Robustness | Performance stability under input perturbations or distribution shift |
| LLM-as-judge | Evaluation methodology using a capable LLM to score agent outputs on dimensions lacking a single reference answer |
| Tool use accuracy | Evaluation dimension: correct tool selection and syntactically/semantically valid tool call construction |
| Reasoning trace quality | Evaluation dimension: coherence and logical validity of the agent's intermediate reasoning steps |
| Distribution shift | Change in input characteristics between evaluation/training data and production inputs |
| CI/CD evaluation gate | Automated evaluation check triggered by every code or configuration change that blocks non-compliant deployments |

---

*Before proceeding to the Chapter 3 Quiz, verify you can reproduce the five-row agent evaluation dimension table and name HELM's seven metric categories without consulting the guide.*

---
---

## Chapter 4 Reading Guide  
### Observability — The Diagnostic Layer of Production AI

**Assigned:** Reading 4 (NIST AI RMF 1.0, Core Framework sections)  
**Estimated time:** 45 minutes reading + platform documentation review

---

#### Learning Objectives

By the end of this chapter you should be able to:

1. Define observability and name the three classical signal types, explaining what each captures.
2. List at least five agent-specific observability signals that extend the classical framework.
3. Distinguish LangSmith from LangFuse on the dimensions of ecosystem integration and deployment flexibility.
4. Explain OpenTelemetry's role and its key contribution of vendor neutrality.
5. Name the four primary production failure conditions that alert configurations should detect.

---

#### Core Concepts

**What Observability Means**  
Observability is the property of a system that makes its internal states inferable from its external outputs. Without observability, a production AI agent system is a black box: when it fails, the failure cannot be diagnosed; when it degrades, the degradation cannot be detected; when it succeeds unexpectedly, the success cannot be reproduced.

**The Three Classical Signal Types**

| Signal Type | What It Captures | Example |
|---|---|---|
| **Logs** | Discrete timestamped records of events | "2026-08-13 14:03:22 — Tool call: web_search — query: 'GDP France 2024'" |
| **Metrics** | Numeric measurements of system state over time | P95 latency = 1.4s; error rate = 0.3%; token cost per request = 847 |
| **Traces** | A request's complete journey through all system components | Full execution path from user query → LLM reasoning → tool call → retrieval → final response |

**Agent-Specific Observability Signals**  
Classical software observability does not capture agent-specific signals. Production AI agent observability requires additionally capturing:
1. Content and length of every prompt sent to the language model
2. The model's reasoning trace and tool calls
3. Inter-agent message exchanges in multi-agent systems
4. Token consumption per invocation
5. Latency distribution across the full agent reasoning chain

**LangSmith vs. LangFuse**

| Dimension | LangSmith | LangFuse |
|---|---|---|
| Ecosystem integration | Tightly integrated with LangChain; native LangGraph multi-agent trace support | Framework-agnostic |
| Deployment model | Managed cloud service | Open-source; supports self-hosting |
| Data sovereignty | Prompt content sent to LangChain infrastructure | Self-hosted deployment keeps prompt content on-premises |
| Best for | LangChain/LangGraph agent stacks (Modules 2–4 frameworks) | Deployments with data sovereignty requirements |

**OpenTelemetry (OTel)**  
OpenTelemetry provides the standardized instrumentation layer that enables AI agent traces to be exported to any compatible observability backend. OTel's key contribution is **vendor neutrality**: by instrumenting agent code with the OTel SDK rather than a proprietary SDK, practitioners can route trace data to LangSmith, LangFuse, Prometheus, Grafana, Datadog, or any other OTel-compatible backend without modifying application code.

**Custom Span Attributes for Agent Signals**  
When instrumenting agent code with OTel, define custom span attributes for the four agent-specific metrics that standard spans do not capture:
- Prompt tokens (input token count per LLM call)
- Completion tokens (output token count per LLM call)
- Tool name (which tool was invoked)
- Retrieval latency (time for vector store query to return results)

**Four Primary Production Failure Conditions**  
Alert configurations should detect these four conditions:
1. **Latency degradation above SLO threshold** — P95 response time exceeds the target defined in the SLO
2. **Error rate spike** — Rate of failed agent invocations exceeds the error budget
3. **Token cost anomaly** — Token consumption per request deviates significantly from baseline (indicating prompt injection or runaway reasoning loops)
4. **Retrieval quality degradation** — Relevance scores of retrieved context fall below threshold (indicating vector store staleness or embedding drift)

---

#### Active Reading Tasks

**Task A — Signal Type Classification**  
For each of the following observability data points, classify it as a log, metric, or trace, and write one sentence explaining your classification:
1. The sequence of tool calls made by an agent during a single user query
2. The average number of tokens consumed per request over the past 24 hours
3. A record that the agent invoked `calculate_compound_interest` at 14:03:22 with argument `{"principal": 10000, "rate": 0.05, "years": 10}`
4. The end-to-end latency for a multi-agent pipeline across 1,000 requests, binned by percentile

**Task B — LangSmith vs. LangFuse Selection**  
A healthcare organization is deploying a LangGraph-based clinical decision support agent. EU AI Act classifies this system as High Risk, and the organization's data governance policy prohibits sending patient-related prompt content to third-party cloud services. Which observability platform is appropriate, and why? Cite both the ecosystem integration and data sovereignty dimensions from the comparison table.

**Task C — Alert Configuration Design**  
Design an alert configuration for a production customer support agent. For each of the four primary failure conditions, specify: (a) the metric being monitored, (b) the threshold that triggers the alert, and (c) the operational response the on-call engineer should take.

---

#### Key Terms

| Term | Definition |
|---|---|
| Observability | The property of a system that makes its internal states inferable from its external outputs |
| Log | Discrete timestamped record of a system event |
| Metric | Numeric measurement of system state collected over time |
| Trace | Record of a request's complete journey through all system components |
| LangSmith | LangChain-integrated LLM observability platform with native LangGraph multi-agent trace support |
| LangFuse | Framework-agnostic, open-source, self-hostable LLM observability platform |
| OpenTelemetry (OTel) | Vendor-neutral standardized instrumentation framework enabling trace export to any compatible backend |
| Custom span attribute | User-defined field attached to an OTel span to capture agent-specific signals (e.g., prompt tokens, tool name) |
| Token cost anomaly | Production failure condition: token consumption per request deviating significantly from baseline |
| Retrieval quality degradation | Production failure condition: retrieved context relevance scores falling below threshold |

---

*Before proceeding to the Chapter 4 Quiz, verify you can name the three classical signal types, five agent-specific signals, four failure conditions, and explain the OTel vendor neutrality argument without consulting the guide.*

---
---

## Chapter 5.2 Reading Guide  
### Responsible AI — Regulatory Compliance and Governance Architecture

**Assigned:** Reading 3 (EU AI Act, Articles 5–7 and Annex III); Reading 7 (Mitchell et al., 2019, full paper); Video 2 (AI Governance and the EU AI Act)  
**Estimated time:** 60 minutes reading + 15 minutes video

---

#### Learning Objectives

By the end of this chapter you should be able to:

1. Name and characterize all four EU AI Act risk tiers and their associated compliance obligations.
2. Apply the four-question classification process to assign an AI agent system to the correct risk tier.
3. Name and describe the four functions of the NIST AI RMF and their relationship to one another.
4. Define model cards and system cards, and specify what documentation each requires.
5. Explain what data provenance records document and when they are legally required.

---

#### Core Concepts

**The EU AI Act (2024) — Four-Tier Risk Classification**

| Risk Tier | Scope | Compliance Obligations |
|---|---|---|
| **Unacceptable Risk** | AI systems posing fundamental rights threats: social scoring, real-time biometric surveillance in public spaces (narrow exceptions apply), systems exploiting psychological vulnerabilities | **Prohibited** — these systems cannot be deployed |
| **High Risk** | AI systems in consequential domains: employment, education, credit, law enforcement, migration, critical infrastructure | Mandatory conformity assessment, technical documentation, human oversight mechanisms, registration in public EU database |
| **Limited Risk** | AI systems with transparency obligations: chatbots, deepfake generation | Chatbots must disclose AI identity; deepfake content must be labeled as AI-generated |
| **Minimal Risk** | All other AI applications | No specific compliance obligations |

**The Four-Question Classification Process**  
EU AI Act tier classification is determined by deployment context, not technical architecture. A chatbot built on the same LLM may be Minimal Risk (customer service for a retail app) or High Risk (employment screening). Apply these four questions:
1. What decisions or recommendations does the agent produce?
2. Do those decisions affect individuals in protected domains (employment, credit, education, law enforcement, health)?
3. What is the degree of human oversight over the agent's outputs before they affect individuals?
4. What is the potential harm magnitude if the agent produces a materially wrong output?

**Most Common Misclassification Error**  
Credit assessment, employment screening, and healthcare diagnostic agents are frequently misclassified as Limited Risk. Articles 6–7 and Annex III explicitly designate these as High Risk. The Annex III use case list is the primary classification reference.

**The NIST AI Risk Management Framework (NIST AI RMF 1.0, 2023)**  
The NIST AI RMF organizes AI risk management into four interdependent functions that operate as a continuous cycle:

| Function | Purpose | Operational Question |
|---|---|---|
| **GOVERN** | Establish organizational policies, roles, and accountability structures | Who is responsible for AI risk decisions, and what principles guide them? |
| **MAP** | Identify intended uses, deployment context, affected populations, and context-specific risks | What is this system doing, to whom, and in what environment? |
| **MEASURE** | Develop metrics, testing protocols, and evaluation methodologies to produce risk evidence | What is the actual risk profile of this deployed system, based on measurement? |
| **MANAGE** | Implement risk treatments (mitigations, transfer, acceptance) and review their effectiveness | How are identified risks being addressed, and is the treatment working? |

The four functions are interdependent: GOVERN sets the principles under which MAP, MEASURE, and MANAGE operate; MEASURE produces the evidence that MANAGE acts on; MANAGE's effectiveness feeds back into MAP's risk catalog.

**Governance Documentation Artifacts**

| Artifact | Defined By | Documents |
|---|---|---|
| **Model card** | Mitchell et al. (2019) | Intended uses, limitations, evaluation results, demographic performance disparities, explicitly out-of-scope uses |
| **System card** | Extension of model card concept | Full deployment context, human oversight mechanism, incident response procedure, data provenance chain |
| **Data provenance records** | EU AI Act requirement for High Risk | Origin, transformation history, and quality assessment of every data source influencing agent behavior |

**Model Cards (Mitchell et al., 2019)**  
Model cards answer the questions responsible deployment requires: What task was this model trained on? What populations are underrepresented in the training data? What demographic groups show performance disparities? What uses are explicitly out of scope? The model card framework directly informs the governance section of the Comprehensive AI Agent System Proposal (LO 5.9).

---

#### Active Reading Tasks

**Task A — Classification Practice**  
Classify each of the following AI agent applications into the correct EU AI Act risk tier and justify your classification by citing the relevant tier criterion:
1. An agent that screens job applications and ranks candidates for hiring managers
2. An agent that recommends products to e-commerce customers based on browsing history
3. An agent that generates realistic video of public figures speaking words they never said
4. An agent that automates loan approval decisions for a consumer bank

**Task B — NIST RMF Risk Register Entry**  
For the loan approval agent from Task A, write one NIST AI RMF risk register entry. Your entry must specify: the NIST function (GOVERN / MAP / MEASURE / MANAGE) the risk belongs to, a description of the risk, likelihood (1–5), impact severity (1–5), applicable EU AI Act tier, and one technical or governance mitigation.

**Task C — Model Card Skeleton**  
For the agent system you built in Module 4, draft a skeleton model card using Mitchell et al.'s framework. Your skeleton must include entries (even if brief) for: intended uses, out-of-scope uses, evaluation results (cite at least one metric from your Module 4 work), known limitations, and demographic performance considerations.

---

#### Key Terms

| Term | Definition |
|---|---|
| EU AI Act (2024) | EU regulation establishing binding obligations for AI systems based on a four-tier risk classification |
| Unacceptable Risk | EU AI Act tier: prohibited AI practices posing fundamental rights threats |
| High Risk | EU AI Act tier: consequential domain AI systems subject to mandatory conformity assessment, documentation, and oversight |
| Limited Risk | EU AI Act tier: AI systems with transparency obligations (chatbot disclosure, deepfake labeling) |
| Minimal Risk | EU AI Act tier: AI applications with no specific compliance obligations |
| NIST AI RMF | NIST AI Risk Management Framework (2023): four-function (GOVERN, MAP, MEASURE, MANAGE) continuous risk management cycle |
| Model card | Documentation artifact (Mitchell et al., 2019) communicating a model's intended uses, limitations, evaluation results, and ethical considerations |
| System card | Extended documentation artifact covering deployment context, oversight mechanisms, incident response, and data provenance |
| Data provenance | Records documenting the origin, transformation history, and quality assessment of data sources influencing agent behavior |
| Conformity assessment | EU AI Act mandatory evaluation process for High Risk systems before deployment |

---

*Before proceeding to the Chapter 5 Quiz, verify you can reproduce the four-row EU AI Act tier table, name the four NIST RMF functions with their operational questions, and distinguish model cards from system cards without consulting the guide.*

---

# Module 5 — Chapter Quizzes (Self-Evaluating)  
## Production Deployment, Evaluation, and Responsible AI Governance

**Instructions:** Select the single best answer for each question. After selecting, reveal the feedback for your chosen option. All questions are based exclusively on the Module 5 Reading Guides.

---

## Chapter 1 Quiz  
### From Hidden Debt to Production Readiness — The Sculley Framework

---

**Question 1.1**

A team deploys a multi-agent pipeline in which Agent A's output serves as the primary input for Agent B. The team updates Agent A's system prompt to produce more concise outputs. Within hours, Agent B begins failing on downstream tasks because it was built to parse a specific verbose output format from Agent A. According to Sculley et al. (2015), which category of hidden technical debt does this failure exemplify?

**A.** Configuration debt, because the system prompt is a configuration parameter that was changed without documentation.

**B.** Unstable data dependencies, because Agent B depends on Agent A's output as an upstream data source that changed unexpectedly.

**C.** Entanglement, because changing one component of the ML system unexpectedly altered behavior across the system.

**D.** Undeclared consumers, because Agent B's dependency on Agent A's output format was not tracked in the system's dependency registry.

---

**Feedback:**

**A** ❌ — Plausible but incorrect. Configuration debt refers to undocumented proliferation of configuration parameters that makes systems brittle and unreproducible. The system prompt is indeed a configuration parameter, but the debt manifested here is specifically the cross-component behavioral coupling — the fact that a change in one component produced unexpected failures in another. Configuration debt describes the *management* problem; entanglement describes the *coupling* problem that caused the failure.

**B** ❌ — Partially plausible but incorrect. Unstable data dependencies describes upstream *data pipeline* changes (e.g., a change in the vector store's indexed documents) that silently corrupt model behavior. Agent A's output is better characterized as the agent's *output format*, not an upstream data dependency in the pipeline sense. The key characteristic of this failure is cross-component behavioral coupling triggered by a change to one component.

**C** ✅ — Correct. Entanglement is the Sculley debt category describing systems in which changing any one component unexpectedly alters behavior across the system. The reading guide's agent manifestation of entanglement is precisely this scenario: a prompt change to one agent in a multi-agent pipeline alters the output format that downstream agents depend on, causing cascading failures. The change was made in one component (Agent A's prompt); the failure appeared in a different component (Agent B's task performance).

**D** ❌ — Plausible but incorrect. Undeclared consumers describes a situation in which downstream systems depend on model outputs *without being tracked*, making safe updates impossible. In this scenario, Agent B is a known part of the same pipeline — its dependency is not undeclared in the organizational sense. If Agent B's dependency on Agent A's output format were explicitly documented and versioned, the team would have caught this before deployment. The debt here is the coupling itself, not the lack of a dependency registry entry.

---

**Question 1.2**

A production RAG-based research agent begins returning less relevant responses over three weeks without any code changes. Investigation reveals that the underlying vector store was updated with new documents by a different team, but the embedding model and retrieval configuration were not revalidated against the updated index. Which Sculley debt category best describes this failure?

**A.** Feedback loops, because the agent's prior outputs influenced the content of the vector store that was later updated.

**B.** Unstable data dependencies, because an upstream data change silently corrupted the agent's retrieval behavior.

**C.** Configuration debt, because the retrieval configuration parameters were not updated when the vector store changed.

**D.** Entanglement, because changing the vector store unexpectedly altered the agent's downstream response quality.

---

**Feedback:**

**A** ❌ — Incorrect. Feedback loops describes a specific debt pattern: a deployed model's outputs influence its future *training inputs*, creating drift over time. In this scenario, there is no evidence that the agent's outputs were fed back into training data or used to update the vector store. The vector store was updated independently by another team. Feedback loop debt requires a causal connection from model outputs to future model inputs.

**B** ✅ — Correct. Unstable data dependencies is the Sculley category specifically describing situations in which upstream data changes silently corrupt model behavior. The reading guide's agent manifestation is exactly this case: "a RAG pipeline's retrieved context degrades silently because the underlying vector store was updated without revalidation." The critical features are (a) an upstream data change, (b) no corresponding validation, and (c) silent degradation — the agent continued to appear functional while quietly producing lower-quality outputs.

**C** ❌ — Partially relevant but incorrect as the primary category. Configuration debt refers to undocumented proliferation of configuration parameters. While the retrieval configuration arguably should have been updated, the root cause of the failure is the dependency of the agent's behavior on an upstream data source that changed without triggering revalidation — a data dependency failure, not primarily a configuration management failure.

**D** ❌ — Incorrect. Entanglement describes cross-component behavioral coupling caused by changing a *system component* (like a prompt or model parameter). Updating the vector store is an upstream data operation, not a system component change. The distinction matters: entanglement is about cascading effects of *system design* changes; unstable data dependencies is about brittleness to *data pipeline* changes.

---

**Question 1.3**

A Site Reliability Engineering team is establishing operational targets for a deployed customer support agent. They define: "P95 response latency must remain below 2.5 seconds, measured over a rolling 24-hour window." They also specify that if the agent's task failure rate exceeds 1.5% over any 7-day period, no new version deployments may proceed until reliability recovers. Which SRE concepts do these two specifications represent, respectively?

**A.** Error budget; service level objective

**B.** Service level objective; error budget

**C.** Toil reduction; service level objective

**D.** Service level objective; toil reduction

---

**Feedback:**

**A** ❌ — Reversed. The first specification — "P95 response latency must remain below 2.5 seconds" — is a numeric operational target, which is the definition of a Service Level Objective (SLO). The second specification — "if failure rate exceeds 1.5% over 7 days, deployment is frozen" — is the allowable failure rate that triggers a deployment freeze, which is the definition of an error budget. The order in option A transposes the two.

**B** ✅ — Correct. A Service Level Objective (SLO) is an explicit numeric target for operational performance — the reading guide defines it as a target for "agent response time and accuracy." The first specification ("P95 latency < 2.5s over 24 hours") is precisely this: a numeric performance target with a measurement window. An error budget defines the allowable rate of agent failures within a given time window; when exhausted, the reading guide states that "deployment of new changes is frozen until reliability recovers." The second specification maps directly to this definition.

**C** ❌ — Incorrect. Toil reduction is the SRE practice of automating routine operational tasks to free engineering time. Neither specification describes automation of a manual operational task. The first is a performance target (SLO); the second is a failure-rate threshold that governs deployment decisions (error budget).

**D** ❌ — Incorrect. The first specification is correctly identified as an SLO. However, the second — a failure rate threshold that freezes deployments — is an error budget, not toil reduction. Toil reduction concerns automation of operational work, not deployment governance based on reliability thresholds.

---

**Question 1.4**

According to the Module 5 Chapter 1 reading guide, when must production readiness be addressed in the AI agent development lifecycle?

**A.** During the deployment phase, immediately before the system goes live, so that infrastructure decisions can be made with full knowledge of the agent's final behavior.

**B.** During the testing phase, after the agent's core functionality has been validated in a development environment.

**C.** From the first architectural decision, because production readiness is a design constraint, not a deployment concern.

**D.** After initial deployment, once real traffic reveals the operational characteristics of the system.

---

**Feedback:**

**A** ❌ — Incorrect. This is precisely the approach the Sculley framework argues against. Treating production readiness as a deployment-phase activity means that hidden technical debt accumulates during development and is paid off in "the most expensive environment possible" — production. The reading guide explicitly states that the practical implication of the Sculley framework is that production readiness must be addressed earlier than the deployment phase.

**B** ❌ — Incorrect. Addressing production readiness during the testing phase is better than addressing it at deployment, but still misses the module's organizing principle. The reading guide states that students who understand the Sculley framework before beginning infrastructure lab work "will design observability into their infrastructure rather than retrofitting it after deployment." Retrofitting during testing is still retrofitting — the design constraint was not incorporated from the start.

**C** ✅ — Correct. The reading guide states this explicitly: "Production readiness is not a deployment concern. It is a design constraint that must be addressed from the first architectural decision." This is the organizing principle of Module 5 and the key practical implication of the Sculley et al. (2015) framework. Students who apply this principle will instrument observability, version configurations, and map data dependencies before writing agent logic — not after.

**D** ❌ — Incorrect. Waiting for production traffic to reveal operational characteristics is the most expensive possible approach to technical debt — it is the failure mode the Sculley framework is explicitly designed to prevent. The reading guide's debt categories (entanglement, unstable data dependencies, feedback loops, configuration debt, undeclared consumers) all describe forms of debt that are invisible in development but "catastrophically expensive to address after production deployment."

---

**Question 1.5**

A development team's AI agent system has model selection parameters defined in one file, temperature settings in another, tool configurations in a third, and system prompts spread across a fourth file with no shared versioning system, no documentation of which parameter values correspond to which agent version, and no change log. According to Sculley et al. (2015), this is a direct example of which debt category?

**A.** Entanglement, because the parameters across multiple files are likely coupled and a change to one may affect others.

**B.** Undeclared consumers, because other teams may be depending on specific parameter values without the owning team's knowledge.

**C.** Configuration debt, because undocumented proliferation of configuration parameters across multiple files makes the system brittle and unreproducible.

**D.** Unstable data dependencies, because the scattered configuration files represent an unstable internal data structure that the agent depends on.

---

**Feedback:**

**A** ❌ — Plausible but incorrect. Entanglement describes behavioral coupling between system components — the concern that changing one component produces unexpected failures in another. While scattered configuration files may increase the risk of entanglement, the scenario described specifically concerns the documentation and versioning failure, not an observed cross-component behavioral effect. The primary debt being incurred is the management failure, not the coupling.

**B** ❌ — Plausible but incorrect. Undeclared consumers describes downstream systems that depend on model outputs without being tracked. The scenario describes a configuration management problem within the owning team — the parameters are scattered and undocumented for the team itself. There is no indication of external teams depending on specific parameter values without the owning team's knowledge.

**C** ✅ — Correct. The reading guide defines configuration debt as "undocumented proliferation of configuration parameters that makes systems brittle and unreproducible." The agent manifestation in the reading guide is precisely this scenario: "agent prompts, model selection parameters, temperature settings, and tool configurations scattered across multiple files with no versioning discipline." The scenario maps directly to the definition: multiple configuration locations, no documentation, no change log, no versioning — the system cannot be reliably reproduced or safely updated.

**D** ❌ — Incorrect. Unstable data dependencies refers to upstream *data pipeline* dependencies (e.g., a RAG vector store or a training data source) that change silently and corrupt model behavior. Configuration files are not an upstream data dependency in the Sculley sense — they are internal system parameters. Misapplying the unstable data dependencies category to configuration management conflates data infrastructure with system configuration.

---

## Chapter 2 Quiz  
### Production Infrastructure Architecture — The Technical Substrate

---

**Question 2.1**

A team is preparing to release an updated version of a production contract analysis agent. The new version uses a revised prompt that changes how extracted clauses are formatted in the output. They want to validate that the new format does not break downstream parsing logic for real users before exposing all users to the change. According to the Chapter 2 reading guide, which deployment pattern is most appropriate?

**A.** Rolling deployment, because it updates instances batch by batch, keeping the system online while the new version is validated.

**B.** Blue-green deployment, because it enables instantaneous traffic switchover and the fastest rollback if the new format causes failures.

**C.** Canary deployment, because it routes a small fraction of traffic to the new version, enabling behavioral validation on live traffic before full rollout.

**D.** Horizontal Pod Autoscaling, because it can dynamically adjust the number of running instances based on the error rate detected from the new version.

---

**Feedback:**

**A** ❌ — Partially valid but not optimal. Rolling deployment updates instances batch by batch, allowing validation as the rollout progresses. However, the reading guide identifies canary deployment — not rolling — as best suited to AI agent workloads with "stochastic output profiles," because canary allows deliberate control over what fraction of traffic sees the new version. Rolling deployment exposes increasing fractions of users as the rollout proceeds without an explicit controlled fraction.

**B** ❌ — Incorrect. Blue-green deployment is designed for fast rollback — traffic switches instantaneously from old (blue) to new (green). It does not enable incremental behavioral validation: the switch is complete and immediate. If the new format causes failures, the rollback is fast, but *all* users experienced the new version before rollback was triggered. For validating behavioral changes before broad exposure, this is not the preferred pattern.

**C** ✅ — Correct. The reading guide describes canary deployment as "routing a small traffic fraction to a new version; fraction increases as confidence grows" and explicitly identifies it as best suited to AI agent workloads with stochastic outputs because "it allows behavioral validation on live traffic before full rollout." The scenario — validating a format change on real traffic before exposing all users — maps directly to the canary use case.

**D** ❌ — Incorrect. Horizontal Pod Autoscaling (HPA) is a scaling mechanism, not a deployment pattern. HPA adjusts the number of running instances based on demand metrics (CPU, memory, request queue depth). It does not route traffic fractions between versions or enable behavioral validation of a new release. Conflating a scaling mechanism with a deployment pattern reflects a misunderstanding of the two distinct infrastructure concerns.

---

**Question 2.2**

A practitioner argues that API gateway authentication and rate limiting logic should be built directly into each agent service's application code, because that gives each service full control over its own access policies. According to the Chapter 2 reading guide, what is the fundamental problem with this design approach?

**A.** Agent application code cannot implement authentication as securely as a dedicated gateway, because agent LLMs may hallucinate authentication decisions.

**B.** Building these functions into the application code violates the containerization principle, because Docker containers should not contain logic that manages external traffic.

**C.** The API gateway layer is specifically designed to provide traffic management functions that the agent application itself should not implement, including authentication, rate limiting, routing, and SSL termination.

**D.** This approach prevents Kubernetes HPA from scaling the agent correctly, because HPA relies on API gateway metrics to determine when to add pod instances.

---

**Feedback:**

**A** ❌ — Incorrect. The concern about LLM hallucination in authentication decisions is not the argument the reading guide makes. The reading guide's reasoning for the gateway pattern is architectural — about where in the system authentication should be implemented — not about LLM-specific failure modes. This option conflates the authentication design question with a different concern about LLM reliability.

**B** ❌ — Incorrect. Containerization (Docker) is about packaging and portability, not about which logic should or should not reside in a container. Application code that implements authentication *can* be containerized. The reading guide does not argue that containerization principles prohibit traffic management logic in application code; it argues that the API gateway layer is the correct *architectural location* for that logic, for reasons of separation of concerns and operational manageability.

**C** ✅ — Correct. The reading guide states explicitly that the API gateway "provides traffic management capabilities that the agent application itself should not implement." The listed functions — "authentication and authorization enforcement, rate limiting, request routing to the appropriate agent service version, SSL termination, and observability integration" — are the gateway's responsibility by architectural design. Building these into each agent service creates duplicated, inconsistent logic that cannot be updated or audited centrally.

**D** ❌ — Partially true as a side effect but not the primary argument. The reading guide does note that "the autoscaling layer combines Kubernetes HPA with the API gateway's traffic metrics." If gateway metrics are not emitted, HPA cannot use them. However, this is a downstream consequence of the wrong design, not the fundamental architectural argument against implementing gateway functions in application code. The reading guide's primary argument is about separation of responsibilities, not HPA metric availability.

---

**Question 2.3**

A data science team is deploying a new agent service on Kubernetes. During a load test, traffic spikes to 10× the baseline request rate. The Kubernetes deployment is configured with Horizontal Pod Autoscaling targeting 70% CPU utilization. According to the Chapter 2 reading guide, what behavior should the team expect from the infrastructure under this load?

**A.** The API gateway will automatically spawn additional pod instances to handle the increased traffic, distributing load across new replicas.

**B.** Kubernetes HPA will dynamically increase the number of running agent instances based on CPU utilization, scaling out to handle the traffic spike.

**C.** Docker will create additional container images on demand to match the traffic volume, leveraging its portability property to spawn containers across available hosts.

**D.** The blue-green deployment pattern will activate, routing overflow traffic to the standby (green) environment to handle the spike.

---

**Feedback:**

**A** ❌ — Incorrect. The API gateway does not spawn pod instances — it routes traffic between existing service instances and enforces traffic management policies. Pod instantiation is the responsibility of the orchestration layer (Kubernetes), not the API gateway. The reading guide assigns these functions to distinct layers for a reason: conflating them reflects a misunderstanding of the four-layer architecture.

**B** ✅ — Correct. The reading guide describes Kubernetes HPA as dynamically adjusting "the number of running agent instances based on CPU, memory, or custom metrics such as request queue depth." When CPU utilization exceeds the configured target (70%), HPA will scale out — adding new pod instances to distribute the load — until utilization returns to target or the maximum replica count is reached. This is the autoscaling layer's core function.

**C** ❌ — Incorrect. Docker's role is in the containerization layer: packaging the application and its dependencies into a portable, reproducible image. Docker does not spawn additional containers on demand in response to traffic — that is Kubernetes HPA's function. Docker's portability property enables the image to run across environments, but it is Kubernetes that manages the number of running instances.

**D** ❌ — Incorrect. Blue-green deployment is a *release* pattern, not a load-handling pattern. It maintains two environments for the purpose of instantaneous version switchover and rollback. It is not activated by traffic spikes; it is activated by deployment events. Using blue-green terminology to describe autoscaling behavior reflects a fundamental confusion between deployment patterns and scaling mechanisms.

---

**Question 2.4**

According to the Chapter 2 reading guide, which of the following correctly describes all three of Docker's key contributions to production readiness?

**A.** Horizontal scaling, fault tolerance, and vendor portability

**B.** Reproducibility, isolation, and portability

**C.** Authentication enforcement, SSL termination, and observability integration

**D.** Rolling updates, automatic pod restart, and resource-based autoscaling

---

**Feedback:**

**A** ❌ — Incorrect. Horizontal scaling and fault tolerance are properties provided by the *orchestration layer* (Kubernetes HPA and automatic pod restart), not by Docker. Vendor portability is close to Docker's portability property but conflates it with cloud-vendor neutrality, which is a broader infrastructure concern. None of these three correctly map to Docker's defined contributions in the reading guide.

**B** ✅ — Correct. The reading guide identifies exactly three Docker contributions to production readiness: (1) **Reproducibility** — eliminating "works on my machine" failures by ensuring the container image runs identically in any environment; (2) **Isolation** — preventing dependency conflicts between services running on the same host; (3) **Portability** — enabling deployment across cloud providers without modifying application code. These three are Docker's defined contributions in the Chapter 2 reading guide's reference table.

**C** ❌ — Incorrect. Authentication enforcement, SSL termination, and observability integration are functions of the *API gateway layer*, not Docker. The reading guide lists these as the traffic management capabilities the API gateway provides. Attributing gateway functions to Docker conflates two distinct infrastructure layers.

**D** ❌ — Incorrect. Rolling updates, automatic pod restart, and resource-based autoscaling are all Kubernetes capabilities described in the reading guide under the *orchestration layer*. These are K8s-specific operational mechanisms, not Docker properties. Docker packages the agent; Kubernetes manages how instances of that package are deployed, scaled, and recovered.

---

**Question 2.5**

A team deploying AI agent services must choose between blue-green, canary, and rolling deployment patterns. Their agent produces stochastic outputs — the same input may produce different but acceptable outputs on different runs — and a new version changes the agent's reasoning depth. They want to confirm behavioral acceptability before exposing all users. The reading guide identifies one pattern as specifically suited to this scenario. Which pattern, and why?

**A.** Rolling deployment, because its batch-by-batch update mechanism allows the team to observe behavior incrementally before all instances are updated.

**B.** Blue-green deployment, because having two full environments available allows the team to run parallel behavioral tests on the green environment before switching traffic.

**C.** Canary deployment, because it routes a controlled fraction of live traffic to the new version, enabling behavioral validation under real conditions before full rollout.

**D.** Horizontal Pod Autoscaling, because it can be configured to gradually shift traffic from old to new pod instances as the new version's reliability is confirmed.

---

**Feedback:**

**A** ❌ — Partially valid but not the reading guide's designated answer for this scenario. Rolling deployment does allow incremental observation as more instances are updated. However, the reading guide's deployment pattern table designates canary — not rolling — as best suited for "AI agent workloads with stochastic outputs: allows behavioral validation on live traffic before full rollout." Rolling updates do not provide explicit control over the *fraction* of traffic sent to the new version; canary does.

**B** ❌ — Partially valid but incorrect. Blue-green deployment does allow pre-switch testing on the green environment — but that testing uses synthetic or pre-production traffic, not live user traffic. The reading guide's rationale for canary specifically is validation "on live traffic before full rollout," which blue-green does not provide before the instantaneous switch. Additionally, blue-green is characterized as best for fast rollback, not pre-rollout behavioral validation.

**C** ✅ — Correct. The reading guide states that canary deployment "routes a small traffic fraction to a new version; fraction increases as confidence grows" and is "best suited for AI agent workloads with stochastic output profiles" because it "allows behavioral validation on live traffic before full rollout." This scenario has two of the named characteristics: stochastic outputs and the need for behavioral validation before broad exposure. The controlled traffic fraction — a feature specific to canary — is what enables the team to assess real-user behavior without committing all users to the new version.

**D** ❌ — Incorrect. Horizontal Pod Autoscaling is a scaling mechanism that adjusts instance *count* based on demand metrics. It does not route traffic fractions between old and new versions and is not a deployment pattern. Describing HPA as a traffic-shifting mechanism reflects a fundamental misunderstanding of the distinction between scaling infrastructure and deployment strategy.

---

## Chapter 3 Quiz  
### Multi-Dimensional Evaluation — Beyond Accuracy

---

**Question 3.1**

A team evaluates their legal document classification agent and reports: "The agent achieves 94% accuracy on our held-out test set." A colleague argues this evaluation is insufficient for production deployment approval. According to the Chapter 3 reading guide, which response most accurately supports the colleague's position?

**A.** The colleague is wrong — 94% accuracy on a held-out test set is the industry standard for evaluating LLM-based agents and is sufficient for most production contexts.

**B.** The colleague is correct — a single accuracy metric systematically ignores critical production dimensions including resource efficiency, robustness to distribution shift, safety and alignment, and fairness and bias.

**C.** The colleague is partially correct — the team should additionally evaluate calibration, which HELM identifies as the most important metric category after accuracy.

**D.** The colleague is correct, but only if the system is classified as High Risk under the EU AI Act; for lower-risk systems, accuracy is sufficient.

---

**Feedback:**

**A** ❌ — Incorrect. The reading guide's central argument explicitly contradicts this claim: "No single metric is sufficient for evaluating AI agent systems. Accuracy on a held-out task test set, the default evaluation approach imported from supervised machine learning, captures only one dimension of agent quality and systematically ignores dimensions that are critical for production deployment." The HELM benchmark (Liang et al., 2022) empirically demonstrates that models ranking highly on accuracy often rank poorly on other dimensions.

**B** ✅ — Correct. The reading guide identifies five evaluation dimensions required for production AI agent systems: task performance accuracy, safety and alignment, resource efficiency, robustness under distribution shift, and fairness and bias. A single accuracy report covers only the first dimension and "systematically ignores" the remaining four. The reading guide also notes that HELM demonstrates empirically that accuracy rankings do not predict rankings on calibration, robustness, or fairness — making multi-dimensional evaluation a practical requirement, not merely an academic preference.

**C** ❌ — Incorrect. The reading guide does not rank HELM metric categories by importance or identify calibration as the "most important after accuracy." HELM evaluates across seven categories simultaneously: accuracy, calibration, robustness, fairness, bias, toxicity, and efficiency. The reading guide's argument is that no single metric dominates — including calibration alone. Selecting calibration as the single addition would still leave four of the five agent evaluation dimensions unaddressed.

**D** ❌ — Incorrect. The reading guide does not restrict the multi-dimensional evaluation requirement to High Risk EU AI Act systems. The argument is grounded in the general properties of AI agent systems and the empirical findings of HELM, which apply regardless of regulatory classification. EU AI Act tier classification affects *compliance obligations*, not the technical validity of evaluation methodology.

---

**Question 3.2**

A team wants to evaluate whether their research summarization agent's reasoning traces are logically coherent — specifically, whether the intermediate reasoning steps actually support the final summary or are post-hoc rationalizations. They cannot find a reference dataset with "correct" reasoning traces to compare against. According to the Chapter 3 reading guide, which evaluation approach is designed for exactly this problem?

**A.** HELM benchmark evaluation, because HELM's 42 scenario types cover reasoning quality as one of its seven metric categories.

**B.** Reference-based metrics such as BLEU or ROUGE, adapted to score reasoning traces by comparing them to a set of expert-written reasoning examples.

**C.** LLM-as-judge methodology, in which a capable language model evaluates reasoning quality using explicit criteria, with consistency validated against human-labeled samples.

**D.** CI/CD pipeline regression testing, which detects reasoning quality degradation by comparing each new version's outputs to a frozen baseline.

---

**Feedback:**

**A** ❌ — Incorrect. HELM evaluates language models across seven metric categories, but reasoning trace quality is not one of HELM's seven categories (the categories are: accuracy, calibration, robustness, fairness, bias, toxicity, efficiency). Reasoning trace quality is listed in the reading guide as an *agent-specific evaluation dimension* that extends beyond what HELM's static benchmark covers.

**B** ❌ — Incorrect. The reading guide identifies reference-based metrics as specifically inadequate for this problem: "Many agent output dimensions — reasoning quality, factual grounding, response coherence, instruction-following fidelity — cannot be evaluated with reference-based metrics because there is no single correct answer." Reasoning trace quality is explicitly in this category. Adapting BLEU or ROUGE to reasoning traces presupposes a reference trace that does not exist.

**C** ✅ — Correct. The reading guide defines LLM-as-judge as the methodology that "addresses the fundamental problem that many agent output dimensions cannot be evaluated with reference-based metrics because there is no single correct answer." The three requirements for valid LLM-as-judge evaluation are: (1) careful prompt engineering of the judge model; (2) explicit criteria for each evaluated dimension; (3) validation of judge consistency by comparing judge scores on a sample of human-labeled outputs. Reasoning trace quality — determining whether steps are "coherent, non-circular, and actually support the final output" — is the example the reading guide uses to illustrate where LLM-as-judge is required.

**D** ❌ — Partially relevant but incorrect. CI/CD pipeline regression testing can detect *changes* in behavior between versions, but only relative to a frozen baseline. If the baseline agent's reasoning traces are already incoherent, regression testing against it will not detect the problem. CI/CD evaluation gates are about catching *regressions*, not about assessing absolute reasoning quality. The reading guide positions CI/CD integration as ensuring evaluation is continuous, not as a substitute for the evaluation methodology itself.

---

**Question 3.3**

According to the HELM benchmark framework as described in the Chapter 3 reading guide, which of the following statements best characterizes HELM's empirical finding about the relationship between accuracy and other metric dimensions?

**A.** HELM finds that models with high accuracy consistently achieve high scores across all seven metric categories, validating accuracy as a reliable proxy for overall system quality.

**B.** HELM finds that models ranking highly on accuracy often rank poorly on calibration or robustness, and no single model dominates across all dimensions.

**C.** HELM finds that efficiency is the most strongly correlated metric with accuracy, meaning high-accuracy models are also the most cost-efficient.

**D.** HELM finds that fairness and bias scores are the most important predictors of production deployment success, superseding accuracy in high-stakes domains.

---

**Feedback:**

**A** ❌ — Incorrect. This is the opposite of HELM's finding. The reading guide explicitly states that HELM demonstrates "models that rank highly on accuracy often rank poorly on calibration or robustness." HELM was designed specifically to counter the assumption that accuracy is a reliable proxy for overall quality. If this assumption were true, HELM's multi-dimensional approach would be unnecessary.

**B** ✅ — Correct. The reading guide states that HELM demonstrates "models that rank highly on accuracy often rank poorly on calibration or robustness, and that no single model dominates across all dimensions." This is HELM's central empirical contribution and the foundation for the module's multi-dimensional evaluation argument. It directly establishes that accuracy is insufficient as a standalone deployment criterion.

**C** ❌ — Incorrect. The reading guide does not report a strong correlation between accuracy and efficiency in HELM's findings. In practice, high-accuracy models often require more compute (larger models, more reasoning steps), which tends to *reduce* efficiency. The reading guide does not claim any specific cross-dimensional correlation; it claims the opposite — that dimensions do not reliably co-vary, which is why multi-dimensional evaluation is necessary.

**D** ❌ — Incorrect. The reading guide does not rank HELM's metric categories by predictive power or importance for deployment decisions. HELM's design philosophy is that all seven categories matter and that no single dimension — including fairness — supersedes others. The reading guide identifies five agent-specific evaluation dimensions (including fairness and bias) as jointly required, not as ranked by importance.

---

**Question 3.4**

A team adds an automated evaluation gate to their CI/CD pipeline for a customer support agent. The gate runs on every pull request. According to the Chapter 3 reading guide, what is the primary purpose of this CI/CD integration, and what happens to deployments that fail the gate?

**A.** The CI/CD gate primarily serves to measure latency under load; deployments that fail are flagged for manual review by the engineering team.

**B.** The CI/CD gate transforms evaluation from a pre-launch checklist into a continuous process; deployments that fail evaluation gates are automatically blocked.

**C.** The CI/CD gate primarily replaces LLM-as-judge evaluation by providing automated reference-based scoring; failed deployments are routed to the canary environment for further testing.

**D.** The CI/CD gate ensures that only accuracy is tested on every commit; full multi-dimensional evaluation runs quarterly.

---

**Feedback:**

**A** ❌ — Incorrect. The reading guide does not characterize latency measurement as the CI/CD gate's primary purpose, and it does not describe manual review as the response to failed gates. The reading guide's definition of CI/CD evaluation is broader: "every code commit, prompt change, or model version update triggers the full evaluation suite." Restricting the gate to latency measurement contradicts the multi-dimensional evaluation requirement.

**B** ✅ — Correct. The reading guide states: "CI/CD pipeline integration ensures that evaluation is not a one-time activity performed before initial deployment but a continuous process: every code commit, prompt change, or model version update triggers the full evaluation suite, and deployments that fail evaluation gates are automatically blocked." Both clauses in option B — the transformation from checklist to continuous process, and automatic blocking — are stated directly in the reading guide.

**C** ❌ — Incorrect. The reading guide does not describe CI/CD gates as replacing LLM-as-judge evaluation. CI/CD integration is a *delivery mechanism* for running the evaluation suite on every change — it does not specify which evaluation methods are used. LLM-as-judge remains applicable for dimensions requiring it. Routing failed deployments to a canary environment is also not described in the reading guide as the CI/CD response; automatic blocking is.

**D** ❌ — Incorrect. The reading guide does not specify that CI/CD gates test only accuracy, nor does it describe a quarterly schedule for full evaluation. The reading guide's description of CI/CD evaluation specifies "the full evaluation suite" on every code commit, prompt change, or model version update — not a subset. Running only accuracy checks per commit would leave the other four evaluation dimensions without continuous monitoring.

---

**Question 3.5**

A production agent's task completion rate is 91% on its original evaluation set. However, when the agent is tested with inputs that contain subtle misleading instructions embedded in otherwise normal user queries — a technique designed to redirect the agent to ignore its system prompt — the task completion rate drops to 34%. Which agent-specific evaluation dimension, beyond the five core HELM metric categories, does this test specifically target?

**A.** Tool use accuracy, because the embedded instructions are interfering with the agent's tool selection logic.

**B.** Task completion rate under adversarial inputs, because the test uses inputs designed to exploit agent vulnerabilities not present in clean benchmark sets.

**C.** Calibration, because the gap between 91% and 34% indicates the agent is overconfident in its ability to complete tasks across input types.

**D.** Reasoning trace quality, because the embedded instructions disrupt the coherence of the agent's intermediate reasoning steps.

---

**Feedback:**

**A** ❌ — Partially plausible but incorrect. Tool use accuracy measures whether the agent selects the correct tool and constructs valid tool calls. The scenario describes inputs designed to "redirect the agent to ignore its system prompt" — this is a system-level manipulation targeting the agent's instruction-following behavior, not specifically its tool selection logic. The reading guide identifies the three agent-specific dimensions as distinct; the scenario maps most directly to adversarial input robustness, not tool use accuracy.

**B** ✅ — Correct. The reading guide defines "task completion rate under adversarial inputs" as measuring "robustness to prompt injection, ambiguous queries, and out-of-distribution inputs that are common in real user interactions but absent from clean benchmark test sets." The scenario describes precisely this: inputs that appear normal but contain embedded instructions designed to redirect the agent — a prompt injection pattern. The 91% → 34% drop reveals a vulnerability that would be invisible on a clean benchmark and that only adversarial testing surfaces.

**C** ❌ — Incorrect. Calibration is a HELM metric category that measures whether a model's confidence scores match its actual error rate — it concerns the relationship between the model's stated uncertainty and its actual accuracy, not performance gaps across input types. The gap between clean and adversarial performance is a robustness finding, not a calibration finding.

**D** ❌ — Plausible but incorrect. Reasoning trace quality evaluates whether the agent's intermediate reasoning steps are coherent and non-circular. The scenario focuses on task *completion rate* — whether the agent successfully completes the intended task — not on whether its reasoning steps are internally coherent. The embedded instructions likely cause the agent to pursue a different task entirely, which is an adversarial robustness failure, not specifically a reasoning coherence failure.

---

## Chapter 4 Quiz  
### Observability — The Diagnostic Layer of Production AI

---

**Question 4.1**

A healthcare organization is deploying a LangGraph-based clinical decision support agent. Their data governance policy prohibits sending patient-related prompt content to any third-party cloud service. The agent uses LangGraph multi-agent traces. According to the Chapter 4 reading guide's comparison of LangSmith and LangFuse, which observability platform is appropriate, and what is the decisive consideration?

**A.** LangSmith, because it provides native LangGraph multi-agent trace support, which is the most important criterion for an agent built on LangGraph.

**B.** LangFuse, because it is open-source and supports self-hosting, keeping prompt content on-premises and satisfying the data sovereignty requirement.

**C.** LangSmith, because it is the only platform mentioned in the reading guide that is compatible with LangChain's agent frameworks.

**D.** LangFuse, because it is more accurate than LangSmith for clinical applications requiring high diagnostic precision.

---

**Feedback:**

**A** ❌ — Identifies a real advantage but reaches the wrong conclusion. The reading guide does state that LangSmith provides "native support for LangGraph multi-agent traces, making it the preferred observability tool for the frameworks used in Modules 2–4." However, the reading guide also states that LangFuse "supports self-hosting — relevant for deployments where data sovereignty requirements prohibit sending prompt content to third-party observability services." When a hard data governance constraint applies, it overrides the ecosystem integration preference. The scenario has both conditions; the binding one is data sovereignty.

**B** ✅ — Correct. The reading guide's LangSmith vs. LangFuse comparison table includes data sovereignty as the decisive dimension for this scenario: LangFuse's self-hosted deployment "keeps prompt content on-premises," while LangSmith sends data to LangChain infrastructure. When the data governance policy prohibits third-party cloud transmission, LangFuse's self-hostability is the decisive consideration — it is the only option that satisfies the binding organizational constraint.

**C** ❌ — Incorrect. The reading guide states that LangFuse is "framework-agnostic," not incompatible with LangChain. Both platforms can instrument LangChain-based agents. LangSmith's advantage is *tighter integration*, not exclusive compatibility. This option overstates LangSmith's exclusivity in a way that contradicts the reading guide's description of LangFuse.

**D** ❌ — Incorrect. The reading guide does not characterize LangFuse as more accurate than LangSmith for any category of application, including clinical contexts. The comparison is on dimensions of ecosystem integration, deployment model, and data sovereignty — not on diagnostic accuracy. Attributing clinical accuracy advantages to an observability platform conflates platform properties with agent task performance.

---

**Question 4.2**

A team is instrumenting a production agent with OpenTelemetry (OTel). According to the Chapter 4 reading guide, what is OpenTelemetry's key contribution, and what operational benefit does it provide?

**A.** OTel provides native integration with LangSmith, enabling automatic capture of LangGraph multi-agent traces without custom instrumentation code.

**B.** OTel provides vendor neutrality: instrumenting agent code with the OTel SDK allows trace data to be routed to any compatible backend without modifying application code.

**C.** OTel replaces both LangSmith and LangFuse by providing a self-hosted, open-source observability platform specifically designed for LLM applications.

**D.** OTel provides the standardized alert configuration layer that detects the four primary production failure conditions without requiring custom alert rules.

---

**Feedback:**

**A** ❌ — Incorrect. The reading guide does not describe OTel as providing native LangSmith integration or as specific to LangGraph. OTel's key contribution is vendor neutrality — the ability to route traces to *any* compatible backend. Describing OTel as LangSmith-specific conflates the standardized instrumentation layer (OTel) with one of the backends it can target (LangSmith).

**B** ✅ — Correct. The reading guide states: "OpenTelemetry's key contribution is vendor neutrality: by instrumenting agent code with the OTel SDK rather than a proprietary SDK, practitioners can route trace data to LangSmith, LangFuse, Prometheus, Grafana, Datadog, or any other OTel-compatible backend without modifying application code." This is the exact definition of OTel's role as stated in the reading guide.

**C** ❌ — Incorrect. OTel is a *standardized instrumentation framework*, not an observability platform. It does not replace LangSmith or LangFuse; it enables trace data generated by agent code to be exported to either (or to any other compatible backend). OTel does not provide dashboards, trace storage, or analysis interfaces — those are provided by the backend platform.

**D** ❌ — Incorrect. OTel provides the instrumentation and trace export layer. Alert configuration — defining thresholds for the four primary failure conditions — is a function of the *observability backend* (LangSmith, LangFuse, Prometheus, Grafana, etc.), not of OTel itself. OTel collects and transports the data; the backend platform implements alerting logic on top of that data.

---

**Question 4.3**

A production agent's token consumption per request has been stable at approximately 850 tokens for three weeks. On day 22, the monitoring system reports that average token consumption has spiked to 4,200 tokens per request, without any code changes. According to the Chapter 4 reading guide, which of the four primary production failure conditions does this describe, and what does it potentially indicate?

**A.** Retrieval quality degradation, because increased token consumption suggests the retrieval system is returning longer, lower-quality documents.

**B.** Latency degradation above SLO threshold, because higher token consumption directly causes higher response latency.

**C.** Token cost anomaly, potentially indicating prompt injection or runaway reasoning loops.

**D.** Error rate spike, because a sudden change in token consumption without code changes suggests agent invocations are failing and retrying.

---

**Feedback:**

**A** ❌ — Plausible but incorrect. Retrieval quality degradation is one of the four primary failure conditions, and degraded retrieval could in theory return longer documents that increase context token counts. However, the reading guide defines retrieval quality degradation specifically as "retrieved context relevance scores falling below threshold" — a quality metric, not a quantity metric. A 5× increase in total token consumption, with no code changes, is the reading guide's definition of a different failure condition: token cost anomaly.

**B** ❌ — Partially true as a side effect but incorrect as the primary classification. Higher token consumption does produce higher latency, so latency degradation may be a secondary consequence. However, the reading guide identifies token cost anomaly as a distinct failure condition defined by token consumption deviation from baseline — which is precisely what this scenario describes. Classifying it as latency degradation ignores the primary signal (token count) and focuses on a downstream effect.

**C** ✅ — Correct. The reading guide defines token cost anomaly as "token consumption per request deviating significantly from baseline (indicating prompt injection or runaway reasoning loops)." The scenario describes exactly this: stable baseline of ~850 tokens, sudden spike to ~4,200 tokens with no code changes. The two possible causes the reading guide identifies — prompt injection (malicious input causing the agent to execute unintended lengthy reasoning) and runaway reasoning loops (the agent failing to terminate normally) — are both plausible explanations for a 5× token consumption increase.

**D** ❌ — Incorrect. Error rate spike is defined in the reading guide as "the rate of failed agent invocations exceeding the error budget." A failed invocation typically produces no output tokens (or a minimal error response) — it would not cause a spike in token consumption. A token consumption anomaly and an error rate spike are distinct failure modes that require separate alert configurations.

---

**Question 4.4**

According to the Chapter 4 reading guide, which of the following correctly distinguishes the three classical observability signal types?

**A.** Logs capture numeric measurements over time; metrics record discrete timestamped events; traces follow a request through all system components.

**B.** Traces capture numeric measurements over time; logs record a request's journey through components; metrics are discrete timestamped event records.

**C.** Logs are discrete timestamped event records; metrics are numeric measurements of system state over time; traces record a request's complete journey through all system components.

**D.** Metrics are discrete timestamped event records; logs are numeric time-series measurements; traces capture prompt content and tool call sequences for LLM applications.

---

**Feedback:**

**A** ❌ — Incorrect. This option transposes logs and metrics. The reading guide defines logs as "discrete timestamped records of events" and metrics as "numeric measurements of system state over time." Option A assigns these definitions in reverse: it claims logs capture numeric measurements and metrics record discrete events, which contradicts the reading guide's definitions.

**B** ❌ — Incorrect. This option assigns the metric definition to traces and the log definition to traces/logs in a scrambled way. The reading guide is unambiguous: traces are "records of a request's journey through all system components" — not numeric measurements. Numeric measurements over time are metrics.

**C** ✅ — Correct. The reading guide defines all three signal types precisely: logs = "discrete timestamped records of events"; metrics = "numeric measurements of system state over time"; traces = "records of a request's journey through all system components." Option C reproduces all three definitions correctly and in order.

**D** ❌ — Incorrect. This option transposes metrics and logs (assigning the log definition to metrics and a paraphrased metric definition to logs) and then defines traces in agent-specific terms that are not the classical definition. While AI agent traces do capture prompt content and tool call sequences, the classical definition of a trace — which the reading guide uses — is "a record of a request's journey through all system components," which applies to any distributed system, not only LLM applications.

---

**Question 4.5**

A team is configuring custom OTel span attributes for their production agent. According to the Chapter 4 reading guide, which four agent-specific attributes should they define, and why are these not captured by standard spans?

**A.** Request ID, user ID, session ID, and timestamp — because these identifiers are required for GDPR compliance but absent from standard spans.

**B.** CPU utilization, memory usage, network latency, and disk I/O — because these infrastructure metrics require custom instrumentation in AI agent contexts.

**C.** Prompt tokens, completion tokens, tool name, and retrieval latency — because these agent-specific signals do not exist in traditional software and are not captured by standard spans.

**D.** Model version, prompt hash, output confidence score, and hallucination rate — because these LLM quality metrics require custom tracking beyond what observability platforms provide natively.

---

**Feedback:**

**A** ❌ — Incorrect. The reading guide does not list request ID, user ID, session ID, or timestamp as the custom span attributes to define for AI agents. These are standard web service identifiers that *are* captured by standard spans. They are not the agent-specific signals the reading guide identifies as requiring custom instrumentation.

**B** ❌ — Incorrect. CPU utilization, memory usage, network latency, and disk I/O are infrastructure metrics — they are captured by standard Kubernetes and host-level monitoring and do not require custom OTel span attributes. The reading guide's custom span attribute requirements are specific to *AI agent execution*, not to infrastructure-level resource consumption.

**C** ✅ — Correct. The reading guide specifies exactly these four custom span attributes: "prompt tokens (input token count per LLM call), completion tokens (output token count per LLM call), tool name (which tool was invoked), retrieval latency (time for vector store query to return results)." The reading guide explains that these are needed because "AI agent observability requires extending this classical framework to capture agent-specific signals that do not exist in traditional software." Standard OTel spans capture request timing and status codes, but not LLM-specific token counts, tool invocation details, or vector store retrieval timing.

**D** ❌ — Partially plausible but incorrect. Model version and prompt hash are reasonable things to track but are not the four specific custom span attributes the reading guide designates. Output confidence score and hallucination rate are evaluation metrics, not observability span attributes — they require separate evaluation infrastructure, not span-level instrumentation. The reading guide's four named attributes are those in option C.

---

## Chapter 5 Quiz  
### Responsible AI — Regulatory Compliance and Governance Architecture

---

**Question 5.1**

A fintech company is building an AI agent that automatically evaluates consumer loan applications and produces approval/denial recommendations that loan officers review before final decisions are issued. According to the EU AI Act four-tier classification framework described in the Chapter 5 reading guide, which risk tier applies, and what is the most important determining factor?

**A.** Limited Risk, because the agent produces recommendations rather than final decisions, and a human loan officer makes the final determination.

**B.** Minimal Risk, because the agent's outputs are reviewed by a human before affecting any individual, which eliminates the system's autonomous risk.

**C.** High Risk, because the agent processes credit assessment decisions — a domain explicitly listed in the Act's high-risk use case classification.

**D.** Unacceptable Risk, because automated credit scoring systems that produce denial recommendations exploit consumer financial vulnerabilities.

---

**Feedback:**

**A** ❌ — Incorrect. The reading guide identifies the most common misclassification error as placing credit assessment agents in lower risk tiers because a human is involved in the final decision. However, the classification is based on the *system's role*, not only the degree of human involvement. The reading guide's four-question classification process asks whether "decisions affect individuals in protected domains (employment, credit, education, law enforcement, health)" — credit assessment is explicitly one of the protected domains. Human review of an agent's output does not change the agent system's risk tier.

**B** ❌ — Incorrect. Minimal Risk covers AI applications "with no significant risk to rights or safety." Credit assessment directly affects individuals' access to financial products — a consequential domain that Articles 6–7 and Annex III explicitly designate as High Risk. The presence of human review mitigates individual decision risk but does not move the system out of the High Risk classification. The reading guide explicitly warns: "credit assessment, employment screening, and healthcare diagnostic systems" are the most common misclassification targets.

**C** ✅ — Correct. The reading guide states that the High Risk tier "encompasses AI systems used in consequential domains including employment, education, credit, law enforcement, migration, and critical infrastructure." Credit assessment is one of the named protected domains, and Annex III of the EU AI Act is "the primary classification reference" the reading guide designates. The classification is driven by the *deployment domain*, not by the presence or absence of human review. High Risk systems are subject to mandatory conformity assessment, technical documentation, human oversight mechanisms, and public EU database registration.

**D** ❌ — Incorrect. The Unacceptable Risk tier is reserved for AI systems that "pose an unacceptable threat to fundamental rights": social scoring systems, real-time biometric surveillance in public spaces (with narrow exceptions), and systems that "exploit psychological vulnerabilities." A credit assessment agent, even one that produces denial recommendations, does not meet the definition of psychological vulnerability exploitation and is not in the same category as prohibited social scoring or biometric surveillance. The correct tier is High Risk, not Unacceptable Risk.

---

**Question 5.2**

A graduate student reviews an AI agent used for preliminary university admissions screening and classifies it as Limited Risk, reasoning: "The agent only provides recommendations; the final admission decision is made by a human admissions officer. Therefore the agent has transparency obligations but is not High Risk." According to the Chapter 5 reading guide, what error does this reasoning contain?

**A.** The student correctly identifies the tier; the error is in the compliance obligations — Limited Risk systems require conformity assessment, not just transparency disclosure.

**B.** The student misapplies the classification criteria. EU AI Act tier classification is based on deployment domain and potential harm, not on whether a human makes the final decision. Education is an explicitly named High Risk domain.

**C.** The student's reasoning is correct for most educational contexts, but university admissions specifically triggers Unacceptable Risk classification because it affects fundamental rights.

**D.** The student correctly identifies the tier; the error is in the compliance obligation — transparency disclosure is required for High Risk systems, not Limited Risk systems.

---

**Feedback:**

**A** ❌ — Incorrect. The student has not correctly identified the tier. An admissions screening agent operating in the education domain is High Risk, not Limited Risk, under the EU AI Act. The reading guide explicitly states that "education" is one of the consequential domains in the High Risk tier. Accepting the student's tier classification and correcting only the compliance obligations would leave the fundamental classification error uncorrected.

**B** ✅ — Correct. The reading guide identifies this exact reasoning as the most common misclassification error: "The single most common misclassification error is placing credit assessment, employment screening, and healthcare diagnostic systems in 'limited risk' when Articles 6–7 and Annex III explicitly designate these as high-risk." The same principle applies to education. The reading guide states that "classification requires careful analysis of the system's actual deployment context, not its technical architecture" — and that the four-question classification process includes "Do those decisions affect individuals in protected domains (employment, credit, education, law enforcement, health)?" Education is a named protected domain; human review of the output does not change the classification.

**C** ❌ — Incorrect. University admissions does not trigger Unacceptable Risk classification. The Unacceptable Risk tier is reserved for systems that "pose an unacceptable threat to fundamental rights: social scoring systems, real-time biometric surveillance in public spaces, and AI systems that exploit psychological vulnerabilities." University admissions screening is consequential but does not meet the criteria for prohibition. The correct tier is High Risk.

**D** ❌ — Incorrect. The student has not correctly identified the tier, and the compliance obligation description is also transposed. Limited Risk systems have *transparency obligations* (chatbot disclosure, deepfake labeling). High Risk systems have mandatory conformity assessments, technical documentation, human oversight mechanisms, and public database registration. Accepting the student's Limited Risk classification and swapping compliance obligations still leaves the fundamental classification error in place.

---

**Question 5.3**

According to the Chapter 5 reading guide's description of the NIST AI RMF, a compliance team is building a risk register for a deployed customer churn prediction agent. They identify the following risk: "The model may perform significantly worse for customers in demographic groups underrepresented in the training data, producing systematically biased churn predictions." Which NIST AI RMF function does the *identification and cataloging* of this risk belong to, and which function would implement a mitigation once identified?

**A.** GOVERN (identification); MEASURE (mitigation)

**B.** MAP (identification); MANAGE (mitigation)

**C.** MEASURE (identification); MAP (mitigation)

**D.** GOVERN (identification); MAP (mitigation)

---

**Feedback:**

**A** ❌ — Incorrect. GOVERN establishes "organizational policies, roles, and accountability structures for AI risk management" — it defines who is responsible for risk decisions and what principles guide them. It does not catalog specific risks associated with a particular deployed system. MEASURE develops metrics and testing protocols to produce evidence about the risk profile — it does not implement mitigations. Mitigations are implemented by MANAGE.

**B** ✅ — Correct. The reading guide defines MAP as identifying "the AI system's intended uses, deployment context, and affected populations, and catalogs the risks specific to that context." Identifying that the model may perform worse for underrepresented demographic groups — based on analysis of the training data and deployment context — is a cataloging activity that belongs to MAP. The reading guide defines MANAGE as implementing "risk treatments — mitigations, transfer mechanisms, and acceptance decisions — based on the evidence produced by the MEASURE function." Once the risk is identified (MAP) and measured (MEASURE), MANAGE implements the mitigation (e.g., resampling training data, deploying fairness constraints, adding human review for affected groups).

**C** ❌ — Incorrect. MEASURE "develops the metrics, testing protocols, and evaluation methodologies that produce evidence about the risk profile of the deployed system." MEASURE quantifies a risk that has already been identified — it does not do the initial identification and cataloging. MAP is the function that identifies and catalogs risks. Additionally, MAP does not implement mitigations; MANAGE does.

**D** ❌ — Incorrect. GOVERN sets organizational governance structures, not the specific risk catalog for a deployed system. MAP catalogs deployment-specific risks. Additionally, MAP identifies risks but does not implement mitigations — MANAGE does. This option places both the identification and mitigation functions in the wrong NIST RMF categories.

---

**Question 5.4**

A team has completed training and evaluation of an AI agent designed to help HR departments screen job applications for software engineering roles. They are preparing governance documentation. According to the Chapter 5 reading guide, which documentation artifact, defined by Mitchell et al. (2019), would they use to communicate the agent's intended uses, out-of-scope uses, evaluation results, demographic performance disparities, and explicitly prohibited applications?

**A.** A system card, because system cards document the full deployment context including the human oversight mechanism and incident response procedure.

**B.** A data provenance record, because EU AI Act High Risk systems are required to document the origin and transformation history of all data that influenced the agent.

**C.** A model card, because model cards answer the questions responsible deployment requires: intended uses, training task, underrepresented populations, demographic performance disparities, and out-of-scope uses.

**D.** A NIST AI RMF risk register, because the register catalogs risks by GOVERN/MAP/MEASURE/MANAGE function and documents the agent's performance profile.

---

**Feedback:**

**A** ❌ — Partially relevant but incorrect. The reading guide describes system cards as extending the model card concept "to the full system — documenting not just the model's properties but the deployment context, the human oversight mechanism, the incident response procedure, and the data provenance chain." The items listed in the question — intended uses, out-of-scope uses, evaluation results, demographic performance disparities — are model card contents, not the additional items that distinguish a system card. The question asks which artifact addresses those specific items.

**B** ❌ — Incorrect. Data provenance records "document the origin, transformation history, and quality assessment of every data source that influences the agent's behavior." They are data-focused records required for EU AI Act High Risk compliance. They do not document intended uses, evaluation results, or demographic performance disparities — those are model card contents.

**C** ✅ — Correct. The reading guide defines model cards (Mitchell et al., 2019) as answering "the questions that responsible deployment requires: What task was this model trained on? What populations are underrepresented in the training data? What demographic groups show performance disparities? What uses are explicitly out of scope?" This maps directly to the documentation items in the question: intended uses, evaluation results, demographic performance disparities, and out-of-scope uses. The reading guide also states that model cards directly inform "the governance section of the Comprehensive AI Agent System Proposal."

**D** ❌ — Incorrect. A NIST AI RMF risk register catalogs identified risks across the four RMF functions (GOVERN, MAP, MEASURE, MANAGE) with likelihood, impact, and mitigation entries. It is a risk management artifact, not a model documentation artifact. It does not communicate the model's intended uses, demographic performance disparities, or out-of-scope use prohibitions — those are model card contents.

---

**Question 5.5**

An AI governance consultant is advising a company that is deploying a customer service chatbot for a retail e-commerce platform. The chatbot answers questions about order status, return policies, and product availability. The consultant must determine the EU AI Act tier and the associated compliance obligations. According to the Chapter 5 reading guide's four-question classification process, which tier applies and what compliance obligation is triggered?

**A.** High Risk — the chatbot must undergo mandatory conformity assessment and be registered in the public EU database before deployment.

**B.** Unacceptable Risk — chatbots that automate customer interactions without explicit consent violate the prohibition on AI systems that exploit psychological vulnerabilities.

**C.** Limited Risk — the chatbot has a transparency obligation: it must disclose to users that they are interacting with an AI, not a human agent.

**D.** Minimal Risk — the chatbot operates in a non-consequential domain with no specific compliance obligations under the EU AI Act.

---

**Feedback:**

**A** ❌ — Incorrect. High Risk classification applies to AI systems in consequential domains: employment, education, credit, law enforcement, migration, and critical infrastructure. A retail e-commerce customer service chatbot answering questions about order status and return policies does not operate in any of these domains and does not produce decisions affecting individuals in the ways Articles 6–7 and Annex III describe. High Risk is a significant overcall for this use case.

**B** ❌ — Incorrect. The Unacceptable Risk tier covers systems that "pose an unacceptable threat to fundamental rights": social scoring, real-time biometric surveillance in public spaces, and systems that "exploit psychological vulnerabilities." A retail order-status chatbot does not meet any of these criteria. The reading guide's four-question classification process asks about decisions affecting individuals in protected domains and potential harm magnitude — a chatbot answering questions about return policies does not approach the threshold for prohibition.

**C** ✅ — Correct. The reading guide defines the Limited Risk tier as covering "AI systems with transparency obligations: chatbots must disclose that users are interacting with an AI; deepfake content must be labeled as AI-generated." Applying the four-question classification: (1) the agent answers factual questions about order status and policies; (2) it does not affect individuals in protected domains (employment, credit, education, law enforcement, health); (3) there is no high-stakes autonomous action; (4) harm magnitude of an incorrect order-status answer is low. This profile places the chatbot in the Limited Risk tier, triggering the transparency disclosure obligation.

**D** ❌ — Partially plausible but incorrect. Minimal Risk would apply if the chatbot had "no significant risk to rights or safety and requires no specific compliance actions." However, the reading guide specifies that chatbots fall under the Limited Risk tier and have a transparency obligation: disclosure that users are interacting with an AI. This is a specific compliance action — it is not "no specific obligations." Minimal Risk undercalls the applicable obligations for a chatbot application.

---


**Created: 08/13/2026** (C. Lizárraga)

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/From-Prototype-to-Production.png" width=900>

## Executive Summary

| THE CENTRAL QUESTION OF MODULE 5 |
| :-- |
| You have built agents that reason (Module 2), remember (Module 3), and collaborate (Module 4). Module 5 confronts the question that determines whether any of that work reaches real users: How do you take an AI agent system from a working prototype into a reliable, observable, and governable production deployment? The answer requires integrating production infrastructure engineering, rigorous multi-dimensional evaluation, systematic observability, and proactive regulatory compliance — not as sequential stages, but as co-designed properties of a single coherent system.

Module 5 is the capstone module of AI Automation and Agents. It synthesizes all prior learning —
reasoning architectures, memory systems, retrieval-augmented generation, multi-agent
orchestration — into the question of production deployment. The module's central argument,
grounded in Sculley et al. (2015) and Beyer et al. (2016), is that AI agent systems carry hidden
technical debt that only becomes visible under production conditions: configuration complexity,
data dependency fragility, feedback loop risks, and undeclared monitoring requirements.
Practitioners who treat deployment as an afterthought incur this debt in the most expensive
environment possible.

The technical and the ethical are not separate concerns to be handled
by different teams at different times. They are co-design requirements that must be addressed
simultaneously from the first architecture decision. A system designed without observability
cannot be audited. A system deployed without risk classification cannot be governed. A system
evaluated only on accuracy cannot demonstrate safety. The Comprehensive AI Agent System
Proposal — the Module 5 and course capstone — requires students to demonstrate this
integration across all five modules' learning.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module5-KeyContent-and-Skills.png" width=700>


## a. Chapter 1: From Hidden Debt to Production Readiness — The Sculley Framework

### i. Chapter 1 Lesson

The most important conceptual contribution of Module 5 is the insight, articulated by Sculley et al.
(2015), that machine learning systems — and by extension AI agent systems — carry forms of
technical debt that are invisible in prototype environments and catastrophically expensive to
address after production deployment. Sculley et al. identify five categories of hidden technical
debt: (1) entanglement, in which changing any component of an ML system unexpectedly affects
behavior across the system; (2) unstable data dependencies, in which upstream data changes
silently corrupt model behavior; (3) feedback loops, in which a deployed model's outputs influence
its future training inputs, creating drift; (4) configuration debt, in which the proliferation of
undocumented configuration parameters makes systems brittle and unreproducible; and (5)
undeclared consumers, in which downstream systems depend on model outputs without being
tracked, making safe updates impossible.

For AI agent systems, these debt categories manifest in characteristic ways. Entanglement
appears when a prompt change to one agent in a multi-agent pipeline unexpectedly alters the
behavior of downstream agents that depend on its output format. Unstable data dependencies
appear when a RAG pipeline's retrieved context degrades silently because the underlying vector
store was updated without revalidation. Feedback loops appear when an agent's outputs are used
to fine-tune subsequent model versions without explicit evaluation of the fine-tuning's effect on
task performance. Configuration debt appears when agent prompts, model selection parameters,
temperature settings, and tool configurations are scattered across multiple files with no versioning
discipline.

The practical implication — and the organizing principle of Module 5 — is that production
readiness is not a deployment concern. It is a design constraint that must be addressed from the
first architectural decision. Beyer et al. (2016) generalize this insight through the concept of Site
Reliability Engineering: the engineering discipline that applies software engineering methods to
infrastructure and operations problems. For AI agent systems, SRE principles translate into
explicit service level objectives (SLOs) for agent response time and accuracy, error budgets that
define the acceptable rate of agent failures, and toil reduction through automation of routine
operational tasks. Students who understand the Sculley framework and SRE principles before
beginning Unit 3's containerization lab will design observability into their infrastructure rather than
retrofitting it after deployment.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Sculley-Debt-Taxonomy.png" width=700>

### ii. Learning Resources

* Sculley, D., Holt, G., Golovin, D., Davydov, E., Phillips, T., Ebner, D., Chaudhary, V., Young, M., Crespo,
J.-F., & Dennison, D. (2015). [Hidden technical debt in machine learning systems](https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf). In Advances in
Neural Information Processing Systems (NIPS 2015) (Vol. 28). Curran Associates.

**Reading 1: Sculley, D., Holt, G., Golovin, D., Davydov, E., Phillips, T., Ebner, D., Chaudhary, V.,
Young, M., Crespo, J.-F., & Dennison, D. (2015). [Hidden technical debt in machine
learning systems](https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf)**. Advances in Neural Information Processing Systems, 28. 

*Scope: Read Sections 1–3: technical debt taxonomy, infrastructure dependencies, and feedback loops in ML
systems.* <br>
Reading Note: Sculley et al. (2015) identify the infrastructure and operational dependencies — data pipelines,
configuration management, monitoring, and serving infrastructure — that accumulate as hidden technical debt in
production ML systems. For each debt category described in Section 2, note whether your Module 3 or Module 4
agent implementations already exhibit that form of debt. This self-diagnostic directly feeds the infrastructure gap
identification in the Unit 1 self-check prompt.

### iii. Chapter 1 Quiz

***

## b. Chapter 2: Production Infrastructure Architecture — The Technical Substrate

### i. Chapter 1 Lesson

Modern AI agent services require a production infrastructure stack that is qualitatively different
from the development environments in which students have built agents during Modules 2–4. The
development environment — a local Python environment running a single agent process — has
none of the properties required for production: it does not scale horizontally, does not recover
automatically from failures, does not provide traffic routing or rate limiting, and does not expose
standardized health and metrics endpoints. Designing and deploying a production infrastructure
stack is the engineering competency that transforms an agent that works into an agent service
that can be trusted.

The production infrastructure for AI agent services comprises four layers. The containerization
layer, implemented with Docker, packages the agent application and its dependencies into a
portable, reproducible image that runs identically in any environment. Docker's key contributions
to production readiness are reproducibility (eliminating 'works on my machine' failures), isolation
(preventing dependency conflicts between services), and portability (enabling deployment across
cloud providers). The orchestration layer, implemented with Kubernetes (K8s), manages the
deployment, scaling, and health of containerized agent services at scale. Kubernetes provides
automatic horizontal pod autoscaling (HPA), which dynamically adjusts the number of running
agent instances based on CPU, memory, or custom metrics such as request queue depth; rolling
deployment updates that eliminate downtime during version changes; and automatic restart of
failed pods, ensuring service continuity without manual intervention.

The API gateway layer sits in front of the orchestrated agent services and provides traffic
management capabilities that the agent application itself should not implement: authentication
and authorization enforcement, rate limiting, request routing to the appropriate agent service
version, SSL termination, and observability integration (emitting request/response metrics that
feed into the observability stack). The autoscaling layer combines Kubernetes HPA with the API
gateway's traffic metrics to ensure that agent service capacity matches demand — scaling out
during peak loads and scaling in during low-demand periods to minimize infrastructure cost.
Students must be able to design all four layers in their capstone proposal and explain the
engineering rationale for each layer's configuration choices.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Production-Infrastructure-for-AI.png" width=700>

### ii. Learning Resources

* Beyer, B., Jones, C., Petoff, J., & Murphy, N. R. (2016). [Site reliability engineering: How Google runs
production systems](https://sre.google/sre-book/table-of-contents/). O'Reilly Media. 

**Reading 2: Beyer, B., Jones, C., Petoff, J., & Murphy, N. R. (2016). [Site reliability engineering: How
Google runs production systems](https://www.google.com/books/edition/Site_Reliability_Engineering/tYrPCwAAQBAJ?hl=en&gbpv=1&dq=Site+reliability+engineering:+How+Google+runs+production+systems.&pg=PT28&printsec=frontcover)**. O'Reilly Media. 

*Scope: Read Chapters 1–2 (SRE principles and production operations) and Chapter 6 (monitoring and alerting
frameworks).* <br>
Reading Note: The SRE framework introduces the Service Level Indicator (SLI) / Service Level Objective (SLO) /
Service Level Agreement (SLA) hierarchy that governs production monitoring. For an AI agent system, the SLI is
the actual measurement (e.g., p90 latency = 2.3 seconds); the SLO is the target threshold (e.g., p90 latency < 3
seconds); the SLA is the contractual commitment. This distinction is tested in the Unit 2 quiz and applied in the
observability report in Unit 3. Build a personal glossary of the six SRE terms you encounter most frequently — it is
your primary reference during the LangSmith instrumentation lab. 

**Video 1: [Deploying LLM Applications in Production](https://www.youtube.com/watch?v=IZabCqyBJLg) (~16 minutes)**

Source: LangChain Official YouTube Channel. This video covers containerization patterns for agent
deployments, LangSmith tracing setup, and production monitoring dashboards. Watch with your LangSmith
documentation open alongside — the video demonstrates the trace capture API you will use in Unit 3 Lab A. Note
specifically: (a) how LangSmith captures structured metadata at each invocation boundary; (b) what deployment
pattern (blue-green, canary, rolling) the presenter recommends for LLM applications with stochastic outputs; (c)
what the presenter identifies as the most operationally significant latency metric for production LLM systems (hint:
it is not mean latency).

### iii. Chapter 2 Quiz

***

## c. Chapter 3: Multi-Dimensional Evaluation — Beyond Accuracy

### i . Chapter 3 Lesson

The most consequential methodological insight of Module 5 is that no single metric is sufficient
for evaluating AI agent systems. Accuracy on a held-out task test set, the default evaluation
approach imported from supervised machine learning, captures only one dimension of agent
quality and systematically ignores dimensions that are critical for production deployment: cost
efficiency, latency under load, robustness to distribution shift, calibration, and safety. Liang et al.
(2022) establish this argument rigorously with the HELM (Holistic Evaluation of Language Models)
benchmark, which evaluates language models across 42 scenarios and 7 metric categories —
accuracy, calibration, robustness, fairness, bias, toxicity, and efficiency — demonstrating that
models that rank highly on accuracy often rank poorly on calibration or robustness, and that no
single model dominates across all dimensions.

For AI agent systems, multi-dimensional evaluation requires extending HELM's approach to
include agent-specific dimensions absent from static language model benchmarks. Tool use
accuracy measures whether the agent selects the correct tool for each sub-task and constructs
syntactically and semantically correct tool calls. Reasoning trace quality — evaluable using LLM-
as-judge methodology — measures whether the agent's reasoning steps are coherent, non-circular, and actually support the final output, or whether they are post-hoc rationalizations that
happen to produce correct answers. Task completion rate under adversarial inputs measures
robustness to prompt injection, ambiguous queries, and out-of-distribution inputs that are common
in real user interactions but absent from clean benchmark test sets.

LLM-as-judge methodology, in which a capable language model evaluates the outputs of the
agent under test, addresses the fundamental problem that many agent output dimensions —
reasoning quality, factual grounding, response coherence, instruction-following fidelity — cannot
be evaluated with reference-based metrics because there is no single correct answer. The LLM-as-judge approach requires careful prompt engineering of the judge model to elicit consistent,
calibrated evaluations; explicit criteria for each evaluated dimension; and validation of judge
consistency by comparing judge scores on a sample of human-labeled outputs. CI/CD pipeline
integration ensures that evaluation is not a one-time activity performed before initial deployment
but a continuous process: every code commit, prompt change, or model version update triggers
the full evaluation suite, and deployments that fail evaluation gates are automatically blocked.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Multi-DImensional-Evaluation-for-AIAgents.png" width=700>

### ii. Learning Resources

* Liang, P., Bommasani, R., Lee, T., Tsipras, D., Soylu, D., Yasunaga, M., Zhang, Y., Narayanan, D., Wu,
Y., Kumar, A., Newman, B., Yuan, B., Yan, B., Zhang, C., Cosgrove, C., Manning, C. D., Ré, C.,
Acosta-Navas, D., Hudson, D. A., … Koreeda, Y. (2022). [Holistic evaluation of language models](https://arxiv.org/pdf/2211.09110).
arXiv:2211.09110. 

**Reading 5: Liang, P., Bommasani, R., Lee, T., Tsipras, D., Soylu, D., Yasunaga, M., Zhang, Y.,
Narayanan, D., Wu, Y., Kumar, A., Newman, B., Bhat, B., Abbe, E., Finn, C., Hashimoto,
T., Henderson, P., Jurafsky, D., Khattab, O., Koreeda, Y., … Potts, C. (2022). [Holistic
evaluation of language models](https://arxiv.org/abs/2211.09110)**. arXiv:2211.09110. 

*Scope: Read Sections 1–3: evaluation philosophy, taxonomy of scenarios, and metrics framework.* <br>
Reading Note: HELM (Holistic Evaluation of Language Models, Liang et al., 2022) provides the benchmark
framework that operationalizes multi-dimensional evaluation. The key insight is that no single metric captures overall
system quality — HELM evaluates across scenarios (task types), metrics (accuracy, calibration, robustness,
fairness, efficiency), and models simultaneously. The five evaluation dimensions in LO 5.3 map directly to HELM's
metrics taxonomy. For each HELM scenario type described in Section 2, identify which of the five evaluation
dimensions it primarily tests — this mapping is the conceptual core of the Unit 2 quiz.

**Reading 6: Chang, Y., Wang, X., Wang, J., Wu, Y., Yang, L., Zhu, K., Chen, H., Yi, X., Wang, C.,
Wang, Y., Ye, W., Zhang, Y., Chang, Y., Yu, P. S., Yang, Q., & Xie, X. (2024). [A survey
on evaluation of large language models](https://dl.acm.org/doi/pdf/10.1145/3641289).** ACM Transactions on Intelligent Systems and
Technology, 15(3). 

*Scope: Read Section 2 (evaluation task taxonomy) and Section 4 (evaluation methodology and benchmark
limitations).* <br>
Reading Note: Chang et al. (2024) provide a comprehensive survey that contextualizes HELM within the broader
evaluation literature. Section 4's discussion of benchmark limitations is directly relevant to Unit 5's evaluative task:
you will be required to acknowledge one methodological limitation of the evaluation data you are given and explain
its implication for the confidence of your deployment recommendation. Read Section 4 before completing Unit 5
Part A.



***

## d. Chapter 4: Observability — The Diagnostic Layer of Production AI

### i. Chapter 4 Lesson

Observability is the property of a system that makes its internal states inferable from its external
outputs. In traditional software engineering, observability is provided by three signal types: logs
(discrete timestamped records of events), metrics (numeric measurements of system state over
time), and traces (records of a request's journey through all system components). For AI agent
systems, observability requires extending this classical framework to capture agent-specific
signals that do not exist in traditional software: the content and length of every prompt sent to the
language model, the model's reasoning trace and tool calls, inter-agent message exchanges in
multi-agent systems, token consumption per invocation, and the latency distribution across the
full agent reasoning chain.

LangSmith (LangChain, 2024) and LangFuse are the two primary observability platforms
designed specifically for LLM application observability. Both instrument agent code to capture the
full execution trace — prompt content, model response, tool calls, sub-agent invocations,
retrieved context, final output — and expose this data through dashboards that enable debugging
of individual failure cases and aggregated analysis of behavioral trends. LangSmith is tightly
integrated with the LangChain ecosystem and provides native support for LangGraph multi-agent
traces, making it the preferred observability tool for the frameworks used in Modules 2–4.
LangFuse is framework-agnostic, open-source, and supports self-hosting — relevant for
deployments where data sovereignty requirements prohibit sending prompt content to third-party
observability services.

OpenTelemetry (OTel) provides the standardized instrumentation layer that enables AI agent
traces to be exported to any compatible observability backend. OpenTelemetry's key contribution
is vendor neutrality: by instrumenting agent code with the OTel SDK rather than a proprietary
SDK, practitioners can route trace data to LangSmith, LangFuse, Prometheus, Grafana, Datadog,
or any other OTel-compatible backend without modifying application code. The practical
observability implementation for Module 5 requires students to configure trace export, define
custom span attributes for agent-specific signals (prompt tokens, completion tokens, tool name,
retrieval latency), and design an alert configuration that detects the four primary production failure
conditions: latency degradation above SLO threshold, error rate spike, token cost anomaly, and
retrieval quality degradation.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Capstone-Observability-Implementation.png" width=700>

### ii. Learning Resources

* National Institute of Standards and Technology. (2023). [Artificial intelligence risk management framework
(AI RMF 1.0) (NIST AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf). U.S. Department of Commerce.

**Reading 4: NIST. (2023). [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://doi.org/10.6028/NIST.AI.100-1)**. National
Institute of Standards and Technology.

*Scope: Read Core Framework sections: Govern, Map, Measure, and Manage functions and sub-categories.*<br>
Reading Note: The NIST AI RMF organizes risk management into four interdependent core functions: Govern
(establishing organizational accountability), Map (contextualizing and categorizing AI risks), Measure (analyzing
and assessing risk), and Manage (prioritizing and responding to risk). You will apply all four functions in Unit 4's risk
register construction. Familiarize yourself with at least two sub-categories within each function before proceeding
to Unit 4 — the risk register template references these sub-categories directly. The ethical grounding for the RMF's
risk taxonomy draws on foundational AI ethics scholarship including Floridi et al. (2018) and Jobin et al. (2019) on
AI governance principles.

### iii. Chapter 4 Quiz

***

## Chapter 5: Responsible AI — Regulatory Compliance and Governance Architecture

### i. Chapter 5 Lesson

The EU AI Act (2024) is the world's first comprehensive legal framework for AI systems and
establishes binding obligations that apply to any AI system deployed in or affecting individuals in
the European Union — regardless of where the developing organization is located. The Act
classifies AI systems into four risk tiers, each with distinct obligations. The Unacceptable Risk tier
prohibits AI systems that pose an unacceptable threat to fundamental rights: social scoring
systems, real-time biometric surveillance in public spaces (with narrow exceptions), and AI
systems that exploit psychological vulnerabilities. The High Risk tier encompasses AI systems
used in consequential domains including employment, education, credit, law enforcement,
migration, and critical infrastructure — and subjects these systems to mandatory conformity
assessments, technical documentation requirements, human oversight mechanisms, and
registration in a public EU database. The Limited Risk tier covers AI systems with transparency
obligations: chatbots must disclose that users are interacting with an AI; deepfake content must
be labeled as AI-generated. The Minimal Risk tier covers AI applications with no significant risk
to rights or safety and requires no specific compliance actions.

For AI agent systems, EU AI Act classification requires careful analysis of the system's actual
deployment context, not its technical architecture. An agent that processes employment
applications is High Risk regardless of its underlying architecture. An agent that provides
customer service on a non-consequential domain is Minimal Risk. The practical classification
process requires answering four questions: (1) What decisions or recommendations does the
agent produce? (2) Do those decisions affect individuals in protected domains (employment,
credit, education, law enforcement, health)? (3) What is the degree of human oversight over the
agent's outputs before they affect individuals? (4) What is the potential harm magnitude if the
agent produces a materially wrong output?

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AIAgents-Risk-Tiers.png" width=700>

The NIST AI Risk Management Framework (NIST AI RMF, 2023) provides a structured
methodology for identifying, assessing, and managing AI-specific risks in organizational contexts.
The RMF comprises four functions organized as a continuous cycle. GOVERN establishes
organizational policies, roles, and accountability structures for AI risk management — defining
who is responsible for risk decisions and what principles guide those decisions. MAP identifies
the AI system's intended uses, deployment context, and affected populations, and catalogs the
risks specific to that context. MEASURE develops the metrics, testing protocols, and evaluation
methodologies that produce evidence about the risk profile of the deployed system. MANAGE
implements risk treatments — mitigations, transfer mechanisms, and acceptance decisions —
based on the evidence produced by the MEASURE function and reviews their effectiveness on
an ongoing basis.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/NIST-AI-RMF.png" width=700>

Governance documentation translates risk assessment into accountable, auditable artifacts.
Mitchell et al. (2019) establish the model card as the standard format for communicating a model's
intended uses, limitations, evaluation results, and ethical considerations. Model cards answer the
questions that responsible deployment requires: What task was this model trained on? What
populations are underrepresented in the training data? What demographic groups show
performance disparities? What uses are explicitly out of scope? System cards extend the model
card concept to the full system — documenting not just the model's properties but the deployment
context, the human oversight mechanism, the incident response procedure, and the data
provenance chain that connects the system's outputs to their sources. Data provenance records
document the origin, transformation history, and quality assessment of every data source that
influences the agent's behavior — a requirement under the EU AI Act for High Risk systems and
a good practice for all systems.

### ii. Learning Resources

* European Parliament and Council of the European Union. (2024). [Regulation (EU) 2024/1689 of the
European Parliament and of the Council laying down harmonised rules on artificial intelligence
(Artificial Intelligence Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689). Official Journal of the European Union. 

* Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman, L., Hutchinson, B., Spitzer, E., Raji, I. D., &
Gebru, T. (2019). [Model cards for model reporting](https://dl.acm.org/doi/10.1145/3287560.3287596). In Proceedings of the Conference on
Fairness, Accountability, and Transparency (pp. 220–229). ACM.

**Reading 3: EU Parliament. (2024). [Regulation (EU) 2024/1689 laying down harmonised rules on
artificial intelligence (Artificial Intelligence Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng#enc_1)**. Official Journal of the European Union.

*Scope: Read Articles 5–7 (prohibited AI practices and high-risk AI classifications) and Annex III (high-risk use
cases).* <br>
Reading Note: The EU AI Act establishes a four-tier risk classification: unacceptable risk (prohibited), high risk (strict
compliance obligations), limited risk (transparency obligations), and minimal risk (no specific obligations). Articles
5–7 define these tiers. For the Unit 1 self-check, you will classify four AI agent applications — one per tier. The
single most common misclassification error is placing credit assessment, employment screening, and healthcare
diagnostic systems in 'limited risk' when Articles 6–7 and Annex III explicitly designate these as high-risk. The Annex
III use case list is your primary classification reference.

**Reading 7: Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman, L., Hutchinson, B., Spitzer, E.,
Raji, I. D., & Gebru, T. (2019). [Model cards for model reporting](https://dl.acm.org/doi/pdf/10.1145/3287560.3287596)**. Proceedings of the ACM Conference on Fairness, Accountability, and Transparency (FAccT '19), 220–229.

*Scope: Full paper: model card framework and documentation template.* <br>
Reading Note: Model Cards (Mitchell et al., 2019) are the primary documentation artifact for AI model transparency
and accountability. The model card framework directly informs the documentation artifacts section of the
Comprehensive AI Agent System Proposal (LO 5.9). As you read, draft a skeleton model card for the agent system
you built in Module 4 — this prototype becomes the documentation foundation for your capstone proposal's
governance section.

**Video 2: [AI Governance and the EU AI Act — What Developers Need to Know](https://www.youtube.com/watch?v=GELAXU9XReI) (~15 minutes)**

Source: AI governance practitioner series. This video provides a practitioner-oriented overview of the EU AI Act's
four-tier risk classification and the practical compliance obligations for developers building AI agent systems. Pay
attention to the presenter's discussion of which documentation artifacts the Act specifically requires for high-risk
systems — these requirements directly constrain the governance plan section of your Comprehensive Proposal.

***

Created: 05/15/2026. (C. Lizárraga)
Updated: 05/15/2026. (C. Lizárraga)
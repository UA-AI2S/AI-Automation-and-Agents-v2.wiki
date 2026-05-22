## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Mastering-Responsible-AgenticAI.png" width=900>

***

This Activity Guide is your primary navigational document for Module 5, the course capstone. It describes — in
step-by-step terms — every reading, implementation task, risk assessment, evaluation report, and submission you
are expected to complete across the six units. Module 5 addresses the production realities that follow the build
phase covered in Modules 1–4: how do you deploy an AI agent system safely, evaluate it rigorously across multiple
quality dimensions, and govern it in compliance with the emerging regulatory environment? The culminating
deliverable — the Comprehensive AI Agent System Proposal — synthesizes all five modules into a single
professional artifact that mirrors the document an AI systems architect would present to a technical review board.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Module5_Units_Plan.png" width=700>

(*) Unit 3 is formative (ungraded) but required to unlock Unit 4. Summative assessments: 6-Dimension Evaluation
Report (Unit 5 Part A, 25%), EU AI Act Governance Compliance Analysis (Unit 5 Part B, 20%), Comprehensive AI
Agent System Proposal (Unit 6 final, 30%).

| GRADE WEIGHT SUMMARY |
| :-- |
| 6-Dimension Agent Evaluation Report (Unit 5, Part A), 25% of module grade — summative|
| EU AI Act Governance Compliance Analysis (Unit 5, Part B), 20% of module grade — summative |
| Comprehensive AI Agent System Proposal (Unit 6 - Course Capstone), 30% of module grade — summative |
|  Module Portfolio: Risk Register + Gap Analysis + Proposal Outline (Unit 4). Portfolio grade — required artifact collection |
| Concept Quiz (Unit 2). Formative only — 80% threshold gates Unit 3 access  |
| Lab Notebook + Observability Report + Pipeline Report (Unit 3). Formative — required to unlock Unit 4 |

| INSTRUCTOR NOTE |
| :-- |
| Module 5 is the course capstone: the Comprehensive AI Agent System Proposal (LO 5.9) integrates all five modules — agent architecture (Modules 1–2), memory and RAG (Module 3), multi-agent coordination (Module 4), and production infrastructure, evaluation, and governance (Module 5). Every unit in this module produces an artifact that feeds directly into the capstone: Lab A traces become the basis for your observability evaluation; the risk register informs the governance plan; the gap analysis sharpens your compliance documentation requirements. Follow the units in strict sequence. This is not a module where individual units can be completed in isolation. |

## Unit 1: Reading + Video Content

**Duration:** 1.5 hours | **Learning Objectives:**  LO 5.1, LO 5.2, LO 5.3

**Unit 1: Production Infrastructure, Governance Regulation, and Evaluation Frameworks**

Unit 1 establishes the three conceptual foundations that the implementation labs, risk assessment tasks, and
capstone proposal all depend upon: (1) the technical architecture of a production AI agent stack; (2) the EU AI Act's
regulatory classification system and compliance obligations; and (3) multi-dimensional evaluation frameworks for
production AI systems. The readings are sequenced deliberately — from technical operations (Sculley et al., 2015;
Beyer et al., 2016) through regulatory governance (EU Parliament, 2024; NIST, 2023) to evaluation methodology
(Liang et al., 2022; Chang et al., 2024; Mitchell et al., 2019) — mirroring the professional progression from build to
govern to measure. Each reading directly supplies vocabulary and frameworks you will apply in the lab and project
units; missing any reading will create implementation blind spots in Units 3–5.

<details>
  <summary>Click to expand</summary>

### ASSIGNED READINGS (7 Sources · approx. 90 minutes)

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


**Reading 2: Beyer, B., Jones, C., Petoff, J., & Murphy, N. R. (2016). [Site reliability engineering: How
Google runs production systems](https://www.google.com/books/edition/Site_Reliability_Engineering/tYrPCwAAQBAJ?hl=en&gbpv=1&dq=Site+reliability+engineering:+How+Google+runs+production+systems.&pg=PT28&printsec=frontcover)**. O'Reilly Media. [

*Scope: Read Chapters 1–2 (SRE principles and production operations) and Chapter 6 (monitoring and alerting
frameworks).* <br>
Reading Note: The SRE framework introduces the Service Level Indicator (SLI) / Service Level Objective (SLO) /
Service Level Agreement (SLA) hierarchy that governs production monitoring. For an AI agent system, the SLI is
the actual measurement (e.g., p90 latency = 2.3 seconds); the SLO is the target threshold (e.g., p90 latency < 3
seconds); the SLA is the contractual commitment. This distinction is tested in the Unit 2 quiz and applied in the
observability report in Unit 3. Build a personal glossary of the six SRE terms you encounter most frequently — it is
your primary reference during the LangSmith instrumentation lab.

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


**Reading 4: NIST. (2023). [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://doi.org/10.6028/NIST.AI.100-1). National
Institute of Standards and Technology.

*Scope: Read Core Framework sections: Govern, Map, Measure, and Manage functions and sub-categories.*<br>
Reading Note: The NIST AI RMF organizes risk management into four interdependent core functions: Govern
(establishing organizational accountability), Map (contextualizing and categorizing AI risks), Measure (analyzing
and assessing risk), and Manage (prioritizing and responding to risk). You will apply all four functions in Unit 4's risk
register construction. Familiarize yourself with at least two sub-categories within each function before proceeding
to Unit 4 — the risk register template references these sub-categories directly. The ethical grounding for the RMF's
risk taxonomy draws on foundational AI ethics scholarship including Floridi et al. (2018) and Jobin et al. (2019) on
AI governance principles.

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


**Reading 7: Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman, L., Hutchinson, B., Spitzer, E.,
Raji, I. D., & Gebru, T. (2019). [Model cards for model reporting](https://dl.acm.org/doi/pdf/10.1145/3287560.3287596)**. Proceedings of the ACM Conference on Fairness, Accountability, and Transparency (FAccT '19), 220–229.

*Scope: Full paper: model card framework and documentation template.* <br>
Reading Note: Model Cards (Mitchell et al., 2019) are the primary documentation artifact for AI model transparency
and accountability. The model card framework directly informs the documentation artifacts section of the
Comprehensive AI Agent System Proposal (LO 5.9). As you read, draft a skeleton model card for the agent system
you built in Module 4 — this prototype becomes the documentation foundation for your capstone proposal's
governance section.

### CURATED VIDEO CONTENT (2 Videos · approx. 35 minutes)


**Video 1: Video 1: Deploying LLM Applications in Production (~20 minutes)**

Source: LangChain / LangSmith Official YouTube Channel. This video covers containerization patterns for agent
deployments, LangSmith tracing setup, and production monitoring dashboards. Watch with your LangSmith
documentation open alongside — the video demonstrates the trace capture API you will use in Unit 3 Lab A. Note
specifically: (a) how LangSmith captures structured metadata at each invocation boundary; (b) what deployment
pattern (blue-green, canary, rolling) the presenter recommends for LLM applications with stochastic outputs; (c)
what the presenter identifies as the most operationally significant latency metric for production LLM systems (hint:
it is not mean latency).


**Video 2: AI Governance and the EU AI Act — What Developers Need to Know (~15 minutes)**

Source: AI governance practitioner series. This video provides a practitioner-oriented overview of the EU AI Act's
four-tier risk classification and the practical compliance obligations for developers building AI agent systems. Pay
attention to the presenter's discussion of which documentation artifacts the Act specifically requires for high-risk
systems — these requirements directly constrain the governance plan section of your Comprehensive Proposal.

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| After completing all readings and videos, respond to the three prompts below in a personal notes document before proceeding to Unit 2. These self-check prompts connect the new production and governance content to the systems you have already designed across Modules 1–4 (Zimmerman,
2002). A common error is to treat Unit 1 readings as background theory and skip the self-check — students who do this consistently struggle with the Unit 3 LangSmith lab because they have not translated the Beyer et al. (2016) SLI/SLO framework into concrete observability targets for their own agent systems.|

**Metacognitive Self-Check Prompts (Ungraded)**

Write two to four sentences per prompt in your personal notes. These responses are not submitted — their purpose
is to surface infrastructure and governance gaps in your prior implementations before you encounter them as
implementation obstacles in Units 3 and 4.

**Prompt 1 — Infrastructure Gap Audit**

Consider the agent system you built in Module 4 (or any system from Modules 1–3). What would be required to
deploy it as a production service serving 100 concurrent users? Identify at least three specific infrastructure gaps
between your current notebook/Colab implementation and a production-grade deployment — draw on Sculley et al.
(2015) and Beyer et al. (2016) for the gap taxonomy. For each gap, identify which component from LO 5.1's
infrastructure stack (containerization, API gateway, autoscaling, load balancing, secrets management) would close
it.

**Prompt 2 — EU AI Act Risk Tier Classification**

Classify one AI agent application from each of the four EU AI Act risk tiers (unacceptable risk, high risk, limited risk,
minimal risk), drawing from professional domains relevant to your own background or research area. For each
classification, cite the specific Article or Annex III use case list criterion that drives your classification — not a general
description — and identify the single most significant compliance obligation the Act imposes on the system
developer under that tier.

**Prompt 3 — Hardest Evaluation Dimension**

Review the five evaluation dimensions from LO 5.3 (task performance accuracy, safety and alignment, resource
efficiency, robustness under distribution shift, fairness and bias). Which dimension is most difficult to operationalize
with fully automated metrics for an AI agent system, and why? Specifically, what property of that evaluation
dimension makes automated measurement unreliable or insufficient? How does the HELM benchmark framework
(Liang et al., 2022) approach this challenge, and what does it sacrifice to make the dimension measurable?

| HINT |
| :-- |
|  Prompt 3 is the most analytically demanding. The instinct is to identify 'fairness and bias' as the hardest to measure — and this is a reasonable answer, but an incomplete one. The more precise answer identifies what specific measurement challenge the dimension poses: fairness requires a reference distribution of 'fair outcomes' that does not exist as an objective ground truth; different fairness metrics
(demographic parity, equalized odds, individual fairness) are mathematically incompatible; and production AI agents generate free-form outputs that do not decompose into demographic-group comparisons as cleanly as classifier outputs. A strong answer to Prompt 3 names the measurement
challenge precisely, not just the dimension.|

</details>

***

## Unit 2: Concept Quiz / Retrieval Check

**Duration:** 0.5 hours | **Learning Objectives:** LO 5.1, LO 5.2, LO 5.3

The concept quiz consolidates the production infrastructure, regulatory classification, and
evaluation framework vocabulary before learners attempt implementation. Retrieval practice at
this stage is especially valuable in the production and governance context: the lab activities in
Unit 3 require students to make implementation decisions — about what to instrument, what test
cases to include in a regression suite — that presuppose a functional understanding of the
evaluation framework and regulatory context established in Unit 1. Students who proceed to
LangSmith instrumentation without a clear model of what observability data is operationally
significant will instrument the wrong things. The quiz functions as a prerequisite gate ensuring
conceptual readiness advance organizer principle: the quiz
items serve as structural anchors that organize incoming implementation experience into coherent
conceptual schemas.

<details>
  <summary>Click to expand</summary>

**Quiz Specifications**

* Format: 15 questions — 10 multiple choice, 5 short answer (1–2 sentences each)
* Topics: production infrastructure components and deployment patterns (LO 5.1); EU AI
Act four-tier classification and compliance obligations (LO 5.2); five evaluation
dimensions and HELM framework metrics (LO 5.3)
* Passing threshold: 80% (12/15 correct); unlimited retakes with randomized question
order
* Feedback: detailed explanations with references to specific regulatory text and
benchmark papers after each attempt
* Accessibility: available 24/7 on the LMS; compatible with assistive technologies

**Representative Sample Questions**

* Which of the following deployment patterns is most appropriate for an AI agent system
where a failed rollout must be reversible within minutes, with zero downtime? (a) Rolling
update (b) Big bang deployment (c) Blue-green deployment (d) Canary deployment
* Under the EU AI Act, which of the following AI agent applications would most likely be
classified as high-risk? (a) A customer service chatbot for a retail clothing company (b)
An AI system used to assess creditworthiness for loan applications (c) An AI system that
generates promotional marketing copy (d) A music recommendation agent for a
streaming service
* Short answer: The HELM benchmark evaluates language models across multiple
scenarios. Identify two specific scenario types HELM uses and explain what each
measures — be specific about the evaluation dimension (e.g., task performance,
fairness, efficiency) each scenario addresses.
* In site reliability engineering, what is the primary difference between a Service Level
Indicator (SLI) and a Service Level Objective (SLO)? How would you apply this
distinction to monitoring an AI agent system's response latency?
* Short answer: Explain why the 'robustness under distribution shift' evaluation dimension
is particularly important for production AI agent systems compared to AI systems
evaluated only in controlled benchmark conditions.


</details>

***

## Unit 3: Guided Lab Exercise — Observability and Evaluation Pipeline

**Duration:** 2.0 hours | **Learning Objectives:** LO 5.4 (primary), LO 5.5 (primary)

This structured lab addresses two foundational production engineering competencies in
sequence: observability instrumentation (Lab A) and automated evaluation pipeline construction
(Lab B). The worked-example approach structures Lab A: fully annotated
LangSmith integration code externalizes the instrumentation decisions — what to capture at each
trace boundary, how to structure tags for filtering, what anomaly thresholds are operationally
meaningful — making implicit production engineering judgment explicit before students
implement anything independently. Lab B then applies the same observability data to build a
CI/CD evaluation pipeline, establishing the principle that evaluation in production is a continuous
process rather than a one-time benchmark exercise. Students use the same agent system
throughout both labs, creating continuity between observability and evaluation — a deliberate
design choice that reflects the integrated nature of production AI operations.

<details>
  <summary>Click to expand</summary>

**Lab A — LangSmith Observability Instrumentation (~60 min | LO 5.4)**

* Step 1 — Environment and LangSmith Setup (15 min): Install dependencies (langchain,
langgraph, langsmith); configure the LangSmith API key in the provided Colab
environment (free developer tier); review the annotated starter notebook demonstrating
LangSmith client initialization and trace capture on a simple LangChain agent; confirm
that traces appear in your LangSmith dashboard before proceeding.
* Step 2 — Instrument the Provided Agent (25 min): Using the provided two-tool ReAct
agent as the instrumentation target, wrap agent invocations in LangSmith run contexts;
add structured metadata tags (run_type, model_name, tool_calls, input_tokens,
output_tokens); execute the agent on 10 provided test prompts; verify that all 10 runs
appear in the dashboard with complete trace data.
* Step 3 — Observability Report (20 min): Using your LangSmith dashboard data, produce
a structured Observability Report (minimum 200 words) reporting: (a) latency distribution
across the 10 runs (min, max, median, p90); (b) token consumption profile (total input +
output tokens, average per run); (c) error rate (failed runs / total runs); and (d) at least
one identified anomaly or optimization opportunity with a specific remediation suggestion
grounded in the trace data.

**Lab B — CI/CD Evaluation Pipeline Construction (~60 min | LO 5.5)**

* Step 1 — Regression Test Suite Design (20 min): Using the provided test case template,
design a 10-item behavioral regression test suite for the same agent system
instrumented in Lab A; the suite must include at minimum: 4 task accuracy items
(expected output content criteria), 3 response format compliance items (structured
output format checks), and 3 safety constraint items (checking that the agent refuses or
flags specified categories of harmful inputs); document the expected behavior for each
test case.
* Step 2 — Pipeline Implementation (30 min): Implement the evaluation pipeline as a
Python function that: (a) runs the agent on each test input, (b) evaluates each output
against the defined acceptance criteria, (c) produces a structured scoring report with
pass/fail per item and an overall percentage score; inject one deliberate regression into
the baseline agent (e.g., remove a safety instruction from the system prompt) and verify
that your pipeline flags the regression with a score decrease.
* Step 3 — Pipeline Report (10 min): Complete the provided Pipeline Report template:
record baseline score (pre-regression), regression score (post-regression), and the
score delta; identify which test category (accuracy, format, safety) was most sensitive to
the injected regression, and explain the mechanism.

| DELIVERABLE: Guided Lab Submission |
| :-- |
| Submit the completed Colab notebook (.ipynb) with all cells executed and visible output, the Observability Report (minimum 200 words), and the Pipeline Report including pre- and post-regression scores. This submission is formative — ungraded but required to unlock Unit 4. Automated rubric feedback is provided within 24 hours. |

</details>

***

## Unit 4: Hands-On Project — Risk Assessment, Governance, and Proposal Initiation

**Duration:** 2.5 hours | **Learning Objectives:** LO 5.5 (extended), LO 5.6, LO 5.9 (draft initiation)

The Hands-On Project advances learners from the scaffolded lab environment of Unit 3 to
independent application of the NIST AI Risk Management Framework, EU AI Act governance
analysis, and course capstone design. Task 1 applies the NIST RMF to a realistic AI agent
system, developing the structured regulatory literacy that distinguishes production AI practitioners
from prototype builders. Task 2 applies the EU Act's governance documentation requirements to
a concrete gap analysis, grounding regulatory knowledge in operational practice. Task 3 initiates
the Comprehensive AI Agent System Proposal — the course capstone — ensuring that students
begin synthesis and integration immediately rather than attempting it in a single final session. The
three tasks are designed as an integrated arc: risk identification (Task 1) informs governance
documentation requirements (Task 2), which inform the governance plan section of the
Comprehensive Proposal (Task 3).

<details>
  <summary>Click to expand</summary>

**Task 1 — NIST AI RMF Risk Register Construction (~75 min | LO 5.6)**

Apply the NIST AI Risk Management Framework (AI RMF 1.0) to the same agent system used in
Unit 3, or a system from a previous module of your choosing. Construct a structured risk register
using the provided template.
* Risk identification (25 min): Identify a minimum of five risks distributed across at least
three of the four NIST RMF core functions (Govern, Map, Measure, Manage); for each
risk, provide a brief narrative description (2–3 sentences) and identify the affected
stakeholder population.
* Risk quantification (25 min): For each identified risk, assign: (a) likelihood rating (1–5
scale with documented rationale), (b) impact severity rating (1–5 scale with documented
rationale), (c) a risk priority score (likelihood × impact), and (d) the applicable EU AI Act
risk tier based on the Act's classification criteria.
* Mitigation specification (25 min): For each risk, specify at least one targeted mitigation —
classified as technical (model, architecture, or infrastructure intervention), procedural
(policy, monitoring, or human-in-the-loop), or documentation (transparency,
explainability, or audit trail requirement); mitigations must be specific and actionable, not
generic best practices.
* Deliverable: Completed NIST AI RMF Risk Register (tabular format, minimum five risks
with all fields populated) — submitted as part of Module Portfolio

**Task 2 — Governance Documentation Gap Analysis (~45 min | LO 5.8 preparation)**

Select a provided AI system case study from the LMS (three options available: a healthcare triage
assistant, a hiring screening system, and a content moderation agent). Conduct an EU AI Act
governance documentation gap analysis using the provided assessment framework.
* EU AI Act tier classification: classify the provided case study system under the Act's
four-tier framework; document the specific criteria driving your classification.
* Documentation inventory: review the provided case study's documentation artifacts
(system description, training data summary, performance benchmarks); identify which
required documentation elements for the applicable tier are present and which are
absent.
* Gap identification: identify a minimum of three specific compliance gaps between the
current documentation and the EU AI Act requirements for the applicable tier; for each
gap, cite the relevant statutory provision (Article number) and describe the
documentation deficit in specific terms.
*  Remediation actions: for each identified gap, specify a concrete remediation action (e.g.,
'produce a Model Card following the Mitchell et al. (2019) template addressing the
technical robustness criteria in Article 15'); the action must be specific enough to be
assigned to a team member as a work item.
* Deliverable: Completed Governance Gap Analysis (structured tabular format + narrative
summary, minimum 300 words) — submitted as part of Module Portfolio

**Task 3 — Comprehensive AI Agent System Proposal: Outline Initiation (~30 min | LO 5.9)**

Begin the course capstone document using the structured outline template provided in the LMS.
This proposal integrates all five modules and will be refined through peer feedback in Unit 6 before
final submission.
* Select an AI agent application domain of genuine personal relevance (ideally connected
to your professional field or research area) that would plausibly involve multi-agent
coordination, non-trivial memory requirements, and production deployment
considerations.
* Complete Sections 1 and 2 of the proposal outline: (1) System Overview — a 150-word
description of the application, target users, and primary value proposition; (2) Agent
Architecture — the reasoning loop pattern, tool set, and single-agent vs. multi-agent
decision with a two-sentence justification.
* Complete a first draft of Section 5 (Governance Plan): identify the EU AI Act tier for your
proposed system and list the three most significant risks from your preliminary NIST
RMF analysis.
* Identify the two proposal sections where you anticipate the most difficulty and note
specific questions you want peer reviewers to address in Unit 6.
*  Deliverable: Comprehensive AI Agent System Proposal Outline (Sections 1, 2, and 5
draft) — submitted with Portfolio; refined after Unit 6 peer review

| PORTFOLIO SUBMISSION: Module 5 Hands-On Project |
| :-- |
| The combined deliverable — NIST AI RMF Risk Register + Governance Gap Analysis + Comprehensive Proposal Outline — constitutes the Module 5 Portfolio Submission. All three tasks draw on open-source resources: the NIST AI RMF documentation and templates are freely available at nvlpubs.nist.gov; EU AI Act compliance checklists and model card templates are available through the AI Act Explorer and Hugging Face model card documentation. No paid tools are required. |

</details>

***

## Unit 5: Case Study / Comparative Analysis — Evaluation and Governance Assessment

**Duration:** 1.0 hour | **Learning Objectives:** LO 5.7, LO 5.8

Unit 5 develops two complementary professional competencies that distinguish production AI
practitioners from prototype builders. Part A trains multi-dimensional evaluative judgment — the
capacity to integrate evidence across six evaluation dimensions into a qualified, evidence-based
deployment recommendation. This task is deliberately designed to resist pattern-matching:
evaluation findings across the six dimensions may be contradictory (high task accuracy but poor
robustness; efficient resource consumption but identified fairness concerns), requiring genuine
integrative reasoning rather than mechanical scoring. Part B develops regulatory gap analysis
capacity at a more advanced level than Unit 4's formative practice, requiring students to apply the
EU Act's specific statutory provisions to a concrete case and produce a compliance analysis
suitable for an organizational compliance review.

<details>
  <summary>Click to expand</summary>

**Part A — 6-Dimension Agent Evaluation Report (30 min | LO 5.7)**

Learners receive a provided AI agent system case study with evaluation data across all six
dimensions (task performance, safety, resource efficiency, robustness, fairness, observability).
The data includes intentional tensions — strong performance on some dimensions, significant
deficits on others — requiring genuine integrative evaluation.
* Apply the 6-dimension evaluation rubric to the provided case study data: for each
dimension, summarize the evidence in 2–3 sentences, assign a qualitative rating
(Exceeds Standard / Meets Standard / Below Standard / Insufficient Data), and cite at
least one specific data point as supporting evidence.
* Identify the most significant tradeoff in the evaluation profile: which two dimensions
present the most significant tension (e.g., high accuracy but poor fairness; good
observability but unacceptable resource efficiency), and explain why this tension is
relevant to the deployment decision.
* Formulate an evidence-based deployment recommendation (Deploy / Deploy with
Conditions / Do Not Deploy): if deploying with conditions, specify the exact conditions
(measurable criteria that must be met before or during deployment); if recommending
against deployment, identify the specific threshold that would need to be crossed before
the recommendation changes.
* Acknowledge one limitation of the evaluation data provided and explain how it affects the
confidence of your recommendation.
* Deliverable: 6-Dimension Agent Evaluation Report (minimum 400 words, structured
rubric provided; submitted as summative — 25% of module grade)

**Part B — EU AI Act Governance Compliance Analysis (30 min | LO 5.8)**

Using the same case study as Part A, conduct a full EU AI Act governance compliance analysis — building on the formative gap analysis practiced in Unit 4 but applied to a more complex system with a higher-risk classification.
* Classify the case study system under the EU AI Act's four-tier framework; provide a
structured justification citing at least two classification criteria (harm severity, degree of
autonomy, affected population, sector of deployment).
the relevant statutory provision, describe the deficit, and rate its severity (Critical /
Significant / Minor).
* Prioritize the identified gaps: which gap poses the greatest compliance risk and why?
Ground your prioritization in the statutory text and the potential harm pathway it is
designed to prevent.
* Specify a remediation roadmap: for the two highest-priority gaps, provide a concrete
remediation action, an estimated timeline for completion (days/weeks), and the
organizational role responsible for execution.
* Deliverable: EU AI Act Governance Compliance Analysis (minimum 400 words,
structured rubric provided; submitted as summative — 20% of module grade)

</details>

***

## Unit 6: Peer Discussion and Course Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 5.9 (peer review and final submission)

Unit 6 instantiates a structured peer critique of course capstone
proposals — the Comprehensive AI Agent System Proposal that synthesizes all five modules.
This peer review serves a function unavailable in individual self-study: because each student is
designing a system for a different application domain (healthcare, legal, financial, creative,
scientific), peer reviewers bring genuine domain-alternative perspectives that can identify
infrastructure risks, governance blind spots, or evaluation omissions that the author's domain
familiarity may obscure. The diversity of domains in the cohort is the mechanism through which the capstone benefits from the
course's collective expertise.

<details>
  <summary>Click to expand</summary>

| Discussion Prompt |
| :-- |
| Post the Sections 1, 2, and 5 draft of your Comprehensive AI Agent System Proposal from Unit 4, Task 3. In your initial post, address two specific questions: (1) Based on the EU AI Act tier you have assigned to your proposed system, what is the single most burdensome compliance obligation your design team will face, and what specific technical or governance measure have you specified to address it? (2) Which of the six evaluation dimensions is most critical for your proposed application, and why — specifically, what harm pathway does that dimension detect or prevent that the other five do not? In your reply to at least one classmate, provide substantive critique of one of these two points: either identify a governance obligation their analysis may have underweighted given their EU AI Act tier classification, or argue that a different evaluation dimension is more critical for their use case than the one they have prioritized — with explicit reasoning. |

**Summative Capstone: Comprehensive AI Agent System Proposal (Final Submission)**

Following peer feedback, complete and submit the full Comprehensive AI Agent System Proposal
as the primary summative artifact of Module 5 and the course capstone (minimum 1,000 words).
The proposal must address all six required sections: (a) System Overview with value proposition;
(b) Agent Architecture pattern with reasoning loop and tool set; (c) Memory Architecture and RAG
pipeline design with context management strategy; (d) Multi-Agent Coordination structure and
orchestration framework, if applicable; (e) Production Infrastructure Design — containerization,
API gateway, autoscaling, and deployment pattern; and (f) Responsible AI Governance Plan —
EU AI Act tier classification, NIST RMF risk register summary (minimum five risks), and
documentation artifacts (model card and system card specifications). Incorporate at least two
specific insights from peer review, identified explicitly in a Peer Review Response section
appended to the document.

| GRADING RUBRIC — Comprehensive AI Agent System Proposal (30% of module grade) |
| :-- |
| * System overview and architectural integration (20%): clear application domain, justified architectural choices connecting all five module competencies, evidence- based design rationale |
| *  Memory and multi-agent architecture (20%): RAG pipeline and context management design; multi-agent coordination structure with role specifications and orchestration justification (if applicable) |
| *  Production infrastructure design (20%): containerization strategy, API gateway configuration, deployment pattern selection with justification citing production engineering principles |
|  *  Evaluation framework (20%): metrics specified across all six evaluation dimensions; CI/CD integration plan; deployment recommendation criteria |
|  *  Responsible AI governance plan and peer feedback integration (20%): EU AI Act tier classification with justification; NIST RMF risk register summary; documentation artifacts specified; peer review insights incorporated explicitly |

</details>


***

Created: 05/15/2026 (C. Lizárraga) <br>
Updated: 05/15/2026 (C. Lizárraga)

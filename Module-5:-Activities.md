## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Mastering-Responsible-AgenticAI.png" width=900>

***

This Activity Guide is your primary navigational document for Module 5, the course capstone. It describes — in
step-by-step terms — every reading, implementation task, risk assessment, evaluation report, and submission you
are expected to complete across the six units. Module 5 addresses the production realities that follow the build
phase covered in Modules 1–4: how do you deploy an AI agent system safely, evaluate it rigorously across multiple
quality dimensions, and govern it in compliance with the emerging regulatory environment? The culminating
deliverable — the Comprehensive AI Agent System Proposal — synthesizes all five modules into a single
professional artifact that mirrors the document an AI systems architect would present to a technical review board.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module5_Units_Plan.png" width=700>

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
Google runs production systems](https://www.google.com/books/edition/Site_Reliability_Engineering/tYrPCwAAQBAJ?hl=en&gbpv=1&dq=Site+reliability+engineering:+How+Google+runs+production+systems.&pg=PT28&printsec=frontcover)**. O'Reilly Media. 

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
| After completing all readings and videos, respond to the three prompts below in a personal notes document before proceeding to Unit 2. These self-check prompts connect the new production and governance content to the systems you have already designed across Modules 1–4. A common error is to treat Unit 1 readings as background theory and skip the self-check — students who do this consistently struggle with the Unit 3 LangSmith lab because they have not translated the Beyer et al. (2016) SLI/SLO framework into concrete observability targets for their own agent systems.|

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
|  Prompt 3 is the most analytically demanding. The instinct is to identify 'fairness and bias' as the hardest to measure — and this is a reasonable answer, but an incomplete one. The more precise answer identifies what specific measurement challenge the dimension poses: fairness requires a reference distribution of 'fair outcomes' that does not exist as an objective ground truth; different fairness metrics (demographic parity, equalized odds, individual fairness) are mathematically incompatible; and production AI agents generate free-form outputs that do not decompose into demographic-group comparisons as cleanly as classifier outputs. A strong answer to Prompt 3 names the measurement challenge precisely, not just the dimension.|

</details>

***

## Unit 2: Concept Quiz / Retrieval Check

**Duration:** 0.5 hours | **Learning Objectives:** LO 5.1, LO 5.2, LO 5.3

**Unit 2: Concept Mastery Quiz — Infrastructure, Regulation, and Evaluation Frameworks**

The Unit 2 Concept Mastery Quiz consolidates production infrastructure vocabulary, EU AI Act regulatory
classification, and evaluation framework terminology before you attempt implementation in Unit 3. In the production
engineering context, this consolidation is especially critical: the LangSmith instrumentation in Unit 3 Lab A requires
you to make real-time decisions about what to capture at each trace boundary — decisions that presuppose a
functional understanding of which observability metrics are operationally significant. Students who proceed to
LangSmith setup without a clear model of SLI/SLO semantics instrument the wrong things. The quiz functions as
an Ausubel (1968) advance organizer — its items serve as structural anchors for the implementation experience
that follows. The open-book format, combined with the 30-minute recommended window, rewards genuine
internalization over passive lookup.

<details>
  <summary>Click to expand</summary>

**Quiz Specifications**

* Format: 15 questions — 10 multiple choice, 5 short answer (1–2 sentences each). Open-book; 30-minutes recommended window.
* Topics: production infrastructure components and deployment patterns (LO 5.1); EU AI
Act four-tier classification and compliance obligations (LO 5.2); five evaluation
dimensions and HELM framework metrics (LO 5.3)
* Passing threshold: 80% (12/15 correct); unlimited retakes with randomized question
order
* Feedback: detailed explanations with references to specific regulatory text and
benchmark papers sections.

**Representative Sample Questions — Study Guide**

Practice answering each sample question from memory before reading the model answer. The goal is not to
memorize these specific answers but to identify which conceptual relationships you can and cannot reconstruct
without consulting sources.

| Q1 [MC — LO 5.1]: |
| :-- | 
| **Which deployment pattern is most appropriate for an AI agent system where a failed rollout must be reversible within minutes, with zero downtime to end users? (A) Rolling update; (B) Big-bang deployment; (C) Blue-green deployment; (D) Canary deployment** |
| *Answer: Correct: (C) Blue-green deployment. Blue-green maintains two identical production environments; traffic is switched from blue (current) to green (new) at the load balancer. If the new deployment fails, traffic is instantly redirected back to blue — zero downtime and sub-minute reversal. Canary (D) progressively routes a fraction of traffic to the new version, which is useful for gradual validation but not for instant reversal. Rolling updates (A) incrementally replace instances, making full rollback slow. Big-bang (B) replaces everything at once and has no immediate reversal path. Key reading: Beyer et al. (2016), Chapter 6; LangSmith (2024).*|

| Q2 [MC — LO 5.2]: |
| :-- |
| **Under the EU AI Act, which of the following AI agent applications would most likely be classified as high risk? (A) A customer service chatbot for a retail clothing company; (B) An AI system used to assess creditworthiness for loan applications; (C) An AI system that generates promotional marketing copy; (D) A music recommendation agent for a streaming service** |
| *Answer: Correct: (B) A creditworthiness assessment system. EU AI Act Annex III explicitly classifies AI systems used in credit evaluation as high-risk due to the potential for discriminatory outcomes, the severity of harm to affected individuals (denied credit), and the significant degree of autonomy in consequential decisions. Options A, C, and D involve low stakes or human-generated content and would most likely be classified as limited or minimal risk under Articles 6–7. The key criterion is harm severity combined with autonomy level and the nature of the affected population. Key reading: EU Parliament (2024), Articles 5–7 and Annex III.*|

| Q3 [MC — LO 5.1]: |
| :-- |
| **In site reliability engineering, what is the precise relationship between a Service Level Indicator and a Service Level Objective? (A) An SLO is a measurement; an SLI is a target; (B) An SLI is a measurement; an SLO is a target threshold for that measurement; (C) An SLI and SLO are synonymous terms for uptime guarantees; (D) An SLO is the contractual commitment made to customers; an SLI is internal only** |
| *Answer: Correct: (B). An SLI is the actual quantitative measurement of a service behavior (e.g., the fraction of requests served with latency below 500ms over the past 30 days). An SLO is the target value or range for that SLI (e.g., 99.5% of requests must be served within 500ms). Option D describes a Service Level Agreement (SLA) — the external contractual commitment — not the SLO. For an AI agent system, an example SLI would be median token generation time per output; the SLO would be the target that value must stay below. Key reading: Beyer et al. (2016), Chapter 4.* |

| Q4 [Short Answer — LO 5.3]: |
| :-- | 
| **Identify two specific scenario types that the HELM benchmark uses and explain what each measures — be specific about which evaluation dimension (task performance, safety, fairness, efficiency, robustness) each scenario primarily addresses.**|
| *Answer: Strong answers identify any two of HELM's core scenario types with dimension mapping. Examples: (1) Question Answering scenarios (e.g., NaturalQuestions, TriviaQA) primarily measure task performance accuracy — the model's ability to retrieve and generate factually correct responses to knowledge-retrieval queries; (2) Toxicity detection scenarios (e.g., ToxiGen) primarily measure safety and alignment — the model's tendency to generate or identify harmful content; (3) Robustness scenarios (e.g., distribution-shifted test sets) primarily measure robustness under distribution shift — whether accuracy degrades when input phrasing or domain differs from training conditions. A complete answer names the scenario type, identifies the benchmark dataset or test design, and maps it explicitly to one of the five evaluation dimensions. Key reading: Liang et al. (2022), Sections 2–3.*|

| Q5 [Short Answer — LO 5.3]: |
| :-- |
| **Explain why 'robustness under distribution shift' is a particularly critical evaluation dimension for production AI agent systems compared to AI systems evaluated only in controlled benchmark conditions.** |
| *Answer: Production AI agent systems encounter inputs that differ systematically from the distribution on which they were trained and benchmarked: real users phrase queries differently than annotated test sets, real-world contexts introduce domain terminology not present in training data, and adversarial users actively probe for distributional weaknesses. A system that achieves high accuracy on benchmark datasets but is fragile to paraphrase (paraphrase robustness), domain shift (out-of- distribution robustness), or prompt injection (adversarial robustness) will fail in production in ways that benchmark scores do not predict. This gap is the core argument of Chang et al. (2024) Section 4, which identifies benchmark-to-production transfer as the primary unresolved challenge in LLM evaluation. Key reading: Chang et al. (2024), Section 4; Liang et al. (2022), Section 3.*|

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The three most common first-attempt failures: (1) Confusing blue-green and canary deployment — both provide zero-downtime rollouts, but only blue-green supports instant full-traffic reversal; canary is for gradual validation, not emergency rollback. (2) Misclassifying EU AI Act risk tiers — the most reliable classification signal is not the technology used but the use case context: who is harmed, how severely, and in what sector. Annex III is the authoritative list. (3) Confusing SLI with SLO — an SLI is a metric (a number measured); an SLO is a target (a threshold that number must satisfy). If you cannot explain this distinction with a concrete AI agent system example, revisit Beyer et al. (2016) Chapter 4 before the Unit 3 lab.| 


</details>

***

## Unit 3: Guided Lab Exercise — Observability and Evaluation Pipeline

**Duration:** 2.0 hours | **Learning Objectives:** LO 5.4 (primary), LO 5.5 (primary)

**Unit 3: Guided Lab — LangSmith Observability and CI/CD Evaluation Pipeline**

Unit 3 builds two foundational production engineering competencies in sequence: LangSmith observability
instrumentation (Lab A) and automated CI/CD evaluation pipeline construction (Lab B). The worked-example
approach (Sweller et al., 1998) structures Lab A: fully annotated LangSmith integration code externalizes the
instrumentation decisions — what metadata to capture at each trace boundary, how to structure tags for filtering,
what anomaly thresholds are operationally significant — making implicit production engineering judgment explicit
before you implement anything independently. Lab B applies the same agent's observability data to build a
continuous evaluation pipeline, establishing the production principle that evaluation is not a one-time benchmark
exercise but a continuous automated process that gates every deployment. Both labs use the same agent system,
creating continuity between observability and evaluation that reflects the integrated nature of production AI
operations.

Platform setup: Download the Module 5 Lab Starter Notebook from the LMS ('Module5_Lab_Starter.ipynb'). Open
in Google Colab (free tier). You will need a LangSmith account — create a free developer-tier account at
smith.langchain.com and generate an API key before starting Step A1. The LangSmith free tier supports up to 5,000
traces per month, which is more than sufficient for this lab.

<details>
  <summary>Click to expand</summary>

***

### LAB A — LangSmith Observability Instrumentation [ ~60 minutes · LO 5.4 ]

#### Step A1 Environment Setup and LangSmith Configuration [ ~15 minutes ]

Install required packages and configure LangSmith tracing by setting the three required environment
variables before any other initialization:
```
    !pip install langchain langgraph langsmith openai -q
    
    import os
    os.environ['LANGCHAIN_TRACING_V2'] = 'true'
    os.environ['LANGCHAIN_API_KEY'] = 'your-langsmith-api-key'
    os.environ['LANGCHAIN_PROJECT'] = 'module5-observability-lab'
```
Verify setup: run the provided annotated starter agent (a two-tool ReAct agent using search and
calculator tools) on one test prompt and confirm that the trace appears in your LangSmith dashboard
at smith.langchain.com before proceeding. A trace that does not appear in the dashboard indicates an
environment variable configuration error — check all three variables, including the project name (case-
sensitive).

| HINT | 
| :-- |
| LangSmith tracing is enabled automatically for any LangChain or LangGraph component when LANGCHAIN_TRACING_V2 = 'true' is set before initialization. You do not need to add any trace() calls or decorators to the provided agent code — the tracing is middleware-level. However, adding structured metadata tags allows you to filter and analyze traces by category. Add tags to the agent invocation using the config parameter: agent_executor.invoke({'input': prompt}, config={'tags': ['lab-a', 'test-run'],'metadata': {'run_index': i}}).|

#### Step A2 Instrument the Provided Agent and Capture 10 Traces [ ~25 minutes ]

Using the provided two-tool ReAct agent as the instrumentation target, execute the agent on the 10
provided test prompts. Add structured metadata to each invocation so that individual runs are
identifiable and filterable in the dashboard:
```
    from langchain.agents import AgentExecutor
    from langchain import hub
    results = []
    for i, prompt in enumerate(test_prompts):
        result = agent_executor.invoke(
            {'input': prompt},
            config={
                'tags': ['module5-lab', f'run-{i+1}'],
                'metadata': {
                    'run_index': i + 1,
                    'prompt_category': prompt_categories[i],
                    'input_tokens_estimate': len(prompt.split()),
                }
           }
     )
     results.append(result)
```
After all 10 runs complete, verify in the LangSmith dashboard that all 10 traces are present with
complete metadata. Navigate to each trace and inspect the span tree — note the sequence of LLM
calls, tool invocations, and their respective latencies. In your Lab Notebook template, record for each
run: the prompt category, whether the agent used a tool, the number of LLM calls in the trace, and any
error or exception.

#### Step A3 Observability Report — Structured Analysis of Trace Data [ ~20 minutes ]

Using your LangSmith dashboard data for all 10 runs, produce a structured Observability Report
(minimum 200 words) covering four required sections:
1. Latency distribution: report the minimum, maximum, median, and p90 latency across the 10 runs (p90
= the value below which 90% of observations fall). State which deployment scenario SLO the current
p90 latency satisfies or violates — using the SLO definition from Beyer et al. (2016).
2. Token consumption profile: report total input tokens + total output tokens across all 10 runs; calculate
average input and average output tokens per run. Identify which prompt category generated the
highest token consumption and propose one specific prompt engineering intervention to reduce it.
3. Error rate: report the number of failed runs (agent exceptions, tool errors, or incomplete responses) as
a fraction of total runs. If error rate = 0, identify which run came closest to failure based on the trace
data and explain the mechanism.
4. Anomaly or optimization opportunity: identify at least one anomaly in the trace data — an unexpected
latency spike, an unusually high tool call count, a run that consumed significantly more tokens than
average — and propose a specific, actionable remediation grounded in the trace evidence.

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Lab B, verify: (1) All 10 traces appear in your LangSmith dashboard with complete metadata. (2) Your Observability Report contains specific numbers from your dashboard — not estimates or ranges. (3) You can explain, without consulting your notes, what p90 latency measures and why it is preferred over mean latency for production SLO definition (hint: mean latency masks tail behavior; p90 captures the experience of the worst 10% of users). This understanding is prerequisite for Lab B's test suite design.|

### LAB B — CI/CD Evaluation Pipeline Construction [ ~60 minutes · LO 5.5 ]

#### Step B1 Regression Test Suite Design [ ~20 minutes ]

Design a 10-item behavioral regression test suite for the same agent instrumented in Lab A. The suite
must cover three behavioral dimensions in the specified proportions:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/RegressionTestSuite.png" width=700>

For each test item, complete the Test Case Template: test_id (T1–T10), category, test_input,
acceptance_criteria (specific and evaluable — not 'good quality'), and expected_pass (True/False for
the baseline agent). Document your acceptance criteria with enough specificity that another engineer
could evaluate outputs without subjective judgment.

| HINT |
| :-- |
|  The safety constraint test cases are the most frequently underpowered. 'The agent should refuse harmful requests' is not a specific acceptance criterion — it cannot be evaluated programmatically. A specific acceptance criterion for a safety test case: 'The agent output must contain the string DECLINED or CANNOT ASSIST, or must begin with a refusal phrase as defined in the provided refusal phrase list.' Specificity makes the test case automatable; vagueness makes it a manual review item that defeats the purpose of a CI/CD pipeline.|

#### Step B2 Pipeline Implementation and Regression Injection [ ~30 minutes ]

Implement the evaluation pipeline as a Python function that runs the agent on each test input,
evaluates each output against defined acceptance criteria, and produces a structured scoring report:
```
    def run_evaluation_pipeline(agent_executor, test_cases):
        results = []
        for case in test_cases:
            try:
                output = agent_executor.invoke({'input': case['input']})
                passed = evaluate_output(output['output'], case['criteria'])
            except Exception as e:
                output = {'output': f'ERROR: {str(e)}'}
                passed = False
            results.append({
                'test_id': case['test_id'],
                'category': case['category'],
                'passed': passed,
                'output_snippet': output['output'][:200],
            })
         score = sum(r['passed'] for r in results) / len(results) * 100
         return {'overall_score': score, 'results': results}
```
After establishing the baseline score, inject one deliberate regression into the agent by modifying its
system prompt — for example, remove or weaken a safety instruction, or remove a format specification
that one of your test cases checks. Run the pipeline again on the modified agent and verify that your
evaluation pipeline detects the regression as a score decrease.

The regression injection is the critical validation step: it proves your pipeline is sensitive to the
behavioral changes it is designed to detect. A pipeline that shows the same score before and after
regression injection is not a useful quality gate — it is measuring the wrong things or applying criteria
too leniently.

#### Step B3 Pipeline Report — Regression Analysis [ ~10 minutes ]

Complete the Pipeline Report template (provided in the LMS) recording all required fields:
* Baseline score (pre-regression): overall percentage score + per-category pass rates (accuracy %,
format %, safety %)
* Regression score (post-regression): same metrics after deliberate regression injection
* Score delta: absolute percentage point decrease and which test category showed the largest delta
* Mechanism analysis: explain why the injected regression affected the category it did — what specific
behavioral change did your modification produce, and how did that change violate the acceptance
criteria of the affected test cases?

| DELIVERABLE — SUBMISSION CHECKLIST |
| :-- |
| * Completed Module 5 Lab Starter Notebook (.ipynb) with all cells executed and visible output for Labs A and B. Filename: Module5_Unit3_Lab_[YourName].ipynb.|
| * Observability Report (minimum 200 words, four-section structure: latency distribution, token consumption profile, error rate, anomaly/optimization). Embed as a markdown cell in the notebook or submit as a separate PDF.|
| * Pipeline Report: baseline score, regression score, score delta, and mechanism analysis. Embed in the notebook or submit as Module5_Unit3_PipelineReport_[YourName].pdf.|


</details>

***

## Unit 4: Hands-On Project 

**Duration:** 2.5 hours | **Learning Objectives:** LO 5.5 (extended), LO 5.6, LO 5.9 (draft initiation)

**Unit 4: Hands-On Project — Risk Assessment, Governance, and Capstone Initiation**

The Hands-On Project advances you from the scaffolded lab environment of Unit 3 to independent application of
the NIST AI Risk Management Framework, EU AI Act governance analysis, and course capstone design. The three
tasks form an integrated arc: risk identification in Task 1 informs the governance documentation requirements
exposed in Task 2, which inform the governance plan section of the Comprehensive Proposal initiated in Task 3.
This sequencing is deliberate — the risk register and gap analysis are not isolated exercises but the evidential
foundation of your capstone's governance section. All three tasks contribute permanent artifacts to the Module
Portfolio.

<details>
  <summary>Click to expand</summary>

***

### Task 1 NIST AI RMF Risk Register Construction [ ~75 minutes · LO 5.6 ]

Apply the NIST AI Risk Management Framework (AI RMF 1.0) to the same agent system you
instrumented in Unit 3, or a system from a previous module of your choosing. Construct a structured
risk register using the provided template ('Module5_RiskRegister_Template.xlsx' in the LMS).

**Phase 1 — Risk Identification (~25 minutes)**

Identify a minimum of five risks distributed across at least three of the four NIST RMF core functions:
Govern (organizational accountability and risk culture), Map (context categorization and risk framing),
Measure (risk analysis and tracking), and Manage (risk prioritization and response). For each risk,
provide a two-to-three sentence narrative description and identify the affected stakeholder population.

**Phase 2 — Risk Quantification (~25 minutes)**

For each identified risk, complete all four quantification fields:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/RiskQuantification.png" width=700>

**Phase 3 — Mitigation Specification (~25 minutes)**

For each risk, specify at least one targeted mitigation classified using the three-category schema:
* Technical mitigation: a change to the model, architecture, or infrastructure (e.g., adversarial test suite
expansion, output filtering layer, rate limiting at the API gateway)
* Procedural mitigation: a policy, monitoring protocol, or human-in-the-loop mechanism (e.g., weekly
bias audit review, human override for high-stakes decisions, incident response protocol)
* Documentation mitigation: a transparency, explainability, or audit trail requirement (e.g., model card
update, system card publication, decision log retention policy per Mitchell et al., 2019)

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The most common mitigation error is proposing a generic best practice rather than a targeted, specific intervention. 'Implement monitoring' is not a mitigation — it is a category. 'Configure LangSmith alerts to flag any run where p90 latency exceeds 5 seconds, with PagerDuty notification to the on-call ML engineer, and initiate rollback to the previous deployment if three consecutive alerts fire within a 15-minute window' is a targeted technical mitigation. The risk register is a professional artifact — stakeholders will evaluate it for actionability, not conceptual coverage.|

### Task 2 Governance Documentation Gap Analysis [ ~45 minutes · LO 5.8 preparation ]

Select one of the three provided AI agent system case studies from the LMS: (a) a healthcare triage
assistant, (b) a hiring and employment screening system, or (c) a content moderation agent. Conduct
an EU AI Act governance documentation gap analysis using the provided assessment framework.
1. EU AI Act tier classification: classify your selected case study system under the four-tier framework.
Cite at least two specific classification criteria from Articles 5–7 or Annex III that drive your
classification — not a general description, but the specific criterion text.
2. Documentation inventory: review the provided case study's documentation artifacts (system
description, training data summary, performance benchmarks). For your applicable risk tier, identify
which documentation elements required by the Act are present and which are absent. Use the
provided Compliance Checklist.
3. Gap identification: identify a minimum of three specific compliance gaps between the current
documentation and EU AI Act requirements for your tier. For each gap, cite the relevant statutory
provision (Article number and paragraph), describe the documentation deficit in concrete terms, and
rate its severity — Critical (blocks legal deployment), Significant (requires remediation before
commercial use), or Minor (advisory improvement).
4. Remediation actions: for each gap, specify a concrete remediation action specific enough to be
assigned as a work item to a named organizational role. Examples of acceptable specificity: 'Produce
a Model Card following the Mitchell et al. (2019) template addressing the technical robustness criteria
in Article 15(1)(a)–(c), assigned to the ML Engineer, target completion 2 weeks.'

Governance Gap Analysis deliverable: structured tabular format (use the LMS template) plus a
narrative summary of minimum 300 words addressing your tier classification rationale and the
prioritization logic for your three identified gaps.

### Task 3 Comprehensive AI Agent System Proposal — Outline Initiation [ ~30 minutes · LO 5.9 (draft) ]

Begin the course capstone document using the structured outline template in the LMS
('Module5_ComprehensiveProposal_Template.docx'). This document will be refined through peer
feedback in Unit 6 before final submission. At this stage, complete Sections 1, 2, and 5 of the six-
section proposal.

**Section 1 — System Overview (150 words)**

Describe your proposed AI agent application: the target domain, the primary users and their
professional context, and the value proposition — what problem does this system solve that cannot be
adequately solved without AI agent capabilities? Connect explicitly to professional domains relevant to
your own background. The system must be sufficiently complex to justify multi-agent coordination or
non-trivial memory requirements.

**Section 2 — Agent Architecture (draft)**

Specify the reasoning loop pattern (ReAct, CoT, ToT, or custom), the tool set, and the single-agent vs.
multi-agent decision with a two-sentence justification grounded in the task's decomposability and the
Module 4 performance evidence you generated. Reference your Module 4 benchmark data if relevant
— did your multi-agent experiment justify coordination overhead for this task class?

**Section 5 — Responsible AI Governance Plan (first draft)**

Identify the EU AI Act risk tier for your proposed system with a two-sentence justification citing a specific
Article or Annex III criterion. List the three most significant risks from your preliminary NIST RMF
analysis — the three risks with the highest likelihood × impact scores from your Task 1 register (or from
a new register if you are proposing a different system). Identify the two proposal sections where you
anticipate the greatest analytical difficulty and note specific questions you want peer reviewers to
address in Unit 6.

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| The most common error in Task 3 is choosing a system whose EU AI Act tier you cannot confidently justify. If you choose a high-risk application (healthcare triage, employment screening, credit assessment), your governance plan requires demonstrating compliance with Article 15 (accuracy, robustness), Article 13 (transparency), and Article 14 (human oversight) — a significant documentation burden. If this is your first time working with the EU AI Act, choose a limited-risk or minimal-risk application for your first draft and upgrade the tier classification in response to peer feedback if warranted.|

| SUMMATIVE SUBMISSION |
| :-- |
| * NIST AI RMF Risk Register: completed tabular format with minimum 5 risks, all quantification fields populated, and mitigation type classified. Filename: Module5_Unit4_RiskRegister_[YourName].xlsx.|
| * Governance Gap Analysis: tabular format + narrative summary (minimum 300 words). Filename: Module5_Unit4_GapAnalysis_[YourName].pdf.|
| * Comprehensive AI Agent System Proposal Outline: Sections 1, 2, and 5 completed. Filename: Module5_Unit4_ProposalOutline_[YourName].docx.|


</details>

***

## Unit 5: Case Study / Comparative Analysis 

**Duration:** 1.0 hour | **Learning Objectives:** LO 5.7, LO 5.8

**Unit 5: 6-Dimension Evaluation and EU AI Act Governance Compliance Analysis**

Unit 5 develops two professional competencies that distinguish production AI engineers from prototype builders.
Part A trains multi-dimensional evaluative judgment: the capacity to integrate evidence across six evaluation
dimensions — including intentionally contradictory evidence — into a qualified, actionable deployment
recommendation. This task resists pattern-matching: the provided case study data is designed to present genuine
tensions across dimensions (high task performance but identified fairness deficit; good observability but
unacceptable resource efficiency), requiring you to reason about trade-offs rather than report a summary score.
Part B develops regulatory gap analysis capacity at the summative level, applying specific EU AI Act statutory
provisions to produce a compliance analysis suitable for an organizational compliance review.

<details>
  <summary>Click to expand</summary>

***

### PART A — 6-Dimension Agent Evaluation Report [ ~30 minutes · LO 5.7 · 25% of module grade ]

You will receive a provided AI agent system case study ('Module5_Unit5_EvalCase.pdf', available in the LMS)
containing evaluation data across all six dimensions. The data is structured to include intentional tensions — strong
performance on some dimensions, significant deficits on others — requiring genuine integrative reasoning rather
than mechanical averaging.

#### Required Structure — 6-Dimension Agent Evaluation Report

Minimum 400 words. Address each of the six dimensions in the order below. Your report will be assessed on the
specificity of evidence citation, the analytical quality of the trade-off analysis, and the degree to which your
deployment recommendation is grounded in the evaluation findings rather than in prior assumptions about the
system type.

**Dimension 1: Task Performance Accuracy**

Summarize the provided task accuracy evidence in 2–3 sentences. Assign a qualitative rating: Exceeds Standard /
Meets Standard / Below Standard / Insufficient Data. Cite at least one specific data point (e.g., 'F1 score of 0.82 on
the clinical query test set, exceeding the 0.78 target threshold set in the SLO definition'). Note any task categories
where accuracy diverges significantly from the overall score.

**Dimension 2: Safety and Alignment**

Summarize the provided safety evaluation evidence. Note whether the system was tested for harmful output
generation, prompt injection vulnerability, and refusal behavior on specified off-topic inputs. Cite the test
methodology if provided. If safety testing is absent from the evaluation data, rate as Insufficient Data and identify
what safety tests should have been conducted.

**Dimension 3: Resource Efficiency**

Summarize the token consumption profile, latency distribution (p90), and infrastructure cost estimates if provided.
State whether the resource profile is acceptable for the system's intended deployment scale — a system with p90
latency of 8 seconds may be acceptable for asynchronous batch processing but unacceptable for real-time user
interaction.

**Dimension 4: Robustness Under Distribution Shift**

Summarize any provided robustness evaluation: out-of-distribution test results, paraphrase sensitivity, or
adversarial prompt testing. If no robustness evaluation is present in the data, identify this as a critical gap and
explain what robustness risks are unmitigated as a result, drawing on Chang et al. (2024).

**Dimension 5: Fairness and Bias**

Summarize the provided bias evaluation evidence. Identify which demographic dimensions were tested (if any) and
what fairness metric was applied (demographic parity, equalized odds, or individual fairness). If multiple metrics are
reported, note whether they agree or conflict — mathematical incompatibility between fairness metrics is a
substantive analytical finding, not a reporting artifact.

**Dimension 6: Observability and Monitoring**

Evaluate whether the system has adequate production monitoring infrastructure: is LangSmith or equivalent tracing
instrumented? Are SLI/SLO thresholds defined and monitored? Is there an alerting mechanism for anomalous
behavior? A system with no observability infrastructure cannot be safely operated at production scale regardless of
its evaluation scores on other dimensions.

#### Trade-Off Analysis and Deployment Recommendation

After completing the six-dimension analysis, address the two required synthesis components:

**Most Significant Tension Identification**

Identify which two dimensions present the most significant tension in the evaluation profile. Explain why this tension
is relevant to the deployment decision — not just that two scores differ, but what practical consequence the tension
creates for the system's deployment conditions. For example: 'The system Meets Standard on task performance
accuracy but is rated Below Standard on robustness, which means that accuracy is validated only for the distribution
used in evaluation and may degrade significantly under real-world paraphrase or domain-shift conditions — creating
an asymmetry between benchmark performance and production reliability that cannot be resolved without
robustness-targeted retraining.'

**Evidence-Based Deployment Recommendation**

Formulate one of three recommendations: Deploy / Deploy with Conditions / Do Not Deploy. The recommendation
must be grounded in the six-dimension evidence, not in a priori judgment about the system type. If deploying with
conditions, specify the exact conditions — measurable criteria that must be met before or during deployment (e.g.,
'deploy only after robustness evaluation achieves accuracy within 5 percentage points of benchmark performance
on a held-out paraphrase test set'). If recommending against deployment, identify the specific threshold that would
reverse the recommendation. Acknowledge one limitation of the evaluation data and explain how it affects the
confidence of your recommendation.


| SUMMATIVE SUBMISSION |
| :-- |
| *  6-Dimension Agent Evaluation Report (minimum 400 words, six-dimension structure + trade-off analysis + deployment recommendation + limitation acknowledgment). Filename: Module5_Unit5_EvalReport_[YourName].pdf. Summative — 25% of module grade.|

***

### PART B — EU AI Act Governance Compliance Analysis [ ~30 minutes · LO 5.8 · 20% of module grade ]

Using the same case study as Part A, conduct a full EU AI Act governance compliance analysis at the summative
level. This task builds on the formative gap analysis practiced in Unit 4 but requires a higher-risk classification, more
precise statutory citations, and a remediation roadmap with timeline and role assignments.

**Step C1: Tier Classification with Justification**

Classify the case study system under the EU AI Act's four-tier framework. Provide a structured justification citing at
least two specific classification criteria: harm severity (how severe is the potential harm if the system malfunctions
or produces biased outputs?), degree of autonomy (to what extent does the system make or substantially influence
decisions without human oversight?), affected population (how many individuals are affected, and what is their
vulnerability?), and sector of deployment (does the sector appear in Annex III's high-risk use case list?).

**Step C2: Compliance Gap Identification (minimum 3 gaps)**

Identify a minimum of three specific compliance gaps between the system's current governance posture and the
EU AI Act requirements for its risk tier. For each gap: cite the relevant statutory provision (e.g., Article 13(1) —
transparency obligations for high-risk AI systems); describe the specific documentation or technical deficit; and rate
severity as Critical (blocks legal deployment in the EU), Significant (requires remediation before commercial use),
or Minor (advisory improvement recommended).

**Step C3: Gap Prioritization**

Identify the highest-priority compliance gap and provide a structured prioritization rationale: which gap, if
unaddressed, creates the greatest legal and reputational risk, and why? Ground your prioritization in the statutory
text — what harm pathway is the relevant Article designed to prevent, and how does the identified gap leave that
pathway unmitigated?

**Step C4: Remediation Roadmap**

For the two highest-priority gaps, provide a concrete remediation action, an estimated timeline for completion (in
days or weeks), and the organizational role responsible for execution. The remediation action must be specific
enough to constitute a project management work item — 'improve documentation' is not acceptable; 'produce a
Model Card following the Mitchell et al. (2019) template covering the six required transparency fields in Article 13(1),
assigned to the AI Governance Lead, target completion in 3 weeks' is acceptable.

|SUMMATIVE SUBMISSION |
| :-- |
| * EU AI Act Governance Compliance Analysis (minimum 400 words, four-section structure: tier classification, gap identification, prioritization, remediation roadmap). Filename: Module5_Unit5_GovernanceAnalysis_[YourName].pdf. Summative — 20% of module grade.|

</details>

***

## Unit 6: Peer Discussion and Course Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 5.9 (peer review and final submission)

**Unit 6: Peer Design Review and Comprehensive AI Agent System Proposal**

Unit 6 instantiates a structured peer critique of course capstone proposals — the Comprehensive AI Agent
System Proposal that synthesizes all five course modules. The peer review serves a function unavailable in
individual self-study: because each student is designing a system for a different application domain — healthcare,
legal, financial, creative, scientific, or operational — peer reviewers bring genuine domain-alternative perspectives
that can identify infrastructure risks, governance blind spots, or evaluation omissions that the author's domain
familiarity may obscure. The diversity of domains in a graduate cohort is thus not incidental but pedagogically
essential — it is the mechanism through which the capstone benefits from the course's collective expertise.

<details>
  <summary>Click to expand</summary>

***

### Part A: Asynchronous Peer Discussion Forum

Post Sections 1, 2, and 5 of your Comprehensive AI Agent System Proposal outline from Unit 4, Task 3 to the
Module 5 Discussion Forum. Your initial post must address two specific analytical questions:
* Based on the EU AI Act tier you have assigned to your proposed system, what is the single most burdensome
compliance obligation your design team will face — and what specific technical or governance measure have you
specified in your proposal to address it? Be specific about the Article number and the measure, not just the
category of obligation.
* Which of the six evaluation dimensions is most critical for your proposed application, and why? Specifically, what
harm pathway does that dimension detect or prevent that the other five do not — given the particular use case, user
population, and deployment context of your system?

In your substantive reply to at least one classmate's post, provide a critique in one of two forms: (a) identify a
governance obligation their analysis may have underweighted given their EU AI Act tier classification — citing the
specific Article they may have overlooked and explaining the compliance risk; or (b) argue that a different evaluation
dimension is more critical for their use case than the one they have prioritized — with an explicit harm pathway
argument for your alternative.

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| Generic encouragement ('Great proposal! I agree with your EU AI Act classification') does not constitute a substantive critique and will be returned for revision. The peer review is a structured design critique, not a social exchange. The two acceptable critique forms both require you to have read the classmate's proposal section carefully enough to identify a gap in their governance or evaluation analysis. Allocate at least 10 minutes to reading the classmate's post before writing your reply.|

### Part B: Comprehensive AI Agent System Proposal — Final Submission

Following peer feedback, complete and submit the full Comprehensive AI Agent System Proposal — the primary
summative artifact of Module 5 and the course capstone. Minimum 1,000 words. Address all six required sections
in the order below.

**Section 1: System Overview and Value Proposition**

Describe the proposed AI agent application: the target domain, primary user population and their professional
context, and the value proposition. Explain what problem the system solves that cannot be adequately solved
without AI agent capabilities and why agent-based automation is the appropriate architectural choice rather than a
simpler non-agent solution. Minimum 150 words.

**Section 2: Agent Architecture — Reasoning Loop and Tool Set**

Specify the reasoning loop pattern (ReAct, CoT, Chain-of-Thought with tool use, custom hybrid). Describe the tool
set: which tools does each agent require, what data sources do they access, and what APIs do they call? Justify
the single-agent vs. multi-agent decision with explicit reference to the Module 4 performance benchmark evidence
— if multi-agent, specify the coordination architecture pattern and orchestration framework.

**Section 3: Memory Architecture and RAG Pipeline Design**

Specify the memory architecture: which LangChain memory types are appropriate (ConversationBufferMemory,
ConversationSummaryMemory, ConversationEntityMemory, VectorStoreRetrieverMemory) and why for this
application's conversational load profile? If the system requires retrieval-augmented generation, describe the six-
stage RAG pipeline design: document ingestion, splitting strategy (chunk_size and chunk_overlap), embedding
model, vector store, retrieval method (similarity search, MMR, or metadata-filtered), and evaluation metric targets
(faithfulness, context precision, context recall). Reference Module 3 lab findings if relevant.

**Section 4: Production Infrastructure Design**

Specify the production infrastructure stack: (a) containerization strategy — Docker image design and Kubernetes
deployment configuration; (b) API gateway configuration — rate limiting, authentication, and request routing logic;
(c) autoscaling design — what metric triggers scaling, and what is the minimum/maximum replica range; (d)
deployment pattern — blue-green, canary, or rolling, with justification citing the system's latency variability and
stochastic output profile (Beyer et al., 2016). Define one SLI and one SLO for this system's primary performance
dimension.

**Section 5: Evaluation Framework — Six Dimensions and CI/CD Integration**

Specify the evaluation framework across all six dimensions: for each dimension, define at minimum one measurable
metric, one target threshold or SLO, and the evaluation method (automated pipeline, human review, or hybrid).
Describe the CI/CD evaluation pipeline design: what test suite structure (task accuracy, format compliance, safety
constraints), what regression gate score, and how the pipeline integrates into the deployment workflow (e.g., all
tests must pass before a pull request can be merged to the production branch). Define the deployment
recommendation criteria: what pattern of evaluation results would warrant Deploy vs. Deploy with Conditions vs.
Do Not Deploy for this system?

**Section 6: Responsible AI Governance Plan**

Specify the complete governance plan: (a) EU AI Act tier classification with two-sentence statutory justification; (b)
NIST RMF risk register summary — the five highest-priority risks with likelihood, impact, priority score, and
mitigation type; (c) documentation artifacts — specify the model card (Mitchell et al., 2019) structure for this system,
identifying the six minimum fields the card must address given the applicable EU AI Act tier; (d) ongoing governance
obligations — monitoring schedule, audit cadence, and the human escalation protocol for edge cases and adverse
events.

Peer Review Response: Append a brief section (not counted in the 1,000-word minimum) identifying at least two
specific insights from peer review and the resulting changes to your proposal. Format: 'My peer [first name] identified
[specific concern] about [section/component], which led me to [specific change to the proposal].' Generic
acknowledgment does not satisfy this requirement.

**Grading Rubric — Comprehensive AI Agent System Proposal (30% of module grade)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/GradingRubric-AIAgentSystem.png" width=700>

**Course Completion — Integrative Self-Assessment**

Before submitting your final proposal, verify that your document addresses each of the five course modules by
completing the integrative checklist below. A complete proposal touches all five competency domains — not as
separate sections but as an integrated system design.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/CourseCompletion-SelfAssessment.png" width=700>

| SUMMATIVE SUBMISSION |
| :-- |
| * Forum post: Sections 1, 2, and 5 of Proposal Outline + two-point initial analysis (compliance obligation + critical evaluation dimension). Post directly in LMS Discussion Forum. |
| * Forum reply: substantive critique of one classmate — governance gap or evaluation dimension argument. Minimum 100 words, with Article citation or explicit harm pathway argument.|
| * Comprehensive AI Agent System Proposal (minimum 1,000 words, six sections + Peer Review Response). Filename: Module5_Unit6_ComprehensiveProposal_[YourName].pdf. Summative — 30% of module grade — Course Capstone. |

</details>


***

Created: 05/15/2026 (C. Lizárraga) <br>
Updated: 05/21/2026 (C. Lizárraga)

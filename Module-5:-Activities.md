## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Mastering-Responsible-AgenticAI.png" width=900>


## a. Self-Check Prompts (Ungraded)

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've  learned. If you're unsure how to answer, revisit the relevant reading before continuing.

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


## b. Guided Lab Exercise — Observability and Evaluation Pipeline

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

***

## c. Hands-On Project 

The Hands-On Project advances you from the scaffolded lab environment of Unit 3 to independent application of
the NIST AI Risk Management Framework, EU AI Act governance analysis, and course capstone design. The three
tasks form an integrated arc: risk identification in Task 1 informs the governance documentation requirements
exposed in Task 2, which inform the governance plan section of the Comprehensive Proposal initiated in Task 3.
This sequencing is deliberate — the risk register and gap analysis are not isolated exercises but the evidential
foundation of your capstone's governance section. All three tasks contribute permanent artifacts to the Module
Portfolio.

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

## d. Peer Discussion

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

***

Created: 05/15/2026 (C. Lizárraga) <br>
Updated: 05/21/2026 (C. Lizárraga)

## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

**Time:** 8 hours

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/ResponsibleAgenticAIControl.png" width=900>

***

## Introduction

Agents that can autonomously read files, send emails, run code, and browse the web are genuinely powerful.
That power comes with commensurate responsibility. Module 5 is the capstone of this course, and its question is
not "what can agents do?" — you have answered that across four modules — but "what should agents be allowed
to do, under what conditions, with what oversight, and documented how?"

This module is grounded in published responsible AI frameworks that carry institutional and regulatory weight: the
NIST AI Risk Management Framework (AI RMF 1.0), the Anthropic Model Specification, and the EU AI Act risk
category taxonomy. These are the same documents referenced in enterprise AI governance reviews, IRB
protocols, and organizational AI use policies — and your ability to engage with them fluently is a professional
differentiator.

The capstone deliverable — a Responsible Deployment Policy for one of your course workflows — is a document
you can include in a professional portfolio and present to an employer, IT department, or institutional review
board. It synthesizes everything you have learned: the workflow you audited in Module 1, the permissions you
logged in Module 3, the framework you selected in Module 4, and the safety principles you encounter here.

***

## Topics Covered

* The agentic risk spectrum: low-stakes automation (file renaming) vs. high-stakes autonomous action
(sending emails, executing financial transactions)
* What are agentic sandboxes? How Cowork's isolated VM model limits blast radius — and how to apply the
same principle to any framework
* Permission models in practice: filesystem scoping, read-only vs. read-write, network access controls
* The principle of minimal authority: giving agents only the access they need — applied across Claude, n8n, LangChain, and CrewAI
* Human-in-the-loop design: where to require approval, where full automation is safe, and how to design approval checkpoints into agent workflows
* What can go wrong: a taxonomy of agentic AI failures — hallucination at scale, cascading tool errors, prompt injection, data exfiltration
* Prompt injection and adversarial inputs: what they are, how they work in agentic systems, and how to recognize them
* Privacy and data governance: what agent workflows should never touch — PII, credentials, regulated data, privileged communications
* Responsible AI frameworks: NIST AI RMF 1.0 (governance, map, measure, manage), EU AI Act risk categories, Anthropic's responsible scaling policy
* Institutional policies: how to present an AI automation proposal to your employer, IT department, or institutional review board
* Accountability: why "the AI did it" is never a complete answer — individual and organizational responsibility in agentic deployments

***

## Learning Objectives

| Tier I —  Units 1–2  (~2 Hours) |
| :-- |
| **LO 5.1:**  Define and describe the primary components of a production infrastructure stack for AI agent systems — containerization (Docker, Kubernetes), API gateway, autoscaling, load balancing, and secrets management — specifying the operational function of each component, the failure mode it mitigates, and the deployment pattern (blue-green, canary, rolling) best suited to AI agent workloads with their characteristic latency variability and stochastic output profiles. |
| **LO 5.2:**  Explain the EU AI Act's four-tier risk classification system — unacceptable risk, high risk, limited risk, and minimal risk — identifying the compliance obligations, prohibited practices, and documentation requirements associated with each tier, and classifying at least two representative AI agent system use cases per tier using the Act's criteria for harm severity, autonomy level, affected population, and sector of deployment. |
| **LO 5.3:** Identify and define the five primary dimensions of AI agent evaluation — task performance accuracy, safety and alignment, resource efficiency, robustness under distribution shift, and fairness and bias — specifying at least two measurable metrics per dimension and explaining how the HELM benchmark framework (Liang et al., 2022) operationalizes these dimensions for large language model evaluation in production contexts. |
| **Tier II — Units 3–4  (~4.5 Hours)** |
| **LO 5.4:** Instrument a provided AI agent system (minimum one LangGraph or LangChain agent) using LangSmith or LangFuse, capturing trace data for at minimum 10 execution runs; produce a structured Observability Report (minimum 200 words) that reports latency distribution, token consumption profile, error rate, and at least one identified anomaly or optimization opportunity grounded in the captured trace data. |
| **LO 5.5:** Design and implement a CI/CD evaluation pipeline for an AI agent system, comprising a minimum 10-item behavioral regression test suite (covering task accuracy, response format compliance, and safety constraint adherence), automated test execution logic, and a structured scoring report — demonstrating that the pipeline catches at least one deliberate regression injected into the provided baseline agent implementation. |
| **LO 5.6:** Construct a NIST AI Risk Management Framework risk register for a provided or self-designed AI agent system, identifying a minimum of five risks across the Govern, Map, Measure, and Manage function categories; for each risk, specify likelihood (1–5), impact severity (1–5), the applicable EU AI Act tier, and at least one targeted technical or governance mitigation — producing a register in tabular format suitable for organizational stakeholder review. |
|  **Tier III — Unit 5  (~1 Hour)** |
| **LO 5.7:** Produce a structured 6-Dimension Agent Evaluation Report for a provided or self-designed AI agent system, applying a rubric that addresses task performance accuracy, safety and alignment, resource efficiency, robustness under distribution shift, fairness and bias, and observability and monitoring; for each dimension, cite specific quantitative or qualitative evidence; formulate an evidence-based deployment recommendation (deploy / deploy with conditions / do not deploy) with explicit justification grounded in the evaluation findings. |
| **LO 5.8:** Conduct a governance documentation gap analysis for a provided AI agent system by comparing its current documentation artifacts against the EU AI Act's technical documentation requirements for the applicable risk tier; identify a minimum of three specific compliance gaps; for each gap, specify the relevant statutory provision, the documentation deficit, and a concrete remediation action — producing a structured gap analysis report suitable for presentation to an organizational compliance function. |
| **Tier IV — Units 4 and 6  (~0.5 Hour)** |
| **LO 5.9:** Design and document a Comprehensive AI Agent System Proposal (minimum 1,000 words) for an original AI agent application of the student's choosing, integrating learning from all five course modules. The proposal must address: (a) the agent architecture pattern and reasoning loop (Modules 1–2); (b) the memory architecture and RAG pipeline design, including context management strategy (Module 3); (c) the multi-agent coordination structure, role specifications, and orchestration framework, if applicable (Module 4); (d) the production infrastructure design — containerization, API gateway, autoscaling, and deployment pattern; (e) the evaluation framework — specifying metrics across all six evaluation dimensions and CI/CD integration; and (f) the responsible AI governance plan — including EU AI Act tier classification, NIST RMF risk register summary, and documentation artifacts. The proposal must constitute a document suitable for presentation to a technical review board in an organizational context. |



***

## HANDS-ON PROJECT

| Workflow Audit & Responsible Deployment Policy (Capstone) |
| :-- |
| Select one of the workflows you built in Modules 2, 3, or 4. Using the provided audit rubric, evaluate it across all five dimensions: (1) data sensitivity, (2) reversibility, (3) permissions, (4) human checkpoints, and (5) failure modes. |
| Then write a Responsible Deployment Policy for this workflow, using the template aligned to the NIST AI Risk Management Framework. The policy should be 1–2 pages and suitable for sharing with a manager, IT department, or institutional review board. |
| Submit both the completed audit rubric and the policy document. Participate in the asynchronous peer review by reviewing one classmate's policy and providing structured written feedback using the peer review rubric. |

***

## Curated References

* [NIST AI Risk Management Framework 1.0](https://www.nist.gov/itl/ai-risk-management-framework)
* [Claude's Constitution on Responsible AI Behavior](https://www.anthropic.com/constitution)
* [The European Union Artificial Intelligence Act](https://artificialintelligenceact.eu/)
* [OWASP 2025 Top 10 Risk & Mitigations for LLMs and Gen AI Apps](https://genai.owasp.org/llm-top-10/)
* [AI Incident Database](https://incidentdatabase.ai/)

***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 05/09/2026 (C. Lizárraga)

## Responsible Agentic AI: Trust, Control & Safe Deployment

**Time:** 8 hours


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

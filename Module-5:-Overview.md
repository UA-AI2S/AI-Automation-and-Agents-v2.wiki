## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

**Time:** 8 hours

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/ResponsibleAgenticAIControl.png" width=900>

***

## a. Introduction

Module 5 addresses what the previous four modules left out: every agent you built ran in a notebook, where you were
the only user and you were watching. Production is a different environment. Your agents will be slow sometimes,
expensive sometimes, and wrong sometimes — and unless you can measure which, you cannot fix any of it.

This module covers the three disciplines that close that gap. **Observability** shows you what your agent actually did,
step by step, instead of just what it returned. **Evaluation** tells you whether a change made things better or worse
across accuracy, cost, safety, and robustness — not just whether it still runs. **Governance** determines whether the
system should be deployed at all, using the frameworks that regulators and review boards actually apply: the EU AI
Act's risk tiers and the NIST AI Risk Management Framework.

You will instrument a research agent with LangSmith, read its traces, and run a controlled experiment comparing
configurations on the same tasks. The course capstone is the closing discussion, where you return to the agent system
you have been designing for your own domain or interest since Module 2, revise it with what you now know, and add
the oversight and evaluation plan it would need to be deployed responsibly.

***

## b. Topics Covered

* From prototype to production: hidden technical debt and the production infrastructure stack
* The agent framework landscape: provider-native SDKs, model-agnostic orchestrators, and specialized frameworks
* Multi-dimensional agent evaluation: the six dimensions, LLM-as-judge, and CI/CD quality gates
* Agent observability: traces, agent-specific signals, and instrumentation with LangSmith
* Responsible AI governance: EU AI Act risk tiers, NIST AI RMF, governance artifacts, and human-in-the-loop

***

## c. Learning Objectives

* **Explain** what changes between a prototype agent and a production deployment, and what each infrastructure layer solves
* **Select** an agent framework by matching provider, stack, and oversight constraints to its trade-offs
* **Evaluate** an agent across the six evaluation dimensions and identify where automated metrics fall short
* **Instrument** a LangGraph agent with LangSmith tracing and analyze latency, token, and error data from real traces
* **Classify** an agent system under the EU AI Act tiers and specify NIST AI RMF mitigations and oversight checkpoints

## d. Module 5 Checklist

| Chapter | Type | Primary LOs | Deliverable |
| :--: | :-- | :-- | :-- |
| **1** | From Prototype to Production — What Changes and Why | LO 1 | Chapter 1 Quiz |
| **2** | The Agent Framework Landscape — Choosing the Right Tool | LO 2 | Chapter 2 Quiz |
| **3** | Evaluating AI Agents — Beyond "Does It Work?" | LO 3 | Chapter 3 Quiz |
| **4** | Observability — Seeing Inside Your Running Agent | LO 4 | Chapter 4 Quiz |
| **5** | Responsible AI — Governance, Compliance, and Accountability | LO 5 | Chapter 5 Quiz |
| **Lab** | Guided Lab Exercise | LO 4 | Colab Notebook: Instrument a research agent with LangSmith + Observability Report |
| **Project** | Hands-On Project | LO 3, 4 | Comparative Observability Study: controlled experiment + deployment recommendation |
| **Discussion** | **Course Capstone:** Responsible Deployment Plan for your own agent system | LO 1–5 | Discussion Post + Peer Reply |


## e. Grade Weight Summary

| Grade Weight Summary |
| :-- |
| Chapter Quizzes (Units 1–5): 100% of module grade — 20% each |
| Capstone Discussion Post + Peer Reply: required for certificate — completion only, but this is where the whole course comes together, so give it and your classmates' posts real attention |

***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 08/19/2026 (M. Yung)

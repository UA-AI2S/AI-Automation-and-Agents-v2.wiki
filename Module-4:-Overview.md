## Building AI Agents: Multi-Agent Systems and Orchestration
**Time:** 8 hours


## a. Introduction

This module focuses on the design, implementation, and evaluation of multi-agent systems — architectures where
specialized AI agents collaborate on tasks no single agent could handle alone. You will implement multi-agent
workflows using LangGraph and either AutoGen or CrewAI through guided Jupyter Notebook labs on Google Colab,
a free, browser-based Python environment requiring no local installation.

The module's central question is not just how to build multi-agent systems, but whether to — and when. A key
theme throughout is that coordination overhead is real: additional latency, token costs, and engineering complexity
mean a well-designed single agent often outperforms a poorly designed multi-agent system. You will benchmark
both approaches on the same task and formulate an evidence-based recommendation grounded in your results.

The capstone is a Multi-Agent System Architecture Specification for a complex professional workflow of your
choosing, peer-reviewed before final submission.

***

## b. Topics Covered

* Multi-agent coordination architectures: hierarchical supervisor-worker, peer collaboration, role-based sequential pipeline, and market-mechanism allocation
* LangGraph implementation: state schema design, conditional routing logic, and structured execution logging
* Three-role agent pipeline design: Researcher, Analyst, and Critic with defined input-output interfaces
* Alternative framework implementation and comparison: AutoGen or CrewAI vs. LangGraph
* Coordination failure diagnosis: identifying task duplication, deadlock, contradictory output, and communication bottlenecks from execution logs

***

## c. Learning Objectives

* **Classify** the four coordination architectures and their failure modes
* **Implement** a LangGraph hierarchical agent system with routing and logging
* **Build** a three-role pipeline with defined input-output interfaces
* **Compare** LangGraph against AutoGen or CrewAI on implementation and observability
* **Diagnose** coordination failures and prescribe structural interventions

## d. Module 4 Checklist

| Chapter | Type | Time | Primary LOs | Deliverable |
| :--: | :-- | :-- | :-- | :-- |
| **1** | Why Multi-Agent Systems Exist | 0.5 hrs | LO 1 | Chapter 1 Quiz |
| **2** | The Four Coordination Architecture Patterns | 0.5 hrs | LO 1 | Chapter 2 Quiz |
| **3** | Orchestration Frameworks: LangGraph, AutoGen, and CrewAI | 0.75 hrs | LO 2, 4 | Chapter 3 Quiz |
| **4** | Coordination Failure Taxonomy | 0.5 hrs | LO 5 | Chapter 4 Quiz |
| **5** | Evidence-Based Benchmarking | 0.5 hrs | LO 4, 5 | Chapter 5 Quiz |
| **Lab** | Guided Lab Exercise | 2.0 hrs | LO 2, 3 | Colab Notebook + Role Specification + Execution Log |
| **Project** | Hands-On Project | 2.5 hrs | LO 3, 4 | Framework Comparison Report + Benchmark Table |
| **Discussion** | Peer Review & MAS Architecture Specification | 0.5 hrs | LO 5 | Discussion Post + Peer Reply + MAS Spec |



## e. Grade Weight Summary

| Grade Weight Summary |
| :-- |
| Chapter Quizzes (Units 1–5): 100% of module grade — 20% each |
| Discussion Post + Peer Reply (Unit 6): required for certificate — completion only, but please give meaningful responses to your fellow learners |


***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 05/09/2026 (C. Lizárraga)

# Briefing Document: Module 4 Learning Path — Building AI Agents

## 1. Executive Summary
The transition from instruction-based models to autonomous AI agents demands a paradigm shift in the engineering lifecycle. As established in the "Agent Quality" whitepaper, agentic quality is not a post-hoc testing phase but a foundational architectural pillar. This module moves beyond surface-level prompting to the structural orchestration of non-deterministic systems. By synthesizing reasoning, logic, and external tool interfaces, we transition from single-agent task execution to complex multi-agent coordination using Claude Code, LangGraph, and CrewAI. This architectural approach is a critical risk-mitigation strategy designed to manage the inherent unpredictability of autonomous software.

**Key Strategic Transitions:**
* **From Passive Prediction to Autonomous Agency:**  Engineering systems that independently plan and execute multi-step workflows rather than awaiting discrete human prompts.
* **From Deterministic Scripts to Structural Architectures:**  Recognizing that quality in non-deterministic agentic systems is managed through architectural intervention and state logic rather than prompt refinement.
* **From Monolithic Models to Multi-Agent Orchestration:**  Decomposing complex problems into distributed networks of specialized agents (e.g., Researcher, Writer, Critic) to optimize performance and context management.

## 2. Module 4 Specific Skills Alignment
The following table defines the targeted competencies for this module.
| Skill | Description |
| ------ | ------ |
| 4.1 Pattern Recognition & Selection |  Identify, classify, and justify multi-agent architectures (hierarchical, peer, pipeline, market) based on task decomposability and failure tolerance. |
| 4.2 Role Specialization & Interface Design |  Decompose complex tasks into specialized roles and specify robust input-output interfaces to minimize coordination overhead. |
| 4.3 Orchestration Framework Implementation |  Implement functional workflows in LangGraph, AutoGen, or CrewAI, demonstrating correct message passing and instrumentation with logging for observability. |
| 4.4 Coordination Failure Analysis |  Systematically identify and remediate failure modes (deadlock, duplication, bottlenecks) through structural architectural changes. |
| 4.5 System Performance Evaluation |  Design comparative evaluations between multi-agent systems and single-agent baselines, measuring accuracy, token consumption, and latency. |


## 3. Core Themes in Agentic Architecture

**3.1 Foundations of Agency and Quality**

We operate under the radical principle that agent quality is an architectural necessity. An agent is defined by the intersection of three components:  **Reasoning**  (the capacity to process complex queries),  **Logic**  (structured planning for goal achievement), and  **External Information**  (access to data through tools like MCP, API calls, or RAG pipelines). Because agents are inherently non-deterministic, quality must be "designed in" via the orchestration layer.

**3.2 Multi-Agent Coordination Patterns**

Effective coordination requires choosing a topology that matches the task structure. Each pattern possesses a unique rationale and inherent risks:
* **Hierarchical (Supervisor-Worker):**  A central supervisor agent decomposes tasks and delegates to specialists.
* **Characteristic Failure Mode:**   Coordination Deadlock.  This occurs when specialized agents await outputs that are never produced because the supervisor fails to resolve a mid-flow dependency.
* **Peer Collaboration Network:**  Agents interact as equals without centralized authority.
* **Characteristic Failure Mode:**   Communication Bottlenecks.  Throughput degrades due to excessive, non-prioritized inter-agent messaging.
* **Role-Based Sequential Pipeline:**  A fixed chain of specialized roles (e.g., Researcher → Writer → Analyst).
* **Characteristic Failure Mode:**   Contradictory Outputs.  Conflicts arise between steps because the linear sequence lacks a programmed resolution or feedback mechanism.
* **Market-Mechanism Allocation:**  Tasks are bid upon or allocated based on agent availability.
* **Characteristic Failure Mode:**   Task Duplication.  Multiple agents repeat the same sub-task because the architecture lacks a centralized state-tracking authority to manage task occupancy.

## 4. Technical Framework Deep-Dive: Orchestration Tools

**4.1 Track A: Claude Code (Agentic Coding & Automation)**

Claude Code is a specialized agentic tool for direct codebase interaction. It utilizes three primary  Permission Modes :
* **Ask:**  Requires human approval for every file edit or command.
* **Auto Accept:**  Enables autonomous execution for rapid iterations.
* **Plan:**  Directs Claude to outline a technical approach before implementation begins. Behavioral constraints are governed by CLAUDE.md, a project-root file containing standing instructions for coding standards and architectural preferences.

**4.2 Track B: Open-Source Frameworks**

We view the open-source ecosystem as a functional hierarchy:
* **LangChain:**  The foundational abstraction for ReAct loops and tool-calling; "Deep Agents" are specific, "batteries-included" implementations of LangChain agents.
* **LangGraph:**  The low-level orchestration runtime. It uses nodes, edges, and the  StateGraph API  to manage stateful, durable, and persistent workflows.
* **CrewAI:**  A high-level framework focusing on role-based specialization (Researcher, Writer, Critic) to achieve shared goals through collaborative "crews."
* **AutoGen:**  An event-driven framework built on the  Actor model , utilizing a  Topic and Subscription  model for asynchronous, distributed multi-agent communication.

## 5. Comparative Analysis: Performance, Cost, and Benchmarking

**5.1 Infrastructure Trade-offs**

Architectural decisions are driven by the trade-off between managed services and local sovereignty:
* **Direct API/Cloud Services:**  Utilizing OpenAI GPT-4o or Azure OpenAI offers high reasoning capabilities but introduces recurring per-token costs and external data exposure.
* **Local Implementation:**  Deploying  Llama-2-13B-chat-GPTQ  with a  FAISS  vector database allows for data maintenance within organizational boundaries on local GPU-powered infrastructure (e.g., Nvidia Titan V).

**5.2 Metric Analysis**

Research benchmarking OpenAI's APIs against local quantized models reveals critical operational constraints:
* **Token Constraints:**  Cloud APIs (e.g., GPT-3.5) are prone to "Error code: 400 exceeded token limit," potentially truncating analysis. Conversely, quantized models like Llama-2 do not impose processing restrictions on the number of tokens.
* **Cost Profiles:**  Cloud models require subscriptions and per-token fees, while local deployments operate at $0 marginal cost after initial hardware procurement.
* **Data Privacy:**  Local implementations ensure sensitive Data Privacy Policy (DPP) analysis remains behind private firewalls.

**5.3 Framework Selection Criteria**

Select a framework based on  task decomposability  and  coordination overhead . Multi-agent architectures are justified only when the task exceeds a single model's context window or requires specialized parallel reasoning; otherwise, a single ReAct agent is preferred to minimize complexity.

## 6. Experiential Learning: Failure Analysis and Remediation

**6.1 Diagnostic Protocols**
Systematic auditing of multi-agent logs focuses on four failure modes:  **Task Duplication**,  **Coordination Deadlock**,  **Contradictory Outputs**, and  **Communication Bottlenecks**.

**6.2 Remediation Strategy**

Pedagogical emphasis is placed on  **Structural Intervention**  over prompt changes. Remediation involves:
* **Modifying the State Schema** or **Edge Logic**  in LangGraph to resolve deadlocks.
* **Redefining Role Interfaces**  in CrewAI to clarify inter-agent communication and output requirements.
Adjusting the orchestration topology to eliminate bottlenecks.

## 7. The Hands-On Project: Multi-Agent Data Pipeline

**7.1 Track Options**

* **Claude Code Track:**  Build an automated pipeline for bulk data cleaning and report generation using  **Plan mode**  and `CLAUDE.md` instructions.
* **Open-Source Track:**  Implement a multi-agent system (Researcher/Writer) using  **CrewAI**  or  **LangGraph**. This track  requires   **Ollama**  as the LLM backend to achieve a $0 API cost profile.

**7.2 Multi-Agent System Architecture Specification**

Your final specification must be a documented checklist including:
* **Coordination Pattern:**  Justification of the selected topology.
* **Role-Set Interfaces:**  Defined protocols for agent communication.
* **Orchestration Rationale:**  Logic for framework selection (e.g., why LangGraph over CrewAI).
* **Structural Mitigations:**  Pre-planned interventions for anticipated failure modes.
* **Evaluation Protocol:**  Comparison against  single-agent baselines  to justify the architectural complexity.


***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/10/2026 (C. Lizárraga)


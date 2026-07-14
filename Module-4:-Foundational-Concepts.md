## Building AI Agents: Multi-Agent Systems and Orchestration

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI-Multi-Agent-Decision-Guide.png" width=900>

***

## Executive Summary

Module 4 introduces the most architecturally complex topic in the course: the design,
implementation, and evaluation of systems where multiple specialized AI agents collaborate
to solve problems that no single agent could handle effectively alone. The module's central
question — How do agents collaborate? — asks you to shift your analytical frame from
individual agent behavior (Modules 2 and 3) to emergent system behavior that arises from
structured interactions among agents with distinct roles, communication protocols, and
coordination logic. This shift is not merely technical; it is conceptual. Multi-agent systems
reflect how complex cognitive work is distributed in human organizations — a parallel
grounded in Hutchins's (1995) distributed cognition framework — and understanding this
parallel illuminates both why multi-agent architectures work and when they fail.

**Three critical takeaways define the module's contribution to your professional
development:**

* The most important judgment in multi-agent system design is not how to build it — it is
whether to build it at all. Multi-agent systems incur real coordination overhead: additional
latency from inter-agent communication, additional token costs from multiple LLM calls,
additional engineering complexity from state management and failure handling. A well-
designed single advanced ReAct agent frequently outperforms a poorly designed multi-agent system on tasks that do not require true parallelism, specialization, or scale
beyond the context window. The empirical benchmarking work in this module is
specifically designed to develop the discriminative judgment — grounded in measured
evidence, not intuition — of when orchestration adds value.
* Architecture selection drives coordination failure modes. The four coordination patterns — hierarchical supervisor-worker, peer collaboration, role-based sequential pipeline, and
market-mechanism allocation — are not stylistic choices. Each pattern makes structural
assumptions about task decomposability, interdependency, communication topology,
and failure tolerance. Selecting the wrong pattern for a task's actual structure produces
coordination failures that cannot be fixed by modifying agent prompts — they require architectural intervention. This module develops the pattern-recognition and failure-diagnosis competencies that make architectural selection principled rather than intuitive.
* Orchestration framework choice (LangGraph, AutoGen, CrewAI) is an engineering
decision with long-term maintenance implications, not a personal preference. Each
framework embodies specific assumptions about state management, agent
communication, and system observability. The multi-framework implementation exercise
in this module gives you direct experience of these differences — experience that cannot
be acquired from documentation alone — so that your framework recommendations in
professional practice are grounded in empirical comparison rather than marketing
materials.

***

## Conceptual Landscape

Module 4's source readings collectively establish five interconnected frameworks: why multi-agent
architectures exist and when they are justified (distributed cognition and coordination theory), the
four structural coordination patterns and their selection criteria, the three current orchestration
frameworks and their engineering trade-offs, the taxonomy of coordination failure modes and their
structural causes, and the evidence-based benchmarking methodology required to determine
when multi-agent systems genuinely outperform single-agent alternatives.


By the end of this module, you will have implemented hierarchical and role-based multi-agent
pipelines in LangGraph, compared AutoGen and CrewAI through hands-on implementation,
diagnosed coordination failures in a provided execution log, empirically compared multi-agent
versus single-agent performance on a shared task, and produced a Multi-Agent System
Architecture Specification for a complex professional workflow — the architectural foundation
that Module 5 will operationalize in production.

### Theme 1: Distributed Cognition — Why Multi-Agent Systems Exist

The theoretical foundation for multi-agent AI systems predates the LLM era by decades.
Wooldridge and Jennings's (1995) foundational taxonomy of multi-agent system properties —
autonomy, reactivity, pro-activeness, and social ability — provides the framework within which
modern LLM-based multi-agent systems are best understood. Stone and Veloso (2000) extend
this to a comprehensive survey of coordination mechanisms, communication protocols, and
learning in multi-agent environments. Hutchins's (1995) distributed cognition framework from
cognitive science provides a conceptual anchor: complex cognitive work in human organizations
is routinely distributed across individuals, artifacts, and environmental structures — no single
agent holds or processes all relevant information. LLM-based multi-agent systems operationalize
this insight computationally.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Multiagent-Architecture.png" width=700>

> [!NOTE]
> **THE OVER-ENGINEERING WARNING** <br>
> Guo et al. (2024), in a critical review of multi-agent systems for LLM-based task solving,
> document a persistent pattern: practitioners over-engineer with multi-agent architectures for
> tasks that a well-designed single advanced agent could handle more efficiently, more reliably,
> and at lower cost. The coordination overhead — additional latency from inter-agent
> communication, additional tokens from routing logic, additional engineering complexity from
> state management — is real and non-trivial. Module 4 explicitly develops the discriminative
> judgment to distinguish tasks that genuinely benefit from multi-agent architectures from tasks
> where the architecture adds complexity without adding value.


**References**

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The knowledge engineering review, 10(2), 115-152.
* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383.
* Hutchins, E. (1995). [Cognition in the Wild](https://www.ida.liu.se/~nilda08/CST-papers/Hutchins.pdf). MIT press.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680.

***

## Theme 2: The Four Coordination Architecture Patterns

Multi-agent coordination architectures are structural choices — they define how authority,
information, and tasks flow among agents. Each pattern makes specific assumptions about task
structure, interdependency, and failure tolerance. The wrong pattern for a given task structure
produces coordination failures that cannot be remediated by prompt engineering; they require
architectural redesign. The ability to match a task's structural properties to the appropriate
coordination pattern is the core competency of Skill 4.1.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Architecture-Pattern12.png" width=700>

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Architecture-Pattern34.png" width=700>


**References**

* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383.
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf). In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275).

***

## Theme 3: The Three Orchestration Frameworks — LangGraph, AutoGen, and CrewAI

Three orchestration frameworks dominate current LLM-based multi-agent development. Each
embodies specific design philosophies about state management, agent communication, and
system observability. The choice of framework is not merely a stylistic preference — it has real
implications for the maintainability, debuggability, and scalability of the resulting system. The
Module 4 framework comparison exercise gives you direct experience with at least two
frameworks so that your professional recommendations are empirically grounded.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Three-Orchestration-Frameworks.png" width=700>

Guo et al. (2024) provide a critical analysis of these frameworks, noting that their high-level
abstractions can obscure important coordination dynamics and make debugging difficult when
systems fail. They recommend that production deployments instrument multi-agent systems with
full execution logging — recording every agent invocation, every message passed, and every
state transition — before relying on these abstractions for reliability-sensitive tasks. This
recommendation directly motivates the structured logging requirement in LO 4.4 and 4.5.

**References**

* LangGraph Documentation — [Multi-Agent Architectures](https://www.langchain.com/blog/choosing-the-right-multi-agent-architecture) and [Multi-agent Supervisor](https://reference.langchain.com/python/langgraph-supervisor);
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680.
* [CrewAI Documentation](https://docs.crewai.com/)

***

## Theme 4: Coordination Failure Taxonomy — Four Failure Modes, Four Structural Causes

Coordination failures are the characteristic failure mode of multi-agent systems — they do not
occur in single-agent systems and require fundamentally different diagnostic approaches. The
four failure classes below are structurally caused — they arise from mismatches between the
coordination architecture and the task's actual dependency structure. This means they cannot be
fixed by revising agent prompts; they require architectural intervention. Developing the ability to
identify the architectural cause from an execution log and prescribe the specific structural fix is
the core competency of Skill 4.4.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Multi-Agent-Failure-Modes.png" width=700>

> [!NOTE]
> **FAILURE DIAGNOSIS REQUIRES EXECUTION LOGS** <br>
> The coordination failure diagnosis task in Unit 5 (LO 4.7) presents a pre-generated execution
> log exhibiting at minimum two coordination failures. The diagnostic protocol requires you to:
> (1) read the full log before annotating any segment; (2) form a hypothesis about each failure
> class from the log's structure, not from the agent prompts or configuration; (3) identify the
> architectural cause — not the prompt, not the model, the architecture; (4) prescribe a specific
> structural fix using the vocabulary of the failure taxonomy. A response that says 'the agents
> are confused and should be given better instructions' has not performed architectural analysis  — 
> it has performed prompt engineering, which is the wrong diagnostic category for
> coordination failures.

**References**

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The knowledge engineering review, 10(2), 115-152. (Sections on coordination and cooperation)
* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383. (Section 3 on coordination mechanisms)
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling. (failure
analysis sections)

***

## Theme 5: Evidence-Based Benchmarking — When Does Multi-Agent Add Value?


The central evidence question of Module 4 is empirical: for a given task class, does a multi-agent
system produce demonstrably better outcomes than a single advanced agent — and at what
cost? The answer cannot be deduced from architectural theory alone; it must be measured. The
comparative benchmarking exercise (LO 4.8) operationalizes this principle through four
dimensions:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Evidence-Based-Benchmarking.png" width=700>

The Comparative Evaluation Report (LO 4.8, 30% of module grade) requires a specific, evidence-
based recommendation — not a 'both approaches have merits' conclusion. The recommendation
must state whether multi-agent orchestration is or is not warranted for the specific task class
tested, cite the empirical evidence (metric values with variance), acknowledge the conditions
under which the recommendation might change, and identify the threshold values that would shift
the recommendation.


**References**
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling. (evaluation section)
* Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf). In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275). (MetaGPT evaluation)
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680. (critical evaluation methodology)


***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga)

<!--

OLD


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
-->




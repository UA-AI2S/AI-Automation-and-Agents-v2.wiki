## Building AI Agents: Multi-Agent Systems and Orchestration

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI-Multi-Agent-Decision-Guide.png" width=900>

## Introduction

This module is about building AI systems where multiple agents divide up a complex task and work together, and about knowing when that is actually a good idea. More agents means more moving parts: slower responses, higher token costs, and more things that can go wrong. Sometimes a single well-built agent can do the job better.

The readings and labs cover five areas:

* Why multi-agent systems exist
* Four common ways to structure agent coordination
* Three widely used frameworks: LangGraph, AutoGen, and CrewAI
* What goes wrong in multi-agent systems and why
* How to measure whether the added complexity was worth it

## a. Chapter 1: Distributed Cognition — Why Multi-Agent Systems Exist

### i. Chapter 1 Lesson

**What Is a Multi-Agent System — and Why Does It Exist?**

A **multi-agent system (MAS)** is a computational architecture in which multiple autonomous AI
agents — each with distinct roles, capabilities, and access to information — collaborate to
accomplish tasks that no single agent could handle efficiently alone. Guo et al. (2024) define
LLM-based multi-agent systems as networks where individual language models "perceive inputs,
reason about tasks, and take actions," with coordination mechanisms enabling them to work
together on "complex, decomposable problems." The purpose of this architecture is threefold:

- **Task decomposition** — break a complex problem into sub-tasks handled by specialized agents in parallel or in sequence
- **Context management** — distribute long-horizon tasks across agents to avoid overloading a single model's context window
- **Quality control** — enable cross-agent verification, where one agent's output becomes another's input for critique or refinement

**Foundational Works**

The theoretical basis for modern LLM-based MAS spans computer science, robotics, and cognitive
science. The table below maps the four works that together explain both why multi-agent systems
are built and why they so often go wrong.

| Author(s) & Year | Field | Core Contribution | Relevance to This Module |
| :-- | :-- | :-- | :-- |
| **Wooldridge & Jennings (1995)** | AI / Computer Science | Agent taxonomy: four essential properties — autonomy, reactivity, pro-activeness, and social ability | Provides the vocabulary for classifying what an "agent" is and what separates multi-agent systems from simple multi-step pipelines |
| **Hutchins (1995)** | Cognitive Science | Distributed cognition: complex cognitive work in human organizations is routinely distributed across individuals, artifacts, and environmental structures | Justifies the MAS model — no single agent should be expected to hold or process all relevant information, just as no single person does in a real organization |
| **Stone & Veloso (2000)** | Robotics / ML | Comprehensive taxonomy of coordination mechanisms, communication protocols, and learning in multi-agent environments | Source of the four coordination architecture patterns (hierarchical, peer, pipeline, market-mechanism) tested in Chapter 2 and applied throughout the module |
| **Guo et al. (2024)** | LLM Systems | Critical survey of LLM-based MAS: documents over-engineering patterns, coordination overhead costs, and conditions under which single-agent systems outperform multi-agent pipelines | Frames the module's central question — *when* is multi-agent architecture actually worth the overhead? — and motivates the benchmarking requirement |

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Multiagent-Architecture.png" width=700>

> [!NOTE]
> **THE OVER-ENGINEERING WARNING** <br>
> Guo et al. (2024) document a persistent pattern: practitioners over-engineer with multi-agent
> architectures for tasks that a well-designed single advanced agent could handle more
> efficiently, more reliably, and at lower cost. The coordination overhead — additional latency
> from inter-agent communication, additional tokens from routing logic, additional engineering
> complexity from state management — is real and non-trivial. Module 4 explicitly develops the
> discriminative judgment to distinguish tasks that genuinely benefit from multi-agent
> architectures from tasks where the architecture adds complexity without adding value.


### ii. Learning Resources

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The knowledge engineering review, 10(2), 115-152.
* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383.
* Hutchins, E. (1995). [Cognition in the Wild](https://www.ida.liu.se/~nilda08/CST-papers/Hutchins.pdf). MIT press.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680.

**Reading 1: Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299)**. Autonomous Robots, 8(3), 345-383. 

*Scope: Read Sections 1–3: agent taxonomy, coordination mechanisms, and classification criteria.* <br>
Reading Note: This is the foundational survey for LO 4.1. Focus on the four-way coordination architecture taxonomy
- hierarchical supervisor-worker, peer collaboration network, role-based sequential pipeline, and market-
mechanism allocation - and the characteristic failure mode associated with each. These four patterns are the
classification vocabulary tested in the Unit 2 quiz and applied in Unit 5's failure diagnosis task.

### iii. Chapter 1 Quiz

***

## b. Chapter 2: The Four Coordination Architecture Patterns

### i. Chapter 2 Lesson

Multi-agent coordination architectures are structural choices — they define how authority,
information, and tasks flow among agents. Each pattern makes specific assumptions about task
structure, interdependency, and failure tolerance. The wrong pattern for a given task structure
produces coordination failures that cannot be remediated by prompt engineering; they require
architectural redesign. The ability to match a task's structural properties to the appropriate
coordination pattern is the core competency of Skill 4.1.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Architecture-Pattern12.png" width=700>

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Architecture-Pattern34.png" width=700>


### ii. Learning Resources

* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383.
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf). In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275).

**Reading 3: Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf)**. In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275). 

*Scope: Read Sections 1–2: role specification and pipeline architecture.* <br>
Reading Note: MetaGPT's role-based pipeline architecture - in which agents represent structured professional
roles (product manager, architect, engineer) - provides a concrete instantiation of the role-based sequential
pipeline pattern from Stone and Veloso (2000). The input-output interface specification for each role directly informs
the Role Specification template you will complete in Unit 3 Lab B.


### iii. Chapter 2 Quiz

***

## c. Chapter 3: The Three Orchestration Frameworks — LangGraph, AutoGen, and CrewAI

### i. Chapter 3 Lesson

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

### ii. Learning Resources

* LangGraph Documentation — [Multi-Agent Architectures](https://www.langchain.com/blog/choosing-the-right-multi-agent-architecture) and [Multi-agent Supervisor](https://reference.langchain.com/python/langgraph-supervisor);
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680.
* [CrewAI Documentation](https://docs.crewai.com/)

**Reading 4: LangGraph Documentation - [Multi-Agent Architectures](https://www.langchain.com/blog/choosing-the-right-multi-agent-architecture)** and **[Multi-agent Supervisor](https://reference.langchain.com/python/langgraph-supervisor)**.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680. 

*Scope: Full read - this is your primary implementation reference for Unit 3.* <br>
Reading Note: Pay particular attention to the state schema definition examples, the conditional edge routing API,
and the supervisor-worker pattern walkthrough. Construct a personal cheat sheet of the five LangGraph API calls
you will use most frequently in Lab A: StateGraph(), add_node(), add_edge(), add_conditional_edges(), and
compile(). This cheat sheet is your most valuable resource during the Unit 3 lab.

**Video 1: "[Fully local multi-agent systems with LangGraph](https://www.youtube.com/watch?v=4oC1ZKa9-Hs)"** - LangChain (~13 min)

This video showcases two different approaches for multi-agent systems, swarm and supervisor, explaining through examples how each approach functions using Ollama.
Pause at each code demonstration and transcribe the state schema and routing function logic into your Lab Notebook template before continuing.

### iii. Chapter 3 Quiz

***

## d. Chapter 4: Coordination Failure Taxonomy — Four Failure Modes, Four Structural Causes

### i. Chapter 4 Lesson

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

### ii. Learning Resources

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The knowledge engineering review, 10(2), 115-152. (Sections on coordination and cooperation)
* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383. (Section 3 on coordination mechanisms)
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling. (failure
analysis sections)

**Reading 5: Cemri, M., Pan, M. Z., Yang, S., Agrawal, L. A., Chopra, B., Tiwari, R., ... & Stoica, I. (2026). [Why do multi-agent llm systems fail?](https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf)**. Advances in Neural Information Processing Systems, 38.
*Scope: Read Section 1 and Section 4 about the Multi-Agent System Failure Taxonomy (MAST).* <br>
Reading Note: Pay attention to the  proposed systematic classification of failures for MAST-Data, resulting in 14 unique modes, clustered into 3 categories: (i) system design issues, (ii) inter-agent misalignment, and (iii) task verification.

### iii. Chapter 4 Quiz

***

## e. Chapter 5: Evidence-Based Benchmarking — When Does Multi-Agent Add Value?

### i. Chapter 5 Lesson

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


### ii. Learning Resources

* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling. (evaluation section)
* Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf). In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275). (MetaGPT evaluation)
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680. (critical evaluation methodology)

**Reading 2: Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS)**. In First conference on language modeling. 

*Scope: Read Sections 1–3: motivation, architecture, and use-case taxonomy.* <br>
Reading Note: AutoGen's conversational multi-agent model is the framework you will implement in Unit 4 Task 1
as an alternative to LangGraph. As you read, note how inter-agent communication is structured differently from
LangGraph's state-sharing model - this contrast is the analytical target of the Framework Comparison Report.

**Video 2: "[AutoGen Tutorial](https://www.youtube.com/watch?v=vU2S6dVf79M)"** - Matthew Berman (~20 min)

This video introduces AutoGen, an open-source programming framework developed by Microsoft that lets you build AI applications using multiple, collaborating AI agents. It shows how to set up AutoGen and follow its prompts and conversations by showcasing an example Jupyter Notebook. Pay attention to the code used and note the syntax used. 

### iii. Chapter 5 Quiz

***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga)

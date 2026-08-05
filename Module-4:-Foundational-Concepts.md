## a. Chapter 1: Distributing Cognition with Multi-Agent Systems

### i. Chapter 1 Lesson (~15 minutes)

**What Is a Multi-Agent System?**

 - **Definition:** A **multi-agent system (MAS)** is a computational architecture in which multiple autonomous AI agents, each with distinct roles, capabilities, and access to information, collaborate to accomplish tasks that no single agent could handle efficiently alone.
 - **Benefit:** By dividing complex work across agents with focused responsibilities, a multi-agent system can produce higher-quality, more reliable outcomes than any single generalist agent operating alone.


The theoretical foundation for multi-agent AI systems predates the LLM era by decades.
+ Wooldridge and Jennings (1995) identified sociability — the ability of agents to interact with one another — as one of the four aspects of agency.
+ Hutchins (1995): complex work
in human organizations is routinely distributed across individuals and artifacts, with no single
participant holding all relevant information.
+ Stone and Veloso (2000) present a taxonomy of coordination mechanisms and communication protocols in multi-agent robotic systems.
+ Guo et al. (2024) extend this work into the LLM era, documenting where these systems
succeed, where they fail, and when a esingle well-dsigned agent is the better choice.

**When to use a multi-agent system**

LLM-based multi-agent systems are networks where individual language models "perceive inputs, reason about tasks, and take actions," with coordination mechanisms enabling them to work together on "complex, decomposable problems (Guo et al).

That coordination adds cost and complexity, so it should only be considered when the task has specific requirements that a single agent cannot handle well.

| Condition | Why Multi-Agent Architecture Is Justified |
| :-- | :-- |
| **Context window limitation** | The task involves more information than a single agent's context window can hold, requiring multiple agents to process distinct segments. |
| **Task specialization** | The task breaks into sub-tasks that benefit from different expertise, prompting strategies, or tool sets — a generalist agent handling all roles produces lower-quality output. |
| **Parallel execution requirement** | The task contains independent sub-tasks that can run simultaneously across multiple agents, reducing total completion time. |
| **Cross-agent quality control** | The task benefits from one agent generating output and a separate agent critiquing it — a critic reading the output catches errors the generator cannot see in its own work. |
| **Scale beyond single-agent capability** | The task volume or complexity exceeds what a single agent can handle reliably, requiring work to be distributed across multiple agents. |


### ii. Learning Resources

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The knowledge engineering review, 10(2), 115-152.
* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383.
* Hutchins, E. (1995). [Cognition in the Wild](https://www.ida.liu.se/~nilda08/CST-papers/Hutchins.pdf). MIT press.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680.

**Reading 1: Guo et al. [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680)**. arXiv preprint arXiv:2402.01680. (~15 minutes)

+ Read Section 3 and skim section 4 to see some applications of LLM-based multi-agent systems in the read world. Extract:
+ How do autonomous agents communicate with each other to coordinate their work?
+ How do multi-agent systems mirror or relate to the way humans collaborate to solve real-world problems?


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

**Pattern 1: Hierarchical Supervisor-Worker**

A coordinator agent (supervisor) receives the overall task, decomposes it into sub-tasks, delegates each sub-task to a specialized worker agent, receives the worker outputs, and synthesizes a final response. The supervisor maintains the full task context; workers receive only their specific sub-task. This is LangGraph's primary multi-agent pattern and is appropriate when task decomposition is deterministic, sub-task results need aggregation, and centralized quality control is required. Failure modes: supervisor becomes a bottleneck; if the supervisor's decomposition strategy is wrong, all downstream work is misaligned.

| Coordination | Communication | Key Strength | Key Weakness |
| :-- | :-- | :-- | :-- |
| Centralized — supervisor holds full task context | Supervisor → worker (delegation); worker → supervisor (result) | Centralized quality control; clear accountability | Supervisor bottleneck; decomposition errors propagate to all workers |

---

**Pattern 2: Peer Collaboration Network**

Multiple agents with complementary specializations communicate horizontally, sharing partial results and observations without a dedicated coordinator. Each agent can initiate communication with any other agent, and the system's global behavior emerges from the collective interaction. This pattern is appropriate when task interdependencies are complex, non-linear, or not fully known at design time. AutoGen's conversation-based multi-agent architecture is a peer collaboration implementation. Failure modes: communication bottlenecks as agents repeatedly exchange messages; contradictory outputs from agents working on related sub-tasks without explicit coordination.

| Coordination | Communication | Key Strength | Key Weakness |
| :-- | :-- | :-- | :-- |
| Distributed — no single agent holds global task context | Any-to-any within defined communication topology | Flexible; handles non-linear interdependencies; resilient to individual agent failure | Emergent behavior is difficult to predict and debug; coordination overhead scales with agent count |

---

**Pattern 3: Role-Based Sequential Pipeline**

Agents are assigned distinct roles that execute in a defined sequence: Agent A produces output, Agent B consumes A's output and produces its own, Agent C consumes B's output, and so on. Each agent receives the previous agent's output as input. MetaGPT (Hong et al., 2024) implements this pattern for software engineering tasks: a product manager agent → architect agent → engineer agent → tester agent pipeline. Appropriate when the task has a natural sequential structure with distinct transformation stages. Failure modes: a failure at any stage propagates forward and may corrupt all subsequent stages; the pipeline is only as fast as its slowest stage.

| Coordination | Communication | Key Strength | Key Weakness |
| :-- | :-- | :-- | :-- |
| Sequential — each stage depends on the prior stage's output | Unidirectional: Stage N → Stage N+1 | Simple to reason about and debug; each stage's responsibility is clearly defined | Sequential execution creates latency; a failure at any stage requires restarting from that point |

---

**Pattern 4: Market-Mechanism Allocation**

Tasks are posted to a shared queue or marketplace; specialized worker agents bid on or claim tasks based on their capabilities and current load; a broker or market mechanism assigns tasks to the appropriate agent. This pattern is inspired by contract net protocol (classical MAS) and is appropriate for dynamic task distributions where task types are heterogeneous and worker availability fluctuates. Less common in current LLM-based systems but increasingly relevant for large-scale production deployments. Failure modes: market mechanism overhead; worker overload if allocation is unbalanced.

| Coordination | Communication | Key Strength | Key Weakness |
| :-- | :-- | :-- | :-- |
| Market-mediated — broker allocates tasks to available workers | Worker → broker (capability advertisement); broker → worker (task assignment) | Dynamic load balancing; scales horizontally; handles heterogeneous task streams | Highest coordination overhead; broker becomes a single point of failure |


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

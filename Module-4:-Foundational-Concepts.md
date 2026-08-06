## a. Chapter 1: Intro to Multi-Agent Systems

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

## b. Chapter 2: How do agents coordinate with one another?

### i. Chapter 2 Lesson

How agents coordinate — who talks to whom, who holds authority, who sees what — determines whether a multi-agent system works or fails. The four patterns below represent some common coordination patterns.

**Pattern 1: Hierarchical Supervisor-Worker**

- **Coordination:** The supervisor agent knows the full task context, breaks it down and delegates sub-tasks to specialized workers. After receiving the worker outputs, the supervisor synthesizes a final response.
- **Communication:** The supervisor sends sub-tasks down to workers; workers return their results back up to the supervisor.
- **Good for:** Tasks that can be broken into predictable, well-defined sub-tasks, where results need to be aggregated and centralized quality control is required.
- **Failure point:** Supervisor becomes a bottleneck; if the supervisor's decomposition strategy is wrong, all downstream work is misaligned.
- **Practical example:** LangGraph's primary multi-agent pattern; a research supervisor delegating literature search, data analysis, and writing to separate specialist agents.

---

**Pattern 2: Peer Collaboration Network**

- **Coordination:** Distributed — no single agent holds global task context; agents communicate horizontally, sharing partial results and observations, and global behavior emerges from their collective interaction.
- **Communication:** Any agent can initiate contact with any other agent within the defined topology; messages flow in all directions.
- **Good for:** Tasks where interdependencies are complex, non-linear, or not fully known at design time.
- **Failure point:** Emergent behavior is difficult to predict and debug; coordination overhead scales with agent count; contradictory outputs can arise without explicit conflict resolution.
- **Practical example:** AutoGen's conversation-based multi-agent architecture; multiple specialist agents collaborating on an open-ended research problem.

---

**Pattern 3: Role-Based Sequential Pipeline**

- **Coordination:** Sequential — each agent receives the previous agent's output as input and passes its own output forward; each stage depends on the prior stage completing successfully.
- **Communication:** Each stage passes its output to the next stage only; communication flows in one direction through the pipeline.
- **Good for:** Tasks with a natural sequential structure and distinct transformation stages where each stage's output is well-defined.
- **Failure point:** A failure at any stage propagates forward and may corrupt all subsequent stages; the pipeline is only as fast as its slowest stage.
- **Practical example:** MetaGPT (Hong et al., 2024) — product manager agent → architect agent → engineer agent → tester agent pipeline for software engineering tasks.

---

**Pattern 4: Market-Mechanism Allocation**

- **Coordination:** Market-mediated — tasks are posted to a shared queue; specialized worker agents bid on or claim tasks based on their capabilities and current load; a broker assigns tasks to the appropriate agent.
- **Communication:** Workers advertise their capabilities to the broker; the broker assigns tasks back to the appropriate worker.
- **Good for:** Dynamic task distributions where task types are heterogeneous and worker availability fluctuates; large-scale production deployments.
- **Failure point:** Highest coordination overhead of the four patterns; broker becomes a single point of failure; worker overload if allocation is unbalanced.
- **Practical example:** Inspired by the contract net protocol from classical MAS; less common in current LLM-based systems but increasingly relevant for high-volume production pipelines.


### ii. Learning Resources

* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf). In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275).

**Reading 3: Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf)**. In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275). 

+  Read Section 1: Introduction and Section 3: MetaGPT: A Meta-Programming Framework. (~20 minutes)
+ This paper introduces a role-based agent system modeling a software engineering team, and uses SOPs to streamline agent behaviors and structured outputs (flowcharts, diagrams) as communication tools between agents.  
+ See Figure 3 to understand how each role operates given their specialized SOP.

### iii. Chapter 2 Quiz

***

## c. Chapter 3: The Three Orchestration Frameworks — LangGraph, AutoGen, and CrewAI

### i. Chapter 3 Lesson

Three orchestration frameworks dominate current LLM-based multi-agent development. Each
embodies specific design philosophies about state management, agent communication, and
system observability. The choice of framework is not merely a stylistic preference — it has real
implications for the maintainability, debuggability, and scalability of the resulting system.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Three-Orchestration-Frameworks.png" width=700>

### ii. Learning Resources

* LangChain [Multi-Agent Guide](https://docs.langchain.com/oss/python/langchain/multi-agent)
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* [CrewAI Documentation](https://docs.crewai.com/)

**Reading 4: LangChain [Multi-Agent Guide](https://docs.langchain.com/oss/python/langchain/multi-agent)**


**Video 1: "[Fully local multi-agent systems with LangGraph](https://www.youtube.com/watch?v=4oC1ZKa9-Hs)"** - LangChain (~13 min)


### iii. Chapter 3 Quiz

***

## d. Chapter 4: Coordination Failure Taxonomy — Four Failure Modes, Four Structural Causes

### i. Chapter 4 Lesson

Coordination failures are the characteristic failure mode of multi-agent systems — they do not
occur in single-agent systems and require fundamentally different diagnostic approaches. The
four failure classes below are structurally caused — they arise from mismatches between the
coordination architecture and the task's actual dependency structure. This means they cannot be
fixed by revising agent prompts; they require architectural intervention.

Guo et al. (2024) recommend that production deployments instrument multi-agent systems with
full execution logging — recording every agent invocation, every message passed, and every
state transition — before relying on these abstractions for reliability-sensitive tasks.

| Failure Mode | Execution Log Signature | Architectural Cause | Structural Remediation |
| :-- | :-- | :-- | :-- |
| **Task Duplication** | Two or more agents produce outputs for the same sub-task; the supervisor or aggregator receives multiple redundant results for the same work item. | Missing or ambiguous task assignment logic in the coordinator; no mechanism to track which tasks have been claimed by which agents. | Implement explicit task assignment with state-tracked claims; add a task registry that records which agent owns each sub-task; enforce atomic claim-and-process transactions. |
| **Coordination Deadlock** | One or more agents are in a waiting state, blocked on an input that another agent is waiting to receive before it can produce its output; the system halts with no forward progress. | Circular dependency in the task graph: Agent A waits for Agent B's output while Agent B waits for Agent A's output; or Agent A waits for a resource that no current agent will produce. | Reconstruct the task dependency graph and identify the cycle; eliminate the circular dependency by restructuring the task decomposition; add timeout-and-fallback logic for agents waiting more than T seconds. |
| **Contradictory Outputs** | Two agents produce outputs on related topics that are factually inconsistent, logically contradictory, or mutually incompatible — and no mechanism exists to detect or resolve the contradiction before the final response is generated. | Missing output reconciliation stage; agents working on related sub-tasks have no mechanism to share or align intermediate results; no critic agent or consistency checker in the pipeline. | Add an explicit reconciliation or synthesis stage after parallel worker execution; implement a critic agent whose sole role is consistency verification; define explicit protocols for sub-task result sharing among related agents. |
| **Communication Bottleneck** | The execution log shows an excessive number of inter-agent message exchanges per completed task unit; system latency is dominated by communication overhead rather than task computation; token costs are disproportionately high relative to output quality. | Over-communication pattern: agents are passing intermediate results too frequently rather than completing meaningful work units before communicating; or the coordinator requires too many status updates from worker agents. | Restructure task granularity — increase the size of work units delegated to workers so each worker does more computation between communications; reduce coordinator polling frequency; implement asynchronous result delivery where possible. |

### ii. Learning Resources

**Reading 5: Cemri, M., Pan, M. Z., Yang, S., Agrawal, L. A., Chopra, B., Tiwari, R., ... & Stoica, I. (2026). [Why do multi-agent llm systems fail?](https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf)**. Advances in Neural Information Processing Systems, 38.
*Scope: Read Section 1 and Section 4 about the Multi-Agent System Failure Taxonomy (MAST).* <br>
Reading Note: Pay attention to the  proposed systematic classification of failures for MAST-Data, resulting in 14 unique modes, clustered into 3 categories: (i) system design issues, (ii) inter-agent misalignment, and (iii) task verification.

### iii. Chapter 4 Quiz

***

## e. Chapter 5: Evidence-Based Benchmarking — When Does Multi-Agent Add Value?

### i. Chapter 5 Lesson

The central evidence question of Module 4 is empirical: for a given task class, does a multi-agent
system produce demonstrably better outcomes than a single advanced agent — and at what
cost? The following table provides four
dimensions for evaluation:

| Dimension | What to Measure | How to Interpret |
| :-- | :-- | :-- |
| **Task Accuracy** | For a shared set of benchmark tasks, evaluate each system's output against a ground-truth reference or a structured rubric. Express as a score (0–1 or 0–100) and compute the mean and standard deviation across the task set. | A statistically meaningful accuracy advantage justifies the additional cost and complexity of the multi-agent system. An accuracy difference below the noise floor of evaluation variance does not. |
| **Total Token Consumption** | Record the total number of input and output tokens consumed by each system per task completion — including all inter-agent communication, coordinator overhead, and worker agent calls. | Token consumption directly translates to API cost. A multi-agent system that achieves 10% higher accuracy at 4× the token cost may not be cost-effective depending on the accuracy requirement and the budget constraint. |
| **Wall-Clock Latency** | Measure the elapsed time from task submission to final output delivery, including all inter-agent coordination and LLM API latency. Report mean, P90, and P99 latency. | For user-facing applications, P90 and P99 latency matter more than mean latency. A multi-agent system with lower mean latency but higher tail latency (due to occasional coordination failures) may be worse for user experience than a single-agent system with stable latency. |
| **Coordination Overhead** | Compute the ratio of tokens and latency attributable to coordination (inter-agent communication, supervisor reasoning, task aggregation) versus task computation (actual sub-task execution by worker agents). | High coordination overhead relative to task computation is a signal of over-engineering: the system is spending more resources on managing itself than on doing the task. A coordination overhead ratio above 40% warrants architectural simplification. |


### ii. Learning Resources


### iii. Chapter 5 Quiz

***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga)

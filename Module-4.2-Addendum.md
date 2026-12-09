# Module 4.2 Reading Guides
## Multi-Agent Systems: Design, Coordination, and Evidence-Based Evaluation

These reading guides accompany the assigned sources for each chapter of Module 4. Work through the guiding questions as you read — they direct your attention to the concepts the chapter lessons, labs, and quizzes assess. Complete the extraction tasks embedded in each guide; they are the direct inputs to your lab notebook, role specification template, and framework comparison report.

---

## Reading Guide 1 — Chapter 1: Why Multi-Agent Systems Exist

**Sources covered:**
- Guo, T., et al. (2024). Large language model based multi-agents: A survey of progress and challenges. *arXiv:2402.01680*. *(Section 3 — read; Section 4 — skim)*
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *The Knowledge Engineering Review, 10*(2), 115–152. *(Sociability property)*
- Hutchins, E. (1995). *Cognition in the Wild*. MIT Press. *(Distributed cognition framework)*
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *Autonomous Robots, 8*(3), 345–383. *(Coordination and communication taxonomy)*

**Estimated study time:** ~15 minutes (Guo et al. Section 3) + ~10 minutes (targeted sections from Wooldridge & Jennings, Hutchins, Stone & Veloso)

**Chapter connection:** These sources collectively establish why multi-agent architecture exists as a distinct engineering discipline — not as a fashionable complexity, but as a principled response to specific task properties that single agents cannot handle well. Read Guo et al. Section 3 first; use the other sources to ground its claims in foundational theory.

---

### Overview

Guo et al. (2024) define LLM-based multi-agent systems as networks of individual language models that perceive inputs, reason about tasks, and take coordinated actions on complex, decomposable problems. Their survey documents where these systems succeed, where they fail, and — critically — when a single well-designed agent is the better architectural choice. This last point is as important as the first two: the five conditions that justify multi-agent architecture are not generic virtues; they are specific task properties, each of which makes the coordination cost worthwhile.

The theoretical foundations come from three decades of prior work. Wooldridge and Jennings (1995) identified sociability — the capacity of agents to interact with one another — as one of the four defining properties of agency. Hutchins (1995) showed that complex cognitive work in human organizations is routinely distributed across individuals and artifacts, with no single participant holding all relevant information. Stone and Veloso (2000) formalized the coordination mechanisms and communication protocols that enable multi-agent systems to work as coherent wholes. Guo et al. translate these theoretical foundations into the engineering vocabulary of LLM-based systems.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Multi-agent system (MAS)** | A computational architecture in which multiple autonomous AI agents, each with distinct roles and capabilities, collaborate to accomplish tasks no single agent could handle efficiently alone |
| **Sociability** | Wooldridge & Jennings' fourth agent property: the capacity of an agent to interact with other agents using defined communication protocols — the foundational prerequisite for multi-agent coordination |
| **Distributed cognition** | Hutchins' (1995) framework: complex cognitive work is distributed across multiple actors and artifacts rather than concentrated in a single mind; a theoretical antecedent to MAS design |
| **Decomposability** | The property of a task that allows it to be divided into distinct sub-tasks that can be assigned to and executed by specialized agents independently or with managed dependencies |
| **Context window limitation** | A single agent's inability to process more information simultaneously than its context window allows — one of the five conditions that justify MAS |
| **Task specialization** | The condition where sub-tasks benefit from different expertise, prompting strategies, or tool sets — requiring specialized agents rather than a generalist |
| **Parallel execution** | The condition where independent sub-tasks can run simultaneously across multiple agents, reducing total task completion time |
| **Cross-agent quality control** | The condition where one agent generates output and a separate critic agent reviews it — a structural check-and-balance that a single agent cannot apply to its own output |
| **Coordination overhead** | The additional token cost, latency, and engineering complexity introduced by inter-agent communication — the price paid for MAS capabilities |
| **Inter-agent communication** | The mechanism by which agents exchange information, results, and instructions — ranging from shared state objects (LangGraph) to conversation messages (AutoGen) |

---

### Guiding Questions

**Section A — Guo et al. (2024): Section 3 — LLM-Based Multi-Agent Systems**

1. Guo et al. define LLM-based multi-agent systems as networks where individual language models "perceive inputs, reason about tasks, and take actions." What is the precise technical mechanism by which one LLM-based agent communicates with another? Identify the two primary communication modes described in the survey and explain when each is appropriate.

2. Section 3 identifies the conditions under which a multi-agent architecture is justified over a single-agent design. Restate each of the five conditions in the form: "When [task property], a MAS is justified because [causal mechanism]." This restatement forces you to identify not just what the condition is but why it makes MAS the appropriate choice.

3. Guo et al. note that "coordination adds cost and complexity, so it should only be considered when the task has specific requirements." What specific empirical evidence do they cite to support the claim that a poorly designed MAS can underperform a well-designed single agent? What task properties correlate most strongly with MAS underperformance?

4. Section 4 (skim) describes applications of LLM-based MAS across domains including software engineering, scientific research, and social simulation. For each domain, identify one specific task property (from the five-condition table in the chapter lesson) that makes multi-agent architecture appropriate. Do not list generic advantages — connect each application's specific structure to a specific condition.

5. Guo et al. identify agent communication as a key design decision in MAS architecture. What is the difference between a system where agents share a centralized state object and a system where agents exchange natural language messages? What are the debugging implications of each approach?

**Section B — Foundational Theory: Wooldridge & Jennings, Hutchins, Stone & Veloso**

6. Wooldridge and Jennings (1995) define sociability as the capacity to interact with other agents "using an agent communication language." In an LLM-based MAS, what serves as the agent communication language? How does this differ from the formal ACL (Agent Communication Language) frameworks of the 1995 era?

7. Hutchins (1995) argues that complex cognitive work in organizations is routinely distributed across individuals and artifacts. Identify one specific structural parallel between Hutchins' distributed cognition framework and the architecture of a LangGraph supervisor-worker system. Be precise: which component of the MAS corresponds to which element of Hutchins' model?

8. Stone and Veloso (2000) present a taxonomy of coordination mechanisms. Identify two coordination mechanisms from their taxonomy and map each to one of the four coordination architecture patterns described in Chapter 2. This mapping demonstrates that the contemporary MAS patterns are instantiations of principles established decades earlier.

---

### Critical Thinking Prompts

- Guo et al. argue that "a well-designed single agent will often outperform a poorly designed multi-agent system." What does this claim imply about the relationship between architectural choice and implementation quality? Is the five-condition justification table sufficient to determine whether MAS is warranted, or is it necessary but not sufficient?

- Hutchins' distributed cognition framework was developed to describe human organizations, not computational systems. What limitations arise when applying a human-organization framework to LLM-based MAS? Which aspects of human coordination does the framework illuminate for MAS design, and which aspects does it fail to predict?

---

## Reading Guide 2 — Chapter 2: How Do Agents Coordinate With One Another?

**Sources covered:**
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *Autonomous Robots, 8*(3), 345–383. *(Section 3 — coordination mechanisms)*
- Wu, Q., et al. (2024). AutoGen: Enabling next-gen LLM applications via multi-agent conversations. *First Conference on Language Modeling*. *(Coordination model)*
- Hong, S., et al. (2024). MetaGPT: Meta programming for a multi-agent collaborative framework. *ICLR 2024*. *(Sections 1 and 3 — role specification and pipeline architecture)*

**Estimated study time:** ~20 minutes (Hong et al. Sections 1 and 3) + ~15 minutes (Stone & Veloso Section 3) + ~15 minutes (Wu et al. coordination model sections)

**Chapter connection:** Hong et al.'s MetaGPT paper is Reading 3 — the primary source for this chapter. It provides a concrete instantiation of the role-based sequential pipeline pattern that directly informs your the Guided Lab (Phase 1, role specification). Read it first; then use Stone & Veloso to situate the four patterns in classical MAS theory.

---

### Overview

The four coordination architecture patterns — Hierarchical Supervisor-Worker, Peer Collaboration Network, Role-Based Sequential Pipeline, and Market-Mechanism Allocation — are not stylistic choices. Each embeds specific assumptions about task decomposability, information flow, and failure tolerance. The wrong pattern for a task structure produces coordination failures that cannot be remediated by prompt engineering; they require architectural redesign. Hong et al.'s MetaGPT provides the defining implementation of the role-based sequential pipeline: a system where agents represent structured professional roles (product manager → architect → engineer → tester), each with precisely defined input-output interfaces. This design principle — role clarity, interface specification, handoff conditions — is the operational core of your the Guided Lab (Phase 1, role specification).

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Hierarchical Supervisor-Worker** | Coordination pattern where a central supervisor holds full task context, decomposes the task, delegates to specialized workers, and synthesizes their outputs; centralized authority, top-down communication |
| **Peer Collaboration Network** | Coordination pattern where agents communicate horizontally with no central coordinator; global behavior emerges from collective interaction; used in AutoGen's conversation model |
| **Role-Based Sequential Pipeline** | Coordination pattern where each agent receives the prior agent's output as input and passes its own output forward; one-directional communication; used in MetaGPT |
| **Market-Mechanism Allocation** | Coordination pattern where tasks are posted to a shared queue and worker agents claim tasks based on capability and load; a broker mediates assignment; highest coordination overhead |
| **Input-output interface** | The precise specification of what data format an agent receives as input and produces as output — the contract between adjacent pipeline stages |
| **Handoff condition** | The criterion that determines when an agent's task is complete and its output ready to pass to the next agent — must be concrete and evaluable, not subjective |
| **Bottleneck** | A structural failure point in hierarchical patterns where the supervisor's processing speed or decomposition quality limits the entire system's throughput and correctness |
| **Emergent behavior** | Behavior in peer collaboration networks that is not specified in any individual agent's design but arises from the collective interaction of agents — difficult to predict and debug |
| **Contract net protocol** | A classical MAS coordination mechanism (Stone & Veloso) in which tasks are advertised and agents bid for them — the theoretical precursor to the market-mechanism allocation pattern |
| **Role specification** | The complete definition of an agent's responsibility, input format, output format, handoff condition, and position-specific failure modes — the design artifact that MetaGPT and the Guided Lab (Phase 1, role specification) both require |

---

### Guiding Questions

**Section A — Hong et al. (2024): MetaGPT — Sections 1–2**

1. MetaGPT defines agents as representing structured professional roles. What is the precise technical mechanism by which MetaGPT enforces role boundaries — preventing, for example, the architect agent from performing the work assigned to the engineer agent? How does this enforcement mechanism differ from relying on prompt instructions alone?

2. Each MetaGPT role has a defined input format and output format (a "schema"). Why does Hong et al. argue that specifying these schemas is necessary for reliable pipeline execution? What class of coordination failure occurs when input-output schemas are left implicit?

3. MetaGPT's pipeline flows from product manager → architect → engineer → tester. Map this sequence onto the Role-Based Sequential Pipeline pattern from the chapter lesson: identify which pattern properties (one-directional communication, sequential dependency, stage-level failure propagation) are instantiated in each stage transition of MetaGPT's design.

4. Hong et al. evaluate MetaGPT on software engineering benchmarks. What specific task properties of software engineering make the role-based sequential pipeline the appropriate coordination pattern? Would a peer collaboration network be a better choice for the same task — why or why not?

5. The MetaGPT paper describes a "shared message pool" that stores all agents' outputs for cross-reference. How does this shared message pool differ from the strict one-directional pipeline described in the chapter lesson's Pattern 3 definition? Does this make MetaGPT a hybrid of two patterns?

**Section B — Stone & Veloso (2000): Section 3 — Coordination Mechanisms**

6. Stone and Veloso define coordination as "the process by which an agent reasons about its local actions and the anticipated actions of others." How does this definition apply differently to the four coordination patterns? For which pattern is coordination most implicit (agents do not need to model others' actions explicitly), and for which is it most explicit?

7. The contract net protocol (Stone & Veloso) involves task advertisement, agent bidding, and broker assignment. How does the market-mechanism allocation pattern in modern LLM-based MAS implement or depart from the classical contract net protocol? What practical constraints of LLM-based agents (token cost, latency, no formal bidding language) modify its implementation?

8. Stone and Veloso distinguish between tightly coupled and loosely coupled multi-agent systems. Map each of the four coordination patterns onto this dimension: which patterns are tightly coupled, which are loosely coupled, and what implications does coupling level have for fault tolerance and system scalability?

**Section C — Wu et al. (2024): AutoGen's Coordination Model**

9. AutoGen's coordination model uses conversational message exchange rather than a structured state schema. What coordination pattern does this most closely resemble — hierarchical, peer collaboration, sequential pipeline, or market-mechanism? Justify your answer by mapping AutoGen's architecture to the pattern's defining properties.

10. AutoGen's termination condition is defined as a function applied to incoming messages (e.g., `is_termination_msg=lambda x: 'APPROVED' in x.get('content', '')`). What coordination risk does this termination mechanism introduce if the 'APPROVED' string appears in a context that does not represent genuine task completion?

---

### Critical Thinking Prompts

- The chapter lesson states that choosing the wrong coordination pattern "produces coordination failures that cannot be remediated by prompt engineering." Construct a concrete scenario where a practitioner applies the Hierarchical Supervisor-Worker pattern to a task that actually requires a Peer Collaboration Network, and describe the specific coordination failure that would result and why prompt revision cannot fix it.

- MetaGPT's role-based sequential pipeline was designed for software engineering tasks. Identify a professional workflow from your own domain where the same pattern would be appropriate, and one where it would be inappropriate, explaining the specific task-structure property that makes the pattern fit or fail in each case.

---

## Reading Guide 3 — Chapter 3: The Three Orchestration Frameworks — LangGraph, AutoGen, and CrewAI

**Sources covered:**
- LangChain Multi-Agent Guide (https://docs.langchain.com/oss/python/langchain/multi-agent).
- Wu, Q., et al. (2024). AutoGen: Enabling next-gen LLM applications via multi-agent conversations. *First Conference on Language Modeling*. *(Sections 1–3)*
- Guo, T., et al. (2024). Large language model based multi-agents: A survey of progress and challenges. *(Framework observability and debugging critique)*
- CrewAI Documentation
- Video 1: "Fully local multi-agent systems with LangGraph" — LangChain (~13 min)

**Estimated study time:** ~20 minutes (LangGraph docs — full read) + ~15 minutes (AutoGen Sections 1–3) + ~13 minutes (Video 1)

**Chapter connection:** The LangGraph documentation is the primary implementation reference for the Guided Lab (Step 7, the LangGraph crew). Read it before the lab, not concurrently. Construct your API cheat sheet (StateGraph, add_node, add_edge, add_conditional_edges, compile; the lab uses all but add_conditional_edges) while reading — it is your most practical lab resource. Read the CrewAI Documentation (Agent, Task, Crew, Process) before the Project."


---

### Overview

The three frameworks — LangGraph, AutoGen, and CrewAI — embody different design philosophies about the fundamental architecture of multi-agent coordination. LangGraph externalizes state into a typed, shared schema and routes agent execution through a compiled graph with explicit conditional edges. AutoGen treats coordination as a conversation between agents, with routing determined by message content and termination conditions. CrewAI abstracts coordination behind natural-language role and goal definitions, trading implementation flexibility for development speed. These are not equivalent tools with different syntax — they reflect different tradeoffs between observability, customizability, and developer accessibility.

Guo et al. (2024) provide a critical lens: high-level framework abstractions can obscure coordination dynamics and make debugging difficult when systems fail. Their recommendation — full execution logging at every agent invocation, message pass, and state transition — directly motivates the structured logging requirement in the Guided Lab (Phase 2, logging step) and the execution log analysis in Peer Discussion.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **StateGraph** | LangGraph's primary API object; a directed graph where nodes are agent functions and edges define execution flow; state is a shared TypedDict passed through all nodes |
| **TypedDict state schema** | LangGraph's mechanism for defining the shared state object — a typed Python dictionary whose fields are explicitly declared; every node reads from and writes to this shared object |
| **add_node()** | LangGraph API call that registers an agent function as a named node in the StateGraph |
| **add_edge()** | LangGraph API call that creates a deterministic directed edge between two nodes — always routes from source to target |
| **add_conditional_edges()** | LangGraph API call that creates a routing function — a Python function that inspects the current state and returns a string key indicating the next node |
| **compile()** | LangGraph API call that validates the graph structure and returns an executable application object |
| **AssistantAgent** | AutoGen's primary agent class; an LLM-backed agent with a defined system message; communicates via natural language messages |
| **UserProxyAgent** | AutoGen's human-proxy agent class; manages termination conditions and may initiate conversations or relay human input |
| **Conversation history** | AutoGen's implicit state model; context is maintained as a growing list of message objects rather than a typed state schema |
| **Process.sequential** | CrewAI's execution mode in which agents execute in a fixed order; equivalent to the role-based sequential pipeline pattern |
| **Observability** | The degree to which a framework exposes the internal state and communication trace of a running multi-agent system — critical for debugging and audit |
| **Conditional edge routing** | A LangGraph mechanism where a Python function inspects the current state and returns a string key that maps to the next node — enabling dynamic, state-dependent control flow |

---

### Guiding Questions

**Section A — LangGraph Documentation: Multi-Agent Architectures and Multi-Agent Supervisor**

1. LangGraph's documentation describes the StateGraph as the central architectural unit. What is the precise role of the state schema in LangGraph's execution model — what does it enable that would be impossible without a typed, shared state object? Trace the state object's lifecycle through a two-node supervisor-worker graph from graph initialization to final response.

2. The documentation distinguishes between `add_edge()` (deterministic) and `add_conditional_edges()` (dynamic). Provide a concrete example of a routing decision in a multi-agent system that requires conditional routing rather than deterministic routing, and explain why the conditional edge is architecturally necessary rather than a convenience.

3. The Multi-Agent Supervisor documentation describes a supervisor-worker pattern. In this pattern, the supervisor node calls an LLM to determine which worker to invoke next. What is the specific risk of letting the LLM decide routing, compared to implementing routing as a deterministic Python function? Under what conditions is LLM-based routing justified despite this risk?

4. LangGraph's `compile()` step validates graph structure before execution. What categories of structural errors does compilation catch at graph-definition time that would otherwise only fail at runtime? Why does catching errors at compile time (rather than runtime) matter for production deployments?

5. Construct your five-API cheat sheet based on the documentation: for each of the five core LangGraph API calls (StateGraph, add_node, add_edge, add_conditional_edges, compile), write: the API call syntax, what it does, one parameter that requires careful attention, and one common error associated with it.

**Section B — AutoGen (Wu et al., 2024): Sections 1–3**

6. AutoGen's architecture uses AssistantAgent and UserProxyAgent as its two primary agent types. What is the functional role of the UserProxyAgent in a pure automation context (human_input_mode='NEVER')? If there is no human in the loop, what does the UserProxyAgent actually do in the coordination sequence?

7. AutoGen maintains coordination through conversation history — a growing list of message objects shared across agents. Compare this to LangGraph's typed StateGraph: what does AutoGen's conversation model make easier for the developer, and what does LangGraph's explicit state schema make easier? For which framework is debugging a mid-execution routing failure easier, and why?

8. AutoGen's termination condition is implemented as a lambda function applied to incoming messages. What is the engineering trade-off between termination-by-message-content (AutoGen's approach) and termination-by-state-field (LangGraph's approach)? Which approach is more robust to unexpected agent outputs that accidentally trigger or fail to trigger termination?

**Section C — Guo et al. (2024): Framework Observability Critique**

9. Guo et al. recommend that "production deployments instrument multi-agent systems with full execution logging — recording every agent invocation, every message passed, and every state transition." What specific class of coordination failure is invisible without this logging? Give one concrete example of a failure that a developer would not be able to diagnose from the final output alone but would be immediately identifiable in a full execution log.

10. CrewAI's abstraction model allows agent roles and goals to be specified in natural language (e.g., `role='Researcher'`, `goal='Gather and summarize relevant information'`). What does this level of abstraction make difficult to control precisely, and what does it make easier? Under what deployment context would CrewAI's natural-language specification be preferable to LangGraph's explicit Python-based routing?

---

### Critical Thinking Prompts

- The Project requires you to compare LangGraph and CrewAI on four dimensions: implementation verbosity, observability, customization flexibility, and developer experience. Which of these four dimensions is most important for a production deployment in a regulated enterprise context (e.g., healthcare, finance), and what evidence from the documentation supports your ranking?

- LangGraph's compilation step validates graph structure but cannot validate the semantic correctness of agent behavior — it cannot check whether a supervisor LLM will actually route correctly, or whether a specialist agent will produce output in the expected format. What does this limitation imply about the adequacy of unit testing for LangGraph systems? What additional testing methodology is required?

---

## Reading Guide 4 — Chapter 4: Coordination Failure Taxonomy — The MAST Framework

**Sources covered:**
- Cemri, M., et al. (2026). Why do multi-agent LLM systems fail? *Advances in Neural Information Processing Systems, 38*. *(Sections 1 and 4 — MAST taxonomy)*
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *(Coordination and cooperation sections)*
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *(Section 3 — coordination mechanisms)*
- Wu, Q., et al. (2024). AutoGen. *(Failure analysis sections)*

**Estimated study time:** ~20 minutes (Cemri et al. Sections 1 and 4) + ~15 minutes (targeted sections from Wooldridge & Jennings, Stone & Veloso)

**Chapter connection:** Cemri et al. (2026) is Reading 4 — the primary source for this chapter. Their MAST (Multi-Agent System Failure Taxonomy) framework is the diagnostic instrument you will apply in the Peer Discussion (failure-mode analysis) task. Read Sections 1 and 4 carefully; the 14 failure modes and 3 categories are the vocabulary your diagnosis report must use.

---

### Overview

Cemri et al. (2026) introduce MAST (Multi-Agent System Failure Taxonomy) to address a systematic gap in the MAS literature: most work describes what multi-agent systems can do, but few papers systematically classify how and why they fail. MAST organizes 14 unique failure modes into three categories: (i) system design issues — failures arising from flawed architectural choices; (ii) inter-agent misalignment — failures arising from miscommunication or conflicting objectives between agents; and (iii) task verification failures — failures in the mechanisms that check whether sub-tasks were completed correctly before handoff. Many failures are caused by the architecture, such as missing termination logic, a poorly specified role, or a verification step that was never added. Structural fixes enforce a correction. Prompt-level fixes, such as adding completion criteria to a task prompt, can reduce a failure's likelihood but do not guarantee it will not occur.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **MAST** | Multi-Agent System Failure Taxonomy: a systematic classification of 14 failure modes organized into 3 categories |
| **System design issue (44.2%)** | Step Repetition, Unaware of Termination Conditions, Disobey Task Specification, Loss of Conversation History, Disobey Role Specification |
| **Inter-agent misalignment (32.3%)** | Reasoning-Action Mismatch, Task Derailment, Fail to Ask for Clarification, Conversation Reset, Ignored Other Agent's Input, Information Withholding |
| **Task verification failure (23.5%)** | Incorrect Verification, No or Incomplete Verification, Premature Termination |
| **Architectural cause** | The structural property of the coordination design (routing logic, state schema, termination condition, agent role boundary) that is the root cause of a coordination failure — distinct from prompt quality or model capability |
| **Structural intervention** | A change to routing logic, state schema, termination conditions, or agent role boundaries |
| **Prompt-level intervention** | A change to agent instructions. It can reduce but not guarantee the removal of a failure.|
| **Execution log** | Structured record of every agent invocation, state transition, and message: the primary diagnostic evidence |

---

### Guiding Questions

**Section A — Cemri et al. (2026): Sections 1 and 4 — MAST Taxonomy**

1. Cemri et al. organize MAST failures into three categories: system design issues, inter-agent misalignment, and task verification failures. For each category, identify the pipeline design phase at which preventive interventions are most effective — design time, implementation time, or runtime — and justify your answer.

2. The chapter lesson emphasizes that coordination failures "require architectural intervention" and "cannot be fixed by prompt engineering." Using the MAST taxonomy's three categories, explain why this claim holds for each category. For which category is the boundary between a "prompt fix" and a "structural fix" most ambiguous, and why?

3. MAST identifies task verification failures as a distinct category. What specific mechanism is missing when a task verification failure occurs — what should the architecture provide that it does not? Design one concrete structural mechanism that would prevent a task verification failure in a sequential three-stage pipeline.

4. Section 4 of Cemri et al. describes the MAST-Data methodology — a systematic approach to classifying execution failures using the 14-mode taxonomy. What evidence does the paper provide for the claim that these 14 modes cover a comprehensive range of real-world MAS failures? What methodology was used to validate the taxonomy's coverage?

5. Cemri et al. distinguish "system design issues" from "inter-agent misalignment." A critic keeps rejecting the analyst's output, so the pipeline never ends. Which MAST mode and category fit best (consider Step Repetition vs. Unaware of Termination Conditions), and what is the structural fix?

**Section B — Classical Theory: Wooldridge & Jennings and Stone & Veloso**

6. Wooldridge and Jennings (1995) define cooperation as "agents acting together to achieve a shared goal" and coordination as "managing the interdependencies among agents' activities." In a supervisor-worker LangGraph system, provide one concrete example of a cooperation failure (agents not working toward the shared goal) and one coordination failure (interdependencies not managed correctly). Are these the same failure?

7. Stone and Veloso (2000) describe the "joint intentions" problem: for agents to coordinate effectively, they must share not just goals but also a model of each other's intentions and capabilities. How does this problem manifest as an inter-agent misalignment failure in an LLM-based MAS? Specifically, what happens when two agents have different implicit assumptions about the format of the handoff output?

8. Stone and Veloso identify "coherence" — the global behavior of the system appearing consistent and coordinated from an outside observer — as a key MAS property. What specific MAST failure mode most directly threatens system coherence, and what structural mechanism (from LangGraph's API) most directly enforces it?

---

### Critical Thinking Prompts

- The MAST taxonomy classifies 14 failure modes, but a given execution failure may exhibit characteristics of multiple categories simultaneously. Design a concrete MAS failure scenario that implicates all three MAST categories simultaneously, and describe the minimal set of structural interventions required to address all three simultaneously.

- The chapter lesson states that diagnosing coordination failures requires reading the execution log rather than the agent prompts or configuration. What specific information in the execution log allows a practitioner to distinguish a system design issue (Category 1) from an inter-agent misalignment (Category 2) when both produce similar observable symptoms (e.g., incorrect final output)?

---

## Reading Guide 5 — Chapter 5: Evidence-Based Benchmarking — When Does Multi-Agent Add Value?

**Sources covered:**
- Gao, M., et al. (2025). Single-agent or Multi-agent Systems? Why Not Both? arXiv:2505.18286. (Reading 5)
- Optional: Wu et al. (2024) AutoGen and Hong et al. (2024) MetaGPT, evaluation sections, as examples of published benchmarking.

**Estimated study time:** ~25 minutes (Gao et al.) + optional  ~15 minutes

**Chapter connection:** The four-dimension evaluation in this chapter is applied in the Project's single-agent baseline. Read Gao et al. before running the baseline.

---

### Overview

Chapter 5 asks an empirical question: for a given task, does a multi-agent system produce better outcomes than a single agent, and at what cost? Gao et al. find that multi-agent systems can solve tasks single agents cannot, that the gap narrows as models improve, and that on simple tasks multi-agent systems can underperform. Evaluation covers task accuracy, total token consumption, wall-clock latency (mean, P90, P99), and coordination overhead (coordination share and relative token cost, defined in the lesson).

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Coordination share** | Tokens spent on agent-to-agent communication (delegating, checking in, combining results) ÷ total tokens used | 
|  **Relative token cost** | Multi-agent total tokens − single-agent total tokens) ÷ single-agent total tokens |
| **Task accuracy rubric** | A defined scoring scale (1–5 in Module 4) for evaluating output quality: 1=incorrect/hallucinated; 2=partially correct; 3=correct but incomplete; 4=complete; 5=complete, well-structured, and evidence-grounded |
| **Wall-clock latency** | The elapsed time from first agent invocation to final response delivery — includes all inter-agent communication, LLM inference calls, and state transitions |
| **Single-agent ReAct baseline** | A single advanced ReAct agent using the same underlying LLM as the multi-agent pipeline — the controlled comparison condition for benchmarking MAS value |
| **Qualified recommendation** | An evidence-based conclusion that states whether MAS is warranted for the tested task class, cites specific metric values, acknowledges limiting conditions, and specifies threshold values that would change the recommendation |
| **Selection bias in benchmarks** | Guo et al.'s critique: MAS evaluations tend to be conducted on tasks specifically chosen because they decompose well into sub-tasks — producing results that overstate MAS generalizability |
| **Coordination overhead breakeven** | The task accuracy improvement at which the coordination overhead ratio is justified; if MAS accuracy > single-agent accuracy by less than [threshold], the coordination cost is not worthwhile |

---

### Guiding Questions

**Section A**

1. Gao et al. report that the multi-agent advantage narrows as LLMs improve. What does this imply for a benchmark run once on a current model? How might the result change with a weaker or stronger model?
2. The paper finds multi-agent systems can underperform single agents on simple tasks. Which of the five justification conditions from Chapter 1 would you check first, and why?
3. Why must the single-agent baseline use the same model and topic as the multi-agent system? What would the comparison measure if it did not?
4. Using your Project results, compute coordination share and relative token cost. Which one changes your recommendation more, and why?
5. Write one qualified recommendation and one "both have merits" hedge for the same result. Identify the three elements the recommendation contains that the hedge lacks.



**Section B — Hong et al. (2024): MetaGPT Evaluation and Benchmarking Methodology**

4. MetaGPT is evaluated on HumanEval and SWE-bench — established software engineering benchmarks. Why does the choice of evaluation benchmark affect the generalizability of conclusions about MAS value? What property of HumanEval and SWE-bench specifically favors a sequential pipeline architecture?

5. MetaGPT's evaluation compares its multi-agent pipeline against single-agent GPT-4 and against other MAS frameworks (e.g., ChatDev). What is the methodological advantage of comparing against other MAS frameworks, beyond comparing only against a single-agent baseline?

**Section C — Guo et al. (2024): Critical Evaluation Methodology**

6. Guo et al. identify "selection bias" as a common problem in published MAS evaluations: benchmark tasks are chosen because they decompose well into sub-tasks, producing results that favor multi-agent architectures. Describe one concrete strategy for designing a benchmark that is resistant to this selection bias. What properties should the benchmark task set include to ensure that the evaluation is genuinely diagnostic?

7. The chapter lesson specifies that the Project (qualified recommendation) requires a specific, evidence-based recommendation — not a 'both approaches have merits' conclusion." What is the analytical difference between a qualified recommendation and a hedge? Write one example of each for the following result: multi-agent pipeline scores 4.1/5 accuracy vs. single agent's 3.8/5 accuracy, with a coordination overhead ratio of 280%.

8. The coordination overhead ratio measures the token cost of coordination relative to the single-agent baseline. What additional cost dimensions are not captured by the coordination overhead ratio but are relevant to a production deployment decision? Name at least two and explain how they would be measured.

---

### Critical Thinking Prompts

- Guo et al.'s critique of selection bias implies that most published results showing MAS outperforming single agents should be interpreted with caution. Does this mean that practitioners should default to single-agent architectures unless there is overwhelming empirical evidence for MAS? Or does the five-condition justification table (Chapter 1) provide sufficient non-empirical grounds for MAS selection in certain cases?

- The Project (baseline table) benchmark uses a single task instance run once for each configuration. What are the statistical limitations of a single-instance benchmark? What sample size and experimental design would be required to produce conclusions with sufficient statistical power to support a production deployment recommendation?

---
---

# Module 4.2 Chapter Quizzes
## Multi-Agent Systems: Design, Coordination, and Evidence-Based Evaluation

These quizzes are self-evaluating. For each question, select your answer, then read the feedback section immediately below. Feedback is provided for every option so you can diagnose your reasoning, not just verify your answer. Each quiz counts 20% of the Module 4 grade.

Each quiz has **5 questions**. Two attempts are permitted; your best score is retained.

---

## Chapter 1 Quiz — Why Multi-Agent Systems Exist

*Based on Reading Guide 1: Guo et al. (2024), Wooldridge & Jennings (1995), Hutchins (1995), Stone & Veloso (2000)*

---

**Question 1.** Guo et al. (2024) define LLM-based multi-agent systems as networks of agents that "perceive inputs, reason about tasks, and take actions" on complex, decomposable problems. A project manager asks whether to use a multi-agent system for drafting a one-page executive briefing. Which analysis most correctly applies Guo et al.'s framework?

A. A multi-agent system is appropriate because LLMs work best when their roles are divided — a researcher, a writer, and an editor are always better than a single generalist.

B. A multi-agent system is likely not justified for this task: a one-page briefing does not exceed a single agent's context window, does not require parallel execution, and can be drafted and critiqued within a single advanced agent's ReAct loop — coordination overhead would add latency and token cost with no measurable quality benefit.

C. A multi-agent system is appropriate because the briefing involves multiple domains of knowledge, which justifies task specialization even for short documents.

D. The decision cannot be made without knowing the underlying LLM's context window size, since context window capacity is the primary criterion for MAS selection.

> **Correct Answer: B**
>
> ✅ **B is correct.** Guo et al. are explicit that MAS "should only be considered when the task has specific requirements that a single agent cannot handle well." A one-page executive briefing satisfies none of the five justification conditions: (1) it does not exceed any modern LLM's context window; (2) while writing involves multiple skills, a capable LLM can handle drafting and self-critique in a single pass; (3) there are no independent sub-tasks that would benefit from parallelization; (4) cross-agent quality control adds value only when the single-agent critique mechanism is demonstrably insufficient; and (5) the scale does not exceed single-agent capability. Adding a MAS for this task introduces coordination overhead — additional token cost, latency, and engineering complexity — for no measurable quality return.
>
> ❌ **A is incorrect.** The claim that "specialized agents are always better than a single generalist" directly contradicts Guo et al.'s position. The paper explicitly states that "a well-designed single agent will often outperform a poorly designed multi-agent system." Role division is beneficial only when the task structure makes specialization necessary — not as a default architectural preference.
>
> ❌ **C is incorrect.** Involving multiple knowledge domains is not itself a justification for MAS. A capable LLM integrates knowledge across domains by design. Task specialization is justified when sub-tasks require "different expertise, prompting strategies, or tool sets" that a generalist cannot handle reliably — not merely when a task involves more than one topic.
>
> ❌ **D is incorrect.** Context-window capacity is one of the five justification conditions, but it is neither the only one nor the primary criterion. A task must be assessed against all five. This task meets none of them, whatever the context size.


---

**Question 2.** Wooldridge and Jennings (1995) identify sociability as one of the four defining properties of an intelligent agent. In an LLM-based multi-agent system, which mechanism most directly implements sociability?

A. The agent's ability to generate fluent natural language responses to user queries — a prerequisite for communicating with humans and other agents.

B. The agent's capacity to exchange structured messages, shared state updates, or tool call results with other agents in the system, enabling coordinated action toward a shared objective.

C. The agent's access to the internet and external APIs, which allows it to gather information on behalf of the multi-agent system.

D. The agent's instruction-following capability — the ability to execute tasks specified by a supervisor agent without requiring clarification.

> **Correct Answer: B**
>
> ✅ **B is correct.** Wooldridge and Jennings define sociability as the capacity to interact with other agents "using an agent communication language" — a formal or structured mechanism that enables agents to exchange information, coordinate actions, and work toward shared goals. In LLM-based MAS, sociability is implemented through: shared state schemas (LangGraph, where agents read from and write to a typed state object), natural language message exchange (AutoGen, where agents communicate via conversational messages), or structured role handoffs (MetaGPT and CrewAI, where agents pass structured outputs to the next stage). The defining feature is not the communication medium but the capacity for inter-agent coordination toward shared objectives.
>
> ❌ **A is incorrect.** Generating fluent natural language is a property of the underlying LLM — it is present in any LLM-based system, including single-agent systems, regardless of whether the system is multi-agent. Sociability is specifically about inter-agent communication, not communication with human users, and is not reducible to language generation capability.
>
> ❌ **C is incorrect.** External API access is a tool-use capability — it relates to what Wooldridge and Jennings call "pro-activeness" (taking initiative to gather information) or the agent's action repertoire. It is not sociability. An agent can have extensive tool access without any capacity for inter-agent communication, and vice versa.
>
> ❌ **D is incorrect.** Instruction-following describes the agent's responsiveness to a supervisor's directives — a property that partially overlaps with reactivity (responding to environmental inputs) but is not sociability. Sociability requires bidirectional communication and coordination capability, not merely the ability to follow instructions received from above.

---

**Question 3.** A research team needs to analyze 500 scientific papers for a literature review. Each paper must be read, summarized, and have its key claims extracted before cross-paper synthesis. Which pair of conditions from the chapter's five-condition table most directly justifies a multi-agent architecture here?

A. Task specialization and cross-agent quality control. 

B. Context window limitation and parallel execution. The corpus far exceeds any single context window, and per-paper extraction is independent, so subsets can be processed concurrently before synthesis. 

C. Scale beyond single-agent capability only, because 500 papers is simply a large workload. 

D. Context window limitation only, because parallelism is a convenience rather than a justification.


> **Correct Answer: B**
>
> ✅ **B is correct.** The corpus cannot fit in one context, and the per-paper work is independent, which is what makes distribution and concurrency possible. A single agent could in principle work through the papers sequentially or with retrieval, so the case for a multi-agent design rests on both conditions together: the context limit forces division of the work, and independence makes parallel processing effective.
>
> ❌ **A Specialization and critic review might improve quality but are not what makes the task unmanageable for one agent.
>
> ❌ **C "Scale" is too general. Here the specific constraints are the context limit and independence. 
>
> ❌ **D Independence of sub-tasks is a legitimate condition in its own right (parallel execution.

---

**Question 4.** Hutchins (1995) argues in *Cognition in the Wild* that complex cognitive work in human organizations is routinely distributed across individuals and artifacts, with no single participant holding all relevant information. Which structural property of a LangGraph supervisor-worker system most directly instantiates Hutchins' distributed cognition model?

A. The supervisor agent uses an LLM to reason, which distributes cognition across the LLM's billions of parameters — a form of distributed representation analogous to distributed organizational knowledge.

B. The shared state schema distributes information across all agents — no single agent holds the full task context simultaneously; the supervisor holds decomposition results, each worker holds only its sub-task, and the final response is assembled from all agents' contributions.

C. The LangGraph framework itself distributes computation across multiple CPU cores during graph compilation, paralleling how human organizations distribute physical labor.

D. The conditional edge routing function distributes decision-making between the supervisor agent and the Python runtime — a form of human-machine cognitive distribution.

> **Correct Answer: B**
>
> ✅ **B is correct.** Hutchins' key insight is that cognition is distributed across participants and artifacts — no single participant holds all the information needed for the task; knowledge is partitioned across roles, documents, and tools. In a LangGraph supervisor-worker system, this maps precisely to the state schema: the supervisor holds the decomposed task structure but not the specialist knowledge; each worker holds deep knowledge in its domain but not the global task context; the final response is synthesized from all agents' contributions. No single agent holds the complete picture at any point — the "intelligence" of the system is distributed across the state object and the agents that read from and write to it. This structural parallel is why Hutchins' 30-year-old organizational theory remains analytically relevant to contemporary MAS design.
>
> ❌ **A is incorrect.** Hutchins' distributed cognition refers to knowledge distributed across distinct cognitive actors and artifacts in a social system — not to internal distributed representation within a single computational device. The distribution of information across LLM parameters is a model architecture property, not an instantiation of distributed cognition in Hutchins' sense.
>
> ❌ **C is incorrect.** Parallel CPU execution is a hardware-level computational property, not a cognitive or organizational distribution in Hutchins' sense. Hutchins is analyzing how knowledge and cognitive work are divided across socially distinct agents — not how computation is parallelized within a single machine.
>
> ❌ **D is incorrect.** The conditional edge routing function distributes control flow between the supervisor's LLM output and the Python runtime's routing logic — this is a software architecture property, not a cognitive distribution in Hutchins' sense. The division of decision-making between an LLM and a Python function is not analogous to the organizational distribution of knowledge across individuals with distinct roles and information access.

---

**Question 5.** Guo et al. (2024) state that "coordination adds cost and complexity, so it should only be considered when the task has specific requirements that a single agent cannot handle well." A practitioner implements a four-agent system for a task that a single ReAct agent handles with 92% accuracy. The multi-agent system achieves 94% accuracy but requires 340% more tokens. Which response most correctly applies Guo et al.'s framework to this result?

A. The multi-agent system is clearly superior because it achieves higher accuracy, and accuracy is the primary criterion for production deployment.

B. The result is ambiguous and requires additional context: the 2-percentage-point accuracy gain must be evaluated against the deployment context's cost sensitivity, latency requirements, and whether the accuracy gain exceeds the threshold that justifies 340% coordination overhead in this specific use case.

C. The multi-agent system should be rejected because any coordination overhead ratio above 100% is economically unjustifiable in professional deployment.

D. The multi-agent system is clearly inferior because the 340% token increase exceeds the 2-point accuracy gain on any reasonable cost-benefit metric.

> **Correct Answer: B**
>
> ✅ **B is correct.** Guo et al.'s framework does not provide a universal threshold at which coordination overhead is or is not justified — it requires contextual analysis. A 2-point accuracy improvement (92% → 94%) with 340% coordination overhead might be justified in a high-stakes domain where every accuracy point has significant monetary or safety value (e.g., medical diagnosis, legal document review), but unjustified in a low-stakes context where the token cost directly translates to prohibitive API expense. The qualified recommendation the module requires must state the conditions under which the conclusion holds and the threshold values that would shift it — not simply compare raw numbers. This is what Guo et al. mean by evidence-based evaluation: context determines value, not absolute metric values.
>
> ❌ **A is incorrect.** Treating accuracy as the sole criterion ignores the coordination overhead ratio entirely. Guo et al. explicitly frame MAS evaluation as a cost-benefit analysis where token cost, latency, and engineering complexity are legitimate production constraints that must be weighed against accuracy gains.
>
> ❌ **C is incorrect.** There is no universal coordination overhead threshold in Guo et al.'s framework. A 340% overhead might be completely acceptable in a use case where the task runs once per week and the single-agent cost is trivially small. The threshold for acceptability is deployment-context-specific, not architecturally universal.
>
> ❌ **D is incorrect** as a categorical claim. Declaring the system "clearly inferior" requires a cost-benefit conclusion that is necessarily context-dependent. In a domain where a 2-point accuracy gain prevents costly errors — a medical screening system, a fraud detection pipeline — the economics may clearly favor the multi-agent approach. "Clearly inferior" is the kind of unqualified conclusion that Guo et al.'s critical evaluation framework is designed to prevent.

---

## Chapter 2 Quiz — How Do Agents Coordinate With One Another?

*Based on Reading Guide 2: Hong et al. (2024) MetaGPT, Stone & Veloso (2000), Wu et al. (2024) AutoGen*

---

Question 1. A team must produce a weekly market report. Data collection, cleaning, analysis, and drafting must happen in that order, and each stage's output is a well-defined table or text that the next stage consumes. Which coordination pattern fits best, and what is its main failure point?

A. Peer Collaboration Network. It is flexible, but outputs can contradict each other. 

B. Role-Based Sequential Pipeline. The stages depend on each other in a fixed order. A failure at any stage propagates forward. 

C. Market-Mechanism Allocation. It scales best, but the broker is a single point of failure. 

D. Hierarchical Supervisor-Worker. It is the only pattern that supports centralized quality control.

> **Correct Answer: B**
>
> ✅ **B is correct.** The task has a natural sequential structure with clearly defined stage outputs, which is the pipeline pattern's fit condition. Its characteristic weakness is propagation: a bad stage output corrupts everything downstream, so each handoff needs a defined condition or check. 
> 
> ❌ A — Peer networks suit interdependencies that are complex or unknown at design time. Here the dependencies are known and linear. 
>
> ❌ C — Market allocation suits heterogeneous tasks with fluctuating worker availability, not a fixed sequence. 
>
> ❌ D — A supervisor could coordinate this, but the task does not require central decomposition, and the claim that it is "the only" pattern with quality control is false (a critic stage can provide it in a pipeline).


---

**Question 2.** Hong et al. (2024) describe MetaGPT's design principle of defining explicit input-output schemas for each agent role. A practitioner argues: "If we use capable LLMs, we don't need to specify schemas — the agents will figure out the format from context." Which response most precisely refutes this argument using Hong et al.'s framework?

A. Capable LLMs are inconsistent in their output formats across runs, making implicit schemas unreliable regardless of model capability.

B. Schema specification is not about LLM capability — it is about making inter-agent interfaces explicit and deterministic so that structural failures (parsing errors, format mismatches) are detectable at design time rather than discovered as silent runtime failures that corrupt downstream stages.

C. Schemas are required by the LangGraph API — add_conditional_edges() cannot route correctly without typed schema fields to inspect.

D. The practitioner is correct — with GPT-4 class models, implicit schemas are sufficient for most production use cases; explicit schemas are only necessary for smaller, less capable models.

> **Correct Answer: B**
>
> ✅ **B is correct.** Hong et al.'s schema specification principle is not a compensation for LLM capability limitations — it is an architectural discipline that provides determinism and detectability. Even a highly capable LLM will produce format variations across runs (especially for complex structured outputs), and those variations propagate silently through a pipeline without explicit validation. More importantly, explicit schemas make inter-agent interfaces a contractual design artifact: when a schema mismatch occurs, the system can detect and report it rather than passing malformed data forward. This is analogous to function signatures in software engineering — strongly typed interfaces catch errors at design time, not after they have corrupted production data. The principle applies regardless of model capability.
>
> ❌ **A is incorrect** as the primary argument. While LLM output inconsistency is real, framing the schema argument primarily around model unreliability is weaker than the architectural argument. Even a perfectly consistent LLM that always produces valid output would benefit from explicit schemas because they make inter-agent contracts explicit, auditable, and verifiable — not because the LLM might fail.
>
> ❌ **C is incorrect.** LangGraph's `add_conditional_edges()` does not require typed schema fields in a strict API sense — it routes based on the return value of a Python routing function that can inspect any state field. The argument for schema specification is architectural (Hong et al.'s design principle), not a framework API requirement.
>
> ❌ **D is incorrect.** This option contradicts Hong et al.'s design philosophy and mischaracterizes the purpose of schemas. Schema specification is a professional discipline for reliable systems engineering — it is more important, not less important, in production deployments with high-capability models, where the costs of silent failures are higher. The practitioner's argument is the kind of "we'll handle it with better prompting" reasoning that the chapter lesson explicitly identifies as insufficient for structural problems.

---

**Question 3.** Stone and Veloso (2000) describe the contract net protocol as a coordination mechanism where tasks are advertised, agents bid for them, and a broker assigns them. The Market-Mechanism Allocation pattern in modern LLM-based MAS is described as "inspired by the contract net protocol." Which statement correctly identifies the most significant departure of modern LLM-based market-mechanism systems from the classical contract net protocol?

A. Modern systems use LLMs instead of rule-based agents, so the bidding logic is now probabilistic rather than deterministic — LLMs cannot provide formal bid values.

B. Modern systems typically lack a formal bidding language and structured bid evaluation mechanism; instead, task assignment is often based on capability declarations (system prompts) rather than dynamic, per-task competitive bids — eliminating the competitive allocation property that defines the classical protocol.

C. Modern systems run on cloud infrastructure rather than distributed robotics systems, which changes the latency profile but not the fundamental coordination mechanism.

D. Modern systems do not use a broker — the task queue is managed by the orchestration framework's scheduler, which assigns tasks randomly rather than based on agent capabilities.

> **Correct Answer: B**
>
> ✅ **B is correct.** The defining feature of the contract net protocol is dynamic, per-task competitive bidding: for each task, agents evaluate it, determine their capability and availability, submit a bid, and the broker selects the best-fit agent. Modern LLM-based systems that implement market-mechanism allocation typically do not support this dynamic bidding process — LLMs cannot reliably evaluate a task specification and produce a structured, comparable bid. Instead, capability declaration is done at system initialization through system prompts that describe each agent's specialization, and assignment is based on matching task type to declared capability rather than competitive per-task evaluation. This departures from the classical protocol in a way that reduces dynamic adaptability — a key property of the contract net — while retaining the queue-based task distribution structure.
>
> ❌ **A is incorrect.** The distinction between probabilistic and deterministic reasoning is a real property of LLM-based systems, but it is not the most significant departure from the contract net protocol. Probabilistic reasoning affects bid quality; the more fundamental departure is the absence of structured bidding altogether — without formal bids, there is nothing to evaluate probabilistically.
>
> ❌ **C is incorrect.** Infrastructure (cloud vs. distributed robotics) affects latency and deployment context but does not change the coordination mechanism. The contract net protocol could, in principle, be implemented on cloud infrastructure with the same competitive bidding properties. The departure is in the protocol design, not the deployment environment.
>
> ❌ **D is incorrect.** Modern market-mechanism systems do use a broker (or equivalent task dispatcher) — the departure from the classical protocol is in the bidding process, not the broker's role. The chapter lesson explicitly describes the broker as "assigning tasks to the appropriate agent" in the modern pattern; the departure is that assignment is based on static capability declarations rather than dynamic per-task competitive bids.

---

**Question 4.** The chapter lesson states that the Peer Collaboration Network pattern is appropriate for "tasks where interdependencies are complex, non-linear, or not fully known at design time." A practitioner is designing a system to coordinate three LLM agents working on an open-ended strategic planning problem where the agents' conclusions may influence each other's reasoning. Which specific failure risk of the Peer Collaboration Network pattern must the practitioner address before deployment?

A. Sequential bottleneck — if one agent produces output faster than others, the pipeline will be rate-limited by the slowest agent, requiring load balancing.

B. Supervisor overload — without a central coordinator, no agent can decompose the task effectively, producing agents that work on overlapping sub-problems.

C. Emergent contradictory outputs — without explicit conflict resolution mechanisms, agents in a peer network may reach conclusions that contradict each other, and no architectural component exists to arbitrate; the system may present conflicting recommendations without a synthesis mechanism.

D. Context window saturation — peer collaboration networks share all messages across all agents, rapidly filling each agent's context window and degrading performance.

> **Correct Answer: C**
>
> ✅ **C is correct.** The chapter lesson explicitly identifies "contradictory outputs arising without explicit conflict resolution" as the key failure point of the Peer Collaboration Network pattern. When agents communicate horizontally without a central arbiter, each agent may develop reasoning that logically contradicts another agent's conclusions — and the peer network provides no architectural mechanism to detect, arbitrate, or synthesize these contradictions. The practitioner must either: (1) add an explicit synthesis agent whose role is to identify and resolve contradictions across peer outputs before producing a final recommendation; (2) define conflict resolution rules in each agent's system prompt (though this is a partial fix, not a structural one); or (3) consider whether a hierarchical pattern with a supervisor responsible for synthesis is more appropriate for a task where conclusions must be integrated into a coherent final output.
>
> ❌ **A is incorrect.** Sequential bottleneck is a failure mode of the Role-Based Sequential Pipeline pattern — not the Peer Collaboration Network. In a peer network, agents communicate in all directions and do not have a strict sequential execution order; there is no pipeline stage to bottleneck.
>
> ❌ **B is incorrect.** Supervisor overload is a failure mode of the Hierarchical Supervisor-Worker pattern, where the central supervisor becomes a processing bottleneck. The Peer Collaboration Network has no supervisor; its failure modes arise from the absence of centralized coordination, not from overloading a coordinator.
>
> ❌ **D is incorrect.** While context window management is a real concern in any multi-agent system, it is not the defining structural failure risk of the peer collaboration pattern. Message flooding can be managed architecturally through selective message routing. The more fundamental and architecturally distinctive failure risk is contradictory outputs without resolution — which is inherent to the pattern's distributed, non-hierarchical structure and cannot be managed through context window optimization.

---



**Question 5.** Hong et al.'s MetaGPT evaluation shows that the role-based sequential pipeline produces higher-quality software artifacts than single-agent GPT-4 on HumanEval benchmarks. The chapter lesson warns that the sequential pipeline's specific failure point is "a failure at any stage propagates forward and may corrupt all subsequent stages." Which structural mechanism does Hong et al.'s MetaGPT implement to mitigate this propagation risk, and what is its limitation?

A. MetaGPT uses LLM self-correction at each stage — before passing output to the next agent, each agent is instructed to verify its own output for errors; the limitation is that self-correction is unreliable for logical errors that the generating agent cannot detect in its own reasoning.

B. MetaGPT uses a shared message pool that stores all agents' outputs, allowing downstream agents to reference any prior stage's output directly — mitigating some propagation failures by giving downstream agents access to the original upstream output, not only the immediately preceding stage's processed output; the limitation is that this creates a departure from strict sequential pipeline architecture and introduces the need to manage message pool growth.

C. MetaGPT uses human-in-the-loop checkpoints at each stage transition — a human reviewer approves each stage's output before it is passed forward; the limitation is that this eliminates the automation benefit that makes MAS valuable.

D. MetaGPT caps the number of revision cycles at each stage; the limitation is that the cap may stop the pipeline before a correctable error is fixed.


> **Correct Answer: B**
>
> ✅ **B is correct.** MetaGPT's shared message pool is the specific architectural mechanism that partially mitigates linear propagation risk. In a strict sequential pipeline, the analyst only receives the researcher's output — if the researcher's output is flawed, the analyst has no access to the original task specification or earlier context. MetaGPT's shared pool makes all prior stages' outputs available to all subsequent agents, allowing a downstream agent to reference the original specification and detect divergence from it even if the intermediate stage corrupted its output. The limitation is structural: the shared message pool introduces cross-stage dependencies that are not explicit in the pipeline's directed graph, making the system's behavior harder to reason about, and the pool grows with each message, consuming context window space.
>
> ❌ **A is incorrect.** MetaGPT does not implement LLM self-correction as its primary propagation mitigation — self-correction is an optional prompting strategy, not a structural mechanism of the MetaGPT architecture. While self-correction can be added to any pipeline, it is not the specific mechanism Hong et al. describe as addressing propagation risk.
>
> ❌ **C is incorrect.** MetaGPT is designed as an automated system — it does not implement mandatory human-in-the-loop stage checkpoints as its primary reliability mechanism. Human review is available as an optional override but is not the architectural mechanism that addresses propagation.
>
> ❌ D is incorrect. A cap on revision cycles addresses endless revision loops, not the propagation of an error from one stage to the next. Those are different failure types.


---

## Chapter 3 Quiz — The Three Orchestration Frameworks: LangGraph, AutoGen, and CrewAI

*Based on Reading Guide 3: LangGraph Documentation, Wu et al. (2024) AutoGen, Guo et al. (2024), CrewAI Documentation, LangChain Video*

---

**Question 1.** In a LangGraph supervisor-worker system, the supervisor node sometimes returns without writing a value to state["subtask"]. The worker node reads state.get("subtask") and, when it gets None, silently produces an empty result that is passed on. What is the architectural cause, and what is the structural fix?

A. The worker's prompt does not tell it how to handle None. Add that instruction. 

B. The state schema has no guarantee that the field is populated, and no node validates it before use. Declare the field in the schema, give it an explicit default, and add a validation check (or a conditional edge to an error handler) before the worker runs. 

C. compile() sometimes fails to pass state between nodes. Re-run compile(). 

D. The worker starts before the supervisor finishes. Add a delay.

> **Correct Answer: B**
>
> ✅ **B is correct.** The failure is a missing contract between nodes. Declaring the field, defaulting it, and validating it before use turns a silent failure into a detectable one. This is a structural fix. 
>
> ❌ A — Teaching the worker to tolerate None hides the symptom, and the worker still has no sub-task. 
>
> ❌ C — State passing between nodes is deterministic. 
> 
> ❌ D — Nodes in a graph run in order; a delay does not address a missing value.


---

**Question 2.** The LangGraph documentation distinguishes between `add_edge()` (deterministic routing) and `add_conditional_edges()` (dynamic routing). A practitioner building the the Guided Lab (Phase 2, logging step) system must route to either the specialist node or END depending on whether the specialist has completed its task. Which statement correctly explains why `add_conditional_edges()` is architecturally necessary rather than merely convenient for this routing decision?

A. `add_conditional_edges()` is required by the LangGraph API whenever a graph has more than two nodes — it is a structural requirement, not a design choice.

B. The routing decision depends on the runtime value of a state field (`state['specialist_output']`) that is only known after the supervisor node has executed — a deterministic edge cannot inspect runtime state, so conditional routing is architecturally required for any decision that depends on state values produced during execution.

C. `add_conditional_edges()` is more efficient than `add_edge()` because it avoids unnecessary node invocations — a deterministic edge would always invoke both the specialist and END nodes, doubling the execution cost.

D. The LangGraph compiler cannot validate `add_edge()` routing for graphs with cycles, so `add_conditional_edges()` must be used whenever the graph contains a loop back to an earlier node.

> **Correct Answer: B**
>
> ✅ **B is correct.** The routing decision — whether to proceed to the specialist or terminate — depends on whether `state['specialist_output']` has been populated. This value is only known at runtime, after the supervisor node has executed and the specialist has (or has not) produced output. `add_edge()` creates a static, compile-time routing rule: "always go from node A to node B." It cannot inspect runtime state. `add_conditional_edges()` creates a runtime routing function: "call this Python function with the current state and use its return value to determine the next node." For any routing decision that depends on what happened during execution — the content of a state field, the output of an LLM call, the count of prior revisions — conditional routing is architecturally required, not merely preferable.
>
> ❌ **A is incorrect.** The LangGraph API does not require `add_conditional_edges()` for graphs with more than two nodes. Graphs with deterministic linear flow can use `add_edge()` throughout, regardless of node count. The distinction is about routing logic, not graph size.
>
> ❌ **C is incorrect.** `add_conditional_edges()` does not improve efficiency by avoiding node invocations — it routes to exactly one node per invocation (the one returned by the routing function). It does not execute multiple nodes or avoid any execution that `add_edge()` would have triggered. The efficiency argument is factually incorrect.
>
> ❌ D is incorrect. Cycles can be built with either edge type. Conditional edges are needed when the next node depends on the runtime state. compile() checks graph structure (for example, that edges refer to defined nodes), not whether a loop will terminate.

---

**Question 3.** Guo et al. (2024) recommend that "production deployments instrument multi-agent systems with full execution logging — recording every agent invocation, every message passed, and every state transition." A developer argues that logging adds latency and storage overhead that is not justified for a well-tested system. Which counter-argument most precisely applies Guo et al.'s recommendation?

A. Logging is required by enterprise compliance standards, making it a regulatory requirement rather than an optional engineering choice.

B. Even a well-tested system will encounter input distributions at runtime that differ from its test cases; execution logs are the only mechanism that allows a developer to diagnose whether an observed output failure arose from a coordination failure (an architectural issue) or a generation failure (a model capability issue) — without logs, these two failure types are indistinguishable from the final output alone.

C. Logging overhead is negligible for LLM-based systems because LLM inference latency dominates total execution time; the marginal cost of writing log entries is imperceptible relative to the inference calls.

D. Guo et al. recommend logging because multi-agent systems are inherently unreliable, so practitioners should always expect failures and treat logging as a mandatory incident response mechanism.

> **Correct Answer: B**
>
> ✅ **B is correct.** Guo et al.'s recommendation is grounded in a specific diagnostic necessity: coordination failures and generation failures produce similar observable symptoms (incorrect final output) but require fundamentally different remediation. A coordination failure (e.g., an agent receiving a malformed handoff) requires architectural intervention; a generation failure (e.g., an LLM producing an incorrect answer despite correct input) requires prompt or model-level intervention. Without execution logs showing what each agent received as input and produced as output, it is impossible to determine which type of failure occurred. This diagnostic necessity applies to well-tested systems encountering novel inputs, not only to unreliable systems. The argument is analytical — about the information needed for correct diagnosis — not regulatory or performance-based.
>
> ❌ **A is incorrect.** While compliance requirements may mandate logging in some regulated industries, Guo et al.'s argument is architectural and diagnostic — it is not primarily a regulatory compliance argument. The recommendation applies to all production MAS deployments regardless of regulatory context.
>
> ❌ **C is incorrect.** The latency argument may be empirically true for many systems, but it does not address the developer's core concern about storage overhead and is not Guo et al.'s argument for logging. Even if logging had significant overhead, the diagnostic necessity (B) would still apply. Dismissing the overhead concern empirically without addressing the analytical reason for logging misses the more important argument.
>
> ❌ **D is incorrect.** Guo et al. do not characterize multi-agent systems as "inherently unreliable" — they characterize them as systems whose failures require specific diagnostic capabilities that final-output inspection cannot provide. The recommendation is about diagnostic precision, not about pessimistic reliability assumptions.

---

**Question 4.** A team must choose between CrewAI and LangGraph for a pipeline whose revision loop must be capped and whose every handoff must be logged for later review. Which assessment best applies the observability and customization dimensions?

A. CrewAI, because its role/goal definitions are easier to read and therefore easier to audit. 

B. LangGraph, because its explicit state schema and conditional edges let you log every state transition and enforce the revision cap in routing logic. CrewAI's higher-level abstractions give less direct control over, and visibility into, this flow unless you add custom logging. 

C. They are equivalent, since both can call Python's logging module. 

D. CrewAI, because it needs fewer lines of code and verbosity is the most important criterion.

> **Correct Answer: B**
>
> ✅ **B is correct.** The requirements (capped revisions, per-handoff logging) are about control and visibility. LangGraph exposes them directly. CrewAI trades some of that control for speed of development, which is the right choice in other contexts (for example, quick prototypes). 
>
> ❌ A — Readability of role definitions is not the same as an inspectable execution trace. 
> 
> ❌ C — Logging can be added to either, but the amount of effort and the granularity of what is captured differ. 
>
> ❌ D — Fewer lines of code help development speed but do not satisfy the stated requirements.


---

**Question 5.** The LangChain video demonstrates two multi-agent architectures — swarm and supervisor — using LangGraph with Ollama. The supervisor architecture uses a routing LLM call to decide which specialist to invoke next. What is the specific architectural risk of using an LLM to make routing decisions, and what is the most robust structural mitigation?

A. LLM-based routing is slow because it requires an additional inference call per routing decision; the mitigation is to cache routing decisions for repeated queries to avoid redundant inference.

B. LLM-based routing is non-deterministic: the same state may produce different routing decisions across runs depending on the LLM's sampling behavior, making system behavior difficult to reproduce, test, and audit; the most robust mitigation is to implement routing as a deterministic Python function that inspects typed state fields rather than delegating the decision to an LLM — or to constrain the routing LLM to structured output (e.g., a JSON object with a `next_agent` field) and validate its output before acting on it.

C. LLM-based routing may route to agents that do not exist in the StateGraph, causing a KeyError at runtime; the mitigation is to add a try-except block around the routing function call.

D. LLM-based routing requires a more capable and expensive model than the specialist agents, increasing the cost of the supervisor node disproportionately; the mitigation is to use a smaller, faster model for routing decisions only.

> **Correct Answer: B**
>
> ✅ **B is correct.** The Reading Guide identifies LLM-based routing non-determinism as the specific risk: the supervisor LLM inspects the current state and produces a routing decision as natural language output (e.g., "route to the research specialist"), but this output may vary across runs for identical inputs due to the LLM's temperature setting and sampling stochasticity. In a system where routing correctness is a reliability requirement, non-deterministic routing makes the system behavior difficult to test (test results may not reproduce), audit (the execution trace may differ from previous runs for the same input), and debug (a routing failure may not reproduce in a debug run). The mitigations are: (1) implement routing as a deterministic Python function that inspects state fields (e.g., `if state['subtask_type'] == 'research': return 'researcher'`); or (2) constrain the routing LLM to structured output and validate the output against the set of valid node names before acting on it — a partial mitigation that retains LLM flexibility while reducing the risk of invalid or inconsistent routing decisions.
>
> ❌ **A is incorrect.** Routing latency from an additional LLM inference call is a real cost, but caching routing decisions is not the appropriate mitigation — routing decisions are state-dependent, and the same query state may legitimately require different routing at different points in a conversation or task. Caching a routing decision from a prior run and applying it to a different state is architecturally incorrect.
>
> ❌ **C is incorrect.** A KeyError from routing to a non-existent node is a real implementation risk, but it is not the primary architectural risk of LLM-based routing. This error would occur only if the routing LLM produces a node name not registered in the StateGraph — a specific implementation failure that would manifest on the first test run and is easily caught. The more significant and persistent risk is non-determinism, which may not be obvious from initial testing.
>
> ❌ **D is incorrect.** Model cost differential is a valid engineering consideration for production deployments, but it is a resource optimization concern, not the primary architectural risk of LLM-based routing. The primary architectural risk — non-determinism and its implications for reproducibility and auditability — exists regardless of whether the routing model is expensive or cheap.

---

## Chapter 4 Quiz — Coordination Failure Taxonomy

*Based on Reading Guide 4: Cemri et al. (2026) MAST, Wooldridge & Jennings (1995), Stone & Veloso (2000)*

---

**Question 1.** In a three-role pipeline (Researcher → Analyst → Critic), the critic approves analyst outputs even when they contain factual errors contradicting the research. Which MAST failure mode is this, and what is the correct mitigation?

A. "Ignored Other Agent's Input" — require the critic to explicitly reference the researcher's output in its evaluation.

B. "Incorrect Verification" — use multiple independent verifiers and require verification against a structured checklist that cross-references analyst claims against the research output.

C. "Disobey Task Specification" — use structured output schemas that enforce the required verification format.

D. "Reasoning-Action Mismatch" — add a step comparing the critic's stated plan to its executed action.

> **Correct Answer: B**
>
> ✅ **B is correct.** This is "Incorrect Verification" (9.1%) — the verifier accepts flawed output as correct. The critic performs its evaluation but produces a wrong judgment because its criteria don't include factual consistency. The mitigation: use multiple independent verifiers and verify against all criteria in a structured checklist cross-referencing the research output.
>
> ❌ **A is incorrect.** "Ignored Other Agent's Input" describes an agent disregarding another's information during execution. Here the critic evaluates the analyst's work — it isn't ignoring input, it's verifying incorrectly.
>
> ❌ **C is incorrect.** "Disobey Task Specification" means the agent deviates from its instructions. The critic may be following its instructions — the instructions themselves are incomplete (missing a factual check criterion).
>
> ❌ **D is incorrect.** "Reasoning-Action Mismatch" means an agent says one thing but does another. The scenario describes incorrect judgment, not a disconnect between plan and action.

---

**Question 2.** A pipeline enters an infinite revision loop. The critic never approves the analyst's output. A practitioner proposes telling the critic to "be less strict" in its prompt. Which diagnosis and fix are correct?

A. Step Repetition. Remove the critic. 

B. Unaware of Termination Conditions. The routing logic has no exit other than approval. Add a revision_count state field and a hard stop in the routing function (for example, end after two revisions). A prompt change may lower the rejection rate but cannot guarantee termination. 

C. Loss of Conversation History. Add external memory. 

D. Disobey Role Specification. Narrow the critic's tools.

> **Correct Answer: B**
>
> ✅ **B is correct.** The system has no explicit termination criterion beyond approval. A structural stop (a revision cap) guarantees termination. A prompt nudge only changes probabilities. 
>
> 
> ❌ A — Step Repetition means repeating the same action without progress. Here each revision differs, and the loop persists because nothing ends it. 
>
> ❌ C — The problem is not lost context. 
> 
> ❌ D — The critic is not acting outside its role.


---

**Question 3.** Cemri et al. (2026) studied 150 interaction traces across six frameworks. Which statement best describes the MAST taxonomy's scope?

A. MAST covers all possible MAS failure modes exhaustively.

B. MAST's 14 failure modes were derived from systematic analysis of observed failures across multiple frameworks; the taxonomy is validated for coverage within that dataset but may not capture failure modes in future architectures.

C. MAST applies only to LangGraph-based systems.

D. MAST's three categories map one-to-one to the three frameworks (LangGraph, AutoGen, CrewAI).

> **Correct Answer: B**
>
> ✅ **B is correct.** MAST is empirically grounded — derived from coding real failures, validated for inter-rater reliability, and scoped to the observed dataset. The authors do not claim exhaustiveness for all future systems.
>
> ❌ **A is incorrect.** Proving a taxonomy is exhaustive would require demonstrating no other failure modes exist — the paper does not claim this.
>
> ❌ **C is incorrect.** MAST is framework-agnostic, analyzing failures across six different frameworks.
>
> ❌ **D is incorrect.** The three categories are failure types, not framework labels. Any framework can exhibit any failure category.

---

**Question 4.** An analyst agent states in its reasoning trace: "I will focus on the three key findings from the research." It then produces output covering five unrelated topics. Under MAST, which failure mode is this, and what mitigation addresses it?

A. "Task Derailment" — insert periodic objective-check gates that compare output against the original task goal.

B. "Reasoning-Action Mismatch" — add a verification step that compares the agent's stated plan to its executed action and flags discrepancies before passing output downstream.

C. "Disobey Task Specification" — use structured output schemas that enforce the required format.

D. "Information Withholding" — design agents with explicit output schemas that mandate passing all relevant context forward.

> **Correct Answer: B**
>
> ✅ **B is correct.** "Reasoning-Action Mismatch" (13.2%) — the second most prevalent failure mode overall — describes exactly this: the agent's stated reasoning ("focus on three findings") does not match its action (covers five unrelated topics). The mitigation: add a verification step comparing plan to output before handoff.
>
> ❌ **A is incorrect.** "Task Derailment" is collective drift away from the objective across multiple agents. This scenario is a single agent's internal disconnect between plan and action.
>
> ❌ **C is incorrect.** "Disobey Task Specification" means deviating from assigned instructions. Here the agent's own reasoning is correct — it's the action that diverges from its own plan, not from external instructions.
>
> ❌ **D is incorrect.** "Information Withholding" is about failing to share relevant information with other agents, not about internal plan-action inconsistency.

---

**Question 5.** A pipeline completes a research task successfully, but the researcher agent continues executing — generating additional summaries, re-querying sources, and appending redundant content to the output. Which MAST failure mode is this, and what is the correct mitigation?

A. "Step Repetition" — track executed actions in a state log and halt after N identical steps.

B. "Premature Termination" — add a high-level objective verifier that checks whether the goal is satisfied.

C. "Unaware of Termination Conditions" — define explicit completion criteria in the task prompt and add a post-step check that evaluates whether those criteria have been met.

D. "Task Derailment" — insert objective-check gates to prevent drift from the original goal.

> **Correct Answer: C**
>
> ✅ **C is correct.** "Unaware of Termination Conditions" (12.4%) — the third most prevalent failure mode — describes an agent continuing after the task is complete because it lacks explicit criteria for recognizing when to stop. The mitigation: define completion criteria and add a post-step evaluation gate.
>
> ❌ **A is incorrect.** "Step Repetition" is repeating the same action without progress. This agent is doing different things (summaries, re-queries, appending) — it's not stuck in a loop, it simply doesn't know when to stop.
>
> ❌ **B is incorrect.** "Premature Termination" is the opposite problem — stopping too early. This agent stops too late.
>
> ❌ **D is incorrect.** "Task Derailment" is collective drift from the objective. This agent stays on-topic (still doing research) — it just doesn't recognize the task is already done.

---

## Chapter 5 Quiz — Evidence-Based Benchmarking: When Does Multi-Agent Add Value?

*Based on Reading Guide 5: Wu et al. (2024) AutoGen, Hong et al. (2024) MetaGPT*

---

**Question 1.** A benchmark produces: Multi-agent pipeline — accuracy 4.2/5, tokens 18,400, latency 47s. Single ReAct agent — accuracy 3.9/5, tokens 4,200, latency 12s. What is the coordination overhead ratio, and how should it be interpreted?

A. (18,400 − 4,200) / 4,200 = 338%. The pipeline used 338% more tokens for a 7.7% accuracy gain. Whether this is justified depends on the deployment context — how much accuracy is worth relative to cost.

B. 18,400 / 4,200 = 438%. The pipeline used 4.38× more tokens, so it is always too expensive unless accuracy is the only criterion.

C. (4.2 − 3.9) / 4.2 = 7.1%. This measures accuracy improvement, not token overhead.

D. 47 / 12 = 3.9. Latency ratio is the correct metric because users care about speed more than cost.

> **Correct Answer: A**
>
> ✅ **A is correct.** (18,400 − 4,200) ÷ 4,200 = 338% relative token cost. The pipeline used about 4.4× the tokens for a 0.3-point (7.7%) accuracy gain. Whether this is justified depends on the deployment context. This is the relative token cost. The coordination share (tokens spent on agent-to-agent messages ÷ total tokens) needs the per-message token counts, which are not given here.
>
> ❌ **B is incorrect.** The formula is wrong (must subtract before dividing), and "always too expensive" is the kind of unqualified claim the module rejects. Context determines whether overhead is justified.
>
> ❌ **C is incorrect.** This formula calculates accuracy improvement, not coordination overhead. They are separate metrics.
>
> ❌ **D is incorrect.** Latency is a separate evaluation dimension, not the coordination overhead ratio. The overhead ratio specifically measures token cost.

---

**Question 2.** Wu et al.'s AutoGen paper shows MAS outperforms single-agent GPT-4 on code generation. What is the main limitation when generalizing these results to other tasks?

A. The results are invalid because Microsoft published the paper, creating a conflict of interest.

B. Code generation naturally decomposes into stages (spec → design → code → test) with clean handoffs between stages. Tasks that require holistic reasoning rather than decomposition may not show the same MAS advantage.

C. The evaluation is biased because single-agent GPT-4 is weaker than the multi-agent ensemble.

D. All published MAS benchmarks are unreliable, so practitioners must always run their own evaluations.

> **Correct Answer: B**
>
> ✅ **B is correct.** Code generation decomposes naturally into stages with well-defined outputs, which favors multi-agent designs, as MetaGPT's spec → design → code → test pipeline shows. Tasks that need holistic reasoning may not show the same advantage. 
>
> ❌ **A is incorrect.** Selection bias is about task selection, not author affiliation. The critique is that the chosen task happens to favor MAS, not that the authors are biased.
>
> ❌ **C is incorrect.** Wu et al. use the same underlying model for both conditions, so the comparison is fair. Performance differences are attributable to architecture, not model capability.
>
> ❌ **D is incorrect.** The critique is more targeted: results from easily decomposable tasks should not be assumed to generalize to all tasks. Published results are still informative within their scope.

---

**Question 3.** A student's evaluation report concludes: "The multi-agent pipeline scored 4.1 vs. 3.8 for single-agent, but used more tokens and time. Both approaches have trade-offs depending on context." What is wrong with this as a formal recommendation?

A. Nothing — acknowledging trade-offs is a balanced, professional recommendation.

B. It describes trade-offs but never makes a decision. A formal recommendation must commit to a position (e.g., "MAS is warranted for this task class when [conditions]"), specify the boundary conditions under which that position holds, and state what would change it.

C. It fails to calculate the coordination overhead ratio, which is required before making any recommendation.

D. It needs to be longer — at least 300 words of analysis.

> **Correct Answer: B**
>
> ✅ **B is correct.** A formal recommendation requires three things: (1) a clear position — is MAS warranted or not; (2) the conditions under which that position holds (e.g., "when accuracy gain > 0.3 points AND cost per query < $X"); (3) what would change the recommendation. "Both have trade-offs" delivers none of these — it is a description of results, not a recommendation a decision-maker can act on.
>
> ❌ **A is incorrect.** Acknowledging trade-offs is necessary context, but a recommendation must go further and commit to a course of action with stated conditions.
>
> ❌ **C is partially valid** but not the main issue. Calculating the ratio is required, but the primary failure is the absence of a committed position.
>
> ❌ **D is incorrect.** Quality is defined by analytical rigor, not word count. A concise recommendation with clear boundary conditions is better than a long description without a conclusion.

---

**Question 4.** MetaGPT benchmarks against both single-agent GPT-4 and another MAS framework (ChatDev). Why is comparing against another MAS framework valuable?

A. Conference reviewers require at least two baselines for publication.

B. It distinguishes "MAS is better than single-agent" from "this specific MAS design is better than other MAS designs." If MetaGPT outperforms ChatDev, the advantage is attributable to MetaGPT's specific architectural choices, not just multi-agent coordination in general.

C. It validates that the benchmark task is suitable for multi-agent systems.

D. More experimental conditions increase statistical power.

> **Correct Answer: B**
>
> ✅ **B is correct.** Comparing against a single agent only shows that MAS helps. Comparing against another MAS shows that MetaGPT's specific choices (role specification, shared message pool, sequential pipeline) are better than alternative MAS designs — a more precise and useful conclusion.
>
> ❌ **A is incorrect.** The advantage is analytical insight, not compliance with publication requirements.
>
> ❌ **C is incorrect.** Comparing two MAS on the same task doesn't address selection bias, which is about task choice.
>
> ❌ **D is incorrect.** Statistical power comes from more trials per condition, not more conditions.

---

**Question 5.** A practitioner benchmarks a document classification system (10,000 docs/day): single-agent 91% accuracy, multi-agent 93%, coordination overhead 180%. Which recommendation is most appropriate?

A. MAS is warranted — 2-point accuracy gain always justifies overhead for enterprise use.

B. MAS is not warranted — 180% overhead exceeds the 40% threshold, so the architecture should be simplified.

C. MAS may be warranted if the 2-point accuracy gain translates to enough business value to justify the token cost at 10,000 docs/day. Calculate cost-per-classification, check latency requirements, and test whether single-agent prompt optimization could close the accuracy gap before committing to MAS.

D. The benchmark is insufficient — at least 30 trials are needed before any recommendation is possible.

> **Correct Answer: C**
>
> ✅ **C is correct.** This is a qualified recommendation: it takes a conditional position, specifies what evidence would confirm it, and identifies a prerequisite (test prompt optimization first). At scale, 180% overhead is a specific dollar amount that must be weighed against what 2% more accurate classification is worth to the business.
>
> ❌ **A is incorrect.** "Always justifies" is an unqualified claim. A 2-point gain may matter little in low-stakes routing but matter greatly in high-stakes classification. Context determines value.
>
> ❌ **B is incorrect.** The 40% guideline applies to coordination share, not to relative token cost, and it is a signal to investigate simplification, not a veto. A 180% relative token cost may still be worthwhile if the accuracy gain has enough business value.

>
> ❌ **D is incorrect.** Statistical limitations should be noted as a qualifying condition, but "no recommendation possible" is too strong. A qualified recommendation can be made while acknowledging limited sample size.

---


Created: 07/23/2026 (C. Lizarraga) <br>
Updated: 10/14/2024 (C. Lizárraga)

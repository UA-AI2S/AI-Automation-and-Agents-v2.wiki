## Building AI Agents: Multi-Agent Systems and Orchestration

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Multi-Agent-Orchestration-Map.png" width=900>

*** 

This Activity Guide is your primary navigational document for Module 4. It describes — in step-by-step terms —
every reading, implementation task, benchmark, and submission you are expected to complete across the six units.
Module 4 addresses the next architectural frontier beyond single-agent reasoning: multi-agent systems (MAS) in
which multiple specialized agents coordinate, delegate, and critique each other's work to tackle problems that
exceed the capacity of any individual agent. You will build your first functional multi-agent systems using
LangGraph, compare them against AutoGen and CrewAI, diagnose coordination failures, and design an original
MAS architecture specification grounded in a professional workflow of genuine personal relevance.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Module4_Units_Plan.png" width=700>

(*) Unit 3 is formative (ungraded for points) but required to unlock Unit 4. Summative assessments: Coordination
Failure Diagnosis Report (Unit 5 Part A, 30%), Comparative Evaluation Report (Unit 5 Part B, 25%), MAS
Architecture Specification (Unit 6 final, 20%).

| Grade Weight Summary |
| :-- |
| Coordination Failure Diagnosis Report (Unit 5 , Part A), 30% of module grade — summative |
| Comparative Evaluation Report (Unit 5, Part B), 25% of module grade — summative |
| Module Portfolio: Framework Comparison + Benchmark Table + MAS Outline (Unit 4), Portfolio grade — required artifact collection |
| Concept Quiz (Unit 2), formative only — 80% threshold gates Unit 3 access |
| Guided Lab Submission: Colab Notebook + Role Specification (Unit 3), formative — required to unlock Unit 4 |

| INSTRUCTOR NOTE |
| :-- |
| Module 4's primary summative artifact — the MAS Architecture Specification — mirrors the professional deliverable an AI systems architect would produce when proposing a multi-agent system to an organizational stakeholder. Every unit builds toward this specification: readings provide the architectural taxonomy, labs provide implementation fluency, the benchmark provides empirical performance data, the failure diagnosis develops your understanding of coordination risks, and peer review pressure-tests your design against alternative perspectives. Follow the units in sequence — each unit produces artifacts referenced directly in the next. |




## Unit 1: Reading + Video Content

**Duration:** 1.5 hours | **Learning Objectives:** LO 4.1, LO 4.2, LO 4.3

**Unit 1: Architectural Foundations of Multi-Agent Systems**

Unit 1 establishes the conceptual vocabulary and coordination taxonomy that all subsequent implementation and
analysis units depend upon. The five assigned readings provide complementary perspectives on multi-agent system
design: Stone and Veloso (2000) establish the foundational agent taxonomy and coordination mechanisms from a
machine learning perspective; Wu et al. (2023) and Hong et al. (2023) document the state-of-the-art AutoGen and
MetaGPT frameworks that you will use in Unit 4; the LangGraph documentation provides the implementation
reference for Unit 3; and Joublin et al. (2024) provide an empirically grounded critical review of failure modes that
you will diagnose in Unit 5. The distributed cognition framework (Hutchins, 1995) bridges from students' existing
mental models of organizational teamwork to the formal structure of multi-agent AI — a module-specific conceptual
entry point that reduces the novelty overhead of an architecturally dense domain.

<details>
  <summary>Click to expand</summary>

***

### ASSIGNED READINGS (5 Sources · approx. 90 minutes)



**Reading 1: Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299)**. Autonomous Robots, 8(3), 345-383. 

*Scope: Read Sections 1–3: agent taxonomy, coordination mechanisms, and classification criteria.* <br>
Reading Note: This is the foundational survey for LO 4.1. Focus on the four-way coordination architecture taxonomy
— hierarchical supervisor-worker, peer collaboration network, role-based sequential pipeline, and market-
mechanism allocation — and the characteristic failure mode associated with each. These four patterns are the
classification vocabulary tested in the Unit 2 quiz and applied in Unit 5's failure diagnosis task.

**Reading 2: Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS)**. In First conference on language modeling. 

*Scope: Read Sections 1–3: motivation, architecture, and use-case taxonomy.* <br>
Reading Note: AutoGen's conversational multi-agent model is the framework you will implement in Unit 4 Task 1
as an alternative to LangGraph. As you read, note how inter-agent communication is structured differently from
LangGraph's state-sharing model — this contrast is the analytical target of the Framework Comparison Report.

**Reading 3: Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf)**. In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275). 

*Scope: Read Sections 1–2: role specification and pipeline architecture.* <br>
Reading Note: MetaGPT's role-based pipeline architecture — in which agents represent structured professional
roles (product manager, architect, engineer) — provides a concrete instantiation of the role-based sequential
pipeline pattern from Stone and Veloso (2000). The input-output interface specification for each role directly informs
the Role Specification template you will complete in Unit 3 Lab B.

**Reading 4: LangGraph Documentation — [Multi-Agent Architectures](https://www.langchain.com/blog/choosing-the-right-multi-agent-architecture) and [Multi-agent Supervisor](https://reference.langchain.com/python/langgraph-supervisor)**.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680. 

*Scope: Full read — this is your primary implementation reference for Unit 3.* <br>
Reading Note: Pay particular attention to the state schema definition examples, the conditional edge routing API,
and the supervisor-worker pattern walkthrough. Construct a personal cheat sheet of the five LangGraph API calls
you will use most frequently in Lab A: StateGraph(), add_node(), add_edge(), add_conditional_edges(), and
compile(). This cheat sheet is your most valuable resource during the Unit 3 lab.

**Reading 5: Cemri, M., Pan, M. Z., Yang, S., Agrawal, L. A., Chopra, B., Tiwari, R., ... & Stoica, I. (2026). [Why do multi-agent llm systems fail?](https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf). Advances in Neural Information Processing Systems, 38.
*Scope: Read Section 1 and Section 4 about the Multi-Agent System Failure Taxonomy (MAST).* <br>
Reading Note: Pay attention to the  proposed systematic classification of failures for MAST-Data, resulting in 14 unique modes, clustered into 3 categories: (i) system design issues, (ii) inter-agent misalignment, and (iii) task verification.

### CURATED VIDEO CONTENT (2 Videos · approx. 35 minutes)



**Video 1: "Multi-Agent Systems with LangGraph" — LangGraph Official YouTube Channel (~20 min).**

Source: LangGraph Official YouTube Channel. This video covers supervisor-worker patterns, state schema design,
and the complete task delegation lifecycle. Watch with the LangGraph documentation open alongside (Reading 4)
— the video demonstrates API calls that you will replicate in Unit 3 Lab A. Pause at each code demonstration and
transcribe the state schema and routing function logic into your Lab Notebook template before continuing.

**Video 2: AutoGen — Multi-Agent Conversations (~15 minutes)**

Source: Microsoft Research YouTube Channel. This video introduces AutoGen's conversational multi-agent model
and demonstrates how agents initiate, respond to, and terminate conversations. Pay attention to how AutoGen's
agent instantiation and termination logic differs from LangGraph's graph-compilation approach — you will need to
articulate this difference in Unit 4's Framework Comparison Report (LO 4.6). 

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| After completing all readings and videos, write brief answers to the three prompts below in a personal notes document. These responses are not submitted — their purpose is to surface conceptual gaps before the Unit 2 quiz and to activate prior knowledge from Modules 2 and 3 that is directly re-used in the multi-agent context.|

**Metacognitive Self-Check Prompts (Ungraded)**

Respond to each prompt in your personal notes before proceeding to Unit 2. Aim for two to four sentences per
prompt. If you find yourself unable to answer a prompt without re-reading, return to the relevant source before
attempting the Unit 2 quiz — the quiz tests these exact conceptual relationships.

**Prompt 1 — Architecture Topology Mapping**
Sketch the communication topology for each of the four coordination architectures (hierarchical supervisor-worker,
peer collaboration network, role-based sequential pipeline, market-mechanism allocation). For each architecture,
identify one type of professional workflow from your own domain or experience that it would naturally map to, and
explain which structural property of the workflow — not just the number of participants — makes that architecture
the better fit.

**Prompt 2 — Task Lifecycle Trace**
Trace the lifecycle of a single user task through a LangGraph supervisor-worker system: describe what happens at
each stage from initial query input to final response output, naming the specific LangGraph component responsible
at each transition (StateGraph, supervisor node, conditional edge, specialist node, result aggregation). At which
transition point is coordination overhead highest, and why?

**Prompt 3 — When Not to Use Multi-Agent Architecture**
Module 2's ReAct loop is a single-agent reasoning paradigm. Describe two concrete scenarios where a single
advanced ReAct agent would be a better choice than a multi-agent pipeline. What specific characteristics of those
tasks — relating to decomposability, interdependency structure, or context window constraints — make them
unsuitable for multi-agent decomposition?

| HINT |
| :-- |
| Prompt 3 is the most analytically demanding. The instinct to always apply more powerful technology is a consistent novice error in AI engineering. Cemri et al. (2026) document cases where multi-agent pipelines produced worse output than single agents on well-defined single-domain tasks, primarily because coordination overhead. The most common specific failures include: *Step Repetition (15.7%)*. Agents get stuck unnecessarily reiterating previously completed steps; *Unaware of Termination Conditions (12.4%)*. Agents fail to recognize when a task is finished and keep trying to interact; *Disobeying Task Specifications (11.8%)*. Agents fail to adhere to the given constraints or project requirements). Your answer to Prompt 3 should engage with this coordination overhead trade-off explicitly, not just with abstract task types.|


</details>


***

## Unit 2: Concept Quiz / Retrieval Check

**Duration:** 0.5 hours  | **Learning Objectives:** LO 4.1, LO 4.2, LO 4.3

**Unit 2: Concept Mastery Quiz — Multi-Agent Architectures and Coordination Logic**

The Unit 2 Concept Mastery Quiz consolidates the architectural vocabulary and coordination logic from Unit 1 before
you attempt LangGraph implementation in Unit 3. In the multi-agent context, this consolidation step is especially
critical: students who proceed to implementation without a functional mental model of state-sharing mechanics and
conditional routing logic typically produce systems that execute without errors yet exhibit systematic logical
coordination failures — the same failure modes you will diagnose in Unit 5. Retrieval practice at this juncture reduces
the cognitive load of Unit 3 by ensuring that the conceptual scaffolding is firmly in place before syntactic complexity
is added (Roediger & Butler, 2011). The quiz is open-book — you may consult your notes — but the 30-minute time
window is designed to reward genuine internalization over passive lookup.


<details>
  <summary>Click to expand</summary>

***

**Quiz Specifications**

* Format: 15 questions — 10 multiple choice, 5 short answer (1–2 sentences each), Open-book, 30 min-recommended window.
* Topics: coordination architecture classification and characteristic failure modes (LO 4.1),
LangGraph state-sharing and task lifecycle tracing (LO 4.2), when multi-agent adds
value vs. introduces overhead (LO 4.3)
* Passing threshold: 80% (12/15 correct); unlimited retakes with randomized question
order
* Feedback: detailed explanations with references to specific documentation and readings
after each attempt

**Representative Sample Questions — Study Guide**

Practice answering each sample question from memory before reading the model answer. If you cannot answer a
question without consulting your notes, identify which reading addresses that concept and review that section before
attempting the quiz.

| Q1 [MC — LO 4.1]: |
| :-- |
| A multi-agent system is experiencing a scenario where Agent A is waiting for output from Agent B, but Agent B is waiting for input from Agent A that can only be produced after B's output is received. This is an example of which coordination failure mode? (A) Task duplication;(B) Communication bottleneck; (C) Coordination deadlock; (D) Contradictory output |
| *Answer: Correct: (C) Coordination deadlock. The defining characteristic of deadlock is mutual dependency — two agents each waiting on the other with no external mechanism to break the cycle. Task duplication (A) occurs when multiple agents independently complete the same sub-task. Communication bottleneck (B) is a throughput constraint, not a circular wait. Contradictory output (D) involves agents producing conflicting results. Key reading: Stone & Veloso (2000), Section 2; Cemri et al. (2026), Sections 1, 4.* |

| Q2 [MC — LO 4.2]: |
| :-- |
| In a LangGraph supervisor-worker system, which component is responsible for determining which specialist agent receives the next sub-task delegation? (A) The state schema; (B) The supervisor agent's routing logic; (C) The specialist agent's tool registry; (D) The message queue |
| *Answer: Correct: (B) The supervisor agent's routing logic, implemented as a conditional edge function. The state schema (A) defines the data structure shared between agents — it stores results but does not make routing decisions. The specialist's tool registry (C) determines what actions that agent can take, not which agent is selected. LangGraph does not use a message queue (D); inter-agent communication occurs through shared state. Key reading: LangGraph Documentation; Wu et al. (2023).* |

| Q3 [MC — LO 4.3]: |
| :-- |
| Which coordination architecture is best suited for a complex task where subtasks must be completed in strict sequential order, each consuming the output of the previous? (A) Peer collaboration network; (B) Market-mechanism allocation; (C) Role-based sequential pipeline; (D) Hierarchical supervisor-worker |
| *Answer: Correct: (C) Role-based sequential pipeline. Sequential pipelines are explicitly designed for ordered task chains with defined input-output interfaces between roles — the output of each stage is the input of the next. Peer collaboration (A) supports parallel, non-ordered coordination. Market-mechanism (B) allocates tasks dynamically, not sequentially. Hierarchical supervisor-worker (D) supports decomposition and aggregation but does not enforce strict ordering between specialist agents. Key reading: Stone & Veloso (2000), Section 3; Hong et al. (2023).*|

| Q4 [Short Answer — LO 4.1]: |
| :-- |
| Identify two task characteristics that would make a multi-agent pipeline clearly preferable to a single ReAct agent, and explain the mechanism by which multi-agent architecture addresses each characteristic.|
| *Answer: Strong answers identify two of: (1) Task exceeds a single context window — multi-agent architecture decomposes the task across agents, each processing a manageable sub-context, so no single agent is constrained by token limits; (2) Parallel subtask execution — independent subtasks can be assigned to concurrent agents, reducing wall-clock latency proportionally to the degree of parallelism; (3) Adversarial quality control — a dedicated critic agent introduces a second evaluation pass that single-agent self-critique cannot replicate because the generator and evaluator share the same parameter space and systematic biases. A complete answer names the mechanism (not just the benefit). Key reading: Wu et al. (2023); Cemri et al. (2026).* |

| Q5 [Short Answer — LO 4.3]: |
| :-- |
| Explain why adding more agents to a system does not necessarily improve performance, and identify one specific condition under which increasing agent count would actively degrade output quality.|
| *Answer: Performance is not monotonic in agent count because each additional agent introduces coordination overhead: additional inter-agent token cost (messages must be formatted, transmitted, and parsed), additional routing latency, and additional surface area for coordination failures. A specific condition where increasing agent count degrades quality: when the task is a single-domain question with a well-defined correct answer, a peer collaboration network with three agents produces an aggregation step where agents must reconcile potentially conflicting outputs — and if any agent's parametric knowledge is incorrect, the reconciliation process may propagate the error or produce contradictory output rather than catching it. Key reading: Cemri et al. (2026), Section 4; Wu et al. (2023).*|


| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The two most common first-attempt errors on this quiz are: (1) Confusing coordination deadlock with communication bottleneck — a bottleneck is a throughput constraint (one agent processing too many requests); a deadlock is a circular wait with no mechanism to proceed. Both produce system freezes but have completely different architectural causes and mitigations. (2) Conflating the state schema with routing logic — the state schema is a data structure (it stores and passes information); routing logic is a conditional function (it decides which node runs next). Mixing these two concepts produces Category II coordination errors in Unit 3 implementation.|

</details>


***

## Unit 3: Guided Lab Exercise 

**Duration:** 2.0 hours | **Learning Objectives:** LO 4.4 (primary), LO 4.5 (introductory)

**Unit 3: Guided Lab — LangGraph Multi-Agent System Construction**

Unit 3 translates the multi-agent architectural taxonomy from Unit 1 into functional executable code. Two labs are
sequenced to build implementation competency progressively: Lab A constructs a complete two-agent hierarchical
system from environment setup through logging — with fully annotated starter code; Lab B then withdraws that scaffolding and requires you to
independently design and implement a three-role pipeline with defined input-output interfaces for each role.
Structured logging is instrumented from the outset — making coordination dynamics visible — and this logging data
is the diagnostic evidence you will analyze in Unit 5's coordination failure diagnosis task.
Platform setup: Download the Module 4 Lab Starter Notebook from the LMS ('Module4_Lab_Starter.ipynb'). Open
it in Google Colab (colab.research.google.com → File → Upload Notebook). The notebook has three sections for
Lab A and three sections for Lab B. Run all package installation cells first and confirm successful installation before
any implementation step.


<details>
  <summary>Click to expand</summary>

***

### LAB A — Two-Agent Hierarchical System [ ~60 minutes · LO 4.4 ]

#### Step A1 Environment Setup and State Schema Definition [ ~15 minutes ]

Run the pre-written installation cell. Verify that langgraph, langchain, and your chosen LLM backend
(openai or ollama) install without version conflicts. If a conflict occurs, use the pinned requirements file
provided in the LMS.

Define your agent state schema using TypedDict:
```
    from langgraph.graph import StateGraph, END
    from typing import TypedDict, Optional
    
    class AgentState(TypedDict):
        query: str
        subtask: str
        specialist_output: str
        final_response: str
```
After defining the schema, compile an empty StateGraph and confirm it compiles without errors before
adding nodes. In your Lab Notebook template, record: (1) the four typed fields you defined and the
data each field is intended to carry; (2) why TypedDict is used rather than a plain Python dict for state
schema definition in LangGraph; (3) one additional field you would add to the state schema if you were
extending this system to support a second specialist agent.

| HINT |
| :-- |
| The state schema is the single most architecturally consequential design decision in a LangGraph system. Every node reads from and writes to this shared state object — if a field is missing or misnamed, every downstream node fails silently (it receives None rather than an error). Before implementing any node, verify that all state fields your node needs are declared in AgentState. A missing field declaration in the TypedDict is the most common Lab A source of cryptic runtime failures.|

#### Step A2 Supervisor and Specialist Node Implementation [ ~25 minutes ]

Implement the supervisor node — a function that receives the full AgentState, calls an LLM to
decompose the input query into a focused sub-task, writes the sub-task to state['subtask'], and returns
the updated state. Then implement the specialist node — a function that reads state['subtask'],
executes domain reasoning, and writes the result to state['specialist_output'].

```
    def supervisor_node(state: AgentState) -> AgentState:
        # Call LLM to decompose query into sub-task
        response = llm.invoke(f"Decompose this task: {state['query']}")
        state['subtask'] = response.content
        return state

    def specialist_node(state: AgentState) -> AgentState:
        response = llm.invoke(f"Execute: {state['subtask']}")
        state['specialist_output'] = response.content
        return state
```
Wire the routing logic using a conditional edge. The routing function must inspect the current state and
return a string key that maps to the next node name:
```
    def routing_fn(state: AgentState) -> str:
        if state['specialist_output']:
            return 'end'
        return 'specialist'

    graph = StateGraph(AgentState)
    graph.add_node('supervisor', supervisor_node)
    graph.add_node('specialist', specialist_node)
    graph.set_entry_point('supervisor')
    graph.add_conditional_edges('supervisor', routing_fn,
        {'specialist': 'specialist', 'end': END})
    graph.add_edge('specialist', 'supervisor')
    app = graph.compile()
```
Test routing correctness on three provided test inputs from the Lab Notebook. For each, verify that the
correct path is taken by inspecting the execution output, not just the final response. Record which test
input exercises the conditional edge most clearly and why.

#### Step A3 Structured Logging and Trace Inspection [ ~20 minutes ]

Add structured logging to both nodes. Each log entry must record: timestamp, node name, the input
state received, and the output state returned. Use Python's logging module with a FileHandler writing
to 'lab_a_execution.log' — this file is a required component of your lab submission.
```
    import logging, datetime
    logging.basicConfig(filename='lab_a_execution.log', level=logging.INFO)

    def log_state(node_name, input_state, output_state):
        logging.info(f'{datetime.datetime.now()} | {node_name}')
        logging.info(f' INPUT: {input_state}')
        logging.info(f' OUTPUT: {output_state}')
```
Run the compiled system on two provided task prompts from the Lab Notebook. After each run, open
'lab_a_execution.log' and complete the required Execution Log entries: total number of node
invocations, sequence of state transitions, and the content of the state object at the moment the
conditional edge was evaluated. Record at least one observation about a state transition that surprised
you — a state value that changed in an unexpected way or at an unexpected point.

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Lab B, verify: (1) The Lab A Colab notebook has all cells executed with visible output. (2) lab_a_execution.log contains entries from both task prompt runs. (3) You can answer Prompt 2 from Unit 1's self-check (task lifecycle trace through LangGraph) from memory, with specific state field names. If you cannot trace the state lifecycle without consulting the code, review your Step A3 log entries before proceeding — Lab B requires this understanding to be operational, not just theoretical. |

****

### LAB B — Three-Role Pipeline: Researcher, Analyst, Critic [ ~60 minutes · LO 4.5 ]

#### Step B1 Role Specification Template [ ~15 minutes ]

Complete the provided Role Specification template for all three roles before writing any implementation
code. For each role, define: (a) the agent's name and one-sentence responsibility description; (b) the
input format — what data it receives from the preceding stage and in what structure; (c) the output
format — what data it passes to the next stage and in what structure; (d) the handoff condition — what
criterion determines that this role's task is complete and ready to pass forward; (e) one coordination
failure mode specific to this role's position in the pipeline and a structural mitigation.
The Role Specification template is submitted as a required component of the Guided Lab Submission
(see Deliverable box). A complete template prevents three of the five most common Lab B failures:
undefined input format (the agent receives unstructured text and fails to parse it), missing handoff
condition (the pipeline runs indefinitely), and no mitigation for position-specific failure modes.

| HINT |
| :-- |
|The critic agent's role specification is the most architecturally consequential: a critic that approves everything provides no quality control; a critic that rejects everything creates an infinite loop. Define the critic's approval criteria as a concrete, evaluable condition — not 'good quality' but a specific measurable property of the analyst's output (e.g., 'contains at minimum three cited sources' or 'word count between 200 and 400 words'). This specificity is what makes the handoff condition implementable rather than a vague prompt instruction.|

#### Step B2 Three-Role Pipeline Implementation [ ~30 minutes ]

Using your Lab A system as a structural template, implement the three-role pipeline with a new
StateGraph. Extend the state schema to include fields for each role's output and a revision_count field
to cap critic-triggered revision cycles:
```
    class PipelineState(TypedDict):
        task: str
        research_output: str
        analysis_output: str
        critic_verdict: str 
        revision_count: int
        final_output: str
```
Implement each node: the researcher node retrieves or generates relevant information; the analyst
node synthesizes it into a structured analysis; the critic node evaluates the analysis against your
defined criteria and either approves (routing to END) or flags for revision (routing back to the analyst
with a maximum of two revision cycles). Add structured logging to all three nodes using the same
logging pattern from Lab A.

The critic routing function must enforce the maximum revision limit to prevent infinite loops:
```
    def critic_routing(state: PipelineState) -> str:
        if state['critic_verdict'] == 'APPROVED':
            return 'end'
        if state['revision_count'] >= 2:
            return 'end' # Hard stop after 2 revision cycles
        return 'analyst'
```

#### Step B3 Execution and Debrief [ ~15 minutes ]

Execute the three-role pipeline on a self-selected complex topic prompt of genuine professional
interest. Inspect the execution log for the complete coordination sequence — how many total node
invocations occurred, whether the critic triggered any revision cycles, and how the analysis_output
changed between the first and second analyst invocations (if a revision cycle occurred).

Answer the three provided debrief questions in the Lab Notebook template:
1. Which design decision in the role specification phase had the largest impact on actual system
behavior, and what was the observed consequence of that decision in the execution log?
2. If you were to add a fourth agent to this pipeline, what role would it perform, where in the sequence
would it be inserted, and what coordination failure mode would its addition most likely introduce?
3. Compare the complexity of the state schema you used in Lab A vs. Lab B. What does the increased
field count in the Lab B schema reflect about the relationship between agent count and state
complexity?


| DELIVERABLE — SUBMISSION CHECKLIST |
| :-- |
| * Completed Module 4 Lab Starter Notebook (.ipynb) with all cells executed and visible output for both Lab A and Lab B. Filename: Module4_Unit3_Lab_[YourName].ipynb.|
| * Completed Role Specification template for the three-role pipeline (Researcher, Analyst, Critic) with all five fields completed per role. Filename: Module4_Unit3_RoleSpec_[YourName].pdf. |
| * Lab Notebook debrief responses: all three debrief questions answered in the Colab notebook's designated debrief cell. Minimum two sentences per question. |
| * lab_a_execution.log file showing structured logging from both Lab A task prompt runs. Attach as a .log or .txt file alongside the notebook. |


</details>


***

## Unit 4: Hands-On Project 

**Duration:** 2.5 hours | **Learning Objectives:** LO 4.5 (extended), LO 4.6, LO 4.9 (draft initiation)

**Unit 4: Hands-On Project — Framework Comparison and Architecture Design**

The Hands-On Project advances you from the scaffolded LangGraph environment of Unit 3 to independent multi-
framework exploration and system design. Task 1 requires you to implement the same three-role pipeline in an
alternative framework (AutoGen or CrewAI), producing a structured empirical comparison of your two
implementation experiences. Task 2 establishes the performance benchmark you will analyze in Unit 5 — the
empirical foundation of your Comparative Evaluation Report. Task 3 initiates the Module 4 capstone, ensuring that
your MAS Architecture Specification integrates all module learning rather than being produced in a single final
session without implementation grounding.

All three tasks contribute permanent artifacts to the Module Portfolio. The portfolio is required for submission before
Unit 5 access is unlocked — not as a bureaucratic threshold, but because Unit 5's diagnostic and evaluative tasks
require this portfolio's benchmark data and implementation experience as their empirical input.



<details>
  <summary>Click to expand</summary>

***

### Task 1 Alternative Framework Implementation and Comparison [ ~70 minutes · LO 4.6 ]

Implement a multi-agent workflow equivalent to the Unit 3 three-role pipeline (Researcher, Analyst,
Critic) using either AutoGen or CrewAI. Starter templates for both frameworks are provided in the LMS
('Module4_AutoGen_Starter.ipynb' and 'Module4_CrewAI_Starter.ipynb').

**If you choose AutoGen:**
```
    import autogen
    config_list = [{'model': 'gpt-4o-mini', 'api_key': 'YOUR_KEY'}]
    # Or for Ollama: config_list = [{'model': 'llama3', 'base_url':
    'http://localhost:11434/v1'}]
    llm_config = {'config_list': config_list}

    researcher = autogen.AssistantAgent('researcher', llm_config=llm_config,
        system_message='You are a research specialist. Your role is to gather
    and summarize relevant information on the topic provided.')
    analyst = autogen.AssistantAgent('analyst', llm_config=llm_config,
        system_message='You are an analyst. Synthesize the research into a
    structured analysis.')
    critic = autogen.AssistantAgent('critic', llm_config=llm_config,
        system_message='You are a critic. Evaluate the analysis and respond 
    APPROVED or provide specific revision feedback.')
    user_proxy = autogen.UserProxyAgent('user_proxy', human_input_mode='NEVER',
        is_termination_msg=lambda x: 'APPROVED' in x.get('content', ''))
```

**If you choose CrewAI:**
```
    from crewai import Agent, Task, Crew, Process
    researcher = Agent(role='Researcher',
        goal='Gather and summarize relevant information on the given topic',
        backstory='Expert research specialist with broad domain knowledge',
        verbose=True)
    analyst = Agent(role='Analyst',
        goal='Synthesize research into a structured, evidence-based analysis',
        backstory='Systematic analyst specializing in structured synthesis',
        verbose=True)
    critic = Agent(role='Critic',
        goal='Evaluate analysis quality and flag gaps or unsupported claims',
        backstory='Quality controller with expertise in analytical rigor',
        verbose=True)
    crew = Crew(agents=[researcher, analyst, critic],
       tasks=[research_task, analysis_task, critique_task],
       process=Process.sequential, verbose=True)
```
Execute your chosen framework implementation on the same task prompt you used in Unit 3 Lab B.
Then complete the Framework Comparison Report — a minimum 200-word structured analysis
addressing four dimensions:
* Implementation verbosity: compare lines of code and configuration complexity between your
LangGraph and alternative-framework implementations of the same three-role pipeline.
* Observability: compare the ease of tracing inter-agent communication — how clearly does each
framework expose what message was passed, by whom, and when?
* Customization flexibility: compare the ease of modifying routing logic — what would it take in each
framework to add a conditional revision cycle for the critic?
* Developer experience: one subjective assessment of cognitive overhead — which framework required
more background knowledge to get a working system running, and what specific knowledge gap
caused the most friction?


| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The Framework Comparison Report must be evidence-based, not impressionistic. 'LangGraph felt more complex' is not an acceptable analytical claim. 'LangGraph required 47 lines of implementation code vs. AutoGen's 31 lines for equivalent pipeline functionality, and the primary complexity differential arose from explicit state schema definition, which LangGraph requires but AutoGen abstracts away through its conversation history model' is an acceptable analytical claim. Specificity is graded; general impressions are not. |

### Task 2 Single vs. Multi-Agent Performance Benchmark [ ~60 minutes · LO 4.8 preparation ]

Establish the empirical comparison dataset that you will analyze in Unit 5 Part B. Using the provided
benchmarking notebook ('Module4_Benchmark.ipynb') and the shared complex reasoning task
available in the LMS (a multi-step research synthesis task requiring information integration across
multiple domains):

**Run 1 — Multi-Agent Pipeline**
* Execute your Unit 3 three-role LangGraph pipeline on the benchmark task.
* Record task accuracy using the provided 1–5 rubric (1=incorrect/hallucinated; 2=partially correct;
3=correct but incomplete; 4=complete; 5=complete, well-structured, and evidence-grounded).
* Record total token count (input + output tokens across all agent invocations — use the token counting
utility in the benchmarking notebook).
* Record wall-clock latency in seconds from first invocation to final response.

**Run 2 — Single ReAct Agent Baseline**
* Execute the provided single advanced ReAct agent (configured in the benchmarking notebook) on the
same benchmark task with the same underlying LLM.
* Record the same three metrics: task accuracy (1–5 rubric), total token count, wall-clock latency.

**Benchmark Results Table — Complete All Fields**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/BenchmarksResults-Table.png" width=700>

(*) Coordination Overhead Ratio = (Multi-Agent Tokens − Single-Agent Tokens) / Single-Agent Tokens,
expressed as a percentage. This metric quantifies the token cost of coordination — the overhead
introduced by inter-agent communication — relative to the single-agent baseline. You will interpret this
ratio in Unit 5 Part B.

| HINT |
| :-- |
| If your multi-agent pipeline produces a higher task accuracy score than the single ReAct agent, the coordination overhead ratio tells you what you paid for that accuracy. If the single agent matches or exceeds the pipeline's accuracy, the coordination overhead ratio tells you what you paid for no benefit. Unit 5's evaluative task requires you to formulate a qualified recommendation based on this trade-off — 'qualified' means specifying the conditions under which your conclusion holds, not just reporting which number was bigger. |

### Task 3 MAS Architecture Specification — Draft Initiation [ ~30 minutes · LO 4.9 (draft) ]

Begin the summative capstone document using the structured outline template provided in the LMS
('Module4_MAS_Outline_Template.docx'). This document will be refined through peer feedback in Unit
6 before final submission. The goal at this stage is to commit to a specific professional workflow and
produce a structured one-page outline — not a final document.

1. Identify a complex professional workflow of genuine personal relevance — one that you understand
deeply enough to specify its decomposability and interdependency structure. Examples: automated
literature review pipeline, multi-stage due diligence analysis, coordinated content generation and fact-
checking system, multi-domain customer support triage, parallel software quality assurance workflow.
2. Specify the coordination architecture pattern you intend to implement and provide a two-sentence
justification grounded in the workflow's decomposability (can the task be divided into independent or
sequentially dependent sub-tasks?) and interdependency structure (are sub-task outputs consumed
by other sub-tasks, or do they contribute independently to the final output?).
3. Draft the agent role set: list each role with a one-sentence responsibility description, the information it
receives as input, and the information it passes as output to the adjacent role.
4. Identify at least two anticipated coordination failure modes specific to your workflow — not generic
failures, but failures that arise from the structural properties of the workflow you have described. For
each, describe the structural mitigation you plan to implement (a change to routing logic, state
schema design, or termination condition — not a prompt change).

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| A common error at the draft initiation stage is choosing a workflow that sounds impressive but cannot be genuinely decomposed into agent roles with distinct responsibilities. Before committing to a workflow, test it against this question: can I write a one-sentence responsibility description for each agent that does not overlap with any other agent's responsibility? If two agents share a responsibility, the workflow is not genuinely decomposed — it is a single task assigned to multiple agents, which adds coordination overhead without performance benefit. |

| SUMMATIVE SUBMISSION |
| :-- |
| * AutoGen or CrewAI notebook (.ipynb) with all cells executed and visible output. Filename: Module4_Unit4_AltFramework_[YourName].ipynb. |
| * Framework Comparison Report (minimum 200 words, four-dimension structure). Submit as a PDF or embedded in the notebook as a markdown cell. Filename:Module4_Unit4_FrameworkReport_[YourName].pdf. |
| * Completed Benchmark Results Table with all four metrics recorded for both runs and the coordination overhead ratio calculated. Filename: Module4_Unit4_BenchmarkTable_[YourName].pdf. |
| * MAS Architecture Specification Outline — one page maximum, four sections completed. Filename: Module4_Unit4_MASOutline_[YourName].pdf.|

</details>


***

## Unit 5: Case Study / Comparative Analysis 

**Duration:** 1.0 hour | **Learning Objectives:** LO 4.7, LO 4.8

**Unit 5: Coordination Failure Diagnosis and Comparative Performance Evaluation**

Unit 5 develops two distinct but complementary evaluative capacities that together define expert judgment in multi-agent system engineering. Part A trains diagnostic reasoning on an ill-structured problem — a real execution log exhibiting coordination failures that require systematic investigation rather than pattern-matching to known templates. Part B develops evidence-based professional judgment from your own empirical data — requiring you to formulate qualified, context-sensitive recommendations based on the benchmark you conducted in
Unit 4. Together, these two tasks instantiate the dual-process evaluation capacity characteristic of expert AI
practitioners: the ability to diagnose what is wrong with a deployed system, and to determine whether a multi-agent
design choice adds demonstrable value over simpler alternatives.

<details>
  <summary>Click to expand</summary>

***

### PART A — Coordination Failure Diagnosis [ ~30 minutes · LO 4.7 · 30% of module grade ]

You will receive a provided multi-agent system execution log ('Module4_Unit5_ExecutionLog.txt', available in the
LMS) containing 20 coordination events across 4 agents. The log has two deliberately injected coordination failures
drawn from the four characteristic failure modes documented by Joublin et al. (2024) and Stone & Veloso (2000):
task duplication, coordination deadlock, contradictory output, and communication bottleneck.

**Diagnostic Procedure — Follow This Sequence**

**Step D1: Symptom Tabulation**

Apply the four-dimension diagnostic rubric to all 20 coordination events in the execution log. For each event, note
whether it exhibits observable symptoms of any failure dimension. Create a symptom frequency table: for each
failure mode dimension, record the count of events exhibiting symptoms of that mode. This quantitative pattern is
the empirical basis for your diagnosis — you are looking for two dimensions with significantly elevated symptom
counts.

**Step D2: Failure Mode Identification**

Identify the two injected failure modes from the symptom pattern. For each identified failure mode, cite at least two
specific log events (identified by event number and timestamp) as supporting evidence for your diagnosis. A
diagnosis unsupported by specific log event citations will receive partial credit at most — the log is the evidence,
not your prior knowledge of failure modes.

**Step D3: Architectural Cause Identification**

For each identified failure mode, identify the proximate architectural cause — the design decision that created the
structural condition enabling the failure. Distinguish between architectural causes (state schema design, routing
logic, role specification, termination condition) and prompt-level causes (LLM instruction quality). The rubric awards
full credit only for architectural causes. 'The supervisor agent's routing function did not include a condition to detect
and break circular task assignment' is an architectural cause. 'The supervisor's prompt was unclear about delegation
priorities' is a prompt-level cause and will receive partial credit.

**Step D4: Structural Intervention Design**

Propose one specific structural intervention for each failure mode — a concrete change to the state schema, routing
logic, or agent role specification that removes the enabling condition for the failure. Explain the causal mechanism:
why does this specific structural change prevent the failure from recurring? A valid intervention names the specific
structural element being changed and the specific causal pathway from that change to failure prevention.

**Coordination Failure Diagnosis Report — Required Structure**

Minimum 350 words. Organize your report using the four sections below. Reviewers will assess each section
independently.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/DiagnosticsProcedure-Table.png" width=700>


| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
|  The most frequent high-cost error in the Diagnosis Report is proposing a prompt change as a structural intervention. Adding 'Do not duplicate tasks' to the supervisor prompt does not constitute a structural mitigation — it is an instruction that can be ignored, misunderstood, or overridden by the LLM. A structural mitigation modifies the system's architecture so that the failure condition cannot arise
regardless of what the LLM outputs: for example, a state field that tracks which sub-tasks have been assigned, checked by the routing function before each delegation, prevents task duplication structurally because the routing logic enforces uniqueness — not because the agent is instructed to avoid duplication. |

### PART B — Multi-Agent vs. Single-Agent Comparative Evaluation [ ~30 minutes · LO 4.8 · 25% of module grade ]

Using the Benchmark Results Table you completed in Unit 4, Task 2, produce a structured performance evaluation
and evidence-based recommendation on whether multi-agent architecture is warranted for the benchmark task
class tested. Minimum 400 words.

**Step E1: Metric Interpretation**

For each of the three primary metrics (task accuracy, token count, wall-clock latency), state which architecture
performed better and by what magnitude. Use absolute numbers and percentages, not qualitative assessments.
Then calculate and interpret the coordination overhead ratio: (multi-agent tokens − single-agent tokens) / single-
agent tokens. A 50% ratio means multi-agent coordination required 50% more tokens than the single-agent baseline
to process the same task — what did those additional tokens purchase in terms of task accuracy?

**Step E2: Evidence-Based Recommendation**

Formulate a qualified recommendation: based on your specific benchmark results, is multi-agent architecture
warranted for the tested task class? Qualified means your recommendation specifies the task conditions under
which your conclusion holds (e.g., 'multi-agent architecture is warranted when the task requires simultaneous
information retrieval from three or more independent domains') and at least one condition under which it would
reverse (e.g., 'but not for single-domain tasks where a ReAct agent with large context window can integrate all
relevant information in a single pass').

**Step E3: Methodological Limitation**

Identify one methodological limitation of your benchmark design — a property of the experiment that constrains the
generalizability of your recommendation. Examples: single-run results (no statistical reliability), narrow task scope
(one task type), model dependency (results may not generalize across LLM backends), or experimenter bias in
accuracy scoring. Explain the implication of this limitation for how readers should interpret your recommendation.

| SUMMATIVE SUBMISSION |
| :-- |
| * Coordination Failure Diagnosis Report (minimum 350 words, four-section structure). Filename: Module4_Unit5_FailureDiagnosis_[YourName].pdf. Summative — 30% of module grade. |
| * Comparative Evaluation Report (minimum 400 words, three-section structure). Filename: Module4_Unit5_ComparativeEval_[YourName].pdf. Summative — 25% of module grade.|



</details>


***

## Unit 6: Peer Discussion and Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 4.9 (peer review and final submission)

**Unit 6: Peer Design Review and MAS Architecture Specification**

Unit 6 instantiates a social learning principle through structured peer critique of capstone
architecture designs.] Multi-agent system design is inherently context-dependent: the optimal coordination
architecture for a legal document review pipeline differs substantially from that for a software development
automation system. The diversity of learner domain applications in this cohort ensures that peer feedback is
substantively informative — each reviewer brings genuine domain knowledge and alternative architectural
perspectives that the designer cannot generate alone. The peer exchange is not procedural compliance; it is a
structured mechanism for surfacing structural assumptions the designer has normalized and cannot therefore
evaluate objectively.


<details>
  <summary>Click to expand</summary>

***

### Part A: Asynchronous Peer Discussion Forum

Post your MAS Architecture Specification Outline from Unit 4, Task 3 to the Module 4 Discussion Forum. Your initial
post must address two specific analytical points:
* The coordination architecture pattern you selected and the single most compelling argument for that pattern relative
to at least one alternative — specifically addressing how your choice manages the coordination overhead vs. task
quality trade-off for your particular workflow. Generic pattern descriptions without trade-off analysis will not receive
full credit.
* The coordination failure mode you are most concerned about in your design — and the specific structural mitigation
you have specified. 'Prompt-level instructions' do not qualify as structural mitigations (see Unit 5 Part A's diagnostic
rubric for the distinction).

In your reply to at least one classmate's post, provide a substantive critique in one of two forms: (a) identify a
coordination failure mode that their structural mitigation strategy may not fully address — explaining what
architectural condition remains that enables the failure; or (b) propose an alternative coordination architecture
pattern that might better serve their stated workflow requirements, with a specific argument for why the alternative
would reduce coordination overhead or improve output quality for their use case. Generic encouragement ('Great
design! I like your use of a hierarchical pattern') does not constitute an acceptable substantive critique and will be
returned for revision.

| INSTRUCTOR NOTE |
| :-- |
| The peer discussion is not simply a social exercise — it is a structured design review mechanism. Multi-agent systems designed in isolation tend to inherit the designer's blind spots: the failure modes they find most salient (usually the ones they have personally encountered) and the coordination architectures they find most familiar. A peer reviewer with a different domain background or a different implementation experience will identify structural assumptions the designer has normalized. Treat your peer's critique as diagnostic data, not as a judgment of the quality of your initial draft.|

### Part B: MAS Architecture Specification — Final Submission

Following peer feedback, complete and submit the full Multi-Agent System Architecture Specification as the primary
summative artifact of Module 4. Minimum 700 words. The specification must address all five required components
in the sequence below.

**(a) Coordination Architecture Pattern and Justification**

Identify the specific coordination architecture pattern from the Stone and Veloso (2000) taxonomy and provide an
evidence-based justification grounded in your workflow's decomposability and interdependency structure. Address
the trade-off between coordination overhead (additional token cost and routing latency) and the specific
performance advantage the multi-agent architecture provides for this workflow. Minimum two paragraphs.

**(b) Agent Role Set with Input-Output Interfaces**
 
List each agent role with: a one-sentence responsibility description, the precise information it receives as input (field
names and data types), and the precise information it passes as output. Specify the handoff condition for each role
transition. The role set must be non-overlapping — each agent has a distinct responsibility not duplicated by any
other.

**(c) Orchestration Framework Selection and Implementation Rationale**

Specify whether you would implement this system using LangGraph, AutoGen, or CrewAI — and justify your choice
with explicit reference to your Unit 4 Framework Comparison Report findings. If your workflow's coordination
requirements match the architectural strengths of a specific framework, name those strengths and explain the
match. Do not justify framework choice by familiarity or personal preference alone.

**(d) Coordination Failure Mode Analysis and Structural Mitigations**
Identify at minimum two coordination failure modes specific to your workflow's structure. For each, describe the
architectural enabling condition (the design decision that makes the failure possible) and the specific structural
mitigation you have implemented (a change to routing logic, state schema, role specification, or termination
condition). Explain the causal mechanism by which each mitigation removes the enabling condition.

**(e) Evaluation Protocol and Baseline Comparison Design**

Specify the evaluation protocol you would use to determine whether your MAS implementation outperforms a single-
agent alternative. Define: the metric set (task accuracy rubric, token budget constraint, latency threshold), the
baseline system (what single-agent configuration would serve as the comparison point), and the decision criterion
(what pattern of results would lead you to conclude that the multi-agent overhead is justified). This section should
reflect the methodological structure of your Unit 4 benchmark, refined by its limitations.
Peer Feedback Integration: Incorporate at least two specific insights from peer review. In a brief reflection paragraph
appended to the specification (not counted in the 700-word minimum), identify each insight explicitly: 'My peer [first
name] raised [specific concern] about my [failure mode/architecture pattern/role specification], which led me to
[specific structural change].' Generic acknowledgment ('my peer provided helpful feedback') does not satisfy this
requirement.

**Grading Rubric — MAS Architecture Specification (20% of module grade)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/GradingRubric-MAS-Architecture.png" width=700>

**Module 4 Completion — Self-Assessment Checklist**

Before submitting your final MAS Architecture Specification, verify that you can answer each question below from
memory. If any answer is uncertain, return to the indicated unit for review.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Module4-Self-Assessment-Checklist.png" width=700>

| SUMMATIVE SUBMISSION |
| :-- |
| * Forum post: MAS Architecture Specification Outline + two-point initial analysis. Post directly in LMS Discussion Forum — no file attachment needed for the post itself.|
| * Forum reply: substantive critique of one classmate's outline — failure mode gap or alternative architecture argument. Minimum 100 words.|
| * MAS Architecture Specification (minimum 700 words, five required components + peer feedback reflection paragraph). Filename: Module4_Unit6_MASSpec_[YourName].pdf. Summative — 20% of module grade. |




----
| Discussion Prompt |
| :-- |
| Post your MAS Architecture Specification Outline from Unit 4, Task 3. In your initial post, address two points: (1) the coordination architecture pattern you selected and the single most compelling argument for that pattern relative to at least one alternative — specifically addressing how your choice manages the coordination overhead vs. task quality trade-off for your workflow; and (2) the coordination failure mode you are most concerned about in your design and the structural mitigation you have specified. In your reply to at least one classmate, provide a substantive critique: either identify a coordination failure mode their mitigation strategy may not fully address, or propose an alternative architecture pattern that might better serve their stated workflow requirements. Generic encouragement does not constitute an acceptable response. |


**Summative Capstone: MAS Architecture Specification (Final Submission)**

Following peer feedback, complete and submit the full Multi-Agent System Architecture
Specification as the primary summative artifact of Module 4 (minimum 700 words). The
specification must address all five required components: (a) coordination architecture pattern with
justification; (b) agent role set with input-output interfaces; (c) orchestration framework selection
with implementation rationale; (d) at least two anticipated coordination failure modes and their
structural mitigations; and (e) evaluation protocol including metrics and baseline comparison
design. Incorporate at least two specific insights from peer review, identified explicitly in a brief
reflection paragraph appended to the document.

| GRADING RUBRIC — MAS Architecture Specification (20% of module grade) |
| :-- |
| * Coordination architecture pattern and justification (25%): evidence-based selection rationale addressing decomposability, interdependency structure, and coordination overhead |
| * Agent role set and interface design (25%): complete input-output interface specifications with explicit handoff conditions for each role transition |
| * Framework selection and implementation rationale (15%): justified framework choice with reference to Unit 4 comparative findings |
| * Failure mode analysis and structural mitigations (20%): at least two failure modes identified with architectural (not prompt-level) mitigation strategies |
| * Evaluation protocol design and peer feedback integration (15%): explicit metrics, baseline comparison design, and incorporated peer review insights |

</details>

***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 05/21/2026 (C. Lizárraga)



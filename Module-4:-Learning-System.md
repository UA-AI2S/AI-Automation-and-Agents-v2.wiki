## Building AI Agents: Multi-Agent Systems and Orchestration

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Multi-Agent-Orchestration-Map.png" width=900>

*** 

The six units below operationalize the learning objectives defined for Module 4 into a structured
self-paced instructional sequence. 

## Unit 1: Reading + Video Content

**Duration:** 1.5 hours | **Learning Objectives:** LO 4.1, LO 4.2, LO 4.3

This unit establishes the conceptual vocabulary and architectural taxonomy for multi-agent
systems. The readings connect prior module content directly to the new paradigm: Module 2's
ReAct loop becomes the template for individual agent behavior within the multi-agent system, and
Module 3's state schema design informs the shared state architecture that enables inter-agent
coordination. 

<details>
  <summary>Click to expand</summary>

**Assigned Readings**


* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383. [Read: Sections 1–3: agent taxonomy,
coordination mechanisms, and classification criteria]
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling. [Read: Sections 1–3: motivation, architecture, and use-case taxonomy]
* Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf). In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275). [Read: Sections 1–2: role specification and pipeline
architecture]
* LangGraph Documentation — [Multi-Agent Architectures](https://www.langchain.com/blog/choosing-the-right-multi-agent-architecture) and [Multi-agent Supervisor](https://reference.langchain.com/python/langgraph-supervisor).
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680. [Read: Abstract + Section 2: taxonomy of failure modes]

**Curated Video Content (2 videos, ~35 min combined)**

* "Multi-Agent Systems with LangGraph" — LangGraph Official YouTube Channel (~20
min). Covers supervisor-worker patterns, state schema design, and the complete task
delegation lifecycle — directly supporting LO 4.1 and LO 4.2.
*  "AutoGen: Multi-Agent Conversations" — Microsoft Research YouTube Channel (~15
min). Introduces the AutoGen framework and its conversational multi-agent model,
providing conceptual context for the Unit 4 framework comparison task.

**Metacognitive Self-Check Prompts (ungraded)**

After completing the readings and videos, respond to the following prompts before proceeding to
Unit 2. 
* Sketch the communication topology for each of the four coordination architectures. For
each, identify one type of professional workflow (from your own domain or experience)
that it would naturally map to.
* Trace the lifecycle of a single user task through a LangGraph supervisor-worker system.
At which transition point is coordination overhead highest, and why?
* Describe two concrete scenarios where a single advanced ReAct agent would be a
better choice than a multi-agent pipeline. What characteristics of those tasks make them
unsuitable for decomposition?

</details>


***

## Unit 2: Concept Quiz / Retrieval Check

**Duration:** 0.5 hours  | **Learning Objectives:** LO 4.1, LO 4.2, LO 4.3

The concept quiz consolidates the architectural vocabulary and coordination logic from Unit 1
before learners attempt implementation. In the multi-agent context, this consolidation step is
especially critical: students who proceed to LangGraph implementation without a functional
mental model of state-sharing mechanics and routing logic typically produce systems that run
without errors yet exhibit logical coordination failures — the same failure modes addressed in Unit
5. 

<details>
  <summary>Click to expand</summary>

**Quiz Specifications**

* Format: 15 questions — 10 multiple choice, 5 short answer (1–2 sentences each)
* Topics: coordination architecture classification and characteristic failure modes (LO 4.1),
LangGraph state-sharing and task lifecycle tracing (LO 4.2), when multi-agent adds
value vs. introduces overhead (LO 4.3)
* Passing threshold: 80% (12/15 correct); unlimited retakes with randomized question
order
* Feedback: detailed explanations with references to specific documentation and readings
after each attempt
* Accessibility: available 24/7 on the LMS; compatible with assistive technologies

**Representative Sample Questions**
* A multi-agent system is experiencing a scenario where Agent A is waiting for output from
Agent B, but Agent B is waiting for input from Agent A that can only be produced after
B's output is received. This is an example of which coordination failure mode? (a) Task
duplication (b) Communication bottleneck (c) Coordination deadlock (d) Contradictory
output
* In a LangGraph supervisor-worker system, which component is responsible for
determining which specialist agent receives the next sub-task delegation? (a) The state
schema (b) The supervisor agent's routing logic (c) The specialist agent's tool registry
(d) The message queue
* Short answer: Identify two task characteristics that would make a multi-agent pipeline
clearly preferable to a single ReAct agent, and explain the mechanism by which multi-
agent architecture addresses each characteristic.
* Which coordination architecture is best suited for a complex task where subtasks must
be completed in strict sequential order, each consuming the output of the previous? (a)
Peer collaboration network (b) Market-mechanism allocation (c) Role-based sequential
pipeline (d) Hierarchical supervisor-worker
* Short answer: Explain why adding more agents to a system does not necessarily
improve performance, and identify one specific condition under which increasing agent
count would actively degrade output quality.

</details>


***

## Unit 3: Guided Lab Exercise — LangGraph Multi-Agent Implementation

**Duration:** 2.0 hours | **Learning Objectives:** LO 4.4 (primary), LO 4.5 (introductory)

This structured lab walks learners through building their first functional multi-agent systems using
LangGraph. The worked-example approach structures
Lab A: fully annotated starter code externalizes expert design decisions — state schema
definition, routing function logic, aggregation patterns — making implicit architectural knowledge
explicit before students implement anything independently. Lab B then withdraws that scaffolding
and requires students to apply the same design principles to a novel three-role architecture,
enacting the gradual fading of instructional support. Structured logging is instrumented from the outset, making
coordination dynamics visible and building the observational habits required for the failure
diagnosis task in Unit 5.

<details>
  <summary>Click to expand</summary>

**Lab A — Two-Agent Hierarchical System (~60 min | LO 4.4)**

* Step 1 — Environment and State Schema (15 min): Install dependencies (langgraph,
langchain, openai or ollama); review the provided annotated starter notebook; define a
state schema with at minimum four typed fields (query: str, subtask: str,
specialist_output: str, final_response: str); confirm that the StateGraph compiles without
errors.
* Step 2 — Supervisor and Specialist Node Implementation (25 min): Implement the
supervisor node: a function that receives the input query, calls an LLM to decompose it
into a sub-task, and routes to the specialist using a conditional edge; implement the
specialist node: a function that receives the sub-task and produces a structured output;
wire the conditional routing logic and verify that the correct path is taken on three
provided test inputs.
* Step 3 — Logging and Trace Inspection (20 min): Add structured logging to both nodes
recording: timestamp, node name, input received, and output produced; run the system
on two provided task prompts; inspect the full execution log; identify the total number of
node invocations and the sequence of state transitions for each run; record observations
in the Lab Notebook template.

**Lab B — Three-Role Pipeline: Researcher, Analyst, Critic (~60 min | LO 4.5)**

* Step 1 — Role Specification (15 min): Complete the provided Role Specification
template for all three roles: for each role, define the agent's name and responsibility, the
input format (what it receives from the preceding role), the output format (what it passes
to the next role), and the termination or handoff condition.
* Step 2 — Pipeline Implementation (30 min): Using the Lab A system as a structural
template, implement the three-role pipeline: researcher node retrieves or generates
relevant information; analyst node synthesizes it into a structured analysis; critic node
evaluates the analysis against defined quality criteria and either approves or flags for
revision; add logging to all three nodes.
* Step 3 — Execution and Debrief (15 min): Execute the pipeline on a self-selected
complex topic prompt; inspect the execution log for the complete coordination sequence;
answer three provided debrief questions about design decisions made and their
observed consequences.

| **DELIVERABLE: Guided Lab Submission** |
| :-- |
| Submit the completed Colab notebook (.ipynb) with all cells executed and visible output, the Role Specification template for the three-role pipeline, and the Lab Notebook debrief responses. This submission is formative — ungraded but required to unlock Unit 4. Automated rubric feedback is provided within 24 hours. |

</details>


***

## Unit 4: Hands-On Project — Framework Comparison and Architecture Design

**Duration:** 2.5 hours | **Learning Objectives:** LO 4.5 (extended), LO 4.6, LO 4.9 (draft initiation)

The Hands-On Project advances learners from the scaffolded lab environment of Unit 3 to
independent multi-framework exploration and system design. Task 1 extends the LO 4.6
implementation into a full comparative analysis. Task 2 establishes the empirical baseline for the Unit 5
performance evaluation. Task 3 initiates the summative capstone, ensuring that the Memory
Architecture Specification Brief integrates all module learning rather than being produced in a
single final session. All three tasks contribute permanent artifacts to the Module Portfolio.

<details>
  <summary>Click to expand</summary>

**Task 1 — Alternative Framework Implementation and Comparison (~70 min | LO 4.6)**

Implement a multi-agent workflow equivalent to the Unit 3 three-role pipeline using either AutoGen
or CrewAI (your choice). Provided starter templates are available for both frameworks.
* Framework selection: choose AutoGen (conversational multi-agent pattern) or CrewAI
(role-and-task crew pattern); review the provided starter template for your chosen
framework; confirm the environment installs correctly.
* Implementation: configure agents (or crew roles) with the same researcher, analyst, and
critic responsibilities as your Unit 3 pipeline; configure inter-agent communication or task
handoff; execute on the same task prompt used in Unit 3 Lab B.
* Framework Comparison Report (minimum 200 words): address four dimensions —
implementation verbosity (lines of code, configuration complexity), observability (ease of
tracing inter-agent communication), customization flexibility (ability to modify routing
logic), and one subjective assessment of developer experience. Be specific and
evidence-based, not impressionistic.
* Deliverable: AutoGen or CrewAI notebook (.ipynb) with execution output + Framework
Comparison Report (submitted as part of Module Portfolio)

**Task 2 — Single vs. Multi-Agent Performance Benchmark Setup (~60 min | LO 4.8 preparation)**

Establish the empirical comparison that will be analyzed in Unit 5, Part B. Using the provided
benchmarking notebook and the shared complex reasoning task (a multi-step research synthesis
task provided in the LMS):
* Multi-agent run: execute your Unit 3 three-role pipeline on the benchmark task; record
task accuracy (score using provided rubric, 1–5 scale), total token count (input + output
across all agents), and wall-clock latency.
* Single-agent baseline run: execute the provided single advanced ReAct agent on the
same benchmark task with the same underlying LLM; record the same three metrics.
* Data table: populate the provided Benchmark Results Table with both runs; compute the
ratio of multi-agent to single-agent tokens and latency.
* Deliverable: Completed Benchmark Results Table — submitted with Portfolio; analyzed
in Unit 5 Part B

**Task 3 — MAS Architecture Specification: Draft Initiation (~30 min | LO 4.9)**

Begin the summative capstone document using the structured outline template provided in the
LMS. This document will be refined through peer feedback in Unit 6 before final submission.
* Identify a complex professional workflow of genuine personal relevance (e.g., automated
literature review pipeline, multi-stage due diligence analysis, coordinated content
generation and fact-checking system)
* Specify the coordination architecture pattern you intend to implement and provide a two-
sentence justification grounded in the task's decomposability and interdependency
structure
* Draft the agent role set: list each role with a one-sentence responsibility description and
the information it receives from and passes to adjacent roles
* Identify at least two anticipated coordination failure modes specific to your workflow and
describe the structural mitigation you plan to implement for each
* Deliverable: One-page MAS Architecture Specification Outline — submitted with
Portfolio; refined after Unit 6 peer review

| PORTFOLIO SUBMISSION: Module 4 Hands-On Project |
| :-- |
| The combined deliverable — AutoGen/CrewAI Notebook + Framework Comparison Report + Benchmark Results Table + MAS Architecture Specification Outline — constitutes the Module 4 Portfolio Submission. All three frameworks (LangGraph, AutoGen, CrewAI) support free community-tier usage; no paid API is required for any portfolio artifact if Ollama is used as the LLM backend. |

</details>


***

## Unit 5: Case Study / Comparative Analysis — Failure Diagnosis and Performance Evaluation

**Duration:** 1.0 hour | **Learning Objectives:** LO 4.7, LO 4.8

Unit 5 develops two distinct but complementary evaluative capacities. Part A trains diagnostic
reasoning on an ill-structured problem — an execution log that requires
systematic investigation rather than pattern-matching. Part B develops evidence-based
professional judgment on a structured empirical comparison — requiring learners to formulate
qualified, context-sensitive recommendations from their own benchmark data. Together, these
two tasks instantiate the dual-process evaluation capacity characteristic of expert AI practitioners:
the ability to diagnose what is wrong with a system and to determine whether a design choice
adds demonstrable value.

<details>
  <summary>Click to expand</summary>

**Part A — Coordination Failure Diagnosis (30 min | LO 4.7)**

Learners receive a provided multi-agent system execution log (20 coordination events across 4
agents) that contains two deliberately injected coordination failures drawn from the four
characteristic failure modes: task duplication, deadlock, contradiction, or communication
bottleneck.
* Apply the four-dimension diagnostic rubric to the execution log: for each of the 20
coordination events, note whether it exhibits symptoms of any failure dimension; tabulate
symptom frequency by dimension.
* Identify the two injected failure modes from the symptom pattern; for each, cite at least
two specific log events as supporting evidence for your diagnosis.
* For each identified failure mode, identify the proximate architectural cause — not the
symptom, but the design decision that produced the structural condition enabling the
failure. Distinguish between architectural causes and prompt-level causes.
* Propose one specific structural intervention for each failure mode — a change to the
state schema, routing logic, or agent role specification — that would prevent recurrence.
Explain the mechanism by which your proposed intervention removes the enabling
condition.
* Deliverable: Coordination Failure Diagnosis Report (minimum 350 words, structured
rubric provided; submitted as summative — 30% of module grade)

**Part B — Multi-Agent vs. Single-Agent Comparative Evaluation (30 min | LO 4.8)**

Using the Benchmark Results Table completed in Unit 4, Task 2, produce a structured
performance evaluation and evidence-based recommendation.
* Interpret each metric dimension: for task accuracy, token consumption, and latency,
state which architecture performed better and by what magnitude; calculate the
coordination overhead as (multi-agent tokens − single-agent tokens) / single-agent
tokens as a percentage.
* Formulate an evidence-based recommendation: based on your specific benchmark
results, is multi-agent architecture warranted for the tested task class? Your
recommendation must be qualified — specify the task conditions under which your
conclusion holds and at least one condition under which it would reverse.
* Acknowledge one methodological limitation of your benchmark (e.g., single-run results,
task scope, model dependency) and discuss its implication for the generalizability of
your recommendation.
* Deliverable: Comparative Evaluation Report (minimum 400 words, structured rubric
provided; submitted as summative — 25% of module grade)

</details>


***

## Unit 6: Peer Discussion and Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 4.9 (peer review and final submission)

Unit 6 instantiates a structured peer critique of capstone architecture designs. Multi-agent system design is
inherently context-dependent: the optimal coordination architecture for a legal document review
pipeline differs substantially from that for a software development automation system. This
diversity of learner domain applications ensures that peer feedback is substantively informative
rather than merely procedural, with each reviewer bringing genuine domain knowledge and
alternative architectural perspectives.

<details>
  <summary>Click to expand</summary>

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
Updated: 05/15/2026 (C. Lizárraga)



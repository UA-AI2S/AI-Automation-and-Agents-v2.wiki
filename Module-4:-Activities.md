<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Multi-Agent-Orchestration-Map.png" width=900>


## a. Self-Check Prompts (~30 minutes)

Respond to each prompt in your personal notes before proceeding to Unit 2. Aim for two to four sentences per
prompt. If you find yourself unable to answer a prompt without re-reading, return to the relevant source before
attempting the Unit 2 quiz - the quiz tests these exact conceptual relationships.

**Prompt 1 - Architecture Topology Mapping**
Sketch the communication topology for each of the four coordination architectures (hierarchical supervisor-worker,
peer collaboration network, role-based sequential pipeline, market-mechanism allocation). For each architecture,
identify one type of professional workflow from your own domain or experience that it would naturally map to, and
explain which structural property of the workflow - not just the number of participants - makes that architecture
the better fit.

**Prompt 2 - Task Lifecycle Trace**
Trace the lifecycle of a single user task through a LangGraph supervisor-worker system: describe what happens at
each stage from initial query input to final response output, naming the specific LangGraph component responsible
at each transition (StateGraph, supervisor node, conditional edge, specialist node, result aggregation). At which
transition point is coordination overhead highest, and why?

**Prompt 3 - When Not to Use Multi-Agent Architecture**
Module 2's ReAct loop is a single-agent reasoning paradigm. Describe two concrete scenarios where a single
advanced ReAct agent would be a better choice than a multi-agent pipeline. What specific characteristics of those
tasks - relating to decomposability, interdependency structure, or context window constraints - make them
unsuitable for multi-agent decomposition?

| HINT |
| :-- |
| Prompt 3 is the most analytically demanding. The instinct to always apply more powerful technology is a consistent novice error in AI engineering. Cemri et al. (2026) document cases where multi-agent pipelines produced worse output than single agents on well-defined single-domain tasks, primarily because coordination overhead. The most common specific failures include: *Step Repetition (15.7%)*. Agents get stuck unnecessarily reiterating previously completed steps; *Unaware of Termination Conditions (12.4%)*. Agents fail to recognize when a task is finished and keep trying to interact; *Disobeying Task Specifications (11.8%)*. Agents fail to adhere to the given constraints or project requirements). Your answer to Prompt 3 should engage with this coordination overhead trade-off explicitly, not just with abstract task types.


***

## b. Guided Lab Exercise 

**Duration:** 2.0 hours | **Learning Objectives:** LO 4.4 (primary), LO 4.5 (introductory)

### Lab A - Two-Agent Hierarchical System [ ~60 minutes · LO 4.4 ]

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
| The state schema is the single most architecturally consequential design decision in a LangGraph system. Every node reads from and writes to this shared state object - if a field is missing or misnamed, every downstream node fails silently (it receives None rather than an error). Before implementing any node, verify that all state fields your node needs are declared in AgentState. A missing field declaration in the TypedDict is the most common Lab A source of cryptic runtime failures.|

#### Step A2 Supervisor and Specialist Node Implementation [ ~25 minutes ]

Implement the supervisor node - a function that receives the full AgentState, calls an LLM to
decompose the input query into a focused sub-task, writes the sub-task to state['subtask'], and returns
the updated state. Then implement the specialist node - a function that reads state['subtask'],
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
to 'lab_a_execution.log' - this file is a required component of your lab submission.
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
you - a state value that changed in an unexpected way or at an unexpected point.

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Lab B, verify: (1) The Lab A Colab notebook has all cells executed with visible output. (2) lab_a_execution.log contains entries from both task prompt runs. (3) You can answer Prompt 2 from Unit 1's self-check (task lifecycle trace through LangGraph) from memory, with specific state field names. If you cannot trace the state lifecycle without consulting the code, review your Step A3 log entries before proceeding - Lab B requires this understanding to be operational, not just theoretical. |

****

### LAB B - Three-Role Pipeline: Researcher, Analyst, Critic [ ~60 minutes · LO 4.5 ]

#### Step B1 Role Specification Template [ ~15 minutes ]

Complete the provided Role Specification template for all three roles before writing any implementation
code. For each role, define: (a) the agent's name and one-sentence responsibility description; (b) the
input format - what data it receives from the preceding stage and in what structure; (c) the output
format - what data it passes to the next stage and in what structure; (d) the handoff condition - what
criterion determines that this role's task is complete and ready to pass forward; (e) one coordination
failure mode specific to this role's position in the pipeline and a structural mitigation.
The Role Specification template is submitted as a required component of the Guided Lab Submission
(see Deliverable box). A complete template prevents three of the five most common Lab B failures:
undefined input format (the agent receives unstructured text and fails to parse it), missing handoff
condition (the pipeline runs indefinitely), and no mitigation for position-specific failure modes.

| HINT |
| :-- |
|The critic agent's role specification is the most architecturally consequential: a critic that approves everything provides no quality control; a critic that rejects everything creates an infinite loop. Define the critic's approval criteria as a concrete, evaluable condition - not 'good quality' but a specific measurable property of the analyst's output (e.g., 'contains at minimum three cited sources' or 'word count between 200 and 400 words'). This specificity is what makes the handoff condition implementable rather than a vague prompt instruction.|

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
interest. Inspect the execution log for the complete coordination sequence - how many total node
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


| DELIVERABLE - SUBMISSION CHECKLIST |
| :-- |
| * Completed Module 4 Lab Starter Notebook (.ipynb) with all cells executed and visible output for both Lab A and Lab B. Filename: Module4_Unit3_Lab_[YourName].ipynb.|
| * Completed Role Specification template for the three-role pipeline (Researcher, Analyst, Critic) with all five fields completed per role. Filename: Module4_Unit3_RoleSpec_[YourName].pdf. |
| * Lab Notebook debrief responses: all three debrief questions answered in the Colab notebook's designated debrief cell. Minimum two sentences per question. |
| * lab_a_execution.log file showing structured logging from both Lab A task prompt runs. Attach as a .log or .txt file alongside the notebook. |

***

## c. Hands-On Project: Framework Comparison and Architecture Design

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
Then complete the Framework Comparison Report - a minimum 200-word structured analysis
addressing four dimensions:
* Implementation verbosity: compare lines of code and configuration complexity between your
LangGraph and alternative-framework implementations of the same three-role pipeline.
* Observability: compare the ease of tracing inter-agent communication - how clearly does each
framework expose what message was passed, by whom, and when?
* Customization flexibility: compare the ease of modifying routing logic - what would it take in each
framework to add a conditional revision cycle for the critic?
* Developer experience: one subjective assessment of cognitive overhead - which framework required
more background knowledge to get a working system running, and what specific knowledge gap
caused the most friction?


| COMMON MISTAKE - READ BEFORE SUBMITTING |
| :-- |
| The Framework Comparison Report must be evidence-based, not impressionistic. 'LangGraph felt more complex' is not an acceptable analytical claim. 'LangGraph required 47 lines of implementation code vs. AutoGen's 31 lines for equivalent pipeline functionality, and the primary complexity differential arose from explicit state schema definition, which LangGraph requires but AutoGen abstracts away through its conversation history model' is an acceptable analytical claim. Specificity is graded; general impressions are not. |

### Task 2 Single vs. Multi-Agent Performance Benchmark [ ~60 minutes · LO 4.8 preparation ]

Establish the empirical comparison dataset that you will analyze in Unit 5 Part B. Using the provided
benchmarking notebook ('Module4_Benchmark.ipynb') and the shared complex reasoning task
available in the LMS (a multi-step research synthesis task requiring information integration across
multiple domains):

**Run 1 - Multi-Agent Pipeline**
* Execute your Unit 3 three-role LangGraph pipeline on the benchmark task.
* Record task accuracy using the provided 1–5 rubric (1=incorrect/hallucinated; 2=partially correct;
3=correct but incomplete; 4=complete; 5=complete, well-structured, and evidence-grounded).
* Record total token count (input + output tokens across all agent invocations - use the token counting
utility in the benchmarking notebook).
* Record wall-clock latency in seconds from first invocation to final response.

**Run 2 - Single ReAct Agent Baseline**
* Execute the provided single advanced ReAct agent (configured in the benchmarking notebook) on the
same benchmark task with the same underlying LLM.
* Record the same three metrics: task accuracy (1–5 rubric), total token count, wall-clock latency.

**Benchmark Results Table - Complete All Fields**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/BenchmarksResults-Table.png" width=700>

(*) Coordination Overhead Ratio = (Multi-Agent Tokens − Single-Agent Tokens) / Single-Agent Tokens,
expressed as a percentage. This metric quantifies the token cost of coordination - the overhead
introduced by inter-agent communication - relative to the single-agent baseline. You will interpret this
ratio in Unit 5 Part B.

| HINT |
| :-- |
| If your multi-agent pipeline produces a higher task accuracy score than the single ReAct agent, the coordination overhead ratio tells you what you paid for that accuracy. If the single agent matches or exceeds the pipeline's accuracy, the coordination overhead ratio tells you what you paid for no benefit. Unit 5's evaluative task requires you to formulate a qualified recommendation based on this trade-off - 'qualified' means specifying the conditions under which your conclusion holds, not just reporting which number was bigger. |

### Task 3 MAS Architecture Specification - Draft Initiation [ ~30 minutes · LO 4.9 (draft) ]

Begin the summative capstone document using the structured outline template provided in the LMS
('Module4_MAS_Outline_Template.docx'). This document will be refined through peer feedback in Unit
6 before final submission. The goal at this stage is to commit to a specific professional workflow and
produce a structured one-page outline - not a final document.

1. Identify a complex professional workflow of genuine personal relevance - one that you understand
deeply enough to specify its decomposability and interdependency structure. Examples: automated
literature review pipeline, multi-stage due diligence analysis, coordinated content generation and fact-
checking system, multi-domain customer support triage, parallel software quality assurance workflow.
2. Specify the coordination architecture pattern you intend to implement and provide a two-sentence
justification grounded in the workflow's decomposability (can the task be divided into independent or
sequentially dependent sub-tasks?) and interdependency structure (are sub-task outputs consumed
by other sub-tasks, or do they contribute independently to the final output?).
3. Draft the agent role set: list each role with a one-sentence responsibility description, the information it
receives as input, and the information it passes as output to the adjacent role.
4. Identify at least two anticipated coordination failure modes specific to your workflow - not generic
failures, but failures that arise from the structural properties of the workflow you have described. For
each, describe the structural mitigation you plan to implement (a change to routing logic, state
schema design, or termination condition - not a prompt change).

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| A common error at the draft initiation stage is choosing a workflow that sounds impressive but cannot be genuinely decomposed into agent roles with distinct responsibilities. Before committing to a workflow, test it against this question: can I write a one-sentence responsibility description for each agent that does not overlap with any other agent's responsibility? If two agents share a responsibility, the workflow is not genuinely decomposed - it is a single task assigned to multiple agents, which adds coordination overhead without performance benefit. |

| SUMMATIVE SUBMISSION |
| :-- |
| * AutoGen or CrewAI notebook (.ipynb) with all cells executed and visible output. Filename: Module4_Unit4_AltFramework_[YourName].ipynb. |
| * Framework Comparison Report (minimum 200 words, four-dimension structure). Submit as a PDF or embedded in the notebook as a markdown cell. Filename:Module4_Unit4_FrameworkReport_[YourName].pdf. |
| * Completed Benchmark Results Table with all four metrics recorded for both runs and the coordination overhead ratio calculated. Filename: Module4_Unit4_BenchmarkTable_[YourName].pdf. |
| * MAS Architecture Specification Outline - one page maximum, four sections completed. Filename: Module4_Unit4_MASOutline_[YourName].pdf.|


***

## d. Peer Discussion and Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 4.9 (peer review and final submission)

**Unit 6: Peer Design Review and MAS Architecture Specification**

Unit 6 instantiates a social learning principle through structured peer critique of capstone
architecture designs. Multi-agent system design is inherently context-dependent: the optimal coordination
architecture for a legal document review pipeline differs substantially from that for a software development
automation system. The diversity of learner domain applications in this cohort ensures that peer feedback is
substantively informative - each reviewer brings genuine domain knowledge and alternative architectural
perspectives that the designer cannot generate alone. The peer exchange is not procedural compliance; it is a
structured mechanism for surfacing structural assumptions the designer has normalized and cannot therefore
evaluate objectively.

***

### Part A: Asynchronous Peer Discussion Forum

Post your MAS Architecture Specification Outline from Unit 4, Task 3 to the Module 4 Discussion Forum. Your initial
post must address two specific analytical points:
* The coordination architecture pattern you selected and the single most compelling argument for that pattern relative
to at least one alternative - specifically addressing how your choice manages the coordination overhead vs. task
quality trade-off for your particular workflow. Generic pattern descriptions without trade-off analysis will not receive
full credit.
* The coordination failure mode you are most concerned about in your design - and the specific structural mitigation
you have specified. 'Prompt-level instructions' do not qualify as structural mitigations (see Unit 5 Part A's diagnostic
rubric for the distinction).

In your reply to at least one classmate's post, provide a substantive critique in one of two forms: (a) identify a
coordination failure mode that their structural mitigation strategy may not fully address - explaining what
architectural condition remains that enables the failure; or (b) propose an alternative coordination architecture
pattern that might better serve their stated workflow requirements, with a specific argument for why the alternative
would reduce coordination overhead or improve output quality for their use case. Generic encouragement ('Great
design! I like your use of a hierarchical pattern') does not constitute an acceptable substantive critique and will be
returned for revision.

| INSTRUCTOR NOTE |
| :-- |
| The peer discussion is not simply a social exercise - it is a structured design review mechanism. Multi-agent systems designed in isolation tend to inherit the designer's blind spots: the failure modes they find most salient (usually the ones they have personally encountered) and the coordination architectures they find most familiar. A peer reviewer with a different domain background or a different implementation experience will identify structural assumptions the designer has normalized. Treat your peer's critique as diagnostic data, not as a judgment of the quality of your initial draft.|

***

### Part B: MAS Architecture Specification - Final Submission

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
transition. The role set must be non-overlapping - each agent has a distinct responsibility not duplicated by any
other.

**(c) Orchestration Framework Selection and Implementation Rationale**

Specify whether you would implement this system using LangGraph, AutoGen, or CrewAI - and justify your choice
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

**Grading Rubric - MAS Architecture Specification (20% of module grade)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/GradingRubric-MAS-Architecture.png" width=700>

**Module 4 Completion - Self-Assessment Checklist**

Before submitting your final MAS Architecture Specification, verify that you can answer each question below from
memory. If any answer is uncertain, return to the indicated unit for review.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module4-Self-Assessment-Checklist.png" width=700>

| SUMMATIVE SUBMISSION |
| :-- |
| * Forum post: MAS Architecture Specification Outline + two-point initial analysis. Post directly in LMS Discussion Forum - no file attachment needed for the post itself.|
| * Forum reply: substantive critique of one classmate's outline - failure mode gap or alternative architecture argument. Minimum 100 words.|
| * MAS Architecture Specification (minimum 700 words, five required components + peer feedback reflection paragraph). Filename: Module4_Unit6_MASSpec_[YourName].pdf. Summative - 20% of module grade. |


***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 05/21/2026 (C. Lizárraga)



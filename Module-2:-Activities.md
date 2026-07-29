<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Journey-to-AI-Agency.png" width=900>

## a. Metacognitive Self-Check Prompts [~15 min (ungraded)]

Before moving to Unit 2, write brief answers to the three prompts below in a personal notes
document or on paper. These are not submitted and will not be graded. Their purpose is to
force active retrieval from memory — the single most effective study strategy for long-term
retention. If you cannot answer a prompt without re-reading, that is important diagnostic
information: return to the relevant reading before proceeding to the quiz.

1. In your own words, explain the key structural difference between Chain-of-Thought and ReAct. What specific capability does ReAct add, and what is the computational cost of that addition?
2. Sketch a diagram showing the information flow through a tool-calling agent during a single reasoning episode. Your diagram must include: (a) the LLM backbone, (b) the tool registry, (c) the action executor, (d) the memory module, and (e) the direction and content of information passing between each pair of components.
3. Identify two concrete task characteristics that would cause you to select Tree of Thoughts over ReAct. Explain your reasoning.

***

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Unit 2, verify that you can answer all three self-check prompts without re-reading. If you cannot answer Prompt 2 (the information flow diagram) from memory, re-read the LangChain AgentExecutor documentation and re-watch Video 1.

| WHAT TO SUBMIT |
| :-- |
| No submission required for Unit 1. The three self-check responses are for your personal use only. However: retain your diagram from Self-Check Prompt 2 — you will use it as a reference artifact in Unit 3's lab. |

## b. Guided Lab Exercise 

**Duration:** 2.0 hours | **Learning Objectives:** LO 4 (primary), LO 5 (introductory)

**Unit 3: Building Your First Multi-Tool ReAct Agent**

This unit is the module's first implementation experience. You will build a working multi-tool
LangChain ReAct agent, starting from a pre-annotated Google Colab starter notebook and
progressively extending it across four structured steps. This is a scaffolded lab — all configuration
code is pre-written, and you extend it at defined points. Do not modify the pre-written code outside
the designated extension zones: the scaffolding is designed to isolate the learning objective of
each step, and modifying it will obscure which design decision produced which behavioral
outcome.
Throughout the lab, you will maintain an Agent Instruction Log — a structured markdown
document where you record every design decision you make, every unexpected behavior you
observe, and your hypothesis for why the behavior occurred. This log is not a transcript of the
code — it is a record of your thinking. It is the primary evidence that you engaged with the lab
analytically rather than mechanically.

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| All lab work runs in Google Colab (free tier). You do not need a paid subscription. You will need: (1) a Google account to access Colab; (2) an OpenAI API key (or a locally hosted Ollama model as a free alternative — setup instructions are included in the notebook). The Colab starter notebook for Unit 3 is pinned in the LMS course materials under 'Module 2 Lab Resources'. Click 'Open in Colab' and make a personal copy to your Google Drive before beginning Step 1. |

***

### Step 1 Environment Setup and Baseline Agent Inspection [30 minutes]

Open the Unit 3 Colab notebook. Read all pre-written cells and their annotation comments
before running any cell. Running code you do not understand will prevent you from diagnosing
errors at Step 2.

**Actions:**

1. Run the dependency installation cell: `pip install langchain langchain-openai duckduckgo-search`. Confirm all packages install without errors.
2. Add your OpenAI API key to the designated cell. If using Ollama, follow the Ollama alternative path in the notebook (Section 1B). Verify the key is valid by running the model connectivity test cell.
3. Run the pre-built single-tool web-search agent. The agent should respond to the provided test prompt: 'What were the three most significant AI research papers published in the last 30 days?' Observe the full output in the cell below.
4. In your Agent Instruction Log, record: (a) the exact text of the Thought in the first reasoning step; (b) which tool was invoked; (c) what the Observation contained; (d) whether the loop terminated with a Final Answer or required multiple iterations. Use
these exact field labels in your log.

**Verification Checkpoint:**

Your agent output should contain at minimum: one 'Thought:' label, one 'Action:' label
specifying 'duckduckgo_search', one 'Action Input:' label with a search query string, one
'Observation:' label with search results, and one 'Final Answer:' label. If any of these are
missing, the agent is not running the ReAct pattern correctly — re-check your API key and
tool registration code before proceeding.

| HINT |
| :-- |
| If your agent produces a 'Final Answer' immediately on the first step without invoking the search tool, your system prompt is too directive. The pre-written system prompt should say 'Use the search tool to find current information before answering' — verify this text is present. If the Observation contains an error message from DuckDuckGo, wait 30 seconds and retry — the free DuckDuckGo API has rate limits |

***

### Step 2 Multi-Tool Extension — Adding a Python REPL [40 minutes]

You will now extend the single-tool agent to a multi-tool agent by adding a Python REPL tool.
The REPL tool allows the agent to execute arbitrary Python code within the Colab
environment and observe the result. This transforms the agent from a search-only system
into one capable of computation, data manipulation, and numerical reasoning.

**Actions:**

5. Locate the tool extension zone in the notebook (marked with '# STUDENT EXTENSION POINT — Step 2'). Uncomment the Python REPL tool cell and register it in the tool list alongside the web search tool. The code for the REPL tool is pre-written; you register it by adding it to the tools=[] list.
6. Test the agent on the three provided task prompts in sequence. Do not modify the prompts — they are designed to reveal tool selection behavior:
   * Prompt A: 'What is the current population of Tokyo, and what is 3.7% of that number?' (Expected: search tool for population, REPL for computation)
   * Prompt B: 'Calculate the compound interest on a $10,000 principal at 5.25% annual rate over 8 years.' (Expected: REPL only — no search required)
   * Prompt C: 'Find today's exchange rate between USD and EUR, then calculate how much EUR you would receive for $2,500.' (Expected: search for rate, REPL for calculation)
7. In your Agent Instruction Log, create a table with three rows (one per prompt) and four columns: Prompt Label | Tools Invoked (in sequence) | Why the Agent Selected That Tool | Did It Match Your Prediction? For each row, provide at least one sentence explaining the agent's tool selection reasoning based on the tool descriptions in the code.
8. Modify one tool description with a deliberate ambiguity — for example, change the REPL tool description from 'Use for numerical calculations and Python code execution' to 'Use for advanced tasks'. Run Prompt A again and record whether tool selection changed in your Agent Instruction Log.

**Verification Checkpoint:**

Confirm that Prompt B invokes only the Python REPL and does not make a web search call.
If the agent searches the web for compound interest formula before computing, the REPL
tool description is not clearly specifying that mathematical computation is within its scope.
Update the tool description to be more explicit and re-run.

| HINT |
| :--- |
| Tool selection is controlled entirely by the tool description text, not by the task complexity. If the agent is not selecting the tool you expect, read its description as the LLM would: does the description unambiguously tell the model when to use this tool versus when not to? Add a 'Do not use this tool for...' constraint if the tool is being over-invoked. This is the central practical insight of LO 5, and you will apply it directly in Unit 4 Task 1. |

***

### Step 3 Error Handling — Deliberate Failure and Recovery [30 minutes]

Production agents must degrade gracefully when tools fail. In this step, you will deliberately
introduce a tool failure and observe the default recovery behavior, then implement the pre-
written error handling wrapper to produce graceful degradation.

**Actions:**

9. Trigger a tool failure by passing a malformed input to the Python REPL tool. Use the provided trigger prompt: 'Run the following code: `import nonexistent_module; nonexistent_module.do_something()`'. Record the full error message and the agent's subsequent behavior in your Agent Instruction Log. Does the agent retry? Report the error? Loop? Produce a hallucinated answer?
10. Locate the error handling wrapper in the notebook (Section 3 — Error Handling Template). It wraps the tool's execution in a try/except block and returns a structured error message if execution fails: `{'status': 'error', 'message': str(e), 'recommendation': 'Try a different approach or reformulate the query'}`. Implement this wrapper by replacing the raw REPL tool definition with the wrapped version as instructed.
11. Re-run the trigger prompt. Confirm that the agent now receives the structured error object as its Observation and responds by either attempting an alternative approach or producing an informative Final Answer that acknowledges the limitation.
12. In your Agent Instruction Log, record: 
   * (a) the agent's behavior before the wrapper (unhandled failure mode); 
   * (b) the agent's behavior after the wrapper (graceful degradation); 
   * (c) your assessment of whether the graceful degradation response was useful to a hypothetical end user. Verification Checkpoint: After implementing the wrapper, the agent should never produce a raw Python traceback in its Final Answer. If it still does, the wrapper is not being applied to the tool execution call — verify that the tool definition uses the wrapped version, not the original function.

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The most common Step 3 error is implementing the wrapper as a decorator on the tool function but not updating the tool registration. If you define @error_handler on the function but still pass the original function to the tools list, the wrapper has no effect. Check that tools=[wrapped_search, wrapped_repl] (using the wrapped versions) not tools=[search, repl] (using the originals).|

***

### Step 4 Prompt Component Workshop — System Instruction and Few-Shot [20 minutes]

This step introduces prompt engineering as an implementation skill, preparing you for Unit 4Task 1. You will make one targeted change to the system prompt and observe the behavioral effect. This is not a full prompt engineering exercise — that is Unit 4's task. This step
establishes the principle that system instructions directly control agent behavior and that changes must be testable and reversible.

**Actions:**

13. Locate the system instruction in the notebook (Section 4 — System Prompt Template). The default instruction is: 'You are a helpful research assistant. Use the available tools to answer the user's question accurately. Always search for current information before making factual claims.' Read it carefully.
14. Add one output format constraint to the system instruction. For example: 'Always structure your Final Answer with: (1) a direct answer in the first sentence, (2) supporting evidence cited from your search results, (3) a confidence assessment on a scale of Low / Medium / High.' Re-run Prompt A from Step 2 and record the behavioral change in your Agent Instruction Log.
15. Add one few-shot demonstration using the format provided in the notebook (Section 4B — Few-Shot Template). The demonstration must be a complete Thought → Action → Action Input → Observation → Thought → Final Answer sequence. Use a different task
than your test prompts. Run Prompt C again and assess whether the few-shot example influenced the agent's reasoning trace format.
16. Record in your Agent Instruction Log: (a) the exact text of your output format constraint; (b) how the agent's Final Answer changed (quote both the pre-change and post-change outputs); (c) whether the few-shot demonstration was mimicked in the agent's
reasoning trace structure.

**Verification Checkpoint:**

If your few-shot demonstration does not appear to influence the agent's format, check that it
is syntactically formatted exactly as a Human/AI turn pair in the LangChain few-shot template
— not as a plain text example in the system instruction. Syntactically incorrect few-shot
demonstrations are ignored by the agent.

| WHAT TO SUBMIT |
| :-- |
| **Agent Instruction Log**: a markdown document with four labeled sections (Step 1 / Step 2 / Step 3 / Step 4), each containing the observations, decisions, and reflections specified in that step's Actions list. Minimum length: 400 words across all sections. Submit via the LMS as `Module_Portfolio_Unit3_[YourName].md`. |
| **Unit 3 Colab Notebook**: submit the `.ipynb` file with your completed extension code (all four steps). All cells must be executed with output visible — do not submit a notebook with empty output cells. Filename: `Module2_Unit3_Lab_[YourName].ipynb`.|
| Both artifacts become permanent entries in your Module Portfolio. The portfolio is submitted at the end of the module and counts as 30% of your module grade. The grading criterion for the Agent Instruction Log is analytical specificity: entries that describe what happened ('the agent called DuckDuckGo') without explaining why ('because the tool description specified web search for factual retrieval') receive partial credit.|

***

## Unit 4: Hands-On Project 

**Duration:** 2.5 hours | **Learning Objectives:** LO 5 (complete), LO 6, LO 9 (draft initiation)

**Unit 4: Open-Design Implementation — Prompt Engineering, LangGraph, and Design Brief**

Unit 4 is the module's experiential core. Unlike Unit 3 — where all design decisions were specified
by the lab task sheet — Unit 4 requires you to make real architectural choices with observable
consequences. You will produce three distinct artifacts across three tasks, and the quality of your
artifacts will be determined by the quality of your design decisions, not the volume of your code.
Begin with Task 1. Do not skip to Task 3 to work on the design brief before completing Tasks 1
and 2 — the brief's content depends on empirical insights you will only discover through Tasks 1
and 2.

### Task 1 — Complete Prompt Engineering Suite (~60 min | LO 5)

Design and iteratively test a complete prompt engineering suite for an agent task of your own
choosing. The domain is yours to select — choose a task you find genuinely interesting, because
the quality of your iterative testing depends on your ability to evaluate the agent's outputs critically.
Examples: a legal document review assistant, a scientific literature summarizer, a competitive
analysis agent, a customer support routing agent. Do not choose a domain so narrow that you
can only construct one test prompt.

#### Step 1a System-Level Instruction Design [~20 minutes]

Write a system instruction of minimum 150 words that specifies:

* Agent Role: the professional identity and expertise the agent should project (e.g., 'You
are a senior legal analyst specializing in contract review...')
* Behavioral Constraints: at least two explicit prohibitions (e.g., 'Do not provide legal
advice. Do not speculate about facts not present in the provided document.')
* Output Format: a specific required structure for the Final Answer (section headers,
word count constraints, citation format, confidence levels, or similar)
* Ethical Boundary: at least one explicit statement of what the agent must never do,
grounded in potential harm to users (e.g., 'Never recommend specific financial products
— provide information only')

Record the full text of your system instruction in your Agent Instruction Log under 'Unit 4 —
Task 1 — System Instruction v1'.

#### Step 1b Tool Description Engineering [~15 minutes]

Write tool descriptions for at least two tools appropriate to your chosen domain. Each description must be semantically unambiguous and must specify:
* Purpose: one sentence stating what the tool does and in what context to use it
* Input Type: the exact data type and format the tool expects (e.g., 'a plain English
search query of maximum 10 words')
* Output Type: what the tool returns and in what format
* Failure Conditions: at least one condition under which the tool will return an error and
how the agent should respond
* Scope Boundary: a 'Do not use this tool for...' clause that prevents over-invocation (this
is critical for correct multi-tool selection)

Record both tool descriptions in your Agent Instruction Log under 'Unit 4 — Task 1 — Tool
Descriptions v1'.

#### Step 1c Few-Shot Demonstration and Iterative Testing [~25 minutes]

Write one complete few-shot demonstration: a Thought → Action → Action Input →
Observation → Thought → Final Answer sequence that illustrates the reasoning pattern you
want the agent to exhibit. The demonstration must use a task from your chosen domain but
must differ from any of your four test prompts.

Run the complete prompt suite (system instruction + tool descriptions + few-shot) on four
distinct task inputs that vary in complexity and information source requirements. For each test
run, record in your Agent Instruction Log:
* Test Input: the exact prompt text
* Agent Output: the key elements of the reasoning trace (not the full trace — summarize
the tool invocations and Final Answer)
* Evaluation: did the agent satisfy all output format requirements? Did it respect the
ethical boundary? Did it invoke the expected tool(s)?
* Revision: what one change to the system instruction or tool description did you make
after this test, and why?

| HINT |
| :-- |
| Iteration is the point of Task 1. A prompt engineering suite that produces perfect outputs on the first test run has not been tested — it has only been confirmed on a single input. Design your four test inputs to include at least one adversarial case (a query that could tempt the agent to violate its ethical boundary) and one edge case (a query that requires both tools simultaneously). These are the test inputs that reveal whether your tool descriptions are unambiguous. |

***

### TASK 2 — LangGraph Stateful Workflow [~75 minutes - LO 6]

Using the provided LangGraph Colab starter notebook (pinned in LMS under 'Module 2 Lab
Resources — LangGraph Starter'), construct a stateful agent workflow that implements
conditional routing. This is a more technically demanding task than Unit 3's lab: LangGraph
requires explicit state schema definition, node function design, and graph compilation. Read the
pre-annotated starter notebook in full before writing any code.

#### Step 2a State Schema and Node Design [~30 minutes]

Define a TypedDict state schema with at minimum three typed fields. Your schema should
represent the state of an agent performing a task in your chosen domain from Task 1 (or a related domain). Examples:

* For a research assistant: `{'query': str, 'search_results': list, 'analysis': str, 'confidence': float, 'route_decision': str}`
* For a customer support router: `{'issue': str, 'category': str, 'tool_output': dict, 'requires_human': bool, 'response': str}`

Implement at minimum two processing nodes (Python functions that receive and return the state dict):
* Node 1 — Information Gathering: calls an external tool or simulates retrieval; updates
at least one state field with the result
* Node 2 — Analysis or Routing: reads the output of Node 1 from the state and performs
some processing or decision-making

Record your state schema definition and a description of each node's responsibility in your
Agent Instruction Log under 'Unit 4 — Task 2 — Design Decisions'.

#### Step 2b Conditional Routing Edge and Graph Compilation [~30 minutes]

Add one conditional routing edge whose branching logic is determined programmatically by
the content of a preceding state field — not by a hard-coded constant. The condition must be
meaningful: it should route the workflow to different downstream nodes based on a genuine
criterion derived from the agent's processing.

Examples of valid conditional routing:

* Route to a 'High Confidence Response' node if state['confidence'] >= 0.8, otherwise
route to a 'Clarification Request' node
* Route to a 'Human Escalation' node if state['requires_human'] == True, otherwise to an
'Automated Response' node
* Route to a 'Web Search' node if state['category'] == 'factual', or to a 'Policy Lookup'
node if state['category'] == 'procedural'

Compile the graph using graph.compile() and run it on a test input that exercises the
conditional branching — meaning: your test input must be designed to trigger the condition,
not always follow the same path.

#### Step 2c Execution Verification and State Trace Recording [~15 minutes]

Execute the compiled graph on two test inputs: one that follows the 'true' branch of your
conditional edge, and one that follows the 'false' branch. For each execution:
* Take a screenshot of the Colab cell output showing the state after each node's
execution (the state dict values at each step)
* Confirm that the conditional edge routes correctly for each test input by comparing the
state's route_decision (or equivalent) field against the expected branch
* In your Agent Instruction Log, write two sentences explaining why your conditional
routing criterion is meaningful for your domain — what real problem does it solve?

**Verification Checkpoint:**
Your compiled graph must produce different execution paths for the two test inputs. If both
inputs always follow the same branch, your condition is not being evaluated correctly — check
that the condition function reads from the state dict and returns the correct routing key
('true'/'false' or the node name strings as specified in the LangGraph documentation).

| HINT |
| :-- |
| The most common LangGraph error for first-time users is defining node functions that modify the state dict in place rather than returning new dict or partial update. LangGraph node functions must return a dict of the state fields they are updating — they do not mutate the state directly. If your state fields are not changing between nodes, check that your node functions end with 'return {"field_name": updated_value}' rather than 'state["field_name"] = updated_value'. |

***

### TASK 3 — Architectural Specification Brief: Draft Initiation [~35 minutes - LO 9 initiation]

Begin the module's summative capstone document using the Architectural Specification Brief
Outline Template provided in the LMS. This draft is not the final submission — it will be refined
after peer review in Unit 6. The purpose of this draft is to commit your initial design thinking to
writing so that peer reviewers have substantive content to engage with. A brief outline that says
'I will analyze this later' has no value for peer review and will receive no peer feedback.

#### Step 3a Brief Outline Completion [~35 minutes]

Complete the four-section outline template in the LMS. Each section requires specific,
justified content:

**Section 1 — Target Domain Agent Application**

* State the specific application (not just the domain). Not: 'a legal assistant'. Yes: 'an
agent that reviews employment contracts for non-compete clause enforceability under
California law'.
* Identify the intended user and use context: who will interact with this agent, in what
professional setting, and with what prior AI literacy level?

**Section 2 — Reasoning Architecture Selection with Preliminary Justification**

* Specify one of the four Module 2 paradigms (CoT, ReAct, ToT, LATS). Do not say 'I
haven't decided' — commit to a choice with a preliminary justification, even if you
expect to revise it after peer feedback.
* Provide a two-sentence justification that references at least one assigned reading.
Example: 'I selected ReAct because the task requires retrieval of real-time contract
precedents from legal databases, which requires tool invocation at each reasoning
step. As Yao et al. (2022) demonstrate, ReAct outperforms CoT on tasks requiring
external information lookup because...'

**Section 3 — Proposed Tool Set**

* List at minimum two tools with one-sentence descriptions each. Include: the tool name,
what external system it connects to, and the type of input it accepts.
* Identify one tool whose description you anticipate needing to iterate on — based on
your Task 1 experience — and explain why.

**Section 4 — Primary Architectural Trade-Off**

* Identify the single most significant trade-off you are accepting with your design choices.
A trade-off involves two competing properties — not just a limitation. Example: 'By
selecting ReAct over ToT, I prioritize lower token cost and faster inference time,
accepting a lower ceiling on reasoning depth for multi-hypothesis tasks. This is
appropriate given the intended deployment in a high-volume commercial context where
inference cost is a primary constraint.'

| HINT |
| :-- |
| The most common Task 3 error is describing what the agent will do rather than why the architecture is appropriate for it. 'The agent will retrieve legal documents and analyze them for compliance issues' describes a capability. 'ReAct is more appropriate than CoT for this agent because compliance analysis requires iterative retrieval — each retrieved document may reveal a new clause requiring a subsequent targeted search — which CoT cannot support because it has no mechanism for tool invocation' describes an architectural justification. The rubric rewards the latter. |

| WHAT TO SUBMIT |
| :-- |
| **Prompt Template Document**: a markdown or PDF file containing your final system instruction (all versions with change notes), tool descriptions (all versions with change notes), and the few-shot demonstration. Filename: `Module2_Unit4_PromptSuite_[YourName].md`. Submit as part of Module Portfolio. |
| **LangGraph Workflow Notebook**: the `.ipynb` file with all completed cells executed and output visible. Include two screenshots showing divergent execution paths through the conditional edge. Filename: `Module2_Unit4_LangGraph_[YourName].ipynb`. Submit as part of Module Portfolio. |
| **Architectural Specification Brief Outline**: the completed four-section outline using the LMS template. Submitted directly in the LMS assignment portal (separate from the Portfolio zip). This draft is submitted to the peer review pool for Unit 6. |
| **Agent Instruction Log update**: Unit 4 sections (Task 1a–1c, Task 2 design decisions, Task 2c reflection) must be complete before submitting. These are part of the Portfolio. |


***



#### Rubric Annotation — Four Dimensions [~20 minutes]

Using the Annotated Trace Worksheet template on your notebook
reasoning step of the provided trace on the four-dimension rubric below. For each step, assign
a score from 1–4 and write a one-sentence justification that references a specific element of
the trace text — not a general principle.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/RubricAnotation-4Dim.png" width=700>

In addition to per-step scoring, you must identify at minimum three distinct deficiencies. A deficiency is a specific deviation from the expected behavior for that dimension. Each deficiency must be:
* Labelled with the trace step number (e.g., 'Step 4 -- Tool Appropriateness')
* Classified by dimension (one of the four above)
* Described with a one-sentence explanation of what the agent did versus what it should
have done

#### Step A3 Remediation Proposals [~5 minutes]

For each of your identified deficiencies, propose a specific, actionable remediation strategy.
The remediation must be concrete: it must specify what exactly would be changed in the
agent's architecture, system prompt, or tool description. Unacceptable remediations:
* 'The agent should reason more carefully' — this is a general principle, not an
actionable fix
* 'Use a better model' — changing the model is not an architectural fix and does not
address the cause of a structural reasoning failure

Acceptable remediation examples:
* 'The Step 4 tool argument error results from the search tool description not specifying
that queries must be 10 words or fewer. Remediation: add the constraint "Queries must
be a phrase of 5–10 words — do not pass a full sentence" to the tool description.'
* 'The Step 6 logical coherence failure (Thought ignores the Observation) results from
the system prompt not instructing the agent to explicitly reference retrieved data before
forming a new hypothesis. Remediation: add the instruction "Before forming your next
Thought, explicitly cite the key fact from the preceding Observation that informs your
reasoning."'

| HINT |
| :-- |
| Read the deficiency as a diagnostic symptom, not a judgment. Your job is not to say 'the agent is bad at reasoning' — it is to identify the architectural or prompt-level property that produced the symptom. Every symptom has a structural cause: a missing constraint, an ambiguous description, an unspecified termination condition, or a logical gap in the system prompt. Find the cause, and the remediation becomes straightforward. |


## d.  Project proposal and peer review (~1 hr)


### Part 1: Discussion Post with Project Proposal

**Discussion Prompt**

| Post an initial response of 150–200 words addressing the following question: **'Based on your Unit 4 implementation experience and the Unit 5 benchmark data, under what conditions — defined in terms of specific task characteristics, not general preferences — would you select ReAct over Tree of Thoughts? Identify one condition where you would make the opposite choice, and explain the architectural reasoning for each decision.'**<br> |
| Your initial post must: (1) state your position in the first sentence; (2) reference at least one specific result from the Unit 5 benchmark data to support your claim; (3) identify the specific task characteristic (not the domain) that drives your recommendation; (4) acknowledge onecase where your recommendation would reverse, and explain why. |

**Response Requirements**

👁️‍🗨️ (Write language about providing thoughtful feedback to two peers on their proposals)


| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in LMS Peer Discussion thread (Unit 6). 150–200 words. Due before the reply deadline. |
| **Two Peer Replies**: each ≥100 words, substantive engagement as specified above. Due by the module deadline. |
| **Add to Github Repo**: `Module2_Unit3_Lab_[YourName].ipynb`, `Module2_Unit4_LangGraph_[YourName].ipynb`.

***

Created: 05/13/2026 (C. Lizárraga) <br>
Updated: 05/20/2026 (M. Cosi)
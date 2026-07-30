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

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Unit 2, verify that you can answer all three self-check prompts without re-reading. If you cannot answer Prompt 2 (the information flow diagram) from memory, re-read the LangChain AgentExecutor documentation and re-watch Video 1.

## b. Guided Lab Exercise (~2 hrs)

In this lab, you will build a working multi-tool
LangChain ReAct agent, starting from a pre-annotated Google Colab starter notebook and
progressively extending it across four structured steps.

Do not modify the pre-written code outside
the designated extension zones: the scaffolding is designed to isolate the learning objective of
each step, and modifying it will obscure which design decision produced which behavioral
outcome.

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| All lab work runs in Google Colab (free tier). You do not need a paid subscription. You will need: (1) a Google account to access Colab; (2) an OpenAI API key (or a locally hosted Ollama model as a free alternative — setup instructions are included in the notebook). 

**Open the lab notebook:** [Module-2-Guided-Lab-Notebook.ipynb](Module-2-Guided-Lab-Notebook.ipynb)

The notebook contains all instructions, code, self-checks, and log entry prompts for each step. Complete each step in order.

### Step 1: Set up your environment and run an agent [30 minutes]

Follow the setup cells in the notebook. You will install dependencies, add your API key (or configure Ollama), and run a pre-built single-tool web-search agent.

**What to look for:** Your agent output must contain `Thought:`, `Action:`, `Action Input:`, `Observation:`, and `Final Answer:` labels in that order. Missing labels mean the ReAct loop is not running correctly.

**📝 Log entry:** Record the first Thought, which tool was invoked, what the Observation contained, and how many reasoning loops ran.

***

### Step 2: Multi-Tool Extension — Adding a Python REPL [40 minutes]

Extend the agent with a Python REPL tool by uncommenting the pre-written extension zone in the notebook. Then run three test prompts designed to reveal how tool selection works.

**What to look for:** Prompt B (compound interest calculation) should invoke only the Python REPL — no web search. If it searches first, the REPL tool description needs a more explicit math scope statement.

**📝 Log entry:** Fill in the three-row table (one row per prompt) with tools invoked, why the agent chose them, and whether it matched your prediction. Also record the Action 8 result after you change the description to `'Use for advanced tasks'`.

***

### Step 3: Error Handling — Deliberate Failure and Recovery [30 minutes]

Trigger a real tool failure with a provided prompt, observe the raw behavior, then implement the pre-written error handling wrapper and re-run to confirm graceful degradation.

**What to look for:** After the wrapper, the agent's Final Answer must contain no raw Python tracebacks. If a traceback still appears, the wrapped tool is not in the `tools` list — verify `tools = [search_tool, wrapped_repl_tool]`.

**📝 Log entry:** Record the agent's behavior before and after the wrapper, and assess whether the graceful degradation response would be useful to an end user.

***

### Step 4: Prompt Engineering — System Instructions and Few-Shot [20 minutes]

Add one output format constraint to the system instruction, then add a few-shot demonstration. Re-run the test prompts and compare outputs.

**What to look for:** If the few-shot demonstration has no visible effect on the agent's format, verify that it is formatted as a `Human:`/`AI:` turn pair with all six trace labels present (`Thought`, `Action`, `Action Input`, `Observation`, `Thought`, `Final Answer`). Plain-text examples placed in the system instruction are ignored.

**📝 Log entry:** Record the exact format constraint text, quote both the pre- and post-change Final Answers for Prompt A, and assess whether the few-shot format was mimicked.

| WHAT TO SUBMIT |
| :-- |
| **Add to github**: Submit the `.ipynb` file with your completed extension code (all four steps). All cells must be executed with output visible — do not submit a notebook with empty output cells. Filename: `Module2_Unit3_Lab_[YourName].ipynb`.|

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

The following rubric can be used to evaluate your agent:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/RubricAnotation-4Dim.png" width=700>

| HINT |
| :-- |
| Iteration is the point of Task 1. A prompt engineering suite that produces perfect outputs on the first test run has not been tested — it has only been confirmed on a single input. Design your four test inputs to include at least one adversarial case (a query that could tempt the agent to violate its ethical boundary) and one edge case (a query that requires both tols simultaneously). These are the test inputs that reveal whether your tool descriptions are unambiguous. |

## d.  Project proposal and peer review (~1 hr)

### Part 1: Discussion Post with Project Proposal

Your discussion post will be a Project Proposal Outline for your capstone project.  It should contain the following sections.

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

### Part 2: Give feedback to two classmates on their proposal

👁️‍🗨️ (Write language about providing thoughtful feedback to two peers on their proposals)

| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in LMS Peer Discussion thread. 150–200 words. Due before the reply deadline. |
| **Two Peer Replies**: each ≥100 words, substantive engagement as specified above. Due by the module deadline. |

***

Created: 05/13/2026 (C. Lizárraga) <br>
Updated: 05/20/2026 (M. Cosi)
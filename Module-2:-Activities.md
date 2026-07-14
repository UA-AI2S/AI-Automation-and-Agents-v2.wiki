## No-Code Automation: Agent Reasoning Architectures and Tool Integration

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Journey-to-AI-Agency.png" width=900>

***

## Module 2 Overview

| HOW TO USE THIS GUIDE 
| :-- |
| This Activity Guide is your primary navigational document for Module 2. It describes — in precise, step-by-step terms — everything you are expected to read, build, analyze, and submit across the module's six units. Each unit specifies the Bloom's cognitive level at which you are working, the learning objectives being assessed, the estimated completion time, and exactly what you need to produce and submit. Follow the units in sequence: each unit builds on the artifacts and conceptual vocabulary established in the previous one. Do not skip ahead to Unit 4's implementation task before completing the Unit 2 quiz — the quiz verifies that your conceptual foundation is solid enough to support the lab work. |

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module2_Units_plan.png" width=700>


| GRADE WEIGHT SUMMARY |
| :-- |
| Concept Quiz (Unit 2): formative only — does not count toward module grade; unlimited retakes |
| Agent Instruction Log (Units 3–4): included in Module Portfolio — portfolio counts as 30% of module grade |
| Benchmark Reflection Report (Unit 5, Part B): 20% of module grade |
| Annotated Trace Worksheet (Unit 5, Part A): formative — peer-reviewed in Unit 6; does not receive a numerical grade |
| Architectural Specification Brief (Unit 6 final submission): 50% of module grade; minimum 500 words |

***


## Unit 1: Reading + Video Content

**Duration:** 1.5 hours |  **Learning Objectives:** LO 1, LO 2, LO 3

**Unit 1: Conceptual Foundations — Reasoning Paradigms and Agent Architecture**

This unit establishes the conceptual vocabulary you will need to work effectively in every
subsequent unit. Before you write a single line of code or attempt the quiz, you must build accurate
mental representations of the four primary agent reasoning paradigms (Chain-of-Thought, ReAct,
Tree of Thoughts, LATS) and the component architecture of a tool-calling agent. The readings
and videos in this unit were selected because they are the primary source materials — the papers
and documentation that define the concepts, not secondary summaries. Working with primary
sources is a graduate-level expectation.

<details>
  <summary>Click to expand</summary>

### Step 1 Primary Readings — Focused Scope [~55 minutes]

Read the designated sections only — do not attempt to read each paper in full. Graduate-
level reading requires extraction of specific conceptual content, not complete coverage. For
each reading, identify the key claim, the core structural mechanism, and the conditions under
which the proposed approach excels or fails.

**Reading 1 — Chain of Thought Prompting [~ 10 min]**
* Wei, J. et al. (2022). [Chain-of-thought prompting elicits reasoning in large language
models](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf). NeurIPS 2022. 
  * Read: Abstract + Section 3 (Chain-of-Thought Prompting). You may skim Section 4 (Experimental Setup) but are not required to read it in full.
  * Extract: What is a reasoning trace in the CoT sense? What does CoT add to
standard few-shot prompting? What task class shows the largest CoT benefit, and
why?

**Reading 2 — ReAct: Reason + Act [~ 12 min]**
* Yao, S. et al. (2022). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629).
ICLR 2023. 
   * Read: Sections 1 and 2 (Introduction + ReAct: Synergizing Reasoning and Acting). 
   * Extract: How does ReAct differ structurally from CoT? What is the Thought/Action/Observation cycle? When does the loop terminate?

**Reading 3 — Tree of Thoughts [~10 min]**
* Yao, S. et al. (2023). [Tree of thoughts: Deliberate problem solving with large language
models](https://proceedings.neurips.cc/paper_files/paper/2023/file/271db9922b8d1f4dd7aaef84ed5ac703-Paper-Conference.pdf). NeurIPS 2023. 
   * Read: Sections 1 and 2 (Introduction + Tree of Thoughts Framework).
   * Extract: What problem does ToT solve that CoT and ReAct cannot? What does 'deliberate problem solving' mean in this context? What is the cost of this capability?

**Reading 4 — LATS: Language Agent Tree Search [~8 min]**

* Zhou, A. et al. (2023). [LATS: Language agent tree search unifies reasoning, acting, and
planning](https://arxiv.org/pdf/2310.04406). arXiv:2310.04406. 
   * Read: Abstract + Section 2 (Language Agent Tree Search).
   * Extract: What does LATS unify that prior approaches handle separately? What search strategy does LATS employ and what does that cost at inference time?

**Reading 5 — LangChain AgentExecutor [~10 min]**
* LangChain Documentation: [`AgentExecutor` Conceptual Guide and Tool Creation
Reference](https://reference.langchain.com/python/langchain-classic/agents/agent/AgentExecutor).
   * Read the entire AgentExecutor Conceptual Guide section. Pay particular attention to: the role of the tool registry, how tool descriptions are used for tool selection, and how the output parser converts LLM text to structured tool calls.

**Reading 6 — Agent Architecture Taxonomy [~5 min]**
* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The
Knowledge Engineering Review, 10(2). 
    * Read: Section 2 (Agent architectures) only. Focus on the four properties of weak agency (autonomy, social ability, reactivity, pro-activeness) and how they manifest in LLM-based agents.

**Reading 7 — Prompt Engineering Survey [~10 min]**

* Liu, P. et al. (2023). [Pre-train, prompt, and predict: A systematic survey of prompting
methods in natural language processing](https://dl.acm.org/doi/pdf/10.1145/3560815). ACM Computing Surveys, 55(9), 1–35.
   * Read: Section 3 (A Formal Description of Prompting) and Section 4 (Prompt Engineering). Focus on the four-component prompt architecture (instruction, context, input indicator, output indicator) and how each component influences model behavior.
   * Extract: How does Liu et al.'s four-component taxonomy map to the system prompt, tool description, few-shot examples, and output parser components of the AgentExecutor? This cross-mapping is directly assessed in Unit 3's Prompt Component Workshop.

***

| HINT |
| :-- |
| The most productive reading strategy for primary sources is what researchers call 'targeted extraction': before opening the paper, write down the three questions you need the paper to answer. Then read to answer those questions, not to understand every paragraph. For Readings 1–4, your three questions should always be: (1) What is the structural mechanism? (2) What task class is it designed for? (3) What is the primary failure mode or cost? If you finish a paper without being able to answer all three, re-read the introduction and conclusion before proceeding. |

***

### Step 2 Curated Video (2 videos, ~20 min combined)

Watch both videos in sequence. The first provides an implementation-level walkthrough of
LangChain's agent architecture — this is important for Unit 3's lab, not just conceptual
understanding. The second provides a platform-agnostic conceptual explanation that maps
cleanly to the paradigm distinctions you need for the Unit 2 quiz.

* **Video 1: "[LangChain Agents in 2025](https://www.youtube.com/watch?v=Gi7nqB37WEY)"** - James Briggs, Aurelio AI (~20 min)
   * Watch focus: introduction to tools, tool integration, and AgentExecutor loop. Pause when code appears — do not simply listen, read the code.
   * Note specifically: how tool descriptions are formatted in Python, and how the AgentExecutor decides which tool to call next.

* **Video 2 — "[Understanding ReACT with LangChain](https://www.youtube.com/watch?v=Eug2clsLtFs)"** - Sam Witteveen (~20 min)
   * Watch focus: the conceptual distinction between CoT and ReAct and the observation integration step.
   * As you watch, map what you see in the video to the structural definitions from Reading 2. If the video uses a different term for the same concept, note both.

***

### Step 3 Metacognitive Self-Check Prompts [~5 min (ungraded)]

Before moving to Unit 2, write brief answers to the three prompts below in a personal notes
document or on paper. These are not submitted and will not be graded. Their purpose is to
force active retrieval from memory — the single most effective study strategy for long-term
retention. If you cannot answer a prompt without re-reading, that is important diagnostic
information: return to the relevant reading before proceeding to the quiz.

1. In your own words — without copying text from the readings — explain the key structural difference between Chain-of-Thought and ReAct. What specific capability does ReAct add, and what is the computational cost of that addition?
2. Sketch a diagram showing the information flow through a tool-calling agent during a single reasoning episode. Your diagram must include: (a) the LLM backbone, (b) the tool registry, (c) the action executor, (d) the memory module, and (e) the direction and content of information passing between each pair of components.
3. Identify two concrete task characteristics that would cause you to select Tree of Thoughts over ReAct. Explain your reasoning — do not just restate the ToT paper's claims.

***

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Unit 2, verify that you can answer all three self-check prompts without re-reading. If you cannot answer Prompt 2 (the information flow diagram) from memory, re-read the LangChain AgentExecutor documentation and re-watch Video 1 before taking the quiz — LO 3 (component identification and information flow) accounts for 3 of the 15 quiz questions. |

| WHAT TO SUBMIT |
| :-- |
| No submission required for Unit 1. The three self-check responses are for your personal use only. However: retain your diagram from Self-Check Prompt 2 — you will use it as a reference artifact in Unit 3's lab. |


</details>

***

## Unit 2: Concept Quiz / Retrieval Check

**Duration:** 0.5 hours | **Learning Objectives:** LO 1, LO 2, LO 3

**Unit 2: Concept Mastery Quiz — Reasoning Paradigms and Agent Components**

The Unit 2 Concept Mastery Quiz is a formative knowledge check, not a high-stakes examination.
It is open-book — you may refer to your Unit 1 notes and readings — but is timed at 30 minutes
to discourage passive look-up in lieu of genuine understanding. The quiz does not count toward your module grade, but it serves a
critical gatekeeping function: if your score falls below 80% on any conceptual section, you will
receive an explicit advisory to re-read the relevant material before beginning Unit 3's
implementation lab. Students who enter Unit 3 with unresolved conceptual gaps produce
implementation artifacts on incorrect foundations — a significantly more expensive error to correct
in a self-paced environment.

<details>
  <summary>Click to expand</summary>

**Quiz Specifications**

- Format: 15 questions — 10 multiple choice, 5 short answer (1–2 sentences each)
- Topics: reasoning paradigm distinctions (LO 1), ReAct loop mechanics (LO 2), agent
component identification (LO 3), and compare/contrast tasks across all three objectives
- Passing threshold: 80% (12/15 correct); unlimited retakes with randomized question
order
- Feedback: detailed explanations provided immediately after each attempt, citing specific
readings
- Accessibility: available 24/7 on the LMS; compatible with assistive technologies

**Representative Sample Questions  — Study Guide**

The 15 questions you will encounter on the quiz are drawn from the question bank below. Studying
these examples is the most efficient preparation strategy. For each sample, practice answering
from memory before reading the explanatory note.

| Q1 [Multiple Choice — LO 1] |
| :-- |
| **Which reasoning paradigm interleaves thought generation with tool invocation within a single inference pass, alternating between internal reasoning and external action?** <br>
(A) Chain-of-Thought (CoT) <br>
(B) ReAct (Reason + Act) <br> 
(C) Tree of Thoughts (ToT) <br>
(D) Zero-shot chain-of-thought prompting <br> |
| **Correct answer: (B) ReAct.** <br>
*Chain-of-Thought produces a reasoning trace but does not invoke external tools. Zero-shot CoT adds 'Let's think step by step' to standard prompting. ToT branches across multiple reasoning paths. ReAct is the only paradigm that interleaves thought generation with external tool actions within a single inference episode. (Yao et al., 2022, Section 2)* |

| Q2 [Multiple Choice — LO 1] |
| :-- |
| **Which problem topology most strongly favors Tree of Thoughts over ReAct for task completion?** <br>
(A) Single-step factual lookup  <br>
(B) Linear document summarization <br>
(C) Multi-hypothesis strategic planning that requires backtracking over discarded solution paths  <br>
(D) Direct code generation from a specification  <br> |
| **Correct answer: (C) Multi-hypothesis strategic planning with backtracking.**  <br>
*ToT's branching search tree allows the system to explore multiple solution candidates simultaneously and backtrack when a path proves unproductive. Tasks with a single linear solution path (A, B, D) gain no benefit from branching and incur ToT's higher token cost for no return. (Yao et al., 2023, Section 2)* |

| Q3 [Multiple Choice — LO 2] |
| :-- |
| **In a LangChain AgentExecutor pipeline, which component is responsible for parsing the LLM's text output and routing the result to the correct external tool?** <br>
(A) Memory module <br>
(B) System prompt <br>
(C) Tool registry / Action executor <br>
(D) Output format constraint <br>
| **Correct answer: (C) Tool registry / Action executor.**  <br>
| *The LLM produces a text string indicating which tool to invoke and with what arguments. The action executor parses this string and routes the call to the tool identified in the tool registry. The system prompt informs tool selection, but it does not route calls. The memory module stores conversation state, not tool routing logic. (LangChain AgentExecutor Documentation)* |

| Q4 [Multiple Choice — LO 1]
| :-- |
| **Language Agent Tree Search (LATS) extends Tree of Thoughts by adding which classical AI search algorithm to manage the exploration of reasoning paths?** <br>
(A) A* search <br>
(B) Breadth-first search <br>
(C) Monte Carlo Tree Search (MCTS) <br>
(D) Depth-first search <br>
| **Correct answer: (C) Monte Carlo Tree Search.**  <br>
| *LATS applies MCTS to navigate the branching reasoning tree, using rollout-based value estimation to decide which branches to expand. A* and breadth/depth-first search are not used in LATS. (Zhou et al., 2023, Abstract + Section 2)* |

| Q5 [Multiple Choice — LO 2] |
| :-- |
| **A ReAct agent has been running for 12 steps and is caught in a loop: Thought 9 is identical to Thought 6, and the same tool is being invoked repeatedly with the same arguments. According to the ReAct framework, what is the most likely architectural cause of this behavior?** <br>
(A) The LLM backbone has insufficient capacity to solve the task <br>
(B) The termination condition or maximum iteration limit is not configured, and the agent has no mechanism to detect repeated states <br>
(C) The tool description is missing the tool's failure conditions <br>
(D) The few-shot demonstration contains a circular reasoning example <br>
| **Correct answer: (B) Missing termination mechanism for repeated-state detection.** |
| *ReAct agents do not inherently detect repeated states; they rely on a configured max_iterations limit or an explicit stopping condition in the agent's system prompt. Without this, the agent re-enters the same thought-action cycle indefinitely. Option C is a secondary contributing cause but is not the most likely primary cause. (Yao et al., 2022; LangChain AgentExecutor docs)* | 

| Q6 [Short Answer — LO 2] |
| :-- |
| **In 1–2 sentences, describe the termination condition for a ReAct reasoning loop and explain one behavioral consequence when the loop fails to terminate appropriately**. | 
| **Model answer (full credit):** <br>
| *'A ReAct loop terminates when the agent produces a Final Answer action — indicating it believes it has sufficient information to respond — or when a configured max_iterations limit is reached. If neither condition is met, the agent loops indefinitely, consuming tokens on repeated tool calls without producing a response, which causes runaway API cost and task failure.' Partial credit for identifying only one of the two termination mechanisms.* |

| Q7 [Short Answer — LO 3] |
| :-- |
| **List two functional components of a tool-calling agent architecture and describe the type of information each component passes to the next in sequence during a single reasoning episode.** |
| **Model answer (full credit):** <br>
| *'The LLM backbone receives the task prompt and conversation history and produces a reasoning trace that includes a tool-call specification (tool name + arguments). The action executor receives this specification, routes the call to the appropriate tool in the tool registry, and passes the tool's structured output back to the LLM backbone as an Observation in the next step.' Any two correctly identified components with accurate information-flow descriptions receive full credit.* |

| Q8 [Short Answer — LO 1] |
| :-- |
| **In 1–2 sentences, explain why Chain-of-Thought prompting alone is insufficient for a task that requires real-time web search. Which paradigm was specifically designed to address this limitation, and what does it add?** |
| **Model answer (full credit):** <br>
| *'CoT produces a sequence of reasoning steps entirely from the LLM's parametric knowledge — it cannot retrieve external information because it has no mechanism for tool invocation. ReAct extends CoT by interleaving reasoning steps with Action calls to external tools (e.g., a web search API), with the tool's output fed back as an Observation before the next reasoning step.' Full credit requires identifying both the limitation and the structural addition.* | 

***

| HINT |
| :-- |
| If you score below 80% on your first attempt, do not immediately re-take the quiz. Instead: read the explanatory feedback carefully for every question you missed, identify which reading the explanation cites, return to that reading for 10–15 minutes, and then retake. Random re-taking without targeted re-reading produces minimal score improvement and no conceptual retention. |

| WHAT TO SUBMIT |
| :-- |
| The quiz is auto-graded. No submission action is required beyond completing the quiz in the LMS. A passing score (≥ 80%) automatically unlocks Unit 3. Your score and attempt history are visible to your instructor but are not included in your module grade calculation. |


</details>

***

## Unit 3: Guided Lab Exercise 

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

<details>
  <summary>Click to expand</summary>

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


</details>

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

<details>
  <summary>Click to expand</summary>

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

</details>


***

## Unit 5: Case Study / Comparative Analysis

**Duration:** 1.0 hour | **Learning Objectives:** LO 7, LO 8

**Unit 5: Critical Evaluation — Trace Annotation and Benchmark Analysis**

Unit 5 shifts the cognitive demand from building to critically evaluating. The two analytical tasks
below — trace annotation and benchmark reflection — develop the evaluative judgment that
distinguishes a practitioner who can build an agent from one who can assess whether a given
agent design is appropriate, high-quality, and fit for a specified deployment context. Both tasks
require you to apply structured rubrics to provided materials, which means the quality of your
analysis is judged against the rubric dimensions — not against your opinion of the agent's
usefulness.



<details>
  <summary>Click to expand</summary>

### Part A — Annotated Trace Exercise (30 min | LO 7)

The Defective Trace artifact is a pre-generated agent reasoning trace of 5–8 steps, provided in
the LMS under 'Module 2 Case Study Materials'. The trace was generated by a real LangChain
ReAct agent on a multi-step research and computation task. It contains at minimum three
deliberate deficiencies distributed across the four evaluation dimensions. Download the trace file
before beginning this task. Do not attempt to run the trace yourself — your task is to evaluate it,
not to reproduce it.

#### Step A1 Download and Read the Full Trace [~5 minutes]

Read the entire trace from Step 1 to the Final Answer before annotating any individual step.
Resist the impulse to annotate as you read the first time — first-read annotations are typically
fixated on the first problem encountered and miss the systemic patterns that are more
analytically significant.

As you read the full trace, write down in your own notes (not yet in the worksheet): (a) your
hypothesis for what the agent was trying to do; (b) where the agent's behavior seemed
unexpected; (c) whether the Final Answer appears correct — and if so, does the reasoning
that led to it appear sound?

#### Step A2 Rubric Annotation — Four Dimensions [~20 minutes]

Using the Annotated Trace Worksheet template (downloadable from LMS), annotate each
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

***


### Part B — Benchmark Reflection Report (30 min | LO 8 |  20% of module grade) 

The pre-executed benchmark dataset is available in the LMS under 'Module 2 Case Study
Materials — Benchmark Data'. The dataset is structured analogously to established agent
evaluation benchmarks such as GAIA (Mialon et al., 2023) — which tests general AI assistants
on real-world tasks requiring multi-step tool use — and HotpotQA (Yang et al., 2018) — a multi-
hop question answering benchmark requiring synthesis across multiple retrieved sources. The
Module 2 dataset contains results from 10 structured reasoning tasks (T1–T10) run on two
architectures: Chain-of-Thought (CoT) and ReAct. Task types span single-step retrieval
(analogous to HotpotQA single-hop), multi-hop synthesis (analogous to HotpotQA multi-hop), and
open-ended tool-use chains (analogous to GAIA Level 1 tasks). For each task, the dataset reports
task accuracy (0–1), mean token consumption per episode, and average latency in seconds.
You are not required to reproduce the benchmark. You are required to analyze the provided
results, formulate evidence-based conclusions, and write a structured reflection report of
minimum 300 words. Familiarity with GAIA and HotpotQA is expected: both are discussed in your
Module 2 assigned readings and will appear in the Module 5 evaluation benchmark survey. Use
the structure below.

#### Step B1 Benchmark Analysis — Write Your Report [~25 minutes]

Your Benchmark Reflection Report must address all three of the following analytical
questions. Use the section headers below in your submission.

**Section 1 — Performance Analysis and Mechanistic Explanation [~120 words]**

Identify the task type(s) on which each architecture performed better. Do not simply state
'ReAct was better on task T3' — explain mechanistically why the structural difference between
CoT and ReAct would produce that performance difference on that specific task type. Your
explanation must reference the structural properties of the architectures (from your Unit 1
readings), not just the benchmark numbers.

**Section 2 — Deployment Scenario Analysis [~120 words]**

Describe two specific deployment scenarios in which the benchmark results would alter your
architectural recommendation — meaning: scenarios where the performance difference is
large enough to be decision-relevant. For each scenario, explain: (a) the operational context;
(b) which architecture the benchmark recommends for that context; (c) the specific metric(s)
that drive the recommendation. Scenarios must be concrete: 'a high-volume customer support
system processing 10,000 queries per day with a $0.002 per-query cost cap' is concrete; 'a
business application' is not.

**Section 3 — Methodological Limitation [~60 words]**

Identify one specific methodological limitation of this benchmark and explain its implications
for the generalizability of the conclusions. The limitation must be specific to the design of this
benchmark (task scope, model dependency, evaluation metric validity, sample size, etc.) —
not a generic statement that 'benchmarks are limited'.

***

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| Part B is the only Unit 5 artifact that is graded numerically (20% of module grade). The rubric has three dimensions matching the three report sections. The most common reason for losing points in Section 1 is describing what happened (CoT scored lower on T7) without explaining why the structural difference between the two architectures would produce that outcome. Section 1 rubric: (4) mechanistic explanation grounded in paradigm structure + reading citation; (3) reasonable explanation but not grounded in reading; (2) description without explanation; (1) incorrect or absent. |

| HINT |
| :-- |
| For Section 3, the single most defensible methodological limitation of any benchmark comparing two architectures on 10 tasks is model dependency: the benchmark results may reflect properties of the specific model used (e.g., GPT-4o) rather than the architecture itself. A different model may show different relative performance across the same architectures. This is worth one focused paragraph — explain what model dependency means, why it matters here, and how a researcher would test whether the conclusion is model-dependent. |

| WHAT TO SUBMIT |
| :-- |
| **Annotated Trace Worksheet**: completed worksheet using the provided LMS template. All trace steps scored on all four dimensions with one-sentence justifications. Three or more deficiencies identified and classified. Three or more remediation proposals. Submitted as formative — not graded numerically, but peer-reviewed in Unit 6. Filename: `Module2_Unit5_TraceWorksheet_[YourName].pdf`. |
| **Benchmark Reflection Report**: minimum 300 words, structured with the three section headers specified above. Submitted as a separate document in the LMS assignment portal. This submission receives a numerical grade (20% of module grade). Filename: `Module2_Unit5_BenchmarkReport_[YourName].pdf`. |


</details>

***

## Unit 6: Peer Discussion and Capstone

**Duration:** 0.5 hours | **Learning Objectives:** LO 9 (peer review of brief outline)

**Unit 6: Peer Synthesis and Final Capstone Submission**

Unit 6 has two components that are separable but related. The Peer Discussion is a structured
asynchronous exchange designed to surface genuine intellectual disagreement about
architectural trade-offs — it is not a forum for social validation or generic encouragement. The
Architectural Specification Brief Final Submission is the module's primary summative artifact and
should reflect both your independent design thinking from Unit 4 and the specific insights you
gained from peer exchange in this unit.

<details>
  <summary>Click to expand</summary>

### COMPONENT A — Peer Discussion [30 minutes - L2–L4]

**Discussion Prompt**
| DISCUSSION PROMPT — ARCHITECTURAL TRADE-OFFS IN AGENT DESIGN |
| :-- |
| Post an initial response of 150–200 words addressing the following question: **'Based on your Unit 4 implementation experience and the Unit 5 benchmark data, under what conditions — defined in terms of specific task characteristics, not general preferences — would you select ReAct over Tree of Thoughts? Identify one condition where you would make the opposite choice, and explain the architectural reasoning for each decision.'**<br> |
| Your initial post must: (1) state your position in the first sentence; (2) reference at least one specific result from the Unit 5 benchmark data to support your claim; (3) identify the specific task characteristic (not the domain) that drives your recommendation; (4) acknowledge onecase where your recommendation would reverse, and explain why. |

**Response Requirements**

After posting your initial response, reply to at minimum two peers' posts with substantive
engagement. Substantive engagement means all three of the following:
* Reference a specific claim in your peer's post by quoting or paraphrasing it (do not just say
'I agree with your point about ReAct')
* Provide either: (a) an evidence-based extension of their argument ('Your claim about ToT
for strategic planning is supported by the benchmark result for T7, which also shows...');
OR (b) an evidence-based challenge ('I read your condition differently — the benchmark
shows that ReAct actually outperforms ToT on T5, which is a planning task, because...')
* Formulate a follow-up question that your peer could use to refine or stress-test their
argument ('How would your recommendation change if the deployment context had a strict
3-second latency budget per query?')

| HINT |
| :-- |
| Genuine intellectual disagreement is the highest-value outcome of peer discussion in a self-paced course. If you agree completely with a peer's post, look more carefully — either they have made an implicit assumption you would not make, or they have over-generalized from the benchmark data to a broader claim. Challenge the assumption or the generalization constructively. Posts that only agree and add examples do not meet the substantive engagement standard.|

**Trace Worksheet Peer Review**

In addition to the discussion post, you will receive one peer's Annotated Trace Worksheet from
Unit 5 for review. Review their worksheet using the following structured criteria:
* Diagnosis Validity: did your peer correctly identify the deficiency as a tool appropriateness
problem (vs. a coherence or efficiency problem)? If not, explain your alternative
classification and your reasoning.
* Remediation Specificity: is each proposed remediation concrete and actionable, or does it
remain at the level of a general principle? Quote the specific remediation and assess it.
* Missed Deficiency: identify one deficiency your peer did not annotate. Describe it using the
four-dimension rubric vocabulary.

Submit your trace worksheet review as a reply within the Unit 6 Peer Review thread in the LMS.
Minimum 100 words.

***

### COMPONENT B — Architectural Specification Brief: Final Submission [50% of module grade]

Submit the complete and final version of your Architectural Specification Brief. This is the primary
summative artifact for Module 2. It integrates all learning from Units 1–6 and requires you to
demonstrate: (1) mastery of the four reasoning paradigm distinctions (LO 1); (2) principled
architectural selection grounded in task analysis (LOs 1, 8); (3) tool design at the level of semantic
precision (LOs 4, 5); (4) memory and state management strategy (LO 6); and (5) evidence-based
trade-off analysis (LO 8, 9).

**Brief Specifications**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/ArchitecturalSpecificationBrief.png" width=700>

**Grading Rubric -- Architectural Specification Brief**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/GradingRubric-ArchitecturalSpecificationBrief.png" width=800>

| HINT |
| :-- |
| The single most differentiating criterion between a Distinguished and Proficient brief is the trade-off analysis. A trade-off is not a limitation ('ReAct is limited because it cannot backtrack'). A trade-off is a deliberate choice that accepts a cost in exchange for a benefit in a specific context ('By choosing ReAct over ToT, I accept a lower ceiling on reasoning depth in exchange for approximately 60–70% lower token cost per episode — as supported by the Unit 5 benchmark results for tasks T4 and T8 — which is appropriate because my deployment context processes 50,000 queries per day and inference cost is a primary operational constraint'). Quantify where possible. Cite the benchmark data you analyzed in Unit 5. |


| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in LMS Peer Discussion thread (Unit 6). 150–200 words. Due before the reply deadline. |
| **Two Peer Replies**: each ≥100 words, substantive engagement as specified above. Due by the module deadline. |
| **Trace Worksheet Peer Review**: submitted as a reply in the Unit 6 Peer Review thread. ≥100 words covering the three review criteria above.|
| **Architectural Specification Brief** — Final Submission: PDF, ≥500 words, via LMS assignment portal. This is your primary summative artifact (50% of module grade).Filename: `Module2_Brief_Final_[YourName].pdf`. |
| **Module Portfolio** — Final Submission: a single ZIP archive containing: `Module2_Unit3_Lab_[YourName].ipynb`, `Module_Portfolio_Unit3_[YourName].md` (Agent Instruction Log), `Module2_Unit4_PromptSuite_[YourName].md`, `Module2_Unit4_LangGraph_[YourName].ipynb`, and the Unit 4 Agent Instruction Logsections. Submit via the LMS Portfolio portal. Portfolio counts as 30% of module grade. |


</details>

***

Created: 05/13/2026 (C. Lizárraga) <br>
Updated: 05/20/2026 (M. Cosi)
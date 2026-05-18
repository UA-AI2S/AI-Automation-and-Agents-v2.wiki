## No-Code Automation: Agent Reasoning Architectures and Tool Integration

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Journey-to-AI-Agency.png" width=900>

***

## Module 2 Overview

| HOW TO USE THIS GUIDE 
| :-- |
| This Activity Guide is your primary navigational document for Module 2. It describes — in precise, step-by-step terms — everything you are expected to read, build, analyze, and submit across the module's six units. Each unit specifies the Bloom's cognitive level at which you are working, the learning objectives being assessed, the estimated completion time, and exactly what you need to produce and submit. Follow the units in sequence: each unit builds on the artifacts and conceptual vocabulary established in the previous one. Do not skip ahead to Unit 4's implementation task before completing the Unit 2 quiz — the quiz verifies that your conceptual foundation is solid enough to support the lab work. |

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Module2_Units_plan.png" width=700>


| GRADE WEIGHT SUMMARY |
| :-- |
| * Concept Quiz (Unit 2): formative only — does not count toward module grade; unlimited retakes |
| * Agent Instruction Log (Units 3–4): included in Module Portfolio — portfolio counts as 30% of module grade |
| *  Benchmark Reflection Report (Unit 5, Part B): 20% of module grade |
| * Annotated Trace Worksheet (Unit 5, Part A): formative — peer-reviewed in Unit 6; does not receive a numerical grade |
| * Architectural Specification Brief (Unit 6 final submission): 50% of module grade; minimum 500 words |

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
* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1:-Intelligent-Agents-(book-summary)). The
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

### Step 2 Curated Video (2 videos, ~30 min combined)

Watch both videos in sequence. The first provides an implementation-level walkthrough of
LangChain's agent architecture — this is important for Unit 3's lab, not just conceptual
understanding. The second provides a platform-agnostic conceptual explanation that maps
cleanly to the paradigm distinctions you need for the Unit 2 quiz.

**Video 1 — LangChain Agents Explained [~20 min]**
* Source: LangChain Official YouTube Channel. Search: 'LangChain Agents Explained'.
   * Watch focus: AgentExecutor loop, tool registration syntax, and the full ReAct reasoning trace with code. Pause when code appears — do not simply listen, read the code.
   * Note specifically: how tool descriptions are formatted in Python, and how the AgentExecutor decides which tool to call next.

**Video 2 — ReAct Pattern Explained [~15 min]**
* Source: freeCodeCamp YouTube Channel. Search: 'ReAct Pattern Reasoning Acting LLMs'.
   * Watch focus: the conceptual distinction between CoT and ReAct; the observation integration step; comparison with standard prompting.
   * As you watch, map what you see in the video to the structural definitions from Reading 2. If the video uses a different term for the same concept, note both.

***

### Step 3 Metacognitive Self-Check Prompts [ ~5 min (ungraded)]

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

## Unit 3: Guided Lab Exercise — Multi-Tool ReAct Agent

**Duration:** 2.0 hours | **Learning Objectives:** LO 4 (primary), LO 5 (introductory)

This structured, step-by-step exercise walks learners through building their first multi-tool ReAct
agent using LangChain's `AgentExecutor`. The lab is scaffolded using a worked-example: all boilerplate and configuration code is pre-written and annotated; learners extend starter code at each step, progressively increasing complexity. The
platform is Google Colab (free tier), ensuring zero-cost accessibility. All steps include a free-tier
alternative path using Ollama for local model hosting.

<details>
  <summary>Click to expand</summary>

**Lab Step Sequence**
* Step 1 — Environment Setup (30 min): Install dependencies via pip in Colab; configure
API key (or launch Ollama locally); run the provided single-tool web-search agent
baseline; inspect the full output trace and identify the Thought/Action/Observation
pattern.
* Step 2 — Multi-Tool Extension (40 min): Add a Python REPL (Read-Evaluate-Print-Loop) tool to the existing agent;
test agent tool-selection behavior with three provided task prompts of varying
complexity; document in the Agent Instruction Log which tool was invoked for each
prompt and why the agent selected it.
* Step 3 — Error Handling Patterns (30 min): Deliberately trigger a tool failure by passing
a malformed input; observe agent recovery behavior; implement the provided error-
handling wrapper in the tool definition; confirm the agent now degrades gracefully.
* Step 4 — Prompt Component Workshop (20 min): Modify the system instruction with
one targeted change (e.g., add an output format constraint); observe the behavioral
delta; test one few-shot demonstration example; record all observations in the Agent
Instruction Log.

| DELIVERABLE: Guided Lab Submission |
| :-- |
| Submit the completed Colab notebook (.ipynb) with all cells executed and output visible, plus the partially completed Agent Instruction Log (template provided). This submission is formative — ungraded but required to unlock Unit 4. Instructor feedback is provided via automated rubric within 24 hours. |

</details>

***

## Unit 4: Hands-On Project — Reasoning Agent Portfolio Build

**Duration:** 2.5 hours | **Learning Objectives:** LO 5 (complete), LO 6, LO 9 (draft initiation)

The Hands-On Project is the experiential core of Module 2. Learners apply all concepts from Units
1–3 to build two interconnected technical artifacts and initiate the module's summative capstone
document. This three-task structure embodies the Active Experimentation phase of the
experiential learning cycle: learners make real design decisions — not simulations — that have
observable consequences in running code. All artifacts become permanent entries in the Module
Portfolio, to be extended in subsequent modules in response to evolving course concepts.

<details>
  <summary>Click to expand</summary>

**Task 1 — Complete Prompt Engineering Suite (~60 min | LO 5)**

Design and iteratively test a full set of prompt components for a defined agent task of your
choosing:
* System-level instruction (minimum 150 words): specify agent role, behavioral
constraints, output format, and at least one explicit ethical boundary
* Tool descriptions for at least two tools: each description must be semantically
unambiguous, specifying the tool's purpose, input type, output type, and failure
conditions
* Minimum one few-shot demonstration: a complete Thought/Action/Observation example
that illustrates the desired reasoning pattern
* Iterative testing: run the suite with 4 distinct task inputs; document prompt changes
between iterations and their behavioral effects in the Agent Instruction Log
* Deliverable: Prompt Template Document — structured markdown or PDF with version
notes (submitted as part of Module Portfolio)

**Task 2 — LangGraph Stateful Workflow (~75 min | LO 6)**

Using the provided LangGraph Colab starter notebook, construct a stateful agent workflow
meeting the following minimum specifications:
* Define a state schema with at least three typed fields (e.g., query: str, tool_output: dict,
decision: str)
* Implement at least two processing nodes with distinct responsibilities
* Add one conditional routing edge whose branching logic is programmatically determined
by the content or metadata of a preceding tool output — not by a hard-coded constant
* Compile the graph and execute on a test input, verifying that state transitions occur
correctly
* Deliverable: LangGraph workflow code (.py or .ipynb) with execution screenshot
showing state transitions (submitted as part of Module Portfolio)

**Task 3 — Architectural Specification Brief: Draft Initiation (~35 min | LO 9)**

Begin the summative capstone document by completing the structured outline template provided
in the LMS. The brief will be refined after Unit 6 peer review and submitted as the module's primary
summative assessment.
* Identify your target domain-specific agent application (e.g., legal document review
assistant, scientific literature summarizer, customer support router)
* Specify the reasoning architecture you intend to implement and provide a preliminary two-sentence justification referencing at least one course reading
* List your proposed tool set with one-sentence descriptions for each tool
* Identify the single most significant architectural trade-off you anticipate
* Deliverable: One-page Brief Outline — submitted with Portfolio; refined after Unit 6 peer review

| PORTFOLIO SUBMISSION: Module 2 Hands-On Project |
| :-- |
| The combined deliverable — Multi-Tool Agent Code + LangGraph Workflow + Prompt Template Document + Brief Outline — constitutes the Module 2 Portfolio Submission (graded summative, 50% of module grade, together with the completed Architectural Specification Brief submitted after Unit 6). Free-tier learners may substitute Ollama + n8n Community Edition for any OpenAI API dependency. |

</details>

***

## Unit 5: Case Study / Comparative Analysis

**Duration:** 1.0 hour | **Learning Objectives:** LO 7, LO 8

Unit 5 develops critical evaluative capacity through two structured analytical tasks. Part A trains
the metacognitive monitoring skill central to self-regulated learning  —
students apply evaluative standards to an agent's reasoning process, directly analogous to
monitoring their own thinking. Part B introduces empirical benchmarking methodology, developing
the evidence-based judgment that distinguishes principled architectural choice from arbitrary tool
preference.

<details>
  <summary>Click to expand</summary>

**Part A — Annotated Trace Exercise (30 min | LO 7)**

Learners receive a module-provided defective agent reasoning trace (5–8 reasoning steps,
submitted as a formatted plain-text file in the LMS). The trace deliberately contains multiple
categories of deficiency across the four evaluation dimensions.
* Annotate each trace step using the provided four-dimension rubric: (1) logical
coherence, (2) tool appropriateness, (3) reasoning efficiency, (4) termination quality.
Score each step on a 1–4 scale with a one-sentence written justification.
* Identify at minimum three distinct deficiencies, each classified by dimension and labeled
with the trace step number.
* Propose a specific, actionable remediation strategy for each deficiency — not a general
principle, but a concrete modification to the agent's instruction, tool description, or loop
configuration.
* Deliverable: Completed Annotated Trace Worksheet (provided template, submitted as
formative — ungraded but peer-reviewed in Unit 6)


**Part B — Benchmark Reflection Report (30 min | LO 8)**

Learners review a pre-executed benchmark dataset provided by the instructor, comparing Chain-
of-Thought versus ReAct across 10 structured reasoning tasks. The dataset reports task
accuracy, mean token consumption per episode, and average latency for each architecture.
* Analyze which architecture performed better on which task type and propose a
mechanistic explanation grounded in the structural differences between CoT and ReAct.
* Identify two specific deployment scenarios in which the benchmark results would alter
the architectural recommendation — explain the reasoning for each.
* Acknowledge one methodological limitation of the benchmark (e.g., task scope, model
dependency, evaluation metric validity) and discuss its implications for generalizability.
* Deliverable: Benchmark Reflection Report (300 words minimum, structured rubric
provided; submitted as summative — 20% of module grade)

</details>

***

## Unit 6: Peer Discussion and Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 9 (peer review of brief outline)

Unit 6 instantiates the Social Presence component of the Community of Inquiry framework: asynchronous peer exchange creates a connected learning community in which learners are not isolated in their self-paced work but benefit from the diverse
analytical perspectives of their cohort. The discussion prompt is designed to surface genuine
intellectual disagreement about architectural trade-offs, ensuring that peer exchanges produce
substantive learning rather than social validation.

<details>
  <summary>Click to expand</summary>

| Discussion Prompt |
| :-- |
| Post your Architectural Specification Brief outline from Unit 4, Task 3. In your initial post, address two specific points: (1) the reasoning architecture you selected and the single most compelling justification for that choice relative to at least one alternative architecture; and (2) the trade-off you found most difficult to resolve in your design. In your reply to at least one classmate, provide a specific, substantive observation — either questioning an assumption embedded in their architecture choice or identifying a deployment constraint they may not have considered. Generic encouragement does not constitute an acceptable response. |

**Summative Capstone: Architectural Specification Brief (Final Submission)**

Following peer feedback, complete and submit the full Architectural Specification Brief as the final
summative artifact of Module 2 (minimum 500 words). Incorporate at least two specific insights
from peer review into the final submission, identified explicitly in a brief reflection paragraph
appended to the document.

| GRADING RUBRIC — Architectural Specification Brief (30% of module grade) |
| :-- |
| - Reasoning architecture justification (25%): evidence-based rationale citing course literature |
| - Tool set design and description quality (25%): precision, semantic completeness, error-case specification |
| - Memory and state management strategy (20%): appropriate memory type(s) identified and justified |
| - Trade-off analysis and deployment context (20%): at least two trade-offs explicitly acknowledged with deployment rationale |
| - Writing quality and peer feedback integration (10%): clarity, academic register, explicit incorporation of peer review |


</details>

***

Created: 05/13/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga)
## From Prompts to Pipelines: Thinking Like an Automation Designer.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Automation-Designers-LP.png" width=900>

****

This Activity Guide is your primary navigational document for Module 1. It describes — in step-by-step terms —
everything you are expected to read, build, analyze, and submit across the module's six units. Module 1 is the
foundational gateway of the course: every subsequent module presupposes the mental models, vocabulary, and
real-world workflow documentation you produce here. Follow the units in sequence. Do not skip ahead to Unit 4's
Workflow Audit before completing the Unit 3 labs — the labs build the tool intuition that makes the audit analytically
meaningful.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Module1_Units_Plan.png" width=700>

(*) Unit 3 is formative (ungraded for points) but required to unlock Unit 4. Unit 5 is formative but peer-reviewed in Unit 6.

| Grade Weight Summary |
| :-- |
| Workflow Audit Project (Unit 4). Primary module grade — see Unit 4 rubric |
| Discussion Forum Post + Peer Reply (Unit 6). Completion grade (graded for participation, not content quality) |
| Lab Submissions (Units 3, 5, 6).  Formative only — required for portfolio, not graded numerically  |
| Concept Quiz (Unit 2). Formative only — two attempts; best score retained |

| INSTRUCTOR NOTE |
| :-- |
| Module 1 is the only module where the primary graded deliverable — the Workflow Audit Project — is returned to you in every subsequent module for extension and refinement. The quality and specificity of the three workflow maps you produce in Unit 4 directly determines the quality of your applied work in Modules 2 through 5. Treat the Workflow Audit as a long-term professional asset, not a single-module assignment.|

***

## Unit 1: Reading + Video Content

**Duration:** 1.5 hours  |   **Learning Objectives:** LO 1.1, LO 1.2

**Unit 1: Conceptual Foundations — Agents, Automation, and the Tool Stack**

Unit 1 provides the conceptual foundation for the entire course. Before you write a single prompt, run a single tool,
or map a single workflow, you need accurate mental representations of three constructs that every subsequent
module takes for granted: the agent loop, the automation paradigm taxonomy, and the difference between an AI
agent and a chatbot, script, or pipeline. The readings and videos in this unit were selected because they are the
closest available primary and secondary sources for these concepts — not summaries, not blog posts. Work with
the actual papers and documentation. Graduate-level literacy means engaging with the source.

<details>
  <summary>Click to expand</summary>

### Step 1 Diagnostic Self-Survey [ ~10 minutes (before readings) ]

Complete the 12-question Diagnostic Knowledge Survey in the LMS before opening any readings.
This is ungraded and takes approximately 10 minutes. The survey covers: prior experience with
automation tools, your current working definition of 'AI agent,' comfort level with Python, and one open-
ended prompt — 'Name one repetitive task at work or school that you wish you could hand off.' Do not
look up answers before completing it. The survey's purpose is to capture your current mental models
before instruction begins, which is the baseline the course uses to measure growth.

Your responses are visible to the instructor before Module 2 begins. Immediately after submission, you
receive anonymized cohort summary feedback comparing your prior experience profile to the rest of
the class. This comparison is genuinely informative: learners consistently misjudge their relative
experience level before seeing peer data. Read the feedback carefully — it calibrates your
expectations for how much technical detail will be assumed versus explicitly taught.

The open-ended prompt ('Name one repetitive task you wish you could hand off') seeds the most
important deliverable in the course: the Workflow Audit Project in Unit 4. Write something real. The
quality of your Unit 4 submission depends entirely on choosing genuine workflows from your practice,
not generic examples. The survey is your first opportunity to start identifying those workflows.

### Step 2 Assigned Readings — Focused Scope [ ~35 minutes ]

Read the designated sections only. For each reading, use the targeted extraction strategy: before
opening the document, write down the three questions you need it to answer. Read to answer those
questions, not to cover every paragraph. Graduate-level reading is selective, not comprehensive.

**Reading 1 — LangChain Conceptual Guide: What Are Agents? [~20 min]**
- LangChain Conceptual Guide — ["What Are Agents?"](http://python.langchain.com/docs/concepts/agents). Covers the agent loop, tool use, and the difference between chains and agents. 
   * Read the full Conceptual Guide section. This is not an academic paper — it is the authoritative
implementation reference for the agent framework used throughout the course.
   * Extract: (1) The precise definition of the agent loop — perceive, plan, act, observe — as
LangChain operationalizes it. (2) What distinguishes a 'chain' from an 'agent' in LangChain's
architecture. (3) The role of tool calling: how an agent selects, invokes, and receives output from
a tool.

**Reading 2 — Wooldridge & Jennings (1995): Intelligent Agents [~8 min]**
- Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1:-Intelligent-Agents-(book-summary)). The Knowledge Engineering Review, 10(2), 115–152. 
   * Read: Section 2 only — agent properties: autonomy, social ability, reactivity, pro-activeness.
Approximately 8 pages.
   * Extract: The four properties of 'weak agency' and how each maps to an observable behavior in an
LLM-based agent. Note: Wooldridge & Jennings (1995) pre-dates LLMs. The point is not to
memorize their taxonomy but to use it as analytical vocabulary for distinguishing agents from non-
agent systems.

**Reading 3 — Ng et al. (2021): AI Literacy Framework [~6 min]**
- Ng, D. T. K., et al. (2021). [Conceptualizing AI literacy: An exploratory review](https://www.sciencedirect.com/science/article/pii/S2666920X21000357). Computers and Education: Artificial Intelligence, 2, 100041. 
   * Read: Abstract + Section 3 — the four-pillar AI literacy model (Know, Use, Evaluate, Create).
Approximately 6 pages.
   * Extract: What does each pillar mean as a measurable behavioral competency? How does this
course's six-unit structure map to the four pillars? (Unit 1 → Know; Units 3–4 → Use; Unit 5 →
Evaluate; Module 5 capstone → Create.)

**Reading 4 — Automation Landscape Overview [~5 min]**

- [Syllabus v2.0 Automation Landscape Overview](https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/docs/AI_Automation_Agents_Syllabus_v2.pdf). Covers the no-code,
low-code, and code-first automation paradigms with tool examples and the six comparison criteria
used in Unit 5's Paradigm Comparison Diagram.
   * Extract: The name, primary target user, setup requirement, and one representative tool for each
of the three paradigms. These four data points per paradigm are the minimum vocabulary for the
Unit 2 quiz.

| HINT |
| :-- |
| The most common Unit 1 error is reading for coverage rather than extraction. You do not need to understand every sentence of Wooldridge & Jennings (1995) — it is a 1995 multi-agent systems survey paper, and much of it predates modern LLMs entirely. Your task is to extract the four properties of weak agency (autonomy, social ability, reactivity, pro-activeness) and verify that you can apply each property to a concrete LLM-agent behavior. If you can do that after reading Section 2, you are done with Reading 2. Close the paper and move on. |

### Step 3 Curated Video Content [ ~45 minutes ]

Watch both videos in sequence. Download the structured note-taking template from the LMS before
pressing play on Video 1. The template has designated fields for each concept — fill it in while
watching, not from memory afterward. Pause when the presenter introduces a new tool or framework
and write its name, its paradigm category (no-code, low-code, or code-first), and one distinguishing
feature before resuming.

**Video 1 — What Are AI Agents? [~25–30 min]**

- "[What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI)" - IBM Technology (~12 min). 
   * Watch focus: The agent loop (perceive → plan → act → observe), tool use with concrete
examples, and the automation stack from simple scripts to multi-agent systems. This video is
longer but accessible — do not skip it because it feels introductory. The application-oriented
framing is intentional: it provides the intuition that makes the theoretical readings from Step 2
immediately meaningful.
   * Note-taking target: Add at least five entries to your note-taking template from this video. Each
entry must include the concept name, a brief definition in your own words, and one example.

**Video 2 — Automation Landscape Overview [~15–20 min]**
- "[AI Agent Fundamentals](https://www.youtube.com/watch?v=GScUjc-A4yE)" - codebasics  (~20 min). 
   * Watch focus: The visual map of the automation ecosystem from IFTTT/Zapier (no-code) through
n8n/LangChain (low-code) to custom agent frameworks (code-first). This video's primary value is
schema-building — it gives you a spatial mental representation of where each tool sits in the
ecosystem.
   * Note-taking target: Add five more entries from this video. After watching, verify that your note-
taking template includes at least one tool name in each of the three paradigm categories.

### Step 4 Metacognitive Self-Check Prompts [ ~10 minutes (ungraded) ]

Before moving to Unit 2, write brief answers to the three prompts below in a personal notes document
or on paper. These are not submitted and will not be graded. Their purpose is to force active retrieval
from memory — if you cannot answer a prompt without re-reading, that is critical diagnostic information.
Return to the relevant reading before taking the Unit 2 quiz.

**Prompt 1 — Agent vs. Non-Agent Boundary**

In your own words, what is the difference between a chatbot and an AI agent? Write one precise
sentence that would allow a colleague who has not taken this course to correctly classify a new system
as one or the other.

**Prompt 2 — Agent Loop Diagram**

Close your notes. Sketch the agent loop from memory — label each stage and write one sentence
describing what happens at that stage. If you cannot reproduce the loop without looking, re-read the
LangChain Conceptual Guide section on the agent loop before proceeding.

**Prompt 3 — Paradigm Placement**

Place the following tools in order from least to most technical user requirement: n8n, LangGraph,
Claude Cowork, Claude Code, CrewAI. Write your ranking and a one-sentence rationale for why you
placed each tool in its position.

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Unit 2, verify that you can answer all three self-check prompts without re-reading. If Prompt 2 (agent loop from memory) reveals gaps, re-read the LangChain Conceptual Guide — the agent loop is the most heavily tested concept in the Unit 2 quiz (LO 1, 5 of 15 questions). If Prompt 3 (paradigm placement) reveals uncertainty, re-read the Automation Landscape Overview reading and your notes from Video 2. |


**Curated Resources**

- [LangChain: Introduction to Agents](http://python.langchain.com/docs/concepts/agents). Authorative reference for agent architecture; used in subsequent modules
- [Ollama](http://ollama.com/). Free local model experimentation; introduced in Unit 3 Lab B
- [n8n Official Documentation](http://docs.n8n.io). Free, self-hostable workflow automation platform introduced in Unit 3
- [freeCodeCamp YouTube Channel](http://youtube.com/c/freeCodeCamp). Accessible, rigorous introductions to AI concepts used throughout the course

</details>

***

## Unit 2:  Concept Quiz / Retrieval Check

**Duration:** 0.5 hours  |   **Learning Objectives:** LO 1.1, LO 1.2

**Unit 2: Illustrated Glossary and Concept Mastery Quiz**

Unit 2 has two sequential components: a glossary completion activity that encodes 25 technical terms at three depth
levels, followed by the Module 1 Concept Mastery Quiz. Complete them in order — the glossary activity is not
optional pre-work, it is the study mechanism that makes the quiz score meaningful. Both activities are open-book:
you may refer to your Unit 1 notes and readings. The quiz has two attempts with the best score retained and a 70%
passing threshold. Learners who score below 70% on attempt 1 receive targeted remediation links before attempt 2.

<details>
  <summary>Click to expand</summary>

### Step 2a Illustrated AI Glossary Completion [ ~15 minutes (required before quiz) ]

Download the 25-term Illustrated AI Glossary template from the LMS. Each term has three cells you
must complete: (1) the formal definition drawn directly from your Unit 1 readings or the LangChain
documentation; (2) the definition restated in your own words, as if explaining it to a colleague who has
not taken the course; and (3) one concrete example from your own work or studies. Submit the
completed glossary before beginning the quiz — you receive the instructor's model glossary after
submission.

**Glossary Terms (25 Terms Across the AI Automation Vocabulary)**

The 25 terms are organized by conceptual cluster. Completing them in cluster order rather than
alphabetical order helps build associative networks between related concepts — which is precisely
what the quiz's scenario-classification questions test.

| Core Architecture | Memory and Data | Platforms and Tools | Safety and Governance |
|---|---|---|---|
| agent | context window | n8n | sandbox |
| pipeline | vector database | LangChain | prompt injection |
| trigger | embedding | LangGraph | RHLF |
| tool call | memory | CrewAI | workflow |
| orchestration | RAG | Ollama | |
| multi-agent system | MCP | Claude Cowork | |
| LLM | artifact | Claude Code | |


| HINT |
| :-- |
| When writing the 'own words' column, imagine explaining the term to a senior manager who uses AI tools but has not studied their architecture. If your explanation requires another technical term from the list, your explanation is too technical — revise it until a non-specialist could understand it. This constraint is not a simplification exercise; it is the professional communication skill that distinguishes a practitioner from a specialist. The glossary entries you write here are the basis for your Unit 6 discussion post and your Module 5 responsible AI audit report. |

### Step 2b Module 1 Concept Mastery Quiz [ ~15 minutes ]

The Module 1 Concept Mastery Quiz is open-book — you may refer to your Unit 1 notes and completed
glossary — but operates under a 30-minute recommended window. Retrieval under mild time pressure
is the mechanism that builds durable conceptual encoding (Roediger & Karpicke, 2006). You have two
attempts; the best score is retained. The 70% passing threshold (11/15 correct) is the minimum
demonstrated competency for proceeding to Unit 3's implementation labs with a functional conceptual
foundation.

**Quiz Format**

- Format: 15 questions — 6 multiple-choice definition questions, 4 scenario-classification questions, 3 sequencing questions, 2 short-answer comparisons (20 words maximum)
- Topics: AI agent definition and boundaries (LO 1.1), agent loop sequencing (LO 1.1), automation paradigm tool-matching (LO 1.2), trade-off classification by paradigm (LO 1.2), agent-vs-non-agent scenario classification
- Passing threshold: 70%; two attempts permitted with best score recorded; learners who score below 70% on attempt 1 receive targeted remediation links (specific reading sections and glossary entries) before attempt 2
- Immediate feedback: detailed explanations provided after each attempt, citing specific readings

**Representative Sample Questions**

Practice answering each sample from memory before reading the explanatory note. This is the retrieval
practice mechanism; looking up the answer before attempting it defeats the purpose.

| Q1 [MC — Definition]: |
| :-- |
| Which of the following best describes an AI agent as opposed to a standard LLM chatbot? (A) It produces longer responses; (B) It can take actions, use tools, and complete multi-step tasks on behalf of the user; (C) It has a larger context window; (D) It is trained on more data. |
| *Answer: Correct: (B). An AI agent has autonomy, tool access, and the capacity to act — it affects the world beyond the conversation. Options A, C, and D describe LLM properties that are irrelevant to the agent/chatbot distinction. Key reading: LangChain Conceptual Guide; Wooldridge & Jennings (1995) property of autonomy.* |

| Q2 [Sequencing]: |
| :-- |
| Arrange the following automation paradigms from least to most technical user requirement: (A) LangGraph; (B) Claude Cowork; (C) n8n; (D) Claude Code. |
| *Answer: Correct order: B (least) → C → A → D (most). Claude Cowork is a no-code natural-language interface. n8n requires visual workflow construction. LangGraph requires Python and agent architecture knowledge. Claude Code requires direct API/CLI proficiency. Key reading: Syllabus v2.0 Automation Landscape Overview.*|

| Q3 [Scenario]: |
| :-- |
| A system monitors a shared inbox, classifies each incoming message as a support ticket or a sales inquiry, routes it to the correct team, and logs the outcome in a spreadsheet. Is this an AI agent? Classify and justify in 1–2 sentences.|
| *Answer: Most likely a pipeline or chain, not an agent. The system performs a deterministic sequence of steps (classify → route → log) without tool use, environmental feedback, or the capacity to deviate from the sequence based on external observations. It lacks autonomy and reactivity in Wooldridge & Jennings' (1995) sense. It would become an agent if it could, for example, query an external database to resolve ambiguous classifications and modify its routing logic based on outcomes.* |

| Q4 [Short Answer — 20 words max]: |
| :-- |
| In one sentence, explain why 'data governance' is a critical criterion when selecting between no-code and code-first automation paradigms.|
| *Answer: Model answer: No-code platforms route data through vendor servers, while code-first solutions can keep data local — critical when data is confidential or regulated. Key reading: Automation Landscape Overview; Syllabus v2.0.*|

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| If you score below 70% on your first attempt, do not immediately re-take the quiz. Read the explanatory feedback carefully for every question you missed. Each feedback entry cites the specific reading section that addresses the misconception. Return to that reading for 10 minutes, then retake. Random re-taking without targeted re-reading produces negligible score improvement. Students who enter Unit 3 with unresolved misconceptions about the agent loop or paradigm taxonomy produce lab logs with fundamental errors that are expensive to correct.|


</details>

***

## Unit 3: Guided Lab Exercise — Claude Desktop and Ollama Orientation

**Duration:** 2.0 hours | **Learning Objectives:** LO 1.3 (primary), LO 1.4 (primary)

Unit 3 provides the course’s first hands-on experience. The two labs are sequenced to build
intuition progressively: 
* [Lab A](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Unit-3-Lab-A) introduces a non-technical interface (Claude Desktop / n8n) and reinforces the concept of delegating a structured task to an AI system; 
* [Lab B](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Unit-3-Lab-B) introduces a local LLM (Ollama) and requires systematic observation of its behavior, developing
the critical “Know AI” literacy competency: understanding LLM capabilities and limitations before
working with agent frameworks in later modules. 

Instructor-recorded walkthrough videos are provided for each step before
learners attempt the steps independently.

<details>
  <summary>Click to expand</summary>

**[Lab A](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Unit-3-Lab-A) — Claude Desktop Orientation (~60 min | LO 1.3)**

Step-by-step guided lab with a provided checklist. An instructor-recorded walkthrough video is
available for each step. Watch each segment before completing the step independently.

- Step 1 (10 min): Download and install the Claude Desktop app. Sign in and locate the
Chat, Cowork, and Code tabs. Take a screenshot of the main interface with all three tabs visible.
- Step 2 (15 min): Navigate to the Cowork tab. Grant folder access to the provided sample
folder using the Connectors panel. Screenshot the folder access confirmation screen.
- Step 3 (20 min): Submit the pre-written test instruction: 'List all `.txt` files in this folder and create a summary document named `summary.md`.' Review the output. Note what the agent did correctly and any unexpected behavior. Screenshot the output.
- Step 4 (15 min): Submit one instruction of your own design to the Cowork tab — a simple file organization or document drafting task. Document the instruction you gave, what the agent produced, and one change you would make if you could revise the instruction.
- Free-Tier Path: Substitute n8n Community Edition (cloud trial) for all Claude Desktop steps; the instructor-recorded walkthrough provides equivalent steps for n8n.

Lab Log Deliverable (formative): Paste all four screenshots into the provided Lab Log template
and complete the 'What I observed' field for each step. Submit to the LMS to unlock Unit 4.


**[Lab B](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Unit-3-Lab-B) — Ollama Local Model Setup and Observation (~60 min | LO 1.4)**

Step-by-step guided lab building intuition for LLM capabilities and limitations before learners work
with agent frameworks in later modules.
- Step 1 (20 min): Install Ollama on your local machine (macOS or Windows) following the provided checklist; run 'ollama pull llama3.2' to download the 3B-parameter model (free, no API key required). Screenshot the successful model installation confirmation.
- Step 2 (10 min): Run Interaction 1 — a direct factual question about AI agents (e.g., 'What is the ReAct reasoning pattern?'). Complete the Model Behavior Observation form: What did you ask? What did the model return? Was the response accurate? What
would an agent with web search access do differently here?
- Step 3 (10 min): Run Interaction 2 — a multi-step reasoning prompt (e.g., 'Plan the steps needed to automate my weekly status report process'). Complete the Observation form.
- Step 4 (10 min): Run Interaction 3 — a question where the model should acknowledge uncertainty (e.g., 'What are the current prices of LangChain API tokens?'). Complete the Observation form, noting specifically whether and how the model signals uncertainty.
- Step 5 (10 min): Write a three-sentence synthesis: What is one thing a local LLM can do well without tool access? What is one critical thing it cannot do? How does this motivate the agent + tool architecture introduced in this course?

| DELIVERABLE: Guided Lab Submission |
| :-- |
| Submit the completed Lab Log (Lab A screenshots + observations) and the completed Model Behavior Observation form (Lab B, three interactions + synthesis paragraph). Submission is formative — ungraded but required to unlock Unit 4. Instructor feedback via automated rubric  within 24 hours. |

</details>

***

## Unit 4: Hands-On Project — Workflow Audit

**Duration:** 2.5 hours | **Learning Objectives:** LO 1.5 (primary), LO 1.6 (primary)

**Unit 4: Workflow Audit Project**

The Workflow Audit Project is the primary graded deliverable of Module 1 and the most consequential portfolio
artifact of the entire course. Every subsequent module's Hands-On Project asks you to return to one of the three
workflows you document here and attempt to automate it using that module's tools and frameworks. The quality,
specificity, and analytical rigor of what you produce in Unit 4 determines the quality of five successive modules of
applied work. This is not hyperbole: instructors consistently identify vague, generic workflow maps from Module 1
as the root cause of weak project submissions in Modules 3–5.

| INSTRUCTOR NOTE |
| :-- |
| The three workflows you document in Task 1 must come from your own professional or academic practice. 'I receive emails and respond to them' is not a workflow — it is a category. 'Every Monday morning, I check three supplier portals, extract last week's order status updates, copy them into a shared Google Sheet, and email the summary to the operations lead — a process that takes 35 minutes and has no judgment-dependent steps after I identify which orders are overdue' is a workflow. The level of specificity required for Task 1 is the level at which someone who has never done your job could reproduce the process without asking you a clarifying question. |

<details>
  <summary>Click to expand</summary>

### Step P0 Preliminary Activity — Guided Workflow Mapping Exercise [ ~30 minutes ]

Before beginning your own workflow maps, work through the provided sample workflow using the
Workflow Mapping Template. The sample scenario:

>  An administrative coordinator reviews incoming vendor invoices received by email, extracts key fields
> (vendor name, invoice amount, due date), cross-references a shared spreadsheet to check for duplicate
> payments, and forwards approved invoices to the accounting team with a summary note.

The instructor annotations walk you through the mapping step by step — the model completed map is
revealed section-by-section after you attempt each component. Then annotate your map with
preliminary automation potential scores using the two-dimensional framework from Task 2. This
preliminary activity has two purposes: (1) it provides a worked example of the mapping format so you
can apply it to your own workflows without structural uncertainty; and (2) it exposes the most common
mapping errors before they appear in your graded submission.

**Workflow Mapping Template — Required Fields (per workflow)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/WorkflowMapping-Template.png" width=700>

### Step 1 Task 1 — Three Workflow Maps [ ~60 minutes · LO 1.5 ]

Using the Workflow Mapping Template, document three repetitive, multi-step processes from your own
professional or academic practice. Apply all five required fields to each workflow. Guidance on
choosing workflows:

* Choose workflows you currently do at least once per week — the higher the frequency, the higher the
automation ROI potential, and the more data you will have for the time estimate.
* Choose workflows that cross at least two tools or systems — a process that stays entirely within one
application is unlikely to benefit from agent automation.
* Choose at least one workflow from each of two different domains: one professional workflow (work or
research) and one administrative or coordination workflow.

The minimum level of specificity is: another person who has never done your job could follow your
workflow map as a procedure and produce the same output without asking you a single clarifying
question. If a step says 'check the spreadsheet,' it is underspecified. 'Open the shared Google Sheet
at [URL], filter column C for entries where Status = Pending, and copy the matching rows to a new tab
labeled [current date]' is correctly specified.

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The most common Task 1 failure is confusing a category of activity with a workflow. 'I respond to customer emails' is a category. 'Every morning at 9 AM, I open the shared support inbox, read each unread message, classify it as billing, technical, or general, and forward it to the appropriate team alias — a process taking approximately 20 minutes with no ambiguous cases more than once per week' is a workflow. If your workflow map would require fewer than four steps to complete, you have described a task, not a workflow. Choose a larger process. |

### Step 2 Task 2 — Two-Dimensional Automation Assessment Matrix [ ~60 minutes · LO 1.6 ]

For each of your three mapped workflows, complete the two-dimensional automation potential
assessment using the scoring framework below. This framework operationalizes the 'blast radius'
analysis introduced in the Automation Landscape Overview reading.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/2D-Automation-AssessmentMatrix.png" width=700>

For each workflow, write a minimum 100-word justification explaining your rule-based and
consequence severity scores. The justification must use at minimum four of the following course-
specific terms: rule-based, high-stakes, reversibility, trigger, blast radius, automation potential,
conditional branch, orchestration. Vague justifications — 'This workflow has medium automation
potential because some steps require judgment' — do not meet the standard. Specific justifications —
'Step 3 (cross-referencing the duplicate payment spreadsheet) is fully rule-based because the duplicate
detection criterion is binary: invoice number appears more than once in column A, yes or no. The
consequence severity is 4 because an undetected duplicate payment is a financial error with external
vendor impact that requires manual reversal and notification — reversibility exists but is costly.' — meet
the standard.

After completing scores for all three workflows: (1) rank them by automation potential score from
highest to lowest; and (2) identify your lowest-ranked workflow by name and write one sentence
explaining why it is a poor automation candidate — what specific property of the workflow produces
the low score?

### Step 3 Task 3 — Paradigm Selection Reflection [ ~30 minutes ]

Write a 200-word reflection on your top-ranked workflow from Task 2 — the workflow with the highest
automation potential score. Address the following question:

> For this workflow, which automation paradigm — no-code, low-code, or code-first — is most
> likely appropriate, and why? Reference at least two specific trade-off criteria from the
> Automation Paradigms Comparison Diagram (Unit 5) and name one specific tool as your
> recommended implementation platform.

The two trade-off criteria you reference must be drawn from the six dimensions in the Unit 5 Paradigm
Comparison Diagram (primary tools, target user profile, setup effort, flexibility, cost, data governance).
You may complete Unit 5 before finalizing this reflection if you choose — the Unit 5 diagram is the
evidence base for this task. If you complete Task 3 before Unit 5, leave a placeholder and return to it
after Unit 5 Part A.

| HINT |
| :-- |
| The most common Task 3 error is selecting a paradigm based on general preference rather than the specific properties of the workflow. 'I would choose no-code because it is easier' is not a justified paradigm selection. 'I would choose no-code (specifically n8n Community Edition) because: (1) the workflow requires no custom logic beyond conditional routing, which n8n's visual node editor handles without Python; and (2) the data involved is internal-only with no third-party API authentication requirements, so data governance risk is low — the primary data governance concern for no-code (routing data through vendor servers) does not apply to a self-hosted n8n deployment' is a justified selection. |

**Workflow Audit Project — Grading Rubric**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/WorkflowAuditProject-Rubric.png" width=700>

| GRADED DELIVERABLE — SUBMISSION CHECKLIST |
| :-- |
| * Workflow Mapping Template — Three completed workflow maps with all required fields. Each workflow from genuine professional or academic practice. |
| * Two-Dimensional Assessment Matrix — Three workflows scored on both dimensions; formula applied; 100-word minimum justification per workflow using ≥4 course terms; lowest-candidate identification. |
| * Paradigm Selection Reflection — 200-word minimum; ≥2 diagram criteria cited; one specific tool named and justified. |
| * Submit as a single document. Filename: Module1_Unit4_WorkflowAudit_[YourName].pdf. Graded using the rubric above. Returned in every subsequent module for extension. |



</details>

***

## Unit 5: Case Study / Comparative Analysis — Automation Paradigms

**Duration:** 1.0 hour | **Learning Objectives:** LO 1.7 (primary)


**Unit 5: Automation Paradigms Comparison and Failure Case Analysis**

Unit 5 develops analytical capacity through two structured activities. Part A constructs the Automation Paradigms
Comparison Diagram — a 3×6 evidence matrix that serves as the formal basis for the paradigm selection argument
in Task 3 of Unit 4. Part B applies the two-dimensional automation assessment framework from Unit 4 retroactively
to a real automation failure, developing the evaluative judgment needed for Module 5's responsible AI audit
capstone. Both activities are formative — not graded for numerical score — but the comparison diagram is directly
referenced in your Unit 4 Task 3 reflection and your Unit 6 discussion post.


<details>
  <summary>Click to expand</summary>


### Part A — Automation Paradigms Comparison Diagram [30 min | LO 1.7]

#### Step A1 Complete the Provided Partially-Filled Comparison Diagram [ ~20 minutes ]

Download the Automation Paradigms Comparison Diagram template from the LMS. The diagram has
three columns (No-Code, Low-Code, Code-First) and six rows (primary tools, target user profile, setup
effort, flexibility, cost, and data governance). Eight of the 36 cells are pre-filled as anchor examples.
Complete the remaining 28 cells using your Unit 1 readings, Video 2 notes, and the Automation
Landscape Overview.

**Diagram Structure — Anchor Examples and Completion Guidance**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/DiagramStructure-Guidance.png" width=700>

After submitting your completed diagram, the LMS releases the instructor-prepared model diagram.
Review it and annotate any cells where your analysis differs from the model. Annotation format: 'My
answer: [your answer]. Model answer: [model answer]. Difference: [explanation of why the answers
differ — what source material supports each interpretation?]'

| HINT |
| :-- |
| The data governance row is the most frequently incomplete row in student submissions. The key insight is not about security features of each platform — it is about data routing architecture. In a no-code platform (e.g., Zapier), your data passes through Zapier's servers on its way from source to destination. In a code-first self-hosted agent (e.g., LangGraph on your own server), data stays on your infrastructure. This distinction matters enormously for HIPAA-covered health data, FERPA-covered student records, and proprietary business information. Frame your data governance answer around the question: 'Where does data physically travel in this paradigm?' |

### Step A2 150-Word Trade-Off Analysis [ ~10 minutes ]

Using the completed comparison diagram as evidence, write a 150-word trade-off analysis justifying
the most appropriate paradigm for the top-ranked workflow from your Unit 4 Workflow Audit. If you
have not yet completed Unit 4 Task 3, complete this step first — the diagram you build here is the
evidentiary basis for that task.

Cite at minimum two specific cells from the diagram as evidence. The citation format is: '[Row] —
[Paradigm]: [your cell content].' For example: 'Data Governance — Code-First: data never leaves your
environment if self-hosted' is a cell citation. A trade-off analysis must acknowledge what you give up:
if you choose no-code, you must explain what flexibility or data governance constraint you accept in
exchange for lower setup effort and cost.

### PART B — Automation Failure Case Analysis [ ~30 minutes · LO 1.7 ]

Download the provided 1-page automation failure case summary from the LMS ('Module1_Unit5_FailureCase.pdf').
The case describes a documented organizational automation failure in which an automated workflow produced
unexpected outputs with real organizational consequences. The source is either a published incident report or a
composite case drawn from publicly available sources.

#### Step B1 Paradigm Identification and Retrospective Assessment [ ~20 minutes ]

Read the case summary once without annotating. Then complete the following analysis:
1. Paradigm identification: Based on the evidence in the case, identify whether the failed automation
was no-code, low-code, or code-first. Quote at least one specific detail from the case that supports
your classification.
2. Retrospective two-dimensional assessment: Apply the assessment framework from Unit 4. What
would the rule-based specification score (1–5) have been for this workflow, given what the case
reveals about its decision structure? What would the consequence severity score have been?
Calculate the automation potential score using the formula. Were the original automation decisions
appropriate given those scores — and if not, what does this suggest about the decision-making
process that produced them?
3. Safeguard identification: Name at minimum one safeguard that would have prevented or mitigated the
failure. The safeguard must be specific — not 'better testing' — and must reference at least one
course concept. Examples of specific safeguards: a human approval checkpoint at the step where the
automation exceeded its decision authority; a consequence severity re-assessment that would have
reclassified the workflow as high-stakes and triggered additional review; a blast radius analysis that
identified the external stakeholder impact before deployment.

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The most common error in Part B is applying the two-dimensional framework to the failure event rather than to the workflow as designed before deployment. The question is not 'what were the scores after we know it failed?' — it is 'what would a careful analyst have scored this workflow before it was deployed, if they had used this framework?' The case contains enough information to make this pre-deployment assessment. Apply the framework prospectively, as if you are the analyst reviewing the automation proposal before it goes live. |

#### Step B2 Written Analysis — Deliverable [ ~10 minutes ]

Write your Part B analysis as a structured response with three clearly labeled sections corresponding
to the three prompts in Step B1. Total length: 200–300 words. Submit together with your completed
comparison diagram as the Unit 5 formative submission.


| DELIVERABLE — SUBMISSION CHECKLIST |
| :-- |
| * Automation Paradigms Comparison Diagram: completed template with all 36 cells filled; annotated cells where your analysis differs from the instructor model diagram. Filename: Module1_Unit5_ParadigmDiagram_[YourName].pdf.|
| * Part A Trade-Off Analysis: 150-word minimum; ≥2 diagram cell citations; explicit acknowledgment of the trade-off accepted in choosing the recommended paradigm. |
| * Part B Failure Case Analysis: three labeled sections addressing paradigm identification, retrospective assessment (scores + formula), and safeguard identification with course concept reference. |




</details>

***

## Unit 6: Peer Discussion and Metacognitive Reflection

**Duration:** 0.5 hours | **Learning Objectives:** LO 1.8 (primary)


**Unit 6: Peer Discussion and Learning Journal — Module 1 Close**

Unit 6 closes the Module 1 experiential learning cycle by providing structured space for reflective observation and
abstract conceptualization after the concrete experiences of Units 3–5 (Kolb, 1984). The peer discussion
instantiates Social Presence in the self-paced format (Garrison, Anderson & Archer, 2000): you are not an isolated
individual completing tasks but a member of a professional learning community whose distributed observations
about real workflow automation candidates constitute genuine collective intelligence. The Learning Journal and
Self-Assessment Checklist activate Zimmerman's (2002) self-reflection phase — and the checklist returns to you in
Module 5 to enable observation of your own growth arc across the course.

<details>
  <summary>Click to expand</summary>

### Step 1 Discussion Forum — Workflow Automation Insight [ ~20 minutes ]

Submit your initial discussion post to the Module 1 Forum in the LMS. Your post becomes visible to all
learners only after you submit — this prevents anchoring bias from early posts shaping all subsequent
contributions.

**Discussion Prompt**

Describe one workflow from your Workflow Audit that surprised you — either because it turned out to
be a better automation candidate than you expected, or a worse one. What specifically made the
difference? **Reference at least one course concept from Module 1** in your post (e.g., rule-based
specification, consequence severity, automation paradigm, agent loop, blast radius).

Reply to at least one classmate's post by asking a clarifying question or offering an alternative
assessment of their workflow's automation potential.

**Post Requirements**

* Initial post: 100–150 words. Name the workflow. State whether it was a better or worse candidate than
expected. Identify the specific property (rule-based score, consequence severity, or a particular step's
judgment requirement) that drove the surprise.
* Peer reply: 50–80 words. Either ask one specific clarifying question about your classmate's
assessment ('You scored the consequence severity at 3 — what specific reversal mechanism did you
assume that brought the score down from 5?') or offer an alternative assessment citing the course
framework.

| INSTRUCTOR NOTE |
| :-- |
| The discussion post is graded for completion, not content quality. However, posts that only offer generic affirmation ('Great analysis! I agree that automation is interesting') do not meet the substantive engagement standard for peer reply. An engaged peer reply demonstrates that you read and analyzed the classmate's specific workflow — name their workflow and their scores in your reply. |

### Step 2 Learning Journal — Three Reflective Prompts [ ~10 minutes ]

Complete the two-part Learning Journal in the LMS. This submission is private — visible only to you
and the instructor — and is graded for completion only, not content quality. Answer each prompt with
genuine reflection: the instructor reads these to calibrate Module 2 instruction to the cohort's actual
conceptual state.

**Part 1 — Three Journal Prompts**

a) Which of the five module-specific skills do you feel most confident about after completing Module
1? Identify one specific artifact from this module (a workflow map, a lab log entry, a quiz answer, a
glossary entry) that constitutes evidence for that confidence assessment.

b) Which module-specific skill do you feel confident about? What specific concept or technique 
would you need to understand more deeply or practice more deliberately to develop that skill? Be
as concrete as possible: not 'I need to understand agents better' but 'I need to understand how the
tool registry in LangChain's AgentExecutor determines which tool to call when two tools have
overlapping descriptions.'

c) Name one concept from Module 1 that connects directly to a specific challenge in your current
professional or academic role. Describe the connection in two sentences: what is the challenge,
and how does the Module 1 concept reframe or illuminate it?

### Step 3 Self-Assessment Checklist — Five Module 1 Skills [ ~5 minutes ]

Rate each of the five Module 1-specific skills below as 'Achieved,' 'Partially Achieved,' or 'Not Yet
Achieved.' For each rating, write one sentence of evidence — a specific activity outcome that supports
your rating. Generic evidence ('I completed all activities') does not meet the standard. Specific evidence
('I correctly identified all four properties of weak agency in the Unit 2 quiz scenario-classification
questions without re-reading the paper' or 'My Task 2 justifications for Workflow 2 used only three
course terms rather than the required four — I noticed this during submission') meets the standard.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Module1-SpecificCompetencies.png" width=700>

| INSTRUCTOR NOTE |
| :-- |
| This Self-Assessment Checklist will be returned to you in Module 5. At that point, you will be asked to re-rate the same five skills based on your Module 5 experience, and write a 200-word reflection comparing your Module 1 self-assessment to your Module 5 self-assessment. The most valuable outcome of this exercise is noticing the difference between what you thought you understood in Module 1 and what you actually understood — which only becomes visible in retrospect after applying the skills in more complex contexts. |

| DELIVERABLE — SUBMISSION CHECKLIST |
| :-- |
| * Discussion Forum: initial post (100–150 words; names workflow; cites ≥1 course concept; states the specific property that drove the surprise) + peer reply (50–80 words; substantively addresses classmate's specific workflow and scores).|
| * Learning Journal: three prompts answered with specific evidence. Private submission visible only to you and instructor. |
| * Self-Assessment Checklist: five skills rated with one-sentence specific evidence per rating. Retained for Module 5 comparative reflection.|




| FORWARD LINK: Module 2 Preparation |
| :-- |
| Module 2 begins with your top-ranked workflow from the Workflow Audit. You will build your first no-code automation pipeline using Claude Cowork or n8n applied to that workflow. Before beginning Module 2, read the Module 2 Instructor Introduction and ensure your Workflow Audit document is complete and legible — it becomes the anchor artifact for all subsequent module projects. |

</details>

***

Created: 04/22/2026 (C. Lizarraga) <br>
Updated: 05/18/2026 (M. Cosi)

<!-- 
HOLD
**Activity 1 — Diagnostic Knowledge Survey** <br> *Category: Pre-Module | Estimated time: 20 minutes*

Students complete a 12-question online survey covering prior experience with automation tools, comfort level with Python, and self-rated familiarity with AI concepts. It includes one open-ended prompt: "Name one repetitive task at work or school that you wish you could hand off." Results are visible to the instructor before the module begins and are used to calibrate facilitation. Students receive immediate, aggregated feedback comparing their responses with the cohort.

[**1.1 Survey source document**](https://docs.google.com/document/d/1EJIL9yWOBTyb6-UJCagREHNiGzyKNd98odQ_AagPsVI/edit?usp=sharing)

---

**Activity 2 — Module Welcome and Learning Objectives Video** <br>*Category: Content | Estimated time: 15 minutes*

A 12–15 minute instructor-recorded video structured around the first four of Gagné’s instructional events: an attention-gaining hook tied to the student’s repetitive work, an explicit statement of the five module-specific learning objectives, a preview of all activities and deliverables, and a connection to the diagnostic survey results. Closed-captioned; full transcript provided. Before pressing play, students write one sentence describing what they think an "AI agent" is.

---

**Activity 3 — Foundational Reading: What Is an AI Agent?** <br>*Category: Content | Estimated time: 45 minutes*

A curated reading package of approximately 20 pages with three sections: the LangChain Conceptual Guide on agents, an annotated excerpt from Wooldridge & Jennings (1995) on agent rationality and autonomy, and a 12-term pre-fill glossary sheet students complete while reading. Three embedded comprehension prompts, one per section, require brief written responses before advancing. The prompts ask students to state a surprising finding, draw the agent loop from memory, and list two things an agent cannot do.

[**1.3 Reading material: What is an agent?**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-3:-What-is-an-agent%3F)

**References**

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent Agents: Theory and Practice](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95.pdf). The knowledge engineering review, 10(2), 115-152.
* [Agents](https://docs.langchain.com/oss/python/langchain/agents). LangChain Docs.


---

**Activity 4 — Video: AI Agents Explained (freeCodeCamp)** <br>*Category: Content | Estimated time: 30 minutes*

A curated 25–30 minute video from freeCodeCamp (9M+ subscribers). Students watch actively using a structured three-column note-taking template: key term or concept, definition in their own words, and one example from their own work or studies. The completed template is submitted to the LMS as an ungraded but required completion checkpoint. This activity provides a dual-channel (audio and visual) complement to the text-heavy foundational reading in Activity 3.

**Suggested videos:**

[**1.4 Video: You’re Not Behind (Yet): How to Build AI Agents in 2026 (no coding)**](https://youtu.be/ibFJ--CH3cQ?si=8ZcCWNVqRrykA7Or). Futurepedia. 

**Optional videos:**

* [n8n vs Zapier | We Compared Everything](https://youtu.be/ZqoXUJPFmBA?si=OQPlbJyAmuQA8eQ7). Futurepedia. 
* [Master 80% of n8n in 36 Minutes](https://youtu.be/e3OV3LnrS7o?si=48diQMqpkYteAqzu). Futurepedia.
* [Guide to Agentic AI – Build a Python Coding Agent with Gemini](https://youtu.be/YtHdaXuOAks?si=vkf1ZZwpI8jrIDpq). FreeCodeCamp.org. 


---

**Activity 5 — Video: Automation Landscape Overview** <br>*Category: Content | Estimated time: 20 minutes*

A curated 15–20 minute video (Fireship or equivalent) that maps the automation ecosystem from no-code tools to custom Python agent frameworks. Students add five entries to their note-taking template from Activity 4. Immediately after the video, a single LMS-embedded question asks students to place five named tools on the no-code to code-first spectrum, a 3–5 minute micro-assessment with instant, automated feedback.

[**1.5 Reading material: AI Automation and Multi-Agent Frameworks: A Strategic Comparison**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-5:-AI-Automation-and-Multi%E2%80%90Agent-Frameworks)

---

**Activity 6 — Illustrated AI Glossary Completion** <br>*Category: Formative | Estimated time: 30 minutes*

Students complete a 25-term glossary template. Each entry requires three cells: a formal definition drawn from the readings, a restatement in the student’s own words, and one concrete example. Terms include: agent, pipeline, trigger, tool call, MCP, RAG, sandbox, orchestration, multi-agent system, LLM, context window, vector database, embedding, memory, RLHF, prompt injection, n8n, LangChain, LangGraph, CrewAI, Ollama, Cowork, Claude Code, workflow, and artifact. A model glossary is released immediately after submission for self-comparison. Implements spaced retrieval and elaborative interrogation strategies.

[**1.6 AI Glossary of Terms**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-6:-AI-Agents-Glossary)

---

**Activity 7 — Automation Paradigms Comparison Diagram** <br>*Category: Formative | Estimated time: 30 minutes*

Students complete a partially filled comparison diagram structured as a three-column table (No-Code, Low-Code, Code-First), with rows covering primary tools, target user profile, setup effort, flexibility, cost, data governance, and best-fit use case. Eight of 36 cells are pre-filled as anchors; students complete the remaining 28 using course readings and videos. After submission, the instructor-prepared model diagram with brief annotations on each trade-off is released. This activity is a direct prerequisite for the Module 4 Framework Selection Analysis.

[**1.7 Automation Paradigms Comparison Diagram**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-7:-Automation-Paradigms-Comparison-Diagram)

---

**Activity 8 — Module 1 Concept Quiz** <br>*Category: Formative | Estimated time: 30 minutes*

A 15-question auto-graded quiz with two attempts permitted, with the best score recorded. Question types include: six multiple-choice definitions, four sequencing questions requiring correct ordering of the agent loop stages and the automation paradigm spectrum, three scenario-classification questions, and two 20-word short-answer comparisons. Students who score below 70% on the first attempt receive targeted remediation links to specific reading sections and glossary entries before the second attempt.

[**1.8 Module 1 Concept Quiz**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-8:-Module-1-Concept-Quiz) -- Questions TBA

---

**Activity 9 — Guided Lab A: Claude Desktop Orientation** <br>*Category: Lab | Estimated time: 45 minutes*

A step-by-step guided lab with a provided checklist. Students download and install the Claude Desktop app, locate the Chat, Cowork, and Code tabs, submit a test task via the Chat tab, grant folder access to a provided sample folder in the Cowork tab, and submit a pre-written test instruction to Cowork. A screenshot of each completed step is pasted into a Lab Log document, which is the graded deliverable. Students on the free track follow an annotated equivalent using the n8n cloud trial interface. An instructor-recorded walkthrough video accompanies each step.

[**1.9 Guided Lab A: Claude Desktop Orientation**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-9:-Guided-Lab-A:-Claude-Desktop-Orientation)

**Optional videos:**

- [https://www.youtube.com/watch?v=P7-0grEB7nk](https://www.youtube.com/watch?v=P7-0grEB7nk). Teacher's Tech.
- [Full Claude Tutorial: Beginner to Advanced in 19 Minutes](https://www.youtube.com/watch?v=WSPChlfxJyA). Futurepedia.

---

**Activity 10 — Guided Lab B: Ollama Local Model Setup** <br>*Category: Lab | Estimated time: 45 minutes*

Students install Ollama on their local machine and pull the llama3.2 model (3B parameters, free, no API key required). They then run three interactions from the command line, a direct factual question, a multi-step reasoning question, and a question where the model should acknowledge uncertainty, and complete a Model Behavior Observation form for each: what was submitted, what was returned, whether the response was accurate, and what an agent with tool access would do differently. Builds baseline intuition for LLM capabilities before learners encounter agent frameworks in Modules 3 and 4.

[**1.10 Guided Lab B: Ollama Local Model Setup**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-10:-Guided-Lab-B:-Ollama-Local-Model-Setup)

**Optional Videos:**
- [What is Ollama? Running Local LLMs Made Simple](https://www.youtube.com/watch?v=5RIOQuHOihY). IBM Technology.
- [Running LLMs Locally Just Got Way Better - Ollama + MCP](https://www.youtube.com/watch?v=GAyNvq6Ayps). Tech With Tim.

---

**Activity 11 — Guided Workflow Mapping Exercise (Sample Workflow)** <br>*Category: Lab | Estimated time: 60 minutes*

Students receive a pre-written scenario describing an administrative invoice-review process and map it using the Workflow Mapping Template: trigger, steps with input/output formats, tools, conditional branches, and output. The instructor model map is revealed section by section after each step, allowing immediate self-correction. Students then annotate their completed map with automation potential scores for each step. This activity is a fully scaffolded rehearsal for the Workflow Audit Project in Activity 12 and is deliberately positioned immediately before it.

[**1.11 Guided Workflow Mapping Exercise**](https://github.com/UA-AI2S/AI-Automation-and-Agents/wiki/Module-1-Act-11:-Guided-Workflow-Mapping-Exercise)

---

**Activity 12 — Workflow Audit Project** <br>*Category: Project | Estimated time: 180 minutes (3 hours)*

The primary graded deliverable of Module 1. Students apply the workflow mapping and automation assessment framework to three real processes from their own professional or academic practice. Required outputs: three completed Workflow Mapping Templates, a two-dimensional automation assessment matrix with a calculated automation potential score for each workflow, a 100-word written justification per workflow, and a 200-word comparative reflection selecting an automation paradigm for the top-ranked workflow. Graded on a four-criterion rubric: completeness (25%), accuracy (25%), specificity (30%), and reflection quality (20%). The audit is revisited and extended in every subsequent module.

---

**Activity 13 — Discussion Forum: Surfacing Automation Candidates** <br>*Category: Collaborative | Estimated time: 30 minutes*

An asynchronous discussion forum requiring a minimum of one substantive original post and one substantive reply. The prompt asks students to describe one workflow from their audit that surprised them, either as a better or worse automation candidate than expected, and to reference at least one course concept in their analysis. Posts are withheld from other students until the original post is submitted, preventing anchoring bias. The instructor posts a model synthesis response at the close of the discussion window, integrating recurring themes from the cohort.

---

**Activity 14 — Learning Journal and Module Self-Assessment** <br>*Category: Reflective | Estimated time: 30 minutes*

A two-part closing activity. Part 1 is a private, ungraded Learning Journal with three structured prompts: which of the five module-specific skills the student feels most and least confident about and why; what changed in how they think about their own work; and what question remains unresolved after completing Module 1. Journal entries are visible only to the student and the instructor and seed personalized feedback before Module 2. Part 2 is a graded (completion) Self-Assessment Checklist where students rate each of the five module skills as achieved, partially achieved, or not yet achieved, with a brief evidence note. This checklist is returned in Module 5 so students can observe growth across the course.

---

**Total estimated student engagement time: approximately 10 hours**
-->



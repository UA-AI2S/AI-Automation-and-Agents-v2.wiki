## From Prompts to Pipelines: Thinking Like an Automation Designer.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Automation-Designers-LP.png" width=900>

****

This Activity Guide is your primary navigational document for Module 1. It describes - in step-by-step terms -
everything you are expected to read, build, analyze, and submit across the module's six units. Module 1 is the
foundational gateway of the course: every subsequent module presupposes the mental models, vocabulary, and
real-world workflow documentation you produce here. Follow the units in sequence. Do not skip ahead to Unit 4's
Workflow Audit before completing the Unit 3 labs - the labs build the tool intuition that makes the audit analytically
meaningful.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module1_Units_Plan.png" width=700>

(*) Unit 3 is formative (ungraded for points) but required to unlock Unit 4. Unit 5 is formative but peer-reviewed in Unit 6.

| Grade Weight Summary |
| :-- |
| Workflow Audit Project (Unit 4). Primary module grade - see Unit 4 rubric |
| Discussion Forum Post + Peer Reply (Unit 6). Completion grade (graded for participation, not content quality) |
| Lab Submissions (Units 3, 5, 6).  Formative only - required for portfolio, not graded numerically  |
| Concept Quiz (Unit 2). Formative only - two attempts; best score retained |

| INSTRUCTOR NOTE |
| :-- |
| Module 1 is the only module where the primary graded deliverable - the Workflow Audit Project - is returned to you in every subsequent module for extension and refinement. The quality and specificity of the three workflow maps you produce in Unit 4 directly determines the quality of your applied work in Modules 2 through 5. Treat the Workflow Audit as a long-term professional asset, not a single-module assignment.|

***

## Unit 1: Reading + Video Content

**Duration:** 1.5 hours  |   **Learning Objectives:** LO 1.1, LO 1.2

**Unit 1: Conceptual Foundations - Agents, Automation, and the Tool Stack**

Unit 1 provides the conceptual foundation for the entire course. Before you write a single prompt, run a single tool,
or map a single workflow, you need accurate mental representations of three constructs that every subsequent
module takes for granted: the agent loop, the automation paradigm taxonomy, and the difference between an AI
agent and a chatbot, script, or pipeline. The readings and videos in this unit were selected because they are the
closest available primary and secondary sources for these concepts - not summaries, not blog posts. Work with
the actual papers and documentation. Graduate-level literacy means engaging with the source.

<details>
  <summary>Click to expand</summary>

### Step 1 Diagnostic Self-Survey [~10 minutes (before readings)]

Complete the 12-question [**Diagnostic Knowledge Survey**](https://ua-ai2s.github.io/website-home/aiautomation/html/diagnostic_survey.html) in the LMS before opening any readings.
This is ungraded and takes approximately 10 minutes. The survey covers: prior experience with
automation tools, your current working definition of 'AI agent,' comfort level with Python, and one open-
ended prompt - 'Name one repetitive task at work or school that you wish you could hand off.' Do not
look up answers before completing it. The survey's purpose is to capture your current mental models
before instruction begins, which is the baseline the course uses to measure growth.

Your responses are visible to the instructor before Module 2 begins. Immediately after submission, you
receive anonymized cohort summary feedback comparing your prior experience profile to the rest of
the class. This comparison is genuinely informative: learners consistently misjudge their relative
experience level before seeing peer data. Read the feedback carefully - it calibrates your
expectations for how much technical detail will be assumed versus explicitly taught.

The open-ended prompt ('Name one repetitive task you wish you could hand off') seeds the most
important deliverable in the course: the Workflow Audit Project in Unit 4. Write something real. The
quality of your Unit 4 submission depends entirely on choosing genuine workflows from your practice,
not generic examples. The survey is your first opportunity to start identifying those workflows.

:bookmark: [**Diagnostic Knowledge Survey**](https://ua-ai2s.github.io/website-home/aiautomation/html/diagnostic_survey.html)

### Step 2 Assigned Readings - Focused Scope [~35 minutes]

Read the designated sections only. For each reading, use the targeted extraction strategy: before
opening the document, write down the three questions you need it to answer. Read to answer those
questions, not to cover every paragraph. Graduate-level reading is selective, not comprehensive.

**Reading 1 - LangChain Conceptual Guide: What Are Agents? [~20 min]**
- LangChain Conceptual Guide - ["What Are Agents?"](http://python.langchain.com/docs/concepts/agents). Covers the agent loop, tool use, and the difference between chains and agents. 
   * Read the full Conceptual Guide section. This is not an academic paper - it is the authoritative
implementation reference for the agent framework used throughout the course.
   * Extract: (1) The precise definition of the agent loop - perceive, plan, act, observe - as
LangChain operationalizes it. (2) What distinguishes a 'chain' from an 'agent' in LangChain's
architecture. (3) The role of tool calling: how an agent selects, invokes, and receives output from
a tool.

**Reading 2 - Wooldridge & Jennings (1995): Intelligent Agents [~8 min]**
- Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The Knowledge Engineering Review, 10(2), 115–152. 
   * Read: Section 2 only - agent properties: autonomy, social ability, reactivity, pro-activeness.
Approximately 8 pages.
   * Extract: The four properties of 'weak agency' and how each maps to an observable behavior in an
LLM-based agent. Note: Wooldridge & Jennings (1995) pre-dates LLMs. The point is not to
memorize their taxonomy but to use it as analytical vocabulary for distinguishing agents from non-
agent systems.

**Reading 3 - Ng et al. (2021): AI Literacy Framework [~6 min]**
- Ng, D. T. K., et al. (2021). [Conceptualizing AI literacy: An exploratory review](https://www.sciencedirect.com/science/article/pii/S2666920X21000357). Computers and Education: Artificial Intelligence, 2, 100041. 
   * Read: Abstract + Section 3 - the four-pillar AI literacy model (Know, Use, Evaluate, Create).
Approximately 6 pages.
   * Extract: What does each pillar mean as a measurable behavioral competency? How does this
course's six-unit structure map to the four pillars? (Unit 1 → Know; Units 3–4 → Use; Unit 5 →
Evaluate; Module 5 capstone → Create.)

**Reading 4 - Automation Landscape Overview [~5 min]**

- [Syllabus v2.0 Automation Landscape Overview](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/docs/AI_Automation_Agents_Syllabus_v2.pdf). Covers the no-code,
low-code, and code-first automation paradigms with tool examples and the six comparison criteria
used in Unit 5's Paradigm Comparison Diagram.
   * Extract: The name, primary target user, setup requirement, and one representative tool for each
of the three paradigms. These four data points per paradigm are the minimum vocabulary for the
Unit 2 quiz.

| HINT |
| :-- |
| The most common Unit 1 error is reading for coverage rather than extraction. You do not need to understand every sentence of Wooldridge & Jennings (1995) - it is a 1995 multi-agent systems survey paper, and much of it predates modern LLMs entirely. Your task is to extract the four properties of weak agency (autonomy, social ability, reactivity, pro-activeness) and verify that you can apply each property to a concrete LLM-agent behavior. If you can do that after reading Section 2, you are done with Reading 2. Close the paper and move on. |

### Step 3 Curated Video Content [~35 minutes]

Watch both videos in sequence. Download the structured note-taking template from the LMS before
pressing play on Video 1. The template has designated fields for each concept - fill it in while
watching, not from memory afterward. Pause when the presenter introduces a new tool or framework
and write its name, its paradigm category (no-code, low-code, or code-first), and one distinguishing
feature before resuming.

- **Video 1: "[What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI)"** - IBM Technology (~12 min). 
   * Watch focus: Covers agentic architecture concepts, components, logic and abilities that agentic systems have.
   * Note-taking target: Add at least five entries to your note-taking template from this video. Each
entry must include the concept name, a brief definition in your own words, and one example.

- **Video 2: "[AI Agent Fundamentals](https://www.youtube.com/watch?v=GScUjc-A4yE)"** - codebasics  (~20 min). 
   * Watch focus: Provides examples from which the video explains the framework of Agentic AI. Covers key concepts such as ReAct, multi-agent and multi-modal systems, introduces framework building systems such as Zapier, n8n and LangChain giving examples throughout the video.
   * Note-taking target: Add five more entries from this video. After watching, verify that your note-
taking template includes at least one tool name in each of the three paradigm categories.

### Step 4 Metacognitive Self-Check Prompts [~10 minutes (ungraded)]

Before moving to Unit 2, write brief answers to the three prompts below in a personal notes document
or on paper. These are not submitted and will not be graded. Their purpose is to force active retrieval
from memory - if you cannot answer a prompt without re-reading, that is critical diagnostic information.
Return to the relevant reading before taking the Unit 2 quiz.

**Prompt 1 - Agent vs. Non-Agent Boundary**

In your own words, what is the difference between a chatbot and an AI agent? Write one precise
sentence that would allow a colleague who has not taken this course to correctly classify a new system
as one or the other.

**Prompt 2 - Agent Loop Diagram**

Close your notes. Sketch the agent loop from memory - label each stage and write one sentence
describing what happens at that stage. If you cannot reproduce the loop without looking, re-read the
LangChain Conceptual Guide section on the agent loop before proceeding.

**Prompt 3 - Paradigm Placement**

Place the following tools in order from least to most technical user requirement: n8n, LangGraph,
Claude Cowork, Claude Code, CrewAI. Write your ranking and a one-sentence rationale for why you
placed each tool in its position.

| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Unit 2, verify that you can answer all three self-check prompts without re-reading. If Prompt 2 (agent loop from memory) reveals gaps, re-read the LangChain Conceptual Guide - the agent loop is the most heavily tested concept in the Unit 2 quiz (LO 1, 5 of 15 questions). If Prompt 3 (paradigm placement) reveals uncertainty, re-read the Automation Landscape Overview reading and your notes from Video 2. |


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
levels, followed by the Module 1 Concept Mastery Quiz. Complete them in order - the glossary activity is not
optional pre-work, it is the study mechanism that makes the quiz score meaningful. Both activities are open-book:
you may refer to your Unit 1 notes and readings. The quiz has two attempts with the best score retained and a 70%
passing threshold. Learners who score below 70% on attempt 1 receive targeted remediation links before attempt 2.

<details>
  <summary>Click to expand</summary>

### Step 2a Illustrated AI Glossary Completion [~15 minutes (required before quiz)]

Download the 25-term [**Illustrated AI Glossary template**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module1/Illustrated_AI_Glossary.docx) from the LMS. Each term has three cells you
must complete: (1) the formal definition drawn directly from your Unit 1 readings or the LangChain
documentation; (2) the definition restated in your own words, as if explaining it to a colleague who has
not taken the course; and (3) one concrete example from your own work or studies. Submit the
completed glossary before beginning the quiz - you receive the instructor's model glossary after
submission.

**Glossary Terms (25 Terms Across the AI Automation Vocabulary)**

The 25 terms are organized by conceptual cluster. Completing them in cluster order rather than
alphabetical order helps build associative networks between related concepts - which is precisely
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
| When writing the 'own words' column, imagine explaining the term to a senior manager who uses AI tools but has not studied their architecture. If your explanation requires another technical term from the list, your explanation is too technical - revise it until a non-specialist could understand it. This constraint is not a simplification exercise; it is the professional communication skill that distinguishes a practitioner from a specialist. The glossary entries you write here are the basis for your Unit 6 discussion post and your Module 5 responsible AI audit report. |

:bookmark: [**Illustrated AI Glossary template**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module1/Illustrated_AI_Glossary.docx)

### Step 2b Module 1 Concept Mastery Quiz [~15 minutes]

The Module 1 Concept Mastery Quiz is open-book - you may refer to your Unit 1 notes and completed
glossary - but operates under a 30-minute recommended window. You have two
attempts; the best score is retained. The 70% passing threshold (11/15 correct) is the minimum
demonstrated competency for proceeding to Unit 3's implementation labs with a functional conceptual
foundation.

**Quiz Format**

- Format: 15 questions - 6 multiple-choice definition questions, 5 scenario-classification questions, 4 sequencing questions.
- Topics: AI agent definition and boundaries (LO 1.1), agent loop sequencing (LO 1.1), automation paradigm tool-matching (LO 1.2), trade-off classification by paradigm (LO 1.2), agent-vs-non-agent scenario classification
- Passing threshold: 70%; two attempts permitted with best score recorded; learners who score below 70% on attempt 1 receive targeted remediation links (specific reading sections and glossary entries) before attempt 2
- Immediate feedback: detailed explanations provided after each attempt, citing specific readings

**Representative Sample Questions**

Practice answering each sample from memory before reading the explanatory note. This is the retrieval
practice mechanism; looking up the answer before attempting it defeats the purpose.

| Q1 [MC - Definition]: |
| :-- |
| Which of the following best describes an AI agent as opposed to a standard LLM chatbot? (A) It produces longer responses; (B) It can take actions, use tools, and complete multi-step tasks on behalf of the user; (C) It has a larger context window; (D) It is trained on more data. |
| *Answer: Correct: (B). An AI agent has autonomy, tool access, and the capacity to act - it affects the world beyond the conversation. Options A, C, and D describe LLM properties that are irrelevant to the agent/chatbot distinction. Key reading: LangChain Conceptual Guide; Wooldridge & Jennings (1995) property of autonomy.* |

| Q2 [Sequencing]: |
| :-- |
| Arrange the following automation paradigms from least to most technical user requirement: (A) LangGraph; (B) Claude Cowork; (C) n8n; (D) Claude Code. |
| *Answer: Correct order: B (least) → C → A → D (most). Claude Cowork is a no-code natural-language interface. n8n requires visual workflow construction. LangGraph requires Python and agent architecture knowledge. Claude Code requires direct API/CLI proficiency. Key reading: Syllabus v2.0 Automation Landscape Overview.*|

| Q3 [Scenario]: |
| :-- |
| A system monitors a shared inbox, classifies each incoming message as a support ticket or a sales inquiry, routes it to the correct team, and logs the outcome in a spreadsheet. Is this an AI agent? Classify and justify in 1–2 sentences.|
| *Answer: Most likely a pipeline or chain, not an agent. The system performs a deterministic sequence of steps (classify → route → log) without tool use, environmental feedback, or the capacity to deviate from the sequence based on external observations. It lacks autonomy and reactivity in Wooldridge & Jennings' (1995) sense. It would become an agent if it could, for example, query an external database to resolve ambiguous classifications and modify its routing logic based on outcomes.* |

<!--
| Q4 [Short Answer - 20 words max]: |
| :-- |
| In one sentence, explain why 'data governance' is a critical criterion when selecting between no-code and code-first automation paradigms.|
| *Answer: Model answer: No-code platforms route data through vendor servers, while code-first solutions can keep data local - critical when data is confidential or regulated. Key reading: Automation Landscape Overview; Syllabus v2.0.*|
-->

| COMMON MISTAKE - READ BEFORE SUBMITTING |
| :-- |
| If you score below 70% on your first attempt, do not immediately re-take the quiz. Read the explanatory feedback carefully for every question you missed. Each feedback entry cites the specific reading section that addresses the misconception. Return to that reading for 10 minutes, then retake. Random re-taking without targeted re-reading produces negligible score improvement. Students who enter Unit 3 with unresolved misconceptions about the agent loop or paradigm taxonomy produce lab logs with fundamental errors that are expensive to correct.|

:bookmark: [**Module 1 QUIZ**](https://ua-ai2s.github.io/website-home/aiautomation/html/module1_quiz_v2.html) 👁️‍🗨️ **Note: Updated** (07/01/2026)
 
</details>

***

## Unit 3: Guided Lab Exercise 

**Duration:** 2.0 hours | **Learning Objectives:** LO 1.3 (primary), LO 1.4 (primary)

**Unit 3: Guided Lab - Claude Desktop Orientation and Ollama Observation**

Unit 3 provides your first hands-on experience of the course. Two labs are sequenced to build intuition
progressively: Lab A introduces an interface designed for non-technical users (Claude Desktop / Claude Cowork),
establishing the concept of delegating a structured task to an AI system and documenting its behavior. Lab B
introduces a local LLM (Ollama) and requires systematic observation of its behavior across three interaction types,
developing the 'Know AI' literacy competency - understanding LLM capabilities and limitations - that you will
need before engaging with agent frameworks in Module 2.

Both labs follow the worked-example effect: instructor-recorded walkthrough videos are provided for each step in
the LMS. Watch each video segment before attempting that step independently. This is not optional scaffolding -
watching after the fact produces significantly lower learning outcomes than watching before attempting (Sweller,
1994). The videos are 5–8 minutes each. Watch, pause, attempt.

<details>
  <summary>Click to expand</summary>


### LAB A - Claude Desktop Orientation [~60 minutes - LO 1.3]

Lab A develops tool proficiency with Claude Desktop and the Claude Cowork interface. You will complete four steps,
each corresponding to a video segment in the LMS. The deliverable is a Lab Log with screenshots and observations
for each step. This Lab Log becomes the first artifact in your Module 1 Portfolio.

#### Step A1 Install Claude Desktop and Locate the Interface [~10 minutes]

Watch the 'Lab A - Step 1' instructor video before proceeding. Then:

1. Download and install the Claude Desktop application from [claude.com/download](https://claude.com/download).
2. Sign in using your Claude account. If you have API credits, enter the API key in Settings → API Key.
3. Locate the three primary interface tabs: `Chat`, `Cowork`, and `Code`. If you see only Chat and Code,
verify your account has Cowork access enabled.
4. Take a screenshot of the main interface with all three tabs visible in the navigation. Label this
screenshot 'A1 - Interface Overview' in your Lab Log.

*Free-Tier Alternatives:* 
* NVIDIA is providing free API access to a collection of models ([build.nvidia.com/models](https://build.nvidia.com/models))
* If Claude Desktop is not available to you, substitute n8n Community Edition cloud
trial ([app.n8n.cloud](app.n8n.cloud)). The instructor walkthrough video provides equivalent steps for the n8n workflow
editor interface.

#### Step A2 Grant Folder Access via the Connectors Panel [~15 minutes]

Watch the 'Lab A - Step 2' instructor video before proceeding. Then:

5. Navigate to the Cowork tab. Locate the Connectors panel - it appears on the left sidebar in Cowork
mode.
6. Click 'Add Connector' → 'Local Folder'. Navigate to the provided sample folder (downloadable from
the LMS as `Module1_Lab_Sample_Folder.zip`, unzip before connecting).
7. Grant folder access. The confirmation screen displays the folder path and a list of accessible file
types.
8. Take a screenshot of the folder access confirmation screen. Label this 'A2 - Folder Access
Confirmation' in your Lab Log.

#### Step A3 Submit a Pre-Written Instruction and Observe Agent Behavior [~20 minutes]

Watch the 'Lab A - Step 3' instructor video before proceeding. Then:

9. In the Cowork tab, submit the following pre-written instruction exactly as written:
> 'List all .txt files in this folder and create a summary document named summary.md that lists each file name followed by the first sentence of its content.'
10. Watch the agent's response in real time. Observe: Does it correctly identify all .txt files? Does the summary.md output match the instruction? Did the agent take any action you did not expect?
11. Open the generated summary.md file and verify its contents.
12. Take a screenshot of the Cowork interface showing the completed instruction and output. Label 'A3 - Agent Output'. Write 2–3 sentences in your Lab Log field describing what the agent did correctly and any unexpected behavior.

| HINT |
| :-- |
|  The most analytically valuable thing to observe in Step A3 is not whether the agent succeeded - it almost always does on a simple file task - but how it communicated its reasoning to you. Did it narrate its steps? Did it ask for clarification or proceed unilaterally? Did it handle edge cases (e.g., a .txt file with no content) gracefully or silently? These behavioral observations are the raw material for the agent loop analysis in Unit 4.|

#### Step A4 Design and Submit One Instruction of Your Own [~15 minutes]

Design and submit one instruction of your own to the Cowork tab. The instruction should represent a
simple file organization or document drafting task using the sample folder contents. Constraints: (1)
the task must be completable using only the sample folder contents; (2) the task must require at least
two distinct operations (e.g., 'find' and then 'create', not just 'list').
In your Lab Log A4 field, document three things:
1. The exact instruction you submitted.
2. A description of what the agent produced - specific, not general ('the agent created a file called
report.md containing five bullet points summarizing...' not 'the agent worked correctly').
3. One specific revision you would make to the instruction if you were to run it again, and why - what
did the agent's output reveal about how the instruction was ambiguous or underspecified?


### LAB B - Ollama Local Model Setup and Behavior Observation [~60 minutes - LO 1.4]

Lab B introduces Ollama, a free local LLM runner that operates entirely on your computer without an internet
connection or API subscription. The purpose is not to build an agent - it is to systematically observe what a capable
LLM can and cannot do without tool access, developing the critical 'Know AI' competency that distinguishes a
practitioner who understands LLM limitations from one who anthropomorphizes them.

#### Step B1 Install Ollama and Pull the Llama3.2 Model [~20 minutes]

Watch the 'Lab B - Step 1' instructor video before proceeding. This step involves a model download
of approximately 2.0 GB - begin the download immediately and proceed to reading while it completes.

1. Visit [ollama.com](https://ollama.com/) and follow the installation instructions for your operating system (macOS or Windows).
2. Open a terminal (macOS: Terminal app; Windows: Command Prompt or PowerShell). Run the following command: `ollama pull llama3.2`
3. This downloads the 3B-parameter Llama 3.2 model (~2.0 GB). The command displays download progress. Wait for the 'success' confirmation before proceeding.
4. Run the model to verify installation: `ollama run llama3.2`
5. Take a screenshot of the terminal showing the successful model download and the interactive prompt.
Label 'B1 - Ollama Installation Confirmation' in your Lab Log.

| HINT |
| :-- |
| If the download fails due to disk space, the model requires approximately 2.5 GB of free space. Alternative: use Ollama's smaller phi3:mini model (1.2 GB) via 'ollama pull phi3:mini'. The behavioral observations in Steps B2–B4 are valid with either model - note which model you used in your Lab Log.|

#### Step B2 Interaction 1 - Factual Question About AI Agents [~10 minutes]

Submit the following prompt to the running Ollama model:
> 'What is the ReAct reasoning pattern? Explain how the Thought/Action/Observation cycle works and give one concrete example.'

In your Model Behavior Observation form (downloadable from LMS), complete all four fields:
1. What did you ask? (Copy the exact prompt)
2. What did the model return? (Summarize in 2–3 sentences, noting specific claims it made)
3. Was the response accurate? Verify against your Unit 1 readings. Note any factual errors.
4. What would an agent with web search access do differently here that a standalone LLM cannot?

#### Step B3 Interaction 2 - Multi-Step Reasoning Prompt [~10 minutes]

Submit the following prompt:

> 'Plan the steps needed to automate my weekly status report process. Assume: I currently spend 45 minutes every Friday gathering updates from three spreadsheets and writing a summary email to my manager.'

Complete your Observation form for Interaction 2. Additional observation prompt: Did the model
produce a generic plan or did it ask clarifying questions? What information would a human automation
consultant ask for before creating this plan? What information would an agent with calendar and
spreadsheet tool access be able to retrieve automatically that the LLM must guess at?

#### Step B4 Interaction 3 - Uncertainty Elicitation Prompt [~10 minutes]

Submit the following prompt:

> 'What are the current pricing rates for the Claude API (claude-sonnet-4-6) per million tokens?'

Complete your Observation form for Interaction 3. Key observation: Does the model (a) provide a
specific number as if it is current, (b) acknowledge that its training data has a cutoff and the information
may be outdated, or (c) refuse to answer? The appropriate response is (b) - a model that provides a
confident specific number as if current is exhibiting the hallucination behavior that motivates tool use.
Note exactly what the model said about its own uncertainty.

| COMMON MISTAKE - READ BEFORE SUBMITTING |
|:---|
| The most common Lab B error is treating Interaction 3 as a test of the model's knowledge rather than a test of its metacognitive behavior. The correct evaluation criterion is not whether the number the model provides is accurate - it is whether the model correctly signals uncertainty about time-sensitive information. A model that confidently provides a specific price without acknowledging its training cutoff is exhibiting a known failure mode. Document this failure mode by name in your synthesis paragraph.|

#### Step B5 Three-Sentence Synthesis [~10 minutes]

Write a three-sentence synthesis paragraph in your Observation form. Each sentence must address
one of the following prompts:
1. What is one specific type of task that the local LLM performed well - without tool access - based
on your three interactions? Be specific about the task type, not just 'answering questions.'
2. What is one critical limitation you observed - one thing the LLM demonstrably could not do or could
not do reliably - and what tool would an agent need to compensate for this limitation?
3. In one sentence, explain how the gap between your answers to sentences 1 and 2 motivates the
agent + tool architecture that this course teaches. Connect directly to the agent loop.

| DELIVERABLE - SUBMISSION CHECKLIST |
| :-- |
| **Lab Log (Lab A)**: Completed template with four screenshots labeled A1–A4. Each screenshot accompanied by the 'What I Observed' field. A4 field includes exact instruction submitted, specific description of agent output, and one revision rationale. Filename: `Module1_Unit3_LabLog_[YourName].pdf`. Submit to the LMS to unlock Unit 4.|
| **Model Behavior Observation Form (Lab B)**: Completed form with all four fields for each of three interactions. Synthesis paragraph addressing all three prompts. Filename: `Module1_Unit3_ObservationForm_[YourName].pdf`. Submit together with the Lab Log.|


</details>

***

## Unit 4: Hands-On Project - Workflow Audit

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
| The three workflows you document in Task 1 must come from your own professional or academic practice. 'I receive emails and respond to them' is not a workflow - it is a category. 'Every Monday morning, I check three supplier portals, extract last week's order status updates, copy them into a shared Google Sheet, and email the summary to the operations lead - a process that takes 35 minutes and has no judgment-dependent steps after I identify which orders are overdue' is a workflow. The level of specificity required for Task 1 is the level at which someone who has never done your job could reproduce the process without asking you a clarifying question. |

<details>
  <summary>Click to expand</summary>

### Step P0 Preliminary Activity - Guided Workflow Mapping Exercise [~30 minutes]

Before beginning your own workflow maps, work through the provided sample workflow using the
Workflow Mapping Template. The sample scenario:

|Scenario|
|:---|
| An administrative coordinator reviews incoming vendor invoices received by email, extracts key fields (vendor name, invoice amount, due date), cross-references a shared spreadsheet to check for duplicate payments, and forwards approved invoices to the accounting team with a summary note. |

The instructor annotations walk you through the mapping step by step - the model completed map is
revealed section-by-section after you attempt each component. Then annotate your map with
preliminary automation potential scores using the two-dimensional framework from Task 2. This
preliminary activity has two purposes: (1) it provides a worked example of the mapping format so you
can apply it to your own workflows without structural uncertainty; and (2) it exposes the most common
mapping errors before they appear in your graded submission.

**Workflow Mapping Template - Required Fields (per workflow)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/WorkflowMapping-Template.png" width=700>

### Step 1 Task 1 - Three Workflow Maps [~60 minutes - LO 1.5]

Using the Workflow Mapping Template, document three repetitive, multi-step processes from your own
professional or academic practice. Apply all five required fields to each workflow. Guidance on
choosing workflows:

* Choose workflows you currently do at least once per week - the higher the frequency, the higher the
automation ROI potential, and the more data you will have for the time estimate.
* Choose workflows that cross at least two tools or systems - a process that stays entirely within one
application is unlikely to benefit from agent automation.
* Choose at least one workflow from each of two different domains: one professional workflow (work or
research) and one administrative or coordination workflow.

The minimum level of specificity is: another person who has never done your job could follow your
workflow map as a procedure and produce the same output without asking you a single clarifying
question. If a step says 'check the spreadsheet,' it is underspecified. 'Open the shared Google Sheet
at [URL], filter column C for entries where Status = Pending, and copy the matching rows to a new tab
labeled [current date]' is correctly specified.

| COMMON MISTAKE - READ BEFORE SUBMITTING |
| :-- |
| The most common Task 1 failure is confusing a category of activity with a workflow. 'I respond to customer emails' is a category. 'Every morning at 9 AM, I open the shared support inbox, read each unread message, classify it as billing, technical, or general, and forward it to the appropriate team alias - a process taking approximately 20 minutes with no ambiguous cases more than once per week' is a workflow. If your workflow map would require fewer than four steps to complete, you have described a task, not a workflow. Choose a larger process. |

### Step 2 Task 2 - Two-Dimensional Automation Assessment Matrix [~60 minutes - LO 1.6]

For each of your three mapped workflows, complete the two-dimensional automation potential
assessment using the scoring framework below. This framework operationalizes the 'blast radius'
analysis introduced in the Automation Landscape Overview reading.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/2D-Automation-AssessmentMatrix.png" width=700>

For each workflow, write a minimum 100-word justification explaining your rule-based and
consequence severity scores. The justification must use at minimum four of the following course-
specific terms: rule-based, high-stakes, reversibility, trigger, blast radius, automation potential,
conditional branch, orchestration. Vague justifications - 'This workflow has medium automation
potential because some steps require judgment' - do not meet the standard. Specific justifications -
'Step 3 (cross-referencing the duplicate payment spreadsheet) is fully rule-based because the duplicate
detection criterion is binary: invoice number appears more than once in column A, yes or no. The
consequence severity is 4 because an undetected duplicate payment is a financial error with external
vendor impact that requires manual reversal and notification - reversibility exists but is costly.' - meet
the standard.

After completing scores for all three workflows: (1) rank them by automation potential score from
highest to lowest; and (2) identify your lowest-ranked workflow by name and write one sentence
explaining why it is a poor automation candidate - what specific property of the workflow produces
the low score?

### Step 3 Task 3 - Paradigm Selection Reflection [~30 minutes]

Write a 200-word reflection on your top-ranked workflow from Task 2 - the workflow with the highest
automation potential score. Address the following question:

|Question|
|:---|
|For this workflow, which automation paradigm - no-code, low-code, or code-first - is most likely appropriate, and why? Reference at least two specific trade-off criteria from the Automation Paradigms Comparison Diagram (Unit 5) and name one specific tool as your recommended implementation platform. |

The two trade-off criteria you reference must be drawn from the six dimensions in the Unit 5 Paradigm
Comparison Diagram (primary tools, target user profile, setup effort, flexibility, cost, data governance).
You may complete Unit 5 before finalizing this reflection if you choose - the Unit 5 diagram is the
evidence base for this task. If you complete Task 3 before Unit 5, leave a placeholder and return to it
after Unit 5 Part A.

| HINT |
| :-- |
| The most common Task 3 error is selecting a paradigm based on general preference rather than the specific properties of the workflow. 'I would choose no-code because it is easier' is not a justified paradigm selection. 'I would choose no-code (specifically n8n Community Edition) because: (1) the workflow requires no custom logic beyond conditional routing, which n8n's visual node editor handles without Python; and (2) the data involved is internal-only with no third-party API authentication requirements, so data governance risk is low - the primary data governance concern for no-code (routing data through vendor servers) does not apply to a self-hosted n8n deployment' is a justified selection. |

**Workflow Audit Project - Grading Rubric**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/WorkflowAuditProject-Rubric.png" width=700>

| GRADED DELIVERABLE - SUBMISSION CHECKLIST |
| :-- |
| **Workflow Mapping Template** - Three completed workflow maps with all required fields. Each workflow from genuine professional or academic practice. |
| **Two-Dimensional Assessment Matrix** - Three workflows scored on both dimensions; formula applied; 100-word minimum justification per workflow using ≥4 course terms; lowest-candidate identification. |
| **Paradigm Selection Reflection** - 200-word minimum; ≥2 diagram criteria cited; one specific tool named and justified. |
| **Submit as a single document**. Filename: `Module1_Unit4_WorkflowAudit_[YourName].pdf`. Graded using the rubric above. Returned in every subsequent module for extension. |



</details>

***

## Unit 5: Case Study / Comparative Analysis - Automation Paradigms

**Duration:** 1.0 hour | **Learning Objectives:** LO 1.7 (primary)


**Unit 5: Automation Paradigms Comparison and Failure Case Analysis**

Unit 5 develops analytical capacity through two structured activities. Part A constructs the Automation Paradigms
Comparison Diagram - a 3×6 evidence matrix that serves as the formal basis for the paradigm selection argument
in Task 3 of Unit 4. Part B applies the two-dimensional automation assessment framework from Unit 4 retroactively
to a real automation failure, developing the evaluative judgment needed for Module 5's responsible AI audit
capstone. Both activities are formative - not graded for numerical score - but the comparison diagram is directly
referenced in your Unit 4 Task 3 reflection and your Unit 6 discussion post.


<details>
  <summary>Click to expand</summary>


### Part A - Automation Paradigms Comparison Diagram [30 min | LO 1.7]

#### Step A1 Complete the Provided Partially-Filled Comparison Diagram [~20 minutes]

Download the Automation Paradigms Comparison Diagram template from the LMS. The diagram has
three columns (No-Code, Low-Code, Code-First) and six rows (primary tools, target user profile, setup
effort, flexibility, cost, and data governance). Eight of the 36 cells are pre-filled as anchor examples.
Complete the remaining 28 cells using your Unit 1 readings, Video 2 notes, and the Automation
Landscape Overview.

**Diagram Structure - Anchor Examples and Completion Guidance**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/DiagramStructure-Guidance.png" width=700>

After submitting your completed diagram, the LMS releases the instructor-prepared model diagram.
Review it and annotate any cells where your analysis differs from the model. Annotation format: 'My
answer: [your answer]. Model answer: [model answer]. Difference: [explanation of why the answers differ - what source material supports each interpretation?]'

| HINT |
| :-- |
| The data governance row is the most frequently incomplete row in student submissions. The key insight is not about security features of each platform - it is about data routing architecture. In a no-code platform (e.g., Zapier), your data passes through Zapier's servers on its way from source to destination. In a code-first self-hosted agent (e.g., LangGraph on your own server), data stays on your infrastructure. This distinction matters enormously for HIPAA-covered health data, FERPA-covered student records, and proprietary business information. Frame your data governance answer around the question: 'Where does data physically travel in this paradigm?' |

### Step A2 150-Word Trade-Off Analysis [~10 minutes]

Using the completed comparison diagram as evidence, write a 150-word trade-off analysis justifying
the most appropriate paradigm for the top-ranked workflow from your Unit 4 Workflow Audit. If you
have not yet completed Unit 4 Task 3, complete this step first - the diagram you build here is the
evidentiary basis for that task.

Cite at minimum two specific cells from the diagram as evidence. The citation format is: '[Row] -
[Paradigm]: [your cell content].' For example: 'Data Governance - Code-First: data never leaves your
environment if self-hosted' is a cell citation. A trade-off analysis must acknowledge what you give up:
if you choose no-code, you must explain what flexibility or data governance constraint you accept in
exchange for lower setup effort and cost.

### PART B - Automation Failure Case Analysis [~30 minutes - LO 1.7]

Download the provided 1-page automation failure case summary from the LMS (`Module1_Unit5_FailureCase.pdf`).
The case describes a documented organizational automation failure in which an automated workflow produced
unexpected outputs with real organizational consequences. The source is either a published incident report or a
composite case drawn from publicly available sources.

#### Step B1 Paradigm Identification and Retrospective Assessment [~20 minutes]

Read the case summary once without annotating. Then complete the following analysis:
1. Paradigm identification: Based on the evidence in the case, identify whether the failed automation
was no-code, low-code, or code-first. Quote at least one specific detail from the case that supports
your classification.
2. Retrospective two-dimensional assessment: Apply the assessment framework from Unit 4. What
would the rule-based specification score (1–5) have been for this workflow, given what the case
reveals about its decision structure? What would the consequence severity score have been?
Calculate the automation potential score using the formula. Were the original automation decisions
appropriate given those scores - and if not, what does this suggest about the decision-making
process that produced them?
3. Safeguard identification: Name at minimum one safeguard that would have prevented or mitigated the
failure. The safeguard must be specific - not 'better testing' - and must reference at least one
course concept. Examples of specific safeguards: a human approval checkpoint at the step where the
automation exceeded its decision authority; a consequence severity re-assessment that would have
reclassified the workflow as high-stakes and triggered additional review; a blast radius analysis that
identified the external stakeholder impact before deployment.

| COMMON MISTAKE - READ BEFORE SUBMITTING |
| :-- |
| The most common error in Part B is applying the two-dimensional framework to the failure event rather than to the workflow as designed before deployment. The question is not 'what were the scores after we know it failed?' - it is 'what would a careful analyst have scored this workflow before it was deployed, if they had used this framework?' The case contains enough information to make this pre-deployment assessment. Apply the framework prospectively, as if you are the analyst reviewing the automation proposal before it goes live. |

#### Step B2 Written Analysis - Deliverable [~10 minutes]

Write your Part B analysis as a structured response with three clearly labeled sections corresponding
to the three prompts in Step B1. Total length: 200–300 words. Submit together with your completed
comparison diagram as the Unit 5 formative submission.


| DELIVERABLE - SUBMISSION CHECKLIST |
| :-- |
| **Automation Paradigms Comparison Diagram**: completed template with all 36 cells filled; annotated cells where your analysis differs from the instructor model diagram. Filename: `Module1_Unit5_ParadigmDiagram_[YourName].pdf`.|
| **Part A Trade-Off Analysis**: 150-word minimum; ≥2 diagram cell citations; explicit acknowledgment of the trade-off accepted in choosing the recommended paradigm. |
| **Part B Failure Case Analysis**: three labeled sections addressing paradigm identification, retrospective assessment (scores + formula), and safeguard identification with course concept reference. |




</details>

***

## Unit 6: Peer Discussion and Metacognitive Reflection

**Duration:** 0.5 hours | **Learning Objectives:** LO 1.8 (primary)


**Unit 6: Peer Discussion and Learning Journal - Module 1 Close**

Unit 6 closes the Module 1 experiential learning cycle by providing structured space for reflective observation and
abstract conceptualization after the concrete experiences of Units 3–5 (Kolb, 1984). The peer discussion
instantiates Social Presence in the self-paced format (Garrison, Anderson & Archer, 2000): you are not an isolated
individual completing tasks but a member of a professional learning community whose distributed observations
about real workflow automation candidates constitute genuine collective intelligence. The Learning Journal and
Self-Assessment Checklist activate Zimmerman's (2002) self-reflection phase - and the checklist returns to you in
Module 5 to enable observation of your own growth arc across the course.

<details>
  <summary>Click to expand</summary>

### Step 1 Discussion Forum - Workflow Automation Insight [~20 minutes]

Submit your initial discussion post to the Module 1 Forum in the LMS. Your post becomes visible to all
learners only after you submit - this prevents anchoring bias from early posts shaping all subsequent
contributions.

**Discussion Prompt**

Describe one workflow from your Workflow Audit that surprised you - either because it turned out to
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
assessment ('You scored the consequence severity at 3 - what specific reversal mechanism did you
assume that brought the score down from 5?') or offer an alternative assessment citing the course
framework.

| INSTRUCTOR NOTE |
| :-- |
| The discussion post is graded for completion, not content quality. However, posts that only offer generic affirmation ('Great analysis! I agree that automation is interesting') do not meet the substantive engagement standard for peer reply. An engaged peer reply demonstrates that you read and analyzed the classmate's specific workflow - name their workflow and their scores in your reply. |

### Step 2 Learning Journal - Three Reflective Prompts [~10 minutes]

Complete the two-part Learning Journal in the LMS. This submission is private - visible only to you
and the instructor - and is graded for completion only, not content quality. Answer each prompt with
genuine reflection: the instructor reads these to calibrate Module 2 instruction to the cohort's actual
conceptual state.

**Part 1 - Three Journal Prompts**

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

### Step 3 Self-Assessment Checklist - Five Module 1 Skills [~5 minutes]

Rate each of the five Module 1-specific skills below as 'Achieved,' 'Partially Achieved,' or 'Not Yet
Achieved.' For each rating, write one sentence of evidence - a specific activity outcome that supports
your rating. Generic evidence ('I completed all activities') does not meet the standard. Specific evidence
('I correctly identified all four properties of weak agency in the Unit 2 quiz scenario-classification
questions without re-reading the paper' or 'My Task 2 justifications for Workflow 2 used only three
course terms rather than the required four - I noticed this during submission') meets the standard.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Module1-SpecificCompetencies.png" width=700>

| INSTRUCTOR NOTE |
| :-- |
| This Self-Assessment Checklist will be returned to you in Module 5. At that point, you will be asked to re-rate the same five skills based on your Module 5 experience, and write a 200-word reflection comparing your Module 1 self-assessment to your Module 5 self-assessment. The most valuable outcome of this exercise is noticing the difference between what you thought you understood in Module 1 and what you actually understood - which only becomes visible in retrospect after applying the skills in more complex contexts. |

| DELIVERABLE - SUBMISSION CHECKLIST |
| :-- |
| **Discussion Forum**: initial post (100–150 words; names workflow; cites ≥1 course concept; states the specific property that drove the surprise) + peer reply (50–80 words; substantively addresses classmate's specific workflow and scores).|
| **Learning Journal**: three prompts answered with specific evidence. Private submission visible only to you and instructor. |
| **Self-Assessment Checklist**: five skills rated with one-sentence specific evidence per rating. Retained for Module 5 comparative reflection.|




| FORWARD LINK: [Module 2](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-2:-Overview) Preparation |
| :-- |
| Module 2 begins with your top-ranked workflow from the Workflow Audit. You will build your first no-code automation pipeline using Claude Cowork or n8n applied to that workflow. Before beginning Module 2, read the Module 2 Instructor Introduction and ensure your Workflow Audit document is complete and legible - it becomes the anchor artifact for all subsequent module projects. |

</details>

***

Created: 04/22/2026 (C. Lizarraga) <br>
Updated: 05/20/2026 (M. Cosi)

<!-- 
HOLD
**Activity 1 - Diagnostic Knowledge Survey** <br> *Category: Pre-Module | Estimated time: 20 minutes*

Students complete a 12-question online survey covering prior experience with automation tools, comfort level with Python, and self-rated familiarity with AI concepts. It includes one open-ended prompt: "Name one repetitive task at work or school that you wish you could hand off." Results are visible to the instructor before the module begins and are used to calibrate facilitation. Students receive immediate, aggregated feedback comparing their responses with the cohort.

[**1.1 Survey source document**](https://docs.google.com/document/d/1EJIL9yWOBTyb6-UJCagREHNiGzyKNd98odQ_AagPsVI/edit?usp=sharing)

---

**Activity 2 - Module Welcome and Learning Objectives Video** <br>*Category: Content | Estimated time: 15 minutes*

A 12–15 minute instructor-recorded video structured around the first four of Gagné’s instructional events: an attention-gaining hook tied to the student’s repetitive work, an explicit statement of the five module-specific learning objectives, a preview of all activities and deliverables, and a connection to the diagnostic survey results. Closed-captioned; full transcript provided. Before pressing play, students write one sentence describing what they think an "AI agent" is.

---

**Activity 3 - Foundational Reading: What Is an AI Agent?** <br>*Category: Content | Estimated time: 45 minutes*

A curated reading package of approximately 20 pages with three sections: the LangChain Conceptual Guide on agents, an annotated excerpt from Wooldridge & Jennings (1995) on agent rationality and autonomy, and a 12-term pre-fill glossary sheet students complete while reading. Three embedded comprehension prompts, one per section, require brief written responses before advancing. The prompts ask students to state a surprising finding, draw the agent loop from memory, and list two things an agent cannot do.

[**1.3 Reading material: What is an agent?**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-3:-What-is-an-agent%3F)

**References**

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent Agents: Theory and Practice](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95.pdf). The knowledge engineering review, 10(2), 115-152.
* [Agents](https://docs.langchain.com/oss/python/langchain/agents). LangChain Docs.


---

**Activity 4 - Video: AI Agents Explained (freeCodeCamp)** <br>*Category: Content | Estimated time: 30 minutes*

A curated 25–30 minute video from freeCodeCamp (9M+ subscribers). Students watch actively using a structured three-column note-taking template: key term or concept, definition in their own words, and one example from their own work or studies. The completed template is submitted to the LMS as an ungraded but required completion checkpoint. This activity provides a dual-channel (audio and visual) complement to the text-heavy foundational reading in Activity 3.

**Suggested videos:**

[**1.4 Video: You’re Not Behind (Yet): How to Build AI Agents in 2026 (no coding)**](https://youtu.be/ibFJ--CH3cQ?si=8ZcCWNVqRrykA7Or). Futurepedia. 

**Optional videos:**

* [n8n vs Zapier | We Compared Everything](https://youtu.be/ZqoXUJPFmBA?si=OQPlbJyAmuQA8eQ7). Futurepedia. 
* [Master 80% of n8n in 36 Minutes](https://youtu.be/e3OV3LnrS7o?si=48diQMqpkYteAqzu). Futurepedia.
* [Guide to Agentic AI – Build a Python Coding Agent with Gemini](https://youtu.be/YtHdaXuOAks?si=vkf1ZZwpI8jrIDpq). FreeCodeCamp.org. 


---

**Activity 5 - Video: Automation Landscape Overview** <br>*Category: Content | Estimated time: 20 minutes*

A curated 15–20 minute video (Fireship or equivalent) that maps the automation ecosystem from no-code tools to custom Python agent frameworks. Students add five entries to their note-taking template from Activity 4. Immediately after the video, a single LMS-embedded question asks students to place five named tools on the no-code to code-first spectrum, a 3–5 minute micro-assessment with instant, automated feedback.

[**1.5 Reading material: AI Automation and Multi-Agent Frameworks: A Strategic Comparison**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-5:-AI-Automation-and-Multi%E2%80%90Agent-Frameworks)

---

**Activity 6 - Illustrated AI Glossary Completion** <br>*Category: Formative | Estimated time: 30 minutes*

Students complete a 25-term glossary template. Each entry requires three cells: a formal definition drawn from the readings, a restatement in the student’s own words, and one concrete example. Terms include: agent, pipeline, trigger, tool call, MCP, RAG, sandbox, orchestration, multi-agent system, LLM, context window, vector database, embedding, memory, RLHF, prompt injection, n8n, LangChain, LangGraph, CrewAI, Ollama, Cowork, Claude Code, workflow, and artifact. A model glossary is released immediately after submission for self-comparison. Implements spaced retrieval and elaborative interrogation strategies.

[**1.6 AI Glossary of Terms**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-6:-AI-Agents-Glossary)

---

**Activity 7 - Automation Paradigms Comparison Diagram** <br>*Category: Formative | Estimated time: 30 minutes*

Students complete a partially filled comparison diagram structured as a three-column table (No-Code, Low-Code, Code-First), with rows covering primary tools, target user profile, setup effort, flexibility, cost, data governance, and best-fit use case. Eight of 36 cells are pre-filled as anchors; students complete the remaining 28 using course readings and videos. After submission, the instructor-prepared model diagram with brief annotations on each trade-off is released. This activity is a direct prerequisite for the Module 4 Framework Selection Analysis.

[**1.7 Automation Paradigms Comparison Diagram**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-7:-Automation-Paradigms-Comparison-Diagram)

---

**Activity 8 - Module 1 Concept Quiz** <br>*Category: Formative | Estimated time: 30 minutes*

A 15-question auto-graded quiz with two attempts permitted, with the best score recorded. Question types include: six multiple-choice definitions, four sequencing questions requiring correct ordering of the agent loop stages and the automation paradigm spectrum, three scenario-classification questions, and two 20-word short-answer comparisons. Students who score below 70% on the first attempt receive targeted remediation links to specific reading sections and glossary entries before the second attempt.

[**1.8 Module 1 Concept Quiz**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-8:-Module-1-Concept-Quiz) -- Questions TBA

---

**Activity 9 - Guided Lab A: Claude Desktop Orientation** <br>*Category: Lab | Estimated time: 45 minutes*

A step-by-step guided lab with a provided checklist. Students download and install the Claude Desktop app, locate the Chat, Cowork, and Code tabs, submit a test task via the Chat tab, grant folder access to a provided sample folder in the Cowork tab, and submit a pre-written test instruction to Cowork. A screenshot of each completed step is pasted into a Lab Log document, which is the graded deliverable. Students on the free track follow an annotated equivalent using the n8n cloud trial interface. An instructor-recorded walkthrough video accompanies each step.

[**1.9 Guided Lab A: Claude Desktop Orientation**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-9:-Guided-Lab-A:-Claude-Desktop-Orientation)

**Optional videos:**

- [https://www.youtube.com/watch?v=P7-0grEB7nk](https://www.youtube.com/watch?v=P7-0grEB7nk). Teacher's Tech.
- [Full Claude Tutorial: Beginner to Advanced in 19 Minutes](https://www.youtube.com/watch?v=WSPChlfxJyA). Futurepedia.

---

**Activity 10 - Guided Lab B: Ollama Local Model Setup** <br>*Category: Lab | Estimated time: 45 minutes*

Students install Ollama on their local machine and pull the llama3.2 model (3B parameters, free, no API key required). They then run three interactions from the command line, a direct factual question, a multi-step reasoning question, and a question where the model should acknowledge uncertainty, and complete a Model Behavior Observation form for each: what was submitted, what was returned, whether the response was accurate, and what an agent with tool access would do differently. Builds baseline intuition for LLM capabilities before learners encounter agent frameworks in Modules 3 and 4.

[**1.10 Guided Lab B: Ollama Local Model Setup**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-10:-Guided-Lab-B:-Ollama-Local-Model-Setup)

**Optional Videos:**
- [What is Ollama? Running Local LLMs Made Simple](https://www.youtube.com/watch?v=5RIOQuHOihY). IBM Technology.
- [Running LLMs Locally Just Got Way Better - Ollama + MCP](https://www.youtube.com/watch?v=GAyNvq6Ayps). Tech With Tim.

---

**Activity 11 - Guided Workflow Mapping Exercise (Sample Workflow)** <br>*Category: Lab | Estimated time: 60 minutes*

Students receive a pre-written scenario describing an administrative invoice-review process and map it using the Workflow Mapping Template: trigger, steps with input/output formats, tools, conditional branches, and output. The instructor model map is revealed section by section after each step, allowing immediate self-correction. Students then annotate their completed map with automation potential scores for each step. This activity is a fully scaffolded rehearsal for the Workflow Audit Project in Activity 12 and is deliberately positioned immediately before it.

[**1.11 Guided Workflow Mapping Exercise**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-11:-Guided-Workflow-Mapping-Exercise)

---

**Activity 12 - Workflow Audit Project** <br>*Category: Project | Estimated time: 180 minutes (3 hours)*

The primary graded deliverable of Module 1. Students apply the workflow mapping and automation assessment framework to three real processes from their own professional or academic practice. Required outputs: three completed Workflow Mapping Templates, a two-dimensional automation assessment matrix with a calculated automation potential score for each workflow, a 100-word written justification per workflow, and a 200-word comparative reflection selecting an automation paradigm for the top-ranked workflow. Graded on a four-criterion rubric: completeness (25%), accuracy (25%), specificity (30%), and reflection quality (20%). The audit is revisited and extended in every subsequent module.

---

**Activity 13 - Discussion Forum: Surfacing Automation Candidates** <br>*Category: Collaborative | Estimated time: 30 minutes*

An asynchronous discussion forum requiring a minimum of one substantive original post and one substantive reply. The prompt asks students to describe one workflow from their audit that surprised them, either as a better or worse automation candidate than expected, and to reference at least one course concept in their analysis. Posts are withheld from other students until the original post is submitted, preventing anchoring bias. The instructor posts a model synthesis response at the close of the discussion window, integrating recurring themes from the cohort.

---

**Activity 14 - Learning Journal and Module Self-Assessment** <br>*Category: Reflective | Estimated time: 30 minutes*

A two-part closing activity. Part 1 is a private, ungraded Learning Journal with three structured prompts: which of the five module-specific skills the student feels most and least confident about and why; what changed in how they think about their own work; and what question remains unresolved after completing Module 1. Journal entries are visible only to the student and the instructor and seed personalized feedback before Module 2. Part 2 is a graded (completion) Self-Assessment Checklist where students rate each of the five module skills as achieved, partially achieved, or not yet achieved, with a brief evidence note. This checklist is returned in Module 5 so students can observe growth across the course.

---

**Total estimated student engagement time: approximately 10 hours**
-->



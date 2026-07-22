<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Automation-Designers-LP.png" width=900>


This Activity Guide contains the hands-on activities for Module 1. 

+ Self-check prompts (~10 min)
+ Lab A: Set up Ollama and run LLM models on your own computer (~45 min)
+ Lab B: Set up Openwork as your local agent interface (~45 min)
+ Workflow Audit Project (~2 hrs)
+ Discussion Post + Reply (~30 min)

### a. Self-Check Prompts (ungraded) (~10 min)

Before moving ahead, write brief answers to the three prompts below in a personal notes document or on paper.

**Prompt 1 - Agent vs. Chatbot**

In your own words, what is the difference between a chatbot and an AI agent? Write one precise
sentence that would allow a colleague who has not taken this course to correctly classify a new system
as one or the other.

**Prompt 2 - Agent Loop Diagram**

Close your notes. Sketch the agent loop from memory - label each stage and write one sentence
describing what happens at that stage. If you cannot reproduce the loop without looking, re-read the
LangChain Conceptual Guide section on the agent loop before proceeding.

**Prompt 3 - Paradigm Placement**

Place the following tools in order from least to most technical user requirement: n8n, LangGraph,
Openwork, Claude Code, CrewAI. Write your ranking and a one-sentence rationale for why you
placed each tool in its position.


If Prompt 2 reveals gaps, re-read the LangChain Conceptual Guide on the agent loop. If Prompt 3 reveals uncertainty, re-read the Automation Landscape Overview.

***

## b. Guided Lab Exercise (~2 hrs)

In these two labs you will set up a private AI agent system that runs entirely on your own computer — no internet connection required after the initial downloads, no API subscription, no data leaving your machine.

+ **Lab A** installs Ollama and a local LLM, then walks you through three interactions designed to reveal what a capable language model can and cannot do without tool access.
+ **Lab B** sets up [Openwork](https://openworklabs.com/), a free local agent interface, pointed at your Ollama model — giving you your first experience delegating a structured task to an AI agent.

> **Alternative:** If you have access to Claude Cowork or another LLM API provider and prefer to use that, you can substitute it for Openwork in Lab B.


### Lab A - Run models locally with Ollama [~40 minutes]

Lab A installs Ollama — a free local LLM runner that operates entirely on your computer. The goal is to observe what a capable language model can and cannot do without tool access, which motivates why agent architectures add tools on top of LLMs.

#### 1.  Install Ollama and Pull the Llama3.2 Model [~15 minutes]

1. Visit [ollama.com](https://ollama.com/) and follow the installation instructions for your operating system (supports macOS, Linux, and Windows.)
2. Open a terminal (macOS: Terminal app; Windows: Command Prompt or PowerShell). Run: `ollama pull llama3.2`
3. This downloads the 3B-parameter Llama 3.2 model (~2.0 GB). Wait for the 'success' confirmation before proceeding.
4. Verify installation by running the model: `ollama run llama3.2`

| HINT |
| :-- |
| If the download fails due to disk space, the model requires approximately 2.5 GB of free space. Alternative: use Ollama's smaller phi3:mini model (1.2 GB) via `ollama pull phi3:mini`.|

#### Step A2 Interaction 1 - Factual Question About AI Agents [~5 minutes]

Submit the following prompt:

> 'What is the ReAct reasoning pattern? Explain how the Thought/Action/Observation cycle works and give one concrete example.'

Observe: How accurate was the response? Verify against your readings and note any errors or unexpected behavior.

#### Step A3 Interaction 2 - Multi-Step Reasoning Prompt [~5 minutes]

Submit the following prompt:

> 'Plan the steps needed to automate my weekly status report process. Assume: I currently spend 45 minutes every Friday gathering updates from three spreadsheets and writing a summary email to my manager.'

Observe: Did the model produce a generic plan or did it ask clarifying questions? What information would a human automation consultant ask for before creating this plan? What information would an agent with calendar and spreadsheet tool access be able to retrieve automatically that this LLM must guess at?

#### Step A4 Interaction 3 - Uncertainty Elicitation Prompt [~5 minutes]

Submit the following prompt:

> 'What are the current pricing rates for the Claude API (claude-sonnet-4-6) per million tokens?'

Observe: Does the model (a) provide a specific number as if it is current, (b) acknowledge that its training data has a cutoff and the information may be outdated, or (c) refuse to answer? Note what the model said about its own uncertainty.

| NOTE |
|:---|
| Interaction 3 is a test of the model's metacognitive behavior, not its knowledge. The evaluation criterion is whether the model correctly signals uncertainty about time-sensitive information — not whether the number it provides happens to be accurate. |

#### Step A5 One-Sentence Synthesis [~10 minutes]

1. What is one critical limitation you observed — something the LLM demonstrably could not do reliably — and what tool would an agent need to compensate for it?



### LAB B - Openwork Setup and Agent Orientation (~45 minutes)

Lab B sets up Openwork — a free, open-source agent interface that runs locally — pointed at the Ollama model you installed in Lab A. This gives you hands-on experience submitting instructions to an AI agent and observing its behavior.

#### Step B1 Install Openwork [~20 minutes]

1. Visit [openworklabs.com](https://openworklabs.com/) and follow the installation instructions for your operating system.
2. Launch Openwork. On first run it will prompt you to select a model backend — choose **Ollama (local)** and select the llama3.2 model you pulled in Lab A.
3. Confirm the interface loads and you can see the main chat/agent panel.


#### Step B1 Submit a Pre-Written Instruction and Observe Agent Behavior [~10 minutes]

In the agent panel, submit the following instruction exactly as written:

> 'List all .txt files in this folder and create a summary document named summary.md that lists each file name followed by the first sentence of its content.'

Watch the agent's response in real time and note:
- Did it correctly identify all .txt files?
- Does the summary.md output match the instruction?
- Did the agent take any action you did not expect?

Open the generated summary.md file and verify its contents.

| HINT |
| :-- |
| The most analytically valuable thing to observe here is not whether the agent succeeded — it almost always does on a simple file task — but how it communicated its reasoning. Did it narrate its steps? Did it ask for clarification or proceed unilaterally? Did it handle edge cases (e.g., a .txt file with no content) gracefully or silently? |

#### Step B2 Design and Submit One Instruction of Your Own [~10 minutes]

Design and submit one instruction of your own. The instruction should represent a simple file organization or document drafting task. Constraints: (1) the task must be completable using only local folder contents; (2) the task must require at least two distinct operations (e.g., 'find' and then 'create', not just 'list').

Reflect on three things:
1. The exact instruction you submitted.
2. What the agent produced — be specific, not general.
3. One revision you would make to the instruction if you ran it again, and why.


***

## Unit 4: Hands-On Project - Workflow Audit

**Duration:** ~2.5 hours

The Workflow Audit Project is the primary deliverable of Module 1. The three workflows you document here become the anchor for every subsequent module — you will return to them when building automations in Modules 2–5. The specificity of what you produce here directly determines how useful those later projects will be.

| NOTE |
| :-- |
| The three workflows you document must come from your own professional or academic practice. 'I receive emails and respond to them' is not a workflow — it is a category. 'Every Monday morning, I check three supplier portals, extract last week's order status updates, copy them into a shared Google Sheet, and email the summary to the operations lead — a process that takes 35 minutes and has no judgment-dependent steps after I identify which orders are overdue' is a workflow. The level of specificity required is: someone who has never done your job could follow your workflow map as a procedure and produce the same output without asking a single clarifying question. |

### Step P0 Practice - Guided Workflow Mapping Exercise [~30 minutes]

Before mapping your own workflows, work through the sample scenario below using the Workflow Mapping Template. Then annotate your completed map with automation potential scores using the two-dimensional framework from Task 2.

|Sample Scenario|
|:---|
| An administrative coordinator reviews incoming vendor invoices received by email, extracts key fields (vendor name, invoice amount, due date), cross-references a shared spreadsheet to check for duplicate payments, and forwards approved invoices to the accounting team with a summary note. |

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

**Workflow Audit Project - Rubric**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/WorkflowAuditProject-Rubric.png" width=700>


## e. Peer Discussion (~ 30 min)

### Step 1 Discussion Post - Workflow Automation Insight [~20 minutes]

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

### Step 2 Peer reply [~10 minutes]
* Peer reply: 50–80 words. Either ask one specific clarifying question about your classmate's
assessment ('You scored the consequence severity at 3 - what specific reversal mechanism did you
assume that brought the score down from 5?') or offer an alternative assessment citing the course
framework.

| NOTE |
| :-- |
| A substantive peer reply names your classmate's specific workflow and references their scores — not just general agreement. |


| [Module 2](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-2:-Overview) |
| :-- |
| Module 2 begins with your top-ranked workflow from the Workflow Audit. You will build your first no-code automation pipeline using Openwork or n8n applied to that workflow. Ensure your Workflow Audit document is complete before starting — it is the anchor for all subsequent module projects. |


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



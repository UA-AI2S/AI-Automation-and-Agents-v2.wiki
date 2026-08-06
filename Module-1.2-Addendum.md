# A: Module 1.2 Reading Guides
## From Prompts to Pipelines: Thinking Like an Automation Designer

These reading guides are designed to accompany the assigned sources for each chapter of Module 1. Work through the guiding questions as you read — they focus your attention on the concepts the chapter lesson and quizzes will assess.

---

## Reading Guide 1 — Chapter 1: Redefining Intelligence — What AI Agents Actually Are

**Sources covered:**
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *The Knowledge Engineering Review, 10*(2), 115–152.
- LangChain Conceptual Guide: What are Agents?
- Video: "What are Agents?" — IBM Technology

**Estimated study time:** ~40 minutes (readings) + ~15 minutes (video)

**Chapter connection:** These three sources together bridge the foundational theoretical definition of an agent (Wooldridge & Jennings) with its contemporary engineering implementation (LangChain) and a practitioner-accessible overview (IBM video). Read them in the order listed: theory first, then practice.

---

### Overview

Wooldridge and Jennings (1995) is the canonical theoretical treatment of intelligent agents. Written before the modern deep-learning era, it nonetheless defines properties — autonomy, reactivity, pro-activeness, and social ability — that remain the standard analytical vocabulary for evaluating whether a system qualifies as a "true" agent. The LangChain Conceptual Guide operationalizes these properties for contemporary LLM-based agent systems, grounding them in the four-stage agent loop (perceive → plan → act → observe) that every automation framework in this course implements. The IBM Technology video serves as a visual synthesis of both sources, suitable for review after reading.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Intelligent agent** | A computer system capable of autonomous action in an environment to meet its design objectives (Wooldridge & Jennings, 1995) |
| **Autonomy** | The agent operates without continuous human direction, making decisions from its own internal state |
| **Reactivity** | The agent perceives its environment and responds to changes in a timely fashion — it is not executing a fixed script |
| **Pro-activeness** | The agent exhibits goal-directed behavior, taking initiative rather than merely reacting to stimuli |
| **Social ability** | The agent can interact with other agents and humans using defined communication protocols |
| **Agent loop** | The four-stage cycle: Perceive → Plan → Act → Observe, which underlies every automated agent system |
| **ReAct pattern** | Reasoning and Acting — a prompting pattern in which the agent alternates between Thought, Action, and Observation steps |
| **Tool** | An external capability (API, database query, file operation) that an agent can invoke during the Act stage |
| **Environment** | The external context an agent perceives and acts upon — includes files, databases, APIs, and other agents |
| **BDI model** | Beliefs–Desires–Intentions — a theoretical model for reasoning about agent internal states (Wooldridge & Jennings) |

---

### Guiding Questions

**Section A — Wooldridge & Jennings (1995)**

1. Wooldridge and Jennings distinguish between a "weak notion" and a "strong notion" of agency. What additional properties characterize the strong notion, and why does the course adopt the weak notion as its working definition?

2. The paper defines reactivity as responding to changes "in a timely fashion." Why is the phrase "in a timely fashion" analytically significant? What would distinguish a reactive agent from one that is simply reading from a static input?

3. Pro-activeness requires that the agent take initiative to meet its design objectives, not merely respond to stimuli. Identify one scenario in an organizational workflow where this distinction would matter practically.

4. Social ability is defined as the capacity to interact using "agent communication languages." Why does this property become especially important in multi-agent systems (a topic introduced in Module 4)?

5. The authors argue that the term "agent" is overloaded — applied to systems that do not meet all four weak-notion properties. Identify two examples of systems that are commonly called "agents" in commercial contexts but would fail Wooldridge and Jennings' weak-notion criteria.

**Section B — LangChain Conceptual Guide: What are Agents?**

6. The LangChain guide describes the agent loop as: Perceive → Plan → Act → Observe. Map each stage onto one of Wooldridge and Jennings' four agent properties. Where does the mapping break down or require nuance?

7. In the LangChain framework, what distinguishes a "tool call" from an ordinary function call in a conventional program? What property of the agent determines when and whether a tool is invoked?

8. The Conceptual Guide describes the LLM as the "reasoning engine" of the agent. What specific capability of the LLM enables the Plan stage of the loop? What does this imply about the role of prompt design in agent behavior?

9. The ReAct pattern structures agent reasoning as alternating Thought → Action → Observation cycles. What would happen if the Observation stage were omitted — that is, if the agent acted but received no feedback on the result?

**Section C — IBM Technology Video: "What are Agents?"**

10. After watching the video, identify one concept from Wooldridge & Jennings that the video explains accurately and one concept it simplifies in a way that could mislead a practitioner. Justify your assessment by citing the original paper.

11. The video distinguishes agents from chatbots and from APIs. Summarize the video's explanation of each distinction in one sentence each. Then evaluate: are these distinctions sufficient for a professional making architectural decisions, or do they omit critical nuance?

---

### Critical Thinking Prompts

- The agent loop (perceive → plan → act → observe) is structurally similar to the Plan-Do-Check-Act (PDCA) cycle used in organizational quality management. What does this structural parallel suggest about the generalizability of agent-based thinking beyond AI systems?

- A large language model without tool access cannot take actions in the world — it can only produce text. What does this imply about the relationship between LLMs and agents? Is a standalone LLM an agent by Wooldridge and Jennings' definition?

---

## Reading Guide 2 — Chapter 4: Workflow Thinking as a Professional Competency

> **Note on sequence:** Reading Guide 2 accompanies Chapter 4 content because its primary source — Wooldridge & Jennings (1995) — is shared with Chapter 1. Reading Guide 2 focuses on how that foundational theory connects to workflow decomposition and computational thinking, which are the analytical tools you will apply in the Workflow Audit Project.

**Sources covered:**
- Wing, J. M. (2006). Computational thinking. *Communications of the ACM, 49*(3), 33–35.
- Wooldridge, M., & Jennings, N. R. (1995). *(Re-read: Sections on agent environment and agent architecture)* — Reading 2

**Estimated study time:** ~20 minutes (Wing) + ~20 minutes (targeted Wooldridge & Jennings re-read)

**Chapter connection:** Wing's essay provides the intellectual foundation for why systematic workflow decomposition is a generalizable cognitive skill, not merely a software engineering technique. The targeted Wooldridge & Jennings re-read anchors the theoretical notion of agent environment to the practical concept of workflow trigger and output.

---

### Overview

Jeannette Wing's 2006 essay is one of the most cited papers in computing education, arguing that computational thinking — decomposing problems, recognizing patterns, and abstracting processes into clear specifications — is a fundamental intellectual skill applicable well beyond programming. The essay's central claim directly motivates the Workflow Decomposition Framework used in Module 1: if you can specify a workflow with sufficient precision that another agent (human or AI) could execute it without ambiguity, you have demonstrated computational thinking. The Wooldridge & Jennings re-read focuses on agent environment structure, which maps directly onto the "trigger" and "output" fields of the Workflow Mapping Template.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Computational thinking** | The thought processes involved in formulating problems and their solutions so that the solutions are representable in a form that can be effectively carried out by an information-processing agent (Wing, 2006) |
| **Decomposition** | Breaking a complex process into smaller, independently specifiable steps |
| **Abstraction** | Suppressing irrelevant detail to expose the essential structure of a problem |
| **Pattern recognition** | Identifying recurring structures across problem instances that can be generalized into reusable rules |
| **Trigger** | The event or condition that initiates a workflow — maps to the agent's initial Perceive stage |
| **Conditional branch** | A workflow step where the next action depends on the evaluation of a condition — maps to the Plan stage |
| **Blast radius** | The scope of downstream consequences if an automated step produces an incorrect output |
| **Rule-based specification** | A workflow step that can be executed by applying a deterministic rule consistently across all inputs |
| **Reversibility** | The degree to which the output of a workflow step can be undone or corrected after execution |
| **Automation potential** | A two-dimensional assessment of how fully a workflow can be automated given its rule-based specification score and consequence severity score |

---

### Guiding Questions

**Section A — Wing (2006): Computational Thinking**

1. Wing defines computational thinking as "the thought processes involved in formulating problems and their solutions so that the solutions are representable in a form that can be effectively carried out by an information-processing agent." Why is the phrase "information-processing agent" significant for this course? What does it imply about the relationship between workflow documentation and agent design?

2. Wing argues that computational thinking is "a fundamental skill for everyone, not just computer scientists." What specific habits of mind does she claim constitute computational thinking? Identify three of them and explain how each applies to the task of documenting a professional workflow.

3. Wing distinguishes abstraction — "the one skill that makes computer scientists tick" — from simplification. What is the difference? Give one example of inappropriate simplification in a workflow specification and one example of appropriate abstraction.

4. The essay was written in 2006, before modern LLMs. Which of Wing's claims about computational thinking appear most durable in an era where LLMs can generate code and automate reasoning tasks? Which claims require revision in light of current AI capabilities?

5. Wing states that computational thinking involves "thinking recursively." What would a recursive workflow structure look like, and what challenges would it pose for the Workflow Decomposition Framework used in Module 1?

**Section B — Wooldridge & Jennings (1995): Agent Environment (re-read)**

6. Wooldridge and Jennings classify agent environments along four dimensions: accessible vs. inaccessible, deterministic vs. non-deterministic, episodic vs. non-episodic, and static vs. dynamic. Map each dimension onto a property of a professional workflow. Which dimension most directly determines whether a workflow is rule-based in the Module 1 two-dimensional assessment?

7. The paper argues that the hardest environments for agents are those that are inaccessible, non-deterministic, non-episodic, and dynamic simultaneously. Identify one professional workflow that exhibits all four properties and explain why it would score low on the rule-based dimension of the two-dimensional assessment.

8. The "trigger" field of the Workflow Mapping Template corresponds to what Wooldridge and Jennings call the agent's initial perception of its environment. Why is it important to specify the trigger precisely rather than loosely? What happens to automation reliability if the trigger condition is ambiguous?

---

### Critical Thinking Prompts

- The Workflow Decomposition Framework requires that a workflow be specified so completely that "another person who has never done your job could follow your workflow map as a procedure and produce the same output without asking a single clarifying question." How does this requirement relate to Wing's concept of abstraction? What level of abstraction is too high, and what level is too low?

- Wing argues that computational thinking precedes and enables automation. If this is true, what does it imply about the order in which a professional should approach a new automation project? What should come before the first tool is touched?

---

## Reading Guide 3 — Chapter 3: AI Literacy as a New Professional Imperative

**Sources covered:**
- Ng, D. T. K., Leung, J. K. L., Chu, S. K. W., & Qiao, M. S. (2021). Conceptualizing AI literacy: An exploratory review. *Computers and Education: Artificial Intelligence, 2*, 100041.
- Long, D., & Magerko, B. (2020, April). What is AI literacy? Competencies and design considerations. *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems* (pp. 1–16).

**Estimated study time:** ~35 minutes (Ng et al.) + ~30 minutes (Long & Magerko)

**Chapter connection:** These two papers together construct the professional competency model that underlies this course's learning objectives. Ng et al. (2021) provides the four-pillar framework; Long and Magerko (2020) provides the 21-competency taxonomy. Both papers inform the course's argument that AI literacy is a multi-domain professional imperative, not a purely technical credential.

---

### Overview

Ng et al. (2021) conducted a systematic review of the AI literacy literature and synthesized a four-pillar model: (1) Know and understand AI, (2) Use and apply AI, (3) Evaluate and create AI, and (4) AI ethics. This hierarchical structure — from foundational knowledge to ethical practice — maps directly onto the five-module arc of this course. Long and Magerko (2020) complement this with twenty-one specific competencies organized into five families, grounded in empirical research and design practice. Together, these frameworks answer the question: what does it mean to be professionally literate in AI, as distinct from merely being able to use AI tools?

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **AI literacy** | A set of competencies that enables individuals to critically evaluate AI technologies, communicate and collaborate with AI, and use AI as a tool online, at home, and in the workplace (Long & Magerko, 2020) |
| **Four-pillar model** | Ng et al.'s framework: Know & Understand AI → Use & Apply AI → Evaluate & Create AI → AI Ethics |
| **Competency family** | Long & Magerko's grouping of related AI literacy competencies (What is AI?, How does AI work?, How is AI used?, How should AI be used?, How do I use AI?) |
| **Critical thinking about AI** | The capacity to evaluate AI systems' outputs, limitations, and societal impacts — not merely to operate them |
| **Algorithmic bias** | Systematic error in AI output that arises from biased training data, flawed design choices, or non-representative evaluation |
| **Explainability** | The degree to which an AI system's decisions can be understood and communicated to affected stakeholders |
| **Human-AI collaboration** | Working patterns in which human judgment and AI capabilities are deliberately combined to produce outcomes neither could achieve alone |
| **Data literacy** | The ability to read, work with, analyze, and communicate with data — a prerequisite competency for AI literacy |

---

### Guiding Questions

**Section A — Ng et al. (2021): Conceptualizing AI Literacy**

1. Ng et al. identify four pillars of AI literacy organized in a progression from foundational to advanced. Why does the "Know and Understand AI" pillar logically precede the "Use and Apply AI" pillar? What happens when practitioners skip the foundational pillar and go directly to tool use?

2. The fourth pillar — AI Ethics — is positioned at the top of the hierarchy rather than the bottom. Does this sequencing imply that ethics is addressed last in professional practice? How do the authors explain the relationship between technical literacy and ethical literacy?

3. Ng et al. distinguish AI literacy from digital literacy and data literacy, arguing that AI literacy requires domain-specific competencies not captured by existing frameworks. What specific properties of AI systems necessitate a distinct literacy framework?

4. The paper identifies educational contexts ranging from K-12 to professional and workplace learning. How does the appropriate emphasis among the four pillars shift across these contexts? Which pillars are most critical for graduate-level professional learners?

5. Ng et al. note that AI literacy research is still emerging and that the field lacks consensus on assessment instruments. What are the implications of this gap for a course that attempts to assess AI literacy competencies?

**Section B — Long & Magerko (2020): What is AI Literacy?**

6. Long and Magerko identify 21 AI literacy competencies organized into five families. Which competency family most directly maps onto what this course calls "workflow thinking"? Justify your answer by citing specific competencies.

7. The paper distinguishes between competencies that involve understanding AI (conceptual) and competencies that involve using AI (operational). Why does Long and Magerko argue that both are necessary for genuine literacy, rather than operational competency alone?

8. Long and Magerko include "Recognizing AI" as a core competency — the ability to identify when and how AI is embedded in systems encountered in daily life. Why is this competency professionally significant in contexts where AI is embedded in commercial products and enterprise software?

9. The paper was presented at CHI (Computer-Human Interaction conference), which foregrounds design considerations. How does Long and Magerko's design orientation shape their definition of AI literacy differently from a purely technical or purely policy-oriented perspective?

10. Both papers were published before the widespread public availability of large language model interfaces (2022–2023). Identify two competencies from Long and Magerko's framework that have become significantly more important since then, and explain why.

---

### Critical Thinking Prompts

- Long and Magerko argue that AI literacy includes "the ability to communicate and collaborate effectively with AI." In what ways does this competency differ from traditional human-computer interaction skills? What new cognitive demands does it place on the professional user?

- Ng et al.'s four-pillar model implies a developmental progression. Based on the Module 1 learning objectives, where in that progression does this course primarily position students who are beginning Module 1?

---

## Reading Guide 4 — Chapter 2: The Automation Ecosystem — Three Paradigms, One Spectrum

> **Note on sequence:** Reading Guide 4 accompanies Chapter 2 because Reading 4 (Automation Landscape Overview) is the primary source for this chapter. The AI literacy papers (Long & Magerko; Ng et al.) appear in the Chapter 2 resource list as contextual background for evaluating paradigm choices; they are covered in depth in Reading Guide 3.

**Sources covered:**
- Reading 4: Automation Landscape Overview *(internal course reading)*
- Long, D., & Magerko, B. (2020) and Ng et al. (2021) *(as contextual framework for paradigm evaluation — see Reading Guide 3 for full treatment)*

**Estimated study time:** ~30 minutes (Automation Landscape Overview) + ~10 minutes (review of AI literacy frameworks as evaluative lens)

**Chapter connection:** This reading establishes the structural vocabulary for the automation paradigm taxonomy that you will apply throughout the course — particularly in the Workflow Audit Project's paradigm selection step.

---

### Overview

The Automation Landscape Overview maps three paradigms — no-code, low-code, and code-first — across six comparison dimensions: technical skill requirement, system flexibility, development speed, cost at scale, data governance risk, and maintenance burden. Understanding where each paradigm sits on these dimensions, and why, is the analytical foundation for justified paradigm selection. A key course argument is that paradigm selection is a professional judgment call driven by workflow properties, not a personal preference.

The AI literacy frameworks (Long & Magerko; Ng et al.) provide the evaluative meta-lens: a professionally literate practitioner can assess the trade-offs of each paradigm relative to the workflow, the team, and the organizational context — not merely operate within one paradigm.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **No-code** | Automation platforms using visual drag-and-drop interfaces requiring minimal technical skill; high accessibility, limited flexibility (e.g., n8n visual builder, Claude Cowork) |
| **Low-code** | Frameworks blending pre-built components with custom code; require moderate technical skill; significantly more flexible for multi-agent orchestration (e.g., LangChain, CrewAI) |
| **Code-first** | Fully programmatic automation built from custom Python or other languages; maximum flexibility and data governance; highest technical skill requirement (e.g., Claude Code, custom Python agents) |
| **Data governance** | The policies, controls, and accountability structures governing how data is stored, accessed, transmitted, and used within an automation system |
| **Vendor lock-in** | Dependency on a proprietary platform's architecture, data formats, or APIs that constrains migration to alternative tools |
| **Scalability** | A system's capacity to handle increasing task volume without proportional increases in cost or engineering effort |
| **Orchestration** | Coordinating multiple agents, tools, or workflow steps to execute a complex process — the domain of low-code and code-first frameworks |
| **Self-hosted** | Deploying an automation tool on infrastructure controlled by the organization, eliminating third-party data transmission |
| **Paradigm selection criteria** | The workflow and organizational properties that justify choosing one automation paradigm over another |

---

### Guiding Questions

**Section A — Automation Landscape Overview**

1. The reading presents the three paradigms as positions on a single spectrum defined by two axes: required technical skill and system flexibility. Why are these two axes correlated rather than independent? Identify one scenario in which a team might need high flexibility but also has low technical skill — how should a practitioner handle this constraint?

2. Data governance is described as the most commonly underweighted factor in paradigm selection. Why does no-code automation introduce higher data governance risk than code-first automation, even when both accomplish the same workflow outcome?

3. The reading argues that no-code is not inferior to code-first — each is appropriate in different contexts. Construct one concrete example where a no-code solution is strictly preferable to a code-first solution, and justify your reasoning using at least two paradigm comparison dimensions.

4. Low-code frameworks such as LangChain and CrewAI are described as providing "better data governance by allowing organizations to self-host or integrate local models." What specific organizational conditions must be met for self-hosting to be a realistic option?

5. The reading distinguishes between the visual abstraction layer of n8n and the programmatic abstraction layer of LangChain. What does each abstraction layer make easy, and what does each abstraction layer make difficult or impossible?

6. Cost at scale is listed as a paradigm comparison dimension. Explain why task-based cloud pricing models (typical of no-code platforms) become economically unfavorable at high workflow execution volumes, and at what point low-code or code-first approaches become cost-superior.

**Section B — AI Literacy as a Lens for Paradigm Evaluation**

7. Using Long and Magerko's (2020) competency framework as a lens: which AI literacy competencies are most critical for a practitioner who must select between automation paradigms for an organizational workflow? Name at least two specific competencies and explain their relevance.

8. Ng et al.'s (2021) four-pillar model places "Evaluate and Create AI" above "Use and Apply AI." How does this hierarchy apply to paradigm selection — in what sense is selecting a paradigm an evaluative act rather than merely an operational one?

---

### Critical Thinking Prompts

- The no-code/low-code/code-first taxonomy implies that technical skill level is the primary differentiator. Is this the most important differentiator from a professional practice standpoint, or would a different primary axis (e.g., organizational risk tolerance, team size, workflow change frequency) produce a more useful taxonomy?

- An organization's automation tooling choices tend to persist longer than expected because of migration costs, team familiarity, and technical debt. What does this imply about the professional responsibility of the practitioner who makes the initial paradigm selection recommendation?

---

## Reading Guide 5 — Chapter 5: Responsible AI — From Principle to Practice, Starting Now

**Sources covered:**
- National Institute of Standards and Technology. (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1.
- Floridi, L., Cowls, J., Beltrametti, M., Chatila, R., et al. (2018). AI4People — An ethical framework for a good AI society: Opportunities, risks, principles, and recommendations. *Minds and Machines, 28*(4), 689–707.

**Estimated study time:** ~40 minutes (NIST AI RMF — selected sections) + ~30 minutes (Floridi et al.)

**Chapter connection:** These two sources provide the formal governance vocabulary and ethical principles that frame every subsequent design decision in the course. The NIST AI RMF is a practice-oriented risk management tool; Floridi et al. is the philosophical foundation from which those practices derive. Read the NIST document by focusing on the four core functions (Govern, Map, Measure, Manage) and the Map function in detail; read Floridi et al. in full.

---

### Overview

The NIST AI Risk Management Framework (AI RMF 1.0) is the current U.S. federal standard for trustworthy AI system development and deployment. It defines four core organizational functions — Govern, Map, Measure, Manage — and seven trustworthy AI characteristics. The Map function, which this module's Workflow Audit Project directly enacts, involves identifying the context, risks, and affected stakeholders of an AI system before deployment.

Floridi et al.'s AI4People framework synthesizes ethical AI principles from major international policy documents into five actionable principles: beneficence, non-maleficence, autonomy, justice, and explicability. These are not aspirational values but design constraints that translate into specific architectural and governance decisions.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **AI RMF** | NIST Artificial Intelligence Risk Management Framework — a voluntary framework for managing AI-related risks across the system lifecycle |
| **Govern** | The NIST AI RMF function that establishes organizational policies, accountability structures, and culture for AI risk management |
| **Map** | The NIST AI RMF function that identifies the AI system's context, risks, stakeholders, and potential impacts before deployment |
| **Measure** | The NIST AI RMF function that analyzes and assesses identified risks using quantitative and qualitative methods |
| **Manage** | The NIST AI RMF function that implements risk treatment plans, monitors outcomes, and responds to emerging risks |
| **Trustworthy AI** | NIST's seven characteristics: accountable, explainable, interpretable, privacy-enhanced, reliable, safe, and fair |
| **Beneficence** | AI should benefit people and society (Floridi et al.) |
| **Non-maleficence** | AI should not harm people — "do not harm" as a design constraint (Floridi et al.) |
| **Autonomy** | AI should preserve and enhance human agency, not diminish it (Floridi et al.) |
| **Justice** | AI's benefits and risks should be equitably distributed across populations (Floridi et al.) |
| **Explicability** | AI decisions should be intelligible to affected parties — encompasses both interpretability and accountability (Floridi et al.) |
| **Human-in-the-loop** | A design pattern in which a human reviews or approves an agent's proposed action before it is executed |
| **Accountability** | The organizational and legal responsibility for an AI system's actions and outcomes |

---

### Guiding Questions

**Section A — NIST AI RMF 1.0 (2023)**

1. The NIST AI RMF distinguishes between four core functions: Govern, Map, Measure, Manage. These are presented as complementary and iterative, not sequential stages. What does this non-sequential structure imply about how organizations should integrate AI risk management into existing workflows?

2. The Map function requires practitioners to identify "the context in which an AI system will operate, the risks it poses, and the stakeholders it affects." How does the Module 1 Workflow Audit Project enact the Map function? Be specific about which workflow audit fields correspond to Map activities.

3. The NIST AI RMF lists seven characteristics of trustworthy AI. Select three of these characteristics and explain how each translates into a specific design decision for an automated workflow (e.g., what would "reliable" require of a workflow that sends invoices to vendors?).

4. The framework is described as voluntary for most organizations. What are the practical incentives for organizations to adopt a voluntary standard, and what are the risks of non-adoption specifically in the context of deploying AI agents in business processes?

5. The NIST AI RMF was released in January 2023. Given the pace of AI development, what specific aspects of the framework do you anticipate will require the most significant revision in the next five years?

**Section B — Floridi et al. (2018): AI4People**

6. Floridi et al. synthesize five ethical principles for AI. Identify the specific policy documents and ethical traditions they draw on for each principle. Why is grounding the principles in existing ethical frameworks — rather than treating AI ethics as entirely novel — methodologically significant?

7. The principle of non-maleficence ("do not harm") is relatively straightforward in human ethics but is complicated in AI systems by the problem of distributed causality. Explain this complication: if an AI agent makes an error that harms a user, what is the distribution of moral responsibility among the developer, the deploying organization, and the AI system itself?

8. The principle of autonomy in AI4People refers to preserving human autonomy — not the autonomy of the AI system. How does this distinguish AI4People's use of "autonomy" from Wooldridge and Jennings' use of the same term? Why might this terminological overlap cause confusion in professional practice?

9. Floridi et al. argue that explicability — the capacity for AI decisions to be explained to affected parties — is a "meta-principle" that enables the other four principles. Why? What specifically becomes impossible if an AI system's decisions cannot be explained?

10. The paper was published in 2018. The AI4People project involved consultation across civil society, industry, and government. Evaluate the principle of justice as defined by Floridi et al. in light of AI developments since 2018 (e.g., large language models, automated hiring tools, predictive policing). Has the principle proven durable? What would need to be added?

---

### Critical Thinking Prompts

- The course's foundational ethical principle is: "The AI did it is never a complete ethical or legal answer." Map this principle onto Floridi et al.'s five principles. Which principle most directly grounds this claim? Which of the NIST AI RMF's four functions most directly implements it?

- In the two-dimensional automation assessment introduced in Chapter 4, Dimension 2 (consequence severity) functions as a risk management instrument. How does this dimension operationalize the principle of non-maleficence? Is it sufficient as an ethical instrument, or does it require supplementation by the other four AI4People principles?

****
****

# B. Module 1.2 Chapter Quizzes
## From Prompts to Pipelines: Thinking Like an Automation Designer

These quizzes are self-evaluating. For each question, select your answer, then read the feedback section immediately below. Feedback is provided for every option — including why incorrect options are wrong — so you can diagnose your reasoning, not just check your answer.

Each quiz has **5 questions**. Two attempts are permitted; your best score is retained.

---

## Chapter 1 Quiz — Redefining Intelligence: What AI Agents Actually Are

*Based on Reading Guide 1: Wooldridge & Jennings (1995), LangChain Conceptual Guide, IBM Technology Video*

---

**Question 1.** Wooldridge and Jennings (1995) define four properties that constitute a "weakly" intelligent agent. Which property is violated by a traditional rule-based automation script that executes a fixed sequence of steps in response to a scheduled trigger?

A. Social ability — the script cannot interact with other agents using communication protocols.

B. Reactivity — the script does not respond to changes in its environment; it executes the same fixed sequence regardless of environmental state.

C. Pro-activeness — the script is triggered externally and therefore cannot take initiative toward its own design objectives.

D. Autonomy — the script requires continuous human scheduling to operate and cannot act independently.

> **Correct Answer: B**
>
> ✅ **B is correct.** A rule-based script follows a predetermined sequence and does not sense or respond to changes in environmental conditions — it executes the same steps whether or not the environment has changed relevantly. Wooldridge and Jennings define reactivity as the capacity to perceive the environment and respond to changes "in a timely fashion." A script that ignores environmental state violates this property, regardless of how sophisticated its fixed logic is.
>
> ❌ **A is incorrect.** Social ability concerns the capacity to communicate with other agents using agent communication languages — a property relevant to multi-agent systems. A script's failure to exhibit social ability is a genuine limitation, but it is not the property most directly violated by the description "fixed sequence of steps." Many legitimate agents also lack social ability in the technical sense.
>
> ❌ **C is partially correct but imprecise.** Pro-activeness involves goal-directed initiative, and a script does not exhibit it in the full sense. However, the more precise violation in the description is reactivity: the script does not respond to environmental changes, period. A script could theoretically be triggered by an environmental event (making it superficially reactive) while still following a fixed sequence once triggered. The question specifies a "fixed sequence regardless of state," which targets reactivity directly.
>
> ❌ **D is incorrect as the best answer.** Autonomy refers to operating without continuous human direction during execution — not merely without a human scheduling trigger. Many scripts run without human intervention once initiated. The scheduling mechanism does not itself violate autonomy; the fixed, environment-ignoring execution sequence is the more salient failure point.

---

**Question 2.** In the LangChain Conceptual Guide's four-stage agent loop, what is the primary function of the **Observe** stage?

A. To evaluate whether the agent's overall goal has been achieved and terminate the loop if so.

B. To update the agent's context window with the result of the previous action, enabling the agent to plan the next step with current information.

C. To log the agent's actions to an external audit trail for compliance and monitoring purposes.

D. To retrieve relevant background information from the agent's memory store before the next Plan stage.

> **Correct Answer: B**
>
> ✅ **B is correct.** The Observe stage feeds the result of the completed tool call or action back into the agent's context window. This updated context is what the LLM uses as input to the next Plan stage. Without Observation, the agent would plan each successive step using only its original context — it would be blind to what its prior actions actually produced, making multi-step task completion unreliable. The loop's effectiveness depends entirely on this feedback mechanism.
>
> ❌ **A is partially true but incomplete as the primary function.** Termination evaluation does occur during or after Observation — the agent determines whether the goal is met. But the primary mechanical function of the Observe stage is the context update (B), from which goal-completion evaluation derives. Describing Observation as primarily a termination check misses the broader role it plays in every iteration, not just the final one.
>
> ❌ **C is incorrect.** Audit logging is an infrastructure concern in production deployment, not a function of the Observe stage in the conceptual agent loop. The LangChain guide does not define Observe as a logging step. Logging may be implemented alongside Observation but is architecturally distinct.
>
> ❌ **D is incorrect.** Memory retrieval is architecturally associated with the Perceive stage (gathering initial context) or may occur during the Plan stage when the agent queries its memory store. The Observe stage specifically handles the return value of the action just executed — it is forward-feeding into the next cycle, not backward-looking into long-term memory.

---

**Question 3.** A product team describes their new software as an "AI agent" because it uses a large language model to answer customer service questions in a chat window. Applying Wooldridge and Jennings' framework, which statement best characterizes this system?

A. It qualifies as a full agent because it uses an LLM, which satisfies the autonomy and reactivity properties by design.

B. It likely fails the pro-activeness property: without a mechanism to initiate actions toward goals, it functions as a reactive chatbot that responds to prompts rather than pursuing objectives.

C. It qualifies as an agent if and only if it can escalate a case to a human supervisor, because that demonstrates social ability.

D. The question cannot be answered without knowing whether the LLM was fine-tuned on domain-specific data.

> **Correct Answer: B**
>
> ✅ **B is correct.** A chat interface that generates responses to user prompts satisfies reactivity (it responds to input) but does not exhibit pro-activeness — it takes no goal-directed initiative without a user prompt. It also likely lacks meaningful autonomy if it cannot take actions in the world beyond generating text. This system is accurately described as a chatbot, not an agent in the Wooldridge and Jennings sense. The commercial use of "AI agent" in product marketing is precisely the terminological overloading the authors warn against.
>
> ❌ **A is incorrect.** Using an LLM does not automatically satisfy any of the four agent properties. The LLM is a component; whether the system built around it satisfies autonomy, reactivity, pro-activeness, and social ability depends on the system's architecture, not the model it incorporates. Many LLM-based chatbots are not agents.
>
> ❌ **C is incorrect.** Social ability in the Wooldridge and Jennings framework refers to communication using defined agent communication languages in multi-agent contexts — not to the common-language notion of "social" behavior. The ability to escalate to a human might satisfy a practical requirement, but it does not constitute social ability in the technical sense, and social ability alone would not make the system a full agent.
>
> ❌ **D is incorrect.** Fine-tuning concerns the quality of the LLM's outputs, not the architectural properties that determine agent status. Whether the model is fine-tuned has no bearing on whether the surrounding system exhibits autonomy, reactivity, pro-activeness, or social ability.

---

**Question 4.** The ReAct (Reasoning and Acting) pattern structures agent reasoning as alternating Thought → Action → Observation cycles. What cognitive function does the **Thought** step perform that is not performed by a conventional function call in a deterministic program?

A. It converts natural language input into structured API parameters.

B. It selects which tool to invoke and generates the rationale for that selection based on the current context, enabling flexible, context-sensitive control flow.

C. It verifies that the previous action completed without error before proceeding to the next step.

D. It retrieves relevant examples from the agent's few-shot example library to improve output quality.

> **Correct Answer: B**
>
> ✅ **B is correct.** In a deterministic program, the control flow (which function to call next) is specified statically by the programmer. In ReAct, the Thought step uses the LLM to reason about the current situation — including the goal, prior observations, and available tools — and dynamically select the most appropriate next action. This is qualitatively different from a function call: the control flow is generated at runtime by the model's reasoning, not pre-specified by code. This is what enables agents to handle novel situations that the programmer did not anticipate.
>
> ❌ **A is incorrect.** Converting natural language to structured parameters is part of how the agent invokes a tool (a parsing or templating function), not what the Thought step does. Parameter extraction may occur as part of the Action step, but the Thought step's function is reasoning about what action to take, not formatting that action's inputs.
>
> ❌ **C is incorrect.** Error verification is a function of the Observation step — the agent reads the result of the action (including error signals) and incorporates that into its context. The Thought step precedes the action and cannot verify an action that has not yet occurred.
>
> ❌ **D is incorrect.** Few-shot example retrieval is an optional technique for improving LLM performance but is not what defines or characterizes the Thought step in the ReAct pattern. The Thought step can operate with or without retrieved examples; its defining feature is dynamic reasoning about the current context to select the next action.

---

**Question 5.** A colleague argues: "We should use an AI agent for this workflow because agents are always more powerful than scripts." Which response best applies Wooldridge and Jennings' framework to evaluate this claim?

A. The colleague is correct: agents are definitionally more capable than scripts because they can use tools, while scripts cannot.

B. The claim is false: scripts are always preferable because they are deterministic and auditable, whereas agents introduce unpredictable behavior.

C. The claim is imprecise: "more powerful" depends on the workflow's environmental properties. For deterministic, fully rule-specifiable workflows, a script may be preferable; for dynamic, partially observable environments, an agent architecture is more appropriate.

D. The claim is correct only if the agent uses a large language model with at least 70 billion parameters, which is the threshold at which reasoning capability surpasses scripted logic.

> **Correct Answer: C**
>
> ✅ **C is correct.** Wooldridge and Jennings' framework implies that agent properties — especially reactivity and pro-activeness — are most valuable in environments that are dynamic, partially observable, and non-deterministic. For workflows that are fully deterministic and can be completely specified in advance, a script is often more appropriate: it is predictable, auditable, and carries no additional overhead. This maps directly onto the Module 1 Workflow Decomposition Framework's distinction between rule-based and non-rule-based workflows. The choice between agent and script is a professional judgment, not a categorical hierarchy.
>
> ❌ **A is incorrect.** The ability to call tools is an architectural feature, not a guarantee of superiority. Scripts can also call APIs and external services. The relevant distinction is whether the system responds to environmental changes and takes goal-directed initiative — not merely whether it can invoke external functions.
>
> ❌ **B is incorrect.** This is an overcorrection. Agents are the appropriate architecture for a wide class of professionally important workflows — particularly those involving unstructured input, dynamic conditions, or multi-step reasoning that cannot be fully pre-specified. Dismissing agents in favor of scripts in all cases ignores the substantial class of problems for which scripted automation is inadequate.
>
> ❌ **D is incorrect.** Parameter count is a proxy for model capability, not a meaningful threshold for determining when an agent architecture supersedes scripted logic. The choice of agent vs. script is determined by workflow properties (observability, determinism, goal complexity), not by the size of the underlying model. This option conflates model capability with architectural design choice.

---

## Chapter 2 Quiz — The Automation Ecosystem: Three Paradigms, One Spectrum

*Based on Reading Guide 4: Automation Landscape Overview*

---

**Question 1.** An organization needs to automate a workflow in which invoice PDFs received by email are parsed, key fields are extracted, a payment authorization status is checked against an internal database, and an approval or rejection notification is sent to the submitting vendor. Which statement best justifies selecting a **low-code** framework over a no-code platform for this workflow?

A. Low-code is always more appropriate for financial workflows because financial data is too sensitive for no-code platforms.

B. The workflow requires orchestrating multiple heterogeneous systems (email, PDF parsing, internal database, notification) and conditional routing logic that exceeds what most no-code visual builders support without custom scripting.

C. Low-code frameworks cost less per execution than no-code platforms, making them economically superior for any workflow that runs more than once per day.

D. No-code platforms cannot connect to internal databases, so any workflow requiring a database lookup requires a low-code or code-first approach.

> **Correct Answer: B**
>
> ✅ **B is correct.** Low-code frameworks are appropriate when a workflow requires orchestrating multiple heterogeneous systems and applying conditional logic that cannot be expressed within the constraint model of a visual no-code builder. The invoice workflow described involves: parsing unstructured PDF content (non-trivial data extraction), querying an internal database (requiring custom API integration or direct DB connection), and routing output conditionally. These requirements push beyond what most no-code tools handle reliably without workarounds. B correctly uses workflow properties — not categorical preferences — to justify the paradigm selection.
>
> ❌ **A is incorrect.** Financial sensitivity is a data governance concern, not a paradigm selection criterion in isolation. Data governance issues affect all three paradigms differently (no-code introduces vendor server transmission risk; self-hosted low-code eliminates it), but this concern does not categorically exclude no-code — self-hosted n8n, for example, may satisfy data governance requirements for financial workflows. The paradigm choice should be grounded in the specific data handling architecture, not a blanket rule.
>
> ❌ **C is incorrect.** Cost at scale is a legitimate paradigm comparison dimension, but the breakeven point depends on execution volume, platform pricing, and maintenance costs. "More than once per day" is not a meaningful threshold. Cost is one factor in a multi-criteria paradigm selection decision, not a decision rule by itself.
>
> ❌ **D is incorrect.** Many no-code platforms do support database integrations through native connectors (e.g., n8n has PostgreSQL, MySQL, and MongoDB nodes). The limitation is not categorical exclusion from database connectivity but rather the complexity of the conditional logic and heterogeneity of the system landscape, which is captured by option B.

---

**Question 2.** A data science team at a mid-sized enterprise builds a no-code workflow using a third-party cloud automation platform to route weekly performance report data from their analytics tool to a shared Slack channel. The security team later raises a compliance concern. What is the most likely source of that concern?

A. No-code platforms use visual builders that are not compatible with enterprise security standards.

B. The performance report data is routed through the automation vendor's cloud servers, potentially outside the organization's data processing agreements and regulatory jurisdiction.

C. Slack is an external communication platform that violates internal data residency requirements.

D. No-code workflows cannot be audited, which violates most enterprise compliance frameworks.

> **Correct Answer: B**
>
> ✅ **B is correct.** The primary data governance risk of cloud-hosted no-code platforms is that organizational data — including potentially sensitive performance metrics — is transmitted to and processed on the vendor's servers. Unless a Data Processing Agreement (DPA) is in place and the vendor's server locations comply with applicable data residency regulations (e.g., GDPR, HIPAA, SOC 2), this transmission may constitute a compliance violation. This is the most commonly underweighted factor in paradigm selection, as the Automation Landscape Overview explicitly notes.
>
> ❌ **A is incorrect.** Visual builders are interface design choices, not a security vulnerability in themselves. Enterprise-grade no-code platforms are widely used in regulated industries and are compatible with security standards — the concern is data handling, not the interface paradigm.
>
> ❌ **C is incorrect** as the primary concern. While Slack data residency may itself be a concern in some regulated environments, the question specifies that the security team is raising a concern about the automation workflow, not the Slack destination. The critical compliance issue is the intermediate routing through the third-party automation vendor's servers, not the final destination.
>
> ❌ **D is incorrect.** No-code workflows can be audited — most enterprise no-code platforms provide execution logs. The auditability gap is a relative concern compared to code-first approaches (where every decision is in version-controlled code), but it is not a categorical audit impossibility. The more pressing compliance issue is data transmission, not auditability.

---

**Question 3.** The Automation Landscape Overview states that "the paradigms are not hierarchically ranked." What is the most rigorous professional interpretation of this claim?

A. The three paradigms are equivalent in capability, so practitioners should choose based solely on personal preference.

B. Paradigm selection should be determined by matching the workflow's technical requirements, organizational context, and data governance constraints to the paradigm's comparison profile — not by treating code-first as the "gold standard."

C. No-code tools have become as capable as code-first approaches due to recent platform improvements, eliminating the historical capability gap.

D. Organizations should maintain proficiency in all three paradigms simultaneously to remain flexible, regardless of the specific requirements of any given workflow.

> **Correct Answer: B**
>
> ✅ **B is correct.** The claim that paradigms are not hierarchically ranked means that professional judgment — informed by workflow properties, team capabilities, and organizational context — determines the appropriate paradigm. A seasoned AI engineer who selects a no-code tool for a repetitive, low-complexity administrative workflow is not compromising quality; they are demonstrating appropriate tool selection. The reverse is equally true: deploying a code-first custom agent for a simple notification workflow that n8n would handle reliably is engineering overreach. The paradigm taxonomy is a decision framework, not a capability hierarchy.
>
> ❌ **A is incorrect.** The claim does not mean the paradigms are equivalent in capability — they clearly differ across the six comparison dimensions. "Not hierarchically ranked" refers to the absence of a universal superiority ordering, not to the absence of meaningful capability differences. Personal preference is an inappropriate primary selection criterion.
>
> ❌ **C is incorrect.** Recent platform improvements in no-code tools have expanded their capabilities, but the structural trade-offs described in the overview remain: no-code tools still sacrifice flexibility for accessibility, still carry higher data governance risk in cloud-hosted deployments, and still become cost-inefficient at high execution volumes relative to code-first alternatives. The capability gap has narrowed in some dimensions but has not been eliminated.
>
> ❌ **D is incorrect.** Organizational capability investment is a relevant workforce development consideration, but it does not follow from the "not hierarchically ranked" claim. The point of the claim is about selection criteria for specific workflows, not about team capability breadth. Additionally, maintaining proficiency in all paradigms simultaneously is a resource-intensive aspiration that most organizations calibrate based on their actual workflow portfolio.

---

**Question 4.** An independent researcher with strong Python skills wants to build an automated literature review workflow that fetches papers from multiple academic APIs, extracts key concepts using an LLM, and writes structured summaries to a local database. Which paradigm is most appropriate, and why?

A. No-code, because the researcher does not need the full flexibility of code-first for what is essentially a data pipeline.

B. Low-code (e.g., LangChain), because it provides LLM integration abstractions while allowing custom Python for the API calls and database writes, matching the researcher's skill level and workflow complexity.

C. Code-first (custom Python agents), because data governance requires that all data remain local, which eliminates cloud-hosted no-code options, and the multi-API orchestration exceeds what low-code frameworks support.

D. No-code (n8n), because the researcher can use n8n's HTTP Request node to call any academic API without writing Python.

> **Correct Answer: B**
>
> ✅ **B is correct.** Low-code frameworks like LangChain are specifically designed for workflows that combine LLM reasoning with tool integration (API calls, database operations) and require moderate to complex orchestration. The researcher's Python proficiency means the low-code barrier is manageable, and the workflow — multi-API retrieval, LLM extraction, structured output — is a canonical LLM-agent orchestration task. LangChain provides purpose-built abstractions (tool decorators, chain composition, LLM bindings) that reduce engineering effort compared to building from scratch in pure Python while retaining full control over data handling.
>
> ❌ **A is incorrect.** A no-code platform would likely struggle with the multi-API orchestration, custom LLM prompt engineering, and structured database writes required here. Additionally, cloud-hosted no-code platforms introduce data governance risk for academic data that may be unpublished or proprietary. The researcher's Python skills make low-code or code-first viable and preferable.
>
> ❌ **C is incorrect as the best answer.** Data governance (local data requirement) is a valid concern, but it does not categorically require code-first — low-code frameworks like LangChain can be run entirely locally (with Ollama for the LLM, for instance). The claim that "multi-API orchestration exceeds what low-code frameworks support" is factually incorrect: multi-API orchestration is precisely what LangChain and similar frameworks are designed for. Code-first is a valid option but not required given the available low-code alternatives.
>
> ❌ **D is incorrect.** While n8n's HTTP Request node can call any API, building LLM-extraction logic with structured prompt management, dynamic concept extraction, and conditional output routing within n8n's visual builder would require extensive workarounds. For a researcher with strong Python skills, this approach sacrifices capability without gaining accessibility — the primary benefit of no-code.

---

**Question 5.** According to the Automation Landscape Overview, what is the primary technical reason that code-first automation provides "absolute data governance" in a way that no-code platforms cannot guarantee?

A. Code-first automation uses encryption algorithms that no-code platforms do not support.

B. Code-first automation can be deployed on private infrastructure with local models, ensuring that data never leaves the organization's controlled environment.

C. Code-first automation is subject to stricter regulatory oversight, which forces developers to implement data governance controls.

D. Code-first automation produces human-readable code that can be independently audited, whereas no-code platform logic is proprietary and cannot be inspected.

> **Correct Answer: B**
>
> ✅ **B is correct.** The data governance advantage of code-first automation is architectural: the entire system — including the AI model, the orchestration logic, and the data processing — can be deployed on the organization's private infrastructure. When a local open-weight model (e.g., via Ollama) handles LLM inference and all computation runs on privately controlled servers, data never transits to third-party vendor systems. This is categorically different from a cloud-hosted no-code platform, where the vendor processes the data by design. No encryption scheme can eliminate the governance risk of third-party data processing, because the third party possesses the decrypted data during processing.
>
> ❌ **A is incorrect.** Encryption is a data protection technique available to all paradigms, not a code-first exclusive. Cloud-hosted no-code platforms also use TLS encryption in transit and encryption at rest. The governance issue is not about encryption but about who controls the computational environment where data is processed.
>
> ❌ **C is incorrect.** Code-first automation is not subject to categorically different regulatory oversight than no-code automation. Regulatory requirements apply to the data and the business process, not the tooling paradigm. If anything, the regulatory burden of demonstrating compliance may be higher for code-first because the organization owns the full system and cannot rely on vendor compliance certifications.
>
> ❌ **D is partially true but not the primary reason for "absolute data governance."** Auditability through human-readable code is a genuine advantage of code-first automation for compliance purposes, but it addresses transparency, not data residency. An auditable system can still transmit data to third-party servers. The governance advantage identified in the Automation Landscape Overview is specifically about data residency and computational control, not code readability.

---

## Chapter 3 Quiz — AI Literacy as a New Professional Imperative

*Based on Reading Guide 3: Ng et al. (2021) and Long & Magerko (2020)*

---

**Question 1.** Ng et al.'s (2021) four-pillar AI literacy model places "Know and Understand AI" as the foundational pillar. Which statement best explains why this ordering is not merely pedagogical convenience but reflects a structural dependency?

A. Students must pass a knowledge test before being permitted access to AI tools, which requires foundational knowledge to precede applied skills.

B. Evaluating and creating AI systems presupposes the ability to use and apply them, which in turn presupposes conceptual knowledge of what AI is and how it functions — each pillar depends on the prior one being in place.

C. Foundational knowledge is quickest to teach, so it is placed first to build early learner confidence before introducing more challenging applied skills.

D. Regulatory compliance requirements mandate that practitioners demonstrate conceptual AI knowledge before deploying AI systems in organizational contexts.

> **Correct Answer: B**
>
> ✅ **B is correct.** Ng et al.'s sequencing reflects a genuine epistemic dependency: you cannot reliably evaluate or critique an AI system if you have no understanding of how it works; you cannot use an AI tool appropriately if you do not understand what it is capable of and where it fails. The hierarchy is not an arbitrary pedagogical sequence but a dependency structure — the higher pillars presuppose the lower ones. This is why practitioners who skip foundational understanding and go directly to tool use often exhibit characteristic failure patterns: they over-trust outputs, fail to recognize errors, and cannot adapt when tools behave unexpectedly.
>
> ❌ **A is incorrect.** Ng et al.'s framework is an analytical model of AI literacy competencies, not a gatekeeping policy. The paper does not recommend barring learners from tools until they pass knowledge assessments; it describes the competency dependencies that educators and practitioners should recognize in designing instruction and professional development.
>
> ❌ **C is incorrect.** Ease of teaching is not the organizational principle behind Ng et al.'s hierarchy. Foundational knowledge (the AI landscape, how models are trained, what ML algorithms do) is not necessarily easier to teach than applied skills — in some contexts, hands-on tool use is more accessible as a starting point. The sequencing reflects competency dependencies, not instructional difficulty.
>
> ❌ **D is incorrect.** Regulatory compliance requirements for AI practitioners vary widely by jurisdiction, industry, and application domain. Ng et al. do not ground their framework in regulatory mandates; they ground it in a systematic literature review of what competencies practitioners actually need to engage with AI effectively and responsibly.

---

**Question 2.** Long and Magerko (2020) identify "Recognizing AI" as a core AI literacy competency. In a graduate professional context, what is the primary professional significance of this competency?

A. It enables practitioners to identify AI-generated content in research publications, protecting academic integrity.

B. It enables practitioners to make informed decisions about data handling, accountability, and oversight in systems where AI components may not be visible or explicitly disclosed.

C. It enables practitioners to distinguish AI systems from human workers in automated customer service contexts, satisfying disclosure requirements.

D. It enables practitioners to avoid using AI tools that have not been certified by institutional review processes.

> **Correct Answer: B**
>
> ✅ **B is correct.** In professional contexts, AI is frequently embedded in enterprise software, productivity tools, and analytical platforms without explicit disclosure. A practitioner who cannot recognize when AI is making decisions — about credit risk, content moderation, scheduling, or resource allocation — cannot exercise appropriate oversight, assign accountability, or assess the reliability of system outputs. Long and Magerko's "Recognizing AI" competency is professionally significant precisely because AI is pervasive but often invisible, and the consequences of treating AI-generated outputs as if they were rule-based or human-generated outputs can be severe.
>
> ❌ **A is incorrect.** Identifying AI-generated content in publications is a specific application of the competency, not its primary professional significance at the graduate level. Academic integrity applications are real but narrow relative to the systemic organizational significance of recognizing AI decision-making in enterprise and professional contexts.
>
> ❌ **C is incorrect.** Disclosure requirements in customer service are a specific regulatory context (primarily consumer protection regulation). The competency has far broader significance across organizational decision-making contexts where no disclosure requirement exists but where AI is making consequential decisions.
>
> ❌ **D is incorrect.** Institutional review processes for AI tools vary widely and are not a focus of Long and Magerko's framework. The "Recognizing AI" competency is about perceptual and analytical literacy — identifying AI components in systems — not about navigating certification procedures.

---

**Question 3.** Both Ng et al. (2021) and Long & Magerko (2020) argue that AI literacy is not reducible to technical proficiency with AI tools. Which of the following competency descriptions best illustrates the dimension of AI literacy that cannot be reduced to technical skill?

A. The ability to write a Python function that calls an LLM API and parses the JSON response.

B. The ability to fine-tune a pre-trained language model on a domain-specific dataset using transfer learning.

C. The ability to identify the populations most likely to be adversely affected by a proposed AI-based hiring screening system and articulate why those effects constitute a justice concern.

D. The ability to configure an n8n workflow to route incoming emails based on NLP-classified intent labels.

> **Correct Answer: C**
>
> ✅ **C is correct.** Identifying affected populations and articulating their concerns as justice issues requires sociotechnical literacy — understanding both how the system works technically and how it interacts with social structures, power asymmetries, and historical inequities. This competency draws on Long and Magerko's ethical and societal understanding family and Ng et al.'s AI Ethics pillar. It cannot be reduced to programming skill or tool operation because it requires the practitioner to reason about social consequences, not just technical function. This is precisely the dimension of AI literacy both papers argue is distinct from and irreducible to technical competency.
>
> ❌ **A is incorrect.** This is a purely technical skill — API integration and data parsing — with no AI literacy dimension that goes beyond coding competency. It corresponds to the "Use and Apply" pillar, not the ethical or critical evaluation pillars.
>
> ❌ **B is incorrect.** Fine-tuning is a sophisticated technical skill, but it remains within the technical dimension of AI literacy. Understanding that fine-tuning can introduce or amplify biases would be a non-technical dimension, but the competency as stated ("the ability to fine-tune") is entirely technical.
>
> ❌ **D is incorrect.** Configuring an n8n workflow is an applied tool-use competency — important, but technical in nature. Whether the NLP classification is appropriate for the use case, whether it introduces bias in email routing, or who is affected if it fails are the non-technical literacy dimensions; the configuration itself is not.

---

**Question 4.** Ng et al. (2021) distinguish AI literacy from digital literacy and data literacy, arguing that AI-specific competencies are not captured by existing frameworks. Which property of AI systems most directly necessitates a distinct literacy framework?

A. AI systems are more expensive to operate than traditional software, requiring practitioners to understand cost-benefit analysis in a new domain.

B. AI systems make probabilistic, context-sensitive inferences rather than executing deterministic rules, which means that understanding their behavior requires reasoning about uncertainty, training distributions, and failure modes that do not exist in traditional software.

C. AI systems are developed by specialized research teams whose internal methods are not accessible to ordinary practitioners, requiring a specific literacy for interfacing with vendor products.

D. AI systems are regulated differently than traditional software, necessitating a separate compliance literacy framework.

> **Correct Answer: B**
>
> ✅ **B is correct.** The fundamental property that distinguishes AI systems from traditional software — and that necessitates a distinct literacy — is their probabilistic, learned behavior. Traditional software executes deterministic rules that can be read and predicted from the code. AI systems (particularly ML-based systems) generate outputs from statistical patterns in training data; their behavior is not directly readable from their parameters, may vary with context, and can fail in ways that have no analogue in rule-based systems (e.g., distributional shift, hallucination, adversarial vulnerability). Understanding these failure modes, reasoning about uncertainty in outputs, and evaluating whether a model's training distribution matches the deployment context are competencies that digital literacy and data literacy frameworks did not anticipate.
>
> ❌ **A is incorrect.** Cost considerations are a practical matter for any technology adoption decision. They may require economic literacy but do not constitute a distinct literacy framework. Moreover, cost understanding is not what Ng et al. identify as the basis for AI literacy's distinctiveness.
>
> ❌ **C is incorrect.** Vendor opacity is a real challenge, but it characterizes many commercial software categories (enterprise ERP systems, for example) — it is not unique to AI. The distinctiveness of AI literacy derives from the nature of learned, probabilistic systems, not from the organizational opacity of AI vendors.
>
> ❌ **D is incorrect.** Regulatory compliance is domain- and jurisdiction-specific and does not constitute an AI-specific literacy framework. The NIST AI RMF (Chapter 5) addresses AI governance, but this is a compliance instrument, not what Ng et al. identify as the basis for AI literacy's distinctiveness from digital and data literacy.

---

**Question 5.** Long and Magerko (2020) define AI literacy as including "the ability to communicate and collaborate effectively with AI." How does this competency differ from the ability to prompt an LLM effectively?

A. It does not differ — effective prompting is the operational definition of communicating with AI.

B. Effective prompting is one technical implementation of communication with AI; the broader competency also includes understanding the model's reasoning process, calibrating trust in outputs, recognizing when AI collaboration is inappropriate, and communicating AI-generated results accurately to non-specialist audiences.

C. Communicating with AI refers specifically to using natural language APIs, whereas prompting is a technique applied to chat interfaces — they address different technical contexts.

D. The ability to communicate with AI is a metacognitive competency about understanding one's own thought processes when using AI tools, rather than the interpersonal communication skills implied by the word "communicate."

> **Correct Answer: B**
>
> ✅ **B is correct.** Long and Magerko's competency encompasses a multi-layered set of practices. Effective prompting — crafting inputs that reliably elicit the desired output — is one technical skill within this competency. But communication and collaboration with AI also requires: understanding why the model responds as it does (interpretability literacy), knowing when to trust versus verify outputs (epistemic calibration), recognizing use cases where AI collaboration introduces risk rather than value (critical evaluation), and translating AI-generated insights accurately to stakeholders who did not participate in the AI interaction (communication to non-specialists). These dimensions go well beyond prompt engineering.
>
> ❌ **A is incorrect.** Reducing "communicate and collaborate with AI" to prompting skill conflates a technical sub-skill with the full competency. Long and Magerko explicitly include critical evaluation, societal awareness, and communication to non-specialists as components of AI literacy — dimensions that cannot be captured by prompt engineering ability alone.
>
> ❌ **C is incorrect.** Long and Magerko do not draw a technical distinction between natural language APIs and chat interfaces in defining this competency. The distinction between prompting and communication is conceptual — about depth and breadth of competency — not a matter of which technical interface is used.
>
> ❌ **D is incorrect.** While metacognitive awareness is a valuable professional competency, Long and Magerko's "communicate and collaborate with AI" is not defined primarily as metacognitive. It includes outward-facing communication skills (explaining AI results to stakeholders) and practical collaboration patterns with AI systems — it is not primarily an introspective competency.

---

## Chapter 4 Quiz — Workflow Thinking as a Professional Competency

*Based on Reading Guide 2: Wing (2006) and Wooldridge & Jennings (1995)*

---

**Question 1.** Jeannette Wing (2006) argues that abstraction is the most important cognitive skill in computational thinking. In the context of the Module 1 Workflow Decomposition Framework, which activity best demonstrates abstraction as Wing defines it?

A. Listing every click and keyboard shortcut required to complete a workflow step, so that the specification is unambiguous.

B. Identifying the logical input, transformation, and output of each workflow step while omitting implementation-specific details that would change if the tool were replaced.

C. Drawing a visual flowchart of all decision points in the workflow using standardized BPMN notation.

D. Timing each step of the workflow to establish a quantitative baseline for measuring automation ROI.

> **Correct Answer: B**
>
> ✅ **B is correct.** Wing defines abstraction as "suppressing irrelevant detail to expose the essential structure of a problem." In workflow decomposition, this means specifying what a step does (its logical function: what goes in, what happens, what comes out) independently of how it is currently implemented (which application, which button, which keyboard shortcut). A specification that abstracts appropriately remains valid even if the underlying tool changes, and it communicates the step's function clearly to a system — human or AI — that might implement it differently. This is what makes a workflow specification generalizable.
>
> ❌ **A is incorrect.** Listing every click and keyboard shortcut is the opposite of abstraction — it is maximal concreteness at the implementation level. While such specificity might be appropriate for a narrow training document, it produces a workflow specification that is brittle (any interface change breaks it) and non-transferable (it cannot guide an agent using a different tool to accomplish the same step).
>
> ❌ **C is incorrect.** BPMN flowcharting is a useful visualization and formalization tool, but drawing a flowchart is not itself abstraction in Wing's sense. The quality of the abstraction depends on what level of detail is included in the flowchart, not on the notation used.
>
> ❌ **D is incorrect.** Timing steps is a measurement activity that produces quantitative data for ROI analysis — it is relevant to the automation assessment but is not an instance of abstraction. Abstraction is a cognitive process of structural reasoning, not measurement.

---

**Question 2.** In the Module 1 Two-Dimensional Automation Assessment Framework, a workflow step is scored **5 on Dimension 1 (Rule-Based Specification)**. What does this score mean, and what does it imply for that step's contribution to the overall automation potential?

A. The step is fully deterministic: every valid input maps to a single correct output by a rule that applies consistently without human judgment. This maximizes the step's contribution to automation potential.

B. The step is highly complex and requires five distinct sub-steps, each of which must be handled separately by the automation framework.

C. The step has been implemented successfully in five previous automation projects and is therefore low-risk to automate.

D. The step affects five or more downstream steps, making it a high-leverage point in the workflow architecture.

> **Correct Answer: A**
>
> ✅ **A is correct.** Dimension 1 scores measure how fully a step can be specified as a deterministic rule applicable consistently across all inputs. A score of 5 means the step requires zero human judgment — every valid input maps to a single, unambiguous correct output through a rule the agent can execute reliably. This is the highest possible contribution to automation potential on Dimension 1. For example, "check whether invoice number appears more than once in column A" is fully rule-based: the answer is binary (yes/no) and applies the same logic regardless of the invoice's content.
>
> ❌ **B is incorrect.** The Dimension 1 scale measures judgment-vs.-rule specification, not step complexity or sub-step count. A step with five sub-steps could score anywhere on the 1–5 scale, depending on how rule-specifiable those sub-steps are.
>
> ❌ **C is incorrect.** Dimension 1 is a structural assessment of the step's specification properties, not a historical record of past automation attempts. Prior successful implementations are useful empirical evidence but do not define the scale.
>
> ❌ **D is incorrect.** The number of downstream steps affected by a given step describes its blast radius — a concept related to Dimension 2 (Consequence Severity), not Dimension 1. The dimensions measure independent properties and should not be conflated.

---

**Question 3.** A workflow has the following profile: Dimension 1 (Rule-Based) = 5, Dimension 2 (Consequence Severity) = 5. What does the Two-Dimensional Assessment Framework prescribe for this workflow?

A. Full automation is contraindicated: high consequence severity always rules out automation regardless of how rule-based the workflow is.

B. The workflow can be automated immediately because the high rule-based score eliminates the risk implied by the high consequence severity.

C. Automation is feasible but requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action is taken.

D. The workflow should be redesigned to reduce consequence severity before any automation decision is made.

> **Correct Answer: C**
>
> ✅ **C is correct.** The framework produces a two-dimensional profile, not a single go/no-go score. A workflow that is fully rule-based (5) and high-stakes (5) is technically automatable — the steps can be specified precisely — but the severity of errors mandates human oversight. This combination calls for approval gates before irreversible actions, extensive adversarial testing, and monitoring infrastructure. The framework does not categorically prohibit automation in high-stakes domains; it mandates that the risk profile be addressed architecturally through oversight mechanisms.
>
> ❌ **A is incorrect.** The framework does not contain a categorical "always" prohibition on automating high-consequence workflows. Many high-stakes workflows — medical record routing, financial transaction processing, legal document filing — are automated in practice, precisely because they are also highly rule-based. The key is appropriate risk controls.
>
> ❌ **B is incorrect.** A high rule-based score does not eliminate consequence severity risk. Automated systems can fail in ways that a rule-based specification does not anticipate (data corruption, edge cases, infrastructure failure). High rule-based specification reduces the probability of certain failure modes; high consequence severity means that when failures do occur, their impact is severe. Both dimensions matter independently.
>
> ❌ **D is incorrect.** Recommending workflow redesign to reduce consequence severity may be appropriate in some contexts, but the framework does not prescribe redesign as the default response to a high-severity score. Many workflows cannot have their consequence severity reduced — sending an email to a client is inherently a non-trivial action. The framework's response to this combination is human oversight, not redesign.

---

**Question 4.** Wing (2006) states that computational thinking involves "thinking recursively." In the context of the Workflow Decomposition Framework, which scenario best illustrates recursive workflow structure?

A. A workflow that loops through all items in a list and applies the same processing steps to each item, where each item's output feeds back as a potential trigger for the same loop.

B. A workflow with more than five sequential steps, where later steps depend on the outputs of earlier steps.

C. A workflow that must be re-run manually if it produces an error, because automation failure returns control to the human operator.

D. A workflow in which the same tool (e.g., an LLM) is used at multiple steps for different purposes.

> **Correct Answer: A**
>
> ✅ **A is correct.** Recursive workflow structure means a workflow (or a component of it) calls itself — or an instance of the same process is applied to its own output. The scenario described — a loop that processes each item in a list, where processed outputs may feed back as inputs to the same loop — is a canonical recursive pattern. This structure poses specific challenges for the Workflow Decomposition Framework because the number of loop iterations may be indeterminate at design time, and the workflow specification must account for both the base case (list exhausted, no error) and the recursive case (item processed, next item triggered).
>
> ❌ **B is incorrect.** Sequential dependencies (later steps depending on earlier outputs) describe a directed acyclic workflow, not a recursive one. Sequencing is a universal property of multi-step workflows; recursion specifically involves a structure calling back to itself or applying the same process to its own output.
>
> ❌ **C is incorrect.** Manual re-run after failure describes a human-in-the-loop error recovery pattern, not recursion. The workflow does not call itself; a human initiates a new execution. Recursion requires the structure to self-reference within the same execution context.
>
> ❌ **D is incorrect.** Using the same tool at multiple steps is tool reuse, not recursive structure. The workflow steps remain sequential; there is no self-referential call pattern.

---

**Question 5.** According to Wing (2006), computational thinking is "a fundamental skill for everyone, not just computer scientists." What is the most direct implication of this claim for a professional who does not intend to write code but will be a primary user and commissioner of automated workflows?

A. Non-technical professionals do not need computational thinking skills because they can rely on AI engineers to translate their requirements into technical specifications.

B. Non-technical professionals must learn to program in at least one language to participate meaningfully in automation design.

C. Non-technical professionals who can decompose their own workflows into precise, unambiguous specifications will produce dramatically better automation outcomes than those who delegate specification entirely to technical implementers.

D. Non-technical professionals should focus exclusively on the business outcome layer (what the workflow should achieve) and avoid engaging with the technical implementation layer.

> **Correct Answer: C**
>
> ✅ **C is correct.** Wing's claim implies that the cognitive skills underlying automation — decomposition, abstraction, pattern recognition — are valuable to anyone who interacts with computational systems, including those who commission rather than build them. In practice, the quality of an automated workflow is heavily determined by the quality of the specification provided to the implementer (human or AI). A professional who can decompose their own workflows precisely produces specifications that result in automations that actually match the intended process; one who cannot produces vague requirements that lead to mismatches, rework, and trust failures. The Workflow Audit Project in Module 1 is explicitly designed to develop this capability.
>
> ❌ **A is incorrect.** Delegating specification entirely to technical implementers systematically produces automations that do not match real workflows, because the practitioner possesses domain knowledge that the engineer lacks and cannot reliably infer. Wing's claim directly challenges the premise that non-technical users can simply "tell the engineer what they want" without engaging in the decomposition process themselves.
>
> ❌ **B is incorrect.** Wing explicitly argues that computational thinking is not equivalent to computer programming. The skills she identifies — decomposition, abstraction, pattern recognition, algorithmic thinking — can be exercised and applied without writing code. Requiring programming proficiency would contradict the paper's core argument.
>
> ❌ **D is incorrect.** Focusing exclusively on business outcomes while ignoring implementation logic produces specifications with insufficient precision. An outcome-only specification ("automate my invoice review process") leaves critical questions unanswered: what constitutes a valid invoice, what happens when a field is missing, what counts as a duplicate. Wing's framework implies that the professional should engage with the logical structure of the process — not its implementation code, but its decomposed specification.

---

## Chapter 5 Quiz — Responsible AI: From Principle to Practice, Starting Now

*Based on Reading Guide 5: NIST AI RMF 1.0 (2023) and Floridi et al. (2018)*

---

**Question 1.** The NIST AI Risk Management Framework defines four core functions: Govern, Map, Measure, Manage. Which function does the Module 1 Workflow Audit Project most directly enact, and why?

A. Govern — because producing the Workflow Audit requires students to establish their personal accountability framework for AI use.

B. Measure — because the two-dimensional automation assessment produces quantitative scores that characterize workflow risk.

C. Map — because the Workflow Audit identifies the context, risk profiles, and stakeholder impacts of specific AI-candidate workflows before any deployment decision is made.

D. Manage — because completing the Workflow Audit is itself a management action that controls which workflows are considered for automation.

> **Correct Answer: C**
>
> ✅ **C is correct.** The NIST AI RMF defines the Map function as identifying the context in which an AI system will operate, the risks it poses, and the stakeholders it affects — prior to deployment. The Workflow Audit Project does precisely this: students identify three real workflows, characterize their properties (rule-based specification, consequence severity, affected parties), and document the potential consequences of automation errors. This is a foundational Map exercise: establishing situational awareness about the risk landscape before any tool is selected or automation is built. The Measure and Manage functions follow from Map, but they presuppose it.
>
> ❌ **A is incorrect.** The Govern function in the NIST AI RMF refers to organizational-level policies, accountability structures, and culture-setting activities — it is an enterprise governance function, not an individual student activity. While personal accountability is a course value, the Workflow Audit does not constitute governance in the NIST sense.
>
> ❌ **B is partially correct but is the weaker answer.** The two-dimensional automation assessment does produce scores that characterize risk properties, which is a Measure-like activity. However, Measure in the NIST framework specifically refers to analyzing and assessing identified risks using defined metrics — it presupposes that the Map function has already identified what to measure. The Workflow Audit's primary function is identification and contextualization (Map), not quantitative risk assessment (Measure), even though scoring is part of it.
>
> ❌ **D is incorrect.** The Manage function involves implementing risk treatment plans and monitoring outcomes for deployed AI systems. The Workflow Audit occurs at the pre-deployment stage — no AI system has been deployed yet at this point. Managing implies an ongoing operational relationship with a deployed system, which is not what the Workflow Audit represents.

---

**Question 2.** Floridi et al.'s (2018) AI4People framework presents explicability as a "meta-principle" that enables the other four ethical principles. Which of the following best explains this claim?

A. Explicability is more important than the other four principles and should be prioritized when they conflict.

B. Without the ability to understand why an AI system produced a given output, it is impossible to assess whether the system is beneficial, non-harmful, autonomy-preserving, or just — making explicability a prerequisite for evaluating all other principles.

C. Explicability is a legal requirement in most jurisdictions that governs AI deployment, making it the foundational compliance concern from which other requirements follow.

D. Explicability is the principle most requested by end users of AI systems, so satisfying it first increases user acceptance of AI and thereby enables the other principles to be implemented.

> **Correct Answer: B**
>
> ✅ **B is correct.** Floridi et al. argue that explicability functions as a meta-principle because it is an enabling condition for evaluating all other principles. If you cannot understand why an AI system made a decision, you cannot determine whether that decision was beneficial (beneficence), whether it caused harm (non-maleficence), whether it preserved human choice (autonomy), or whether its effects were equitably distributed (justice). Explicability is not more ethically important than the others — it is epistemically prior: you must be able to understand a system's behavior before you can evaluate it against any ethical criterion.
>
> ❌ **A is incorrect.** Floridi et al. do not establish a priority ranking among the five principles in general. Describing explicability as a "meta-principle" does not mean it overrides others in cases of conflict — it means it enables evaluation of the others. The paper treats the five principles as complementary, not hierarchical.
>
> ❌ **C is incorrect.** Floridi et al.'s argument for explicability as a meta-principle is philosophical and ethical, not legal. While the EU AI Act and GDPR include explainability requirements, the AI4People paper's argument does not rest on regulatory precedent — it rests on the epistemic claim that evaluation requires understanding.
>
> ❌ **D is incorrect.** User acceptance and demand are empirical facts about stakeholder preferences, not the basis for Floridi et al.'s philosophical claim. The meta-principle argument is epistemological — about what is necessary to know whether a system is ethical — not sociological — about what users want.

---

**Question 3.** An AI agent is deployed to process loan applications and automatically rejects applications from applicants whose addresses fall in specific postal codes. The system was not deliberately designed to discriminate by geography, but the historical training data reflects discriminatory lending patterns. Which Floridi et al. principle is most directly violated, and what is the most appropriate design response?

A. Non-maleficence is violated. The appropriate response is to shut down the system immediately until the training data is replaced.

B. Justice is violated, because the benefits (access to credit) and risks (rejection) are being distributed in a way that reflects and reinforces historical inequity. The appropriate design response includes auditing training data for discriminatory patterns, implementing post-hoc fairness metrics, and establishing human review for boundary cases.

C. Autonomy is violated, because applicants cannot appeal the automated decision or choose a human reviewer.

D. Beneficence is violated, because the system is not producing net benefit to society. The appropriate response is to add a human loan officer to review all decisions.

> **Correct Answer: B**
>
> ✅ **B is correct.** The scenario describes a classic algorithmic fairness violation — historically biased training data producing disparate impact by geography (which often correlates with race or ethnicity). This most directly implicates the justice principle: the system distributes a significant benefit (credit access) and risk (rejection) in a pattern that reflects historical inequity rather than creditworthiness. The appropriate response is multi-layered: retrospective data audit, fairness metrics applied at evaluation time (e.g., disparate impact testing), explainability tools to surface which features drive rejections, and human-in-the-loop review for cases near the decision boundary. This response also engages non-maleficence (reducing harm) and explicability (understanding what drives decisions), illustrating the principles' interconnection.
>
> ❌ **A is incorrect** as the best answer, though non-maleficence is also implicated. Non-maleficence — AI should not harm people — is violated when discriminatory rejections harm applicants. However, immediate shutdown is not the only available response, and the scenario most precisely fits the justice principle because the harm is distributional: it systematically disadvantages specific populations, not just individual applicants. The justice principle is the more precisely targeted diagnosis.
>
> ❌ **C is incorrect** as the primary violation, though autonomy may also be implicated. Autonomy is most relevant when AI systems constrain human choice or agency. The absence of an appeals process is an autonomy concern, but the primary harm in the scenario is distributional — systematic group-level disadvantage — which is the domain of justice.
>
> ❌ **D is incorrect** as the primary violation, though beneficence is relevant. Adding a human reviewer is a plausible partial mitigation, but it does not address the systemic data problem, and it may simply move the discriminatory pattern to human decision-making rather than eliminating it. The diagnosis of "beneficence violation" and the remedy of "add a human" are both underpowered for the distributional injustice the scenario describes.

---

**Question 4.** The course establishes the following foundational principle: "The AI did it is never a complete ethical or legal answer." Which of the following scenarios most precisely illustrates the professional accountability implication of this principle?

A. An AI agent autonomously sends a legally binding contract amendment to a client without human review. When the amendment contains an error that causes financial loss, the deploying organization bears accountability for the agent's action.

B. An AI model produces an incorrect medical diagnosis that a physician relies on without verification. The AI developer is solely responsible for the medical error.

C. An AI writing tool generates a plagiarized passage that a student submits as their own work. The AI provider is responsible for the academic integrity violation.

D. An AI agent recommends a suboptimal investment strategy. Because the recommendation was clearly labeled as AI-generated, the organization bears no liability.

> **Correct Answer: A**
>
> ✅ **A is correct.** This scenario precisely illustrates the accountability principle: an agent took an autonomous action with real-world legal and financial consequences, and the deploying organization — which chose to deploy an agent with permission to send binding documents without human review — bears accountability for the result. The agent is a tool; the design decision to give it that permission scope, without a human approval gate, is a decision made by humans who are accountable for its consequences. This directly instantiates the principle: "The agent is a tool; the designer, deployer, and operator bear the accountability."
>
> ❌ **B is incorrect** as the best illustration. Physician reliance on an AI diagnostic tool is a shared accountability situation: the AI developer bears responsibility for the accuracy and disclosed limitations of the tool; the physician bears professional responsibility for the clinical decision, which includes verifying AI recommendations. Describing the AI developer as "solely responsible" misrepresents the distributed accountability structure the course principle addresses.
>
> ❌ **C is incorrect.** The student who submits plagiarized work bears primary accountability for the academic integrity violation, regardless of how the text was generated. The AI provider may bear some responsibility for generating the content without appropriate safeguards, but the course principle most precisely applies to organizations deploying agents with action authority — not to AI tool providers whose tools are misused by users.
>
> ❌ **D is incorrect.** Labeling a recommendation as "AI-generated" reduces — but does not eliminate — organizational liability. Disclosure is a necessary component of explainability (Floridi et al.) and transparency, but it does not transfer full responsibility to the user. Organizations that deploy AI recommendation systems in financial contexts remain subject to fiduciary and regulatory obligations regardless of disclosure labels.

---

**Question 5.** The NIST AI RMF identifies seven characteristics of trustworthy AI. A team is deploying an automated workflow that generates and sends personalized outreach emails to prospective clients. Which combination of trustworthy AI characteristics is most critical to address in this deployment, and why?

A. Reliable and Explainable — because the emails must be sent consistently without downtime and the system must be able to explain why each email was generated.

B. Accountable, Privacy-Enhanced, and Fair — because the system makes autonomous decisions about which individuals to contact (raising fairness concerns), handles personal contact data (raising privacy concerns), and takes real-world actions on behalf of the organization (requiring clear accountability for those communications).

C. Safe and Interpretable — because automated email sending could cause system crashes and the email content must be readable by recipients.

D. Secure and Reliable — because the email delivery infrastructure must be protected from unauthorized access and must operate without failure.

> **Correct Answer: B**
>
> ✅ **B is correct.** An automated outreach system raises a specific and interrelated set of trustworthy AI concerns. Fairness: if the system selects which individuals to contact based on ML-driven scoring, the selection algorithm may reflect demographic biases that systematically exclude or over-target specific populations. Privacy: the system processes personal contact information — in many jurisdictions this triggers GDPR, CCPA, or similar data protection obligations. Accountability: every email sent by the agent is an organizational communication — if the content is misleading, incorrect, or inappropriate, the organization is accountable for it, not the AI. These three characteristics are most directly implicated by this specific deployment profile.
>
> ❌ **A is incorrect** as the best answer. Reliability (uptime) and explainability are both relevant in any AI deployment, but they are not the most precisely critical characteristics for this scenario. Explainability in the NIST sense goes beyond being able to generate email content — it includes accounting for why specific recipients were selected and why specific messages were composed, which connects to the fairness and accountability concerns in option B.
>
> ❌ **C is incorrect.** "Safe" in the NIST AI RMF refers to preventing unintended harm to people, not to system crashes — though reliability concerns overlap. "Interpretable" in NIST refers to the ability to understand how a model arrived at its outputs, not simply to whether the email text is readable. More importantly, this pair does not address the most salient concerns raised by autonomous outreach: privacy and fairness.
>
> ❌ **D is incorrect** as the best answer. Security (protecting the system from unauthorized access) and reliability (consistent operation) are baseline infrastructure concerns for all deployed systems, not characteristics that are specifically elevated by the autonomous outreach use case. The characteristics that are specifically heightened by this application — personal data handling, autonomous contact decisions, organizational accountability for communications — are privacy, fairness, and accountability.

---


**Created: 07/23/2026 (C. Lizárraga)*

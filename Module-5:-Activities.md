## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Mastering-Responsible-AgenticAI.png" width=900>


## a. Self-Check Prompts (Ungraded)

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've  learned. If you're unsure how to answer, revisit the relevant reading before continuing.

**Prompt 1 — Infrastructure Gap Audit**

Consider the agent system you built in Module 4 (or any system from Modules 1–3). What would be required to
deploy it as a production service serving 100 concurrent users? Identify at least three specific infrastructure gaps
between your current notebook/Colab implementation and a production-grade deployment — draw on Sculley et al.
(2015) and Beyer et al. (2016) for the gap taxonomy. For each gap, identify which component of the production
infrastructure stack (containerization, orchestration, API gateway, secrets management, autoscaling) would close it.

**Prompt 2 — EU AI Act Risk Tier Classification**

Classify one AI agent application from each of the four EU AI Act risk tiers (unacceptable risk, high risk, limited risk,
minimal risk), drawing from professional domains relevant to your own background or research area. For each
classification, cite the specific Article or Annex III use case list criterion that drives your classification — not a general
description — and identify the single most significant compliance obligation the Act imposes on the system
developer under that tier.

**Prompt 3 — Hardest Evaluation Dimension**

Review the six evaluation dimensions from Chapter 3 (task accuracy, safety and alignment, resource efficiency,
robustness, fairness and bias, observability). Which dimension is most difficult to operationalize
with fully automated metrics for an AI agent system, and why? Specifically, what property of that evaluation
dimension makes automated measurement unreliable or insufficient? How does the HELM benchmark framework
(Liang et al., 2022) approach this challenge, and what does it sacrifice to make the dimension measurable?

| HINT |
| :-- |
|  Prompt 3 is the most analytically demanding. The instinct is to identify 'fairness and bias' as the hardest to measure — and this is a reasonable answer, but an incomplete one. The more precise answer identifies what specific measurement challenge the dimension poses: fairness requires a reference distribution of 'fair outcomes' that does not exist as an objective ground truth; different fairness metrics (demographic parity, equalized odds, individual fairness) are mathematically incompatible; and production AI agents generate free-form outputs that do not decompose into demographic-group comparisons as cleanly as classifier outputs. A strong answer to Prompt 3 names the measurement challenge precisely, not just the dimension.|


## b. Guided Lab Exercise — LangSmith Observability (~60 minutes)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| All lab work runs in Google Colab (free tier). You do not need a paid subscription. You will need: (1) a Google account to access Colab; (2) a free LangSmith account at [smith.langchain.com](https://smith.langchain.com) for observability tracing; (3) an Nvidia, Groq, or OpenAI API key for the LLM provider, or a locally hosted Ollama model as a free alternative — setup instructions are included in the notebook. |

In this lab, you will instrument a research agent with LangSmith tracing, execute it on 10 complex research prompts using real web search tools (DuckDuckGo + webpage reading), and produce a structured Observability Report analyzing the trace data.

**Open the lab notebook:** [Module5_Learner_Starter.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module5/Module5_Learner_Starter.ipynb)

### Notebook Flow Summary

The notebook walks you through a complete observability instrumentation sequence:

1. Build a research agent with two real tools (web search and webpage reading) using LangGraph.
2. Configure LangSmith tracing and verify traces appear in your dashboard.
3. Execute the agent on 10 diverse research prompts with structured metadata tags for filtering.
4. Compute observability metrics (latency distribution, token consumption, error rate) from trace data.
5. Write a structured Observability Report with specific numbers and actionable recommendations.

All detailed instructions, code scaffolding, and hints are embedded directly in the notebook.

| WHAT TO SUBMIT |
| :-- |
| **Add to github**: Submit the `.ipynb` file with Lab A complete (all cells executed with output visible), your Observability Report (four sections: latency distribution, token consumption profile, error rate, anomaly/optimization), and all 10 traces confirmed in LangSmith. Filename: `Module5_Lab_[YourName].ipynb`. |


## c. Hands-On Project: Comparative Observability Study (~2 hours)

In this project, you will continue in the same notebook from the guided lab to design and execute a controlled experiment comparing 2–3 agent configurations on the same research tasks, then write an evidence-based recommendation report.

### Notebook Flow Summary

The notebook walks you through a comparative observability study:

1. Define a hypothesis and experimental conditions — pick one variable to test (e.g., system prompt detail level, model choice, or tool availability) while keeping everything else constant.
2. Run each configuration on the same 10 research prompts, collecting traces and metrics for each condition.
3. Compute comparative metrics (average latency, p90 latency, output quality, success rate) across conditions.
4. Write a Recommendation Report with a trade-off analysis specifying which configuration to deploy under which conditions.

Detailed instructions are embedded directly in the notebook.

| WHAT TO SUBMIT |
| :-- |
| **Add to github**: Submit the completed `.ipynb` file (guided lab + hands-on project) with all cells executed and output visible. Your Comparative Observability Report must include: hypothesis, results table, analysis (minimum 200 words), and a deployment recommendation with trade-off matrix. Filename: `Module5_Lab_[YourName].ipynb`. |

***

## d. Peer Discussion: Capstone — Responsible Deployment Plan (~60 minutes)

This is the course capstone. You have been carrying one agent system through the discussion posts since Module 2 — you chose the application and reasoning architecture there, designed its RAG corpus in Module 3, and decided whether it needed multi-agent coordination in Module 4. In this final post you will revise that design with what you now know, then add the piece it has been missing: a plan for deploying it responsibly.

### Part A: Discussion Post (~40 minutes)

Post to the Module 5 Discussion Forum addressing all four sections below. Sections 1 and 2 revisit your existing design; Sections 3 and 4 are new.

**Section 1 — Revised System Design**

Restate your agent system briefly: the application, its users, and what decisions or recommendations it produces. Then describe what you would change about the design you proposed in earlier modules and why. Be specific about at least two revisions — a different reasoning pattern, a change to the memory or retrieval strategy, dropping or adding multi-agent coordination, a different framework. Ground each revision in something you learned rather than a change of preference: your Module 3 chunking results, your Module 4 benchmark evidence, the framework trade-offs from Chapter 2, or what the traces in this module's lab revealed about where time and tokens actually go.

If your original proposal survives unchanged, say so — but defend it against one specific alternative you considered and rejected.

**Section 2 — What Production Would Require**

Identify what stands between your notebook design and a system serving real users. Name the two or three infrastructure layers that matter most for your application (containerization, orchestration, API gateway, secrets management, autoscaling) and what each one solves in your specific case. Then define one SLI and one SLO for the dimension your users would notice first — and say what evidence from the lab informed the threshold you picked.

**Section 3 — Risk and Governance Assessment**

Classify your system under the EU AI Act's four tiers (unacceptable, high, limited, minimal). Justify it in two sentences citing the specific criterion that drives the classification — the Article or Annex III use case, not a general description. Remember that the tier follows from deployment context, not architecture: the same technical system can land in different tiers depending on what decisions it influences.

Then use the NIST AI RMF functions (Govern, Map, Measure, Manage) as a lens to identify the three most significant risks for this system. For each, note who is affected, roughly how likely and how severe it is, and one targeted mitigation. A mitigation is a specific intervention, not a category — "implement monitoring" is a category; "alert when p90 latency exceeds 5s and roll back after three consecutive alerts" is a mitigation.

Finally, name the governance artifacts you would have to produce given your tier, and what the hardest field in each would be to fill in honestly.

**Section 4 — Human-in-the-Loop and Evaluation Gates**

This is the heart of the capstone. Specify where a human must stand between your agent and the world, and where full automation is safe.

* **Approval checkpoints:** Identify every action your agent takes that is irreversible or consequential — sending, filing, approving, publishing, modifying a record. For each, decide whether it requires human sign-off, and justify the ones you are willing to automate. Say what the reviewer actually sees at each checkpoint: an agent that pauses and shows a human an opaque final answer is not meaningful oversight, which is why observability and HITL are the same problem.
* **How you would implement it:** Describe the mechanism in your chosen framework — LangGraph's `interrupt()` and `Command(resume=...)`, CrewAI's `@human_feedback`, or a custom approval gate — and note whether your framework choice from Section 1 makes this easy or requires you to build it.
* **Evaluation gates:** Specify what your CI/CD pipeline tests before any change reaches users. Which of the six evaluation dimensions do you gate on, what does one concrete test case look like for each, and what result blocks a deploy? Distinguish clearly between what an automated gate can decide and what has to escalate to a person.

Optional: mention anything that surprised you in the observability lab — especially if a trace revealed behavior you would not have caught from the final output alone.

### Part B: Peer Response (~20 minutes)

Reply to at least one classmate's post with substantive feedback. Your reply must do one of the following:

* **Challenge the tier classification:** Argue that their system belongs in a different EU AI Act tier, or that they have underweighted an obligation the tier they chose imposes. Cite the criterion or Article.
* **Find the oversight gap:** Identify an irreversible or consequential action they have proposed automating that you believe needs human sign-off, or a checkpoint where the reviewer would not have enough information to approve responsibly.
* **Test the gates:** Argue that their evaluation pipeline would not catch one of the risks they identified — that a gap remains between the risk and the test that is supposed to detect it.

Generic encouragement is not a critique. Allocate real time to reading their post before replying.

| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in the LMS Discussion thread. Addresses all four sections. No file attachment needed. |
| **Peer Reply**: substantive engagement (≥100 words) challenging a tier classification, identifying an oversight gap, or testing an evaluation gate. |

***

Created: 05/15/2026 (C. Lizárraga) <br>
Updated: 08/19/2026 (M. Yung)

## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Mastering-Responsible-AgenticAI.png" width=900>


## a. Self-Check Prompts (~20 minutes)

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've learned. If you're unsure how to answer, revisit the relevant reading before continuing.

**Prompt 1 - Where a Human Has to Approve**

Pick an agent you have built or proposed in this course. List every action it takes that would be hard or impossible to undo — sending, publishing, filing, paying, deleting, or changing a record someone else relies on. For each one, decide whether you would let it run unattended, and say why. Then answer two harder questions. For the actions you would gate, what does the reviewer need to see in order to approve responsibly? ("The agent's final answer" is usually not enough.) And what would have to change about who is affected by the output for an action you were willing to automate to become one you would gate?

**Prompt 2 - What the Trace Tells You That the Output Doesn't**

Your agent returns a correct answer, but it takes 40 seconds and costs four times what you expected. The final output alone cannot tell you why. Name three specific things you would look for in the trace, and what each one would point to as the cause.

**Prompt 3 - Why One Metric Isn't Enough**

Describe a change to an agent that would improve one evaluation dimension while making another worse. Use two of the six dimensions (task accuracy, safety, resource efficiency, robustness, fairness, observability) and be concrete about the change. Then say which dimension you would protect with an automated test, and which one you would not trust a test to judge.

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

**Section 2 — Open Questions About Deployment**

You are not expected to know how to deploy this system. Nobody hands you that knowledge in five modules, and pretending otherwise is how prototypes become outages. Instead, identify what you would need to find out.

List two or three open questions you would have to answer before this system could serve real users, and for each one, say where you would go to answer it. A question is useful here if you can imagine the answer changing your design. "How do I use Kubernetes?" is a tutorial request. "My users would hit this in bursts during end-of-month reporting — do I need autoscaling, or is a queue with a slower guaranteed response time acceptable to them?" is a design question, and the person who can answer it may be a user rather than a document.

Then name one thing you would want to measure before launch that you cannot measure in a notebook, and say why the notebook can't tell you.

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

## Responsible Agentic AI: Production Deployment, Evaluation, and Responsible AI

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Mastering-Responsible-AgenticAI.png" width=900>


## a. Self-Check Prompts (~30 minutes)

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've learned. If you're unsure how to answer, revisit the relevant reading before continuing.

**Prompt 1 - Where a Human Has to Approve**

Pick an agent you have built or proposed in this course and find its riskiest action — the one that would be hardest to undo. Would you let it run unattended? If not, what does the reviewer need to see in order to approve it responsibly? ("The agent's final answer" is usually not enough.)

**Prompt 2 - What the Trace Tells You That the Output Doesn't**

Your agent returns a correct answer, but it takes 40 seconds and costs four times what you expected. The final output alone cannot tell you why. Name three specific things you would look for in the trace, and what each one would point to as the cause.

**Prompt 3 - Why One Metric Isn't Enough**

Describe a change to an agent that would improve one evaluation dimension while making another worse. Use two of the six dimensions (task accuracy, safety, resource efficiency, robustness, fairness, observability) and be concrete about the change. Then say which dimension you would protect with an automated test, and which one you would not trust a test to judge.

**Prompt 4 — What Could Go Wrong in Production** 

Pick an agent you built in this course. Name two kinds of hidden technical debt it would accumulate in production (entanglement, unstable data dependencies, feedback loops, configuration debt, or undeclared consumers) and one infrastructure layer you would need before real users could rely on it.

**Prompt 5 — Attack Surface**

Using the agent from Prompt 4, name the two OWASP risks (LLM or Agentic) you think matter most, and describe one mitigation for each that does not depend on the model "behaving well."


## b. Guided Lab Exercise — LangSmith Observability (~60 minutes)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| All lab work runs in Google Colab (free tier). You do not need a paid subscription. You will need: (1) a Google account to run Colab; (2) LLM access. We use AI Verde ([https://chat.cyverse.ai](https://chat.cyverse.ai)) by default. Any OpenAI-compatible provider also works, and the notebook shows how to switch; (3) an eBird API key (free), the same one from Modules 2 and 4; (4) a LangSmith API key (free). Create an account at [smith.langchain.com](https://smith.langchain.com), then create a key under **Settings**, then **API Keys**. |

In this lab we add tracing to the bird trip crew from Module 4, so we can see exactly what it does. We use [LangSmith](https://smith.langchain.com), a dashboard that records every step your agents take and shows it on a web page. A **trace** is the recording of one run of the crew, like a flight recorder for an agent. Instead of only seeing the final plan, you can see every agent, model call, and tool call along the way, with how long each took and whether it worked.

We send the crew the kinds of requests real users might send, some ordinary and some tricky, and use the traces to find slow, costly, and failed runs. The lab is Part 1 of the notebook. Just follow along, running every cell. You do not need to write any code.

**Open the lab notebook:** [Module5_Bird_Trip_Crew_Observability_Starter.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module5/Module5_Bird_Trip_Crew_Observability_Starter.ipynb)

### Notebook Flow Summary

1. Set up your keys, choose a model, and set your location
2. Load the crew from Module 4
3. Turn tracing on, run the crew once, and read its trace in LangSmith
4. Run the crew on 10 tagged requests, including a few built to cause trouble
5. Read the traces, both in LangSmith and in Python, and let the model draft a review of them
6. See which runs failed, which only looked like they worked, and what each one cost

All instructions, 👀 What you should see notes, and 🤔 Predict before you run prompts are in the notebook.

| WHAT TO SUBMIT |
| :-- |
| Nothing separate for the lab. Part 1 is in the same notebook as the hands-on activity, so your Part 1 outputs are submitted with it. Keep them visible. |


## c. Hands-On Project: Find and Fix a Problem with Traces (~2 hours)

In this activity you continue in the same notebook with Part 2. You use the traces from the lab to decide what to improve, make one change, and check whether it worked. You write very little code. Most of the work is looking and thinking.

### What to do

1. **Describe what happened.** For five of the lab runs, say what the crew did and point out anything unexpected, using the traces.
2. **Run an experiment.** Write a hypothesis and a rule for requests that are not about birds. Run the crew with and without your rule, compare the two in a table, and say whether your hypothesis was supported, using numbers from the table.
3. **Reflect.** Say whether your rule fixed the problem, what you would change next, and how you would use traces to check that change.

| WHAT TO SUBMIT |
| :-- |
| **Add to GitHub**: <br> (1) the `.ipynb` file with Part 1 and Part 2 complete. All cells must be run with their output visible. Do not submit a notebook with empty output cells. Your Task 1 table, hypothesis, rule, result, and reflection are filled in inside the notebook. Filename: `Module5_[YourName].ipynb`. <br> (2) a screenshot of your LangSmith project showing the 10 lab traces. Filename: `Module5_LangSmith_[YourName].png`. |


***

## d. Peer Discussion: Capstone — Responsible Deployment Plan

You have been carrying one agent system through the discussion posts since Module 2. In this final post, revise that design with what you now know and add a plan for deploying it responsibly.


### Part A: Discussion Post (~60 minutes)

Post to the Module 5 Discussion Forum addressing all five sections.

**Section 1 — Revised Design (LO 1)**

Restate your agent system in a few sentences: what it does, who uses it, what it produces. Then name two things you would change about your earlier design, and what you learned that changed your mind: your Module 3 or 4 results, the framework trade-offs from Module 4 (Chapter 3), or what the lab traces showed you. If nothing changed, defend your design against one alternative you rejected. Name two forms of technical debt your system would be prone to, and one infrastructure layer you would need.

**Section 2 — Security (LO 4)** 

Name the three OWASP risks (from the LLM or Agentic lists) that matter most for your system, with one sentence on why each applies. For each, give a layered mitigation: at least one control outside the model (permissions, validation, sandboxing, an approval gate) in addition to anything prompt-based.

**Section 3 — Risk and Governance (LO 5)**

- Which EU AI Act tier does your system fall in? Justify it in two sentences, citing the criterion. Remember the tier depends on what your agent's output affects, not how it is built.
- Name your three biggest risks, using the NIST RMF functions (Govern, Map, Measure, Manage) as a checklist. For each: who is affected, how bad it would be, and one specific mitigation. "Add monitoring" is too vague to count.
- Name which governance artifacts you would produce first (model card, system card, risk register, incident response plan), and one item that each would have to record.

**Section 4 — Oversight, Evaluation, and Monitoring (LO 2, 3, 5)**

- **Where a human approves**. List the actions your agent takes that are hard to undo. Which need sign-off, and which would you automate? For the gated ones, what does the reviewer need to see to approve responsibly?
- **How you would build it**. Name the mechanism (a framework's built-in pause/approval feature, or a custom gate) and whether your framework makes this easy. If you have not used one, say what you would check in its documentation.
- **What gets tested automatically**. Which evaluation dimensions would you gate on before a change ships, and what result blocks a deploy? Note anything a test cannot judge for you.
- **What you would monitor**. Name two signals from Chapter 3's list that you would alert on, and what each would tell you.

**Section 5 — Open Questions about Deployment (LO 1)**

Deployment is its own discipline, and this module only opened the door to it. Give us two or three questions you would still need answered, with where you would go to find each answer. Aim for questions whose answers would change your design, not ones a tutorial would settle. Two examples: "Would my organization allow prompt content to leave its network, or do I need self-hosted observability?" and "How often does my source data change, and who is responsible for re-indexing it when it does?"


### Part B: Peer Response

Reply to at least one classmate's post with something they could use. Things worth thinking about as you read:

* **Their risk tier.** Would you have classified it the same way? If your deployment context differs from theirs, say how that changes your read.
* **Their oversight decisions.** Where they chose to automate or gate an action, does that match your instinct? If you'd draw the line elsewhere, explain what you'd be worried about.
* **Their gates and tests.** Do the tests they described connect to the risks they named? If a risk seems hard to test for, that's worth naming — you may not have a solution, and that's fine.
* **Their open questions.** If you know something about one of them, or have faced it yourself, share what you learned.
* **Their security choices.** Would the controls they named still protect them if the model were fooled? If not, say what you would add.



A useful reply gives them something specific to think about. "Great post, I agree" doesn't.

| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in the LMS Discussion thread. Addresses all five sections |
| **Peer Reply**: substantive engagement (≥100 words) with at least one classmate's system design, security analysis, governance analysis, or oversight plan. |
***

Created: 05/15/2026 (C. Lizárraga) <br>
Updated: 10/21/2026 (M. Yung)

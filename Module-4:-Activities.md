<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Multi-Agent-Orchestration-Map.png" width=900>


## a. Self-Check Prompts (~30 minutes)

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've learned. If you're unsure how to answer, revisit the relevant reading before continuing.

**Prompt 1 - When Not to Use Multi-Agent Architecture**

Describe one concrete scenario where a single ReAct agent would be a better choice than a multi-agent pipeline. What characteristic of that task makes it unsuitable for multi-agent decomposition?

**Prompt 2 - Coordination Architectures**

Compare two of the four coordination architectures, hierarchical supervisor-worker and role-based sequential pipeline. For each, identify a workflow from your own domain that would naturally fit and explain why in two to three sentences.

**Prompt 3 - Coordination Failure Diagnosis**

A three-agent pipeline (Researcher → Analyst → Critic) runs indefinitely: the Critic keeps rejecting the Analyst's output and sending it back for revision, but the Analyst's revisions never satisfy the Critic's criteria. Diagnose what is most likely causing this failure, and suggest one structural remediation (a change to routing, state design, or termination conditions) that would prevent it.

***

## b. Lab Exercise — A Bird Trip Crew in LangGraph (~2 hrs)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| All lab work runs in Google Colab (free tier). You do not need a paid subscription. You will need: (1) a Google account to run Colab; (2) LLM access. We use AI Verde ([https://chat.cyverse.ai](https://chat.cyverse.ai)) by default. Any OpenAI-compatible provider also works, and the notebook shows how to switch; (3) an eBird API key (free), the same one from Module 2. Request one at [https://ebird.org/api/keygen](https://ebird.org/api/keygen) if you don't have it yet. No weather key is needed. We use [Open-Meteo](https://open-meteo.com), which is free. |

In this lab we build a **crew** of three agents that plans birding trips. Each agent has its own job, its own tools, and its own instructions, and hands its reply to the next one:

1. **Scout** fetches recent and rare sightings from eBird
2. **Field Guide** works out which birds are new to this person, picks the best targets, and writes a short beginner ID note for each
3. **Planner** checks today's date and the weather forecast, and writes the trip plan

A single agent could do this job too, and we try that. We split it up to learn how crews work, because that matters more as jobs get bigger and need more tools. In the lab you see the crew run in **LangGraph**. In the hands-on activity you build it again in **CrewAI**.

The lab is Part 1 of the notebook. Just follow along, running every cell. You do not need to write any code. You can swap in your own town and your own life list in Step 2, so the plan is one you could actually go on.

**Open the lab notebook:** [Module4_Bird_Trip_Crew_Starter.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module4/Module4_Bird_Trip_Crew_Starter.ipynb)

### Notebook Flow Summary

1. Set up your keys and choose a model
2. Set your location, the trip request, and your life list
3. Look at the eBird and forecast data yourself
4. Give each agent its tools
5. Write each agent's instructions
6. Try one agent with every tool
7. Run the three-agent crew in LangGraph
8. Compare the single agent and the crew, using the log
9. See one stage of the crew in CrewAI
10. Check each handoff between the agents

All instructions, 👀 What you should see notes, and 🤔 Predict before you run prompts are in the notebook.

| WHAT TO SUBMIT |
| :-- |
| Nothing separate for the lab. Part 1 is in the same notebook as the hands-on activity, so your Part 1 outputs are submitted with it. Keep them visible. |


## c. Hands-On Project: Framework Comparison (~2 hours)

In this activity you continue in the same notebook with Part 2. You build the same crew in CrewAI, run it on the same inputs and model as the LangGraph crew, and compare the two frameworks. You do not write any tools or prompts. The CrewAI crew uses the same ones.

### What to do

1. **Write the CrewAI agents.** Wrap the Planner's tools, then define the Field Guide and the Planner. Run the check cell.
2. **Write the Field Guide stage**, which hands Scout's reply to the Field Guide.
3. **Write the Planner stage**, which turns the Field Guide's targets into a plan, then run the check cell.
4. **Run the crew and compare.** Run the full CrewAI crew, compare its log with the LangGraph log, and answer three questions: which framework's code was easier to read, which was easier to debug, and which you would pick for your own project, and why.

| WHAT TO SUBMIT |
| :-- |
| **Add to GitHub**: the `.ipynb` file with Part 1 and Part 2 complete. All cells must be run with their output visible, including the CrewAI plan and the log comparison. Do not submit a notebook with empty output cells. Your answers to the three framework questions are filled in inside the notebook. Filename: `Module4_[YourName].ipynb`. |


***

## d. Peer Discussion

### Part A: Discussion Post (~30 minutes)

For this discussion post, identify a complex workflow from your domain that you think would translate well to a multi-agent system. Choose one that you understand deeply enough to analyze its structure. Your post should include the following:

* **Workflow description:** Briefly describe the workflow and why it is a good candidate for a multi-agent system.
* **Coordination architecture:** Name the coordination pattern you would use and justify it in two sentences, grounded in the workflow's decomposability (can it be divided into independent or sequential sub-tasks?) and interdependency structure (do sub-tasks feed into each other, or contribute independently to the final output?).
* **Agent roles:** List each agent role with a one-sentence responsibility, what it receives as input, and what it passes as output.
* **Failure modes:** Identify at least two coordination failure modes specific to your workflow, named using the MAST taxonomy. For each, describe at least one structural mitigation (a change to routing logic, state schema design, or termination conditions). If you also propose a prompt-level fix, explain why it is not sufficient on its own.


Optional: Feel free to mention anything surprising or unexpected about the multi-agent systems you built in the lab/hands-on.

### Part B: Peer Response

Reply to at least one classmate's post with substantive feedback to their proposal. Consider: does their mitigation strategy actually prevent the failure they described, or does a structural gap remain? Would a different agent division or coordination pattern serve their workflow better, and why?

| DISCUSSION SUBMISSION |
| :-- |
| * Forum post: MAS Architecture Outline. Post directly in LMS Discussion Forum - no file attachment needed for the post itself.|
| * Forum reply: substantive critique of one classmate's outline - failure mode gap or alternative architecture argument. |

***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 10/14/2026 (M. Yung)



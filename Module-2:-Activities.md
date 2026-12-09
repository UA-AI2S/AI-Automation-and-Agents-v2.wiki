<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Journey-to-AI-Agency.png" width=900>

## a. Self-Check Prompts [~30 min]

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've  learned. If you're unsure how to answer, revisit the relevant reading before continuing.

1. In your own words, explain the key structural difference between Chain-of-Thought and ReAct. What specific capability does ReAct add, and what is the computational cost of that addition?
2. Sketch a diagram showing the information flow through a tool-calling agent during a single reasoning episode. Your diagram must include: (a) the LLM backbone, (b) the tool registry, (c) the action executor, (d) the memory module, and (e) the direction and content of information passing between each pair of components.
3. Identify two concrete task characteristics that would cause you to select Tree of Thoughts over ReAct. Explain your reasoning.

## b. Lab Exercise (~2 hrs)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| All lab work runs in Google Colab (free tier). You do not need a paid subscription. You will need: (1) a Google account to run Colab; (2) LLM access. We use AI Verde ([https://chat.cyverse.ai](https://chat.cyverse.ai)) by default. Any OpenAI-compatible provider also works, and the notebook shows how to switch; (3) an eBird API key (free). Request one before you start at [https://ebird.org/api/keygen](https://ebird.org/api/keygen). You need to be signed in to an eBird account. |

In this lab we build an **agent** that helps someone decide where to go birding and what birds they might see once they get there. It answers with real, recent sightings from [eBird](https://ebird.org), the citizen science database run by the Cornell Lab of Ornithology. An agent is an LLM that can call tools in a loop: it reads the question, decides whether it needs a tool, reads the result, and then calls another tool or writes its answer.

The lab is Part 1 of the notebook. Just follow along, running every cell. You do not need to write any code.

**Open the lab notebook:** [Module2_Bird_Spot_Finder_Agent_Starter.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module2/Module2_Bird_Spot_Finder_Agent_Starter.ipynb)

### Notebook Flow Summary

1. Set up your keys and choose a model
2. Look at the eBird API yourself, before giving it to an agent
3. Turn the API calls into tools the agent can use
4. Build the agent with `create_agent()` and ask it questions
5. Give the agent a tool for looking up places by name
6. Ask questions that are not straightforward, and see where the agent struggles

All instructions, 👀 What you should see notes, and 🤔 Predict before you run prompts are in the notebook.

| WHAT TO SUBMIT |
| :-- |
| Nothing separate for the lab. Part 1 is in the same notebook as the hands-on activity, so your Part 1 outputs are submitted with it. Keep them visible. |


## c. Hands-on Project: Extend Your Agent (~2 hours)

In this activity you continue in the same notebook with Part 2. You extend the agent from the lab, give it better instructions, and give it a new ability of your own choosing.

### What to do

1. **Add a tool for rare birds.** Write the docstring and the eBird call for `notable_sightings`, run the check cell, and give the tool to the agent.
2. **Write an improved system prompt.** Give your agent a personality, a rule for questions that have nothing to do with birds, and one rule of your own.
3. **Give your agent a new ability.** Pick one new tool, such as a weather forecast, sunrise and sunset times, hotspot details, or a search by species, or come up with your own. Write it, test it with questions, then fill in the results table and reflection.

| WHAT TO SUBMIT |
| :-- |
| **Add to GitHub**: the `.ipynb` file with Part 1 and Part 2 complete. All cells must be run with their output visible. Do not submit a notebook with empty output cells. Your Task 3 results table and reflection are filled in inside the notebook. Filename: `Module2_[YourName].ipynb`. |


## d. Project proposal and peer review (~1 hr)

### Part 1: Discussion Post with Project Proposal

Your discussion post will be a Project Outline for your final agent proposal.  It should contain the following sections.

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
your task experience — and explain why.

**Section 4 — Primary Architectural Trade-Off**

* Identify the single most significant trade-off you are accepting with your design choices.
A trade-off involves two competing properties — not just a limitation. Example: 'By
selecting ReAct over ToT, I prioritize lower token cost and faster inference time,
accepting a lower ceiling on reasoning depth for multi-hypothesis tasks. This is
appropriate given the intended deployment in a high-volume commercial context where
inference cost is a primary constraint.'
* The Architectural Specification Brief produced must document your reasoning across all six dimensions

| HINT |
| :-- |
| The most common task error is describing what the agent will do rather than why the architecture is appropriate for it. 'The agent will retrieve legal documents and analyze them for compliance issues' describes a capability. 'ReAct is more appropriate than CoT for this agent because compliance analysis requires iterative retrieval — each retrieved document may reveal a new clause requiring a subsequent targeted search — which CoT cannot support because it has no mechanism for tool invocation' describes an architectural justification. The rubric rewards the latter. |

### Part 2: Give feedback to two classmates on their proposal

👁️‍🗨️ (Write language about providing thoughtful feedback to two peers on their proposals)

| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in LMS Peer Discussion thread. 150–200 words. Due before the reply deadline. |
| **Two Peer Replies**: each ≥100 words, substantive engagement as specified above. Due by the module deadline. |

***

Created: 05/13/2026 (C. Lizárraga) <br>
Updated: 09/29/2026 (M. Yung)



<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Journey-to-AI-Agency.png" width=900>

## a. Self-Check Prompts [~30 min]

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've  learned. If you're unsure how to answer, revisit the relevant reading before continuing.

1. In your own words, explain the key structural difference between Chain-of-Thought and ReAct. What specific capability does ReAct add, and what is the computational cost of that addition?
2. Sketch a diagram showing the information flow through a tool-calling agent during a single reasoning episode. Your diagram must include: (a) the LLM backbone, (b) the tool registry, (c) the action executor, (d) the memory module, and (e) the direction and content of information passing between each pair of components.
3. Identify two concrete task characteristics that would cause you to select Tree of Thoughts over ReAct. Explain your reasoning.

## b. Lab Exercise (~2 hrs)

In this lab we build an **agent** that helps someone decide where to go birding and what birds they might see once they get there. A user can ask "Where can I go birding near Tucson this weekend?" and the agent answers with real, recent sightings from [eBird](https://ebird.org), the citizen science database run by the Cornell Lab of Ornithology. We build it with LangChain.

### Requirements
+ A free Google account for Google Colab
+ An API key for LLM access. The notebooks use [AI Verde](https://chat.cyverse.ai) by default, but you can bring your own API key as well
+ An eBird API key (free). Request one before you start at [https://ebird.org/api/keygen](https://ebird.org/api/keygen). You need to be signed in to an eBird account

**Open the lab notebook in Colab:** [Module2_Birding_Agent_Starter.ipynb](https://colab.research.google.com/github/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module2/Module2_Birding_Agent_Starter.ipynb) (or [view it on GitHub](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module2/Module2_Birding_Agent_Starter.ipynb))

**Save your own copy before you start.** The notebook opens as a read-only copy, so Colab will not save your changes to it. Choose **File**, then **Save a copy in Drive**. Your copy opens in a new tab. Work in that copy, and when you are done, choose **File**, then **Download**, then **Download .ipynb** to get the file you submit.

### What you'll do
The lab is Part 1 of the notebook. Just follow along, running every cell. You do not need to write any code.

+ Try the eBird API yourself, before giving it to an agent
+ Turn the API calls into tools the agent can use
+ Build the agent and give it the tools
+ Ask the agent questions, see where it struggles, and improve it

| WHAT TO SUBMIT |
| :-- |
| Nothing separate for the lab. Part 1 is in the same notebook as the hands-on activity, so your Part 1 outputs are submitted with it. Keep them visible. |


## c. Hands-on Project: Extend Your Agent (~2 hours)

In this activity you continue in the same notebook with Part 2. You extend the agent from the lab, give it better instructions, and give it a new ability of your own choosing.

### What you'll do
+ Help your agent find rare birds
+ Give your agent a personality, and better judgment for questions it cannot answer well
+ Give your agent a new ability of your own choosing

| WHAT TO SUBMIT |
| :-- |
| **Add to GitHub**: the `.ipynb` file with Part 1 and Part 2 complete. All cells must be run with their output visible. Do not submit a notebook with empty output cells. Your results table and reflection are filled in inside the notebook. Filename: `Module2_[YourName].ipynb`. |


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



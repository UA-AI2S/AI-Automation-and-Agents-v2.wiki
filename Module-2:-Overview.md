## Agent Reasoning Architectures and Tool Integration
***

***

<details>
  <summary><b>Instructor Introduction</b></summary>
  
Module 1 established the theoretical and conceptual groundwork for the course: students
engaged with the foundational definitions of an AI agent (Wooldridge & Jennings, 1995), explored
the four core properties of weak agency (autonomy, social ability, reactivity, pro-activeness),
examined the Belief-Desire-Intention (BDI) cognitive architecture, and were introduced to the
LangChain framework and the ReAct loop as a contemporary engineering instantiation of agent
principles.

Module 2 advances the trajectory from conceptual understanding to applied analysis and design.
The central question animating this module is: How do modern LLM-based agents reason and
act? Students systematically examine the major reasoning paradigms that govern how agents
decompose complex tasks, select and invoke external tools, and iteratively refine their outputs.
In the self-paced format, this progression unfolds across six sequenced units — from reading
comprehension and retrieval practice, through hands-on implementation, to trace evaluation and
architectural design.

Subsequent modules will build on this foundation, extending into multi-agent coordination,
memory architectures, and production deployment considerations.

</details

***

## Learning Objectives

### Tier 1 -  Units: 1-2 
* LO 1 Define and distinguish the four primary LLM agent reasoning paradigms — Chain-of-Thought
(CoT), ReAct (Reason + Act), Tree of Thoughts (ToT), and Language Agent Tree Search (LATS)
— specifying their structural assumptions, inference-time computational requirements, and the
categories of tasks for which each is theoretically best suited.
Key References: Wei et al. (2022); Yao et al. (2022, 2023); Zhou et al. (2023) | Module Skills: MS 2.1
* LO 2 Explain the mechanics of the ReAct (Reason + Act) interleaving pattern, tracing the sequence of
thought generation, tool action invocation, and observation integration that constitutes a complete
agent reasoning episode, including the conditions under which the loop terminates appropriately.
Key References: Yao et al. (2022); LangChain Documentation | Module Skills: MS 2.1, MS 2.3
* LO 3 Identify the functional components of a tool-calling agent architecture — specifically the LLM
backbone, the tool registry, the action executor, and the memory module — and accurately
describe the information flow between these components during a single task episode.
Key References: Wooldridge & Jennings (1995); Yao et al. (2022); LangChain Docs
 
### Tier 1
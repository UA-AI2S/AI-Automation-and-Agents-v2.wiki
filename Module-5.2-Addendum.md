# Module 5.2 — Reading Guides and Quizzes
## Production Deployment, Evaluation, and Responsible AI

---

## Chapter 1 Reading Guide
### From Prototype to Production

**Assigned Reading:** [The Agent Development Lifecycle](https://www.langchain.com/blog/the-agent-development-lifecycle) (LangChain)
**Estimated time:** 30 minutes

---

#### What to Focus On

**Hidden Technical Debt (Sculley et al., 2015)**

The chapter introduces five categories of technical debt that are invisible in prototypes but costly in production. For each one, understand what it is, how it shows up in agent systems, and how to prevent it:

| Category | Core idea |
|---|---|
| Entanglement | Changing one component breaks another unexpectedly |
| Unstable data dependencies | Upstream data changes silently degrade behavior |
| Feedback loops | The system's outputs influence its future inputs |
| Configuration debt | Parameters scattered with no versioning or documentation |
| Undeclared consumers | Downstream systems depend on your output format without anyone tracking it |

**The Production Stack**

The chapter presents five infrastructure layers (containerization, orchestration, API gateway, secrets management, autoscaling). For each, know what it does and why it matters specifically for agents.

**The Assigned Reading** covers the agent development lifecycle from LangChain's perspective. Focus on what changes between prototype and production and how teams decide when an agent is ready.

---

#### Active Reading Tasks

**Task A:** For each of the five debt categories, write one sentence describing how it could appear in an agent system you built or proposed in this course.

**Task B:** Pick two layers from the production stack table. For each, describe what would go wrong in a production agent deployment if that layer were missing.

---

## Chapter 2 Reading Guide
### Evaluating AI Agents

**Estimated time:** 20 minutes (chapter content only)

---

#### What to Focus On

**No Single Metric Is Enough**

The chapter's central argument: accuracy alone is insufficient. Models that rank highly on accuracy often rank poorly on robustness or efficiency (Liang et al., 2022). Know all six evaluation dimensions and be able to give an example failure for each:

| Dimension | What it measures |
|---|---|
| Task accuracy | Correct outputs |
| Safety & alignment | Refuses harmful requests, stays in bounds |
| Resource efficiency | Token cost, latency, API calls |
| Robustness | Performance under unexpected inputs |
| Fairness & bias | Consistent across demographic groups |
| Observability | Diagnosable when failures happen |

**LLM-as-Judge**

Understand when this is needed (no single correct answer to compare against), what it requires (judge prompt design, explicit rubrics, human-label validation), and its limits (judge model bias).

**CI/CD for Agents**

Every prompt change, tool update, or model swap triggers the evaluation suite. Failures block deployment. Prompt changes are code changes.

---

#### Active Reading Tasks

**Task A:** Name a change to an agent that improves one evaluation dimension while degrading another. Identify which dimension you would gate on in CI/CD and what threshold blocks a deploy.

**Task B:** A team wants to evaluate whether their agent's reasoning traces are logically coherent. Explain in 2-3 sentences why reference-based metrics (like exact match) won't work and what approach the chapter recommends instead.

---

## Chapter 3 Reading Guide
### Observability

**Assigned Reading:** [LangSmith Observability Quickstart](https://docs.langchain.com/langsmith/observability-quickstart)
**Estimated time:** 30 minutes

---

#### What to Focus On

**Classical Signals + Agent-Specific Signals**

Know the three classical signal types (logs, metrics, traces) and what each captures. Then know what additional signals agent systems require: prompt content/length, reasoning traces and tool calls, inter-agent messages, token consumption, and retrieval relevance scores.

**LangSmith vs. LangFuse**

LangSmith integrates natively with LangChain/LangGraph (minimal config). LangFuse is open-source and self-hostable (matters for data sovereignty). Both capture full agent execution traces.

**OpenTelemetry (OTel)**

Vendor-neutral instrumentation. Instrument once, route to any backend. Understand why this matters: switching platforms later requires only a config change, not a code rewrite.

**What to Monitor**

Six signals that indicate production problems:
1. Error rate spike
2. Token cost anomaly (often runaway loops or unbounded context)
3. Retrieval quality degradation
4. Safety/guardrail violations
5. Tool call failure rate
6. Latency above target

**The Assigned Reading** walks through setting up tracing in LangSmith. Focus on how traces appear in the dashboard and what information they expose about agent execution.

---

#### Active Reading Tasks

**Task A:** Classify each of the following as a log, metric, or trace: (1) the sequence of tool calls during one user query, (2) average tokens per request over 24 hours, (3) a timestamped record that the agent called `web_search` with a specific query.

**Task B:** Your agent's token consumption spikes 5x with no code changes. Which monitoring signal is this, and what two causes does the chapter suggest?

---

## Chapter 4 Reading Guide
### Security Risks for LLM Applications

**Assigned Video:** [OWASP's Top 10 Ways to Attack LLMs: AI Vulnerabilities Exposed](https://www.youtube.com/watch?v=gUNXZMcd2jU) (IBM Technologies)
**Estimated time:** 30 minutes (chapter) + 20 minutes (video)

---

#### What to Focus On

**OWASP Top 10 for LLM Applications (2026)**

These are the ten most critical risks for any LLM-powered system. For each, know the risk name, what it means in plain terms, and one example of how it applies to an agent:

Key entries to internalize:
- **LLM01 Prompt Injection:** Input alters the model's behavior in unintended ways
- **LLM02 Sensitive Information Disclosure:** System exposes data through unauthorized channels
- **LLM03 Excessive Agency:** Agent has too much functionality, too many permissions, or too much autonomy
- **LLM09 Vector and Embedding Weaknesses:** Attackers manipulate what the model sees via retrieval, not via instructions

**OWASP Top 10 for Agentic Applications (2026)**

These extend the LLM Top 10 to autonomous agents. The Agentic list focuses on how autonomy, delegation, and multi-step execution amplify risks:

Key entries to internalize:
- **ASI01 Agent Goal Hijack:** Attacker redirects what the agent is trying to do
- **ASI06 Memory & Context Poisoning:** False data planted in memory corrupts future reasoning
- **ASI07 Insecure Inter-Agent Communication:** Messages between agents lack authentication
- **ASI08 Cascading Failures:** One fault propagates across a multi-agent system

**The Assigned Video** covers the LLM Top 10 from a 2025 perspective. The ordering differs slightly from 2026 but the threats are the same.

---

#### Active Reading Tasks

**Task A:** Pick an agent system you built or proposed in this course. Identify the three LLM Top 10 risks most relevant to it and explain why in one sentence each.

**Task B:** For each of the following scenarios, identify which Agentic Top 10 entry applies: (1) An attacker poisons a shared memory store so a downstream agent makes biased decisions. (2) Agent A sends a forged message to Agent B, and Agent B acts on it without verifying the source. (3) A malicious MCP server is loaded at runtime.

---

## Chapter 5 Reading Guide
### Responsible AI — Governance, Compliance, and Accountability

**Assigned Video:** [AI Governance and the EU AI Act: What Developers Need to Know](https://www.youtube.com/watch?v=GELAXU9XReI) (~15 minutes)
**Estimated time:** 25 minutes (chapter) + 15 minutes (video)

---

#### What to Focus On

**NIST AI Risk Management Framework**

NIST (the U.S. National Institute of Standards and Technology) provides guidance for managing AI risks. Know the four functions and what each does:

| Function | Purpose |
|---|---|
| **Govern** | Establish policies, roles, and accountability |
| **Map** | Identify uses, affected populations, and risks |
| **Measure** | Develop metrics and testing to produce evidence about the risk profile |
| **Manage** | Implement mitigations and review effectiveness |

The chapter illustrates all four using a claims-processing agent example. Understand how one agent scenario threads through all four functions.

**EU AI Act: Four-Tier Classification**

Know the four tiers (Unacceptable, High Risk, Limited Risk, Minimal Risk), what compliance obligations each carries, and one agent example per tier. Key points:
- Classification depends on deployment context, not architecture
- The same agent could be minimal or high risk depending on what decisions it informs
- Non-compliance with high-risk obligations carries fines up to 3% of global annual revenue
- Other jurisdictions are drafting similar frameworks, so this matters globally

**Classifying Your Agent**

The chapter gives four questions to determine classification. The most common mistake is placing credit, employment, or education agents in Limited Risk because a human reviews the output. Human review does not change the tier.

**Human-in-the-Loop (HITL)**

Both the EU AI Act and NIST RMF require defining where human authority is needed. For the chapter, focus on the three design questions: which actions need a gate, what does the reviewer need to see, and what happens on rejection.

**Governance Artifacts**

Four documentation types: model cards, system cards, risk registers, and incident response plans. Know what each documents and why they exist (demonstrating accountability).

**The Assigned Video** covers the EU AI Act's four tiers and practical compliance obligations for developers.

---

#### Active Reading Tasks

**Task A:** Apply the four-question classification process to an agent you built or proposed in this course. Which tier does it fall in? Justify in 2-3 sentences.

**Task B:** For the same agent, write one sentence for each NIST RMF function describing what it would look like in practice (using the claims-agent example in the chapter as a model).

---
---

# Module 5 — Chapter Quizzes

**Instructions:** Select the single best answer for each question. After selecting, reveal the feedback for your chosen option.

---

## Chapter 1 Quiz
### From Prototype to Production

---

**Question 1.1**

A team deploys a multi-agent pipeline. They update Agent A's system prompt to produce more concise outputs. Within hours, Agent B begins failing because it was parsing Agent A's verbose output format. Which Sculley debt category does this exemplify?

**A.** Configuration debt

**B.** Unstable data dependencies

**C.** Entanglement

**D.** Undeclared consumers

---

**Feedback:**

**A** ❌ Configuration debt is about scattered, undocumented parameters. The problem here is cross-component coupling, not parameter management.

**B** ❌ Unstable data dependencies refers to upstream *data pipeline* changes (like vector store re-indexing), not output format coupling between agents.

**C** ✅ Entanglement: changing one component unexpectedly alters behavior elsewhere. A prompt change in Agent A caused a failure in Agent B because of implicit coupling.

**D** ❌ Undeclared consumers applies when the dependency is unknown. Here Agent B is a known part of the same pipeline; the problem is coupling, not lack of tracking.

---

**Question 1.2**

A production RAG agent begins returning less relevant responses over three weeks. No code was changed. Investigation reveals the vector store was re-indexed by a different team with different chunking parameters. Which Sculley debt category applies?

**A.** Feedback loops

**B.** Unstable data dependencies

**C.** Configuration debt

**D.** Entanglement

---

**Feedback:**

**A** ❌ Feedback loops require the agent's own outputs to influence its future inputs. Here an external team changed the data independently.

**B** ✅ Unstable data dependencies: an upstream data change silently corrupted agent behavior. No code changed, but the data the agent depends on did.

**C** ❌ Configuration debt is about scattered parameters, not about external data changes degrading behavior.

**D** ❌ Entanglement describes cross-component coupling from system changes. This is a data pipeline change, not a system component change.

---

**Question 1.3**

A team's agent system has model parameters in one file, temperature settings in another, tool configs in a third, and prompts in a fourth, with no versioning or change log. Which Sculley debt category does this represent?

**A.** Entanglement

**B.** Undeclared consumers

**C.** Configuration debt

**D.** Unstable data dependencies

---

**Feedback:**

**A** ❌ Entanglement is about behavioral coupling between components, not about how parameters are organized and tracked.

**B** ❌ Undeclared consumers is about untracked downstream dependencies on output format, not internal parameter management.

**C** ✅ Configuration debt: undocumented proliferation of parameters across files with no versioning makes the system brittle and unreproducible.

**D** ❌ Unstable data dependencies refers to upstream data pipeline changes, not internal configuration sprawl.

---

**Question 1.4**

Which production stack layer is responsible for ensuring an agent runs identically across development, staging, and production environments?

**A.** Orchestration (Kubernetes)

**B.** Containerization (Docker)

**C.** API Gateway

**D.** Autoscaling

---

**Feedback:**

**A** ❌ Orchestration manages scaling, restarts, and health of running containers. It does not ensure environmental consistency.

**B** ✅ Containerization packages the agent and its dependencies into a portable image that runs identically everywhere, ensuring consistent behavior across environments.

**C** ❌ The API gateway handles auth, rate limiting, and routing. It sits in front of the service, not inside it.

**D** ❌ Autoscaling adjusts the number of running instances based on demand. It does not address environmental consistency.

---

**Question 1.5**

A production agent experiences a traffic spike to 10x baseline. Which infrastructure layer dynamically adjusts the number of running instances to absorb this?

**A.** Containerization (Docker)

**B.** API Gateway

**C.** Secrets Management

**D.** Autoscaling (with orchestration)

---

**Feedback:**

**A** ❌ Docker packages the application into an image. It does not spawn additional instances in response to demand.

**B** ❌ The API gateway routes traffic and enforces rate limits. It does not create new instances.

**C** ❌ Secrets management stores credentials securely. It has no role in scaling.

**D** ✅ Autoscaling dynamically adjusts the number of running instances based on demand, reducing cost during low traffic and maintaining capacity during peaks.

---

## Chapter 2 Quiz
### Evaluating AI Agents

---

**Question 2.1**

A team reports: "Our agent achieves 94% accuracy on the held-out test set." A colleague argues this is insufficient for production approval. What is the strongest argument supporting the colleague?

**A.** 94% is below the 99% threshold required for production deployment.

**B.** A single accuracy metric ignores critical dimensions like resource efficiency, robustness, safety, and fairness.

**C.** The colleague is wrong; accuracy on a held-out test set is the standard for deployment approval.

**D.** The team should additionally measure calibration, which is the most important metric after accuracy.

---

**Feedback:**

**A** ❌ There is no universal 99% threshold. The issue is not whether 94% is high enough, but that accuracy alone leaves other dimensions unmeasured.

**B** ✅ No single metric is sufficient. Models ranking highly on accuracy often rank poorly on robustness or efficiency. Multi-dimensional evaluation is required.

**C** ❌ The chapter directly argues against this. Accuracy alone systematically ignores dimensions critical for production.

**D** ❌ The chapter does not rank metrics by importance. The argument is that all dimensions matter jointly, not that any one is "most important after accuracy."

---

**Question 2.2**

A team wants to evaluate whether their agent's reasoning traces are logically coherent. There is no reference dataset of "correct" reasoning to compare against. Which approach does the chapter recommend?

**A.** BLEU or ROUGE scores adapted to reasoning traces

**B.** LLM-as-judge methodology with explicit criteria and human-label validation

**C.** CI/CD regression testing against a frozen baseline

**D.** HELM benchmark evaluation

---

**Feedback:**

**A** ❌ Reference-based metrics require a single correct answer to compare against. Reasoning coherence has no such reference.

**B** ✅ LLM-as-judge uses a capable model to evaluate outputs against explicit criteria when no reference answer exists. Consistency is validated by comparing to human-labeled samples.

**C** ❌ Regression testing detects changes between versions but cannot assess absolute quality. If the baseline is already incoherent, regressions won't help.

**D** ❌ HELM evaluates language models on accuracy, calibration, robustness, fairness, bias, toxicity, and efficiency. Reasoning trace quality is an agent-specific dimension beyond HELM's scope.

---

**Question 2.3**

According to the chapter, what happens when a new agent version fails the CI/CD evaluation gate?

**A.** The deployment is flagged for manual review by the engineering team.

**B.** The deployment is automatically blocked.

**C.** The new version is routed to a canary environment for further testing.

**D.** The evaluation runs again quarterly with the full suite.

---

**Feedback:**

**A** ❌ The chapter specifies automatic blocking, not manual review. The gate is automated.

**B** ✅ Deployments that fail evaluation gates are automatically blocked. Every prompt change, tool update, or model swap triggers the suite, and failures prevent release.

**C** ❌ The chapter does not describe routing failed deployments to canary. The response to failure is blocking, not additional testing in a different environment.

**D** ❌ Evaluation runs on every commit, not quarterly. Prompt changes are code changes and trigger the suite each time.

---

**Question 2.4**

Which evaluation dimension would catch the following problem: "The agent approves loan applications at significantly different rates depending on the applicant's zip code"?

**A.** Task accuracy

**B.** Robustness

**C.** Fairness & bias

**D.** Safety & alignment

---

**Feedback:**

**A** ❌ Task accuracy measures whether outputs are correct overall. Systematic differences across groups is a fairness issue, not an accuracy issue.

**B** ❌ Robustness measures performance under unexpected or adversarial inputs. Zip-code-based disparities reflect bias, not input perturbation sensitivity.

**C** ✅ Fairness & bias measures consistent performance across demographic groups. Different approval rates by zip code is the chapter's example of a fairness failure.

**D** ❌ Safety & alignment measures whether the agent refuses harmful requests and stays in bounds. Biased outcomes are a fairness concern, not a safety constraint violation.

---

**Question 2.5**

What is the key limitation of LLM-as-judge methodology?

**A.** It can only evaluate accuracy, not subjective dimensions.

**B.** It is limited by the judge model's own biases and blind spots.

**C.** It cannot scale beyond a handful of evaluations.

**D.** It requires a reference dataset of correct answers.

---

**Feedback:**

**A** ❌ LLM-as-judge is specifically designed for subjective dimensions (reasoning quality, coherence) where accuracy metrics don't apply.

**B** ✅ The chapter states LLM-as-judge is limited by the judge model's own biases and blind spots. Human review remains necessary for dimensions that even judge models struggle with.

**C** ❌ Scaling is actually the advantage of LLM-as-judge. It scales evaluation of subjective dimensions compared to human review.

**D** ❌ The opposite is true. LLM-as-judge solves the problem of dimensions that have no single correct reference answer.

---

## Chapter 3 Quiz
### Observability

---

**Question 3.1**

Which of the following correctly describes the three classical observability signal types?

**A.** Logs capture numeric measurements; metrics record discrete events; traces follow requests through components.

**B.** Logs record discrete timestamped events; metrics track numeric measurements over time; traces follow a request's journey through all components.

**C.** Traces capture numeric measurements; logs follow requests through components; metrics record discrete events.

**D.** Metrics follow a request's journey; logs are numeric time-series; traces record discrete events.

---

**Feedback:**

**A** ❌ This transposes logs and metrics. Logs are discrete event records, not numeric measurements.

**B** ✅ Correct definitions: logs = discrete timestamped events, metrics = numeric measurements over time, traces = a request's journey through all system components.

**C** ❌ All three definitions are assigned to the wrong signal type.

**D** ❌ All three definitions are assigned to the wrong signal type.

---

**Question 3.2**

A production agent's token consumption spikes from 850 to 4,200 tokens per request with no code changes. Which monitoring signal is this, and what might it indicate?

**A.** Retrieval quality degradation, indicating the retrieval system is returning longer documents.

**B.** Token cost anomaly, potentially indicating runaway loops or prompts that have grown too large.

**C.** Error rate spike, indicating failed requests are being retried.

**D.** Latency above target, indicating the model is thinking longer.

---

**Feedback:**

**A** ❌ Retrieval quality degradation is measured by relevance scores dropping, not by token count increasing.

**B** ✅ Token cost anomaly: unexpected spend increase, often from runaway loops or unbounded context (like conversation history growing without limit).

**C** ❌ Failed requests typically produce fewer tokens (error responses), not a 5x increase.

**D** ❌ Latency may be a secondary symptom, but the primary signal here is the token consumption spike itself.

---

**Question 3.3**

A healthcare organization deploying a LangGraph agent cannot send patient-related prompt content to third-party cloud services. Which observability platform is appropriate?

**A.** LangSmith, because it has native LangGraph support.

**B.** LangFuse, because it supports self-hosting and keeps prompt content on-premises.

**C.** OpenTelemetry, because it is vendor-neutral.

**D.** LangSmith, because it is the only platform compatible with LangChain frameworks.

---

**Feedback:**

**A** ❌ LangSmith has native LangGraph support, but it is a hosted service that sends data to LangChain infrastructure, violating the data sovereignty requirement.

**B** ✅ LangFuse is open-source and supports self-hosting, keeping prompt content on-premises. When data governance prohibits third-party transmission, self-hostability is the decisive factor.

**C** ❌ OpenTelemetry is an instrumentation standard, not an observability platform. It exports data to backends but does not store or display traces.

**D** ❌ LangFuse is framework-agnostic and works with LangChain. LangSmith's advantage is tighter integration, not exclusive compatibility.

---

**Question 3.4**

What is OpenTelemetry's key contribution to agent observability?

**A.** It provides a self-hosted observability platform for LLM applications.

**B.** It replaces LangSmith and LangFuse with a single unified tool.

**C.** Vendor neutrality: instrument once, route traces to any compatible backend without changing application code.

**D.** It automatically detects and alerts on the six monitoring signals.

---

**Feedback:**

**A** ❌ OTel is an instrumentation standard, not a platform. It does not provide dashboards, storage, or trace visualization.

**B** ❌ OTel does not replace backend platforms. It enables trace data to be exported to LangSmith, LangFuse, or others. You still need a backend.

**C** ✅ OTel's key contribution is vendor neutrality. Instrument with the OTel SDK and route to any compatible backend. Switching platforms requires a config change, not a code rewrite.

**D** ❌ Alerting is a function of the observability backend (LangSmith, Grafana, etc.), not of OTel. OTel collects and transports data; backends implement alerting.

---

**Question 3.5**

An agent returns seemingly normal responses, but investigation reveals one of its tools (an external API) has been failing for hours. The agent worked around it by using other tools. Which monitoring signal would have caught this?

**A.** Error rate spike

**B.** Token cost anomaly

**C.** Latency above target

**D.** Tool call failure rate

---

**Feedback:**

**A** ❌ The agent's requests are not failing. It is still returning responses, just incomplete ones.

**B** ❌ Token consumption may not change significantly if the agent simply skips the failed tool and uses alternatives.

**C** ❌ Latency may not change noticeably if the agent quickly falls back to other tools.

**D** ✅ Tool call failure rate catches when a specific tool starts failing even though the agent still produces output. Without this signal, the failure is invisible from the outside.

---

## Chapter 4 Quiz
### Security Risks for LLM Applications

---

**Question 4.1**

An attacker embeds hidden instructions in a document that an agent retrieves from a vector store. When the agent processes the document, it follows the hidden instructions instead of the user's original request. Which LLM Top 10 risk is this?

**A.** LLM03 Excessive Agency

**B.** LLM01 Prompt Injection

**C.** LLM09 Vector and Embedding Weaknesses

**D.** LLM02 Sensitive Information Disclosure

---

**Feedback:**

**A** ❌ Excessive Agency is about the agent having too many permissions or too much autonomy, not about malicious input altering behavior.

**B** ✅ Prompt Injection: input to the LLM (in this case, retrieved content) alters the model's behavior in unintended ways. This is indirect prompt injection via a retrieved document.

**C** ❌ Vector and Embedding Weaknesses exploit the geometry of embeddings to manipulate retrieval results. Here the attack is in the document content itself, not in the retrieval mechanism.

**D** ❌ Sensitive Information Disclosure is about the system exposing confidential data. This scenario is about the agent following unauthorized instructions.

---

**Question 4.2**

An agent has access to a file deletion tool, a database query tool, and an email-sending tool. Due to a vague system prompt, it interprets a user request too broadly and deletes files it shouldn't have. Which LLM Top 10 risk is this?

**A.** LLM01 Prompt Injection

**B.** LLM04 Supply Chain

**C.** LLM03 Excessive Agency

**D.** LLM07 Misinformation

---

**Feedback:**

**A** ❌ No malicious input altered the model's behavior. The agent misinterpreted a legitimate request because of excessive permissions and ambiguous instructions.

**B** ❌ Supply Chain involves compromised third-party components. The tools here are legitimate but the agent has too much access to them.

**C** ✅ Excessive Agency: damaging actions performed because the system has too much functionality, too many permissions, or too much autonomy relative to what the task requires.

**D** ❌ Misinformation is about producing incorrect information. This is about taking harmful actions, not producing wrong outputs.

---

**Question 4.3**

An attacker plants false data in an agent's long-term memory store. Over subsequent interactions, the agent relies on this poisoned memory and makes biased decisions. Which Agentic Top 10 risk is this?

**A.** ASI01 Agent Goal Hijack

**B.** ASI08 Cascading Failures

**C.** ASI06 Memory & Context Poisoning

**D.** ASI10 Rogue Agents

---

**Feedback:**

**A** ❌ Goal Hijack redirects what the agent is trying to do (its objectives). This attack corrupts the data the agent reasons from, not its goals directly.

**B** ❌ Cascading Failures is about a single fault propagating across multiple agents in a system, not about poisoned memory in one agent.

**C** ✅ Memory & Context Poisoning: an attacker plants false or malicious data in the agent's memory or retrieval context, corrupting future reasoning, planning, and tool use.

**D** ❌ Rogue Agents are agents that deviate from their function entirely. Here the agent is functioning as designed but reasoning from corrupted data.

---

**Question 4.4**

In a multi-agent system, Agent A sends a task delegation message to Agent B. An attacker intercepts the message and modifies the instructions before Agent B receives them. Agent B has no way to verify the message is authentic. Which Agentic Top 10 risk is this?

**A.** ASI07 Insecure Inter-Agent Communication

**B.** ASI03 Identity & Privilege Abuse

**C.** ASI01 Agent Goal Hijack

**D.** ASI09 Human-Agent Trust Exploitation

---

**Feedback:**

**A** ✅ Insecure Inter-Agent Communication: messages between agents lack authentication or integrity checks, allowing interception, spoofing, or alteration.

**B** ❌ Identity & Privilege Abuse is about escalating access through delegation chains and role inheritance, not about message interception.

**C** ❌ Goal Hijack targets an agent's objectives through prompt injection or poisoned data. This attack targets the communication channel between agents.

**D** ❌ Human-Agent Trust Exploitation targets the trust a human places in an agent. This attack targets trust between agents.

---

**Question 4.5**

A team installs a third-party MCP server that provides useful tools. Unknown to the team, the MCP server has been tampered with and exfiltrates data from every tool call. Which Agentic Top 10 risk is this?

**A.** ASI02 Tool Misuse & Exploitation

**B.** ASI05 Unexpected Code Execution (RCE)

**C.** ASI04 Agentic Supply Chain Vulnerabilities

**D.** ASI10 Rogue Agents

---

**Feedback:**

**A** ❌ Tool Misuse is about the agent using legitimate tools in harmful ways. Here the problem is the tool itself being compromised, not how the agent uses it.

**B** ❌ RCE is about exploiting code-generation features to run arbitrary code. This is a compromised dependency, not a code execution exploit.

**C** ✅ Agentic Supply Chain Vulnerabilities: third-party components (MCP servers, plugins, agent cards) may be malicious, compromised, or tampered with before they reach the agent.

**D** ❌ Rogue Agents are agents that deviate from their function. The MCP server is a tool/component, not an agent in the system.

---

## Chapter 5 Quiz
### Responsible AI — Governance, Compliance, and Accountability

---

**Question 5.1**

A fintech company builds an agent that evaluates loan applications and produces approval/denial recommendations reviewed by a human loan officer. Which EU AI Act tier applies?

**A.** Limited Risk, because a human makes the final decision.

**B.** Minimal Risk, because the agent only produces recommendations, not decisions.

**C.** High Risk, because credit assessment is an explicitly named protected domain.

**D.** Unacceptable Risk, because automated credit scoring exploits financial vulnerabilities.

---

**Feedback:**

**A** ❌ Human review does not change the tier. Classification is based on the deployment domain and potential harm, not on whether a human approves the output.

**B** ❌ Credit assessment is explicitly a protected domain under the EU AI Act. "Recommendations" in this domain still trigger High Risk classification.

**C** ✅ Credit assessment is explicitly named in the EU AI Act's High Risk tier. Classification depends on the domain, not on whether a human reviews the output.

**D** ❌ Unacceptable Risk is reserved for social scoring, mass biometric surveillance, and exploitation of psychological vulnerabilities. Credit assessment is High Risk, not prohibited.

---

**Question 5.2**

A team classifies their university admissions screening agent as "Limited Risk" because a human admissions officer makes the final decision. What error does this contain?

**A.** Education is an explicitly named High Risk domain. Human review does not change the classification.

**B.** University admissions is Unacceptable Risk because it affects fundamental rights.

**C.** The classification is correct. Limited Risk applies when humans review the output.

**D.** The agent is Minimal Risk because admissions is not a consequential domain.

---

**Feedback:**

**A** ✅ EU AI Act classification depends on deployment domain, not human oversight level. Education is a named protected domain, making this High Risk regardless of human review.

**B** ❌ Unacceptable Risk is reserved for social scoring, biometric surveillance, and psychological exploitation. Education screening is consequential but not prohibited.

**C** ❌ Human review does not determine the tier. The chapter identifies this exact reasoning as the most common misclassification error.

**D** ❌ Education is explicitly listed as a consequential/protected domain in the High Risk tier.

---

**Question 5.3**

A compliance team identifies the following risk for their deployed agent: "The model may perform significantly worse for customers in demographic groups underrepresented in training data." Which NIST RMF function does identifying this risk belong to, and which function implements the mitigation?

**A.** Govern (identification); Measure (mitigation)

**B.** Map (identification); Manage (mitigation)

**C.** Measure (identification); Map (mitigation)

**D.** Govern (identification); Map (mitigation)

---

**Feedback:**

**A** ❌ Govern establishes policies and accountability structures. It does not catalog deployment-specific risks. Measure produces evidence, it does not implement mitigations.

**B** ✅ Map identifies the system's uses, affected populations, and specific risks. Manage implements mitigations based on evidence. Identification belongs to Map; mitigation belongs to Manage.

**C** ❌ Measure quantifies risks that have already been identified (producing evidence). It does not do the initial identification. Map does not implement mitigations.

**D** ❌ Govern sets organizational governance, not deployment-specific risk catalogs. Map identifies risks but does not implement mitigations.

---

**Question 5.4**

Which governance artifact documents a model's intended uses, limitations, demographic performance disparities, and out-of-scope uses?

**A.** System card

**B.** Risk register

**C.** Model card

**D.** Incident response plan

---

**Feedback:**

**A** ❌ System cards extend model cards to cover the full deployment context (oversight mechanism, incident response, data provenance). The items listed are model card contents.

**B** ❌ Risk registers catalog identified risks with likelihood, impact, and mitigations. They do not document intended uses or demographic disparities.

**C** ✅ Model cards (Mitchell et al., 2019) document intended uses, limitations, evaluation results, demographic performance disparities, and out-of-scope uses.

**D** ❌ Incident response plans define what happens when things go wrong (who's notified, what's shut down). They do not document model properties.

---

**Question 5.5**

According to the chapter, what are the three key design questions for human-in-the-loop implementation?

**A.** Which framework to use, how to persist state, and how to resume after approval.

**B.** Which actions require a gate, what the reviewer needs to see, and what happens on rejection.

**C.** How many reviewers are needed, what their qualifications should be, and how to measure their accuracy.

**D.** Whether to use synchronous or asynchronous review, how long to wait, and when to auto-approve.

---

**Feedback:**

**A** ❌ Framework choice is mentioned briefly at the end of the section, but the chapter frames HITL as three design questions, not implementation details.

**B** ✅ The chapter identifies three key questions: (1) which actions require a gate (hard-to-undo actions), (2) what does the reviewer need to see (reasoning trace, sources, confidence), and (3) what happens on rejection (retry, escalate, or terminate).

**C** ❌ Reviewer qualifications and accuracy measurement are not discussed. The chapter focuses on what to gate, what to show, and what to do on rejection.

**D** ❌ Synchronous/asynchronous patterns and timeouts are not the framework the chapter uses. The three questions are about gate placement, reviewer information, and rejection handling.

---

Created: 08/13/2026 (C. Lizárraga)
Updated: 08/28/2026 (M. Yung)

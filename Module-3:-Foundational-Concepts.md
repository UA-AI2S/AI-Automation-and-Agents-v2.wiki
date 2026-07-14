
## AI with Memory & Integrations: Memory Architectures and Retrieval-Augmented Generation

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI-RAG-and-Memory-Landscape.png" width=900>

***

## Executive Summary

Module 3 of AI Automation and Agents addresses the most consequential limitation of the
reasoning agents you built in Module 2: they do not remember. Every conversation begins
from scratch. Every query is answered exclusively from knowledge frozen at the model's
training cutoff. For any real-world deployment — a professional assistant operating on
organizational documents, a customer support agent drawing on a proprietary knowledge
base, a research tool processing recent literature — this is a disqualifying constraint. Module
3 eliminates it by teaching you to design, implement, optimize, and evaluate memory
architectures and Retrieval-Augmented Generation pipelines that give agents persistent,
updatable, grounded knowledge.

**Three critical takeaways define the module's contribution to your professional
development:**
* The parametric/non-parametric distinction is the foundational concept of the entire
module. Parametric memory is what the model knows from training — fixed, frozen, and
potentially outdated. Non-parametric memory is what the agent retrieves at inference
time from external knowledge stores — dynamic, updatable, and domain-specific. Every
technical decision in this module — which embedding model, which vector store, which
chunking strategy, which memory type — is an engineering decision about how to make
non-parametric memory reliable, fast, and accurate enough for professional use.
* RAG pipeline design is a six-stage engineering discipline, not a single API call.
Document ingestion, text splitting, embedding generation, vector store indexing,
similarity retrieval, and augmented generation are six structurally distinct stages, each
with independent design decisions that propagate downstream consequences. A
chunking strategy chosen at Stage 2 determines the granularity of information available
to Stage 5 retrieval. A retrieval method chosen at Stage 5 determines whether Stage 6
generation has sufficient context to answer without hallucinating. Understanding each
stage's decision space is the prerequisite for diagnosing and fixing RAG failures.
* RAGAS transforms RAG evaluation from subjective impression to structured,
reproducible diagnosis. The four RAGAS metrics — faithfulness, answer relevance,
context precision, and context recall — give you a quantitative vocabulary for identifying
exactly which pipeline component is failing and why. This vocabulary is not academic: it
is what you will use to communicate RAG system quality to non-technical stakeholders,
to prioritize remediation effort, and to demonstrate improvement after a change. The
RAGAS Evaluation Report and Remediation Design Brief produced in this module are
the highest-weighted assessments in Module 3 for precisely this reason.

By the end of this module, you will have implemented a complete end-to-end RAG pipeline,
configured four types of conversational memory and measured their token consumption,
optimized retrieval quality through systematic parameter variation, evaluated a real system
using RAGAS metrics, diagnosed and prioritized failure modes, and produced a Memory
Architecture Specification Brief for a realistic professional use case — the architectural
foundation that Module 4's multi-agent systems will build upon.

***

## Conceptual Landscape

The Module 3 source readings collectively establish five interconnected frameworks that address
a single overarching question: how do AI agents access, retain, and reason over knowledge that
was not encoded in their training parameters? The answers span foundational theory (parametric
vs. non-parametric memory), architectural engineering (the six-stage RAG pipeline), systems
design (conversational memory management), optimization methodology (retrieval and context
window engineering), and empirical quality assurance (RAGAS evaluation). Each framework is
presented below with the analytical depth required for the assessments in this module.

***

## Theme 1: The Parametric/Non-Parametric Distinction — The Foundational Architecture of Agent Knowledge

Lewis et al. (2020) introduced Retrieval-Augmented Generation as a solution to a precise
problem: large language models encode vast factual knowledge in their parameters during
training, but this knowledge is static, potentially outdated, and inaccessible to external verification
or update. For knowledge-intensive NLP tasks — question answering, fact verification, document-
grounded dialogue — parametric knowledge alone produces answers that may be confidently
wrong. RAG augments the generative process with a retrieval component that dynamically
fetches relevant documents at inference time, grounding the model's generation in retrieved
evidence rather than in potentially stale training data.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Two-Classes-of-LLM-Memory.png" width=800>

Bommasani et al. (2021), in the Stanford CRFM foundation models report, provide the broader
theoretical context: the capabilities and limitations of foundation models are deeply shaped by the
training data distribution and the model's capacity to generalize from it. RAG is, in their framing,
an architectural strategy for extending a foundation model's effective knowledge boundary beyond
what can be efficiently encoded in parameters — a particularly important capability for the long
tail of specialized, proprietary, or dynamic knowledge that characterizes professional deployment
environments.

>[!NOTE]
> THE PROFESSIONAL IMPERATIVE
> Every organization that deploys AI agents in knowledge-intensive contexts faces the same
> core problem: the agent's parametric knowledge does not include the organization's internal
> documents, policies, proprietary data, or recent developments. RAG is the current production-
> standard solution to this problem. As of 2024–2025, it is the dominant pattern for enterprise
> AI deployment (Gao et al., 2023). A practitioner who cannot design and evaluate a RAG
> pipeline is not yet equipped for production AI work in any knowledge-intensive domain.


**References**

* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Bommasani, R., Hudson, D. A., Adeli, E., Altman, R., Arora, S., von Arx, S., ... & Liang, P. (2021). [On the opportunities and risks of foundation models](https://arxiv.org/pdf/2108.07258). arXiv preprint arXiv:2108.07258.

***

## Theme 2: The Six-Stage RAG Pipeline — Architecture, Design Decisions, and Downstream Consequences

Gao et al. (2023), in the most comprehensive survey of the RAG literature to date, identify three
evolutionary RAG paradigms — Naive RAG, Advanced RAG, and Modular RAG — that represent
increasing sophistication in pipeline design. However, all three paradigms share the same six
functional stages. Understanding these stages and the design decisions made at each is the
prerequisite for understanding the differences between paradigms and for diagnosing failures in
any RAG system.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/SIx-Functional-Stages-RAG.png" width=800>

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Three-RAG-Paradigms2.png" width=800>


**References**
* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.
* LangChain Documentation — [Document Loaders](https://docs.langchain.com/oss/python/integrations/document_loaders), [Text Splitters](https://docs.langchain.com/oss/python/integrations/splitters), [Vector Stores](https://docs.langchain.com/oss/python/integrations/vectorstores), [RetrievalQA](https://docs.langchain.com/oss/python/integrations/retrievers)

***

## Theme 3: Conversational Memory Management — Four Types, Four Trade-off Profiles

An agent without memory cannot maintain context across conversation turns. Every exchange
begins from scratch — the agent has no record of what was discussed, decided, or discovered in
previous turns. For most professional applications — a document-review assistant, a research
helper, a customer support agent — this statelessness produces frustrating, repetitive interactions
that violate basic expectations of conversational coherence. LangChain provides four distinct
memory types that address this problem with different engineering trade-offs. Selecting the right
memory type for a given use case requires understanding these trade-offs precisely.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Four-LangChain-Memory-Types.png" width=800>

**LangGraph State Schema as an Alternative Memory Architecture**

LangChain's ConversationChain provides a simplified single-agent memory interface.
LangGraph, LangChain's framework for stateful multi-agent systems (introduced in Module 4),
exposes a more explicit state schema that manages memory as a typed, structured graph node
rather than as an opaque memory object. For production systems, the LangGraph state schema
approach is preferable because it makes memory state explicit, testable, and auditable —
properties that are essential for production reliability and for compliance with interpretability
requirements such as the EU AI Act's Article 13.

> [!NOTE]
> **MEMORY TYPE SELECTION IS A COST-QUALITY TRADE-OFF** <br>
> The memory type decision is not 'which memory type is best?' — it is 'which trade-off profile
> matches this use case's constraints?' A conversational agent for a medical record review use
> case has different requirements than a general customer support agent: the medical use case
> requires complete fidelity (ConversationBufferMemory or EntityMemory) and will accept
> higher token cost; the customer support use case serves thousands of long conversations
> daily and cannot sustain the token cost of full buffer memory (ConversationSummaryMemory
> or VectorStoreRetrieverMemory). The Module 3 Memory Configuration Lab requires you to
> demonstrate both implementations and measure the quantitative difference in token
> consumption at 4 and 8 conversation turns.

**References**

* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.
* LangChain Documentation — [`ConversationChain`](https://reference.langchain.com/python/langchain-classic/chains/conversation/base/ConversationChain), [Memory Types](https://docs.langchain.com/oss/python/concepts/memory), [LangGraph
State Schema](https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph)

***

## Theme 4: Retrieval Optimization and Context Window Management

The context window of an LLM backbone is a finite resource. Every token consumed by retrieved
context is a token unavailable for the user's query, prior conversation history, system instructions,
and the model's own generated response. Managing this finite resource — deciding what to
include, at what granularity, and through what retrieval strategy — is the optimization discipline
that separates high-quality RAG systems from low-quality ones. Module 3 addresses this through
two complementary optimization dimensions: chunking strategy selection and retrieval method
selection.

**Chunking Strategy Selection**

Chunking is the most consequential single decision in RAG pipeline design (Gao et al., 2023).
The chunk size and overlap parameters, and the splitting logic used, determine the granularity of
information available to the retriever. Four primary chunking strategies exist:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Chunking-Strategy-Selection.png" width=800>

**Retrieval Method Selection and Context Compression**

Beyond chunking, two further optimization levers determine context quality:

* **Similarity Search vs. Maximum Marginal Relevance (MMR):** Standard similarity search
retrieves the k chunks most semantically similar to the query — but if the corpus contains near-
duplicate content (e.g., the same policy statement repeated across multiple documents), all k
retrieved chunks may be near-identical, providing redundant context. MMR balances similarity
to the query with dissimilarity to already-retrieved chunks, producing a diverse set of relevant
context. MMR is preferred whenever the corpus has significant redundancy or whenever diverse
perspectives on a query are desirable.
* **Metadata Filtering:** Vector store metadata (document date, author, category, section header)
can be used as pre-retrieval filters: 'retrieve only from documents tagged as Policy documents
published after 2023.' Metadata filtering dramatically reduces the search space and improves
precision for queries with implicit temporal or categorical constraints that are not captured in the
query embedding.
* **Re-ranking:** Post-retrieval re-ranking applies a cross-encoder model (more accurate but more
expensive than the bi-encoder used for initial retrieval) to re-score and re-order the initially
retrieved chunks before context injection. Re-ranking is an Advanced RAG technique that
significantly improves retrieval precision at the cost of additional inference time.
* **Context Compression (LLMLingua):** Context compression tools such as LLMLingua use a
small LLM to compress each retrieved chunk by removing sentences that are not relevant to the
specific query, before injecting into the generation context. This reduces context tokens while
preserving information density — a particularly valuable optimization for chunks retrieved from
long documents where only a portion of the chunk content is relevant to the specific query.

| **THE OPTIMIZATION EXPERIMENT LOGIC** <br>
| The Session 3 Optimization Experiment Lab is structured as controlled scientific inquiry: vary one parameter at a time (chunk size: 256 vs. 512 tokens; retrieval method: similarity vs. MMR), hold all others constant, and measure the impact on RAGAS metrics. This structure is not
pedagogically arbitrary — it is the correct professional practice for RAG optimization. In production, practitioners who vary multiple parameters simultaneously cannot attribute performance changes to specific design decisions. Systematic single-variable experimentation produces transferable knowledge about the corpus-architecture relationship that remains valid even when the corpus is updated. |

**References:**

* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32. Sections 5 (Advanced RAG patterns)
* LangChain Expression Language [LCEL Documentation](https://www.langchain.com/blog/langchain-expression-language)
* Es, S., James, J., Anke, L. E., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158) (for optimization feedback loops)

***

## Theme 5: RAGAS Evaluation — From Subjective Impression to Structured, Reproducible Diagnosis

Es et al. (2023) introduced RAGAS (RAG Assessment) to address a persistent problem in RAG
development: evaluation was subjective, inconsistent, and expensive. Practitioners relied on
human judgment to assess answer quality, but human judgment is slow, expensive, and difficult
to reproduce across evaluators or time periods. RAGAS provides four automated metrics
computed from the retrieved context, the generated answer, and optionally a ground-truth
reference answer — enabling rapid, reproducible, and actionable evaluation that can be
integrated into a CI/CD pipeline for continuous quality monitoring.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Four-RAGAS-Metrics.png" width=800>

**The Three Principal RAG Failure Modes**

RAGAS metrics map systematically to three classes of RAG system failure, each with a distinct
diagnostic signature and a distinct remediation strategy:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Three-RAG-Failure-Modes.png" width=800>

The RAGAS Evaluation Report (LO 3.8, 25% of module grade) requires you to apply this
diagnostic framework to a deliberately degraded RAG system — one exhibiting at minimum two
failure modes — by running a structured evaluation protocol, producing a written report that ranks
failure severity and justifies a prioritized remediation plan. The Remediation Design Brief (20% of
module grade) then operationalizes the highest-priority remediation: specifying exactly what will
change in the pipeline, predicting the expected RAGAS metric improvement, and identifying the
leading indicator that would confirm the remediation's success in a follow-up evaluation.


**References:**
* Es, S., James, J., Anke, L. E., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158) 
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.


***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga)


<!--
OLD
## 1. Executive Summary
Module 3 represents a fundamental paradigm shift from "passive" Large Language Models (LLMs)—which excel at discrete, stateless tasks—to "stateful" agents capable of autonomous problem-solving. While traditional AI requires constant human direction, the architectures detailed in this briefing utilize sophisticated memory systems and external tool integrations to execute complex, multi-step goals.The objective of this module is to move beyond basic prompting to the engineering of personalized, persistent, and context-aware AI experiences. By synthesizing Retrieval-Augmented Generation (RAG) with the Model Context Protocol (MCP), developers will transform standalone models into agents that can reason, plan, and act within heterogeneous enterprise environments.

## 2. Module 3 Specific Skills Development
| Skill | Description | 
| :-- | :-- |
| 3.1 Vector Embedding and Semantic Retrieval | Implement text embedding pipelines and configure vector stores for high-dimensional semantic retrieval. |
| 3.2 RAG Pipeline Design and Configuration | "Architect end-to-end RAG workflows while justifying choices in chunking, embedding, and retrieval patterns." |
| 3.3 Conversational Memory Management | Integrate specific memory modules into LangChain and LangGraph to balance context fidelity with latency. |
| 3.4 Context Window Optimization and Token Budget Management | "Manage finite context windows through advanced chunking, filtering, and compression to maintain coherence." |
| 3.5 RAG System Quality Evaluation | Design and execute evaluation protocols using RAGAS and human rubrics to remediate production failure modes.|

## 3. Foundations of Agentic Memory and Context Engineering

Context Engineering  is the technical discipline of dynamically assembling and managing information within an LLM’s context window to enable agents to  remember, learn, and personalize  interactions. This process is the bridge between a static model and a stateful agent.Architects must distinguish between two information sources:
* **Parametric Memory:**  The internal, frozen weights of the model acquired during pre-training.
* **Non-Parametric Memory:**  The external, dynamic information provided at inference time via retrieval systems or session history.To create persistent AI experiences, developers must manage the "context window" with precision. Because every token consumed has a financial and performance cost, context engineering ensures that the most relevant state is maintained without exceeding the model's finite processing limits.

## 4. Retrieval-Augmented Generation (RAG) Architecture

RAG architecture provides an agent with the equivalent of an open-book exam, allowing it to supplement prior knowledge with specific, real-time data. A production-ready RAG workflow involves:
* **Ingestion and Document Loading:**  Connecting to disparate data sources.
* **Text Splitting/Chunking:**  Applying strategies such as fixed-size, recursive, semantic, or  sentence-window  splitting to preserve context.
* **Embedding Generation:**  Utilizing models like OpenAI Ada-002 to transform text into high-dimensional vectors.
* **Vector Store Management:**  Indexing and storing embeddings in systems like FAISS, Chroma, or Pinecone.
* **Retrieval and Generation:**  Querying the store and passing the results to the LLM.Architects must choose between  Similarity search  (finding the closest matches) and  **Maximum Marginal Relevance (MMR)**. MMR is critical for production systems because it re-ranks results to balance relevance with diversity, effectively preventing the "echo chamber" effect where an agent receives redundant information that wastes the token budget.

## 5. Conversational Memory Management and Optimization

In agentic workflows, memory is not just a log; it is a managed state. Students must demonstrate competency in integrating these modules with  **LangChain’s ConversationChain**  and  **LangGraph’s state schema**.

**Memory Archetypes**
* **ConversationBufferMemory:**  Maintains the raw, literal history of the exchange.
* **ConversationSummaryMemory:**  Condenses history into a distilled narrative, preserving long-term context at a lower token cost.
* **ConversationEntityMemory:**  Tracks specific facts and entities mentioned in a session, essentially building a dynamic knowledge graph of the conversation.
* **VectorStoreRetrieverMemory:**  Allows the agent to query the entire history of past interactions using semantic search.

**Optimization Strategies**

To maintain performance in high-stakes environments, practitioners must implement:
* **Token Budget Management:**  Precise tracking of prompt overhead.
* **Context Compression:**  Using tools like  **LLMLingua**  to strip redundant tokens without losing semantic intent.
* **Metadata Filtering and Re-ranking:**  Improving retrieval precision by filtering for document attributes (e.g., date, source) before the LLM processes the data.

## 6. Agent Tools and Interoperability: The Model Context Protocol (MCP)

Tools are external programs—calculators, search engines, or API connectors—that extend an agent's capability to act. The  **Model Context Protocol (MCP)**  is a breakthrough for interoperability, providing a standardized framework to connect agents to high-value external systems across  **heterogeneous environments**. MCP eliminates the need for custom "glue code" for every integration. Best practices for tool design require providing the agent with precise, unambiguous descriptions. This allows the model to reason about its own capabilities and execute tasks in a self-directed fashion.

## 7. Quality Evaluation and Security Considerations

Evaluating a RAG system requires an analytical rigor that goes beyond "vibe checks." Architects must weigh automated metrics against human judgment to determine production readiness.

**The RAGAS Framework and Human Evaluation**

Evaluations must utilize the four core RAGAS metrics:
* **Faithfulness:**  Ensuring the answer is derived strictly from the retrieved context (to prevent hallucinations).
* **Answer Relevance:**  Measuring how directly the response addresses the prompt.
* **Context Precision:**  Assessing the quality of the top-ranked retrieved results.
* **Context Recall:**  Checking if the system retrieved all necessary info for a complete answer.Crucially, automated RAGAS scores must be paired with  **human evaluation rubrics**. In high-stakes compliance contexts, practitioners should prioritize  **Faithfulness**  over Relevance to ensure the agent does not stray from the ground truth.

**Production Security and Failure Modes**

Connecting agents to enterprise systems via MCP creates a significant  **blast radius**  if not secured. Architects must proactively identify and remediate production-blocking risks, including:
* **Hallucination:**  Generating false data that appears plausible.
* **Retrieval Failure:**  Missing the critical document required for the task.
* **Context Irrelevance:**  Overwhelming the context window with noise, leading to degraded reasoning.

## 8. Conclusion: Path Toward Autonomous Problem-Solving

The synthesis of memory, RAG, and MCP interoperability marks the transition from building interactive "chatbots" to architecting true "agents." By mastering these patterns, learners move into the realm of autonomous problem-solving. Professional success in this module is defined by the ability to move beyond implementation to objective, evidence-based architectural selection—choosing the right memory and retrieval patterns based on the specific constraints of the production environment.

-->

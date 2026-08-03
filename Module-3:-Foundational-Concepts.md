
## AI with Memory & Integrations: Memory Architectures and Retrieval-Augmented Generation

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/AI-RAG-and-Memory-Landscape.png" width=900>

***

## Executive Summary

Module 3 addresses the most consequential limitation of the reasoning agents you built in Module 2: they do not remember. Every conversation begins from scratch, answered exclusively from knowledge frozen at training cutoff. This module eliminates that constraint by teaching you to design, implement, optimize, and evaluate memory architectures and Retrieval-Augmented Generation (RAG) pipelines that give agents persistent, updatable, grounded knowledge.


The Module 3 source readings collectively establish five interconnected frameworks that address
a single overarching question: how do AI agents access, retain, and reason over knowledge that
was not encoded in their training parameters? The answers span foundational theory (parametric
vs. non-parametric memory), architectural engineering (the six-stage RAG pipeline), systems
design (conversational memory management), optimization methodology (retrieval and context
window engineering), and empirical quality assurance (RAGAS evaluation). 


## a. Chapter 1: Parametric vs. Non-Parametric Memory

### i. Chapter 1 Lesson (~8 min)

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


### ii. Learning Resources
* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Bommasani, R., Hudson, D. A., Adeli, E., Altman, R., Arora, S., von Arx, S., ... & Liang, P. (2021). [On the opportunities and risks of foundation models](https://arxiv.org/pdf/2108.07258). arXiv preprint arXiv:2108.07258.

**Reading 3 - Bommasani et al. (2021): Foundation Models [~8 min]**
* Bommasani, R. et al. (2021). On the opportunities and risks of foundation models.
arXiv:2108.07258. 
   * Read: Section 2.1 only - parametric vs. non-parametric knowledge in foundation models.
   * Extract: The precise definition of parametric knowledge (encoded in model weights, fixed at training time) vs. non-parametric knowledge (stored externally, retrievable at inference time, updatable without retraining). Write one concrete example from a domain you work in -
healthcare, legal, finance, education - where non-parametric memory would be essential and parametric memory alone would be insufficient.

**Video 1: "[What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=T-D1OfcDW1M)"** - IBM Technology (~6 min)
   * Watch focus: RAG concept and how RAG is used with LLMs.

###  iii. Chapter 1 Quiz


## b. Chapter 2: The Six-Stage RAG Pipeline — Architecture, Design Decisions, and Downstream Consequences

### i. Chapter 2 Lesson (~8 min)

Gao et al. (2023), in the most comprehensive survey of the RAG literature to date, identify three
evolutionary RAG paradigms — Naive RAG, Advanced RAG, and Modular RAG — that represent
increasing sophistication in pipeline design. However, all three paradigms share the same six
functional stages. Understanding these stages and the design decisions made at each is the
prerequisite for understanding the differences between paradigms and for diagnosing failures in
any RAG system.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/SIx-Functional-Stages-RAG.png" width=800>

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Three-RAG-Paradigms2.png" width=800>


### ii. Learning Resources
* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.
* LangChain Documentation — [Document Loaders](https://docs.langchain.com/oss/python/integrations/document_loaders), [Text Splitters](https://docs.langchain.com/oss/python/integrations/splitters), [Vector Stores](https://docs.langchain.com/oss/python/integrations/vectorstores), [RetrievalQA](https://docs.langchain.com/oss/python/integrations/retrievers)


**Reading 1 - Lewis et al. (2020): The Original RAG Paper [~12 min]**
* Lewis, P. et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP
tasks. NeurIPS 2020. 
   * Read: Abstract + Sections 1–2 (introduction to RAG models)
   * Extract: (1) What problem does RAG solve that a parametric-only LLM cannot? (2) What are thetwo distinct memory components in the RAG architecture (parametric memory = model weights; non-parametric memory = retrieval index)? (3) What is the formal definition of RAG as Lewis et al. describe it - a combination of what two types of component?

**Video 2: "[RAG Explained For Beginners](https://www.youtube.com/watch?v=_HQ2H_0Ayy0)"** - KodeKloud (~10 min)
   * Watch focus: The full RAG pipeline - document ingestion, text splitting, embedding generation,
vector store indexing, semantic retrieval, and augmented generation - with the visual diagrams.
Pause at each pipeline stage and fill in that stage's cell in your template before continuing.
   * Diagram target: After Video 2, your template must show all six pipeline stages, the data format at
the input and output of each stage (raw text → chunks → embeddings → index → retrieved
chunks → augmented prompt → answer), and the name of the LangChain component
responsible for each stage (PyPDFLoader, RecursiveCharacterTextSplitter, embedding model,
Chroma, retriever, RetrievalQA chain).

### iii. Chapter 2 Quiz

***

## c. Chapter 3: Conversational Memory Management — Four Types, Four Trade-off Profiles

### i. Chapter 3 Lesson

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


### ii. Learning Resources

* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.
* LangChain Documentation — [`ConversationChain`](https://reference.langchain.com/python/langchain-classic/chains/conversation/base/ConversationChain), [Memory Types](https://docs.langchain.com/oss/python/concepts/memory), [LangGraph
State Schema](https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph)

**Reading 4 - LangChain Memory Conceptual Guide [~10 min]**
* LangChain Documentation: Memory conceptual guide - ConversationBufferMemory,
ConversationSummaryMemory, ConversationEntityMemory,
VectorStoreRetrieverMemory. [python.langchain.com/docs/concepts/memory]
   * Read the full Memory section of the LangChain Conceptual Guide. Focus on: (1) how each of the
four memory types stores and retrieves context; (2) the token cost implications of each type
across a multi-turn conversation; (3) the scenarios in which each type is optimal.
   * Create a personal reference table while reading: four rows (one per memory type), three columns - storage mechanism, token cost profile, optimal deployment scenario. This table is the primary
study aid for the Unit 2 quiz's memory comparison questions.

**Video 3: "[Memory in LangChain](https://www.youtube.com/watch?v=70lqvTFh_Yg)"** - Eden Marco (~20 min)
   * Watch focus: Deepdive breakdown of all memory LangChain types with examples for easier digestion. 
   * After Video 3, add the token cost data from the video demonstrations to your personal reference table from Reading 4. You should now have a complete four-row reference table populated from both the documentation and the video examples.

### iii. Chapter 3 Quiz

***

## d Chapter 4: Retrieval Optimization and Context Window Management

### i. Chapter 4 Lesson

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

### ii. Learning Resources

* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32. Sections 5 (Advanced RAG patterns)
* LangChain Expression Language [LCEL Documentation](https://www.langchain.com/blog/langchain-expression-language)
* Es, S., James, J., Anke, L. E., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158) (for optimization feedback loops)

**Reading 2 - Gao et al. (2023): RAG Survey [~15 min]**
* Gao, Y. et al. (2023). Retrieval-augmented generation for large language models: A
survey. arXiv:2312.10997. 
   * Read: Sections 1–3 (Introduction, Background, and RAG Framework).
   * Extract: (1) The six stages of the RAG pipeline as Gao et al. enumerate them. (2) The distinction between naive RAG, advanced RAG, and modular RAG - which does this module's lab implement? (3) The two main retrieval quality dimensions (context precision and context recall)
and how each maps to a specific pipeline design decision.

### iii. Chapter 4 Quiz

***

## e. Chapter 5: RAGAS Evaluation — From Subjective Impression to Structured, Reproducible Diagnosis

### i. Chapter 5 Lesson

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


### ii. Learning Resources

* Es, S., James, J., Anke, L. E., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158) 
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.

**Reading 5 - Es et al. (2023): RAGAS Framework [~5 min]**
* Es, S. et al. (2023). RAGAS: Automated evaluation of retrieval augmented generation.
arXiv:2309.15217. 
   * Read: Abstract + Sections 1–2. This is a preview read - you will apply RAGAS in detail in Unit 5.
Your goal here is to understand what the four RAGAS metrics (faithfulness, answer relevance,
context precision, context recall) measure and why automated evaluation of RAG systems is non-
trivial.
   * Extract: What does each of the four RAGAS metrics measure, in one sentence each? Which
metric captures the failure mode of an LLM generating a plausible answer that contradicts the
retrieved source documents?

### iii. Chapter 5 Quiz


***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga)
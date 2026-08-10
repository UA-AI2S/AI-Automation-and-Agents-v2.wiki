<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Path-to-AI-Memory.png" width=900>

## a. Chapter 1: Parametric vs. Non-Parametric Memory

### i. Chapter 1 Lesson (~12 min)

LLMs are trained on vast amounts of information, but that knowledge is frozen at training time and can't be updated without expensive retraining. This "frozen" knowledge is known as parametric memory, permanantly encoded in the the model weights during training. 

For tasks that require current or very specialized information, that frozen knowledge isn't enough. Models will hallucinate: generating answers that sound confident but are factually wrong or outdated.

Non-parametric memory solves this by storing knowledge outside the model, in documents, databases, or files that can be updated, verified, and tailored to a specific domain or organization. Unlike parametric memory, it can be regularly updated with new information the model was never trained on.

Retrieval-Augmented Generation (RAG) introduced by Lewis at al. is one of the most widely used forms of non-parametric memory in production AI systems, in which relevant documents are retrieved from an external knowledge store at the moment a question is asked and passed to the model as context — so answers are grounded in current, verifiable evidence.

| | Parametric Memory | Non-Parametric Memory |
| :-- | :-- | :-- |
| **Summary** | • Knowledge is encoded in the model's weights during training and frozen at cutoff<br>• Broad but shallow in specialized domains; updating requires retraining | • Knowledge is stored externally in documents, databases, or APIs<br>• Scoped to your domain and updated without retraining |
| **How reliable it is** | • Cannot be directly audited; sources cannot be traced to a specific document<br>• Failure mode: hallucination — confident generation of plausible but incorrect content | • Fully auditable — retrieved documents can be cited, inspected, and their provenance verified<br>• Failure modes: retrieval failure — correct documents not retrieved; context overflow — too much irrelevant context |
| **When to use it** | Suitable for general reasoning, language tasks, and domains where training data is comprehensive and current | Required for organizational knowledge bases, recent information, proprietary data, and compliance-sensitive domains |

Bommasani et al. (2021), in the Stanford CRFM foundation models report, provide the broader
theoretical context: the capabilities and limitations of foundation models are deeply shaped by the
training data distribution and the model's capacity to generalize from it. RAG is, in their framing,
an architectural strategy for extending a foundation model's effective knowledge boundary beyond
what can be efficiently encoded in parameters — a particularly important capability for the specialized, proprietary, or dynamic knowledge that characterizes professional deployment environments.

>[!NOTE]
> Every organization that deploys AI agents in knowledge-intensive contexts faces the same
> core problem: the agent's parametric knowledge does not include the organization's internal
> documents, policies, proprietary data, or recent developments. RAG is the current production-
> standard solution to this problem.


### ii. Learning Resources
* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Bommasani, R., Hudson, D. A., Adeli, E., Altman, R., Arora, S., von Arx, S., ... & Liang, P. (2021). [On the opportunities and risks of foundation models](https://arxiv.org/pdf/2108.07258). arXiv preprint arXiv:2108.07258.

**Video 1: "[What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=T-D1OfcDW1M)"** - IBM Technology (~6 min)
   * Watch focus: RAG concept and how RAG is used with LLMs.

###  iii. Chapter 1 Quiz

***

## b. Chapter 2: The Six-Stage RAG Pipeline — Architecture, Design Decisions, and Downstream Consequences

### i. Chapter 2 Lesson (~8 min)

Gao et al. (2023), in their survey of the RAG literature, identify three
evolutionary RAG paradigms — Naive RAG, Advanced RAG, and Modular RAG — that represent
increasing sophistication in pipeline design. However, all three paradigms share the same six
functional stages. Understanding these stages and the design decisions made at each is the
foundation for diagnosing failures in any RAG system.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/SIx-Functional-Stages-RAG.png" width=800>

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Three-RAG-Paradigms2.png" width=800>


### ii. Learning Resources
* Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., ... & Kiela, D. (2020). [Retrieval-augmented generation for knowledge-intensive nlp tasks](https://proceedings.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf). Advances in neural information processing systems, 33, 9459-9474.
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.
* LangChain Documentation — [Retrieval Guide](https://docs.langchain.com/oss/python/deepagents/retrieval), [Document Loaders](https://docs.langchain.com/oss/python/integrations/document_loaders), [Text Splitters](https://docs.langchain.com/oss/python/integrations/splitters), [Vector Stores](https://docs.langchain.com/oss/python/integrations/vectorstores), [RetrievalQA](https://docs.langchain.com/oss/python/integrations/retrievers)


**Video 2: "[RAG Explained For Beginners](https://www.youtube.com/watch?v=_HQ2H_0Ayy0)"** - KodeKloud (~10 min)
   * Watch focus: The full RAG pipeline - document ingestion, text splitting, embedding generation,
vector store indexing, semantic retrieval, and augmented generation.

**Reading 1: [Langchain Retrieval Documentation](https://docs.langchain.com/oss/python/deepagents/retrieval)**
+ Take note of the different building blocks LangChain provides for RAG (document loaders, text splitters, embedding models, vector stores, retrievers) and map them to the stages of the RAG pipeline.

### iii. Chapter 2 Quiz

***

## c. Chapter 3: Conversational Memory Management — Four Types, Four Trade-off Profiles

### i. Chapter 3 Lesson

An agent without memory cannot maintain context across conversation turns. Every exchange begins from scratch — the agent has no record of what was discussed, decided, or discovered in previous turns. For most professional applications — a document-review assistant, a research helper, a customer support agent — this statelessness produces frustrating, repetitive interactions that violate basic expectations of conversational coherence.

Modern LangChain addresses this through `RunnableWithMessageHistory`, the current production-standard interface for injecting conversation history into any LCEL (LangChain Expression Language) chain. The legacy `ConversationChain` class has been deprecated; all new implementations must use `RunnableWithMessageHistory` from `langchain_core.runnables.history`, paired with a `BaseChatMessageHistory` backend such as `InMemoryChatMessageHistory`. This architectural shift aligns memory management with the composable, type-safe LCEL paradigm introduced in LangChain v0.2 and is the only supported approach as of 2025.

**The Modern Memory Architecture: `RunnableWithMessageHistory`** <br>
The fundamental building block of modern LangChain memory is a three-component assembly:
* A ChatPromptTemplate with a MessagesPlaceholder — reserves a named slot in the prompt where the conversation history is injected at inference time.
* An LCEL chain (prompt | llm) — the stateless processing pipeline.
* `RunnableWithMessageHistory` as a wrapper — binds a session-aware history retrieval function to the chain, automatically reading prior messages from the history store and appending new turns after each invocation.

Session identity is passed at invocation time via a config dictionary ({"configurable": {"session_id": "<id>"}}), enabling a single chain instance to serve multiple concurrent, isolated conversations without any shared mutable state.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/The_Four_Memory_Patterns.png" width=800>

**Persistent Memory Across Sessions** <br>
All four patterns above are in-process and ephemeral — history is lost when the Python process terminates. Production deployments require a durable `BaseChatMessageHistory` backend, typically a database-backed implementation (PostgreSQL, MongoDB, Redis) or a file-based intermediate. LangChain provides first-party integrations for several backends (e.g., `RedisChatMessageHistory`, `SQLChatMessageHistory`). The pattern is identical: substitute the backend class in the get_session_history factory; the `RunnableWithMessageHistory` wrapper is unchanged. For GDPR-compliant deployments, the clear() method on any `BaseChatMessageHistory` instance provides the required right-to-erasure capability.

**LangGraph State Schema as a Production-Grade Alternative** <br>
For multi-agent systems and complex orchestration workflows, LangGraph (introduced in Module 4) manages conversation state as a typed, structured graph node rather than an opaque history object. The LangGraph state schema approach makes memory state explicit, inspectable, testable, and auditable — properties essential for production reliability and for compliance with interpretability requirements such as the EU AI Act's Article 13. For single-agent conversational applications, `RunnableWithMessageHistory` is sufficient; for multi-agent pipelines, prefer LangGraph's state management.



> [!NOTE]
> **MEMORY PATTERN SELECTION IS A COST-QUALITY TRADE-OFF** <br>
> The memory pattern decision is not "which pattern is best?" — it is "which trade-off profile matches this use case's constraints?" A conversational agent for medical record review has different requirements than a customer support bot: the medical use case requires complete fidelity (Buffer Memory) and will accept higher token cost per turn; the customer support use case serves thousands of long conversations daily and cannot sustain unbounded token growth (Window or Hybrid Memory). The Module 3 Memory Configuration Lab requires you to implement both Buffer and Summary patterns using RunnableWithMessageHistory and measure the quantitative difference in token consumption at 4 and 8 conversation turns, then justify the pattern selection for two contrasting deployment scenarios.

### ii. Learning Resources


* LangChain Documentation — [`RunnableWithMessageHistory`](https://reference.langchain.com/python/langchain-core/runnables/history/RunnableWithMessageHistory)
* [Memory Conceptual Guide](https://docs.langchain.com/oss/javascript/concepts/memory), LangGraph State Schema 
* LangChain Tutorials — Lesson 8: [Memory & Context Management](https://langchain-tutorials.com/lessons/langchain-essentials/lesson-8)
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.
* [LangGraph State Schema](https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph)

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

> [!NOTE]
> **Practitioner tip:** <br>
> When optimizing RAG, vary one parameter at a time (chunk size, retrieval method). Hold all others constant, and measure the impact on RAGAS metrics (covered in Chapter 5).
> If you vary multiple 
> parameters simultaneously, you cannot attribute performance changes to specific design decisions.

### ii. Learning Resources

* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32. Sections 5 (Advanced RAG patterns)
* LangChain Expression Language [LCEL Documentation](https://www.langchain.com/blog/langchain-expression-language)
* Es, S., James, J., Anke, L. E., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158) (for optimization feedback loops)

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

### ii. Learning Resources

* Es, S., James, J., Anke, L. E., & Schockaert, S. (2024, March). [RAGAS: Automated evaluation of retrieval augmented generation](https://aclanthology.org/2024.eacl-demo.16.pdf). In Proceedings of the 18th conference of the european chapter of the association for computational linguistics: system demonstrations (pp. 150-158) 
* Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., ... & Wang, H. (2023). [Retrieval-augmented generation for large language models: A survey](https://arxiv.org/pdf/2312.10997). arXiv preprint arXiv:2312.10997, 2(1), 32.

**Reading 5 - Es et al. (2023): RAGAS Framework [~10 min]**
* Es, S. et al. (2023). RAGAS: Automated evaluation of retrieval augmented generation.
arXiv:2309.15217. 
   * Read: Section 3: Evaluation Strategies. 
   * Extract: What does each of the four RAGAS metrics measure (faithfulness, answer relevance, context precision, context recall)?\
   * Which metric captures the failure mode of an LLM generating a plausible answer that contradicts the retrieved source documents?

### iii. Chapter 5 Quiz


***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga)
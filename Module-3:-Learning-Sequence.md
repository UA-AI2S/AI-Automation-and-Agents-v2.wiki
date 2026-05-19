## AI with Memory & Integrations: MCP, LangChain Tools & Agent Memory

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Path-to-AI-Memory.png" width=900>

***

This Activity Guide is your primary navigational document for Module 3. It describes — in step-by-step terms —
every reading, implementation task, experiment, and submission you are expected to complete across the six units.
Module 3 addresses the most consequential architectural gap exposed in Module 2: agents that reason powerfully
but forget everything and know only what was encoded in their training data. Retrieval-Augmented Generation
(RAG) and conversational memory architectures resolve this gap — and this module equips you to design, build,
evaluate, and specify production-ready versions of both.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Module3_Units_Plan.png" width=700>

(*) Unit 3 is formative (ungraded for points) but required to unlock Unit 4. Summative assessments: RAGAS
Interpretation Worksheet (Unit 5, 25%), RAG Failure Diagnosis Report (Unit 5, 20%), Memory Architecture
Specification Brief (Unit 6 final, 30%).

| Grade Weight Summary |
| :-- |
| RAGAS Interpretation Worksheet (Unit 5, Part A), 25% of module grade -- summative |
| RAG Failure Diagnosis Report (Unit 5, Part B), 20% of module grade -- summative |
| Memory Architecture Specification Brief (Unit 6), 30% of module grade -- summative |
| Module Portafolio: Experiment Log + Token Report + Brief Outline (Unit 4), Portfolio grade -- required artifact collection |
| Concept Quiz (Unit 2), Formative only -- 80% threshold gates Uni 3 access |
| Colab Notebook + Memory Comparison Table (Unit 3),  Formative  -- required to unlock Uni 4 |

| INSTRUCTOR NOTE |
| :-- |
| Module 3's primary summative artifact — the Memory Architecture Specification Brief — mirrors the professional deliverable a machine learning engineer would produce when proposing a RAG-enhanced agent to an organizational stakeholder. Every unit builds toward this brief: readings provide the conceptual vocabulary, labs provide implementation evidence, experiments provide optimization data, and the RAGAS evaluation provides the quality metrics you will cite in your evaluation protocol. Follow the units in sequence; each unit produces artifacts referenced directly in the next.|

***


## Unit 1: Reading + Video Content

**Duration:** 1.5 hours | **Learning Objectives:** LO 3.1, LO 3.2, LO 3.3

**Unit 1: Conceptual Foundations — Parametric Memory, RAG, and Conversational Memory**

Module 2 exposed a structural limitation of stateless agent architectures: agents that reason through Chain-of-
Thought, ReAct, or LangGraph workflows still know only what was encoded in their training data at the time of
model training, and they forget every prior interaction the moment a context window closes. Unit 1 addresses this
limitation directly. Before building a single line of pipeline code, you must develop accurate mental representations
of three distinct concepts: parametric vs. non-parametric memory, the six-stage RAG pipeline, and the four
LangChain conversational memory types. Confusing any of these in Unit 3 produces systematically misconfigured
implementations that generate plausible-looking but incorrect outputs.

<details>
  <summary>Click to expand</summary>

### Step 1 Assigned Readings — Five Targeted Sources [ ~50 minutes ]

Read the designated sections only. Use the targeted extraction strategy: before opening each paper,
write down the two questions you need it to answer, then read to answer those questions. Graduate-
level reading is selective extraction, not comprehensive coverage.

**Reading 1 — Lewis et al. (2020): The Original RAG Paper [~12 min]**
* Lewis, P. et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP
tasks. NeurIPS 2020. 
   * Read: Abstract + Sections 1–2 (introduction to RAG models)
   * Extract: (1) What problem does RAG solve that a parametric-only LLM cannot? (2) What are thetwo distinct memory components in the RAG architecture (parametric memory = model weights; non-parametric memory = retrieval index)? (3) What is the formal definition of RAG as Lewis et al. describe it — a combination of what two types of component?

**Reading 2 — Gao et al. (2023): RAG Survey [~15 min]**
* Gao, Y. et al. (2023). Retrieval-augmented generation for large language models: A
survey. arXiv:2312.10997. 
   * Read: Sections 1–3 (Introduction, Background, and RAG Framework).
   * Extract: (1) The six stages of the RAG pipeline as Gao et al. enumerate them. (2) The distinction between naive RAG, advanced RAG, and modular RAG — which does this module's lab implement? (3) The two main retrieval quality dimensions (context precision and context recall)
and how each maps to a specific pipeline design decision.

**Reading 3 — Bommasani et al. (2021): Foundation Models [~8 min]**
* Bommasani, R. et al. (2021). On the opportunities and risks of foundation models.
arXiv:2108.07258. 
   * Read: Section 2.1 only — parametric vs. non-parametric knowledge in foundation models.
   * Extract: The precise definition of parametric knowledge (encoded in model weights, fixed at training time) vs. non-parametric knowledge (stored externally, retrievable at inference time, updatable without retraining). Write one concrete example from a domain you work in —
healthcare, legal, finance, education — where non-parametric memory would be essential and parametric memory alone would be insufficient.

**Reading 4 — LangChain Memory Conceptual Guide [~10 min]**
* LangChain Documentation: Memory conceptual guide — ConversationBufferMemory,
ConversationSummaryMemory, ConversationEntityMemory,
VectorStoreRetrieverMemory. [python.langchain.com/docs/concepts/memory]
   * Read the full Memory section of the LangChain Conceptual Guide. Focus on: (1) how each of the
four memory types stores and retrieves context; (2) the token cost implications of each type
across a multi-turn conversation; (3) the scenarios in which each type is optimal.
   * Create a personal reference table while reading: four rows (one per memory type), three columns — storage mechanism, token cost profile, optimal deployment scenario. This table is the primary
study aid for the Unit 2 quiz's memory comparison questions.

**Reading 5 — Es et al. (2023): RAGAS Framework [~5 min]**
* Es, S. et al. (2023). RAGAS: Automated evaluation of retrieval augmented generation.
arXiv:2309.15217. 
   * Read: Abstract + Sections 1–2. This is a preview read — you will apply RAGAS in detail in Unit 5.
Your goal here is to understand what the four RAGAS metrics (faithfulness, answer relevance,
context precision, context recall) measure and why automated evaluation of RAG systems is non-
trivial.
   * Extract: What does each of the four RAGAS metrics measure, in one sentence each? Which
metric captures the failure mode of an LLM generating a plausible answer that contradicts the
retrieved source documents?

| HINT |
| :-- |
| The single most important conceptual distinction in Module 3 is parametric vs. non-parametric memory. Every subsequent concept — RAG pipeline stages, memory types, chunking strategies, RAGAS metrics — is a specific instantiation of this one distinction. If you can answer the question 'why is non-parametric memory necessary for a RAG agent supporting a weekly-updated policy document corpus?' in two precise sentences without referring to your notes, you have the foundational understanding required to make all subsequent implementation decisions correctly. |

***

### Step 2 Curated Video Content [ ~35 minutes ]

Watch both videos in sequence. Before pressing play on Video 1, download the RAG Pipeline Diagram
template from the LMS — a blank six-stage diagram you will fill in as you watch. Completing the
diagram during the video is the primary learning mechanism; watching without filling in the template
produces substantially lower retention.

**Video 1 — Retrieval-Augmented Generation (RAG) Explained [~18 min]**
* Source: IBM Technology YouTube Channel. Search: 'Retrieval Augmented Generation RAG
Explained IBM Technology'.
   * Watch focus: The full RAG pipeline — document ingestion, text splitting, embedding generation,
vector store indexing, semantic retrieval, and augmented generation — with the visual diagrams.
Pause at each pipeline stage and fill in that stage's cell in your template before continuing.
   * Diagram target: After Video 1, your template must show all six pipeline stages, the data format at
the input and output of each stage (raw text → chunks → embeddings → index → retrieved
chunks → augmented prompt → answer), and the name of the LangChain component
responsible for each stage (PyPDFLoader, RecursiveCharacterTextSplitter, embedding model,
Chroma, retriever, RetrievalQA chain).

**Video 2 — LangChain Memory Types Explained [~18 min]**

* Source: LangChain Official YouTube Channel. Search: 'LangChain Memory Types Explained'.
   * Watch focus: The four memory types with code examples. Pay particular attention to the token
counter demonstrations — the concrete numbers shown for token consumption at turn 4 vs. turn
8 for ConversationBufferMemory vs. ConversationSummaryMemory are the quantitative intuition
you need for the Unit 3 lab and the Token Budget Management Report in Unit 4.
   * After Video 2, add the token cost data from the video demonstrations to your personal reference
table from Reading 4. You should now have a complete four-row reference table populated from
both the documentation and the video examples.


### Step 3 Metacognitive Self-Check Prompts [ ~10 minutes (ungraded) ]

After completing all readings and videos, write brief answers to the three prompts below in a personal
notes document. These are not submitted. Their purpose is to surface conceptual gaps before the Unit
2 quiz — if you cannot answer a prompt without re-reading, that gap will produce a systematic
implementation error in Unit 3.

**Prompt 1 — Parametric vs. Non-Parametric Memory**

In your own words, explain the difference between parametric and non-parametric memory. Give one
concrete example from a professional domain — healthcare, legal, finance, or education — where
non-parametric memory would be essential. Your answer should be precise enough that a colleague
could use it to correctly classify any given knowledge source as parametric or non-parametric.

**Prompt 2 — RAG Pipeline Trace**

Trace the flow of a user query through the six stages of a RAG pipeline. At which stage are the most
consequential design decisions made — the decisions that most affect the quality of the final answer
— and why? Your answer must name the specific stage and explain the causal mechanism by which
a design decision at that stage propagates to answer quality.

**Prompt 3 — Memory Type Selection**

You need to maintain context across a 30-minute customer service conversation that involves multiple
product entities. The conversation involves a customer returning to the same session across two
separate contacts. Which LangChain memory type would you select, and what is the primary trade-off
of that choice? Your answer must name the memory type and the specific trade-off dimension (token
cost, context fidelity, or entity tracking accuracy).

***
| SELF-CHECK BEFORE PROCEEDING |
| :-- |
| Before proceeding to Unit 2, verify that you can answer all three self-check prompts without re-reading. If Prompt 2 (pipeline trace) reveals any stage you cannot name or describe, return to the RAG Pipeline Diagram template and verify it is complete. The Unit 2 quiz tests all six pipeline stages (LO 3.2), and questions about which stage affects context recall vs. context precision require stage-level precision, not general familiarity.|

</details>

***

## Unit 2: Concept Quiz / Retrieval Check

**Duration:** 0.5 hours | **Learning Objectives:** LO 3.1, LO 3.2, LO 3.3

**Unit 2: Concept Mastery Quiz — RAG, Parametric Memory, and Memory Types**

The Unit 2 Concept Mastery Quiz confirms that you have internalized the parametric/non-parametric distinction, the
six-stage RAG pipeline model, and the four LangChain memory types before attempting hands-on pipeline
construction in Unit 3. The quiz is open-book — you may refer to your notes, your personal memory type reference
table, and your RAG Pipeline Diagram template — but is timed at 30 minutes to encourage genuine recall rather
than passive lookup. This timed open-book format is grounded in retrieval practice research: Karpicke & Roediger
(2008) demonstrate that active recall under mild time constraint produces stronger long-term retention than passive
re-reading, even when the material is available for reference. The 80% passing threshold (12/15 correct) is required
before Unit 3 access is unlocked; unlimited retakes are permitted with randomized question order.

<details>
  <summary>Click to expand</summary>

**Quiz Specifications**

* Format: 15 questions — 10 multiple choice, 5 short answer (1–2 sentences each), Open-book, 30-minute recommended window.
* Topics: parametric vs. non-parametric memory distinction (LO 3.1), RAG pipeline stage
identification and design consequences (LO 3.2), memory type comparison across four
criteria (LO 3.3)
* Passing threshold: 80% (12/15 correct); unlimited retakes with randomized question
order
* Feedback: detailed explanations provided immediately after each attempt, citing specific
readings and documentation

**Representative Sample Questions — Study Guide**

Practice answering each sample from memory before reading the model answer. If you cannot answer a question
without looking up the source, identify which reading addresses that concept and re-read that section before
attempting the quiz.

| Q1 [MC — LO 3.2]: |
| :-- |
| **Which stage of the RAG pipeline is responsible for converting raw text into numerical representations that capture semantic meaning? (A) Document ingestion; (B) Text splitting; (C) Embedding generation; (D) Augmented generation** |
| *Answer: Correct: (C) Embedding generation. The embedding model converts text chunks into high-dimensional vectors where semantic similarity corresponds to geometric proximity. Option A (ingestion) loads raw documents. Option B (splitting) breaks documents into chunks. Option D (augmented generation) produces the final answer. Key reading: Gao et al. (2023), Section 3; Video 1.* |

| Q2 [MC — LO 3.2]: |
| :-- |
| **In a RAG pipeline, which configuration change would most directly improve context recall — the proportion of relevant documents retrieved from the total relevant set? (A) Increasing chunk overlap; (B) Increasing the number of retrieved chunks (k); (C) Switching to a smaller embedding model; (D) Reducing the chunk size** |
| *Answer: Correct: (B) Increasing k. Context recall measures how much of the relevant information in the corpus is included in the retrieved context. Retrieving more chunks (higher k) directly increases recall by widening the retrieval net. Options A and D affect context granularity; Option C degrades embedding quality. Key reading: Gao et al. (2023); Es et al. (2023).* |

|Q3 [MC — LO 3.1]: |
| :-- |
| **An agent is deployed to answer questions about a company's internal policy documents, updated weekly. Why is non-parametric memory essential for this use case rather than relying on the LLM's parametric knowledge? (A) The LLM cannot read PDFs; (B) Parametric knowledge is frozen at training time and cannot reflect post-training document updates; (C) The LLM has no access to the internet; (D) Non-parametric memory is always more accurate** |
| *Answer: Correct: (B). Parametric knowledge is encoded in model weights during training and cannot be updated without retraining. Weekly policy document updates require knowledge that postdates the model's training cutoff and must therefore reside in an updatable external retrieval index. Options A and C are implementation constraints, not architectural limitations. Option D is categorically false. Key reading: Lewis et al. (2020); Bommasani et al. (2021), Section 2.1.* |

| Q4 [Short Answer — LO 3.3]: |
| :-- |
| **Name the LangChain memory type that is most token-efficient for very long conversation sessions and explain the trade-off it makes to achieve that efficiency.** |
| *Answer: ConversationSummaryMemory achieves token efficiency by replacing the verbatim conversation history with a running summary generated by the LLM. The trade-off is context fidelity: entity-specific details and exact phrasing are lost when compressed into the summary, which can produce coreference errors in entity-dense conversations. Key reading: LangChain Memory Conceptual Guide; Video 2.* |


| Q5 [Short Answer — LO 3.2 + 3.3]: |
| :--- |
| **A developer reports that their RAG system produces contextually accurate answers but frequently contradicts the source documents. Which RAGAS metric most directly measures this failure mode, and what pipeline component is most likely responsible?** |
| *Answer: Faithfulness measures the degree to which generated answers are grounded in the retrieved context — a low faithfulness score indicates hallucination (the generator produces claims not supported by retrieved documents). The most likely responsible component is the generator prompt: if the system prompt does not instruct the LLM to answer only from the provided context, the LLM defaults to its parametric knowledge. Key reading: Es et al. (2023), Sections 1–2.* |

***

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| If you score below 80% on your first attempt, read the explanatory feedback for every question you missed before re-taking. Each feedback entry cites the specific reading section addressing the misconception. The most common first-attempt errors are: (1) confusing chunk overlap with chunk size — overlap reduces the loss of context at chunk boundaries but does not affect the size of individual chunks; (2) confusing context precision with context recall — precision measures the proportion of retrieved chunks that are relevant; recall measures the proportion of relevant chunks that were retrieved. These two errors reliably produce misconfigured RAG pipelines in Unit 3.|


</details>

***

## Unit 3: Guided Lab Exercise — RAG Pipeline and Memory Configuration

**Duration:** 2.0 hours | **Learning Objectives:** LO 3.4 (primary), LO 3.5 (introductory)

**Unit 3: Guided Lab — RAG Pipeline Construction and Memory Integration**

Unit 3 translates the conceptual RAG model from Unit 1 into functional executable code. Two labs are sequenced
to build implementation competency progressively: Lab A constructs a complete end-to-end RAG pipeline from
document ingestion to answer generation; Lab B adds conversational memory and produces quantitative token cost
data that feeds directly into Unit 4's Token Budget Management Report. Both labs use Google Colab (free tier) and
a pre-configured starter notebook available in the LMS. Follow the worked-example approach: read the annotated
code block fully before modifying it, then implement your extension.

Platform setup: Download the Module 3 Lab Starter Notebook from the LMS ('Module3_Lab_Starter.ipynb'). Open
it in Google Colab (colab.research.google.com → File → Upload Notebook). The notebook has four sections
corresponding to the four Lab A steps and three sections for Lab B. All package installation cells are pre-written —
run them first and verify successful installation before proceeding to any implementation step.

<details>
  <summary>Click to expand</summary>

### Lab A — End-to-End RAG Pipeline Construction (~60 min | LO 3.4)

#### Step A1 Environment Setup and Document Loading [ ~15 minutes ]

Run the pre-written package installation cell. Verify that the following packages install without errors:
langchain, chromadb, and either openai (paid path) or sentence-transformers (free path). If you
encounter a package conflict, the notebook's troubleshooting cell provides the pip --force-reinstall
command.

Load the provided PDF corpus using PyPDFLoader:
```   
    from langchain.document_loaders import PyPDFLoader
    loader = PyPDFLoader('/content/Module3_Lab_Corpus.pdf')
    documents = loader.load()
```

After loading, inspect the raw document objects. In your Lab Notebook template, record:
1. The total number of pages loaded.
2. The metadata fields available on each document object (e.g., page number, source path).
3. One metadata field that could be used for retrieval filtering in Step A4's optional extension — and why
filtering on that field would improve retrieval precision for domain-specific queries.

| HINT |
| :-- |
| Run print(documents[0]) after loading to inspect the full structure of the first document object. The metadata dictionary on each Document object is the key to filtering retrieval to specific page ranges or document sections in Step A4. Knowing what metadata fields are available before you need them saves significant debugging time later. |

#### Step A2 Text Splitting and Embedding Generation [ ~20 minutes ]

Configure a RecursiveCharacterTextSplitter with the baseline parameters and run it on the loaded
corpus:
```
   from langchain.text_splitter import RecursiveCharacterTextSplitter
   splitter = RecursiveCharacterTextSplitter(
       chunk_size=512, chunk_overlap=50)
   chunks = splitter.split_documents(documents)
```

After splitting, record in your Lab Notebook:
1. Total number of chunks produced.
2. The content of three representative chunks — one from the beginning, one from the middle, and one
from the end of the corpus. For each, note whether the chunk ends at a coherent sentence boundary
or mid-sentence.
3. Whether chunk_overlap=50 appears sufficient to preserve context across the chunk boundary you
observed — note the last 50 characters of one chunk and the first 50 of the next.

Generate embeddings and persist to a Chroma vector store. Run the pre-written embedding cell (it
uses either the OpenAI embedding model or the free sentence-transformers/all-MiniLM-L6-v2 model
depending on which path you selected at notebook setup):
```
   from langchain.vectorstores import Chroma
   vectorstore = Chroma.from_documents(
       chunks, embedding_model, persist_directory='./chroma_db')
```

Verify the vector store was created successfully: run vectorstore.similarity_search('test query', k=1)
and confirm a Document object is returned.

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The most common Step A2 error is skipping the chunk inspection step and proceeding directly to embedding. A chunk_size=512 with the default separator list may split in the middle of a table row or a bulleted list, producing chunks with fragmented meaning that degrade retrieval quality in ways that are not visible until you run the evaluation queries in Step A3. Inspecting three representative chunks is not optional scaffolding — it is the diagnostic step that prevents silent pipeline failures. |

#### Step A3 RetrievalQA Chain Configuration and Testing [ ~15 minutes ]

Configure a RetrievalQA chain with k=4 retrieved chunks:
```
    from langchain.chains import RetrievalQA
    retriever = vectorstore.as_retriever(search_kwargs={'k': 4})
    qa_chain = RetrievalQA.from_chain_type(
        llm=llm, retriever=retriever, return_source_documents=True)
```

Run the five provided test queries (pre-written in your Lab Notebook). For each query, examine both
the generated answer and the source_documents list returned. In your Lab Notebook record:
1. Query 1–5: the answer produced, and whether the retrieved source documents are visibly relevant to
the query.
2. One query where the retrieved context is clearly highly relevant (the source document contains the
exact information needed for the answer).
3. One query where the retrieved context is marginal (the source documents contain related but not
directly answer-relevant content, and the LLM appears to fill gaps with parametric knowledge).

The marginal-context case is the most analytically important observation in Step A3 — it is a direct
demonstration of why RAGAS's faithfulness metric is necessary. Flag this query in your Lab Notebook
with the annotation 'potential faithfulness issue' — it will be relevant to your Unit 5 RAGAS analysis.

#### Step A4 Multi-Document Extension [ ~10 minutes ]

Add a second document source to the vector store. A second PDF is provided in the LMS
('Module3_Lab_Corpus_2.pdf'). Load it using PyPDFLoader, split it with the same splitter
configuration, and add the resulting chunks to the existing Chroma vector store:
```
   loader2 = PyPDFLoader('/content/Module3_Lab_Corpus_2.pdf')
   docs2 = loader2.load()
   chunks2 = splitter.split_documents(docs2)
   vectorstore.add_documents(chunks2)
```

Re-run the same five test queries. In your Lab Notebook, note for each query whether the retrieved
source documents now include chunks from the second corpus, and whether answer quality improved,
degraded, or remained stable. Record one case where multi-corpus retrieval introduced an irrelevant
chunk from the second document — this is the retrieval precision tradeoff of expanding the corpus.

***

### Lab B — Conversational Memory Integration (~60 min | LO 3.5)

Lab B adds conversational memory to the RAG chain, enabling multi-turn conversations that maintain context
across questions. The primary deliverable is a Memory Comparison Table populated with quantitative token cost
data — this data directly informs Unit 4's Token Budget Management Report and the memory type selection in your
capstone brief.


#### Step B1 ConversationBufferMemory Integration [ ~20 minutes ]

Replace the RetrievalQA chain with a ConversationalRetrievalChain that includes
ConversationBufferMemory:
```
    from langchain.memory import ConversationBufferMemory
    from langchain.chains import ConversationalRetrievalChain
    memory = ConversationBufferMemory(
        memory_key='chat_history', return_messages=True)
    conv_chain = ConversationalRetrievalChain.from_llm(
        llm=llm, retriever=retriever, memory=memory)
```
Conduct the provided 8-turn test conversation (pre-written conversation script in your Lab Notebook
— do not design your own, as the script is calibrated to trigger the token growth pattern you need to
observe). After Turn 4 and after Turn 8, use the provided token counting utility to record the total token
count of the chat_history buffer:
```
    # After each turn:
    print(memory.chat_memory.messages) # inspect buffer
    # Count tokens using provided utility function
```
Record the Turn 4 and Turn 8 token counts in your Memory Comparison Table template (downloadable
from LMS).

#### Step B2 Alternative Memory Type — ConversationSummaryMemory [ ~25 minutes ]

Replace ConversationBufferMemory with ConversationSummaryMemory.
ConversationSummaryMemory is recommended for this comparison because it produces the most
dramatic token cost difference at Turn 8, making the trade-off between token efficiency and context
fidelity clearly observable:
```
    from langchain.memory import ConversationSummaryMemory
    memory_summary = ConversationSummaryMemory(
        llm=llm, memory_key='chat_history',
        return_messages=True)
    conv_chain_summary = ConversationalRetrievalChain.from_llm(
        llm=llm, retriever=retriever, memory=memory_summary)
```
Run the exact same 8-turn conversation script. Record token counts at Turn 4 and Turn 8. Then run
one additional Turn 9 where you ask the chain to recall a specific entity name introduced in Turn 2.
Observe whether the summary memory preserved that entity accurately.

If you wish to compare a third memory type (ConversationEntityMemory or
VectorStoreRetrieverMemory), extend the conversation script to an additional run. This is optional but
recommended if you are selecting entity memory for your capstone brief.

#### Step B3 Memory Comparison Table — Complete and Interpret [ ~15 minutes ]

Complete all columns of the Memory Comparison Table for each memory type tested. The table is the
primary deliverable of Lab B and the primary data source for your Unit 4 Token Budget Management
Report.

| Memory Type | Token Count Turn 4 | Token Count Turn 8 | Context Fidelity (1-5) | Optimal Deployment Scenario |
| :-- | :--: | :--: | :--: | :-- |
| ConversationBufferMemory | *[Record]* |  *[Record]*  | *[1-5 + justification]*  |  *[Describe deployment scenario]*  |
| ConversationSummaryMemory | *[Record]* | *[Record]* | *[1-5 + justification]*. | *[Describe deployment scenario]* |

Context Fidelity scoring guide: (5) entity names, specific facts, and exact phrasing from all 8 turns
retained accurately; (4) all entity names retained with minor phrasing loss; (3) key entities retained but
some details lost; (2) entities partially retained with notable accuracy degradation; (1) context
significantly distorted or entity names confused. Justify your score with a specific example from your
Turn 9 entity recall test.

***

| DELIVERABLE — SUBMISSION CHECKLIST |
| :-- |
| * Completed Colab Notebook (.ipynb): all Lab A and Lab B cells executed with output visible. Lab Notebook template fields completed for Steps A1–A4 and B1–B2. Flag the potential faithfulness issue query identified in Step A3. Filename: Module3_Unit3_Lab_[YourName].ipynb. |
| * Memory Comparison Table: all columns completed for both memory types, including token counts at Turn 4 and Turn 8, context fidelity scores with justification, and deployment scenario recommendations. Filename: Module3_Unit3_MemoryTable_[YourName].pdf. Submit both files together to unlock Unit 4.|



</details>

***


## Unit 4: Hands-On Project 

**Duration:** 2.5 hours | **Learning Objectives:** LO 3.5 (extended), LO 3.6, LO 3.9 (draft initiation)\


**Unit 4: Hands-On Project — RAG Optimization, Token Budget, and Architecture Brief Draft**

Unit 4 advances from the guided pipeline of Unit 3 to independent design and optimization. You will systematically
vary RAG configuration parameters, collect structured performance data, and draw evidence-based conclusions —
developing the scientific reasoning habits that distinguish a practitioner who can configure a RAG system from one
who understands why specific configurations produce specific quality outcomes. All three tasks contribute to the
Module Portfolio and initiate the capstone brief that is completed after Unit 6 peer review.

<details>
  <summary>Click to expand</summary>

| INSTRUCTOR NOTE |
| :-- |
| Tasks 1, 2, and 3 build on each other. Task 1 identifies your best-performing pipeline configuration. Task 2 profiles that configuration's token consumption to inform your token budget strategy. Task 3 uses both the configuration results and the token data as the evidentiary foundation for your capstone brief outline. Complete them in order. |

### Task 1 Chunking and Retrieval Optimization Experiment [ ~75 minutes · LO 3.6 ]

Using the baseline RAG pipeline from Unit 3 and the provided shared evaluation corpus (20 domain-
specific queries with reference answers, available in the LMS as 'Module3_EvalSet.json'), conduct a
controlled 4-run parameter variation experiment. Change one variable at a time — this is a controlled
experiment, not an exploratory search.

**Experiment Run 1 — Small Fixed-Size Chunking (Baseline)**

* Configuration: chunk_size=256, chunk_overlap=25, retriever=similarity search, k=4
   * Task: Run the provided 10-query evaluation set from Module3_EvalSet.json. For each query,
score the answer quality on the provided 1–4 rubric (1=incorrect or hallucinated; 2=partially
correct; 3=correct but incomplete; 4=complete and grounded in retrieved context).
   * Record: individual query scores (10 values) and the mean score across all 10 queries. Record in
the Optimization Experiment Log template.

**Experiment Run 2 — Larger Fixed-Size Chunking**

* Configuration: chunk_size=512, chunk_overlap=50, retriever=similarity search, k=4
   *  Task: Re-run the same 10-query evaluation set. Record individual scores and mean score.
   *  Observation: For at least two queries, compare the chunks retrieved in Run 1 vs. Run 2. Note
whether larger chunks provided more complete context or introduced more irrelevant content into
the retrieved context.

**Experiment Run 3 — MMR Retrieval**

* Configuration: chunk_size=512, chunk_overlap=50, retriever=MMR (Maximal Marginal Relevance),
lambda_mult=0.5, k=4
   * Task: Run the same evaluation set. MMR balances similarity to the query with diversity among
retrieved chunks — at lambda_mult=0.5, equal weight is given to relevance and diversity.
   * Implementation: vectorstore.as_retriever(search_type='mmr', search_kwargs={'k': 4,
'lambda_mult': 0.5})
   *  Observation: Note qualitative differences in the diversity of retrieved chunks compared to Run 2.
Record at least one query where MMR retrieval returned a meaningfully different set of source
documents than similarity search, and whether this improved or degraded answer quality.

**Experiment Run 4 — Metadata-Filtered Retrieval (Optional Extension)**

* Configuration: chunk_size=512, chunk_overlap=50, retriever=similarity search with source metadata
filter 
   * Task: Apply a document source filter to restrict retrieval to a specific document in the multi-
document corpus from Step A4. Evaluate on 5 domain-specific queries that should only draw
answers from that document.
   * Implementation: retriever = vectorstore.as_retriever(search_kwargs={'filter': {'source':
'Module3_Lab_Corpus.pdf'}, 'k': 4})

**Optimization Experiment Log — Required Entries**

| Run | chunk_size | Retriever Type | Mean Score (1-4) | Key Observation |
| :-- | :--: | :--: | :--: | :-- |
| Run 1 - Small chunks | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |
| Run 2 - Larger chunks | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |
| Run 3 - MMR retrieval | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |
| Run 4 - Metadata filter (opt) | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |

Conclusion paragraph (required — 2 paragraphs minimum): Paragraph 1 identifies the single
configuration change that produced the largest quality improvement between any two runs and explains
the mechanistic reason — why does that specific parameter change affect retrieval quality in the way
your data shows? Paragraph 2 identifies one configuration change that did not improve quality and
explains why the mechanism you expected did not produce the observed outcome.

| HINT |
| :-- |
| The mechanistic explanation is the most analytically demanding component of the Experiment Log. A mechanistic explanation specifies the causal pathway: 'Switching to MMR retrieval improved mean score from 2.7 to 3.1 because the query set contains several multi-faceted questions requiring evidence from multiple document sections. Similarity search retrieved four semantically similar chunks from the same passage, providing redundant context. MMR's diversity penalty selected chunks from four distinct sections, providing the breadth of evidence the LLM needed to answer completely.' This is mechanistic because it names the mechanism (diversity penalty) and the specific pathway from mechanism to outcome (breadth of evidence). 'MMR was better because it is more diverse' is descriptive, not mechanistic.| 

***

### Task 2 Context Window and Token Budget Analysis [ ~45 minutes · LO 3.5 extended ]

Using your best-performing RAG chain configuration from Task 1 (the configuration with the highest
mean evaluation score), profile its token consumption across 10 query-response pairs using the
provided token profiling utility in the Lab Notebook. This profiling data is the empirical foundation of
your Token Budget Management Report.

1. Profile the baseline chain: run 10 query-response pairs and compute mean input tokens, mean output
tokens, and mean total tokens per turn. Record all three values.
2. Identify the single largest source of token consumption. Compare: (a) the retrieved context block (k=4
chunks × chunk_size tokens); (b) the conversation history buffer if memory is enabled; (c) the system
prompt. Identify which component accounts for the largest proportion of total input tokens.
3. Propose one concrete token reduction strategy targeting the largest-consumption component. Do not
propose a general approach — propose a specific implementation: 'reduce k from 4 to 2', 'switch from
ConversationBufferMemory to ConversationSummaryMemory', or 'compress the system prompt from
350 tokens to under 150 tokens by removing the examples section.'
4. Implement the proposed strategy in your notebook and re-profile the same 10 queries. Record new
mean token values. Calculate percentage reduction in total tokens per turn.
5. Assess quality impact: run the 10 evaluation queries from Task 1 on the reduced-token configuration.
Record mean score. Compare to the Task 1 baseline mean score for this configuration.

Token Budget Management Report (maximum 1 page): Present all five steps above as a structured
report with sections: Baseline Profile, Largest Consumption Source, Proposed Strategy,
Implementation Results (before/after token counts + percentage reduction), and Quality Impact
Assessment. Reference the token data from your Unit 3 Memory Comparison Table as context for your
memory-related findings.

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The most common Task 2 error is proposing a token reduction strategy that makes the system unusable. Reducing k from 4 to 2 saves roughly 50% of the retrieved context tokens — but if your Task 1 data shows that k=4 already retrieves marginal context (mean score 2.5/4), reducing to k=2 may push the system below useful quality. Your Quality Impact Assessment must address this risk explicitly. If the token reduction degrades mean score by more than 0.5 points (on a 1–4 scale), your report must explain why the token saving is worth the quality cost — or propose an alternative strategy.|

***

### Task 3 Memory Architecture Specification Brief — Draft Initiation [ ~30 minutes · LO 3.9 ]

Begin the capstone deliverable by completing the structured Brief Outline template (downloadable from
LMS as 'Module3_Brief_Outline_Template.docx'). The Brief Outline is a one-page scaffold that you will
expand into the full Memory Architecture Specification Brief after receiving peer feedback in Unit 6.
The outline has four required sections:

**Section 1 — Target Application**

Identify the specific domain-specific conversational agent application you are designing. Examples:
clinical trial literature assistant, regulatory compliance chatbot, personalized tutoring system for
graduate-level statistics, internal knowledge management agent for a law firm. Be specific about the
domain — 'a customer service bot' is too generic; 'a B2B SaaS customer service agent handling tier-1
billing and account configuration queries with access to a 2,000-page product documentation corpus'
is sufficiently specific.

**Section 2 — Memory Type Selection**

Specify the memory type(s) you intend to implement. Write a preliminary two-sentence justification
addressing: (1) session length — how many turns per conversation does your target application
require, and how does that inform memory type selection? (2) entity complexity — how many distinct
named entities (products, users, accounts, concepts) must be tracked across a typical session? Your
justification must reference specific data from your Unit 3 Memory Comparison Table.

**Section 3 — RAG Pipeline Configuration**

Specify your proposed RAG pipeline configuration across four dimensions: embedding model choice
(OpenAI text-embedding-3-small, sentence-transformers/all-MiniLM-L6-v2, or equivalent) with
justification; vector store choice (Chroma, FAISS, Pinecone) with deployment context justification;
chunking strategy (chunk_size, chunk_overlap, splitter type) informed by your Task 1 experiment
results; retrieval method (similarity search, MMR, metadata-filtered) with the specific lambda_mult or
filter parameter you plan to use.

**Section 4 — Primary Architectural Trade-Off**

Identify the single most significant architectural trade-off in your design — the design decision where
accepting a cost in one dimension is necessary to achieve a benefit in another. Describe the
deployment context property that motivates your priority. Example: 'The primary trade-off is token cost
vs. context fidelity in the memory architecture. The target deployment processes 500 sessions per hour
with an average 12-turn conversation — at ConversationBufferMemory's token growth rate (observed:
[your Unit 3 data]), this yields [calculated] tokens per session at peak, which exceeds our [specified]
cost target by [percentage]. ConversationSummaryMemory reduces this to [calculated] tokens per
session, at the cost of [specific fidelity degradation observed in Unit 3 Turn 9 entity recall test].'

| HINT |
| :-- |
| The most common Task 3 error is writing a generic brief outline that could describe any RAG system rather than the specific application you named in Section 1. Every sentence in the outline should contain at least one application-specific detail. A configuration decision that is justified by 'it works well for RAG' is not justified — it must be justified by a specific property of your target domain, your expected corpus characteristics, or your deployment constraints. The peer reviewer in Unit 6 will be reading your outline against your stated application context.|

| SUMMATIVE SUBMISSION |
| :-- |
| * Optimization Experiment Log: completed template with all four experiment runs (or three if Run 4 was skipped), raw scores, mean scores per run, and two-paragraph conclusion. Filename: Module3_Unit4_ExperimentLog_[YourName].pdf. |
| * Token Budget Management Report: maximum one page; five structured sections; before/after token counts with percentage reduction; quality impact assessment referencing Task 1 mean scores. Filename: Module3_Unit4_TokenReport_[YourName].pdf. |
| * Memory Architecture Brief Outline: one page; four sections completed with application-specific content; memory type justification references Unit 3 Memory Comparison Table data. Filename: Module3_Unit4_BriefOutline_[YourName].pdf. |



</details>

***

## Unit 5: Case Study / Comparative Analysis 

**Duration:** 1.0 hour | **Learning Objectives:** LO 3.7, LO 3.8

**Unit 5: RAGAS Evaluation and RAG Failure Mode Diagnosis**

Unit 5 shifts the cognitive demand from building and optimizing to evaluating and diagnosing. Two structured tasks
develop the evaluative capacity that distinguishes expert AI practitioners: Part A applies the RAGAS framework to
interpret a pre-run evaluation report, connecting metric scores to specific pipeline components and proposing
concrete remediations; Part B requires you to diagnose a deliberately misconfigured RAG system, identify injected
failure modes from observed outputs, and specify targeted remediations. Both deliverables are graded summatively:
Part A carries 25% of the module grade, Part B carries 20%.

<details>
  <summary>Click to expand</summary>

### PART A — RAGAS Metric Interpretation [ ~30 minutes · LO 3.7 · 25% of module grade ]

Download the pre-run RAGAS evaluation report from the LMS ('Module3_Unit5_RAGASReport.pdf'). The report
contains RAGAS evaluation results for a provided RAG system test set: 20 query-response pairs with retrieved
source documents. The report includes scores for all four RAGAS metrics.

#### Step A1 Four-Metric Plain-Language Interpretation [ ~10 minutes ]

For each of the four RAGAS metrics, write one sentence interpreting the provided score in plain
language — what does this specific score mean for the end-user experience of this RAG system? The
sentence must be written for a non-technical stakeholder who has not read the RAGAS paper. Avoid restarting the metric definition - interpret score.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/RAGAS-Metric.png" width=700>

#### Step A2 Weakest Metric Diagnosis and Remediation [ ~20 minutes ]

Identify the two metrics showing the lowest scores in the provided report. For each of the two weakest
metrics:
1. Identify the pipeline component most likely responsible. Your diagnosis must specify which of the
three primary components is implicated: retriever configuration (k value, retriever type, embedding
model), text splitting strategy (chunk_size, chunk_overlap, splitter type), or generator prompt (system
instruction, context injection format, answer grounding instruction).
2. Provide a mechanistic explanation grounded in how that specific component affects the metric. The
explanation must specify the causal pathway — not 'context precision is low because retrieval is poor'
but 'context precision is low because k=6 retrieves six chunks when the answer requires only one or
two — the additional chunks introduce semantically adjacent but question-irrelevant content that
inflates the retrieved context while reducing precision.'
3. Propose one concrete, implementable remediation — a specific configuration change, not a general
principle. Examples of acceptable remediations: increase k from 3 to 6; switch from fixed-size splitting
to recursive character splitting with sentence-aware separators; add the instruction 'Answer only from
the provided context; if the context does not contain sufficient information, state this explicitly' to the
system prompt; add a re-ranking step using CrossEncoderReranker after initial retrieval.

| HINT |
| :-- |
| The RAGAS metric pair that most clearly reveals a mechanistic relationship is context precision + context recall: they have an inherent retrieval trade-off. Increasing k improves context recall (more relevant chunks are retrieved) but often degrades context precision (more irrelevant chunks are also retrieved). If both precision and recall are low, the problem is not k — it is the embedding model or the chunk granularity. Identifying whether the precision-recall relationship follows the expected trade-off pattern is the diagnostic signal that distinguishes an embedding/chunking problem from a k-setting problem. |

| SUMMATIVE SUBMISSION |
| :-- |
| * RAGAS Interpretation Worksheet: completed using the provided LMS template. Four plain-language metric interpretations (one sentence each). Two lowest-metric diagnoses with: pipeline component identified, mechanistic explanation, and one concrete remediation per metric. Filename:
Module3_Unit5_RAGASWorksheet_[YourName].pdf. 25% of module grade. |

***

### PART B — Degraded RAG System Diagnosis [ ~30 minutes · LO 3.8 · 20% of module grade]

Download the deliberately misconfigured RAG system Colab notebook from the LMS
('Module3_Unit5_DegradedSystem.ipynb'). The notebook implements a RAG pipeline with two injected failure
modes drawn from the following set: hallucination (generator ignores retrieved context), retrieval failure (vector store
returns semantically unrelated chunks), context overflow (retrieved context exceeds the effective context window),
and semantic drift (entity coreference breaks across conversation turns). You must identify which two failure modes
are present from the observed outputs alone.

#### Step B1 Run the Diagnostic Query Set and Observe Outputs [ ~10 minutes ]

Open the degraded system notebook in Google Colab. Run all cells in order — do not modify any
configuration. The system will execute the 10 provided diagnostic queries. For each query, examine
both the generated answer and the retrieved source documents displayed in the output.
While running, maintain a running observation log in a separate document. For each query, note: (1)
whether the generated answer is consistent with the retrieved source documents; (2) whether the
retrieved documents appear semantically relevant to the query; (3) whether the answer is coherent in
isolation (regardless of source document grounding); (4) whether any entity names from earlier in the
conversation are referenced correctly.

#### Step B2 Identify the Two Injected Failure Modes with Evidence [ ~10 minutes ]

From the observed output patterns, identify the two injected failure modes. For each failure mode you
identify:
1. Name the failure mode from the provided set (hallucination, retrieval failure, context overflow,
semantic drift).
2. Cite at least two specific output examples as evidence. Quote the relevant portion of the generated
answer or retrieved document, identify the query number, and explain what specific observable
characteristic of that output is diagnostic of the failure mode — not just 'the answer was wrong' but
'Query 6: the generated answer states that [specific claim] but the retrieved source document at
chunk 2 explicitly states the opposite, indicating the generator did not ground its response in the
provided context.'
3. Explain the mechanistic cause: which specific configuration parameter in the degraded notebook
produces this failure mode? (You may inspect the notebook configuration cells to identify what was
deliberately misconfigured.)

|  COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| The most common Part B error is identifying failure modes from the answer quality alone rather than from the output pattern. Hallucination and retrieval failure can produce identical-looking bad answers — the answer is wrong. The diagnostic distinction is: in hallucination, the retrieved source documents contain the correct answer but the generator ignores them. In retrieval failure, the retrieved documents do not contain the relevant information, so the generator cannot ground its answer even if it wanted to. You must examine the source documents alongside the generated answer for every query to make this distinction correctly. |

#### Step B3 Severity Ranking and Remediation Strategy [ ~10 minutes ]

Rank the two identified failure modes by severity — the degree to which each failure mode impairs
end-user task completion in the deployment context specified in the diagnostic scenario header in the
notebook.
1. State your severity ranking (which failure mode is more severe) and justify it with reference to the
deployment context. The justification must reference a specific property of the deployment context —
not 'hallucination is always more severe' but 'in a medical information retrieval context, hallucination is
more severe than retrieval failure because hallucinated clinical claims could lead to patient safety
decisions not supported by evidence, whereas retrieval failure produces an 'I cannot find information
on this topic' response that a clinician can recognize as incomplete and escalate.'
2. For each failure mode, specify a remediation strategy: a concrete configuration change to the RAG
pipeline and the expected mechanism by which it would reduce the failure frequency. Your
remediation must be specific enough to implement in code.

RAG Failure Diagnosis Report: minimum 400 words, structured with three labeled sections: (1) Failure
Mode Identification with Evidence; (2) Severity Ranking with Deployment-Context Justification; (3)
Remediation Strategies. Submit as a PDF.

| SUMMATIVE SUBMISSION |
| :-- |
| * RAG Failure Diagnosis Report: minimum 400 words; three labeled sections; two failure modes identified with ≥2 specific output citations each; mechanistic cause for each; severity ranking justified against deployment context; two concrete remediations. Filename: Module3_Unit5_DiagnosisReport_[YourName].pdf. 20% of module grade.|


</details>

***


## Unit 6: Peer Discussion and Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 3.9 (peer review and final submission)

**Unit 6: Peer Discussion and Memory Architecture Specification Brief — Final Submission**

Unit 6 closes Module 3 with two activities: a structured peer discussion in which you share your capstone brief
outline and provide substantive architectural feedback to a classmate; and the final submission of the Memory
Architecture Specification Brief — the module's primary summative artifact. The peer discussion is not a formality:
RAG architecture decisions are highly context-dependent, and cross-domain feedback from classmates working on
different application domains will surface assumptions in your design that internal review cannot. Incorporate at
least two specific insights from peer review into your final brief.


<details>
  <summary>Click to expand</summary>

### Step 1 Peer Discussion — Share Brief Outline and Provide Architectural Feedback [ ~20 minutes ]

Post your Memory Architecture Brief Outline from Unit 4, Task 3 to the Module 3 Discussion Forum.
After posting, read at least one classmate's outline before composing your reply.

**Initial Post Requirements**

Your initial post must address two specific points. Posts that do not address both will not receive
participation credit.
1. Memory type selection argument: State which memory type(s) you selected for your target application
and present the most compelling argument for that choice relative to at least one alternative. Your
argument must specifically address the token cost vs. context fidelity trade-off for your deployment
context, referencing quantitative data from your Unit 3 Memory Comparison Table (e.g.,
'ConversationSummaryMemory's token cost at turn 8 was [X] vs. ConversationBufferMemory's [Y],
representing a [Z]% reduction, which is sufficient for our [N] sessions-per-hour volume target').
2. Most difficult RAG configuration decision: Identify the RAG pipeline configuration decision you found
most difficult to resolve — optimal chunk size, embedding model selection, retrieval method, or k
value — and describe how your Task 1 experiment data informed your final choice. If the data was
ambiguous or the experiment did not definitively answer the question, state that explicitly.

**Peer Reply Requirements**

Reply to at least one classmate's outline. Your reply must provide a substantive observation — one of
two acceptable response types:
* Question an assumption: identify one assumption in your classmate's architecture that may not hold
for their stated deployment context. Quote the specific assumption from their outline and explain what
property of their deployment context makes the assumption questionable.
* Identify an unaddressed failure mode: identify one RAG failure mode (hallucination, retrieval failure,
context overflow, semantic drift) that your classmate's described architecture may not adequately
address, and explain why their configuration makes that failure mode more likely.

| COMMON MISTAKE — READ BEFORE SUBMITTING |
| :-- |
| Generic encouragement does not constitute an acceptable peer reply. 'Great outline, I like your memory selection!' is not a substantive architectural observation. Your reply must demonstrate that you read the specific application, the specific memory type, and the specific RAG configuration your classmate described — not a generic RAG architecture. The peer review standard is: would a practitioner reading this reply receive actionable feedback for improving their system? |

### Step 2 Memory Architecture Specification Brief — Final Submission [ ~10 minutes (writing) + peer feedback integration ]

Following peer feedback, complete and submit the full Memory Architecture Specification Brief as the
primary summative artifact of Module 3. Expand the one-page outline from Unit 4, Task 3 into a
complete specification of minimum 600 words.

**Required Sections (all four must be present with substantive content)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Unit6-RequiredSections.png" width=700>

**Memory Architecture Specification Brief — Grading Rubric (30% of module grade)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Unit6-MemoryArchitecture.png" width=700>

| SUMMATIVE SUBMISSION |
| :-- |
| * Discussion Forum: initial post addressing both required points (memory type selection with quantitative trade-off data; most difficult configuration decision with experiment reference) + substantive peer reply (assumption challenge or failure mode identification).|
| * Memory Architecture Specification Brief: minimum 600 words; all five sections (a)–(e) present with substantive content; peer feedback integration paragraph quoting ≥2 specific insights; application-specific throughout. Filename: Module3_Unit6_MemoryBrief_[YourName].pdf. 30% of module grade. |


</details>

***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 05/18/2026 (C. Lizárraga) 



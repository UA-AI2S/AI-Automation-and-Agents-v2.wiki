## AI with Memory & Integrations: MCP, LangChain Tools & Agent Memory

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Path-to-AI-Memory.png" width=900>

## a. Self-Check Prompts (~30 minutes)

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've learned. If you're unsure how to answer, revisit the relevant reading before continuing.

**Prompt 1 - Parametric vs. Non-Parametric Memory**

In your own words, explain the difference between parametric and non-parametric memory. Give one concrete example from a professional domain (healthcare, legal, education, etc.) where non-parametric memory would be essential.

**Prompt 2 - RAG Pipeline Trace**

Trace the flow of a user query through the six stages of a RAG pipeline. At which stage are the most
consequential design decisions made - the decisions that most affect the quality of the final answer
- and why? Your answer must name the specific stage and explain the causal mechanism by which
a design decision at that stage propagates to answer quality.

**Prompt 3 - Memory Type Selection**

You need to maintain context across a 30-minute customer service conversation that involves multiple
product entities. The conversation involves a customer returning to the same session across two
separate contacts. Which LangChain memory type would you select, and what is the primary trade-off
of that choice? Your answer must name the memory type and the specific trade-off dimension (token
cost, context fidelity, or entity tracking accuracy).

## b. Guided Lab Exercise - RAG Pipeline

Platform setup: Download the Module 3 Lab Starter Notebook from the LMS ('Module3_Lab_Starter.ipynb'). Open
it in Google Colab (colab.research.google.com → File → Upload Notebook).

### Step A1 Environment Setup and Document Loading [~15 minutes]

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
3. One metadata field that could be used for retrieval filtering in Step A4's optional extension - and why
filtering on that field would improve retrieval precision for domain-specific queries.

| HINT |
| :-- |
| Run print(documents[0]) after loading to inspect the full structure of the first document object. The metadata dictionary on each Document object is the key to filtering retrieval to specific page ranges or document sections in Step A4. Knowing what metadata fields are available before you need them saves significant debugging time later. |

#### Step A2 Text Splitting and Embedding Generation [~20 minutes]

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
2. The content of three representative chunks - one from the beginning, one from the middle, and one
from the end of the corpus. For each, note whether the chunk ends at a coherent sentence boundary
or mid-sentence.
3. Whether chunk_overlap=50 appears sufficient to preserve context across the chunk boundary you
observed - note the last 50 characters of one chunk and the first 50 of the next.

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

| COMMON MISTAKE - READ BEFORE SUBMITTING |
| :-- |
| The most common Step A2 error is skipping the chunk inspection step and proceeding directly to embedding. A chunk_size=512 with the default separator list may split in the middle of a table row or a bulleted list, producing chunks with fragmented meaning that degrade retrieval quality in ways that are not visible until you run the evaluation queries in Step A3. Inspecting three representative chunks is not optional scaffolding - it is the diagnostic step that prevents silent pipeline failures. |

#### Step A3 RetrievalQA Chain Configuration and Testing [~15 minutes]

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

The marginal-context case is the most analytically important observation in Step A3 - it is a direct
demonstration of why RAGAS's faithfulness metric is necessary. Flag this query in your Lab Notebook
with the annotation 'potential faithfulness issue' - it will be relevant to your Unit 5 RAGAS analysis.

#### Step A4 Multi-Document Extension [~10 minutes]

Add a second document source to the vector store. A second PDF is provided in the LMS
(`Module3_Lab_Corpus_2.pdf`). Load it using PyPDFLoader, split it with the same splitter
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
chunk from the second document - this is the retrieval precision tradeoff of expanding the corpus.

| DELIVERABLE - SUBMISSION CHECKLIST |
| :-- |
| **Add to github: Completed Colab Notebook** (`.ipynb`): all cells executed with output visible. Filename: `Module3_Unit3_Lab_[YourName].ipynb`. |


## Unit 4: Hands-On Project 

### Task 1 Chunking and Retrieval Optimization Experiment [~75 minutes - LO 3.6]

Using the baseline RAG pipeline from Unit 3 and the provided shared evaluation corpus (20 domain-
specific queries with reference answers, available in the LMS as 'Module3_EvalSet.json'), conduct a
controlled 4-run parameter variation experiment. Change one variable at a time - this is a controlled
experiment, not an exploratory search.

**Experiment Run 1 - Small Fixed-Size Chunking (Baseline)**

* Configuration: chunk_size=256, chunk_overlap=25, retriever=similarity search, k=4
   * Task: Run the provided 10-query evaluation set from Module3_EvalSet.json. For each query,
score the answer quality on the provided 1–4 rubric (1=incorrect or hallucinated; 2=partially
correct; 3=correct but incomplete; 4=complete and grounded in retrieved context).
   * Record: individual query scores (10 values) and the mean score across all 10 queries. Record in
the Optimization Experiment Log template.

**Experiment Run 2 - Larger Fixed-Size Chunking**

* Configuration: chunk_size=512, chunk_overlap=50, retriever=similarity search, k=4
   *  Task: Re-run the same 10-query evaluation set. Record individual scores and mean score.
   *  Observation: For at least two queries, compare the chunks retrieved in Run 1 vs. Run 2. Note
whether larger chunks provided more complete context or introduced more irrelevant content into
the retrieved context.

**Experiment Run 3 - MMR Retrieval**

* Configuration: chunk_size=512, chunk_overlap=50, retriever=MMR (Maximal Marginal Relevance), lambda_mult=0.5, k=4
   * Task: Run the same evaluation set. MMR balances similarity to the query with diversity among
retrieved chunks - at lambda_mult=0.5, equal weight is given to relevance and diversity.
   * Implementation: `vectorstore.as_retriever(search_type='mmr', search_kwargs={'k': 4, 'lambda_mult': 0.5})`
   *  Observation: Note qualitative differences in the diversity of retrieved chunks compared to Run 2.
Record at least one query where MMR retrieval returned a meaningfully different set of source
documents than similarity search, and whether this improved or degraded answer quality.

**Experiment Run 4 - Metadata-Filtered Retrieval (Optional Extension)**

* Configuration: `chunk_size=512, chunk_overlap=50, retriever=similarity search with source metadata
filter`
   * Task: Apply a document source filter to restrict retrieval to a specific document in the multi-
document corpus from Step A4. Evaluate on 5 domain-specific queries that should only draw
answers from that document.
   * Implementation: `retriever = vectorstore.as_retriever(search_kwargs={'filter': {'source':
'Module3_Lab_Corpus.pdf'}, 'k': 4})`

**Optimization Experiment Log - Required Entries**

| Run | chunk_size | Retriever Type | Mean Score (1-4) | Key Observation |
| :-- | :--: | :--: | :--: | :-- |
| Run 1 - Small chunks | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |
| Run 2 - Larger chunks | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |
| Run 3 - MMR retrieval | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |
| Run 4 - Metadata filter (opt) | *[Record]* | *[Record]* | *[Record]* | *[write observation]* |

Conclusion paragraph (required - 2 paragraphs minimum): Paragraph 1 identifies the single
configuration change that produced the largest quality improvement between any two runs and explains
the mechanistic reason - why does that specific parameter change affect retrieval quality in the way
your data shows? Paragraph 2 identifies one configuration change that did not improve quality and
explains why the mechanism you expected did not produce the observed outcome.

| HINT |
| :-- |
| The mechanistic explanation is the most analytically demanding component of the Experiment Log. A mechanistic explanation specifies the causal pathway: 'Switching to MMR retrieval improved mean score from 2.7 to 3.1 because the query set contains several multi-faceted questions requiring evidence from multiple document sections. Similarity search retrieved four semantically similar chunks from the same passage, providing redundant context. MMR's diversity penalty selected chunks from four distinct sections, providing the breadth of evidence the LLM needed to answer completely.' This is mechanistic because it names the mechanism (diversity penalty) and the specific pathway from mechanism to outcome (breadth of evidence). 'MMR was better because it is more diverse' is descriptive, not mechanistic.| 

| SUMMATIVE SUBMISSION |
| :-- |
| **Optimization Experiment Log**: completed template with all four experiment runs (or three if Run 4 was skipped), raw scores, mean scores per run, and two-paragraph conclusion. Filename: `Module3_Unit4_ExperimentLog_[YourName].pdf`. |


#### Step A1 Four-Metric Plain-Language Interpretation [~10 minutes]

For each of the four RAGAS metrics, write one sentence interpreting the provided score in plain
language - what does this specific score mean for the end-user experience of this RAG system? The
sentence must be written for a non-technical stakeholder who has not read the RAGAS paper. Avoid restarting the metric definition - interpret score.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/RAGAS-Metric.png" width=700>


## Unit 6: Peer Discussion: Share Brief Outline and Provide Architectural Feedback [~60 minutes]

### Step 1: Discussion Post (~30 min)

Post your Memory Architecture Brief Outline from Unit 4, Task 3 to the Module 3 Discussion Forum.
After posting, read at least one classmate's outline before composing your reply.

**Initial Post Requirements**

The outline has four required sections:

**Section 1 - Target Application**

Identify the specific domain-specific conversational agent application you are designing. Examples:
clinical trial literature assistant, regulatory compliance chatbot, personalized tutoring system for
graduate-level statistics, internal knowledge management agent for a law firm. Be specific about the
domain - 'a customer service bot' is too generic; 'a B2B SaaS customer service agent handling tier-1
billing and account configuration queries with access to a 2,000-page product documentation corpus'
is sufficiently specific.

**Section 2 - Memory Type Selection**

Specify the memory type(s) you intend to implement. Write a preliminary two-sentence justification
addressing: (1) session length - how many turns per conversation does your target application
require, and how does that inform memory type selection? (2) entity complexity - how many distinct
named entities (products, users, accounts, concepts) must be tracked across a typical session? Your
justification must reference specific data from your Unit 3 Memory Comparison Table.

**Section 3 - RAG Pipeline Configuration**

Specify your proposed RAG pipeline configuration across four dimensions: embedding model choice
(OpenAI text-embedding-3-small, sentence-transformers/all-MiniLM-L6-v2, or equivalent) with
justification; vector store choice (Chroma, FAISS, Pinecone) with deployment context justification;
chunking strategy (chunk_size, chunk_overlap, splitter type) informed by your Task 1 experiment
results; retrieval method (similarity search, MMR, metadata-filtered) with the specific lambda_mult or
filter parameter you plan to use.

**Section 4 - Primary Architectural Trade-Off**

Identify the single most significant architectural trade-off in your design - the design decision where
accepting a cost in one dimension is necessary to achieve a benefit in another. Describe the
deployment context property that motivates your priority. Example: 'The primary trade-off is token cost
vs. context fidelity in the memory architecture. The target deployment processes 500 sessions per hour
with an average 12-turn conversation - at ConversationBufferMemory's token growth rate (observed:
[your Unit 3 data]), this yields [calculated] tokens per session at peak, which exceeds our [specified]
cost target by [percentage]. ConversationSummaryMemory reduces this to [calculated] tokens per
session, at the cost of [specific fidelity degradation observed in Unit 3 Turn 9 entity recall test].'

**Peer Reply Requirements**

Reply to at least one classmate's outline. Your reply must provide a substantive observation - one of
two acceptable response types:
* Question an assumption: identify one assumption in your classmate's architecture that may not hold
for their stated deployment context. Quote the specific assumption from their outline and explain what
property of their deployment context makes the assumption questionable.
* Identify an unaddressed failure mode: identify one RAG failure mode (hallucination, retrieval failure,
context overflow, semantic drift) that your classmate's described architecture may not adequately
address, and explain why their configuration makes that failure mode more likely.

| SUMMATIVE SUBMISSION |
| :-- |
| **Discussion Forum**: initial post addressing both required points (memory type selection with quantitative trade-off data; most difficult configuration decision with experiment reference) + substantive peer reply (assumption challenge or failure mode identification).|
| **Memory Architecture Specification Brief**: minimum 600 words; all five sections (a)–(e) present with substantive content; peer feedback integration paragraph quoting ≥2 specific insights; application-specific throughout. Filename: `Module3_Unit6_MemoryBrief_[YourName].pdf`. 30% of module grade. |


***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 05/20/2026 (M. Cosi) 



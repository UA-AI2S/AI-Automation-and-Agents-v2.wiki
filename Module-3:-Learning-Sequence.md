## AI with Memory & Integrations: MCP, LangChain Tools & Agent Memory

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents/blob/main/images/Path-to-AI-Memory.png" width=900>

***

The six units below operationalize the learning objectives defined in the Module's Overview into a structured
self-paced instructional sequence.

## Unit 1: Reading + Video Content

**Duration:** 1.5 hours | **Learning Objectives:** LO 3.1, LO 3.2, LO 3.3

This unit establishes the conceptual vocabulary for Module 3. A recurring limitation encountered
in Module 2's benchmarking activities — the agent's inability to recall prior interactions or draw on
private, domain-specific knowledge — directly motivates the content here. Learners engage
asynchronously with primary RAG literature and curated video content, connecting Module 2's
tool-calling architecture to the new concept of non-parametric memory. The reading selection
applies a segmentation principle: texts are chunked with designated reading scopes
(specified sections and abstracts) rather than full-paper reads, and video durations are
constrained to 15–20 minutes to maintain attentional sustainability consistent with evidence-
based multimedia learning design.

<details>
  <summary>Click to expand</summary>

**Assigned Readings**

* Lewis, P. et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP
tasks. NeurIPS 2020. [Read: Abstract + Sections 1–2]
* Gao, Y. et al. (2023). Retrieval-augmented generation for large language models: A
survey. arXiv:2312.10997. [Read: Sections 1–3]
* Bommasani, R. et al. (2021). On the opportunities and risks of foundation models.
arXiv:2108.07258. [Read: Section 2.1 on parametric vs. non-parametric knowledge]
* LangChain Documentation: Memory conceptual guide — ConversationBufferMemory,
ConversationSummaryMemory, ConversationEntityMemory,
VectorStoreRetrieverMemory. [python.langchain.com/docs/concepts/memory]
* Es, S. et al. (2023). RAGAS: Automated evaluation of retrieval augmented generation.
arXiv:2309.15217. [Read: Abstract + Sections 1–2 to preview evaluation framework]

**Curated Video Content (2 videos, ~35 min combined)**

* "Retrieval Augmented Generation (RAG) Explained" — IBM Technology YouTube
Channel (~18 min). Covers the full RAG pipeline — document ingestion, embeddings,
vector stores, retrieval, and augmented generation — with clear visual diagrams
appropriate for conceptual mapping to LO 3.2.
* "LangChain Memory Types Explained" — LangChain Official YouTube Channel (~18
min). Walks through the four principal memory types with code examples, directly
supporting LO 3.3 and the Unit 3 lab.

**Metacognitive Self-Check Prompts (ungraded)**

After completing the readings and videos, respond to the following prompts in writing before
proceeding to Unit 2. These responses are not submitted; they function as self-regulated learning
checkpoints (Zimmerman, 2002) to consolidate conceptual understanding and surface gaps
before the implementation units.
* In your own words, explain the difference between parametric and non-parametric
memory. Give one concrete example from a professional domain (e.g., healthcare, legal,
finance) where non-parametric memory would be essential.
* Trace the flow of a user query through the six stages of a RAG pipeline. At which stage
are the most consequential design decisions made, and why?
* You need to maintain context across a 30-minute customer service conversation that
involves multiple product entities. Which LangChain memory type would you select, and
what is the primary trade-off of that choice?

</details>

***

## Unit 2: Concept Quiz / Retrieval Check

**Duration:** 0.5 hours | **Learning Objectives:** LO 3.1, LO 3.2, LO 3.3

The concept quiz operationalizes retrieval practice. In a self-paced RAG module,
this unit serves two critical functions: it confirms that learners have internalized the
parametric/non-parametric distinction and the six-stage pipeline model before attempting hands-
on construction in Unit 3, and it identifies conceptual gaps that, if unaddressed, would produce
systematic implementation errors (e.g., confusing chunk overlap with chunk size, or misidentifying
which RAGAS metric targets which pipeline stage).

<details>
  <summary>Click to expand</summary>

**Quiz Specifications**

* Format: 15 questions — 10 multiple choice, 5 short answer (1–2 sentences each)
* Topics: parametric vs. non-parametric memory distinction (LO 3.1), RAG pipeline stage
identification and design consequences (LO 3.2), memory type comparison across four
criteria (LO 3.3)
* Passing threshold: 80% (12/15 correct); unlimited retakes with randomized question
order
* Feedback: detailed explanations provided immediately after each attempt, citing specific
readings and documentation
* Accessibility: available 24/7 on the LMS; compatible with assistive technologies

**Representative Sample Questions**

* Which stage of the RAG pipeline is responsible for converting raw text into numerical
representations that capture semantic meaning? (a) Document ingestion (b) Text
splitting (c) Embedding generation (d) Augmented generation
* An agent is deployed to answer questions about a company's internal policy documents,
updated weekly. Why is non-parametric memory essential for this use case rather than
relying on the LLM's parametric knowledge?
* Short answer: Name the LangChain memory type that is most token-efficient for very
long conversation sessions and explain the trade-off it makes to achieve that efficiency.
* In a RAG pipeline, which configuration change would most directly improve context
recall — the proportion of relevant documents retrieved from the total relevant set? (a)
Increasing chunk overlap (b) Increasing the number of retrieved chunks (k) (c) Switching
to a smaller embedding model (d) Reducing the chunk size
* Short answer: A developer reports that their RAG system produces contextually
accurate answers but frequently contradicts the source documents. Which RAGAS
metric would most directly measure this failure mode, and what pipeline component is
most likely responsible?


</details>

***

## Unit 3: Guided Lab Exercise — RAG Pipeline and Memory Configuration

**Duration:** 2.0 hours | **Learning Objectives:** LO 3.4 (primary), LO 3.5 (introductory)

This structured, step-by-step laboratory exercise walks learners through building a functional end-
to-end RAG pipeline and integrating conversational memory, directly translating the conceptual
RAG model from Unit 1 into executable code. The lab applies the worked-example effect: boilerplate code is pre-written and annotated; 
learners extend
each component progressively, with each step building on the previous. The platform is Google
Colab (free tier). A complete alternative implementation path using open-source sentence-
transformers and a locally hosted Ollama model is provided for learners without API access,
ensuring zero-cost accessibility across all enrollment contexts.

<details>
  <summary>Click to expand</summary>

**Lab A — End-to-End RAG Pipeline Construction (~60 min | LO 3.4)**

* Step 1 — Environment and Document Loading (15 min): Install required packages
(langchain, chromadb, openai or sentence-transformers); load the provided PDF corpus
using PyPDFLoader; inspect raw document objects and note metadata fields available
for retrieval filtering.
* Step 2 — Text Splitting and Embedding (20 min): Configure a
RecursiveCharacterTextSplitter with chunk_size=512 and chunk_overlap=50; run the
splitter on the loaded corpus; count total chunks and inspect 3 representative chunks to
verify coherent splitting; generate embeddings using the provided embedding model and
persist to a Chroma vector store.
* Step 3 — RetrievalQA Chain Configuration and Testing (15 min): Configure a
RetrievalQA chain with k=4 retrieved chunks; run 5 provided test queries; inspect the
source documents returned with each answer; note one case where the retrieved
context is clearly relevant and one where it is marginal.
* Step 4 — Multi-Document Extension (10 min): Add a second document source to the
vector store; re-run the 5 test queries; observe whether retrieval quality changes; record
observations in the Lab Notebook template.

**Lab B — Conversational Memory Integration (~60 min | LO 3.5)**

* Step 1 — ConversationBufferMemory (20 min): Add ConversationBufferMemory to the
RAG chain using ConversationalRetrievalChain; conduct an 8-turn conversation on the
provided test scenario; record the token count at turns 4 and 8 using the provided token
counting utility.
* Step 2 — Alternative Memory Type (25 min): Replace ConversationBufferMemory with
one alternative memory type of your choice (ConversationSummaryMemory
recommended for contrast); repeat the same 8-turn conversation; record token counts at
turns 4 and 8.
* Step 3 — Memory Comparison Table (15 min): Complete the provided Memory
Comparison Table template: for each memory type, record token cost at turn 4 and turn 8, qualitative assessment of context fidelity (1–5 scale with justification), and a
recommendation for a specific deployment scenario where that memory type would be optimal.


| DELIVERABLE: Guided Lab Submission |
| :--  |
| Submit the completed Colab notebook (.ipynb) with all cells executed and output visible, plus the completed Memory Comparison Table. This submission is formative — ungraded but required to unlock Unit 4. Automated rubric feedback is provided within 24 hours highlighting any incomplete pipeline stages or missing table entries |

</details>

***


## Unit 4: Hands-On Project — RAG Optimization and Architecture Design

**Duration:** 2.5 hours | **Learning Objectives:** LO 3.5 (extended), LO 3.6, LO 3.9 (draft initiation)

The Hands-On Project is the experiential core of Module 3. Learners advance from the guided
pipeline of Unit 3 to independent design and optimization, making real configuration decisions
with observable consequences in retrieval quality and token consumption. This three-task
structure embodies an Active Experimentation phase: learners systematically vary
parameters, collect structured data, and draw evidence-based conclusions — developing the
scientific reasoning habits that identify as a core AI literacy
competency. All artifacts become permanent entries in the Module Portfolio.

<details>
  <summary>Click to expand</summary>

**Task 1 — Chunking and Retrieval Optimization Experiment (~75 min | LO 3.6)**

Using the baseline RAG pipeline from Unit 3 and the provided shared evaluation corpus, conduct
a controlled parameter variation experiment:
* Experiment run 1 — Fixed-size chunking: set chunk_size=256, chunk_overlap=25; run
the provided 10-query evaluation set; record answer quality scores using the provided
rubric (1–4 scale per query) and compute mean score.
* Experiment run 2 — Larger fixed-size chunking: set chunk_size=512,
chunk_overlap=50; repeat evaluation; record and compare scores.
* Experiment run 3 — MMR retrieval: keep chunk_size=512; switch retriever from
similarity search to MMR (lambda_mult=0.5); repeat evaluation; note qualitative
differences in answer diversity.
* Experiment run 4 — Metadata-filtered retrieval (optional extension): add a document
source metadata filter; evaluate on 5 domain-specific queries; record precision
improvement.
* Deliverable: Optimization Experiment Log (structured template provided) with all four
runs, raw scores, mean scores, and a two-paragraph evidence-based conclusion
identifying the single configuration change that produced the largest quality improvement
and explaining the mechanism.

**Task 2 — Context Window and Token Budget Analysis (~45 min | LO 3.5 extended)**

Using your Unit 3 memory comparison data as a starting point, design a token budget
management strategy for a high-volume deployment scenario:
* Profile the token consumption of your best-performing RAG chain across 10 query-
response pairs using the provided profiling utility; compute mean input tokens, mean
output tokens, and mean total tokens per turn.
* Identify the single largest source of token consumption (retrieved context, conversation
history, or system prompt); propose one concrete reduction strategy (e.g., context
compression, retrieval k reduction, summary memory substitution).
* Implement the proposed strategy and re-profile; record before and after token counts
and assess any impact on answer quality.
* Deliverable: Token Budget Management Report (one page maximum) documenting
profile results, proposed strategy, implementation, and measured impact — submitted as
part of Module Portfolio.

**Task 3 — Memory Architecture Specification Brief: Draft Initiation (~30 min | LO 3.9)**

Begin the summative capstone document by completing the structured outline template provided
in the LMS. The brief will be refined after Unit 6 peer review and submitted as the module's primary
summative assessment.
* Identify your target domain-specific conversational agent application (e.g., clinical trial
literature assistant, regulatory compliance chatbot, personalized tutoring system)
* Specify the memory type(s) you intend to implement and provide a preliminary two-
sentence justification addressing session length and entity complexity requirements
* Outline your proposed RAG pipeline configuration: embedding model, vector store
choice, chunking strategy, and retrieval method
* Identify the single most significant architectural trade-off you anticipate and describe the
deployment context that motivates your design priority
* Deliverable: One-page Brief Outline — submitted with Portfolio; refined after Unit 6 peer
review

| PORTFOLIO SUBMISSION: Module 3 Hands-On Project |
| :-- |
| The combined deliverable — Optimization Experiment Log + Token Budget Management Report + Memory Architecture Brief Outline — constitutes the Module 3 Portfolio Submission (graded summative, together with the completed Memory Architecture Specification Brief submitted after Unit 6). Free-tier learners may substitute sentence-transformers + FAISS for any paid API embedding dependency, and Ollama for OpenAI generation. All evaluation rubrics apply equally to both implementation paths. |


</details>

***

## Unit 5: Case Study / Comparative Analysis — RAG Evaluation and Failure Diagnosis

**Duration:** 1.0 hour | **Learning Objectives:** LO 3.7, LO 3.8

Unit 5 develops evaluative capacity through two structured analytical tasks that move learners
beyond implementation toward principled quality judgment. The RAGAS evaluation protocol (Es
et al., 2023) provides quantitative metric scaffolding, making implicit quality standards explicit and
measurable — a critical support for the self-evaluation component of Zimmerman's (2002) self-
regulated learning framework. The degraded system diagnosis task then requires qualitative
analytical reasoning to connect metric patterns to specific pipeline failure modes, developing the
diagnostic competency that distinguishes expert AI practitioners from proficient implementers.

<details>
  <summary>Click to expand</summary>

**Part A — RAGAS Metric Interpretation (30 min | LO 3.7)**

Learners receive a pre-run RAGAS evaluation report for a provided RAG system test set (20
query-response pairs with source documents). The report includes all four RAGAS metrics:
faithfulness, answer relevance, context precision, and context recall.
* For each of the four RAGAS metrics, write a one-sentence interpretation of the provided
score in plain language — what does this score mean for the user experience of this
RAG system?
* Identify the two metrics showing the lowest scores. For each, identify the pipeline
component most likely responsible (retriever configuration, text splitting strategy, or
generator prompt) and provide a mechanistic explanation grounded in how that
component affects the specific metric.
* Propose one concrete, implementable remediation for each of the two weakest metrics
— not a general principle, but a specific configuration change (e.g., increase k from 3 to
6, switch from fixed-size to recursive splitter, add a re-ranking step).
* Deliverable: RAGAS Interpretation Worksheet (structured template provided, submitted
as summative — 25% of module grade)

**Part B — Degraded RAG System Diagnosis (30 min | LO 3.8)**

Learners receive access to a deliberately misconfigured RAG system (provided as a Colab
notebook) exhibiting two injected failure modes from the following set: hallucination (generator
ignores retrieved context), retrieval failure (vector store returns semantically unrelated chunks),
context overflow (retrieved context exceeds the effective context window), and semantic drift
(entity coreference breaks across conversation turns).
* Run the provided degraded system on the diagnostic query set (10 queries); observe the
system outputs alongside the retrieved source documents.
* Identify the two injected failure modes from the observed output patterns; for each, cite
at least two specific output examples as evidence.
* Rank the two failure modes by severity (impact on end-user task completion) and justify
the ranking with reference to the deployment context specified in the diagnostic
scenario.
* For each failure mode, specify a remediation strategy — a concrete configuration
change to the RAG pipeline — and explain the expected mechanism by which it would
reduce the failure frequency.
* Deliverable: RAG Failure Diagnosis Report (minimum 400 words, structured rubric
provided; submitted as summative — 20% of module grade)


</details>

***


## Unit 6: Peer Discussion and Capstone Submission

**Duration:** 0.5 hours | **Learning Objectives:** LO 3.9 (peer review and final submission)

Unit 6 instantiates a Social Presence component of the Community of Inquiry framework: asynchronous peer exchange creates a connected learning
community in which learners benefit from the diverse domain application perspectives of their
cohort. RAG architecture decisions are highly context-dependent — the optimal chunking strategy
for legal contracts differs substantially from that for clinical notes — making cross-domain peer
feedback genuinely informative rather than merely social. The discussion prompt is structured to
surface substantive architectural trade-offs rather than generic validation.

<details>
  <summary>Click to expand</summary>

| Discussion Prompt |
| :-- |
| Post your Memory Architecture Specification Brief outline from Unit 4, Task 3. In your initial post, address two specific points: (1) the memory type(s) you selected and the most compelling argument for that choice relative to at least one alternative — specifically addressing the token cost vs. context fidelity trade-off for your target deployment context; and (2) the RAG pipeline configuration decision you found most difficult to resolve (e.g., optimal chunk size, embedding model choice, retrieval k). In your reply to at least one classmate,
provide a substantive observation — either questioning an assumption in their architecture relative to their stated deployment context, or identifying a failure mode their design may not adequately address. Generic encouragement does not constitute an acceptable response.|

**Summative Capstone: Memory Architecture Specification Brief (Final Submission)**

Following peer feedback, complete and submit the full Memory Architecture Specification Brief as
the primary summative artifact of Module 3 (minimum 600 words). The brief must specify: (a)
memory type(s) selected with justification relative to session length and entity complexity; (b) RAG
pipeline configuration including embedding model, vector store, chunking strategy, and retrieval
method; (c) token budget management strategy; and (d) post-deployment evaluation protocol with
explicit reference to RAGAS or equivalent metrics. Incorporate at least two specific insights from
peer review, identified explicitly in a brief reflection paragraph appended to the document.

| GRADING RUBRIC — Memory Architecture Specification Brief (30% of module grade) |
| :-- |
| * Memory type selection and justification (25%): evidence-based rationale addressing session length, entity complexity, and token budget constraints |
| *  RAG pipeline configuration (25%): complete specification of embedding model, vector store, chunking strategy, and retrieval method with deployment-grounded justification |
| *  Token budget management strategy (20%): concrete, implementable approach with quantitative reference to token profiling from Unit 4 |
| * Evaluation protocol design (20%): explicit RAGAS metric targets and remediation criteria specified for post-deployment monitoring |
| * Writing quality and peer feedback integration (10%): academic register, clarity, and explicit incorporation of at least two peer review insights |

</details>

***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 05/14/2026 (C. Lizárraga) 



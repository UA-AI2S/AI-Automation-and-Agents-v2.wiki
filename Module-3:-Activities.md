## Total Recall: Memory Architectures and Retrieval-Augmented Generation

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Path-to-AI-Memory.png" width=900>

## a. Self-Check Prompts (~30 minutes)

Before moving on, answer the three prompts in a notes document or on a piece of paper. These won't be submitted or graded, they're meant to help you recall what you've learned. If you're unsure how to answer, revisit the relevant reading before continuing.

**Prompt 1 - Parametric vs. Non-Parametric Memory**

In your own words, explain the difference between parametric and non-parametric memory. Give one concrete example from a professional domain (healthcare, legal, education, etc.) where non-parametric memory would be essential.

**Prompt 2 - Six-Stage RAG Pipeline**

Name each of the six functional stages of a RAG pipeline with a brief description of what happens at each stage.

**Prompt 3 — Conversational Memory Patterns**

A debugging assistant runs sessions of 40 or more turns, and users often refer to decisions made 25 turns earlier. Which memory pattern (Buffer, Window, Summary, or Hybrid) would you choose? Name one detail that your choice might lose, and how you would detect that loss.

**Prompt 4 — Retrieval Optimization**

Your corpus contains the same policy paragraph copied into many documents, and answers keep citing that paragraph four times. Which retrieval setting would you change first, and which RAGAS metric would you expect to improve?

**Prompt 5 - RAGAS Diagnostic Interpretation**

Your RAG system scores high on context recall but low on faithfulness. Is the problem in retrieval, generation, or both? Identify the specific failure mode this indicates, and describe one remediation you would try first.

## b. Guided Lab Exercise — Build a RAG System Step by Step (~2 hrs)

| PLATFORM SETUP — READ BEFORE STARTING |
| :-- |
| All lab work runs in Google Colab (free tier). You do not need a paid subscription. You will need: (1) a Google account to run Colab; (2) an API key for LLM access. We use AI Verde ([https://chat.cyverse.ai](https://chat.cyverse.ai)) by default. Any OpenAI-compatible provider also works, and the notebook shows how to switch; (3) the file `roadrunner_ridge_corpus.zip` from your instructor. You upload it in Step 2. |

In this lab we build an assistant that answers visitors' questions about Roadrunner Ridge Preserve, a fictional nature preserve in the Sonoran Desert. A visitor can ask something like "Can I bring my dog on the Ironwood Loop?" and the assistant answers using the preserve's own documents. Since we made up the preserve, no language model has seen its rules or trail reports before. So when the assistant gets an answer right, we know it found the answer in our documents.

The technique is called retrieval augmented generation, or **RAG**. Instead of asking the model to answer from memory, we look up the parts of our documents that relate to the question and give them to the model. RAG has three stages:

1. **Retrieve:** find the pieces of our documents that are most related to the question
2. **Augment:** paste those pieces into the prompt
3. **Generate:** ask the model to answer using what we pasted

We build each stage ourselves, in plain Python, so you can see exactly what happens at each one. The lab is Part 1 of the notebook. Just follow along, running every cell. You do not need to write any code.

**Open the lab notebook:** [Module3_Roadrunner_Ridge_RAG_Starter.ipynb](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module3/Module3_Roadrunner_Ridge_RAG_Starter.ipynb)

### Notebook Flow Summary

1. Set up your key and choose a model
2. Load and read the documents
3. Ask the model without retrieval, so you have something to compare against
4. Split the documents into chunks, two different ways
5. Turn the chunks into embeddings
6. Retrieve the chunks that match a question
7. Build a prompt from the chunks and generate an answer
8. Break the pipeline on purpose, and decide which stage each failure comes from
9. Fix one failure, and check a case where RAG adds nothing

All instructions, 👀 What you should see notes, and 🤔 Predict before you run prompts are in the notebook.

| WHAT TO SUBMIT |
| :-- |
| Nothing separate for the lab. Part 1 is in the same notebook as the hands-on activity, so your Part 1 outputs are submitted with it. Keep them visible. |


## c. Hands-On Project: Fix and Measure Your RAG System (~1.75 hrs)

In this activity you continue in the same notebook with Part 2. You fix the failures from the lab that have the biggest effect, measure how well retrieval works, and compare the answers before and after your fixes.

### What to do

1. **Skip old documents.** Write the filter that uses the date inside each document to skip outdated chunks, and run the check cell.
2. **Write a better prompt.** Label each chunk with its source, and tell the model what to do when the answer is missing or two sources disagree.
3. **Measure retrieval.** Run the hit rate comparison for both chunking methods at three values of `k`, then say which setting did best and why some questions missed.
4. **Compare before and after.** Fill in the before and after table for each failure from the lab, and write a short reflection on what you would change next and how you would measure it.

| WHAT TO SUBMIT |
| :-- |
| **Add to GitHub**: the `.ipynb` file with Part 1 and Part 2 complete. All cells must be run with their output visible. Do not submit a notebook with empty output cells. Your Task 3 answer, Task 4 table, and reflection are filled in inside the notebook. Filename: `Module3_[YourName].ipynb`. |


## d. Peer Discussion: RAG Corpus Design for Your Domain (~30 minutes)

### Part 1: Discussion Post (~20 min)

Now that you have hands-on experience building and tuning a RAG pipeline, apply what you learned to your own domain. Post to the Module 3 Discussion Forum addressing the following:

**Section 1 — Domain and Document Sources**

Identify a specific domain where you would deploy a RAG system (your field of study, workplace, or a domain you're familiar with). List 2–3 document sources you would ingest into the knowledge base. For each source, specify: the document type (e.g., PDF reports, HTML documentation, spreadsheets, slide decks), approximate volume (number of documents or pages), and how frequently the content is updated.

**Section 2 — Document Characteristics and Pipeline Challenges**

Identify at least one characteristic of your documents that would require special handling in the RAG pipeline. Examples: dense tables or structured data that would be destroyed by naive text splitting; documents with headers/sections where semantic boundaries don't align with fixed character counts; mixed-format content (code + prose, or images with captions); domain-specific jargon that general-purpose embeddings may not represent well; multilingual content; legal or regulatory language where precise wording matters.

Explain how this characteristic would affect your chunking or retrieval strategy, referencing what you saw in the lab or hands-on activity (for example, a failure from Step 8 of the lab, or which questions missed in your hit rate comparison).

**Section 3 — Configuration Choices Informed by Your Results**

Based on your hands-on results, specify: (1) the chunking method you would start with (fixed-size pieces or splitting by heading) and why; (2) how many chunks (`k`) you would retrieve; (3) one filter or prompt rule you would add for your corpus, like the outdated-document filter or the "say when you don't know" rule from Part 2. Your justification must reference a specific observation from your notebook (e.g., "Splitting by heading had a higher hit rate at k = 3 because each answer sat under one heading — my documents are organized the same way because...").

### Part 2: Peer Reply (~10 min)

Reply to at least one classmate's post. Your reply must do one of the following:

* **Identify a chunking or retrieval risk:** Based on the document characteristics they described, identify a specific failure mode their proposed configuration might encounter. Explain why that failure mode is likely given their corpus properties.
* **Suggest an alternative approach:** Propose a different chunking strategy, retrieval method, or preprocessing step that could better handle one of their document characteristics. Explain the tradeoff your suggestion introduces.

| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in LMS Discussion thread. Addresses all three sections. Due before the reply deadline. |
| **Peer Reply**: substantive engagement (≥100 words) identifying a risk or suggesting an alternative. Due by the module deadline. |


***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 09/30/2026 (M. Yung) 



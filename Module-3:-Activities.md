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

## b. Guided Lab Exercise — Build a RAG Pipeline Step by Step (~2 hrs)

In this lab, we build an assistant that answers visitors' questions about Roadrunner Ridge Preserve, a fictional nature preserve in the Sonoran Desert.

A visitor can ask "Can I bring my dog on the Ironwood Loop?" and the assistant answers using the preserve's own documents, using **Retrieval Augmented Generation (RAG)**.

We build our pipeline using LangChain's text splitters and vector store.

### Requirements
+ A free Google account for Google Colab
+ An API key for LLM access. The notebooks use [AI Verde](https://chat.cyverse.ai) by default, but you can bring your own API key

### Open the notebook
1. Open the lab notebook in Colab: [Module3_Roadrunner_Ridge_RAG_Starter.ipynb](https://colab.research.google.com/github/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/materials/module3/Module3_Roadrunner_Ridge_RAG_Starter.ipynb)
2. Save your own copy. Choose **File**, then **Save a copy in Drive**, and your copy opens in a new tab. The notebook opens as a read-only copy, so Colab will not save your changes until you do this
3. Follow along, running every cell in Part 1. You do not need to write code for the lab

### What you'll do
+ Ask the model about the preserve without RAG, so you have something to compare against
+ Split the preserve's documents into chunks
+ Turn the chunks into embeddings and find the ones that match a question
+ Have the model answer from those chunks, and see where it still struggles

| WHAT TO SUBMIT |
| :-- |
| Nothing separate for the lab. Part 1 is in the same notebook as the hands-on activity, so your Part 1 outputs are submitted with it. |


## c. Hands-On Project: Improve and Update Your RAG Pipeline (~1.75 hrs)

In this activity you continue in the same notebook with Part 2. You improve the pipeline from the lab, and see how RAG lets you update what the assistant knows without changing the model.

### What you'll do
+ Help the assistant handle information that is out of date or missing
+ Find the retrieval settings that work best for the preserve's questions
+ Keep the assistant up to date when something at the preserve changes

| WHAT TO SUBMIT |
| :-- |
| **Add to GitHub**: the `.ipynb` file with Part 1 and Part 2 complete. All cells must be run with their output visible. Do not submit a notebook with empty output cells. Your prediction, chosen settings, new trail report, and reflection are filled in inside the notebook. |


## d. Peer Discussion: Design a RAG Assistant for Your World (~30 minutes)

### Part 1: Discussion Post (~20 min)

Think of a scenario where a RAG assistant would be helpful. It could be your work, your research, a class, a club, or a hobby. Post to the Module 3 Discussion Forum and pitch a RAG assistant for it. Your post should cover:

**The problem.** Who would use it, and what would they ask? Give one real question, word for word if you can. Where does the answer live now, and why is it hard to find?

**The documents.** What would your assistant read? Tell us one thing about those documents that would make this harder than it sounds. Maybe they contradict each other, change often, hide the answer in a table, or use specialized terms.

**The wrong answer.** Describe the worst realistic mistake your assistant could make. Who gets hurt, and how? What would you do to make it less likely?

### Part 2: Peer Reply (~10 min)

Reply to at least one classmate's post. Help them make their assistant better. You could:
+ **Add a question:** suggest a question a real user might ask that they haven't thought about, and how their assistant might handle it
+ **Share what you know:** if you've worked with similar documents or users, tell them what to watch out for
+ **Offer an idea:** suggest another way to keep their assistant from giving the wrong answer they described, or a document it should also read

| WHAT TO SUBMIT |
| :-- |
| **Discussion Initial Post**: submitted in LMS Discussion thread. Covers the problem, the documents, and the wrong answer. Due before the reply deadline. |
| **Peer Reply**: substantive engagement (≥100 words) that helps a classmate improve their assistant. Due by the module deadline. |


***

Created: 05/14/2026 (C. Lizárraga) <br>
Updated: 09/30/2026 (M. Yung) 



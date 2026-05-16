# Context-Aware Chatbot Using LangChain & RAG

This repository features a conversational AI chatbot that utilizes Retrieval-Augmented Generation (RAG) to fetch relevant data from a vectorized document store. Built with LangChain, FAISS, and an open-source Large Language Model (LLM), the chatbot retains multi-turn context and limits hallucinations by anchoring its answers in an explicitly defined knowledge base.

---

## 1. Project Overview

The objective of this project is to implement a conversational architecture that combines dense document retrieval with semantic text generation. Instead of relying purely on pre-trained internal parameters, the model dynamically reviews localized knowledge chunks to construct factual answers, preserving context across consecutive user interactions.

### Key Highlights

* **Fact-Grounded Responses:** Employs RAG workflows to feed verified knowledge snippets directly into the prompt context, dramatically reducing speculative generation.
* **Vector Similarity Search:** Uses vector space calculations to find and rank relevant document sections within milliseconds.
* **Context Preservation:** Keeps track of conversational history across multiple turns, permitting natural follow-up questions.
* **Open-Source Local Framework:** Designed using free, lightweight embeddings and local text generation models that can run completely on CPU without API keys.

---

## 2. Tech Stack & Dependencies

* **Language:** Python 3.10+
* **Core Libraries:** Language Model Orchestration (LangChain), Vector Indices (FAISS), Transformer Architectures (Transformers, Torch), Data Sourcing (Wikipedia Loader), and Interactive UI Design (Streamlit).

---

## 3. Repository Structure

1. Core Jupyter Notebook outlining document scraping, chunking strategies, vector configuration, chain construction, and multi-turn verification.
2. A standalone application file (`chatbot_app.py`) built to launch a web interface locally or inside Colab environments.
3. A localized FAISS index file directory (`faiss_kb_index`) containing the serialized vector database.
4. Project documentation (README.md).

---

## 4. System Architecture

The workflow operates systematically across document ingesting, spatial indexing, history tracking, and final contextual completion:

### 4.1. Knowledge Base Loading & Chunking

* Data is sourced dynamically from targeted topics covering foundational concepts like Artificial Intelligence, Machine Learning, Deep Learning, Natural Language Processing, and Large Language Models.
* Long-form documents are broken down via a recursive character text splitter into localized blocks of 500 characters each, utilizing a 50-character padding buffer to maintain sentence continuity across boundary lines.

### 4.2. Vector Storage Construction

* Document text blocks are converted into dense mathematical vectors using a sentence-transformer embedding configuration.
* The generated embeddings are structured inside a local FAISS vector store database, mapping out coordinates for real-time similarity checks.

### 4.3. Execution Chains & Memory

* A similarity retriever pulls the top 3 closest matching text blocks relative to the user's incoming query matrix.
* A conversation buffer memory preserves incoming questions and outward answers, formatting them as a structured message history.
* The conversational retrieval chain passes both the active chat logs and the newly retrieved documentation blocks to a local Seq2Seq generative text pipeline for compilation.

---

## 5. Usage & Deployment Workflow

The system is configured to launch as a standalone web portal or to run inside analytical notebooks.

### 5.1. Starting the Interface

* The notebook script compiles a unified Python script that leverages session state to manage rolling chat text.
* The application can be initiated from standard terminal platforms, creating an accessible chatting window in your default browser.

### 5.2. Pipeline Customization

* **Knowledge Corpus:** The document retrieval configuration can be directed toward alternative text streams, including local PDF collections, technical code repositories, or customer databases.
* **Model Scaling:** The local generation engine is swappable with broader proprietary endpoints (such as OpenAI's API GPT variants) to scale response fluency and logical complexity.

---

## 6. Insights & Takeaways

1. **Information Verification:** Connecting unstructured document blocks directly to the text generation prompt acts as an effective guardrail against algorithmic hallucinations.
2. **Sub-Millisecond Search:** Utilizing indexed spatial structures like FAISS ensures scaling potential, matching query parameters against large databases without processing bottlenecks.
3. **Conversational Memory Integration:** Incorporating historic conversation blocks explicitly allows the underlying model to decipher implicit pronouns and ambiguous follow-up phrasing.

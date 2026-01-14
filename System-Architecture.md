# System Architecture

This page describes the overall architecture of the **Physics Chatbot**, focusing on how data flows through the system and how Retrieval-Augmented Generation (RAG) is used to produce accurate, textbook-grounded responses.

---

## 🧩 Architectural Overview

The Physics Chatbot is built using a **Retrieval-Augmented Generation (RAG)** architecture.  
Instead of relying solely on a language model’s internal knowledge, the system retrieves relevant textbook content at query time and uses it as grounded context for response generation.

This approach significantly reduces hallucinations and ensures curriculum-aligned answers.

---

## 🔁 High-Level Data Flow

**End-to-end flow:**

1. Physics textbook content is preprocessed and stored in a vector database
2. User submits a query via the chat interface
3. Query is reformulated using chat history
4. Relevant textbook chunks are retrieved via semantic similarity
5. Retrieved context is injected into the prompt
6. A local LLM generates the final response

<img width="536" height="210" alt="RAG_architechture" src="https://github.com/user-attachments/assets/e266e781-f0e6-454c-b37c-b0730d654025" />

---

## 🧠 Core System Components

### 1. Knowledge Base
- Source: Class 9–10 physics textbook + limited external references
- Format: Markdown
- Purpose: Acts as the **single source of truth** for answers

The chatbot does not answer from general web knowledge; it is constrained to this curated knowledge base.

---

### 2. Chunking & Embedding Layer
- Textbook content is split into structured chunks
- Each chunk is converted into a vector embedding
- Embeddings are stored in a vector database

This layer enables semantic retrieval rather than keyword matching.

> Detailed chunking and embedding strategies are documented in separate Wiki pages.

---

### 3. Vector Database (ChromaDB)
- Stores embeddings along with metadata
- Performs fast similarity search at query time
- Fully local and offline-compatible

The vector database is queried for the **top-K most relevant chunks** per question.

---

### 4. Query Processing Module
- Reformulates user queries using chat history
- Converts follow-up questions into standalone queries
- Improves retrieval accuracy in multi-turn conversations

This prevents context loss during extended interactions.

---

### 5. Retrieval-Augmented Generation (RAG) Pipeline
- Retrieved chunks are injected into the prompt
- Prompt instructs the model to answer strictly from provided context
- Ensures factual grounding and relevance

The model is explicitly discouraged from hallucinating beyond retrieved content.

---

### 6. Language Model Layer
- Local open-source LLMs (via Ollama)
- Examples:
  - Llama 3.1 / 3.2
  - Mistral
  - Gemma 2

Models are selected for:
- Offline usability
- Reasonable reasoning capability
- Open-source licensing

---

### 7. User Interface
- Built using **Streamlit**
- Provides:
  - Chat-based interaction
  - Model selection
  - Conversation history
- Lightweight and easy to deploy locally

---

## 🎯 Why This Architecture?

This architecture was chosen to balance:

- **Accuracy** — grounded in textbook content  
- **Explainability** — transparent retrieval pipeline  
- **Offline operation** — no cloud or API dependency  
- **Modularity** — components can be improved independently  

Compared to a purely generative chatbot, this design:
- Reduces hallucinations
- Improves curriculum alignment
- Scales better for educational use cases

---

## 🔗 Next Sections

- **Chunking Strategy** — how textbook content is structured
- **Embedding & Vector Storage** — embedding generation and retrieval logic
- **Query Processing & Prompting** — prompt design and reformulation

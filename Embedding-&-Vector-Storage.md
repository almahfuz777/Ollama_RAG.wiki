# Embedding & Vector Storage

This page describes how text chunks are converted into vector embeddings and stored for efficient semantic retrieval within the Physics Chatbot’s Retrieval-Augmented Generation (RAG) pipeline.

---

## 🎯 Purpose of Embeddings

Embeddings transform textual content into dense numerical vectors that capture semantic meaning.  
This enables the system to retrieve relevant information based on **meaning**, not exact keyword matches.

In this project, embeddings serve as the foundation for:
- Context-aware document retrieval
- Curriculum-aligned responses
- Reduced hallucinations during generation

---

## 📥 What Gets Embedded

- All final chunks produced by the hierarchical chunking pipeline
- External reference materials (if used), processed with the **same chunking strategy**

Embedding all sources uniformly ensures consistent retrieval behavior across the knowledge base.

---

## 🔄 Embedding Workflow

1. Each chunk’s text content is passed to an open-source embedding model
2. The model produces a fixed-length vector representation
3. The vector is stored alongside:
   - Original text
   - Associated metadata (chapter, section, source)

Embeddings are generated **once during preprocessing** and reused at runtime.

---

## 🧠 Embedding Model Considerations

Two open-source embedding models were used and tested in the project:

- `nomic-embed-text`

This model was selected for embedding textbook chunks due to its strong performance in semantic search and RAG pipelines.

- `all-MiniLM-L6-v2`
This model was not used for retrieval in the live system, but for **quantitative evaluation of response similarity** against expected answers.

---

## 🗄 Vector Database: ChromaDB

### Why ChromaDB
ChromaDB is used as the vector store because it is:
- Lightweight and open-source
- Easy to integrate with LangChain
- Fully local and offline-compatible
- Fast enough for interactive query-time retrieval

---

### Stored Data Structure
Each record in the vector database contains:
- Embedding vector (from `nomic-embed-text`)
- Text chunk
- Metadata:
  - Chapter number
  - Chapter title
  - Section/topic
  - Source identifier

This structure supports both similarity search and metadata-aware filtering.

---

## 🔍 Retrieval at Query Time

When a user submits a query:

1. The query is optionally reformulated using chat history
2. The query text is embedded using the **same embedding model**
3. ChromaDB performs a similarity search against stored vectors
4. The **top-K most relevant chunks** are retrieved
5. Retrieved chunks are passed to the language model as grounded context

This ensures that responses are generated strictly from retrieved content.

---

## ⚙️ Practical Retrieval Settings

While configurable, the following defaults are used for balanced performance:

- **Top-K retrieval:** 3–8 chunks
- **Consistent chunk size:** ~1000 tokens
- **Metadata retention:** Enabled for traceability

These settings reduce noise while ensuring sufficient context coverage.

---

## 🧠 Design Rationale

Using a local vector database with precomputed embeddings provides:
- Fast query-time retrieval
- Deterministic behavior
- No external service dependency
- Better control over knowledge scope

This design aligns with the project’s **offline-first** and **education-focused** goals.

---

## 🔗 Next Section

➡️ **Query Processing & Prompting**  
Covers query reformulation, chat-history handling, and prompt design used for generation.

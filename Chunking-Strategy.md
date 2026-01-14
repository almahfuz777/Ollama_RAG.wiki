# Chunking Strategy

This page describes how textbook content is split into structured, retrieval-friendly units (chunks) for use in the Retrieval-Augmented Generation (RAG) pipeline.  
Effective chunking is critical for maintaining semantic coherence, improving retrieval accuracy, and reducing hallucinations.

---

## 🎯 Goals of Chunking

The chunking strategy is designed to:

- Preserve the semantic structure of the textbook
- Keep chunks small enough for efficient embedding and retrieval
- Minimize context loss across chunk boundaries
- Align retrieved content with user queries accurately

A purely fixed-size chunking approach was avoided, as it often breaks logical sections and degrades retrieval quality.

---

## 📄 Source Preparation

### Textbook Conversion
- The original physics textbook (PDF) is converted into **Markdown**.
- Structural elements such as chapters, headings, and subheadings are preserved.
- Markdown structure (`#`, `##`) is used as the primary signal for hierarchical splitting.

This ensures that chunk boundaries align with meaningful conceptual divisions.

---

## 🧱 Hierarchical Chunking Pipeline

Chunking is performed in **multiple stages**, with each stage applied only if the content exceeds the target size.

### Stage 1 — Chapter-Level Splitting
- The textbook is first divided by chapters.
- Each chapter becomes an initial parent chunk.
- Metadata such as chapter number and chapter title are attached.

This preserves high-level context and prevents cross-chapter contamination.

---

### Stage 2 — Header-Based Splitting (`#`)
- If a chapter chunk exceeds the target size (~1000 tokens), it is split using **primary headers**.
- Each header-based section becomes an independent chunk.

This step aligns chunks with major topic boundaries.

---

### Stage 3 — Subheader-Based Splitting (`##`)
- If a header-based chunk is still too large, it is further split using **subheaders**.
- This provides finer-grained segmentation while preserving topic coherence.

---

### Stage 4 — Recursive Fallback Splitting
- If structured splitting is insufficient, a recursive character-based splitter is applied.
- Parameters:
  - **Chunk size:** ~1000 tokens
  - **Chunk overlap:** ~200 tokens

The overlap ensures continuity between adjacent chunks, especially for definitions, equations, and multi-paragraph explanations.

---

## 🏷 Metadata Design

Each final chunk is stored with metadata to improve retrieval quality and traceability:

- Chapter number
- Chapter title
- Section or topic heading (if applicable)
- Source identifier (textbook or external resource)

Metadata allows:
- More precise retrieval
- Debugging of retrieval behavior
- Future filtering or scope control

---

## 🔍 Why This Approach Works

This hierarchical strategy offers several advantages:

- Maintains textbook structure and logical flow
- Reduces semantic fragmentation compared to fixed-size chunking
- Improves relevance of retrieved context
- Supports accurate, curriculum-aligned responses

By prioritizing structure before size, the system retrieves **conceptually meaningful content** rather than arbitrary text slices.

---

## 🔗 Next Section

➡️ **Embedding & Vector Storage**  
Covers how chunks are embedded, stored in ChromaDB, and retrieved at query time.

# Physics Chatbot — Technical Documentation

Welcome to the technical documentation for the **Physics Chatbot** project.  
This Wiki provides in-depth details about the system design, implementation choices, and evaluation methodology behind the chatbot.

The Physics Chatbot is an **offline, Retrieval-Augmented Generation (RAG)–based educational assistant** designed to help **Class 9–10 students** understand physics concepts and solve numerical problems using curriculum-aligned content.

---

## 📌 Project Overview

The chatbot combines a structured physics knowledge base with open-source language models to generate **accurate, context-aware responses**.  
Unlike generic chatbots, this system is constrained to textbook-aligned knowledge to minimize hallucinations and ensure educational reliability.

**Core goals:**
- Provide textbook-grounded physics explanations
- Support numerical problem-solving
- Operate fully offline using local LLMs
- Maintain low hallucination rates through retrieval grounding

---

## 🧠 System Architecture (High Level)

The system follows a **Retrieval-Augmented Generation (RAG)** pipeline:

1. Physics textbook and external resources are converted into structured text
2. Content is hierarchically chunked and embedded
3. Embeddings are stored in a vector database
4. User queries are reformulated using chat context
5. Relevant chunks are retrieved via semantic search
6. A local LLM generates the final response using retrieved context

A detailed architecture diagram and data flow explanation are available in the **System Architecture** section.

---

## 📚 Documentation Structure

This Wiki is organized into the following sections:

- **System Architecture**  
  High-level design, RAG pipeline, and data flow

- **Chunking Strategy**  
  How textbook content is split, structured, and prepared for retrieval

- **Embedding & Vector Storage**  
  Embedding generation, ChromaDB design, and retrieval behavior

- **Query Processing & Prompting**  
  Query reformulation, chat-history awareness, and prompt design

- **Evaluation & Results**  
  Testing methodology, metrics, failure cases, and analysis

Each section focuses on **design decisions and engineering trade-offs**, not just implementation steps.

---

## 🎯 Design Principles

The project is built around the following principles:

- **Offline-first** — No cloud dependency
- **Open-source only** — Models, tools, and libraries
- **Curriculum-constrained** — Textbook-aligned knowledge
- **Explainability** — Transparent retrieval and response generation
- **Modularity** — Easy to extend and improve

---

## 🚀 Getting Started

For a quick introduction and setup instructions, refer to the project README:

➡️ **README.md** — Project overview, features, screenshots, and setup

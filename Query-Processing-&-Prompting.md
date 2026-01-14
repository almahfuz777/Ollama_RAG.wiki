# Query Processing & Prompting

This page explains how user queries are processed in the Physics Chatbot, including chat-history handling, query reformulation, retrieval injection, and prompt design for grounded response generation.

---

## 🎯 Objectives

Query processing is designed to:

- Improve retrieval accuracy for follow-up and ambiguous questions
- Preserve multi-turn conversation context
- Ensure generated answers stay grounded in retrieved textbook content
- Reduce hallucinations by constraining the language model

---

## 🔁 Query-Time Pipeline (Overview)

When a user sends a message:

1. **Chat history is considered**
2. The message is **reformulated** into a standalone query (if needed)
3. The standalone query is embedded and used for **top-K retrieval**
4. Retrieved context is injected into a **grounded answer prompt**
5. The local LLM generates the response

This design prevents common failure modes where the retriever searches using incomplete follow-up queries like:
- “Why does that happen?”
- “Explain the second one.”
- “Now solve it.”

---

## 🧩 Query Reformulation (Contextualization)

### Why reformulation is needed
In multi-turn chat, users often ask follow-up questions that depend on previous turns. Without reformulation, retrieval becomes weak because the query lacks the necessary keywords and constraints.

Example:
- Turn 1: “What is pressure?”
- Turn 2: “How is it measured?”
Without context, Turn 2 is too vague for retrieval.

### How it works
The system uses a dedicated reformulation prompt that:

- Takes the latest user message + chat history
- Produces a **standalone question**
- Does **not** answer the question
- Preserves constraints and intent

**Design rule:** reformulation must enhance retrieval, not change meaning.

---

## 🧠 Grounded Answer Prompting

After retrieval, the chatbot uses a response-generation prompt that instructs the model to:

- Answer using the retrieved context
- Keep explanations suitable for Class 9–10 students
- Maintain conversational continuity
- Prefer clarity and step-by-step reasoning for problems

The goal is to make the language model behave like a **textbook-grounded tutor**, not a generic assistant.

---

## 📌 Prompting Roles

The prompting strategy is split into two responsibilities:

### 1) Reformulation Prompt
**Purpose:** Convert chat-dependent messages into standalone retrieval queries.

**Key requirements:**
- Use chat history only to clarify references
- Output only the rewritten question
- Avoid adding new facts or assumptions

---

### 2) Answer Generation Prompt
**Purpose:** Generate the final response using retrieved chunks.

**Key requirements:**
- Use retrieved context as the source of truth
- Explain concepts in student-friendly language
- Provide step-by-step solving when applicable
- Keep answers aligned with textbook content

---

## ⚙️ Practical Considerations

### Retrieval quality depends on query quality
Good reformulation improves:
- relevance of top-K chunks
- factual grounding
- response correctness

Bad reformulation causes:
- wrong chapter retrieval
- missing definitions/formulas
- off-topic generation

### Handling ambiguity
If the user query is underspecified, the system should:
- respond with the most likely interpretation from retrieved context
- optionally request clarification (when multiple interpretations exist)

---

## 🧠 Why This Design Works

This approach improves performance in real student conversations because it:

- Preserves context across turns without bloating the retriever query
- Makes retrieval robust for short follow-up messages
- Constrains the LLM to relevant textbook sections
- Produces more consistent, curriculum-aligned responses

---

## 🔗 Next Section

➡️ **Evaluation & Results**  
Covers test set creation, automated metrics, validation approach, and failure analysis.

# Evaluation & Results

This page describes how the Physics Chatbot was evaluated, including test set construction, automated metrics, and key findings from analysis. The goal of evaluation was to measure **semantic correctness**, **curriculum alignment**, and **robustness across question types**, not just surface-level similarity.

---

## ✅ Evaluation Goals

The evaluation process was designed to answer:

- Can the chatbot retrieve the correct textbook context?
- Does the generated response capture the intended meaning?
- How does performance vary across:
  - short factual questions
  - broad conceptual questions
  - mathematical/numerical problems

---

## 🧪 Test Set Creation

A large test set was constructed to simulate real student usage:

- **Total test cases created:** 4000
- Sources:
  - Questions and exercise problems extracted from the Class 9–10 physics textbook
  - Synthetic test cases generated using GPT-4 to increase diversity and realism
- Each test case included:
  - a query
  - an expected answer (reference response)
- Test cases were categorized by:
  - **question type** (short / broad / mathematical)
  - **textbook chapter** (to validate chapter-wise knowledge coverage)

This ensured broad coverage of the curriculum and different reasoning styles.

---

## 📏 Automated Evaluation Metrics

Multiple evaluation approaches were used because no single metric reliably captures correctness for educational QA.

### 1) Semantic Similarity (Cosine Similarity)
- Model used: **all-MiniLM-L6-v2**

**Method:**
- Generate embeddings for expected response and actual response
- Compute cosine similarity

**Strengths:**
- Effective for short, factual responses

**Limitations:**
- Can overestimate correctness for verbose but partially incorrect answers
- Not reliable for numerical reasoning
---

### 2) Token-Level Semantic Matching (BERTScore)
- Model used: **bert-base-uncased**
- Metric: BERTScore (F1)

**Strengths:**
- Captures fine-grained semantic overlap

**Limitations:**
- Struggles with mathematical expressions
- Less effective for long or explanatory answers
- Sensitive to phrasing differences

---

### 3) LLM-Based Semantic Validation
- Validator model: **Llama 3.2 (via Ollama)**
- Method:
  - A prompt-based evaluator checks whether the chatbot response captures the core meaning of the expected answer
  - The validator focused on semantic equivalence rather than exact wording.
  - Output is strictly `true` or `false`
- Purpose:
  - More aligned with how humans judge correctness in educational answers

**Strengths:**
- Closely aligned with human judgment
- Performs well for conceptual and numerical questions

**Limitations:**
- Higher computational cost compared to similarity metrics

---

## 🔎 Observations by Question Type

### Short (Factual) Questions
- The system handles direct, definition-based queries reliably.
- Retrieval quality is generally strong due to clear keyword alignment.

### Broad (Conceptual) Questions
- Performance improves significantly when retrieval grounding is strong.
- LLM-based validation reflects higher correctness than similarity-only metrics.

### Mathematical Questions
- The system correctly identifies relevant formulas and concepts.
- Errors primarily occur in multi-step numerical reasoning or arithmetic execution.
- Similarity-based metrics fail to capture correctness in these cases.

---

## ⚠️ Common Failure Patterns

- Correct conceptual setup followed by incorrect numerical calculation
- Overly verbose explanations that include minor factual inaccuracies
- Ambiguous queries leading to incomplete retrieval context

These failures highlight the limitations of purely generative reasoning for mathematics-heavy tasks.

---

## 🧠 Key Takeaways

- Retrieval grounding significantly improves response reliability
- Similarity-based metrics alone are insufficient for educational QA
- LLM-based validation provides the most realistic assessment of correctness
- Mathematical reasoning remains the most challenging aspect

---

## 🔎 Failure Case Pattern (Example)

A common failure mode observed:
- Correct setup but incorrect numerical reasoning or arithmetic steps
- Similarity metrics could not reliably detect correctness of math-based outputs

---

## 🚀 Identified Improvement Areas

- Integrating symbolic math tools (e.g., SymPy) for numerical accuracy
- Refining retrieval strategies for long, multi-step problems
- Expanding the knowledge base for broader topic coverage
- Incorporating user feedback for continuous improvement

---



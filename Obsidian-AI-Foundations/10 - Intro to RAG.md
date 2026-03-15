---
title: Intro to RAG
doc_id: ai-foundations-10
module_number: 10
doc_type: lesson
course: AI Foundations
audience: beginner
level: beginner
status: active
language: en
source_type: course_note
created: 2026-03-15
updated: 2026-03-15
estimated_minutes: 15
tags: [rag, retrieval, beginner, llm]
summary: "Beginner overview of RAG pipeline, why retrieval matters, and how to evaluate grounded answers."
keywords: ["retrieval augmented generation", "chunking", "embeddings", "citations"]
prerequisites: ["09 - Intro to AI Agents and Automation"]
next_modules: ["11 - RAG Metadata, Frontmatter, and Types"]
---
# Intro to RAG

## What Is RAG?

RAG = Retrieval-Augmented Generation.

It means:
1. Retrieve relevant information from your data.
2. Give that information to the LLM.
3. Generate an answer grounded in retrieved context.

---

## Why RAG Matters

- Reduces hallucinations
- Uses your own documents
- Gives more traceable answers

> [!note]
> RAG does not guarantee correctness. It improves grounding.

---

## Basic Pipeline (Beginner View)

1. Collect documents (PDF, docs, notes, FAQs).
2. Split into chunks.
3. Convert chunks to embeddings.
4. Store embeddings in a vector database.
5. Retrieve top relevant chunks for a user question.
6. Send question + chunks to the model.
7. Return answer (ideally with citations).

---

## Follow-Along Concept Lab (Noi + Pinokio)

- [ ] In Noi, ask your LLM to explain RAG in plain language.
- [ ] Ask for a visual analogy (library, index, and librarian).
- [ ] In Pinokio, browse one beginner RAG app/workflow and inspect its steps.
- [ ] Write your own 5-line summary of the RAG flow.

### Prompt to Use

```text
Teach me RAG like I am new to AI.
Use a "library" analogy.
Then map each analogy part to the real technical term.
Output as a two-column table.
```

---

## Typical Beginner Mistakes

- Chunk size too large
- No metadata (source/title/date)
- No citation requirement
- Assuming retrieval quality is always good

---

## Simple Evaluation Checklist

- [ ] Answer cites source chunks
- [ ] Source chunks are relevant
- [ ] Answer does not invent missing facts
- [ ] Fallback response exists when context is weak

---

## My Notes

- 

## Next

Go to [[14 - Intro to Media Generation]].

## Extended Context

RAG is often the first major upgrade from generic AI usage to trustworthy AI usage. Instead of asking the model to "remember everything," you provide targeted source context at answer time. This improves relevance, auditability, and confidence.

For learners, the key idea is simple: better retrieval usually matters more than a more complex model prompt.

## Related Topics to Explore

- Chunking strategies and metadata quality
- Retrieval evaluation with precision and recall intuition
- Citation-first answer formats for trust and review




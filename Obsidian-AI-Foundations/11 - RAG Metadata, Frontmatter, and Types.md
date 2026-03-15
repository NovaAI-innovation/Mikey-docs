---
title: RAG Metadata, Frontmatter, and Types
doc_id: ai-foundations-11
module_number: 11
doc_type: reference
course: AI Foundations
audience: beginner
level: beginner
status: active
language: en
source_type: course_note
created: 2026-03-15
updated: 2026-03-15
estimated_minutes: 15
tags: [rag, metadata, frontmatter, beginner, retrieval]
summary: "Metadata schema guide for RAG-ready notes plus beginner explanations of major RAG system types."
keywords: ["rag metadata", "yaml frontmatter", "rag types", "retrieval quality"]
prerequisites: ["10 - Intro to RAG"]
next_modules: ["12 - Intro to Spreadsheets + AI"]
---
# RAG Metadata, Frontmatter, and Types

## Goal

Define a clean metadata/frontmatter standard for RAG and understand the main types of RAG systems.

---

## Why Metadata Matters for RAG

RAG quality depends on retrieval quality.
Retrieval quality improves when documents have clear, consistent metadata.

Good metadata helps with:
- Better filtering (`topic = prompting`, `level = beginner`)
- Better ranking (recent or high-trust documents first)
- Better traceability (source, author, version)
- Better chunk context (module relationships and prerequisites)

---

## Recommended Frontmatter Fields (Beginner-Friendly)

Use YAML frontmatter at the top of each `.md` file.

```yaml
---
title: Intro to RAG
doc_id: ai-foundations-03
module_number: 3
doc_type: lesson
course: AI Foundations
level: beginner
status: active
created: 2026-03-15
updated: 2026-03-15
tags: [rag, retrieval, beginner, llm]
summary: Beginner introduction to RAG concepts, flow, and common mistakes.
keywords: [chunking, embeddings, vector database, citations]
prerequisites: ["02 - LLM Basics and Daily Use"]
next_modules: ["04 - Intro to Media Generation"]
source_type: course_note
language: en
---
```

---

## Metadata Field Explanations

**title**  
Human-readable document title.

**doc_id**  
Stable unique identifier for indexing and retrieval logs.

**module_number**  
Numeric ordering field for sequence-aware retrieval.

**doc_type**  
Content category (examples: `lesson`, `exercise`, `glossary`, `reference`, `index`).

**course**  
Course or knowledge base name.

**level**  
Audience level (`beginner`, `intermediate`, `advanced`).

**status**  
Lifecycle state (`active`, `draft`, `archived`).

**created / updated**  
Date tracking for freshness ranking and audits.

**tags**  
Broad topic labels for search filtering.

**summary**  
One short abstract used in retrieval previews.

**keywords**  
High-signal domain terms to improve lexical matching.

**prerequisites**  
Modules/documents learner should understand first.

**next_modules**  
Recommended follow-up reading.

**source_type**  
Origin classification (`course_note`, `policy`, `faq`, `external_doc`).

**language**  
Language code (`en`, `es`, etc.).

---

## Optional Advanced Fields

Add only if needed:

- `audience`: specific learner persona
- `difficulty_score`: numeric difficulty rating
- `estimated_minutes`: expected reading time
- `owner`: content maintainer
- `review_due`: next review date
- `citations_required`: true/false
- `sensitivity`: public/internal/restricted

---

## Practical Rules for RAG-Ready Notes

1. Keep `summary` concrete and under ~30 words.
2. Use stable `doc_id` values; do not change them casually.
3. Keep `tags` limited (3-8 high-quality tags).
4. Update `updated` whenever meaning changes.
5. Keep naming and field keys consistent across all notes.

---

## Different Types of RAG (Intro Level)

### 1) Naive RAG

Basic flow:
1. Embed docs
2. Retrieve top chunks
3. Pass chunks to LLM

Use when:
- You need a fast first implementation.

Limit:
- Retrieval quality may be inconsistent.

---

### 2) Retrieval-Optimized RAG

Improves retrieval with:
- Better chunking
- Metadata filters
- Hybrid search (keyword + vector)
- Reranking

Use when:
- You need higher precision and fewer irrelevant chunks.

---

### 3) Agentic RAG

Adds planning/tool logic:
- Query rewriting
- Multi-step retrieval
- Source validation loops
- Tool usage (DB/API/web)

Use when:
- Questions are complex and require multi-hop reasoning.

Limit:
- Higher complexity and latency.

---

### 4) Graph RAG

Uses graph relationships (entities, links, dependencies) for retrieval.

Use when:
- Knowledge has rich relationships (people, systems, concepts).

Limit:
- More setup and modeling effort.

---

### 5) Multimodal RAG

Retrieves across text + images (and sometimes audio/video).

Use when:
- Source knowledge includes diagrams, screenshots, or media assets.

Limit:
- Requires multimodal indexing and model support.

---

### 6) Corrective / Self-Reflective RAG

System checks retrieval quality and may re-retrieve or revise before final answer.

Use when:
- Reliability is important and incorrect retrieval is costly.

Limit:
- Extra compute and orchestration.

---

## Choosing a RAG Type (Simple Guide)

- Start with `Naive RAG` for learning.
- Move to `Retrieval-Optimized RAG` for production quality.
- Use `Agentic RAG` for multi-step tasks.
- Use `Graph RAG` for relationship-heavy knowledge.
- Use `Multimodal RAG` when text-only is not enough.
- Add `Corrective RAG` when reliability requirements are strict.

---

## Mini Exercise

Pick one existing module note and draft improved frontmatter using this guide.
Then answer:
- Which RAG type best fits your course notes today?
- What is the next upgrade you would make?

---

## My Notes

- 

## Next

Go to [[10 - Intro to RAG]] for core concepts and [[17 - Practical Exercises (Free LLM + Image Gen)]] for hands-on practice.

## Extended Context

Metadata is a practical lever for retrieval quality. Small improvements in naming, tagging, and summaries can produce large improvements in answer relevance and traceability. Treat metadata design as part of system design, not documentation overhead.

Start simple, then refine based on retrieval failures.

## Related Topics to Explore

- Metadata governance and schema evolution
- Offline retrieval evaluation with test questions
- Hybrid search and reranking fundamentals




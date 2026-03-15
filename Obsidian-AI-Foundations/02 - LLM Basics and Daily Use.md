---
title: LLM Basics and Daily Use
doc_id: ai-foundations-02
module_number: 2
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
tags: [llm, beginner, prompting, noi, pinokio]
summary: "Foundational LLM concepts, failure modes, and daily prompting workflow for practical beginner use."
keywords: ["llm basics", "prompting", "hallucinations", "daily workflows"]
prerequisites: ["01 - Setup (Pinokio + Noi Browser)"]
next_modules: ["03 - Prompting Patterns (Cheat Sheet)"]
---
# LLM Basics and Daily Use

## What Is an LLM?

An LLM (Large Language Model) predicts likely next tokens based on patterns in text.  
It is useful, but not a source of guaranteed truth.

> [!warning]
> Treat LLM output as a draft to verify, not final authority.

---

## What LLMs Are Good At

- Summarizing text
- Rewriting for clarity
- Brainstorming ideas
- Creating first drafts
- Explaining concepts at multiple levels

## Common Failure Modes

- Hallucinations (confident wrong answers)
- Missing context
- Overly generic advice
- Outdated or incorrect facts

---

## Beginner Prompt Template

Use this format:

1. `Role`: "You are a beginner tutor..."
2. `Task`: what to produce
3. `Context`: what the model should consider
4. `Constraints`: length, tone, format
5. `Output format`: bullets, table, checklist, etc.

### Example

```text
You are a beginner tutor.
Explain APIs to someone with no coding experience.
Use one analogy and one real-world example.
Keep it under 150 words.
Output: 5 bullet points.
```

---

## Follow-Along (Noi + Pinokio)

- [ ] Open your chat model in Noi Browser.
- [ ] Use the template above to ask 3 beginner questions:
  - What is an API?
  - What is a prompt?
  - What is model context?
- [ ] Ask the model to improve one of its own answers.
- [ ] Save best prompt and answer in your notes.

> [!tip]
> Ask: "What assumptions are you making?" to force clearer responses.

---

## Quality Check Before You Trust an Answer

- [ ] Is it specific?
- [ ] Does it include assumptions?
- [ ] Can you verify it from another source?
- [ ] Does it actually answer your question?

---

## Mini Exercise

Write one bad prompt and one improved prompt for the same question.  
Compare output quality in 3 bullets.

---

## My Notes

- 

## Next

Go to [[10 - Intro to RAG]].

## Extended Context

LLMs are best treated as "thinking and drafting accelerators." They are strong at structure, language, and first-pass reasoning, but they still require human judgment for accuracy, nuance, and final decisions.

In daily use, the biggest gains often come from simple tasks done consistently: rewriting, summarizing, outlining, and clarifying.

## Related Topics to Explore

- Prompt design patterns for consistent output quality
- Fact-check routines for high-confidence wrong answers
- Translating raw ideas into structured action plans




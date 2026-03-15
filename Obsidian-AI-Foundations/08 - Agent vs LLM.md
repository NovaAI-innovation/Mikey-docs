---
title: Agent vs LLM
doc_id: ai-foundations-08
module_number: 8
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
tags: [agent, llm, beginner, fundamentals]
summary: "Plain-language comparison of what LLMs do versus what agents do, with a practical decision checklist."
keywords: ["agent vs llm", "one-shot prompting", "workflow automation", "human oversight"]
prerequisites: ["07 - Personal AI Workflow System"]
next_modules: ["09 - Intro to AI Agents and Automation"]
---
# Agent vs LLM

## Goal

Understand the practical difference between a standalone LLM and an AI agent.

---

## Short Definition

**LLM**  
A language model that generates text from a prompt.

**Agent**  
A system that uses an LLM plus workflow logic and tools to complete multi-step tasks.

---

## Core Difference

An LLM answers.  
An agent acts (within defined limits).

---

## Comparison Table

| Aspect | LLM | Agent |
|---|---|---|
| Primary role | Generate responses | Execute workflows |
| Typical use | Single prompt -> single output | Multi-step task orchestration |
| Tool use | Optional/manual | Built-in and automated |
| Memory/state | Limited per conversation | Can track task state across steps |
| Reliability | Depends on prompt quality | Depends on prompt + workflow design |
| Human control | Review each response | Review checkpoints and guardrails |

---

## Practical Examples

### LLM Example
You ask: "Rewrite this email in a professional tone."  
It returns one rewritten draft.

### Agent Example
You ask: "Prepare my weekly update."  
It can:
1. Read notes
2. Extract action items
3. Draft update
4. Format output
5. Ask for approval before sending

---

## When to Use Which

Use an **LLM** when:
- You need quick drafting, summarizing, explaining, or ideation
- The task is short and one-step

Use an **agent** when:
- The task has repeatable multi-step flow
- Tools are needed (files, APIs, retrieval)
- You want consistent automation with checkpoints

---

## Common Misunderstanding

"Agent" does not mean "smarter model."  
It usually means better process around the model.

---

## Quick Decision Checklist

- [ ] Is this a one-step writing/thinking task? -> Use LLM
- [ ] Does this task require multiple steps/tools? -> Use agent
- [ ] Do I need repeatable automation? -> Use agent
- [ ] Do I just need a fast draft now? -> Use LLM

---

## My Notes

- 

## Next

Go to [[09 - Intro to AI Agents and Automation]] for beginner workflows.

## Extended Context

This distinction is critical for expectation setting. Many teams over-attribute results to the model and under-attribute results to process design. In practice, outcomes improve when workflow quality improves.

Teach this difference early to avoid tool misuse and confusion.

## Related Topics to Explore

- Workflow architecture for AI-assisted operations
- Human oversight models for automation
- Reliability tradeoffs between one-shot and multi-step systems




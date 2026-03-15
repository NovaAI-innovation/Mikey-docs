---
title: Prompting Patterns (Cheat Sheet)
doc_id: ai-foundations-03
module_number: 3
doc_type: reference
course: AI Foundations
audience: beginner
level: beginner
status: active
language: en
source_type: course_note
created: 2026-03-15
updated: 2026-03-15
estimated_minutes: 12
tags: [prompting, templates, beginner, llm]
summary: "Reusable prompting templates for explanations, writing, RAG grounding, code scripts, and media iteration."
keywords: ["prompt templates", "output formats", "constraints", "quality checks"]
prerequisites: ["02 - LLM Basics and Daily Use"]
next_modules: ["04 - Prompt Troubleshooting Playbook"]
---
# Prompting Patterns (Cheat Sheet)

## Goal

Use reusable prompt patterns to get clearer, more reliable AI outputs.

---

## Core Prompt Formula

Use this structure for most tasks:

1. Role
2. Task
3. Context
4. Constraints
5. Output format
6. Quality check

Template:

```text
Role: You are a [role].
Task: [what you need].
Context: [background and audience].
Constraints: [length, tone, do/don't].
Output format: [bullets/table/checklist].
Quality check: [assumptions, risks, verification points].
```

---

## Pattern 1: Explain for Beginners

Use when learning new concepts.

```text
Explain [topic] for a beginner.
Use plain language, one analogy, and one real example.
Keep under 180 words.
Output as 5 bullet points.
End with 3 common mistakes.
```

---

## Pattern 2: Improve Writing

Use for emails, docs, and posts.

```text
Rewrite the text below for clarity and brevity.
Audience: [audience].
Tone: [professional/friendly].
Keep key meaning unchanged.
Output:
1) revised version
2) 3 notable improvements
```

---

## Pattern 3: RAG Grounded Answer

Use with retrieved notes, SOPs, or policy documents.

```text
Answer using only the provided context.
If context is missing, say exactly what is missing.
Cite the source chunk labels in each key claim.
Output:
1) answer
2) citations
3) confidence (high/medium/low + why)
```

---

## Pattern 4: Code Helper Script

Use for small workflow automation tasks.

```text
Write a safe [PowerShell/Python] script for [task].
Add comments for each major step.
Include a dry-run option.
Do not perform irreversible actions.
Output:
1) script
2) run command
3) test plan with sample data
```

---

## Pattern 5: Media Prompt Iteration

Use for e-commerce and social content variants.

```text
Generate 5 prompt variants for [product/campaign].
Goal: [conversion, engagement, awareness].
Audience: [segment].
Keep brand tone: [tone].
Output table columns:
- Variant name
- Prompt
- Best channel (IG/TikTok/Ads)
- Why it might perform
```

---

## Prompt Debug Checklist

- [ ] Is the task specific and concrete?
- [ ] Did you include audience and context?
- [ ] Did you set output format?
- [ ] Did you ask for assumptions and limitations?
- [ ] Can you verify the final answer?

---

## Mini Exercise

Pick one weak prompt you used before.
Refactor it with the Core Prompt Formula.
Compare outputs in 3 bullets:
- Specificity
- Usefulness
- Accuracy

---

## My Notes

- 

## Next

Go to [[20 - Glossary]].

## Extended Context

Prompting is less about secret words and more about task design. Clear prompts reduce ambiguity for both you and the model. Over time, reusable templates become operational assets that improve speed and consistency across many tasks.

Think of this file as a starter library, not a fixed rulebook.

## Related Topics to Explore

- Prompt versioning and template management
- Output schema design for downstream workflows
- Iterative prompting with feedback loops




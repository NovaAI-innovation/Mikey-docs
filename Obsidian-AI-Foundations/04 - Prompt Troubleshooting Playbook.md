---
title: Prompt Troubleshooting Playbook
doc_id: ai-foundations-04
module_number: 4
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
tags: [prompting, troubleshooting, beginner, llm]
summary: "Debug playbook for weak prompts with concrete repair patterns and before/after improvement workflow."
keywords: ["prompt debugging", "iteration", "error patterns", "revision"]
prerequisites: ["03 - Prompting Patterns (Cheat Sheet)"]
next_modules: ["05 - AI Safety and Verification Basics"]
---
# Prompt Troubleshooting Playbook

## Goal

Fix weak AI outputs quickly using a repeatable troubleshooting method.

---

## Typical Prompt Failure Signals

- Output is generic and vague
- Answer ignores your real task
- Format is wrong (too long, wrong structure)
- Hallucinated details appear
- Tone does not match audience

---

## Prompt Debug Method

1. Clarify the task in one sentence.
2. Add missing context (audience, environment, constraints).
3. Specify output format.
4. Ask for assumptions and limitations.
5. Ask for revision based on your feedback.

---

## Follow-Along Drill

- [ ] Choose one bad prompt you used before.
- [ ] Run it and save output A.
- [ ] Rewrite using the Debug Method.
- [ ] Run revised prompt and save output B.
- [ ] Compare A vs B in clarity and usefulness.

### Repair Prompt Template

```text
Your previous answer was too [problem].
Revise it with these constraints:
- Task: [exact task]
- Audience: [audience]
- Format: [table/checklist/bullets]
- Length: [limit]
- Must include: [required items]
Also list assumptions and uncertainties.
```

---

## Quick Fix Patterns

- Too broad -> add scope and exclusions
- Too short -> request deeper steps and examples
- Too long -> set a word or bullet limit
- Too generic -> require concrete scenario and example
- Too risky -> require citations and confidence statement

---

## Mini Exercise

Take one prompt from each module so far and improve each once.
For each, write one line:
- Original weakness
- Specific fix
- Improvement result

---

## My Notes

- 

## Next

Go to [[07 - Personal AI Workflow System]].

## Extended Context

Most prompt failures are design failures, not model failures. When output quality is low, the fastest fix is usually tighter scope, clearer constraints, and better output formatting requirements.

Troubleshooting gets easier when you store before/after prompt versions.

## Related Topics to Explore

- Root-cause analysis for prompt errors
- Prompt debugging journals and pattern tracking
- Converting vague requests into measurable outputs




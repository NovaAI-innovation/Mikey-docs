---
title: AI Safety and Verification Basics
doc_id: ai-foundations-05
module_number: 5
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
tags: [safety, verification, beginner, ai]
summary: "Simple verification system for checking AI outputs, reducing risk, and documenting confidence."
keywords: ["verification", "risk checks", "source validation", "confidence"]
prerequisites: ["04 - Prompt Troubleshooting Playbook"]
next_modules: ["06 - Practical AI for Work Tasks"]
---
# AI Safety and Verification Basics

## Goal

Build a simple habit for checking AI output before you trust or use it.

---

## Why This Matters

AI can produce useful drafts quickly, but it can also be wrong with high confidence.
Your job is not to distrust everything.
Your job is to verify important claims before action.

> [!warning]
> High confidence is not the same as high accuracy.

---

## 5-Step Verification Routine

1. Identify the key claim.
2. Ask what evidence supports it.
3. Cross-check with at least one trusted source.
4. Check date relevance (is the info current?).
5. Record what you verified and what remains uncertain.

---

## Follow-Along (Noi + Notes)

- [ ] Ask your model a practical question you care about.
- [ ] Ask it to list assumptions explicitly.
- [ ] Verify the top 2 claims from trusted sources.
- [ ] Mark each claim as: verified, unclear, or false.
- [ ] Save the result in your notes.

### Prompt to Use

```text
Answer the question, then provide:
1) key claims
2) assumptions
3) what evidence would verify each claim
4) confidence level per claim
```

---

## Common Risk Areas

- Health, legal, and financial advice
- Product specs and pricing
- Policies, regulations, and deadlines
- Technical instructions that can break systems

---

## Safety Checklist

- [ ] Did I verify facts that impact decisions?
- [ ] Did I check for missing context?
- [ ] Did I confirm data/date freshness?
- [ ] Did I avoid sharing sensitive information?
- [ ] Did I keep a human review step?

---

## Mini Exercise

Pick one AI answer from this week.
Write 3 bullets:
- What was useful
- What needed verification
- What changed after verification

---

## My Notes

- 

## Next

Go to [[04 - Prompt Troubleshooting Playbook]].

## Extended Context

Safety in practical AI is mostly a process discipline. You do not need perfect certainty; you need a reliable method for checking high-impact claims before acting. This protects users, teams, and decisions from preventable errors.

Verification should be built into every workflow, not added at the end.

## Related Topics to Explore

- Risk tiers for AI-assisted tasks
- Human-in-the-loop review checkpoints
- Source reliability and evidence grading




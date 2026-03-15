---
title: Practical Exercises (Free LLM + Image Gen)
doc_id: ai-foundations-17
module_number: 17
doc_type: exercise
course: AI Foundations
audience: beginner
level: beginner
status: active
language: en
source_type: course_note
created: 2026-03-15
updated: 2026-03-15
estimated_minutes: 25
tags: [exercises, beginner, llm, image-generation, automation]
summary: "Hands-on exercise set using free LLM and image tools plus safe script-generation practice tasks."
keywords: ["hands-on tasks", "free tools", "practice", "skill application"]
prerequisites: ["16 - Tool Comparison for Beginners"]
next_modules: ["18 - Capstone Project (Beginner)"]
---
# Practical Exercises (Free LLM + Image Gen)

## Goal

Complete hands-on exercises using free-access tools:
- A free-provider chat LLM
- A free image generation model/tool
- LLM-assisted helper scripts in `ps1` or `bash`

---

## Tool Requirement (Free Access)

Use any tools that are free to start.
Examples:
- Free chat LLM in browser
- Free image generation app/site or local model
- Local terminal for PowerShell or Bash

> [!note]
> You do not need paid APIs for these exercises.

---

## Exercise 1: Better Prompt, Better Output

### Objective
Improve one weak prompt into a high-quality structured prompt.

### Steps
- [ ] Write one basic prompt for a real task.
- [ ] Run it and save Output A.
- [ ] Rewrite using role, task, context, constraints, format.
- [ ] Run revised prompt and save Output B.
- [ ] Compare A vs B in 3 bullets.

### Completion Criteria
- [ ] Both prompt versions saved
- [ ] Clear quality improvement explained

---

## Exercise 2: Daily Productivity with LLM

### Objective
Use AI to complete one practical daily task end-to-end.

### Task Options
- Draft a professional email
- Summarize meeting notes with action items
- Create a one-day work plan

### Steps
- [ ] Provide raw input to the model.
- [ ] Request output in a strict format.
- [ ] Verify names, dates, and facts.
- [ ] Produce final version ready to use.

### Completion Criteria
- [ ] Final output is usable with minimal edits
- [ ] Verification notes included

---

## Exercise 3: Intro RAG-Style Grounded Answer

### Objective
Simulate grounded answering by giving the model source text and requiring citations.

### Steps
- [ ] Copy 2-3 short source passages into prompt context.
- [ ] Ask a question answerable from those passages only.
- [ ] Require citation tags per claim (`[Source 1]`, `[Source 2]`).
- [ ] Ask model to state what is unknown.

### Completion Criteria
- [ ] Answer includes source-cited claims
- [ ] Unknown/missing info is explicitly identified

---

## Exercise 4: Image Generation Variant Test

### Objective
Create and compare campaign-ready visual variants from one concept.

### Steps
- [ ] Pick one concept (example: product hero image).
- [ ] Generate 3 style variants:
  - Realistic
  - Minimal poster
  - Social ad style
- [ ] Keep subject constant; change only style variables.
- [ ] Pick best variant and explain why.

### Completion Criteria
- [ ] 3 outputs generated
- [ ] One selected with clear selection criteria

---

## Exercise 5: LLM-Assisted Helper Script (`ps1` or `bash`)

### Objective
Use a free-provider LLM to generate a simple helper script for a repeat task.

### Script Ideas
- Batch rename files in a folder
- Create dated project folders automatically
- Preview cleanup targets (dry-run) before deletion
- Archive files older than N days

### Steps
- [ ] Pick `PowerShell (.ps1)` or `bash (.sh)`.
- [ ] Prompt the LLM to produce a safe script with comments.
- [ ] Require dry-run/preview mode.
- [ ] Test on a sample folder first.
- [ ] Run final script on real folder only after validation.

### Safe Prompt Template

```text
Write a beginner-friendly [PowerShell/Bash] helper script for this task: [task].
Requirements:
- include comments
- include dry-run mode
- do not perform irreversible actions by default
- print clear status messages
Output:
1) full script
2) how to run
3) test checklist
```

### Completion Criteria
- [ ] Script runs successfully on test data
- [ ] Dry-run behavior confirmed
- [ ] One practical time-saving use documented

---

## Exercise 6: Mini Capstone (Combine 3 Skills)

### Objective
Combine LLM prompting, media generation, and helper scripting in one mini workflow.

### Example Flow
1. Use LLM to draft a product/social campaign brief.
2. Generate 2-3 image prompt variants and outputs.
3. Use LLM to build a helper script that organizes outputs into dated folders.

### Completion Criteria
- [ ] Workflow documented in steps
- [ ] Assets and script saved
- [ ] One lesson learned and one improvement next time

---

## Submission Template

```text
Exercise:
Tools Used:
Input:
Output:
Verification:
What Worked:
What I Will Improve:
```

---

## My Notes

- 

## Next

Return to [[18 - Capstone Project (Beginner)]] or [[00 - Start Here]].

## Extended Context

Exercises are where understanding becomes skill. Keep each exercise outcome-focused: what changed in speed, quality, or confidence after using AI? Documenting this makes improvement visible and repeatable.

Free tools are sufficient for learning fundamentals when the process is disciplined.

## Related Topics to Explore

- Skills assessment rubrics for beginner AI practice
- Evidence-based learning logs and reflection prompts
- Designing progressive exercise difficulty




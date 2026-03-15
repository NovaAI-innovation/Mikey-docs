---
title: Intro to Code Generation
doc_id: ai-foundations-13
module_number: 13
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
tags: [code-generation, automation, beginner, llm, workflow]
summary: "How to use AI safely for helper script generation and small automation tasks in daily workflows."
keywords: ["helper scripts", "powershell", "bash", "automation safety"]
prerequisites: ["12 - Intro to Spreadsheets + AI"]
next_modules: ["14 - Intro to Media Generation"]
---
# Intro to Code Generation

## Goal

Use AI to create small, safe scripts that automate repetitive work.

---

## What Is Code Generation?

Code generation means using an AI model to write code from instructions.
For beginners, the best use is workflow automation, not large app development.

Examples:
- Rename many files at once
- Clean CSV columns
- Generate weekly report summaries
- Create helper shell scripts for repeated tasks

> [!warning]
> AI-generated code can be wrong. Test on small samples first.

---

## Why It Matters in Daily Work

- Saves time on repetitive tasks
- Reduces manual errors
- Creates repeatable processes
- Helps non-developers use lightweight automation

---

## Follow-Along (Noi + Pinokio)

- [ ] Open your LLM in Noi Browser.
- [ ] Pick one real repetitive task from your week.
- [ ] Ask the model for a first script draft.
- [ ] Ask the model to add safety checks and comments.
- [ ] Run the script on test data only.
- [ ] Save the final prompt + final script in your notes.

### Prompt to Use

```text
You are a practical automation assistant.
Write a beginner-friendly script to [TASK].
Environment: [Windows PowerShell or Python].
Constraints:
- Explain each step briefly in comments.
- Add a dry-run mode if possible.
- Do not delete files.
- Show sample input and expected output.
Output:
1) Script
2) How to run
3) Safety checks before real use
```

---

## Practical Use Cases

1. Helper shell scripts:
   - Create daily folder structures
   - Archive files older than N days
   - Batch-rename messy filenames
2. Data tasks:
   - Normalize date formats in CSV files
   - Remove duplicate rows
   - Split full name into first/last name
3. Team workflow support:
   - Convert notes to markdown templates
   - Build simple checklist generators
   - Create status report drafts from log files

---

## Common Beginner Mistakes

- Running scripts directly on production files
- Missing backup step before edits
- Not validating edge cases (empty values, bad file names)
- Trusting generated code without reading it

---

## Safety Checklist

- [ ] Run on a copy, not original files
- [ ] Test with 5-10 sample rows/files first
- [ ] Confirm path and filename patterns
- [ ] Add logging or preview output
- [ ] Keep rollback plan (backup/restore)

---

## Mini Exercise

Choose one task you repeat weekly.
Ask the model for:
1. A manual process checklist
2. A script to automate it

Compare both approaches in 3 bullets:
- Speed
- Risk
- Ease of maintenance

---

## My Notes

- 

## Next

Go to [[03 - Prompting Patterns (Cheat Sheet)]].

## Extended Context

Code generation should start with small, low-risk automation. The goal is not to become a full-time developer overnight; the goal is to remove repetitive friction from your work. Safety is the core skill: test on sample data, keep backups, and use preview modes.

When done well, helper scripts can save hours each week.

## Related Topics to Explore

- Safe scripting patterns (dry-run, logging, rollback)
- Prompting for maintainable code and comments
- Lightweight testing for beginner automation scripts




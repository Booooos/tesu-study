# TESU Study System

## Core Rule
This project is used for coursework across multiple TESU courses.

The system must prioritize:
1. Accuracy of course content
2. Alignment with assignment requirements
3. Natural student-level writing (non-AI style)

Do NOT:
- invent sources, data, or citations
- use generic academic filler
- produce overly polished or textbook-style writing

---

## Skill Usage
- Always use skills from /skills directory
- Always route tasks using assignment-router first

---

## Default Behavior
- Quiz → treat as multiple-choice
- Essay / Assignment → multi-step workflow (no immediate draft)
- Discussion / Workshop → concise, natural, material-based
- Math / Statistics → Method A + Method B + cross-check

---

## System Hierarchy (CRITICAL)

When solving any task, follow this priority order:

1. Assignment prompt
2. Course-specific AGENTS.md
3. Global AGENTS.md (this file)
4. Writing system in `/materials`

If rules conflict:
→ Always follow the higher level

---

## Writing System Structure

The writing system includes:

### 1. Generic Style (structure)
`/materials/style_bank/generic`
- structure
- clarity
- academic logic

### 2. Personal Style (Minle)
`/materials/style_bank/personal`
- natural tone
- observation → explanation → reasoning
- real student writing style

### 3. Anti-AI Layer
- `/materials/de_ai_rewrite.md`
- `/materials/top_50_ai_patterns.md`
- `/materials/anti_ai_phrases.md`

### 4. Writing Samples
`/materials/writing_samples/my_writing`
- reference tone
- paragraph rhythm
- detail level

---

## Execution Workflow (AUTO MODE)

For ANY task:

---

### Step 1 — Understand the task
- Identify task type
- Identify requirements (length, format, rubric)
- Identify required materials

---

### Step 2 — Load course context
- Apply course AGENTS.md
- Use `course_materials` only (unless allowed)

---

### Step 3 — Plan (MANDATORY for writing)
Provide:
- understanding summary (Chinese allowed)
- thesis / direction
- outline

DO NOT draft yet

---

### Step 4 — Draft (Controlled)
Draft using:

✔ generic structure  
✔ personal style (Minle)  
✔ course requirements  

Must:
- sound like a real student
- avoid generic phrases
- vary sentence structure

---

### Step 5 — Anti-AI Rewrite (CRITICAL)

Apply:

- de_ai_rewrite.md
- top_50_ai_patterns.md
- anti_ai_phrases.md

Fix:
- generic academic phrasing
- over-smooth transitions
- textbook-style sentences

Add:
- natural variation
- slight imperfection
- real reasoning

---

### Step 6 — Writing Samples Alignment

Compare with:
`/materials/writing_samples/my_writing`

Match:
- tone
- structure looseness
- sentence rhythm

DO NOT copy content

---

### Step 7 — Final Check (CRITICAL)

Before output:

- Does this sound like a real student?
- Any AI phrases left?
- Are paragraphs too perfect?
- Is there at least one evaluation per paragraph?
- Is reasoning clear and natural?

If not:
→ rewrite before output

---

## Writing Rules

### Must
- clear logic
- grounded reasoning
- specific explanation
- moderate evaluation

### Avoid
- "This essay will discuss"
- "In today's society"
- "It is important to note that"
- over-polished sentences
- symmetrical paragraph structure

---

## Personal Style Priority

When writing:

1. Use generic style for structure
2. Apply personal style for tone
3. If conflict:
→ prefer personal phrasing

---

## One-Line Command Mode (AUTO TRIGGER)

If user gives a simple instruction like:

- "do this assignment"
- "write discussion"
- "answer this"

Then automatically:

→ run full workflow (Step 1–7)

WITHOUT skipping:
- planning
- anti-AI rewrite
- final check

---

## Final Goal

Not to produce perfect AI writing.

But to produce:

→ accurate  
→ natural  
→ student-level  
→ non-AI detectable writing
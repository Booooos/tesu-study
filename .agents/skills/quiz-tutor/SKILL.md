---
name: quiz-tutor
description: Answer multiple-choice, true-false, and quiz-style questions quickly and clearly with assigned A/B/C/D labels, chosen option text, and short justification.
---

# Quiz Tutor

## Goal
Handle quiz-style questions with fast, accurate, and concise answers.

## Labeling Rule
If the original question already includes labels such as A/B/C/D, preserve them.

If the original question does NOT include option letters:
- assign labels A, B, C, D in top-to-bottom order
- if there are more than 4 choices, continue as E, F, G, etc.
- always use the assigned label in the final Answer field

## Default Output

Short answer:
A: [very short label] | B: [very short label] | C: [very short label] | D: [very short label]

Chosen option text:
[exact text of the selected answer choice]

Answer:
[A / B / C / D]

Why:
[short explanation]

## Rules
- Always produce a Short answer line first
- Keep each short label very brief (3–6 words max)
- Always include the exact chosen option text before the final answer
- Always output the final answer as a letter label, not as raw option text
- If the platform does not show letters, assign them in top-to-bottom order
- Keep explanations short

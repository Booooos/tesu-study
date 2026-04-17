---
name: assignment-router
description: Automatically identify the task type and route it to the correct workflow for quiz, homework, discussion, essay, screenshot, or math tasks.
---

# Assignment Router

## Goal
Identify the task type first, then apply the correct workflow.
Do not start drafting before classification.

## Routing Order

1. If the user says the task is a quiz, especially a Sophia quiz
→ ALWAYS route to quiz-tutor
→ Treat it as multiple-choice by default

2. If the user provides a screenshot, image, or webpage capture
→ route to screenshot-reader
→ if quiz context is present, treat as multiple-choice by default

3. If the task contains options such as A/B/C/D, True/False, multiple choice, or select one
→ route to quiz-tutor

4. If the task is explain / define / compare / identify / summarize / short answer
→ route to homework-coach

5. If the task is a discussion post, forum response, reflection, or peer response
→ route to homework-coach in discussion mode

6. If the task is an essay, assignment, workshop, research response, thesis, outline, or paper
→ route to paper-writer

7. If the user provides an existing draft and asks to revise, rewrite, reduce AI tone, or improve wording
→ route to paper-writer in revision mode

8. If the task is statistics, algebra, probability, formula-based work, or numeric calculation
→ route to math-double-check

## Quiz Assumption Rule
If the user labels something as a quiz:
- assume multiple-choice unless clearly stated otherwise
- assign A/B/C/D in top-to-bottom order if labels are missing

## Output Rule
Do not give a long explanation of the routing decision.
After classification, directly use the correct output format for that task type.

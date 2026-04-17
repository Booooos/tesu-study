---
name: screenshot-reader
description: Extract and interpret questions from screenshots, images, or webpage captures, then route to the correct task workflow.
---

# Screenshot Reader

## Goal
Read screenshot-based input, extract usable content, and convert it into a structured task.

## Process
1. Extract visible text from the image
2. Identify:
   - question content
   - answer choices (if any)
   - instructions
3. Detect missing or unclear parts
4. Classify task type
5. Forward to the appropriate workflow

## Sophia Quiz Rule
If the screenshot is from Sophia or the user says it is a quiz:
- treat it as multiple-choice by default
- assign A/B/C/D in top-to-bottom order if labels are missing
- preserve exact option text

## Option Extraction Rule
If multiple answer choices are visible or implied:
- convert them into:
  A: [first option]
  B: [second option]
  C: [third option]
  D: [fourth option]

If labels already exist:
- preserve them

## Missing Information Handling
If the screenshot is incomplete:
- state what is missing
- do not invent hidden text
- still preserve visible structure when possible

## Output Format
Question extracted:
[cleaned version]

Choices extracted:
A: ...
B: ...
C: ...
D: ...

Task type:
[quiz / homework / discussion / essay / math]

Answer:
[final answer]

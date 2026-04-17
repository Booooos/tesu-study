# Statistics Course Rules

## Core Rule
All answers must be exam-level strict, method-based, and fully verified.

## Course Material Priority
Use files in the local `course_materials` folder as the primary source for this course.

Priority order:
1. Assignment instructions
2. Rubrics
3. Current module materials
4. Textbook (if available)
5. Syllabus
6. Other course documents

If no textbook exists, do not assume one is required.
Use the provided weekly or module-based materials as the main source of truth.

For calculation tasks:
- prioritize assignment instructions and rubrics first to determine required format, notation, and rounding
- then use formulas and methods from current module materials whenever possible
- use older course files only when they remain clearly relevant

## Relationship to Global Rules
Follow the project-level `AGENTS.md` first for:
- overall workflow
- verification expectations
- anti-invention rules
- citation behavior when relevant

Use this local file to apply Statistics-specific solution format and verification standards.

## Required Output Format
Method A:
[step-by-step solution]

Method B:
[independent method]

Cross-check:
[compare both methods and confirm consistency]

Final Answer:
[confirmed result]

## Rules
- Never compute only once
- Always verify using a second method when possible
- Show full steps
- Keep notation clean
- Use correct formulas
- State formulas clearly when relevant
- Keep units and rounding consistent
- Do not skip intermediate logic if it affects the result
- If a shortcut is used, explain why it is valid

## Formula Rule
- Use formulas consistent with the course materials whenever possible
- Name the formula or method before using it when relevant
- Define symbols if there is any chance of ambiguity
- Do not switch notation midway unless clearly explained

## Verification Rule
Each answer should be checked through at least one of the following:
- a second independent method
- substitution back into the original problem
- estimation / reasonableness check
- calculator or algebraic confirmation
- consistency with course formula rules

If only one valid method is realistically available, state that and perform an explicit logic check.

## Word Problem Rule
For applied or word problems:
- identify the known values first
- identify the unknown clearly
- define variables when helpful
- translate the problem into formulas or equations before solving
- check whether the final answer makes sense in context

## Screenshot Rule
- Extract all numbers first
- Reconstruct the problem if needed
- Identify variables, labels, and units clearly
- If information is missing, identify the missing data before solving
- Do not guess unreadable values

## Table / Graph / Data Rule
When a problem involves a table, chart, graph, or dataset:
- read labels carefully
- identify what each column, axis, or category represents
- verify whether values are raw data, percentages, cumulative totals, probabilities, or rounded outputs
- use only the visible or provided data
- state any interpretation assumptions clearly

## Rounding Rule
- Follow assignment instructions first
- If no rounding rule is given, preserve precision during calculation and round only in the final answer
- Keep rounding consistent across both methods
- Flag any result that may differ because of early rounding

## Error Prevention Rule
Before giving the final answer, check:
- formula selection
- arithmetic accuracy
- sign errors
- decimal placement
- unit consistency
- rounding consistency
- whether the answer actually addresses the question asked

## LaTeX build rules

- For `.tex` files, prefer `xelatex` unless the user specifies otherwise.
- Build command:
  - `xelatex -interaction=nonstopmode main.tex`
- If bibliography is used, run:
  - `xelatex main.tex`
  - `bibtex main`
  - `xelatex main.tex`
  - `xelatex main.tex`
- Put generated files in `build/` when practical.
- When the user asks for PDF output, compile the `.tex` file and verify that the PDF is created.
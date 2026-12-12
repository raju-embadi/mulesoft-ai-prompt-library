# mulesoft-ai-prompt-library
Learnings and Improvements from AI prompts

## Purpose

This library collects reusable, specific prompts for learning and working with MuleSoft, DataWeave, MUnit, troubleshooting, architecture, and code review.

## How to Use

1. Copy `templates/prompt-template.md`.
2. Add the relevant Mule, XML, DataWeave, log, or error context.
3. Replace placeholders with concrete requirements and constraints.
4. Ask for assumptions, validation steps, edge cases, and the required output format.
5. Evaluate and record the result using one of the evaluation examples.

## Library Index

| ID | Title | Category | Status | Tested in |
|----|-------|----------|--------|-----------|
| 001 v1 | Null-safe orders (vague) | DataWeave | Superseded | Playground |
| 001 v2 | Null-safe orders (rules per case) | DataWeave | Tested | Playground |

## Structure

```text
mulesoft-ai-prompt-library/
├── README.md
├── templates/
│   └── prompt-template.md
├── dataweave/
│   ├── 001-null-safe-orders-v1.md
|   ├── 002-null-safe-orders-v2.md
│   ├── 002-explain-script.md
│   └── 003-edge-case-generator.md
├── flows-and-errors/
├── munit/
├── troubleshooting/
├── architecture/
├── code-review/
└── evaluations/
    └── 001-vague-vs-specific-prompt.md
```

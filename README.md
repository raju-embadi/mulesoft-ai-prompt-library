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

| Area | Description |
|---|---|
| [Templates](templates/) | Reusable prompt-entry format |
| [DataWeave](dataweave/) | Transformations, explanations, and edge cases |
| [Flows and Errors](flows-and-errors/) | Flow design and error-handler prompts |
| [MUnit](munit/) | Test generation and coverage prompts |
| [Troubleshooting](troubleshooting/) | Diagnostics and root-cause prompts |
| [Architecture](architecture/) | Integration and deployment design prompts |
| [Code Review](code-review/) | Mule and DataWeave review prompts |
| [Evaluations](evaluations/) | Prompt-quality comparison and testing prompts |

## Structure

```text
mulesoft-ai-prompt-library/
├── README.md
├── templates/
│   └── prompt-template.md
├── dataweave/
│   ├── 001-null-safe-orders.md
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

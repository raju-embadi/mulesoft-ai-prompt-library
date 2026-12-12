# [ID] Null Safe prompt v2

**Category:** DataWeave
**Status:** Tested 
**Model/tool used:** [e.g., Claude, date tested]
**Date:** 2026-12-12
**Version:** v2

## Goal
Improved bersion of prompt fot null-safe

## Prompt (R-T-C-F-C)
**Role:**
You are a senior MuleSoft developer reviewing and writing DataWeave 2.0 for Mule 4 EE.
**Task:**
Write a null-safe script that converts the input orders into the output shape below. Don't change the field names.
**Context:**
Orders come from an e-commerce system. Known data problems: customer.email can be null or ""; items can be null or []; date can be missing; the whole payload can be null.
Input sample: """[
  { "id": "O-1001", "status": "SHIPPED", "date": "2026-12-01T10:30:00Z", "customer": { "email": "a@example.com" },
    "items": [ { "sku": "A1", "qty": 2, "price": 10.00 }, { "sku": "B2", "qty": 1, "price": 25.50 } ] },
  { "id": "O-1002", "status": "PENDING", "date": "2026-12-03T08:15:00Z", "customer": { "email": null },
    "items": [ { "sku": "C3", "qty": 4, "price": 5.00 } ] },
  { "id": "O-1003", "status": "SHIPPED", "date": "2026-12-05T17:45:00Z", "customer": { "email": "c@example.com" },
    "items": [ { "sku": "A1", "qty": 1, "price": 10.00 } ] },
  { "id": "O-2001", "status": "PENDING", "date": "2026-12-07T09:00:00Z", "customer": { "email": "" }, "items": null },
  { "id": "O-2002", "status": "CANCELLED", "customer": { "email": "d@example.com" }, "items": [] },
  { "id": "O-4001", "status": "NEW", "date": "2026-12-05T17:45:00Z",
    "items": [ { "sku": "A1", "qty": null, "price": 10 }, { "sku": "B2", "qty": 3 } ] }
]
"""
Expected output: """{ orderId, status, total, orderDate (yyyy-MM-dd), email }"""
Rules per case:

-> Whole payload null → return []
-> Email null/empty → "unknown@example.com"
-> items null/empty → total: 0
-> date missing → orderDate: null
**Format:**
(1) the script only. After I confirm, I'll ask for an explanation and edge cases. Then give 4 test inputs and their expected outputs.
**Constraints:**
DataWeave 2.0 only. Defaults in var declarations at the top. Wrap every lambda in parentheses when chaining. Don't invent functions; if unsure a function exists, say so. If anything is ambiguous, ask before writing code.

## Sample input (sanitized)
Aboved Added

## Output received
```[
  {
    "orderId": "O-1001",
    "status": "SHIPPED",
    "total": 45.5,
    "orderDate": "2026-12-01",
    "email": "a@example.com"
  },
  {
    "orderId": "O-1002",
    "status": "PENDING",
    "total": 20,
    "orderDate": "2026-12-03",
    "email": "unknown@example.com"
  },
  {
    "orderId": "O-1003",
    "status": "SHIPPED",
    "total": 10,
    "orderDate": "2026-12-05",
    "email": "c@example.com"
  },
  {
    "orderId": "O-2001",
    "status": "PENDING",
    "total": 0,
    "orderDate": "2026-12-07",
    "email": "unknown@example.com"
  },
  {
    "orderId": "O-2002",
    "status": "CANCELLED",
    "total": 0,
    "orderDate": null,
    "email": "d@example.com"
  },
  {
    "orderId": "O-4001",
    "status": "NEW",
    "total": 0,
    "orderDate": "2026-12-05",
    "email": "unknown@example.com"
  }
]
```
## Validation
How I checked it: Playground 
Result: Pass
Bugs found in AI output: NO

## What I learned
| Change	 | Reason | 
| --- | --- |
| Actual sample data inside the prompt | Stops the AI inventing its own input | 
| Explicit rule for each null case | You make the design decision, not the AI | 
| Defaults in var at the top | Satisfies "no hardcoded values" in a testable way |
| "Don't invent functions" | Reduces hallucinated DataWeave functions |
| Staged output | Saves tokens and lets you verify step by step |

## Next version change
- NO

## Observations

Observation 1: omitted fields vs. defaults/null

Why it happened: the original prompt said "handle nulls safely" but never said what safely means. The AI had to choose a policy, and it chose to drop the fields. The improved prompt stated a rule for each case, so the AI followed it.

These are three different behaviors, and each has different downstream consequences:
| Policy | Output | 	Typical risk |
| --- | --- | --- |
| Omit | Field missing | A consumer that requires the field may fail (e.g., a SOAP system with a mandatory element) |
| Null | "email": null | Strict consumers may reject null |
| Default | "email": "unknown@example.com" | Hides bad data, and fake values can look real |

Neither original nor improved was "wrong". Without a spec, correctness has no definition. The improved prompt worked because you made the design decision instead of the AI.

Observation 2: extra fields in the output

Why it happened: the original prompt didn't define the output shape, so the AI passed all input fields through. Your improved prompt gave an explicit field list, so only those fields came out.

**This matters in real projects:**

**Data minimization**: passing through everything can leak sensitive fields (personal data, internal flags) to downstream systems.
**Contract stability:** if the source system adds a field tomorrow, a pass-through script changes your API output without anyone noticing.
**Rule:** map to an explicit output contract (an allowlist of fields) unless pass-through is a deliberate decision.

| Test input |	Expected |	Original prompt	| Improved prompt |
| Null email |	unknown@example.com	| Field omitted ✗ |	Default ✓ |
| Empty email "" |	unknown@example.com |	? |	? |
| items: null |	total: 0 |	? |	? |
| Missing date | orderDate: null |	Omitted ✗ |	null ✓ |
| Null payload |	[] |	? |	? |
| Extra input fields |	Not in output |	Passed through ✗ |	Excluded ✓ |
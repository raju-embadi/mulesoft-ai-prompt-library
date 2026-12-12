# Vague vs. Specific Prompt

## Observations

Observation 1: omitted fields vs. defaults/null

Why it happened: the original prompt said "handle nulls safely" but never said what safely means. The AI had to choose a policy, and it chose to drop the fields. The improved prompt stated a rule for each case, so the AI followed it.

These are three different behaviors, and each has different downstream consequences:
| Policy | Output | 	Typical risk |
| --- | --- | --- |
| Omit | Field missing | A consumer that requires the field may fail (e.g., a SOAP system with a mandatory element) |
| Null | "email": null | Strict consumers may reject null |
| Default | "email": "unknown@example.com" | Hides bad data, and fake values can look real |

Neither original nor improved was "wrong". Without a spec, correctness has no definition. The improved prompt worked because I made the design decision instead.

Observation 2: extra fields in the output

Why it happened: the original prompt didn't define the output shape, so I passed all input fields through. My improved prompt gave an explicit field list, so only those fields came out.

This matters in real projects:

**Data minimization**: passing through everything can leak sensitive fields (personal data, internal flags) to downstream systems.
**Contract stability:** if the source system adds a field tomorrow, a pass-through script changes your API output without anyone noticing.
**Rule:** map to an explicit output contract (an allowlist of fields) unless pass-through is a deliberate decision.

**Which prompts:** link to 001-null-safe-orders-v1.md and 002-null-safe-orders-v2.md
**Tool and date used:** Playground and 12.12.2026
**Test data:** the 6 orders (O-1001, 1002, 1003, 2001, 2002, 4001) and what each tests
**How you checked**: Playground

| Test input | Expected | Original prompt | Improved prompt |
| --- | --- | --- | --- |
| O-1002: Null email | `unknown@example.com` | Field omitted ✗ | Default value applied ✓ |
| O-2001: Empty email `""` | `unknown@example.com` | Field omitted ✗ | Default value applied ✓ |
| O-2001: `items: null` | `total: 0` | `totalAmount: 0` (Different field name) ✗ | `total: 0` ✓ |
| O-2002: Missing date | `orderDate: null` | Field omitted ✗ | Explicitly set to `null` ✓ |
| Whole payload `null` | `[]` | `[]` ✓ | `[]` ✓ |
| Extra input fields | Must not appear in output | Extra fields passed through ✗ | Extra fields excluded ✓ |
| Output field names | Must match specified schema | AI invented field names ✗ | Specified field names preserved ✓ |
| O-4001: `qty: null`, missing `price` | Flag or reject invalid data | `total: 0`, no validation flag ✗ | `total: 0`, no validation flag ✗ |

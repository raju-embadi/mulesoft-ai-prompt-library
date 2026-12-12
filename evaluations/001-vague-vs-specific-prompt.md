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

Neither original nor improved was "wrong". Without a spec, correctness has no definition. The improved prompt worked because you made the design decision instead of the AI.

Observation 2: extra fields in the output

Why it happened: the original prompt didn't define the output shape, so the AI passed all input fields through. Your improved prompt gave an explicit field list, so only those fields came out.

**This matters in real projects:**

**Data minimization**: passing through everything can leak sensitive fields (personal data, internal flags) to downstream systems.
**Contract stability:** if the source system adds a field tomorrow, a pass-through script changes your API output without anyone noticing.
**Rule:** map to an explicit output contract (an allowlist of fields) unless pass-through is a deliberate decision.

| Test input |	Expected |	Original prompt	| Improved prompt |
| --- | --- | --- | --- |
| Null email |	unknown@example.com	| Field omitted ✗ |	Default ✓ |
| Empty email "" |	unknown@example.com |	? |	? |
| items: null |	total: 0 |	? |	? |
| Missing date | orderDate: null |	Omitted ✗ |	null ✓ |
| Null payload |	[] |	? |	? |
| Extra input fields |	Not in output |	Passed through ✗ |	Excluded ✓ |

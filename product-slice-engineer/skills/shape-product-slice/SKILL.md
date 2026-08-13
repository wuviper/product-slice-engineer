---
name: shape-product-slice
description: Turn a vague application feature idea into the smallest coherent user-outcome vertical slice with explicit acceptance examples, contract boundaries, non-goals, and open product decisions. Use for feature discovery, product design, implementation planning, ambiguous tickets, or requests that span UI, API, domain, and data layers before code is written.
---

# Shape Product Slice

Convert intent into an implementable slice without turning discovery into a long
questionnaire.

## Workflow

1. Inspect available product and repository evidence before asking questions.
2. Separate facts, inferences, decisions, and missing variables.
3. Write the outcome:
   `When <actor> does <trigger>, they observe <result>, while <constraint> holds.`
4. Trace the actual contract chain from entry to user feedback. Omit absent
   layers; record unresolved boundaries rather than inventing them.
5. Define 2-5 observable acceptance examples, including one failure or boundary
   example. Use Given/When/Then only when it improves precision.
6. Declare non-goals that keep the slice small.
7. Split by user-observable behavior, not by technical layer. The first slice
   must be demonstrable end to end.

Ask one decision at a time only when different answers materially change user
behavior, security, data, cost, or compatibility. Recommend a default and state
its trade-off.

## Output

```text
Outcome:
Evidence / assumptions:
Contract chain:
Acceptance examples:
Non-goals:
Smallest vertical slice:
Open decision:
```

Do not implement unless the user requested BUILD work. Do not disguise technical
preferences as product requirements.


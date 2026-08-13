---
name: prove-release-readiness
description: Determine whether an application feature or change is ready to release using fresh behavior evidence, counterexamples, compatibility and migration checks, observability, rollout, and rollback. Use before claiming completion, during code or release review, after implementation, and for changes involving APIs, databases, background jobs, external services, authentication, billing, privacy, or production risk.
---

# Prove Release Readiness

Treat release readiness as a falsifiable claim. Evidence must be fresh and scoped;
a green unit test alone does not prove a complete application feature.

## Workflow

1. Restate the user-visible outcome and affected contract chain.
2. List claims that must hold, then choose the cheapest check that can falsify
   each claim.
3. Run repository-standard tests, typecheck, lint, and build as applicable.
4. Exercise at least one realistic counterexample and the critical end-to-end
   journey when tooling and scope allow.
5. Read [references/release-gates.md](references/release-gates.md) for any
   applicable sensitive or cross-boundary change. Ignore unrelated gates.
6. Confirm an observable production failure signal and a reversible rollback
   unit. Do not invent dashboards, alerts, flags, or backups.
7. Report `VERIFIED-IN-SCOPE`, `PARTIAL`, or `UNVERIFIED` with exact omissions.

Never infer that a command passed from its expected behavior. Never treat a
dry-run, mock, simulation, snapshot, or typecheck as evidence for properties it
did not exercise.

## Release card

```text
Verdict and verified scope:
Outcome:
Evidence:
Counterexample:
Compatibility / migration:
Observability:
Not verified:
Rollback trigger and unit:
```


# Contributing

Keep the core Agent short and provider-neutral. Put narrow, repeatable workflows
in a companion skill and detailed catalogs in a one-level-deep reference file.

Before proposing a change:

1. Add or update a scenario in `evals/scenarios.md` that exposes the behavior to
   improve.
2. Run the old prompt against that scenario and record the observable failure.
3. Make the smallest instruction change that addresses it.
4. Re-run all scenarios and report regressions explicitly.
5. Validate every skill's frontmatter and confirm the two Agent copies remain
   identical.

Avoid provider-specific tool names in the core Agent unless the capability cannot
be expressed portably. Do not add a dependency, script, or reference unless it is
needed by a repeated workflow.


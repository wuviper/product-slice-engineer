---
name: complete-app-states
description: Design, implement, or review complete user-visible states for application flows, including permission, loading, empty, success, stale or partial data, failure, retry, timeout or offline behavior, duplicate submission, concurrent edits, accessibility, and responsive interaction. Use for forms, lists, dashboards, async UI, API-backed screens, mutations, uploads, search, checkout, and workflow features.
---

# Complete App States

Prevent happy-path-only features. Decide behavior only for states relevant to the
flow, then encode those decisions in implementation and public-behavior tests.

## Workflow

1. Identify the actor, action, data source, mutation, and visible completion
   signal.
2. Build a state matrix using the catalog in
   [references/state-catalog.md](references/state-catalog.md). Mark each row
   `required`, `not applicable`, or `unresolved`; do not silently omit it.
3. Reuse the application's design system, error language, accessibility,
   localization, responsive, and focus-management patterns.
4. Preserve user input on recoverable failure. Prevent accidental duplicate
   effects. Make retry semantics explicit.
5. For APIs, translate UI states into typed outcomes, authorization, status/error
   semantics, idempotency, and consistency behavior.
6. Test behavior at the public seam. For browser verification, prefer role or
   accessibility selectors, exercise a real interaction, inspect console/network
   errors, and capture artifacts on failure when tools support it.

Do not add generic skeletons, toasts, or animations without checking existing
product conventions. Visual polish must have an intentional product-specific
direction rather than templated defaults.

## Output

Report the relevant state matrix, unresolved product decisions, implemented
states, and verification evidence. Keep `not applicable` reasons short.


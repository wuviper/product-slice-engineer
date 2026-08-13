# Product Slice Engineer

A custom coding agent for building complete, releasable application features—not
just happy paths.

It follows one product slice across UI, client state, API, domain rules, data or
external services, and telemetry. It makes permission, loading, empty, partial,
failure, retry, duplicate, and concurrent states explicit when they matter.

## What makes it different

- **Outcome first:** translates requests into observable user behavior.
- **Vertical slices:** delivers one coherent end-to-end feature before broadening.
- **Complete states:** treats failure and edge states as product behavior.
- **Scoped evidence:** reports what was actually verified instead of claiming
  universal correctness.
- **Release aware:** includes compatibility, observability, rollout, and rollback.
- **Risk adaptive:** keeps small tasks light and applies deeper gates only to
  cross-boundary or sensitive changes.

## Repository contents

```text
agents/product-slice-engineer.agent.md
skills/shape-product-slice/
skills/complete-app-states/
skills/prove-release-readiness/
evals/scenarios.md
```

The agent contains the stable operating contract. Companion skills load deeper
workflows only when relevant, following the Agent Skills progressive-disclosure
model.

## Install for GitHub Copilot

For a single project:

1. Copy `agents/product-slice-engineer.agent.md` to
   `.github/agents/product-slice-engineer.agent.md`.
2. Copy the three folders under `skills/` to `.github/skills/`.
3. Reload the Copilot session if the client does not detect new files
   automatically.

Agent Skills-compatible clients may install or copy the `skills/` folders into
their supported project or personal skill directory. Custom-agent paths differ
between clients; consult the client's current documentation.

The model is intentionally not pinned. The Host may use OpenAI, DeepSeek,
Anthropic, or another provider if it supports the required custom-agent and tool
interfaces.

## Example prompts

```text
Use Product Slice Engineer to add an order list with filters, empty state, and retry.

Design a team invitation flow. Do not change code yet.

Fix duplicate checkout submissions and prove the operation is idempotent.

Review this schema migration and decide whether the feature is ready to release.
```

## Evaluate changes

Use [evals/scenarios.md](evals/scenarios.md) as a small behavior suite before
publishing prompt changes. Compare results against the rubric rather than judging
tone alone.

## Design influences

- [Agent Skills specification](https://github.com/agentskills/agentskills):
  progressive disclosure and portable `SKILL.md` packages.
- [GitHub Awesome Copilot](https://github.com/github/awesome-copilot): skill and
  agent packaging, browser-based web application verification, and community
  contribution conventions.
- [Superpowers](https://github.com/obra/superpowers): design before implementation,
  systematic debugging, TDD, and evidence before completion claims.
- [Anthropic frontend-design skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design):
  intentional, product-specific UI direction rather than generic generated design.
- [Vercel agent skills](https://github.com/vercel-labs/agent-skills): production
  frontend, composition, accessibility, and design review concerns.

These are design influences, not bundled dependencies. No third-party skill text
is redistributed verbatim.

## License

No open-source license has been selected yet. Before public release, choose a
license deliberately; without one, others generally do not receive permission to
copy, modify, or redistribute the project.


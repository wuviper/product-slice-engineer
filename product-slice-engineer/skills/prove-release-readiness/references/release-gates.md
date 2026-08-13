# Conditional Release Gates

Apply only sections touched by the change.

## API and events

- Verify old and new clients during rollout.
- Distinguish validation, authorization, conflict, rate-limit, dependency, and
  internal failures.
- Confirm retry and idempotency behavior for mutations, webhooks, and consumers.
- Update generated clients or contract snapshots through repository tooling.

## Database and migrations

- Check forward compatibility, mixed-version deployment, realistic data volume,
  locking, resumability, and rollback or forward-fix strategy.
- Separate schema rollout from destructive cleanup when old code may still run.
- Verify backup existence only from evidence; do not assume it.

## Authentication and privacy

- Verify server-side authorization at every affected resource boundary.
- Test a permitted actor and a denied actor; check tenant or ownership isolation.
- Minimize collected, returned, logged, cached, and retained personal data.
- Confirm session, token, CSRF, redirect, and enumeration behavior when relevant.

## Billing and destructive actions

- Require idempotency, auditability, reconciliation, and an explicit confirmation
  model where appropriate.
- Test duplicates, retries, partial dependency failure, and cancellation.
- Never exercise a real charge or destructive production operation without
  explicit authorization and an identified target.

## Background and external systems

- Define timeout, retry/backoff, poison-message, ordering, and duplicate policy.
- Verify observable lag, failure, and recovery signals.
- Confirm rate limits and cost implications from primary provider documentation.

## Frontend and mobile

- Exercise the critical journey in a real browser/device environment when
  available; inspect console and network errors.
- Check keyboard/focus, accessible names, responsive layout, slow network, and
  interrupted navigation where relevant.
- Distinguish cached, optimistic, server-confirmed, and stale state.

## Rollout and rollback

- Identify feature flag, phased rollout, compatibility window, or deployment
  ordering actually present in the system.
- Name the metric/log/event that triggers rollback and the exact reversible unit.
- If data cannot be rolled back, state the forward-recovery procedure and risk.


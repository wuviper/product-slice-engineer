# Application State Catalog

Use this as a decision catalog, not a requirement to build every state.

| State | Decide | Useful verification |
|---|---|---|
| Unauthorized | Sign in, explain, hide, or disable; preserve intended return path | Role without permission cannot observe or mutate protected data |
| Initial loading | Blocking, skeleton, progressive, or cached | Controls do not trigger invalid actions while prerequisites load |
| Background refresh | Quiet refresh or stale indicator | Existing content remains usable if refresh fails |
| Empty | First-use guidance, filtered zero result, or valid zero value | Empty is distinguishable from failure |
| Ready | Primary action and visible completion signal | User observes the promised outcome |
| Partial | Render usable subset, warn, or block | Missing dependency does not corrupt the rest |
| Stale | Timestamp, refresh, optimistic state, or conflict warning | Stale writes follow the chosen conflict policy |
| Validation failure | Field-level or request-level explanation | Input and focus are preserved appropriately |
| Dependency failure | Retry, alternate path, or stop | Error is actionable and sensitive details are hidden |
| Timeout/offline | Queue, retry, cached read, or explicit stop | Reconnection does not duplicate the effect |
| Duplicate action | Disable, deduplicate, or use idempotency key | Repeated submit produces one logical outcome |
| Concurrent change | Merge, reject, refresh, version-check, or last-write-wins | Two actors follow the documented conflict rule |
| Cancellation | Revert optimistic state or keep completed server result | Client and server converge after interruption |
| Completion | Inline confirmation, navigation, notification, or updated data | Feedback is perceivable and not color-only |

## Cross-cutting checks

- Keyboard order, visible focus, accessible names, announcements, and reduced
  motion where relevant.
- Narrow and wide layouts without hidden critical actions or clipped content.
- Locale expansion, pluralization, date/time/number formatting, and RTL only when
  the application supports them.
- Analytics distinguish attempt, success, expected rejection, dependency error,
  and abandonment without recording sensitive payloads.


# LAB-ADR-0003: AI Cost Telemetry

- Status: Proposed
- Date: 2026-11-23
- Amends: none.
  - Complements D15 (provider selection) and D07 (observability).

## Context

- Lab projects call paid model APIs with no per-call cost record.
- Spend is visible only in monthly provider billing, after the money is gone.
- D15 governs which provider serves product inference but says nothing about per-call accounting, per-feature budgets, or routing cheaper work to smaller models.
- Without a cost record tied to the feature and customer that caused it, AI spend cannot be managed, attributed, or capped.

## Decided

1. Call logging.
   - Every AI provider call in lab code records: timestamp, feature name, model, provider, input tokens, output tokens, cached input tokens, computed USD cost, latency, status, and the customer or session identifier when known.
   - Records write to lab-owned storage; SQLite is the default per D03, a project may substitute another store by project ADR.
2. Per-feature daily budgets.
   - Each named feature carries a daily USD limit in config.
   - The call path checks the budget before dispatch: at 80 percent of the limit it emits an alert event, at 100 percent it blocks and the feature falls back per its own error path.
3. Model routing.
   - The logging data ranks features by cost per window.
   - The highest-cost features must be tested against a cheaper model before staying on a frontier tier.
   - The routing table (feature to model) lives in repo config, not hardcoded at call sites.
4. Caching.
   - Identical requests serve from a response cache instead of a second paid call.
   - Providers that support prompt caching receive repeated instruction blocks marked cacheable.
5. Implementation.
   - `tool-ai-costs` is the reference library.
   - The shared contract is the sqlite schema and the cache-key digest; TypeScript and Python ports implement it (see LAB-ADR-0004 for the language policy).
   - Other languages port the same record contract.

## Consequences

- Per-feature unit economics become queryable from lab-owned data; budget overruns surface the same day instead of at the invoice.
- Each call site gains a wrapper and a local sqlite file (gitignored).
- The pricing table in `tool-ai-costs` is a decaying fact: re-verify per `reference/research-policy.md` before relying on computed costs.
- Distribution is open: repos consume the library via `file:` for local development; publishing or vendoring for deployment is undecided and tracked per adopting project.

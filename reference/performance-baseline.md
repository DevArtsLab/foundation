# Performance baseline

- Three tiers: binding minimums for every repo, platform-provided behavior that must not be hand-built, and a per-app checklist for user-facing interfaces.
- Tactics are means, not rules; the binding tier is small on purpose.

## Binding minimums

| Area                 | Rule                                                                                                 | Verification                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Pagination           | Every list endpoint paginates; no unbounded result sets                                              | API contract review; page size present in schema     |
| Indexes              | Migrations include indexes for the query patterns the app actually runs; new query, new index review | Migration diff review; slow-query evidence in traces |
| N+1                  | No per-row queries in loops; batch or join                                                           | Trace inspection; query count per request bounded    |
| Column projection    | Select only the columns the response uses                                                            | Query review                                         |
| External timeouts    | Every outbound call to a third-party API carries an explicit timeout and a failure path              | Code review; no bare fetches without timeout         |
| AI streaming         | Interactive model responses stream token by token; batch jobs may buffer                             | Manual check: first token renders before completion  |
| Job queues           | Work slower than an interactive request budget runs through Queues, not in-request                   | Request wall times within budget under load          |
| Real-user monitoring | User-facing production apps collect real-user web-vitals data, extending D7                          | Vitals data present in observability pipeline        |

## Platform-provided; do not hand-build

- The platform tier covers the areas below.
- Implementing any of them in application code is a defect.
- What the platforms actually do is a decaying fact and lives only in `reference/cloudflare-catalog.md` and the D5/D3 decision files; it is not restated here.

- CDN serving of static assets
- Compression and browser caching of statics
- Traffic distribution across instances
- Database proximity and connection pooling: placement and Hyperdrive per D3
- Edge cache behavior, including duplicate request collapse where configured

## Per-app checklist

Applied during implementation of user-facing apps; reviewed at launch, not binding on internal tools.

- Loading skeletons on async views
- Debounced search and autocomplete inputs
- No duplicate API calls: shared fetch layer or request memoization
- Optimistic UI where the mutation is safe to assume
- Independent requests launched in parallel
- Lazy loading for offscreen images; WebP or AVIF serving
- Long lists virtualized
- JavaScript split by route; third-party scripts deferred past first paint
- Server or build-time rendering per D5 stack defaults
- Fonts self-hosted, weights limited
- Re-render discipline: memoize only where measurement shows a problem
- Unused dependencies removed at release gates
- Testing on mobile hardware and throttled networks before launch
- Slow requests traced per D7; OTel export where the client operates a stack

## Exclusions

- No Redis by default: KV, DO, or platform cache first per D3; a cache layer is added only on measured evidence

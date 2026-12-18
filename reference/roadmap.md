# Phased roadmap

| Phase               | Deliverable                                                                                                                                                           | Exit criteria (measurable)                                                                                                                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Spine            | One Worker with Static Assets, one Durable Object class, one Queue, one D1 database, Workers Logs and Traces on, Tail Worker attached, running dev to preview to prod | `wrangler dev` and production both green; Preview URL behind Access; test suite passes locally and in Preview; audit events visible for one request                                                            |
| 2. First client app | A real T1 application delivered on the spine                                                                                                                          | Client served on a custom domain; restore from Time Travel rehearsed; cost within estimate for first month; runbook delivered                                                                                  |
| 3. Agent layer      | Agents SDK plus AI Gateway plus the Delivery Workflow (intake to scaffold); devartslab.com concierge as the first public-facing agent (Section 15.6)                  | Agent run killed mid-process resumes correctly; every tool call present in audit log; spend limit triggers and is observed; approval gate exercised; concierge answers a visitor end to end through AI Gateway |
| 4. Client dispatch  | Workers for Platforms for a flagship client under D1 option C                                                                                                         | Second client deployed with per-client CPU limits and Outbound Worker; no cross-client data path found in review; metering visible in Analytics Engine                                                         |
| 5. Public framework | This document set plus the scaffold generator published under the chosen license                                                                                      | An external developer scaffolds and deploys a T1 app unaided in under one day; license, SECURITY.md, and contribution guide present                                                                            |

## Status review 2026-12-18

- The client-delivery phases above describe the platform spine trajectory.
- Reality since this roadmap was written: the lab built its agentic operations layer first, ahead of the client-delivery phases.

Realized since the roadmap (implementation detail: concepts/agent-model.md 15.1a):

- **factory**: multi-station software factory on local `devin acp` sessions.
- **session-voice**: voice companion bridging live Devin sessions; roadmap to become the lab's agentic command center (`session-voice` repo, `docs/command-center-roadmap.md`).
- **vault**: keychain-backed secret resolution (reference/secrets-tiers.md 7.4).
- **agent-skills**: forty-skill library installed fleet-wide.
- **Fleet operations**: pnpm fleet policy, renovate dependency automation, PR automation chain, repo hygiene audits, Linear as system of record.

- The administrative management interface of Section 23, previously aspirational, gets its first implementation through the command center: devartslab-admin as the shell, session-voice as the voice runtime, converging per the command-center roadmap.
- Phase ordering implication: the agent layer (Phase 3) is being built ahead of the client spine (Phases 1-2) because lab operations are its first customer; client-delivery phases inherit what the operations layer proves.

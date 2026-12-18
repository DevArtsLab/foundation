# Driver-seat protocol

- > How the lab directs AI tools so speed never undercuts maintainability. > Origin: anonymized employer interview feedback, 2026-11-24; verbatim source > kept in private career records.
- Recorded as hiring-bar signal in the > market-signals corpus governed by `../reference/market-signals.md`.

## Rule

- LLMs are force multipliers on existing engineering judgment, not substitutes for it.
- The engineer decides; the agent executes; the engineer owns every shipped line.

## Practices (already enforced, now named)

| Practice                                                                 | Where enforced                                                                       |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Deterministic first: script beats prompt where correctness is achievable | `.agents/AGENTS.md` -> AI Tool Direction                                             |
| Verify claims against real state (API, CLI, git) before recording        | `.agents/AGENTS.md` -> Records and Documentation; `devartslab-forensic-report` skill |
| Review gate before push                                                  | `devartslab-code-review` / `devartslab-review` skill                                 |
| Session-closeout drift scan before declaring done                        | `devartslab-session-closeout` skill                                                  |
| Deterministic tooling over re-prompting                                  | `tool-*` CLIs (pnpm-fleet, ai-costs, github-export, readme-links)                    |
| Token-lean repetition: skills and scripts, not repeated chat context     | `.agents/skills/*`, `.agents/AGENTS.md` -> AI Tool Direction                         |

## When choosing LLM vs deterministic

- LLM: open-ended synthesis, drafting, classification with fuzzy boundaries, one-off judgment calls.
- Script: anything repeated, anything checkable, anything where a wrong answer is worse than no answer, anything with a known-good algorithm.
- Hybrid: LLM drafts the script; engineer reviews and runs it.
  - The artifact that ships is deterministic and testable.

## Evidence posture

- Claims in Linear, resumes, and pitches cite click-verifiable evidence (commit, PR, live URL).
- Unverified statements are labeled `planned` or `proposed`.
- A caught model error is an asset: record it, it demonstrates the protocol working.

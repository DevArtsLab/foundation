# LAB-ADR-0004: Languages and Type Safety

- Status: Proposed
- Date: 2026-11-23
- Amends: none.
  - Sets the language baseline other ADRs assume.

## Context

- Lab repos mix TypeScript, plain JavaScript, Python, Swift, Java, and Go.
- New shared tooling is planned for the whole lab and future scale, so language choice is a policy question, not a per-repo convenience.
- The ruling: code the lab maintains must be type-checked, and the default languages are TypeScript for frontend and Python for backend, with Node (TypeScript) as the second backend language.

## Decided

1. Required languages.
   - Frontend and browser code: TypeScript.
   - Backend and tooling: Python primary, Node (TypeScript) secondary.
   - Other languages are permitted only where the platform requires them (Swift/iOS, Java/Android) or by project ADR.
2. Type safety is enforced, not annotated.
   - New code must pass a strict checker in verification: `tsc --strict` for TypeScript, pyright or mypy strict mode for Python.
   - Plain `.js`/`.py` files without checking do not meet the bar.
3. Boundary validation.
   - Data crossing a process or network edge is validated at the boundary (zod, pydantic, or equivalent), because static types do not describe runtime input.
4. Shared contracts beat shared code.
   - When the same capability is needed in both primary languages, the contract (schema, protocol, record shape) is the decision-level artifact and each language gets a port.
   - `tool-ai-costs` is the first instance: one sqlite schema, TypeScript and Python ports.

## Consequences

- `tool-ai-costs` Node port rewritten in strict TypeScript; Python port added as the primary backend implementation.
- Existing plain-JS repos (e.g. `voice-quote/backend`) are not retro-converted by this ADR; they migrate when touched substantially or by project ADR.
- Verification: strict typecheck becomes a required check alongside tests for new repos; `project-blueprint` should emit the strict configs.

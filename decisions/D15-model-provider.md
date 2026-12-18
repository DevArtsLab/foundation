# D15. Model provider and local inference policy

- Default for lab and delivery engineering work: the Devin team-plan quota is the primary agent capacity.
- A local model (Ollama or equivalent) is used only when that quota is exhausted.

| Rule                 | Statement                                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Primary              | Devin sessions, within the team plan, for agentic development and research work                                                  |
| Fallback             | Local inference engages only on quota exhaustion, not as a cost optimization and not as a default                                |
| Never silent         | Switching providers is an explicit, visible, administered state change (Section 23), and emits an audit event                    |
| Product inference    | In-app AI calls route through AI Gateway (Section 4.4) with spend limits, independent of the engineering-capacity policy above   |
| Self-hosted products | Products distributed to users may run local inference as their primary path when a project ADR says so (career-tracker ADR-0016) |

- Rationale: quality of agentic engineering output is the constraint that matters most, and a local fallback that activates quietly would degrade it without anyone noticing.
- Visibility is the point, which is why this decision depends on Section 23 rather than on a code-level fallback chain.

The policy applies by tier:

- **Engineering work** (repository changes, research, delivery): Devin team plan, exactly as decided.
  - The Devin CLI exposes a large model catalog including free tiers; model choice inside Devin is the operator's, visible in the session.
- **Companion and chatter work** (voice assistants, read-only discussion, titles, classification): free-tier hosted models (OpenRouter free catalog) and local Ollama models are legitimate primaries, because quality demands are low and volume is high. session-voice implements this with explicit per-conversation model pickers, so the provider in use is always visible, never silent.
- No silent provider switching anywhere; every switch is a visible, administered state.

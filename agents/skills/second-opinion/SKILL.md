---
name: second-opinion
description: Get a fresh, first-principles critique of a design, architecture, or plan before building. Use before committing to non-trivial changes when you want premises challenged and simplifications surfaced.
---

# Second Opinion

Pressure-test a design or plan with a fresh mind before writing code.

## How to run it

1. Dispatch one or more fresh, read-only critics — preferring a different model
   family when available, or whichever model(s) the operator named (via
   `start_subagent` / `amux spawn`, CLI, or a fresh subagent). When using
   `start_subagent` unattended, never pass `default` (`Ask`): on Codex pass
   `permission: "read-only"` with a strictly read-only prompt (or omit
   `permission` to inherit `auto`); on other providers, omit `permission` to
   inherit `auto`.
2. **Avoid anchoring**: state the problem, goals, and relevant historical
   context or constraints from first principles first, before showing the draft
   proposal. Point the critic at the exact files or docs to inspect.
3. Ask specifically for:
   - simpler premises or abstractions;
   - code, states, or concepts that can be deleted;
   - missed constraints, edge cases, or failure modes;
   - deeper simplifications available when breaking changes are allowed.

## Synthesize

Fold genuinely stronger ideas into one coherent plan rather than bolting every
suggestion onto the draft. Present the updated summary in chat and highlight
only the real disagreements or trade-offs that need the operator's decision.

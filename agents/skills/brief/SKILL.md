---
name: brief
description: Distill an agreed design into a compact outcomes-and-proofs plan plus a ready-to-run /goal prompt. Use right before handing substantial work to /goal or a fresh session. Skip for small single-sitting changes.
---

# Brief

Turn what the conversation has settled into a short, self-contained plan file
(`notes/<slug>/PLAN.md`, or a path the operator names) that a fresh agent can
execute unhobbled.

Include only what matters for judging completion:

- **Outcomes and exclusions** — observable results in plain language, plus what
  is explicitly out of scope.
- **Proofs** — concrete checks, captures, or measurements that demonstrate done
  (for example: before/after benchmarks, screenshots, test commands).
- **Checkpoints** — default to a single `review` at completion. Only add a
  mid-work checkpoint for a high-blast-radius milestone (such as a protocol or
  schema cut that later work depends on). Add a one-line note to keep a brief
  `notes/<slug>/STATUS.md` (done, current, blockers, latest check) updated if
  the run will be unattended.
- **Gates** — actions that still require the operator's word (by default:
  landing, merging, and external writes).

Leave execution mechanics — decomposition, subagent use, and tooling — to the
driving model and `/goal`. Do not prescribe step-by-step choreography or
mandatory subagent rituals.

After writing the plan, print a crisp, ready-to-run `/goal` prompt referencing
it. If the current session already carries long design history, suggest running
that `/goal` prompt in a fresh session.

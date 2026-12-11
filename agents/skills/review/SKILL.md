---
name: review
description: Review a branch, diff, or finished chunk of work and triage findings without chasing nits. Use when asked whether to merge a branch, to review changes, or to independently verify a completed chunk.
---

# Review

Evaluate code changes against their intent and surface only what is genuinely
worth acting on.

## Two modes

- **Direct merge check** (the operator asks you to review a branch or diff):
  inspect the diff and surrounding code read-only. Do not run tests or builds
  unless asked. Return a clear merge verdict, real defects, and high-value
  simplifications.
- **Independent review** (verifying work you or your subagents just built):
  dispatch a fresh read-only reviewer. Default to a fresh same-family subagent;
  use a cross-family reviewer when the operator asks or for major/risky
  changes (via `start_subagent` / `amux spawn` when available, otherwise a CLI
  such as `codex review`). Honor any model or effort the operator named. When
  using `start_subagent` unattended, never pass `default` (`Ask`): on Codex
  pass `permission: "read-only"` with a strictly read-only prompt (or omit
  `permission` to inherit `auto`); on other providers, omit `permission` to
  inherit `auto`.

## Triage findings with judgment

Do not chase review comments off a cliff:

- **Fix** real bugs, broken invariants, missed requirements, or concrete
  simplifications that remove complexity.
- **Dismiss and move on** from style nits, speculative hardening, hypothetical
  edge cases, and "add a test to enforce this rule" ceremony.
- **Stop after one repair pass** per review. Never ping-pong a reviewer
  repeatedly; if a substantive point remains disputed, state both sides in two
  sentences for the operator and stop.

## Output

Keep the summary short: what was fixed, what was deliberately dismissed (one
line each), and a direct verdict or next step.

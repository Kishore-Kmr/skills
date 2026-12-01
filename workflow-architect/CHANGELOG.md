# Changelog

## 0.5.0 (2026-12-01)

First public release.

- The right model for each step: every action for the AI has a tier (light, standard or heavy).
  At setup the skill looks at the models your AI tool offers, picks one per tier and shows you
  the choice. The session you talk to hands each step to a helper on that tier's model; when
  the helper needs an answer, it asks at once, and the session answers from the project's
  files or asks you, so the step goes on. The health check shows the tier split and warns when
  a kind of task keeps having to be redone one tier up.

## 0.4.0 (2026-11-27, not published)

- Setup: a read-only machine check; an interview that starts with your goal and asks only what
  changes the setup; a one-page brief and a file plan for your approval; a practice round.
- Steps: one action per step, a tagged log, and exactly one next action, for you or the AI.
- Self-checks after every step. Fixes are recorded with an exact undo and re-checked five
  steps later. A progress review by a fresh AI every 10 steps and at each phase end, with
  your go/no-go.
- Add-ons, switched on only when needed: budget, second opinion, experiment plans.
- A stop record when the project or a direction stops.
- An example project after 12 steps (`examples/volunteer-guide`).

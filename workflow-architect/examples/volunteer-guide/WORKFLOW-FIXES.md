# Workflow fixes

Every fix to this workflow, newest at the bottom: why (evidence from LOG.md), what changed, its
size, who made it, what should improve, when it is re-checked, how to undo it, and the outcome.
Written with `tools/wf.py fix add` and moved on with `tools/wf.py fix mark` (see
`tools/fixes.md`). Progress review reports are added here too.

<!-- The format of a fix, as tools/wf.py writes it:
    ## F-<n> | proposed, testing, kept, undone or rejected
    - Step: S-<nnn> (<date time>)
    - Evidence: <the warning and its steps>
    - Change: <what changes>
    - Size: small, big or yours
    - Made by: AI (level <n>), you, or proposed (waiting for the user)
    - Expect: <the expected effect, or ->
    - Measure: <what should improve: a warning id such as correction:<key>>
    - Before: <its value now> (<k> of the last <n> steps)
    - Re-check at: S-<nnn>
    - Undo: <exact steps to reverse it>
    - Outcome: - (until kept, undone or rejected: "<status> at S-<nnn> (<date>): <note>")
-->

## F-1 | kept
- Step: S-007 (2026-11-10 18:52)
- Evidence: the same correction 2 times: jargon (S-004, S-007)
- Change: added rule R-3 to RULES.md: replace or explain every term a new volunteer would not know; list the explained terms in notes/glossary.md
- Size: small
- Made by: AI (level 2)
- Expect: no more corrections about jargon
- Measure: correction:jargon
- Before: 0.29 (2 of the last 7 steps)
- Re-check at: S-012
- Undo: delete R-3 from RULES.md (notes/glossary.md can stay)
- Outcome: kept at S-012 (2026-11-17): 0.29 before, 0.00 since

## Progress review 1 | at S-010
- Moving: the draft grew in 7 of the last 9 steps; sections 1 to 6 are written
- Friction: two corrections about jargon (S-004, S-007) before fix F-1; none since
- Unused: nothing yet
- Brief: still true
- Fixes being tested: F-1 (the jargon rule), re-checked at S-012
- Suggested fixes: none

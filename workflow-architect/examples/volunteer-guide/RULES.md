# Rules

At most 12 rules: to add one, merge or retire another. Each rule says where it came from and how
it is checked, if it can be.

## R-1 When unsure, ask; don't assume
Origin: workflow-architect core rule.
Check: judgement; the cases are listed in AGENTS.md.

## R-2 One action per step; NEXT.md always holds exactly one next action
Origin: workflow-architect core rule.
Check: `tools/wf.py check`.

## R-3 Write for someone on their first day
Replace or explain every term a new volunteer would not know, and list the explained terms in
notes/glossary.md.
Origin: fix F-1 (S-007): you corrected jargon twice (S-004, S-007).
Check: judgement; a new `[correction:jargon]` in LOG.md means it is not working.

# Example: a volunteer guide, after 12 steps

An illustrative project: a short guide for new volunteers at a community food bank. The files
were written to show what the workflow produces. They are in exactly the format the skill
writes, and the checker accepts them (`python tests/test_scripts.py` checks this example). The
checker output below is real output of `tools/wf.py` on these files.

This README only explains the example; it is not part of a project. `tools/` and `.claude/`
are left out here; in a real project they hold copies of the skill's procedures, the checker
`wf.py`, and the `/step` and `/workflow` commands.

## Start here

- [BRIEF.md](BRIEF.md): what you approved at setup. Goal, finish line, limits, and your own
  notes in your words.
- [NEXT.md](NEXT.md): the one next action. Here it is yours, with a time estimate.
- [LOG.md](LOG.md): one line per event, tagged; the health check reads these tags.

## The moment it is built for

**Step 4.** You correct the AI: "'FIFO' and 'intake' would mean nothing to a new volunteer."
It fixes the text and logs `[correction:jargon]`.

**Step 7.** The same kind of correction again ("'client choice' needs explaining"). After the
step, the health check prints:

```
Health: 1 warning(s) | progress: 7 of the last 7 steps | tiers: 1 light, 6 standard, 0 heavy | progress review in 3 steps
- warning [correction:jargon] the same correction 2 times: jargon (S-004, S-007) -> likely fix:
  a rule for the AI (small); but if it is about the goal, a limit or a decision, ask the user
```

The AI adds a rule for itself (R-3 in [RULES.md](RULES.md): explain every term a new volunteer
would not know, and list it in [notes/glossary.md](notes/glossary.md)), records the fix with
its exact undo in [WORKFLOW-FIXES.md](WORKFLOW-FIXES.md), and ends its report with:

> **Workflow:** you corrected the same kind of thing twice (jargon, steps 4 and 7), so I added
> rule R-3 for myself: explain or replace every term a new volunteer would not know. It is
> re-checked at step 12. To undo, say "undo fix 1".

**Step 10.** A progress review by a fresh AI that did not do the work: is the draft moving,
where is the friction, does the brief still hold? Its short report is in
[WORKFLOW-FIXES.md](WORKFLOW-FIXES.md).

**Step 12.** The fix is due for its re-check:

```
- re-check F-1 (correction:jargon): 0.29 before, 0.00 since -> helped: keep it
```

Two corrections in the first seven steps, none in the five since: the rule stays. Had the
corrections come back, the AI would have undone the rule itself and said so.

## Where it stands now

```
$ python tools/wf.py status
Volunteer guide | S-012 | phase: draft | last event: 2026-11-17 18:44 AI "workflow fix F-1 is now kept: 0.29 before, 0.00 since" [workflow]
Next (YOU): Read guide/draft.md as if it were your first day, and mark anything unclear (or say it is clear)
Questions: 0 open, 1 saved for later | check: OK
```

## The files

| File | What it holds here |
|---|---|
| `AGENTS.md`, `CLAUDE.md` | the rules and the file map; CLAUDE.md makes Claude Code read AGENTS.md |
| `BRIEF.md` | the approved brief |
| `NEXT.md` | the next action, for you, with a time estimate |
| `STATE.json` | phase, step number (12), settings, the end-product parts |
| `LOG.md` | 33 lines: 12 steps, your corrections, the fix and its re-check |
| `DECISIONS.md` | your decisions, word for word |
| `QUESTIONS.md` | one question saved for the moment printing is planned |
| `RULES.md` | the two core rules and R-3, the rule the workflow added |
| `WORKFLOW-FIXES.md` | fix F-1 with its evidence, undo and outcome; the progress review |
| `guide/`, `notes/` | the end product: the outline, the draft, the facts, the glossary |

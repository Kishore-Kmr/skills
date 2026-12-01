# One step

A step does exactly one action from `NEXT.md` and leaves the files ready for the next step.
Below, `wf` means `{{python}} tools/wf.py`.

## Who does the step

Each action for the AI has a tier in NEXT.md: light, standard or heavy (see "Tiers" below).
STATE.json "models" says which model does each tier, for each AI tool.

- If STATE.json "models" has an entry for your tool, and your tool can start a helper agent
  with a chosen model: you are the **dispatcher**. Follow "Dispatch". The helpers you start
  follow "Do the step".
- Otherwise do the step yourself: follow "Do the step", and where it says "ask", ask the user
  directly.
- No entry for your tool yet: pick its models as at setup (light: the cheapest capable model
  your tool can start; standard: a mid one; heavy: the most capable), write them into
  STATE.json "models", and tell the user in the report. They can change them.
- The dispatching session only hands out the work, so the standard model is enough for it;
  heavy work still goes to the heavy model. Measured: a step costs about half as much with
  the session on the standard model as on the heavy one.

## Dispatch

1. Run `wf begin`. It numbers the step and logs its tier. Read `NEXT.md`. If the status says a
   progress review is due, the review is this step's job: give it to a helper on the
   standard model (`tools/progress-review.md`); NEXT.md keeps its action for the next step.
2. If the actor in NEXT.md is YOU, ask the user whether it is done; if not, remind them what to
   do and stop. If it is done, log their words (`wf log YOU "<what they said>" --tags
   answered`) and go on with a standard helper, telling it what the user did.
3. Start one helper on the model and effort for the tier (STATE.json "models", your tool's
   entry), with this task: "You are the helper for step S-<nnn> of the workflow in <folder>,
   at the <tier> tier. Follow tools/step.md, section 'Do the step'."
4. **The helper asks** (it stops with `QUESTION:`). Answer it yourself only when the project's
   files settle it (BRIEF.md, DECISIONS.md, RULES.md, the end product) or it is a technical
   detail inside the brief. When it is about the user's intentions, preferences or
   decisions, anything on the "Always ask first" list, or you are unsure: ask the user now,
   log their words (`wf log YOU "<their words>" --tags answered`; a decision also goes into
   DECISIONS.md, word for word), and give the answer to the same helper, so it goes on with
   the same step. If your tool cannot continue a paused helper, start a new helper for the
   same step and give it the question and the answer.
5. **The helper is done** (`DONE:`). Run `wf check`; if it shows problems, send them to the
   helper to fix. Then give the user the helper's report.
6. **The helper failed** (`FAILED:`): start a helper one tier up for the same step, with what
   failed, and log it: `wf log AI "redone at <tier>: <why>" --tags "redo tier:<tier>"`. After
   a failure at the heavy tier, ask the user.
7. **Beyond the helper's tier** (`ESCALATE:` with a health warning or re-check, from a helper
   below the heavy tier): start a heavy helper to handle it, as `tools/fixes.md` says.
8. **Continue or stop.** {{Autonomy, one of: "Stop after the report." or "Begin the next step, unless the next actor is YOU, a question is waiting, a limit is near or the check failed."}}

## Do the step

As a helper you work in a fresh context; the files are the memory. Whenever you need an answer
or an opinion that the files do not settle, stop and end your turn with what you have done so
far and then one line `QUESTION: <the question>`. You will get the answer and go on with the
same step.

1. **Questions first.** If anything blocks the action, ask now. Look in QUESTIONS.md "Just in
   time" for a trigger this action would hit, and ask that question first. If the status
   lists workflow fixes waiting for the user, ask about them too (`tools/fixes.md`). Move
   answered questions to "Answered" in QUESTIONS.md. Doing the step yourself, also record
   decisions word for word in DECISIONS.md and log `[asked]` and `[answered]`; as a helper,
   the dispatcher does that.
2. **Limits.** Check the action against the limits and "Your notes" in BRIEF.md, RULES.md and
   the "Always ask first" list in AGENTS.md. If it would cross one, ask first.
3. **Do the action.** One action only, in the end-product part NEXT.md names. With add-ons on
   (STATE.json "addons", see `tools/addons.md`): a paid action goes through `wf spend` first;
   an experiment runs only after `wf experiment start`; work on a part listed for a second
   opinion counts as done only after a pass.
4. **Record.**
   - Update the end product.
   - Log each event: `wf log AI "what happened" --part <part> --tags "<tags>"` (tags below).
     Log the user's actions and words as actor `YOU`.
   - Update STATE.json only if the phase changed: when a phase's work is done, set the next
     phase; the next step is then a progress review, which ends with the user's go/no-go.
   - Rewrite NEXT.md: exactly one next action, its actor (AI or YOU), its part, "Done when".
     For an action by the AI, add `Tier: <light, standard or heavy>` (see "Tiers"). If the
     next action waits for the user's answer, it is theirs: `Actor: YOU`,
     `Action: answer: <the question>`. Never leave the action that was just done. For an
     action by the user, add `Estimated: <how long it will take them>`; if that is more than
     BRIEF.md allows for one task, split it or ask.
   - Git: {{git policy, e.g. "stage only the files this step changed (`git add <paths>`, never `git add -A` or `git add .`) and commit with a message saying what moved; never push" or "do not commit; the user commits" or "no git"}}.
5. **Health.** Run `wf health`. It checks the files, then reads the log for signs of trouble.
   Fix any file problem and log the fix with `[workflow]`. If it shows a warning or a
   re-check: at the heavy tier, or doing the step yourself, follow `tools/fixes.md` now; as a
   helper below the heavy tier, finish the step and end with `ESCALATE: <the warning>`.
6. **Report**, short and plain:
   - Moved: which part changed and how, or "nothing moved in the end product".
   - Next: the action in NEXT.md and who does it.
   - Questions for you: only if there are any, including workflow fixes proposed to you.
   - Workflow: the health line, and any fix the workflow made to itself, with "to undo,
     say 'undo fix <n>'".

   As a helper, start your last message with `DONE:`, or with `FAILED: <why>` if the action
   could not meet its "Done when", or `ESCALATE:` as in 5. Doing the step yourself, continue
   or stop as "Dispatch" step 8 says.

## Tiers

Choose the tier when you write an action for the AI into NEXT.md:

| Tier | For | Examples |
|---|---|---|
| light | the result is fully set by the instructions; nothing to judge | record answers, update a list, copy or move files, run a command and note the result, check a file against a list |
| standard | ordinary work where the way is clear | write or revise a section, write ordinary code, summarise sources, check an environment |
| heavy | judgement | choose between approaches, plan a phase, debug something unclear, decide what results mean, anything the user will judge as a key result |

When unsure, choose standard. The workflow's own jobs: progress reviews are standard; fixes to
the workflow, re-interviews and experiment plans are heavy; a second opinion runs on a
different model from the one that did the work.

## Tags

Each log line gets the tags that apply; none is fine for a plain note. The workflow later reads
these tags to check its own health, so be accurate rather than generous.

| Tag | Use when |
|---|---|
| `[progress:<part>]` | the end product changed in that part (a part name from STATE.json) |
| `[workflow]` | the work was on the workflow itself, not on the end product |
| `[fail]` | an attempt did not work |
| `[redo]` | redoing work that was considered done |
| `[correction:<key>]` | the user corrected you; `<key>` names the kind of mistake |
| `[repeat:<key>]` | the user gave an instruction they had given before |
| `[asked]` / `[answered]` | you asked the user something / they answered |
| `[escaped:<where>]` | an error turned up that an earlier check should have caught |
| `[used:<add-on>]` | an add-on was used (`wf spend`, `opinion` and `experiment` log it themselves) |
| `[overrun]` | the step took much longer than expected |
| `[rule:<id>]` | a rule in RULES.md changed what you did |
| `[review]` | a progress review was done (see `tools/progress-review.md`) |
| `[noted:<warning>]` | a health warning needed no change; say why in the same line |
| `[tier:<tier>]` | the step's tier; written by `wf begin` from NEXT.md |

Keys are lowercase words with hyphens (`missing-source`). Before inventing a key, search LOG.md
for keys already used and reuse the same key for the same kind of issue. If the user says
something about the workflow is annoying, log their words with `[workflow]` and a
`[correction:<key>]`. `[begin]` and `[tier]` are written by `wf begin`; don't add them yourself.
<!-- no-python -->

## Without tools/wf.py (this project has no Python)

- `wf begin`: add 1 to "step" in STATE.json, then append to LOG.md
  `- YYYY-MM-DD HH:MM | S-<step as 3 digits> | AI | step begins | - | [begin] [tier:<tier>]`
  (the tier from NEXT.md, for an action by the AI). Status = the NEXT.md action, the last
  LOG.md line, and the number of open questions.
- `wf log`: append one line in exactly the format `- time | step | actor | what | part | tags`.
  Part is a name from STATE.json "parts" or `-`; tags use only the table above.
- `wf health`, by reading the files: NEXT.md has exactly one `Actor:` (AI or YOU), one
  non-empty `Action:`, and a `Tier:` for an action by the AI; STATE.json is valid JSON;
  AGENTS.md has at most 80 lines; RULES.md has at most 12 rules in use. Every 10 steps, read
  the last 10 steps in LOG.md: the same `[correction]` key twice, fewer than half the steps
  with `[progress]`, 3 steps with `[redo]` or `[fail]`, or 2 light steps that had to be redone
  one tier up are warnings (`tools/fixes.md`). A progress review is due every "review_every" steps and
  when the phase changes.
- `wf fix add` / `wf fix mark`: write or update the WORKFLOW-FIXES.md entry by hand, in the
  format shown at the top of WORKFLOW-FIXES.md.
- Add-on commands (`wf addon`, `spend`, `opinion`, `experiment`): edit STATE.json "addons" and
  write the lines or files by hand in the formats in `tools/addons.md`. Add up SPENDING.md
  yourself before every spend: never go over the cap. Before running an experiment, copy its
  "What each result would mean" into LOG.md, so later edits can be seen.
<!-- /no-python -->

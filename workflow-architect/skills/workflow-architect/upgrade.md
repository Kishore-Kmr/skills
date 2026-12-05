# Upgrade a project set up with an older version

A project keeps copies of this skill's files, made at setup: the instructions in `tools/`,
`tools/wf.py`, `AGENTS.md` and the tool adapters. Since then the workflow may have changed some
of them itself (its fixes, in WORKFLOW-FIXES.md). An upgrade rewrites those copies from this
version, carries the project's own changes over, and leaves everything that is the project's
as it is. `<skill>` is the folder SKILL.md is in; `wf` means `<python> tools/wf.py`.

## Whose files

| Files | In an upgrade |
|---|---|
| `tools/step.md`, `tools/fixes.md`, `tools/progress-review.md`, `tools/addons.md`, `tools/wf.py`, `AGENTS.md`, the adapters (Claude Code: `CLAUDE.md`, `.claude/skills/step/`, `.claude/skills/workflow/`) | rewritten from this version, with the project's values and its own changes |
| `STATE.json` | the version is set and new keys are added; every other value stays |
| `NEXT.md` | stays; an action for the AI gets a `Tier:` line if it has none |
| `DECISIONS.md`, `LOG.md`, `WORKFLOW-FIXES.md` | only added to: the approval, log lines, the upgrade record |
| `BRIEF.md`, `QUESTIONS.md`, `RULES.md`, `STOP-NOTE.md`, the add-ons' files, the end product, `.gitignore`, `.workflow-architect/interview.json`, the git history | never changed |

If AGENTS.md existed before the setup and the workflow is a section in it, rewrite only that
section. A new file (such as `.claude/settings.json`) is added only with the user's OK; if it
exists, ask before adding to it.

## What each version brings

The version in STATE.json can be older than the files (early versions did not always change
it): compare the files themselves, and name only what the project does not have yet.

| Version | What the user gets | Where |
|---|---|---|
| 0.4 | a stop record when the project or a direction stops (`STOP-NOTE.md`); every number names its source; pilot before scale in experiments; git stages only the files a step changed | AGENTS.md, tools/*.md, wf.py |
| 0.5 | each step runs on the model its task needs: an action for the AI has a tier (light, standard or heavy), the session hands the step to a helper on that tier's model, and a helper that needs an answer asks at once; the health check shows the tier split | tools/*.md, AGENTS.md, wf.py, the `/step` adapter, STATE.json "models", NEXT.md `Tier:`, Claude Code `.claude/settings.json` (the step sessions' model) |
| 0.6 | upgrades like this one; the checker flags an unfinished upgrade | wf.py |

## 1. The plan (read only)

Change nothing yet. Read STATE.json, NEXT.md, WORKFLOW-FIXES.md, the files to be rewritten,
and their templates in `<skill>/templates/`. Then find:

1. **The project's own changes** to the files to be rewritten: every fix in WORKFLOW-FIXES.md
   that is `kept` or `testing` (not `undone` or `rejected`) whose Change line touches one of
   them; with git, also `git log -p` on those files after the setup commit, since a change
   without a fix record counts too. For each, where it goes in the new file, and one of:
   carried over (in the project's words); now built in (this version does the same: take the
   template's words, unless the project's say more); does not fit (its place is gone: ask).
2. **The project's values** in its current copies, for the templates' `{{...}}`: the python
   command, the git line, the autonomy line, the project name and summary, the "how strict"
   line, the tool shortcuts, the end-product location.
3. **New settings**, chosen as at setup (SKILL.md phase 1 step 4, phase 5 step 4): the models
   for the tiers, each with its effort if your tool has that setting, and the step sessions'
   model.

Show the plan, short and concrete:

- From version `<old>` to `<new>`: what the user gains, in at most 4 lines.
- The files to be rewritten, and any new file.
- A table of the project's own changes: the fix, what it does, where it goes, and carried over,
  now built in, or a question.
- The new settings as defaults, each marked **OK?**; for each tier, its model and its effort.
- Untouched: the project's own files, named briefly.
- The undo: with git, the upgrade is one commit, undone with `git revert`; without git, the
  files it rewrites are first copied to `.workflow-architect/upgrade-<old>/`.

Ask: approve, change, or ask. Revise until approved.

## 2. Upgrade

First tell the user that their tool may ask permission for some of these writes (Claude Code
asks before writing inside `.claude/`, and may ask before copying `wf.py` from the skill
folder), and that approving them is expected. If a write or a command is refused, stop and
offer options; don't work around it.

1. **Safe start.** With git: `git status --short`; if a file the upgrade rewrites has
   uncommitted changes, ask first. Without git: copy the files to be rewritten, and STATE.json
   and NEXT.md, to `.workflow-architect/upgrade-<old>/`.
2. **The approval:** in DECISIONS.md, word for word and dated, in the project's format; and
   `wf log YOU "<their words>" --tags answered`.
3. **wf.py:** copy `<skill>/scripts/wf.py` to `tools/wf.py` with a file-copy command; don't
   retype it. Without Python (STATE.json "python" is null): no wf.py; do the `wf` commands by
   hand as tools/step.md says.
4. **Tool files**, each from `<skill>/templates/core/` with the project's values; with Python,
   delete the `<!-- no-python -->` block (and its markers) from step.md. Then put in each of
   the project's changes, in its own words, adjusting only references such as step numbers.
5. **AGENTS.md** from the template, with the project's values and any lines the project added
   to it; at most 80 lines.
6. **Adapters** as at setup (SKILL.md phase 5 step 4), with the approved settings.
7. **STATE.json:** set "workflow_architect" to this version (from
   `<skill>/templates/core/STATE.json`); add the keys the template has and the project lacks
   ("models": the approved models and efforts under your tool's id); keep every other value.
   **NEXT.md:**
   if the actor is AI and there is no `Tier:` line, add one (tools/step.md "Tiers").
8. Log `wf log AI "workflow upgraded from <old> to <new>" --tags workflow`. Run `wf check`
   and fix every problem.

## 3. Practice round

As SKILL.md phase 6, with two differences: first copy NEXT.md to
`.workflow-architect/NEXT.before-practice.md`; and tell the helper that at "Rewrite NEXT.md"
it puts NEXT.md back from that copy instead. After `wf practice-done`, delete the copy. Practice
work is never committed.

## 4. Record and hand over

1. Add the upgrade record at the end of WORKFLOW-FIXES.md (it is not a fix: no F-number, no
   re-check):

   ```
   ## Upgrade from <old> to <new> | at S-<current step>
   - Gains: <what the user gets, one line>
   - Rewritten: <files>; new: <files>
   - Carried over: <F-n: where it is now>; now built in: <F-n: how>
   - New settings: <the models and efforts for the tiers; the step sessions' model>
   - Undo: git revert the commit "Upgrade the workflow to workflow-architect <new>" (without
     git: copy the files back from .workflow-architect/upgrade-<old>/ and delete the new files)
   ```

2. **Git**, as STATE.json "git" says: "each-step": stage the rewritten and new files by name
   and commit "Upgrade the workflow to workflow-architect <new>"; "manual": tell the user
   which files to commit; "none": nothing.
3. **Report** in at most 8 lines: from which version to which; what the user gains; the
   project's changes carried over; the new settings; the undo; how to go on (a fresh session
   in this folder, then `/step` in Claude Code or "do a step").

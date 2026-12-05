# workflow-architect

For projects of days to weeks that you run with an AI coding agent: a study, a report, a
guide, an app. It interviews you, writes a small set of plain files into your project folder,
and then keeps the work on track: each session does one step, and after every step it checks
its own log for signs that the work is going wrong.

```
claude plugin install workflow-architect --marketplace Kishore-Kmr/skills
```

(Claude Code. Other tools: see [Install](#install).)

**How a step feels.** Type `/step`. The AI does one action, logs it, and leaves exactly one
next action in `NEXT.md`, for you or for itself. Correct it twice for the same kind of mistake
and the workflow notices: it adds a rule for itself, tells you how to undo it, and checks five
steps later whether the rule helped. Every 10 steps a fresh AI reviews the progress, and at the
end of each phase you decide whether to go on. Each step runs on the model its task needs:
routine steps on a cheap model, judgement on a strong one ([which model does
what](#which-model-does-what)).

**See it:** [an example project after 12 steps](examples/volunteer-guide/), with the checker's
real output at the moment it catches a repeated correction.

Status: version 0.6.1, tested in Claude Code. Used by the author on one real project so far.

## When to use it, and when not

- **Use it** when the work runs over many sessions and you want short sessions, a clear
  record, and the final say: research, writing, planning, or a small app.
- **Not** for a single feature in an existing codebase: a spec-driven tool such as GitHub's
  Spec Kit, or a method such as Superpowers, fits that better.
- **Not** for a one-off task: just ask your AI tool. **Not** a task tracker for a team.

## What it does

1. **Checks your machine**, read-only: operating system, Python, git, the file names in the
   folder.
2. **Interviews you.** The first question is always your goal. After that it asks only what
   changes the setup, plus one open box for anything else you want it to know. Questions that
   matter only at a later stage are asked when that stage comes.
3. **Shows a one-page brief and a file plan.** Nothing is written until you approve both.
4. **Writes the workflow files** and tests them with a short practice round.

Then you work in steps, as above. You mostly look at three things: `BRIEF.md`, `NEXT.md`, and
the AI's short report after each step.

## Which model does what

Every action for the AI gets a tier when it is planned:

| Tier | For | Default in Claude Code |
|---|---|---|
| light | routine: the result is fully set by the instructions (record an answer, update a list) | Haiku, low effort |
| standard | ordinary work where the way is clear (write a section, ordinary code) | Sonnet, medium effort |
| heavy | judgement: choose an approach, plan a phase, an unclear problem | Opus, high effort |

At setup the skill looks at the models your AI tool can use, picks one per tier, with an
effort (how hard the model thinks) where your tool has that setting, and shows you the choice
in the brief; you can change it. The session you talk to runs on the standard
model and hands each step to a fresh helper on that step's model. When the helper needs an
answer, it asks at once: the session answers from the project's files, or asks you, and the
helper goes on with the same step. If your tool can't start helpers, the session does each
step itself. And if a kind of task keeps having to be redone one tier up, the health check
says so, and that kind of task moves up.

## What it changes by itself, and what it never does

- After every step a free script reads the log for warning signs: the same correction twice,
  little progress, much rework, a step that took far longer than usual, questions piling up,
  rules that never matter.
- **Small fixes**, such as a rule for the AI or a clearer instruction, it makes itself. Each
  one is recorded in `WORKFLOW-FIXES.md` with an exact undo, and re-checked five steps later;
  if it did not help, it is undone.
- **Bigger changes** it proposes to you. You can also set it to propose every fix.
- **Never by itself:** your goal or finish line, your limits, your decisions, spending money,
  your time, deleting work, or anything outward such as pushing, publishing or contacting
  people. These are on the "always ask first" list every project gets, and the checker flags
  any change to your brief, your decisions or your limits that has no answer from you logged.

Extras it switches on only when the project needs them:

| Add-on | What it adds |
|---|---|
| Budget | a spending cap; every paid action is checked against it and recorded |
| Second opinion | a fresh AI checks work before it counts as done, without seeing how it was made |
| Experiment plans | what each possible result would mean, written and locked before the run |

## Install

### Claude Code

In a terminal:

```
claude plugin install workflow-architect --marketplace Kishore-Kmr/skills
```

Or inside Claude Code:

```
/plugin marketplace add Kishore-Kmr/skills
/plugin install workflow-architect@kishore-kmr
```

To update: `claude plugin update workflow-architect@kishore-kmr`. To remove:
`claude plugin uninstall workflow-architect@kishore-kmr`.

### Codex

Codex reads the same plugin list:

```
codex plugin marketplace add Kishore-Kmr/skills
```

Then install workflow-architect from the plugins Codex lists.

### Other AI tools

Gemini CLI, Cursor, GitHub Copilot and others read the same skill format (a folder with a
`SKILL.md`). Copy `skills/workflow-architect` into your tool's skills folder, for example:

```
git clone https://github.com/Kishore-Kmr/skills.git
cp -r skills/workflow-architect/skills/workflow-architect ~/.agents/skills/
```

On Windows the folder is `%USERPROFILE%\.agents\skills\`. Check your tool's documentation for
the exact folder.

## Use

1. Open your AI tool in a project folder (empty or not) and say "set up a workflow for this
   project" (in Claude Code you can also type `/workflow-architect:workflow-architect`).
2. Answer the questions and approve the brief and the file plan.
3. From then on, for each piece of work, type `/step` (Claude Code) or say "do a step".
   Everything is kept in the files, so a fresh session can pick up where the last one ended.
4. `/workflow` (or "check the workflow"): see the workflow's health, undo a fix ("undo fix 1"),
   change how freely it fixes itself, or tell it your goal or a key fact changed.

## What a project gets

18 short text files (about 750 lines in all in the 12-step example), plus the checker script
`tools/wf.py` (about 1,700 lines of Python that you don't need to read).

| File | What it holds |
|---|---|
| `AGENTS.md` | the rules and a map of the files, read by most AI tools |
| `BRIEF.md` | the approved brief: goal, finish line, limits, how you want to work |
| `NEXT.md` | the one next action, and who does it (the AI or you) |
| `LOG.md`, `STATE.json` | one line per event; phase, step number and settings |
| `DECISIONS.md`, `QUESTIONS.md` | your decisions word for word; open questions |
| `RULES.md`, `WORKFLOW-FIXES.md` | a few project rules; every fix to the workflow, with its undo |
| `tools/` | how to do a step, how fixes work, the progress review, the add-ons, and `wf.py` (the checker) |
| `CLAUDE.md`, `.claude/` | Claude Code only: the `/step` and `/workflow` commands, and the step sessions' model |

## Cost

The skill runs inside your AI tool, so it uses that tool's plan or API usage. Measured in
Claude Code, on three steps of the example project, each in a fresh session, at API list
prices (Claude Code's own cost report):

| Step | Before tiers: Opus does it all | With tiers: session on Sonnet, helper on the tier's model |
|---|---|---|
| light: copy the glossary into the draft | $0.37 | $0.06 |
| standard: write a new section | $0.51 | $0.14 |
| heavy: plan the test phase | $0.78 | $0.41 |

That is 63% less for these three steps; how much you save depends on how many of your steps
are routine. With the session left on Opus, the saving was 28%. The work was checked in every
run: the routine steps done on the cheap models came out as asked.

In the author's own project, run in long sessions, the setup cost about $2 and the 25 steps
before tiers a median of $1.30 each (from $0.30 to $9.80), estimated at API list prices from
Claude Code's token counts. Since the upgrade to tiers, 10 steps cost a median of $0.76,
against about $1.20 for the 6 steps just before them, in the same build stage and the same
session. The steps themselves differ, so this is an observation, not a controlled test. The
session stayed on Opus, the author's choice, and took over 80% of the cost; in the measurement
above, moving the session to Sonnet raised the saving from 28% to 63%. Long sessions cost
more because every reply re-reads the conversation; with tiers, each step's helper starts
fresh.

## Evidence so far

Early. The script tests show that the checker works, not that the approach helps. In the
author's own app project (35 steps so far), the workflow made six fixes to itself, and all six
were kept after their re-check:

- four small ones it made by itself, for example: an approval became its own next action
  instead of being tucked into another question (such approvals were then answered the first
  time 4 times out of 4, against 0 of 2 before), and a service key was kept out of git;
- two that were the author's decisions: updating the goal, and letting it keep going until
  the author is needed.

Three progress reviews ran; the third found nothing to fix. For what the steps cost before
and after tiers, see [Cost](#cost). If you try it, please say what happened (see
[Contributing](#contributing)).

## Updating

Each project keeps copies of the workflow files from its setup, so updating the skill changes
new setups, not your existing projects. To bring a project up to date, update the skill (see
[Install](#install)), then run it again in the project's folder
(`/workflow-architect:workflow-architect` in Claude Code, or say "upgrade the workflow").

It compares the project's workflow files with the new version and shows you a plan before it
changes anything: what you gain, which files it rewrites, the fixes your workflow made to itself
that it carries over, and any new settings for your OK. Your own files are left as they are:
the brief, your decisions, the log, the questions, the rules and the work itself. A practice
round tests the result. With git, the upgrade is a single commit, so `git revert` undoes it.
Projects set up with version 0.3 or later can be upgraded.

## Requirements and privacy

- An AI coding tool that can run commands and edit files.
- Python 3 (optional). It runs the checker `tools/wf.py`; without Python, the AI does the same
  checks by reading the files.
- The skill's scripts run on your machine and send nothing anywhere. Your AI tool reads the
  skill's instructions and your project files and sends them to its model provider, as it does
  for any work; that is governed by your tool's terms.
- The machine check only reads file names in the folder (not their contents), which tools are
  installed, and git settings (such as whether a name and email are set). Nothing is written
  before you approve the plan. Your tool will ask permission for some commands and file
  writes; approving them is expected.

## Status

Version 0.6.1, tested in Claude Code (automatic tests of the scripts, simulated sessions,
measured costs, and an upgrade of a copy of a real project).
See [CHANGELOG.md](CHANGELOG.md).

## Contributing

Tried it? Please open an issue and say what kind of project it was, which tool you used, where
you stopped, and whether you came back for a second step. Issues and pull requests are
welcome. Run `python tests/test_scripts.py` before sending a change.

| Path | What it is |
|---|---|
| `skills/workflow-architect/SKILL.md` | the setup, phase by phase: machine check, interview, brief, file plan, practice round |
| `skills/workflow-architect/interview/` | how questions are chosen, the topics a setup may need, the brief's format |
| `skills/workflow-architect/templates/` | the files a project gets, and the small adapters for Claude Code |
| `skills/workflow-architect/scripts/probe.py` | the read-only machine check |
| `skills/workflow-architect/scripts/wf.py` | the checker copied into each project (status, log, health, fixes, add-ons) |
| `examples/volunteer-guide/` | a sample project; its `AGENTS.md` and `CLAUDE.md` belong to the sample, not to this repo |
| `tests/test_scripts.py` | the script tests, including a check of the sample project |

## License

Apache License 2.0; see [LICENSE](LICENSE). Copyright 2026 Kishore-Kmr.

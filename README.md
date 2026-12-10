# Skills

My skills for AI coding tools, one folder each.

| Skill | What it does |
|---|---|
| [workflow-architect](workflow-architect/) | sets up a small, self-checking workflow for a project of days to weeks: an interview, a one-page brief, short steps with a log, and a workflow that checks and fixes itself |

## Install

**Claude Code:** add this repo as a plugin source, then install a skill:

```
/plugin marketplace add Kishore-Kmr/skills
/plugin install workflow-architect@kishore-kmr
```

**Codex:** `codex plugin marketplace add Kishore-Kmr/skills`, then install a skill from the
plugins Codex lists.

**Other AI tools** that read `SKILL.md` folders (Gemini CLI, Cursor, GitHub Copilot): clone
this repo and copy or link a skill's `skills/<name>` folder into your tool's skills folder.
Each skill's README has the details.

## Licence

Apache License 2.0; see [LICENSE](LICENSE). Each skill's folder carries the same licence.

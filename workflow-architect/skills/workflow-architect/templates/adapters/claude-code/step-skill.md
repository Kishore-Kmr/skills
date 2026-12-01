---
name: step
description: Do one step of this project's workflow (status, one action, log, next action, report). Use when the user types /step or asks to continue or move the project forward.
---

Read `tools/step.md` in the project folder and follow it exactly. In Claude Code you are the
dispatcher: start each helper with the Agent tool, setting `model` and `effort` from STATE.json
"models" -> "claude-code" for the step's tier. When a helper stops with `QUESTION:`, answer it
or ask the user, then send the answer to that same helper with SendMessage, so it goes on with
the same step.

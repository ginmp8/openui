---
"@openuidev/cli": patch
---

`openui create` can create a project even when GitHub is unreachable or git isn't installed.

- When an example can't be downloaded, `create` offers the OpenUI Cloud template instead. A coding agent gets the question to ask its user and the command to run.
- Telemetry records which download step failed and whether it timed out, and a sign-in that times out is reported as `OIDC_TIMEOUT`.
- `generate-api-key` opens the browser sign-in on any local machine, not only when it recognises the coding agent.
- The browser sign-in waits 10 minutes instead of 5.
- Pressing Ctrl+C at a prompt is reported as a cancel, not a failure.

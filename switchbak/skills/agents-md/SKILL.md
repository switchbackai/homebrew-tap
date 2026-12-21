---
name: agents-md
description: Add the Switchbak section to the AGENTS.md or CLAUDE.md of this repository.
argument-hint: "[AGENTS.md | CLAUDE.md]"
disable-model-invocation: true
allowed-tools: Read, Edit, Write
---

Add the Switchbak section below to one file at the root of this repository.

- If $ARGUMENTS names `AGENTS.md` or `CLAUDE.md`, use that file.
- Otherwise use `AGENTS.md` if it exists, then `CLAUDE.md` if it exists. If
  neither exists, make `AGENTS.md`.
- If the file has a `## Switchbak` section, replace that section. Do not add a
  second one.
- Add the `precheck` line only if the `switchbak` MCP server lists a tool
  named `precheck`.
- Change no other text. Do not commit. Show the change.

The section, without the `precheck` line:

```markdown
## Switchbak

- Before you change a file, call the Switchbak `why` tool with this
  repository and the path of the file. It returns the Receipts of the merged
  pull requests that changed the file: the intent, the decisions, the
  constraints and the redirects.
```

The `precheck` line, as the last item of the list:

```markdown
- Before you open a pull request, call the Switchbak `precheck` tool. It runs
  the Audit on your changes and your session before the pull request exists.
```

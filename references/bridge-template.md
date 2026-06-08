# Thread Bridge

Use this exact shape unless the user asks for a different format.

```md
# Thread Bridge

## Module Scope
[One short paragraph describing the module or subsystem this thread was responsible for, plus where this round stopped]

## Primary Paths
- module folder or entry path
- module folder or entry path
- key file if one file is especially important

## Thread Confirmations
- What this thread itself confirmed about scope, paths, docs, or rules.
- What this thread itself confirmed about scope, paths, docs, or rules.

## Out of Scope
- path or area excluded from this module handoff
- direction explicitly handled elsewhere or explicitly excluded by the user

## Relevant Docs
- path/to/doc.md: 先读 / 有疑问再读 / 改完后同步
- path/to/doc.md: 先读 / 有疑问再读 / 改完后同步

## Code-over-Doc Rules
- Code overrides docs if they conflict.
- Confirmed constraint or rule.
- Confirmed constraint or rule.

## Continue Rule
- If a later thread continues this module, how it should prepare, read code, use docs, and decide when to update docs.
```

## Writing Rules

- `Module Scope` should describe the module or subsystem, not just the last tiny task.
- `Primary Paths` is required and should usually contain 2 to 8 entries. Prefer module folders and true entry files over a tiny recent diff.
- `Thread Confirmations` is required. It must describe what this thread itself confirmed. Do not fill it with repository state that merely happened to be visible.
- `Out of Scope` should name real scope boundaries only. Do not include generic warnings like unrelated dirty files or unrelated bridge notes.
- `Relevant Docs` should only include docs that truly matter to this task in the current repository. Do not assume a fixed docs directory.
- `Code-over-Doc Rules` should capture confirmed constraints, not long explanations.
- `Continue Rule` should describe how a later thread should approach the module, not just name one small next task.
- Do not use `git status`, uncommitted files, or unrelated worktree state as a shortcut for bridge content.
- If a section has nothing useful, write `None`.

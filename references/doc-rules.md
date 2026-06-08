# Doc Rules

Use these labels for repo-local docs mentioned in a bridge note.

## `先读`

Use when the document is part of the task input.

Examples:
- the user explicitly references that doc
- the task depends on an existing workflow or spec described there
- reading the doc first is cheaper than rediscovering the intended shape from code alone

## `有疑问再读`

Use when the document is background only.

Examples:
- code already explains the main behavior
- the doc may help with naming, intent, or historical context
- the task can start from code inspection without reading the doc first

## `改完后同步`

Use when behavior, rules, paths, or workflow docs may need to be updated after code changes are confirmed.

Examples:
- behavior changed in a way users or teammates rely on
- a workflow doc now mismatches the implementation
- comments or docs describe old paths, old rules, or removed steps

## Conflict Rule

- If docs conflict with code, use code as the source of truth.
- Do not force code to match stale docs.
- Once the conflict is confirmed and the relevant doc is in scope, update the doc to match the code.

## Reading Discipline

- Do not sweep all repo docs.
- Determine relevant docs from the current repository structure, the bridge note, and the task itself.
- Read only the docs explicitly listed in the bridge note, docs the user directly asked about, or docs you have determined are truly necessary for this repository.
- If no doc is listed, start from code.
- When continuing a module, docs are supplementary context. They are not the starting source of truth unless the bridge note explicitly marks them `先读`.

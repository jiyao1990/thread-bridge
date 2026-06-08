---
name: thread-bridge
description: Use when the user wants to hand off work between threads in a repo at the module level, continue from a previous thread, create concise project-local bridge notes about scope and path ownership, decide which repo-local docs are relevant to read or update, or enforce that code is the source of truth when docs may be stale. Especially useful when the user asks for thread handoff, context carry-over, module scope, path ownership, related doc locations, or doc update rules.
---

# Thread Bridge

This skill is for concise, path-driven thread handoff inside a repo. It is for module handoff, not long-form summary and not tiny task recap.

The handoff must prioritize:
- module scope
- primary paths and entry files
- thread-confirmed context
- task boundaries and out-of-scope areas
- which repo docs matter
- when to read docs
- when to update docs
- code-over-doc truth rules
- how a later thread should continue working in this area

## Mode Selection

Use one of two modes:

- **CREATE**: the current thread is ending and needs a bridge note for the next thread
- **RESUME**: a new thread is taking over from an existing bridge note

## Hard Rules

1. The bridge note must name the primary paths explicitly. A handoff without concrete paths is incomplete.
2. Prefer constraints over background. Capture module scope, exclusions, and continuation rules before narrative.
3. Do not broadly scan repo docs. Identify relevant repo-local docs based on the current repository structure, the bridge note, and the task at hand.
4. If docs conflict with code, treat code as the source of truth.
5. Update docs only when the conflict or behavior change is confirmed, and only for docs that correspond to the changed code.
6. If the user says "先读" or "不用给我总结", internalize the owned paths first and wait for the concrete task.
7. Do not add generic repo-hygiene warnings to `Out of Scope`. Only include constraints already established by the user, the module boundary, or confirmed technical exclusions.
8. Do not reduce the handoff to the most recent tiny edit. Describe the module or subsystem this thread was responsible for, then note where this round stopped.
9. Do not treat repository-incidental state as bridge content. `git status`, unrelated dirty files, existing bridge notes, and other threads' work are not handoff facts unless this thread explicitly investigated and confirmed they matter.
10. Only write context this thread itself confirmed through its own work: scope, paths, doc relationship, rules, exclusions, and continuation approach.

## CREATE Workflow

1. Create a concise bridge note using [bridge-template.md](references/bridge-template.md).
2. Fill in `Module Scope`, `Primary Paths`, `Thread Confirmations`, `Out of Scope`, `Relevant Docs`, `Code-over-Doc Rules`, and `Continue Rule` before anything else.
3. Keep background short. Do not paste long reasoning, git hygiene notes, or transcript-like history.
4. If docs are relevant, first determine which repo-local docs actually matter in this repository, then classify each one using [doc-rules.md](references/doc-rules.md):
   - `先读`
   - `有疑问再读`
   - `改完后同步`
5. Save the bridge note in the repo under `.thread-bridge/`.

## RESUME Workflow

Follow [resume-order.md](references/resume-order.md).

In short:
1. Read the bridge note.
2. Open the listed primary paths first.
3. Read named docs only according to their rule.
4. If docs and code disagree, trust code and note whether doc update is now required.
5. Follow `Continue Rule` before deciding on any concrete subtask.

## References

- [bridge-template.md](references/bridge-template.md): concise handoff format
- [doc-rules.md](references/doc-rules.md): how to decide which repo-local docs matter and when to read or update them
- [resume-order.md](references/resume-order.md): exact resume order for a new thread

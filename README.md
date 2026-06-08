# Thread Bridge

`thread-bridge` is a Codex skill for handing work off between threads at the **module** level instead of the tiny-task level.

It helps a thread leave behind:
- module scope
- primary paths and entry files
- confirmed constraints
- related repo-local docs and when to read them
- code-over-doc rules
- continuation guidance for later threads

It is intentionally designed to avoid:
- long-form session summaries
- copying `git status` or incidental worktree state
- treating unrelated dirty files as handoff content
- reducing a module handoff to the last tiny edit

## What It Produces

The skill uses a concise bridge format with these sections:

- `Module Scope`
- `Primary Paths`
- `Thread Confirmations`
- `Out of Scope`
- `Relevant Docs`
- `Code-over-Doc Rules`
- `Continue Rule`

This makes the handoff focus on what the thread itself confirmed, not on whatever happened to be visible in the repository at that moment.

## Intended Use

Use this skill when you want to:
- continue work from a previous Codex thread
- leave a concise bridge note for another thread
- define module boundaries before deeper work
- decide which repo-local docs are relevant in the current repository
- enforce that code is the source of truth when docs may be stale

## Install

### Option 1: Copy into `~/.codex/skills`

Copy this repository folder to:

```bash
~/.codex/skills/thread-bridge
```

The resulting structure should look like:

```text
~/.codex/skills/thread-bridge/
  SKILL.md
  agents/openai.yaml
  references/bridge-template.md
  references/doc-rules.md
  references/resume-order.md
```

Then restart Codex.

### Option 2: Clone directly

```bash
mkdir -p ~/.codex/skills
cd ~/.codex/skills
git clone https://github.com/jiyao1990/thread-bridge.git thread-bridge
```

Then restart Codex.

## Repo-Local Bridge Notes

This skill is designed to save bridge notes in a repo-local directory:

```text
.thread-bridge/
```

That directory is meant for lightweight thread handoff notes, not formal project docs.

## Trigger Examples

Examples of requests that should trigger this skill:

- `创建线程交接`
- `给下个线程留承接信息`
- `从上个线程继续`
- `按交接承接`
- `只看这次负责路径`
- `这次相关文档有哪些，什么时候读`

## Behavior Rules

- Prefer module scope over tiny-task recap.
- Prefer primary paths over a recent diff list.
- Only include thread-confirmed context.
- Do not treat `git status` as handoff content.
- Do not assume a fixed docs directory; determine relevant repo-local docs from the current repository, the bridge note, and the task.
- Read repo docs only when they truly matter to the current repository context.
- If docs conflict with code, use code as the source of truth.
- Update docs only after the conflict or behavior change is confirmed.

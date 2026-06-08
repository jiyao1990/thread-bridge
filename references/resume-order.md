# Resume Order

When a new thread takes over:

1. Read the bridge note completely.
2. Extract `Module Scope`, `Primary Paths`, `Thread Confirmations`, `Out of Scope`, `Relevant Docs`, `Code-over-Doc Rules`, and `Continue Rule`.
3. Open the primary code paths first.
4. Only then read repo docs, and only by the label in `Relevant Docs`:
   - `先读`: read before making decisions
   - `有疑问再读`: defer unless code leaves ambiguity
   - `改完后同步`: do not front-load this doc; revisit after code changes are confirmed
5. If code and docs conflict, trust code and record that the doc needs update if it is in scope.
6. If the user asked to "先读" or "不用给我总结", stop after internalizing the owned paths and wait for the next concrete request.

## Resume Goal

The goal is not to reconstruct the entire old thread.

The goal is to recover:
- module scope
- primary paths and entry points
- thread-confirmed facts
- exact exclusions
- exact doc relationship
- how a later thread should continue responsibly

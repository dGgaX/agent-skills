# 01 — Scope
## Inputs
- User goal and permissions.
- Repository root AGENTS.md/README if present; project wiki index or relevant project docs; Git status/revision when available.
## Process
1. Establish observed state, desired behavior and out-of-scope work. Record unknowns rather than guessing.
2. Identify affected components, interfaces, callers and data formats; for linked subprojects identify ownership of the shared contract.
3. Define observable acceptance checks and safe target(s). Decide read-only vs implementation.
## Gate
Scope is explicit; genuine unknown decisions are asked before consequential work. No edits to application files yet.
## Output
RUN/01-scope.md — goal, baseline, affected paths, constraints, allowed actions, acceptance criteria, status.

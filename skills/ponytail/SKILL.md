---
name: ponytail
description: "Choose the smallest complete, readable coding solution; reuse existing code and avoid unnecessary dependencies or speculative architecture. Invoke for overengineering, simplification or explicit $ponytail."
---

# Ponytail — minimal complete change

Use only for the current task when invoked. Default: full. With lite, describe a simpler viable alternative and let the user choose if it changes scope. With ultra, challenge optional requirements more explicitly before building; do not strip requested behavior or safeguards. These are instructions for an individual task, not a persistent mode.

1. Establish the desired observable behavior and current project conventions. Trace affected callers, protocol contracts, configuration, tests and data; identify compatibility and safety constraints.
2. Consider, in order: no code change; reuse an existing project helper or pattern; use platform/standard library; use an existing dependency; write the smallest new code that clearly solves the complete problem. A new dependency or abstraction needs a concrete reason. Prefer a readable few lines to clever compression.
3. Implement the whole agreed change, including affected callers, tests and documentation. Fix a shared root cause rather than patching each symptom. Do not remove independent checks as "duplication" without evidence they are redundant. Avoid unrelated cleanup.
4. For nontrivial behavior, demonstrate a focused test or safe executable check. Use the project's test runner and report the actual results. Keep valid regression tests, trust-boundary validation, error handling, security, accessibility, data-loss protection, hardware safeguards and protocol compatibility. No live-device interaction without explicit authorization.
5. If a deliberately deferred design has a real limit, document the limit and the trigger for reconsidering it in the appropriate project note or code comment, without inventing debt or adding markers to all code. Report what you changed, what you intentionally skipped and any unverified behavior.

Existing toolkit workflows (tdd, diagnosing-bugs, code-review, blast-radius, engineering-principles) remain responsible for their specific verification tasks. No hooks, external scripts, package installs, persistent mode files, telemetry, commits or deployments are implied by invoking this skill.

## Provenance

Adapted from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail/SKILL.md), checked 2026-12-28. MIT license included. The original plugin's persistent lifecycle and auxiliary commands are not imported.

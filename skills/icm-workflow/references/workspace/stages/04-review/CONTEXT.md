# 04 — Review
## Inputs
- RUN/01-scope.md, RUN/02-plan.md, RUN/03-execution.md.
- Actual diff or inspected evidence, relevant final test output and project review rules.
## Process
1. Check acceptance criteria against the real artifact, trace interface compatibility, compare to agreed scope and inspect unintended changes. Use code-review or blast-radius if appropriate and available.
2. Separate confirmed findings from unknowns. Report tests that passed, failed or never ran, and distinguish offline from live verification.
3. Capture durable decisions in the existing project wiki only if authorized. Present any release/deployment as separate decision; no automatic commit/push/deploy.
## Gate
All criteria either supported by evidence or explicitly marked blocked/not tested. No unapproved publication or production action.
## Output
RUN/04-review.md — verdict, criterion/evidence matrix, findings, follow-up, skipped checks and status.

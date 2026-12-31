# 03 — Execute
## Inputs
- RUN/01-scope.md and RUN/02-plan.md; only the relevant source/tests.
## Process
1. Recheck baseline and authorized scope. Do not overwrite unrelated work.
2. If read-only, gather the planned evidence without editing production code. If implementation is authorized, make the smallest complete change, add or update targeted behavioral tests and preserve all boundary checks.
3. Run only the available, approved project checks (including contract checks across affected subprojects when relevant); record exact commands, results and missing dependencies or hardware.
## Gate
Do not claim pass for tests not executed. Stop on unresolved blocking failures; distinguish simulated results from device behavior.
## Output
RUN/03-execution.md — changed paths or read-only observations, actual tests/results, limitations and status.

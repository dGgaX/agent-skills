# 02 — Plan
## Inputs
- RUN/01-scope.md.
- Only affected code, protocol/interface definitions, existing tests and relevant ADRs.
## Process
1. Trace the behavior and compatibility requirements. Use the smallest complete solution (ponytail if invoked). Check affected subproject consumers.
2. Propose a short sequence of independently verifiable steps and exact test commands if known. Identify safe fixtures, regression checks, explicit risks and rollback.
3. For an audit, specify evidence to gather rather than code changes. If a contract or product decision remains unresolved, pause.
## Gate
Each meaningful criterion has a verification path; no assumed approval for external or irreversible actions.
## Output
RUN/02-plan.md — chosen approach, impacted files/contracts, verification matrix and remaining decisions.

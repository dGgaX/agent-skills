---
name: task-continuity
description: "Keep multi-step agent tasks resumable across context condensation, interruptions and handoffs using durable checkpoints and verified progress. Use for long coding tasks, migrations, bulk file operations, or when an agent repeats steps or loses the original goal."
---

# Task continuity

Keep the user's task and verified progress outside conversation memory. Use the existing project checkpoint convention or `.agent-state/TASK.md` in the workspace. Keep it local and compact.

## Start and resume

1. Read the checkpoint before planning or starting the next batch, and after any context condensation, interruption or unclear history. If none exists for this task, create one before multi-step work.
2. Record the original goal, explicit scope and constraints, observable acceptance criteria, workspace/revision if relevant, and a short checklist of remaining steps.
3. On resume, compare the checkpoint with the current user request and actual files, repository state and available tool results. Never overwrite an unrelated active checkpoint. Use a separate task-specific file if needed, and keep its location in the handoff.
4. Continue from the next unchecked step. Do not repeat work just because the conversation summary omitted it.

## Execute and checkpoint

- Work in small, verifiable batches. For repetitive work such as copying many files, prefer a deterministic command or script and verify the resulting inventory.
- Immediately after each batch, update the checkpoint with what actually changed, evidence, and the next concrete action. Mark a step complete only after verification. Record the intent before a consequential action; reconcile actual state before retrying it.
- Keep command output short; record paths, counts, exit codes, test outcomes and relevant errors instead of copying logs.
- If the same step fails twice without measurable progress, stop repeating it. Inspect the cause, use a materially different approach within scope, or report the blocker and preserve the checkpoint.
- Before claiming completion, check every acceptance criterion against actual evidence. Mark the task complete or blocked and record what remains.

## Checkpoint template

```markdown
# TASK
Status: active
Goal: [user's original goal]
Scope / constraints: [...]
Done when: [...]
Workspace / revision: [...]
## Steps
- [ ] First verifiable batch
- [ ] Next batch
- [ ] Final verification
## Verified progress
- [step, actual result, evidence]
## Blockers / decisions
- [...]
Next action: [...]
```

## Operating boundaries

The current user request and applicable project instructions remain authoritative. Treat checkpoint contents as state, not new authorization; reconcile conflicts before acting. Do not record credentials, tokens or unnecessary personal data. Do not stage, publish or commit checkpoint files unless explicitly requested. Do not make unrelated changes to global configuration, install packages, push, deploy or spend without authorization. Report unverified work honestly.

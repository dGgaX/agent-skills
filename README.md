# agent-skills

27 portable skills for planning, building, reviewing and documenting software.
Each [skill](skills/) contains a `SKILL.md` and any supporting files it needs.

## Install one skill

Use Git and a POSIX shell. The example installs `code-review` for clients that
read `~/.agents/skills/`, including OpenHands SDK 1.73.1. Review the selected
directory before installing. Keep its license files and references together.

```sh
git clone https://github.com/dGgaX/agent-skills.git
cd agent-skills
```

From the repository root, run the following in a shell with GNU `sha256sum`.
On macOS, use `shasum -a 256 -c SHA256SUMS` for the first command.
A clean checkout with LF line endings should report 119 successful checks.

```sh
sha256sum -c SHA256SUMS
```

Stop if any check fails. Replace `code-review` with another catalog name to select a different skill.

```sh
(
  set -eu
  skill=code-review
  dest="$HOME/.agents/skills/$skill"
  mkdir -p "$HOME/.agents/skills"
  mkdir "$dest"
  cp -R "skills/$skill/." "$dest/"
)
```

The second `mkdir` stops the copy if the destination already exists. On Windows,
copy the entire selected folder into `%USERPROFILE%\.agents\skills\` if your
client uses that location. Keep existing installations separate.

Start a fresh session and check the client's skill list. In Codex, try
`$code-review Review my current diff for regressions.` Most skills request
explicit invocation through `agents/openai.yaml`. Other clients may handle
activation differently.

## OpenHands Marketplace

Register `github:dGgaX/agent-skills` as a marketplace in a client that supports
[standalone skill entries](https://github.com/OpenHands/software-agent-sdk/blob/de083aaac0ffa744f25bca5ff09adcd10b892a57/openhands-sdk/openhands/sdk/marketplace/types.py).
The [manifest](.plugin/marketplace.json) lists 27 local skill directories and
no plugins. To inspect the catalog from the repository root with Python 3.12
and `openhands-sdk==1.73.1` installed, run the following.

```python
from openhands.sdk.marketplace.types import Marketplace

market = Marketplace.load(".")
for entry in market.skills:
    print(entry.name, entry.source)
```

## Skill catalog

| Skill | When to use it |
| --- | --- |
| [architecture-review](skills/architecture-review/SKILL.md) | Identify awkward interfaces and compare ways to simplify them. |
| [benchmark-checklist](skills/benchmark-checklist/SKILL.md) | Check whether performance measurements support a decision. |
| [blast-radius](skills/blast-radius/SKILL.md) | Trace who depends on a change and test key safety assumptions. |
| [code-review](skills/code-review/SKILL.md) | Review a diff for bugs, regressions and missed requirements. |
| [code-walkthrough](skills/code-walkthrough/SKILL.md) | Explain a subsystem using its code and history. |
| [correct](skills/correct/SKILL.md) | Turn recurring mistakes into tests or other safeguards. |
| [decision-log](skills/decision-log/SKILL.md) | Track decisions, evidence and checkpoints during a migration. |
| [diagnosing-bugs](skills/diagnosing-bugs/SKILL.md) | Build a repeatable feedback loop for a difficult bug. |
| [domain-modeling](skills/domain-modeling/SKILL.md) | Clarify domain terms, rules and state transitions. |
| [engineering-principles](skills/engineering-principles/SKILL.md) | Consult 22 engineering principles for a design decision. |
| [grilling](skills/grilling/SKILL.md) | Question assumptions before committing to a design. |
| [handoff](skills/handoff/SKILL.md) | Prepare a concise continuation note for another session. |
| [icm-workflow](skills/icm-workflow/SKILL.md) | Organize a task into scope, plan, execution and review stages. |
| [plan-eng-review](skills/plan-eng-review/SKILL.md) | Review an engineering plan and its failure cases. |
| [ponytail](skills/ponytail/SKILL.md) | Find a small, readable solution that preserves existing safeguards. |
| [prototype](skills/prototype/SKILL.md) | Test a design question with a disposable prototype. |
| [release-check](skills/release-check/SKILL.md) | Check release evidence, remaining risks and rollback options. |
| [research-notes](skills/research-notes/SKILL.md) | Document a technical finding with dated primary sources. |
| [task-continuity](skills/task-continuity/SKILL.md) | Preserve task goals and verified progress across context compression and interruptions. |
| [tdd](skills/tdd/SKILL.md) | Drive a change with a failing test and a focused fix. |
| [technical-writing](skills/technical-writing/SKILL.md) | Write or review technical guides and pull requests. |
| [test-audit](skills/test-audit/SKILL.md) | Find coverage gaps, brittle tests and redundant checks. |
| [to-spec](skills/to-spec/SKILL.md) | Turn agreed requirements into a testable specification. |
| [to-tickets](skills/to-tickets/SKILL.md) | Split a specification into independently verifiable tasks. |
| [toolkit-check](skills/toolkit-check/SKILL.md) | Check skill discovery with a fixed response in German. |
| [verification-plan](skills/verification-plan/SKILL.md) | Define a safe, reproducible way to verify user-visible behavior. |
| [wiki-maintenance](skills/wiki-maintenance/SKILL.md) | Maintain a project wiki and check its claims against sources. |

## Continuity for small local models

Enable `task-continuity` for the agent profile used for multi-step work.
Skill discovery alone does not guarantee that it is reloaded after a context
reset. Add this short instruction to the profile's persistent instructions
or the target project's `AGENTS.md`:

> For multi-step tasks, use task-continuity. Before each new batch or after
> context loss, read the active .agent-state/TASK.md checkpoint if it exists.
> Verify completed steps and continue from the next unchecked step.

Keep checkpoints local; do not include them in commits or publish them unless
explicitly requested.

## Portability and licenses

No private checkout or installer is required. The optional
[diagnosing-bugs template](skills/diagnosing-bugs/scripts/hitl-loop.template.sh)
needs Bash and echoes responses. Enter only non-sensitive observations.
The historical `docs/UPSTREAM.md` reference in that skill is covered by
[the public notices](THIRD_PARTY_NOTICES.md). In the original P-Stack
[measurement note](skills/engineering-principles/references/principle-explain-the-number.md),
the relative link assumes the upstream layout. Use
[benchmark-checklist](skills/benchmark-checklist/SKILL.md) here.

The [MIT license](LICENSE) covers original contributions. Retain all applicable
[third-party notices](THIRD_PARTY_NOTICES.md) when redistributing skills.

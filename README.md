# development-loop

An agent skill that builds an artifact from a requirements document and delivers
it with evidence, not a claim.

A run freezes the spec (hash-pinned), derives a requirement ledger — a measurable
criterion for every implementable requirement, a recorded proxy and decision item
for one no allowed evidence can check — inventories the given references and
copies what is reusable, builds in serial increments that each close on green
evidence, verifies with independent fresh agents, and finishes on two
consecutive clean gate passes over the same revision. Doc-silent detail is settled
with recorded rulings; a real block becomes a decision item that pauses nothing,
unless the block is itself one of the skill's stop conditions, which halt the run.

A **completed** run ends in one of two completed states — `achieved` or
`complete-with-decision-owed`; a stopped run is not a completed run and is
resumable same-run once its cause is resolved, except the stops with no same-run
resume. The canonical
completion-state rule, the full invocation-outcome
taxonomy and each stop's route are in `SKILL.md` "What this is", "Stop
conditions" and "Workspace"; the closure attempt a recorded gap carries is
defined in `reference/artifact-formats.md`.

It sits between the design phase and `hardening-loop`: the design document says
what and why, this skill builds and proves it, and hardening then hunts for what
is still wrong.

## What a run produces

| Output | Purpose |
|---|---|
| The artifact | Built to the doc, repo-ready, not initialized, not pushed |
| A requirement ledger | Every requirement with its terminal state or recorded removal, its criterion or recorded proxy, and its rulings; plus the plan, manifest, task log, increments record, Build delegation records and target conflict inventory — the full ledger section set is in `reference/artifact-formats.md` |
| A handoff baseline | The frozen commit id in a version-controlled target, or the manifest identifier computed from the hash manifest in a target without version control, that pins the delivered revision |
| A traceability matrix | Requirement to evidence, auditable without rereading the code |
| A reuse inventory | Reference and existing-artifact candidates, disposition, source, what was taken and what changed, with provenance and license; the consistency checklist; and the dependency table with its selection-criteria cells — all in `reference/artifact-formats.md` |
| A ruling ledger | Every decision the run made on its own authority, with cost if wrong — the `Rulings` section of `ledger.md`, not a separate file |
| A decision queue | The questions only the user can answer, with recommendations |
| A findings file | Known defects with their closure state — the residue the run carried, seeding `hardening-loop`'s findings-driven mode |
| A run report | Goal, capability declaration, evidence index, gate record, handoff |

The run's own artifacts live in a workspace (`.development-loop/`) outside the
artifact. When the default path would overlap the artifact root, the deterministic
temp candidate under the system temp directory is used; when neither candidate is
placeable outside the artifact root, the run does not start (the declaration stop
— a pre-run ask that opens no workspace, ledger, report or guard claim and writes
no archive). `SKILL.md`
"Workspace" defines the placement and containment rules, both candidates, the
prior-run containment rule, the declaration stop, the workspace-level refusal
and the target guard. The artifact is built to the doc: what the doc requires,
the tests and runner the process requires, and the repo-ready skeleton, with
existing files left in place and removed or replaced only under the target
conflict inventory's recorded dispositions (`SKILL.md` "Process" and
"Constraints of the target").

## When to use

- build an artifact to a written requirements or design document;
- bring an existing artifact to a documented target state;
- produce the initial full version that a hardening pass will then attack.

Not for a single small change or bug fix (refused at intake, before a spec is
required), a spike, a docs-only deliverable, or verify-and-fix work — that last
one is `hardening-loop`. A Markdown-only skill or plugin is not docs-only and
stays in scope. `SKILL.md` "When to use" defines each refusal, the size judgment
and the docs-only boundary.

## Usage

Invoke the skill by name when the task is to build to a document — the
harness's skill tool (for example `skill(development-loop)`) or its equivalent;
it also loads where the session matches it to the request.

The run takes a declaration of six fields: `target=` and `spec=` are required,
and `refs=`, `branch=`, `constraints=` and `skills=` default to none. `target=`
is the artifact's directory or path, and one run builds one artifact — several
artifacts mean several runs. `spec=` takes one path, several comma-separated
paths or a directory of top-level Markdown documents, and every supplied
document is frozen together. `refs=` takes one or several read-only references.
`branch=` names the work branch when the target is already in a repository, and,
in a repository, with no `branch=` the run generates and records one; outside a
repository the header records `none` and the run lands change-sets with a hash
manifest. `constraints=` carries one
or several limits into the plan and the production verification, and `skills=`
names extra skills to invoke. The run normalizes the declaration and reads it
back before Phase 0 work begins; `SKILL.md` "Target declaration", "Reference
forms", "Input forms", "Workspace" and "Stop conditions" cover each field's full
rules, the reference forms, the read-back, the declaration validation and its
in-scope-and-not-too-small gating, the `refs=` overlap checks and the
declaration stop.

Canonical assignment strings — the declaration arguments the skill invocation
carries, not a shell command:

```text
development-loop target=word-count spec=docs/word-count-design.md
development-loop target=auth spec=docs/auth.md refs=refs/,samples/ branch=feature/auth
```

The remaining canonical and prose examples, and the prose-to-declaration
resolutions, are in `SKILL.md` "Invocation examples".

## Structure

The skill is `SKILL.md` plus its reference files and one worked example.
`SKILL.md` "Reference" is the canonical package map — one row per reference and
example file with that file's descriptor — and the table below points to it
rather than maintaining a second descriptor set.

| Path | Contents |
|---|---|
| `SKILL.md` | The process: declaration, phases, roles, gate, stop conditions |
| `reference/`, `examples/worked-run.md` | See `SKILL.md` "Reference" for the canonical one-row-per-file map of the reference and example files and each file's descriptor |

## License

MIT. See `LICENSE`.

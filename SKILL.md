---
name: development-loop
description: Use when an artifact - a tool, service, feature, skill, plugin, module, app or library - must be built to completion from a requirements or design document, with independent evidence that every requirement is implemented, parked with a decision item, or removed under a recorded requirement-removal ruling. Not for a single small change or bug fix, a spike, a docs-only deliverable (plain documentation with no behavior to validate and no host to exercise; a Markdown-only skill or plugin is not docs-only and stays in scope), or hardening an existing artifact, which belongs to hardening-loop.
whenToUse: Any request to develop, implement or build to a written spec - including the initial full version of a new artifact and an existing artifact brought to a documented target state - with independent evidence that every requirement is implemented, parked with a decision item, or removed under a recorded requirement-removal ruling. Not for a single small change or bug fix (one edit, a crash fix), an exploratory prototype, a docs-only deliverable (plain documentation, not a Markdown-only skill or plugin), or adversarial hardening, which belongs to hardening-loop.
---

# Development Loop

## What this is

A build-from-document loop that delivers an artifact with evidence rather than a
claim. A run:

- freezes one or more requirements documents as the **spec**, hash-pinned;
- derives a **requirement ledger** with a measurable acceptance criterion for
  every implementable requirement, and a recorded proxy with a decision item for
  a requirement no allowed evidence can check;
- inventories the given **references** and, for an existing artifact, its files —
  one more source to reuse or replace — and copies what is reusable;
- builds in **serial increments**, each closing on green evidence;
- verifies with **independent roles** and repeats until **two consecutive full
  passes are clean**;
- hands off the handoff baseline, a traceability matrix, a ruling ledger, a
  decision queue and a findings file.

The loop is the point. Every closable defect from a check returns to the build
step, and the check runs again; a decision item is recorded and its blocked
requirements are parked outside the pass without a build increment, and an
unrepairable process failure stops the run. A run that stopped because the operator
stopped looking is not a completed run.

Table: the run's **invocation outcomes** — the canonical taxonomy of what an
invocation produces, not only of the run's end states. Only Completed and Stopped
are run end states; every other row is a non-run outcome.

| Outcome | What produces it | Record opened | Goal close | Run-state status |
|---|---|---|---|---|
| Completed — `achieved` | the gate closed and nothing is parked and no run-material decision item is open | the run's ledger, report and handoff artifacts; the report says `achieved` | `achieved` | a completed run |
| Completed — `complete-with-decision-owed` | the gate closed and a real block left requirements parked, or an open run-material decision item (the P8 production gap) is carried | the same run records; the report says `complete-with-decision-owed` | `complete-with-decision-owed` | a completed run |
| Stopped | a stop condition halted the run; it takes the route "Stop conditions" states for its condition, as "Stop conditions" and "Workspace" define — the same-target resume once its cause is resolved for a resumable stop, and for a stop with no same-run resume the explicit recorded abandonment or the user's changed-spec supersession followed by a fresh run, which may be a same-target fresh run. The stops "Stop conditions" classifies as having no same-run resume are never resumed as the same run, and none has a same-target same-spec resume. In every case the run record stays recoverable. | the run record; report §16 records the stop condition and everything a resume needs — or, where no same-run resume exists, that fact and the abandonment/supersession route | left open (paused where the primitive supports it) — whether or not the stop has a same-run resume — or, where the arming was refused for a prior single open goal, its arming-limitation close (Prelude step 1) in place of `left open` / `paused`, never a close of the prior goal; an explicit recorded abandonment or supersession closes it `abandoned` / `superseded` — or the primitive's nearest non-success state, with the limitation recorded — before a fresh run opens its ledger, and it is never closed `achieved` or `complete-with-decision-owed` | a stopped run state, not a completed one |
| Refused or redirected | Phase 0's intake verdict (`refused-too-small`, `refused-out-of-scope` or `redirected`) | the ledger header and the intake verdict field only, as Phase 0's intake verdict defines; no report and no handoff | `not started`, or the primitive's nearest non-success close with the limitation recorded; `not started` is a record state, never a run state | not a run state and not a stopped run: it never starts, assembles no handoff, and leaves no open or paused goal it armed — or, where its arming was refused for a prior single open goal, its arming-limitation close (Prelude step 1) is the recorded close, and the prior goal is left untouched, never closed |
| Declaration stop | a declaration that cannot be resolved before work starts, as "Stop conditions" defines | none: a **pre-run ask**, not a run and not a stopped run | `not started`, or its arming-limitation close (Prelude step 1) where the arming was refused for a still-open prior goal — never a close of the prior goal | not a run state |
| Guard failure that leaves liveness unestablished, or uncreatable workspace | a guard failure that leaves the workspace's liveness unestablished, or a workspace that cannot be created, or an existing one that cannot be opened for writing, as "Workspace" and Phase 0's pre-ledger stop record define | no record at all, as "Workspace" and Phase 0 define | `not started`, or its arming-limitation close (Prelude step 1) where the arming was refused for a still-open prior goal — never a close of the prior goal | the same class of pre-record failure, not a run state |
| Workspace-level refusal | a second invocation that is neither the same-target resume path nor a fresh run that the explicit abandonment or supersession of a prior run that is not live permits, while an `active` or `stopped` prior run exists, whether found in either working-directory workspace candidate or recorded by the target guard | no new ledger and no run artifact; "Workspace" defines the named run, its recorded working directory and workspace, its run state and resume path | as "Workspace" defines: `not started` with the named prior run as the close reason | a separate refusal outcome, not an intake verdict |
| Resume declaration refusal | a same-target resume invocation that, once its initial version-control state is recorded, supplies a `branch=` differing from the work branch the ledger header records, or that supplies a `refs=`, `constraints=` or `skills=` value the recorded declaration does not carry and does not take that field's recorded outside-pass route, or that supplies a `refs=` path that route's placement validation rejects under "Reference forms", as "Workspace" defines | none: no new ledger and no run artifact; the refusal announcement names the prior run, its recorded working directory, its workspace path, its resume path and the conflicting or unrouted field, and the prior run's record is untouched | `not started` with the refusal as the close reason — or its arming-limitation close (Prelude step 1) where the prelude's arming was refused for the prior run's still-open goal; the prior run's goal is never closed or touched | a separate refusal outcome, not an intake verdict and not a run state; the prior run keeps its recorded state, declaration and resume path |

Both completed states are complete runs; the report says which. The state is fixed
by parked requirements and by open run-material decision items: a completed run may
carry answered decision items and recorded gaps in either state, but an open
decision item is never a recorded gap — a requirement-level one carries its blocked
requirements, leaves them parked, and therefore makes the run
`complete-with-decision-owed`; a run-material one parks no requirement, records
`none (run-material P8)` in its blocked-requirements field instead, and also makes
the run `complete-with-decision-owed`. Neither can be `achieved` while it is open;
a recorded gap is defined under "Rulings and decision items" and does not affect
the completion state.

**A new artifact with every requirement parked at intake reaches neither
completed state**, and the second gate pass failing for that same reason takes the
repeated-check stop instead of completing the run. **An acceptance answer does not
resolve that stop:** it owes no build, so the run is never completed
`complete-with-decision-owed` while the artifact is unbuilt. "Stop conditions" and
`reference/check-dimensions.md` P8 state that stop in full — the stop record, the
answer that alone resumes it, and the forward route an acceptance answer leaves.

**The interrupted `active` run is the taxonomy's resumable condition, not an end
state.** An interruption is not a stop: it writes no stop record, leaves the
run's marker `active` with its holding session ended, and keeps the goal open.
Only the recorded same-target resume takeover, or an explicit recorded
abandonment or supersession, proceeds; it is never treated as stopped, as
completed or as a live run. The interruption alone never opens a fresh run; the
explicit recorded abandonment or the user's changed-spec supersession does.
"Workspace" defines the fresh-run rule, the resume path, the liveness check and
the refusal a second invocation takes while the run is live.

## Reading path

Read "Run structure" first — it gives the phase chain. This section says what to have read at
each boundary: load a row's material when you reach that boundary (when the skill is loaded in
parts, load it then), before acting within it. It is a navigation aid, not a rule: the sections
and files it names are the rule, and it never restates, narrows, replaces or overrides them —
where it and a section appear to differ, the section governs. It adds no check, no record and
no verdict; the gate remains the one Phase 4 defines. It does not list every rule you will
meet: a section's own direction to another section or file applies even where a row does not
repeat it, and sections outside the table are read when their subject arises.

| Boundary | Have read before acting |
|---|---|
| Claiming the target guard (Prelude) | "Target declaration", "Reference forms", "Input forms", "Core principles", "Workspace", "Prelude — before Phase 0 work", "Stop conditions"; `reference/capabilities.md` "Phase 0 probe sequence" |
| Phase 0 — Intake | "Phase 0 — Intake", "Requirements, evidence and rank", "Rulings and decision items"; all of `reference/capabilities.md`; `reference/artifact-formats.md` `ledger.md` (`Header`, `Manifest`, `Requirement table`, `Rulings`), `decisions.md`, `reuse.md`, `traceability.md` |
| Phase 1 — Plan | "Phase 1 — Plan"; `reference/artifact-formats.md` `ledger.md` (`Plan`, `Increments`) |
| Phase 2 — Build | "Phase 2 — Build (per increment, serial by default)"; `reference/artifact-formats.md` `ledger.md` (`Increments`, `Task log`, `Build delegation records`, `Target conflict inventory`) and `evidence/`; `reference/check-dimensions.md` P10 and C5 |
| Phase 3 — Increment check | "Phase 3 — Increment check (per increment)"; `reference/check-dimensions.md` "Prove" and "Check"; `reference/artifact-formats.md` `evidence/` (its `Pass record`) |
| Phase 4 — Gate pass | "Phase 4 — Gate pass (two consecutive clean passes)"; `reference/check-dimensions.md` in full ("Prove" P1–P10, "Check" C1–C12, "Clean, then clean again"); `reference/artifact-formats.md` `evidence/`; "Workspace" (the counted window and between-pass rules) |
| Phase 5 — Handoff | "Phase 5 — Handoff"; `reference/report-template.md` §1–§17; `reference/artifact-formats.md` `report.md` and `ledger.md` (`Manifest`); `reference/check-dimensions.md` C10, C12 and "Clean, then clean again"; "Workspace" (the run-close order) |
| Any stop or refusal | "Stop conditions" in full — the stop's own bullet and the route it states; "Workspace" for the record, archive and resume rules |
| Delegating to a role | "Roles and independence"; `reference/capabilities.md` "Rules that follow from detection" |

## When to use

- `build <artifact> to <doc>`, `implement the initial full version`
- a new artifact described by a requirements document
- an existing artifact brought to a documented target state
- a repo-ready deliverable that must be handed to a review or hardening pass

Do not use it for:

- **a single small change or bug fix** — refuse; the ledger, roles and two passes
  cost more than the change. An in-kind request whose too-small size is evident —
  one edit, a crash fix, a single small change — is `refused-too-small`
  before a spec is required; Phase 0's intake verdict defines the size judgment
  (the request's own reading, and the supplied documents' scope for an
  existing-artifact change the request does not settle), its reason values and the
  refusal record;
- **hardening or verify-and-fix work** — that is `hardening-loop`; `redirected`
  there, or `refused-out-of-scope` where no named destination claims it;
- **an exploratory spike or prototype** — no doc, no evidence burden;
  `refused-out-of-scope` by its kind, whether or not a spec is supplied;
- **a docs-only deliverable** — plain documentation with no behavior to validate
  and no host to exercise: `refused-out-of-scope` by its kind, whether or not a
  spec is supplied. A Markdown-only skill or plugin is **not** docs-only: it has
  behavior and a host to exercise (or the P8 named-constraint route where that
  host is genuinely absent), stays in scope, and passes its run on C1's
  non-executable route (`reference/check-dimensions.md`), as
  "References versus dependencies" states;
- **a target with no requirements document** — stop and require one: for an
  in-scope development request that is not refused as too small this is the
  pre-verdict stop `stopped-no-spec` Phase 0 records, and a kind-based refusal or
  redirect, or an evidently too-small refusal, comes first.

Phase 0's intake verdict is the canonical definition of the four intake verdicts
(`accepted`, `refused-too-small`, `refused-out-of-scope`, `redirected`), the
kind-and-size precedence (kind first), the no-document-read rule and the
refusal/redirect record — the ledger header and intake verdict field, its only
fixed location. This list gives the request kinds only; every refusal or redirect
it names is judged and recorded as Phase 0 defines it, and "What this is" defines
the run states, the separate workspace-level refusal and the declaration stop. A
request out of scope by its kind, or an in-kind request refused as too small, is
refused or redirected, never started, before a spec is required, before any
missing declaration field is asked for, before any `branch=` or file-target/`spec=`
contradiction is taken and before any `refs=` overlap declaration
stop is taken — kind first: the missing-field ask, the `branch=` contradiction,
the file-target/`spec=` contradiction and the `refs=` overlap checks
are gated by the kind-and-size judgment, while the workspace/artifact
containment check is the one ungated declaration check that precedes the intake
verdict, because a refusal record still needs a placeable workspace; the
target-guard/prior-run check is a separate ungated pre-Phase-0 check — not a
declaration check — whose refusal outcome is the workspace-level refusal
"Workspace" defines, and neither check is gated by the kind-and-size judgment;
"Prelude" states each check's gating and each ungated check's outcome.

## Target declaration

Fill this in before Phase 0 for a request that is in scope and not refused as
too small; an out-of-scope or evidently too-small request is refused or
redirected first, as Phase 0's intake verdict defines. Anything the invocation
neither states nor implies takes its default.

| Field | Canonical key | Required | Default |
|---|---|---|---|
| target | `target=` | yes | — |
| spec | `spec=` | yes — one or more documents | — |
| references | `refs=` | no | none |
| branch | `branch=` | no | none; in an existing repo, a work branch created or checked out at intake |
| constraints | `constraints=` | no | none |
| extra skills | `skills=` | no | none |

`target` is the artifact's directory or path. The repository's VCS metadata — a
`.git` directory or file and everything under it — is outside the artifact's
content for either target form: it takes no Manifest row, is no reuse candidate,
is no conflict-inventory row and is no artifact file, so every enumeration of the
artifact's files reads the same scope. When `target=` names a file, the file's
containing directory is the **artifact root** for the repo-ready skeleton, C5 and
the workspace boundary, and is recorded as the artifact root in the ledger
header; the artifact's recorded file scope is then the target file, the four
repo-ready skeleton files at the artifact root (`README.md`, `LICENSE`,
`.gitignore`, `.gitattributes`) and — when third-party attribution requires one
(C3) — the `NOTICE` attribution artifact file (not a skeleton file). No other file of the containing directory is in that
scope, and the manifest covers exactly it; a file of the containing directory
outside that set is never silently in scope. Where the run has a code-producing
task, a file target's mandatory runnable test entry point and its durable tests
live inside that recorded scope — an embedded test mode in the target file, for
example, identified in the plan as a recorded region by a marker or section so
the test unit is that region and the rest of the file stays the implementer's;
a no-code file target takes C1's non-executable route
(`reference/check-dimensions.md`) and needs no runner, and the mandatory-runner
rule for a code-producing task is unchanged, as "Process" states. A doc that
requires artifact files outside that set, or whose required code cannot be
checked from inside the scope so that a separate runner or test file would be
needed, cannot use a file target: the file target is invalid for this spec and
the run takes the **file-target stop** under "Stop conditions", whose canonical
definition states the stop record, the no-widening rule and the resume route. The stop is a
post-start stop, taken by Phase 0's file-target validation after the run ledger
is open and the spec set frozen; the declaration stop's no-record and no-resume
rules do not apply. Every other statement of the file-target rule in this skill
binds to this definition and to that stop; a restatement never widens the
recorded scope, never relaxes the stop and never adds a file to the scope.
**A file target whose target file is itself one of the supplied spec documents
is an invocation contradiction, not a valid declaration.** The target file is
the artifact the run would build, and a supplied spec document in the recorded
scope is a read-only input the run never adapts, replaces or removes (below), so
the run could neither build the file nor legally touch it. That declaration is
the **declaration stop** "Stop conditions" defines, taken by the prelude's
declaration validation before any workspace, ledger, report or target-guard
claim, and the file-target stop's post-start route does not apply to it. The ask
names the target file and the supplied spec document and requires a directory
target or a spec outside the target; the target file is never exempted from the
read-only rule and the run never edits it.
**One artifact per run**: `target=` names that one artifact; several artifacts
mean several runs.

`spec` takes one path, several comma-separated paths, or a directory. A directory
supplies every Markdown document (`*.md`) at its top level, and nothing else;
nested documents are supplied by naming them explicitly. A directory that selects
no document is not a spec and is a non-qualifying selection: among several
`spec=` paths, a set that also supplies a qualifying document takes the
spec-documents probe stop (name the qualifying documents explicitly, or remove
the empty path); a set as a whole with no qualifying document — a single `spec=`
directory that selects none included — is the `stopped-no-spec` pre-verdict stop.
That no-qualifying set, and a request out of scope by its kind or
refused as too small, follow Phase 0's intake verdict — the `stopped-no-spec`
pre-verdict stop and the kind-and-size precedence, as that verdict and "Stop
conditions" define. The selected file
list is
recorded in
the ledger header, and every supplied document is frozen together and merged into
one ledger. A conflict between two supplied documents follows the ruling/block
rule: record a ruling when one can settle it; otherwise, if the real-block test
is met, it is a decision item; if the supplied documents are logically
contradictory in a way neither a ruling nor a user decision can settle, the
spec-contradiction stop condition applies. All three outcomes stay reachable: a
ruling settles what it can, a real block is a decision item, and the stop is
reserved for a contradiction nothing can settle.

**A supplied spec document that lies inside `target=`'s recorded scope is a
read-only input.** It is never an existing-artifact reuse candidate and never a
target conflict inventory row: the run never adapts, replaces or removes it,
whatever its content, and the reuse inventory and the target conflict inventory
each leave it out — for a directory target, every other file of the artifact's
tree under `target=` still takes its reuse row, as Phase 0 requires. **A supplied
spec document whose path is one of the four artifact-root skeleton files is that
skeleton file:** it is never created over, completed or replaced — the
conflict-inventory replacement route Phase 0's skeleton rule states does not
apply to it — and C5 judges it as it stands, with no exemption from C5. It stays
inside the artifact tree the freeze checks and the Manifest map covers, so the
artifact-scope and Manifest rules apply to it unchanged. A change to it is always
the **mid-run spec-change stop**, never the external-change stop, even though it
is also a change to the artifact tree: **C6's spec-immutability rule governs**
that classification and the artifact-tree change rules do not displace it, as
`reference/check-dimensions.md` C6 states. A pending change to it in the initial
dirty tree is resolved only by the commit route that preserves its frozen
content — never by the run-applied stash or by a revert or deletion — as Phase
0's initial-state step and the dirty-tree stop define. **The
file-target/spec-document case is the invocation contradiction stated under
`target` above and takes the declaration stop.**

`refs` takes one reference or several comma-separated references, each in an
accepted form (as "Reference forms" defines), and is read-only. `branch` names
where work lands when the target is already under
version control; it is created at intake from the recorded starting revision or,
when a supplied `branch=` already exists, checked out and its head compared with
the starting revision the invocation otherwise implies before the starting
revision and the clean state are recorded and before any dirty-tree resolution:
the starting revision and the clean
state are recorded from that head only when the two match (where a dirty-tree
resolution is also pending, that resolution governs the starting revision, as
Phase 0's both-stops rule states), and a different head is
the branch-base stop "Stop conditions" defines, never a silent adoption of either
base, as Phase 0 states. A supplied `branch=` on a target that lies
outside a work tree is a declaration contradiction for a request the step-2
kind-and-size judgment leaves in scope and not too small: the prelude's read-only
version-control check establishes it before any guard claim or workspace
resolution, and the ask names it as the declaration stop "Stop conditions"
defines. `constraints` takes one limit or several comma-separated limits, and
records access, environment,
time or tooling
limits; every recorded constraint is carried into the plan — marking the task or
check it bounds, if any, whether it bounds only the production verification, or,
where it bounds neither, the run-level marking a limit that bounds no task, check
or production run carries (a time limit, for example) — and into the production
verification, and the report records where each one was applied — §8 carries the
production-bounding limits from the final pass's own P8 record and the task- or
check-bounding and run-level limits from the Plan section's recorded markings, a
durable-record mirror and not a new pass claim, as
`reference/report-template.md` §8 defines; C12 audits the plan's constraint
markings and the pass's own production-verification record. `skills` takes one
skill name or several comma-separated skill names, and
names additional skills to invoke; every named skill is mapped to the step it
serves and invoked there. A skip is recorded as an explicit, non-compliant
deviation with its reason and carried as a process-compliance finding, as the
no-skip rule in `reference/capabilities.md` requires; a recorded skip does not
make the step compliant — a framework skill whose step this run does
not have is recorded as `no step in this run`, not as a skip, as the no-step
rule in `reference/capabilities.md` states — and C12
audits every entry.

### Reference forms

Every reference is read-only, whatever its form. Each form is frozen at intake by
the method it allows:

| Reference form | Freeze method |
|---|---|
| Local file or directory | SHA-256 per file, or a tree manifest |
| Git repository or clone | The revision, plus per-file hashes for what is read |
| URL or remote page | Captured content, its hash and the retrieval time; content that cannot be captured is an external dependency |
| Running service or hosted API | External dependency; the interface is captured |
| Installed or licensed binary | External dependency; version and identity recorded |
| Data sample or export | SHA-256, plus a schema or row-count manifest |

A reference that cannot be copied — a running service, a hosted API, a licensed
binary, an uncapturable remote page — is **declared an external dependency**: its
interface is reproduced in the deliverable, a stand-in is used under test, and the
dependency is recorded with its reason in the dependency table. A capturable
reference is copied only through the reuse rule; the artifact never links,
invokes, imports or reads the supplied reference path at runtime.

**An unusable supplied reference is recorded, never silently dropped.** A
reference no form can read or freeze — a missing, mistyped or unreadable `refs=`
path, an empty or unusable directory, an inaccessible repository or clone — takes
no freeze and is never read ad hoc, and it is none for the run's evidence; the
usable ones remain evidence. It is never none for the record: it keeps its one row
in the ledger header's `Reference manifest` and its one row in `reuse.md`'s
inventory, as `reference/artifact-formats.md` defines each — the reference as
supplied, the defined no-form, no-freeze value `none (unusable — <reason>)` naming
the failed read, and the inventory row's `ignore` disposition with that same
reason. The record is owed whether the capability probe's References row is
`present` (at least one other supplied reference is usable) or inconclusive (none
is), so no supplied reference disappears from the record set while the row reads
`present`.

**A supplied reference never lies inside or encloses the artifact, the run's own
workspace, the recorded prior-run archive or the target guard.** Every resolved local `refs=` path — a local file or
directory, a git clone or work tree, a data sample or export — must lie outside
the artifact's recorded scope (for a directory target, the target tree; for a
file target, the recorded file scope the Target declaration defines) and outside
every workspace path and the target-guard path: both workspace candidates, the
run's actual workspace, and the recorded prior-run archive path. The run's
actual workspace is the candidate this invocation resolves, except on a
same-target resume or a takeover, where it is the workspace path the target
guard records for the run being resumed or taken over — on a cross-directory
resume, a path that is neither of this working directory's candidates. The
recorded prior-run archive path is `<prior-run-workspace>/archive/<prior-run-id>/`,
resolved from the prior run's recorded workspace and run id where this
invocation archives a prior run into it, or — on a resume — the archive path the
resumed ledger's header records; where neither exists, there is no
archive record to compare. Both are in this comparison for the same reason they
are in its headline: the run writes its ledger, report, marker and evidence into
its actual workspace — the guard-recorded one on a cross-directory resume — and
moves a prior run's fixed files and `evidence/` into the archive path, and
neither location is named by this working directory's candidates. Resolve each
of those records to its lexical absolute path and its real absolute path — the
target tree's root for a directory target, each file of the recorded file scope
for a file target, both candidates, the actual workspace, the archive path and
the guard path before the guard claim — and
each supplied path to its lexical absolute path and, where it exists, its real
path (a path that does not exist is resolved through its nearest existing
ancestor). **Overlap here is symmetric**: a supplied path's lexical or real form
is equal to, contains or is contained in a record's lexical or real form, in
either direction and in any combination of the two forms. A supplied path whose
lexical or real forms overlap any lexical or real form of any of those records is
an **invalid declaration**, not a reference. For a file target, the artifact root's
`NOTICE` path is treated as inside the recorded scope for this overlap check
only — the run may create it under C3 — so a `refs=` path at that path is the
same invalid declaration and takes the same ask; that treatment never adds
`NOTICE` to the recorded scope, whose membership stays conditional on C3.

Both `refs=` overlap checks — the artifact's recorded-scope overlap and the
workspace, prior-run archive and guard overlap ("The two scopes and their asks"
below) — are the declaration stop "Stop conditions" defines only for a request
the step-2 kind-and-size judgment leaves in scope and not too small: an
out-of-scope or too-small request is refused or redirected before any declaration
ask and never has its `refs=` validated. Both are taken by the prelude before
the target-guard claim and before Phase 0, so they open no workspace, ledger,
report, guard claim or run artifact. A reference a resume's declaration adds
mid-run is validated against this same complete record set — the artifact's
recorded scope, both workspace candidates, the run's actual workspace, the
recorded prior-run archive path and the target guard — and this same symmetric
overlap test before it is frozen; because the run has already started,
its rejection is the **resume declaration refusal** "Workspace" defines, never
this declaration stop, and the added path is never frozen, recorded or read as
reference substance.

**Which rule governs a refused invocation.** The placement and read-only rules
govern a run's **use of references**; a refused or redirected intake is not a run,
and it makes no such use: as the gating above states, it never validates, reads or
copies a supplied path. Where such an invocation's unvalidated `refs=` names the
workspace path, the workspace rules govern what it writes there — its
fixed refusal record, the ledger header and the intake verdict field "Phase 0"
defines, written at the workspace "Workspace" requires — and the supplied path is
not reference substance, because the declaration was never validated and no
supplied reference was resolved, read or copied. Nothing here relaxes the read-only or placement rule
for a run's references; the overlap check's gating is the one the paragraph
above states, unchanged.

**The two scopes and their asks.** For the artifact's recorded scope, the ask
names that scope and the overlapping path and requires one of two resolutions:
supply a reference path that neither lies inside the artifact's recorded scope
nor contains it — disjoint from it in both directions, over lexical and real
forms — or remove the
path from `refs=` so the file is governed as an existing artifact file by the
target conflict inventory and the existing-artifact rules — except that where
the path is one of the supplied spec documents inside `target=`, which "Target
declaration" makes a read-only input, that read-only rule governs it instead: it
takes neither a target conflict inventory row nor a reuse row, is never adapted,
replaced or removed, and the existing-artifact route does not apply to it — and
it is then never treated as a reference; the scope is never widened to
accommodate it, the path is never copied as reference substance, and C1's
refs-absent route is never relaxed for it. For a workspace path or the target guard — either workspace
candidate, the run's actual workspace, a recorded prior-run archive path, or the
guard path — the ask names that record and the overlapping path and requires one
of two resolutions: supply a reference path that neither lies inside any record
the ask names nor contains one — disjoint from each in both directions, over
lexical and real forms — or remove the
path from `refs=` so it is not a reference at all. Neither workspace candidate,
the actual workspace, the archive path nor the
guard path is moved or widened to accommodate one, and the read-only rule stands:
the run writes its own active-run marker, ledger, report and evidence into the
workspace — on a cross-directory resume, into the guard-recorded workspace, never
into one this working directory would resolve — and archives a prior run's fixed
files and `evidence/` under `archive/<prior-run-id>/`, so no reference is ever
taken from either location, and the guard record is never a reference.

### Input forms

Two equivalent forms:

- **canonical assignments** — `target=... spec=... refs=...`.
- **a prompt** — prose that names what to build and from which document.

Normalize either into the table above before Phase 0. From prose, fill what the
request implies, leave the rest to defaults, and **read the resolved declaration
back** before any phase work. The read-back lists every field with its value and
whether it was stated, defaulted or inferred.

Missing required fields are asked for only once the request is in scope and not
evidently too small — as Phase 0's intake verdict defines the kind-and-size
precedence; a kind refusal or redirect, or an in-kind too-small refusal, comes
first — and a missing `target=` is asked for
only of an in-scope request and is never converted into a kind refusal. An
invocation that contradicts itself — for example `branch=` on a non-repository
target, or a file target whose target file is one of the supplied spec documents
— is resolved before work starts; the prelude's read-only version-control check
establishes the `branch=` case, and its target-and-spec path resolution the
file-target case, before the target guard is claimed. A real
contradiction, or a missing required field other than `spec=`, is the declaration
stop "Stop conditions" defines, a pre-run ask that opens no run. A spec set that
selects no qualifying document takes one of the two spec stops Phase 0 and "Stop
conditions" define: a set with no qualifying document — including a single
supplied document that states no obligations — is the `stopped-no-spec`
pre-verdict stop for an in-scope request that is not refused as too small, and a
set that mixes a qualifying document with a non-qualifying one — a `spec=` path
whose directory selects no document is such a non-qualifying selection — takes
the spec-documents probe stop `reference/capabilities.md` defines. Neither is a spec
contradiction, and the run never guesses a spec.

The prelude in "Process" announces the skill and the resolved declaration, then
Phase 0 begins.

## Core principles

1. **The frozen spec is the source of truth.** The run never edits it. Anything
   the doc does not decide is settled by a ruling unless the real-block test is
   met: a wrong guess would change what gets built, would contradict the doc, or
   would need authority the run does not hold; where the test is met the matter
   is a real block. For a doc open question the analyst cannot
   settle, the requirement-row test in "Requirements, evidence and rank" governs
   whether it is a real block: a question that changes no requirement row is a
   recorded gap, not a real block, even where its answer needs authority the run
   does not hold, and the authority limb does not by itself make it a decision
   item. A real block that is not a stop condition
   becomes a decision item; a stop condition halts the run under "Stop
   conditions". Where the real-block test is not met, the recorded ruling settles
   the matter and the run proceeds.
2. **Record over recollection.** Every decision, criterion, evidence pointer and
   state lives in the workspace ledger, not in the conversation.
3. **Evidence over assertion.** Every **implemented** requirement closes on
   captured evidence: a test run, a command and its output, a walkthrough
   transcript, a visual capture, a static check, or a recorded human sign-off. A
   written argument alone never closes a requirement; a requirement no allowed
   evidence can check is recorded unverifiable and parked with its decision item
   (or parked behind its real block), never marked implemented on an argument, and
   a parked row closes on its decision item, not on implementation evidence.
4. **The reference boundary is real.** Given references are read-only sources,
   reused by copying. No linking them, no invoking them at runtime, no "see
   reference X".
5. **No silent drop.** A requirement is *implemented with evidence* or *parked
   with a decision item* — or, where a doc open question's recorded answer removes
   it, removed under the recorded **requirement-removal ruling** that archives the
   row; that recorded removal is not a *dropped* requirement, which is an
   unrecorded removal and nothing else. There is no third **terminal** state — a
   `pending` row
   is pre-terminal and is judged only when it comes into a check's scope — and no
   requirement leaves the ledger unaccounted for: a removed row is accounted for
   by its recorded ruling, and a removal without one is a silent drop.
6. **Independence.** Verification is never done by the implementer, and every
   check and pass is staffed by fresh agents.
7. **Serial by default.** Increments are strictly sequential: one increment at a
   time, and no work parallelizes across them. Within an increment, work is
   serial by default; parallel work is allowed only with provably disjoint write
   scopes, with the evidence for that disjointness recorded, and never across
   increments. No write to the artifact, the spec, the ledger or another run
   material overlaps a verification; a pass writes only its declared pass-scoped
   outputs, and nothing else writes while it runs.
8. **The gate is falsifiable.** Two consecutive clean full passes over the same
   revision, with nothing written between them, complete the initial full
   version.
9. **No leftovers, no leaks.** Scratch is removed; nothing private or sensitive
   is emitted, with the one narrow exception "Hygiene" defines — the
   signer-identity field of the recorded human sign-off — and no other exception.

## Requirements, evidence and rank

Every obligation the spec states becomes a ledger entry, wherever the spec
states it: goals and non-goals, use cases, functional and non-functional
requirements, behavior and boundaries, constraints and assumptions, applicable
standards, and privacy or safety obligations. **Do not assume the
design-document-principles structure** — a spec may be a canonical design doc, a
README, an issue that states obligations, or an older template. Locate each
obligation and record its source path, heading and position; the canonical
16-section shape is handled when present, never required. The requirement analyst
builds these rows at intake; **P1's spec-completeness rule** in
`reference/check-dimensions.md` has the verifier reconcile the ledger's row set
against the frozen spec at every pass, so an obligation the analyst omits fails
P1 instead of passing unseen — and the omission is never recorded as a decision
item, a recorded gap or a known residue.

- Goals are covered by the requirements beneath them; non-goals are checked as
  absence. Both appear as ledger rows whose evidence-type cell carries the marker
  `coverage` (goal) or `absence` (non-goal) — the two marker values
  `reference/artifact-formats.md` defines, distinct from the coverage state —
  and whose evidence-pointer cell carries the requirement IDs beneath it (goal)
  — every requirement ID beneath the goal, whatever its state — or
  `n/a (coverage — no evidence-index entry)` (non-goal); the matrix records the
  coverage or absence check's state, and neither gets a separate evidence-index
  entry.
  **A non-goal's absence check is recorded, never asserted:** P7's non-goal
  absence check rule in `reference/check-dimensions.md` has the verifier derive
  the absence condition from the frozen spec, perform the check that would
  exhibit the non-goal's behavior or state, and record the method and what it
  observed in the pass record; the row `holds` only on that recorded check, and
  the record is the pass record's.
  The marker lives in the evidence-type cell, never the pointer cell;
  `reference/artifact-formats.md` defines how the matrix carries the marker and
  the pointer value in its single `Evidence pointer` cell and how P1 and P7
  compare each part. **The requirement IDs beneath a goal are derived from the
  frozen spec, never defined by the coverage row's pointer:** P7's goal-beneath
  derivation rule in `reference/check-dimensions.md` has the verifier derive each
  goal's beneath set from the frozen spec at every pass and record the comparison
  of that set against the coverage row's pointer in the pass record, so a pointer
  that omits a requirement beneath the goal fails P7 instead of passing unseen,
  and a pointer that names a requirement the frozen spec does not place beneath
  the goal fails P7 too: the comparison is set equality, and the pointer neither
  defines nor widens the set.
  Their state is a
  coverage state (`covered` / `holds`, `pending` before), not a requirement
  terminal state; a goal row is `covered` when its evidence-pointer cell names
  exactly the requirement IDs beneath it — every one, and no other — and every
  requirement beneath it is in
  a terminal state — implemented with evidence, or parked with its decision item,
  which is accounted for by that item and is not a coverage failure; a goal row
  that names no requirement ID beneath it is never `covered`, and P7 fails it —
  including a goal with no requirement beneath it, where there is nothing beneath
  it to be terminal. **A goal with no requirement beneath it fails P7 at every
  pass.** The first such failure is a not-clean pass; no Build fix adds a
  requirement beneath the goal, so the second failure for that reason is the
  repeated-check stop. That stop's recovery route — the existing
  requirement-adding route where the requirement-adding question's row or rows
  are missing from the ledger, or a fresh run against a revised spec — is P7's
  goal-beneath derivation rule in `reference/check-dimensions.md`, in its
  goal-with-no-requirement-beneath-it case; each requirement row that route adds is
  terminal whether implemented with evidence or parked with its item.
  An ad-hoc decision item supplies nothing: a decision item's cell may name no
  requirement only as the run-material P8 item (`none (run-material P8)`), a
  coverage row is never named in `Blocked requirements` — at raising, every ID
  that cell names must be a requirement row, and while the item is open those
  requirements are parked with it (P6's answered-item cases govern the cell
  afterwards, including the answered removal item whose cell keeps naming the
  removed ID) — and a requirement row with no frozen-spec `Source` fails P1. A
  non-goal row `holds` when its recorded absence check passes, as P7's non-goal
  absence check rule defines; P7 closes them and they are
  excluded from the terminal-state count.
- The run assigns requirement IDs in the ledger and records each row's source
  path, heading and position, in the `Source` composition
  `reference/artifact-formats.md` defines, which P1 checks resolves in the frozen
  spec; the doc's numbering is not assumed
  stable.
- **Rank** is `core` or `detail`, assigned by the requirement analyst by user
  impact, with the reason recorded. Dependency order is the outer constraint:
  within a dependency-valid order, rank orders increments (core before detail),
  and dependencies order the work inside each increment.
- **Evidence types:** automated tests, command execution with captured output, a
  recorded manual walkthrough, visual capture, static validation, and a recorded
  human sign-off naming the signer and recording the verdict.
- A requirement that closes only on a **recorded human sign-off** records at
  intake that its closing evidence is a human sign-off: the evidence type and the
  acceptance requirement — a post-build sign-off naming the signer and recording
  the verdict against the built revision — and no signer's verdict is recorded or
  accepted at intake, because no artifact exists yet. The sign-off arrangement is
  requested at intake as a **decision item raised at intake and recorded in the
  decision queue** — the signing party's agreement and verdict are authority the run
  does not hold —
  never a mid-run check-in loop and never a recorded gap: it is a decision item,
  the only non-ruling form that parks a requirement, and it carries the
  requirement in its blocked-requirements field. The item asks **who will sign,
  that they agree to sign, and when the sign-off will be given** — the signing
  party and that party's agreement, and the route and timing of the post-build
  capture — never for a verdict on an artifact that does
  not exist yet. The recorded answer satisfies a human-sign-off requirement when
  it identifies the signing party by a role or function title for the signing
  function with a specific occupant who will sign (for example "the product
  owner"), never a
  generic "the user" and never the signer's consented identifier, **and** records
  that party's agreement
  to give the sign-off, together with the route and timing of the post-build
  capture. The pointer form to the sign-off evidence ("the consenting signer
  recorded in the sign-off evidence") is not an answer-time form: the sign-off is
  post-build, so no such evidence exists when the answer is recorded. It is
  available only as a later re-recording of the `Answer used` cell, made by the
  requirement analyst — the queue's outside-pass writer — in the outside-pass
  record step that brings the ledger's requirement table in step with the matrix
  after the increment check that proves the requirement (Phase 3), once that
  check has the captured sign-off before it, and never before the post-build
  sign-off evidence exists. The signer role's occupant is established by that
  recorded agreement —
  the stated signing function is actually held by the party whose agreement is
  recorded — and the post-build sign-off evidence later names the signer and
  records the verdict. The analyst records that answer in the queue without
  carrying a personal identity: the item's `Answer used` cell carries the role
  title — or, only after the evidence exists, the pointer from that later
  re-recording — that
  party's agreement, and the route and timing. The signer's
  personal identity — the consented role or identifier the sign-off evidence
  carries, and any name or other personal detail — appears only in that evidence
  and its evidence-index entry, the narrow field "Hygiene" defines, and never in
  the decision queue. Until it is answered the requirement is parked with that
  decision item — its ledger and matrix evidence pointer naming the item — and
  no increment claims it implemented and no task builds it. An answer that
  identifies the signing party, records that party's agreement, and records the
  sign-off's route and timing supplies the authority and the
  acceptance route the block lacked: under the answered-item rule the requirement
  unblocks, returns to the ledger non-parked, and is built in a build or fix
  increment, whose plan task carries the sign-off as the requirement's acceptance
  check — the check the requirement closes on — with the task's own build check
  unchanged: a code-producing requirement still takes its RED→GREEN failing test.
  Once the
  implementation exists, the sign-off is requested against the revision the build
  landed and captured under the increment's Build evidence directory as
  `evidence/<increment>-build/<REQ-ID>-<seq>.<ext>`, in the evidence format
  `reference/artifact-formats.md`
  defines, with its report §7 evidence-index entry recorded by the orchestrator
  outside any pass when the sign-off is captured, naming the signer in the narrow
  signer-identity field "Hygiene" defines — not general PII — together with the
  verdict and that revision; it is the
  requirement's closing evidence, the requirement becomes `implemented` only on
  it, and the task is not complete and the increment not build-complete before it
  exists. The signed revision must be the revision the requirement's
  implementation has at the pass that would count it: P3 accepts the sign-off
  only when the signed revision equals that pass's frozen revision, or
  when the requirement's implementation is unchanged since the signed revision
  and the pass records the comparison that proves it. For a file target the
  requirement's implementation is the target file, its recorded embedded test
  region included: a change confined to that region after the sign-off is a
  change to the implementation and requires a new post-build sign-off, exactly as
  any other change to the file does; P10's region-authorship reading does not
  narrow this rule. A change to the
  requirement's implementation after the sign-off — a fix
  increment, a repair task, any later edit — invalidates it: the sign-off is
  never carried across a change to what it signed, the requirement is not
  accepted as `implemented` at a pass — P3 fails it — until a new post-build
  sign-off against the revision the change landed on is captured; the answered
  item that supplied the signer is
  the authority for that re-capture, and a re-capture that cannot be obtained is
  handled under the real-block rule like any other missing evidence, never by
  carrying the old sign-off. That later block is the **re-block** "Rulings and
  decision items" defines: the missing post-build sign-off raises a new open
  decision item that parks the requirement — never behind the answered item that
  supplied the signer — with the answered item recording the re-block and its
  cause, as that section states. A sign-off
  captured before the implementation
  exists — against the starting state or any revision that predates the
  requirement's implementation —
  is **never evidence**: it cannot close the requirement and is never accepted as
  the post-build sign-off. The run never signs for the signer: an agent-recorded
  verdict, or an answer that reports the signer's approval without the captured
  post-build sign-off, is not evidence.
- A vague limit ("fast", "intuitive") is quantified into a threshold derived
  from the doc's context and the reference family, recorded as a ruling.
- A requirement no allowed evidence can check is recorded **unverifiable** — the
  `Unverifiable (proxy)` cell on its ledger row and its matrix row, whose
  required contents `reference/artifact-formats.md` defines, and never a third
  terminal state — with the closest proxy check proposed, and becomes a decision
  item carrying that recommendation, whose real-block basis is the **authority
  limb** of the canonical real-block test: the run may not waive the
  allowed-evidence requirement, so accepting the proxy or the park is authority
  the run does not hold, and the item's `Why a real block` cell records that
  basis, which P6's adequacy test reads; its `Evidence type` cell names that proxy
  check's own evidence type — one of the six, never empty and never a seventh
  marker, as `reference/artifact-formats.md` defines — which records how the proxy
  is checked and never that the requirement is checkable, and the proxy is never
  closing evidence: its terminal state is still `parked` with
  that item.
- A **parked** requirement has no implementation evidence: its evidence-pointer
  cell on the ledger row and on the matrix row names its decision item (for
  example `D-1`), and the decision queue entry is the linked record. Only an
  `implemented` row's pointer resolves to an evidence file and an evidence-index
  entry; a parked row is closed by P6, not by P4 or C9.
- Every open question the spec carries, wherever it appears, is an intake item:
  settleable by the analyst and changing no requirement row becomes a ruling; any
  question whose answer would **add, remove or alter any requirement row** is a
  **real block** — a guess would change what gets built — and becomes a decision
  item, whether or not the analyst could settle it. The test is
  over the requirement rows: a question "changes no requirement row" only when it
  leaves both the set of requirement rows and every requirement row's content
  unchanged, so adding a requirement, removing one and altering one are all real
  blocks. Goal and non-goal coverage rows are not requirement rows for this test:
  an answer that would change only a coverage row's content — for example one that
  would move an existing requirement row beneath a goal, changing that goal's
  evidence-pointer cell — is a recorded gap, not a real block, because a coverage
  row's content is derived from the frozen spec (P7's goal-beneath derivation) and
  the recorded answer is not part of the frozen spec, so it cannot rewrite the row
  in-run. Where the
  answer would add one or more requirements, the analyst records one requirement
  row per requirement the answer would add in the ledger's requirement table and
  the matrix — each row's
  `Source` resolving to the spec's statement of the question, its acceptance
  criterion stating what the answer would settle for that requirement, its
  evidence type the closest
  of the six allowed evidence types that the answer would require for it (updated with
  the recorded answer and still one of the six), its `Rank` and rank reason assigned
  by the normal user-impact rule at intake (updated where the answer changes the
  requirement), its state `parked` with the
  item — so every row's C11-audited cells are complete from intake, the item's
  `Blocked requirements` cell names every row the analyst records for it, and a requirement-adding
  question never parks nothing and never opens a parks-nothing decision-item
  scope. A multi-requirement answer is never collapsed to one row: every
  requirement it would add takes its own row, and no added obligation is left
  unrecorded. The same outside-pass step updates every goal coverage row's
  evidence-pointer cell that the added row falls beneath — in the ledger's
  requirement table and in the matrix — adding each added requirement ID to the
  requirement-ID list the cell carries, as the
  removal route's cascade below updates the pointer for a removed row: the added
  row's `Source` resolves to the spec's statement of the question, so P7's
  goal-beneath derivation places it beneath the goal whose stated scope contains
  that statement. The pointer records that derived set and never defines or
  widens it, and an added row the derivation places beneath no goal changes no
  pointer. Where
  the answer would remove or alter a requirement row, the item's `Blocked
  requirements` cell names the affected requirement row or rows and they are
  parked with it. An answer that removes a row is applied only by the
  **requirement-removal ruling** "Rulings and decision items" defines: that ruling
  quotes the doc question and the recorded answer, archives the removed row with
  every cell it carried, and the analyst removes the row from the ledger and the
  matrix outside any pass and updates every goal coverage row's evidence-pointer
  cell that named it, with the planner's recorded amendment and the orchestrator's
  Increments-cell update in the same outside-pass step. No row is ever removed
  without that recorded ruling. One the analyst cannot settle whose answer would
  leave both the set of requirement rows and every requirement row's content
  unchanged — an answer that would change only a goal or non-goal coverage row's
  content included — blocks no requirement and is a
  **recorded gap** — the question, why no requirement row would be added,
  removed or altered, and the closure attempt
  `reference/artifact-formats.md` defines — never a decision queue row and
  never a parked requirement. The question is never dropped and never guessed; a
  question that is itself a stop condition halts the run under "Stop conditions"
  instead.

## Rulings and decision items

The doc is not expected to cover every detail. The run decides by default.

A **ruling** records what was decided, the evidence it rests on, the rationale,
and the cost if wrong. Rulings are how the run settles doc-silent detail, and
they are the implementation supplement a later doc revision could fold in.

The **requirement analyst authors rulings**: staffed at intake and, on demand
as a fresh independent agent outside any pass in Phases 1-4, it records each new
ruling in the ledger's Rulings table and in the matrix's `Rulings` cell for the
requirements it shaped; where the ruling quantifies a criterion, the quantified criterion is
recorded in the ledger row and the matrix row together. A ruling needed at a pass — increment check or gate pass
— is not written by the pass (a pass may not write a ruling): the pass is not
green, the analyst records it in the fix loop before the next freeze, and the
affected check reruns against the updated record; at a gate pass that is a
not-clean pass, the streak resets
and the gate reruns, while at an increment check there is no streak before the
gate and the increment check alone reruns. A ruling recorded in the fix loop —
after an increment check or a not-clean gate pass, and including one that opens
no fix increment — also updates the durable consistency checklist: the
reuse/provenance auditor records the ruling's effect in the checklist's
`Artifact state` / `Result` / `Ruling` cells, outside any pass and before the
next freeze, so the gate's C2 agreement compares the durable checklist with the
reviewer's own assessment against the current ruling ledger. A ruling that would need authority the
run does not hold is a real block and becomes a decision item, unless that
missing authority is one of the "Stop conditions" — an access or credentials gap
stops the run instead of parking a requirement — or the matter is a doc open
question that blocks no requirement, which is the recorded gap defined below,
not a ruling.

The **decision-item counterpart** works the same way. A decision item raised at a
pass is written into the decision queue as the pass's declared output, and it is
written in full: the pass populates every queue field the item has content for,
including the `Blocked
requirements` cell, with the requirement IDs the item blocks or, for a
run-material item, `none (run-material P8)`. The cell is never left empty and the
orchestrator never fills it later, so there is one writer. The
pass parks nothing — no pass may write a parked state, and a gate pass writes no
matrix row — so it cannot record the item's consequence itself. It therefore
makes that pass not green (not clean at the gate): the orchestrator records the
item's consequence outside the pass — for a run-material item, its §2
named-constraint record, taken from the pass's own P8 record (§8's run-close
record is Phase 5's, never the fix loop's, as Phase 5 defines) — and has any
blocked requirements parked in the
fix loop before the
next freeze,
the analyst recording their parked state and decision-item pointer in the matrix
and the ledger table, the on-demand planner recording the Plan-section
amendment, and the orchestrator updating every affected Increments
`Requirements` cell — all in the same outside-pass step. At a
gate pass the streak resets and the gate reruns after the fix increments close;
at an increment check there is no streak before the gate, so the increment check
itself is not green, the item is recorded and any blocked requirement parked the
same way outside the pass, and the increment check reruns. A clean pass therefore
raises no decision item and no new finding; it carries only decision items and
known residues recorded before it.

A pass-raised item's recorded `Why a real block` is immutable: no later writer
fills or rewrites it. A P6 adequacy failure on that cell makes the pass not
clean; the fix loop cannot change the cell, so the same P6 failure recurs, and
the second failure for that same reason is the repeated-check stop "Stop
conditions" defines. Its cause is unresolvable — no fix or re-run can change a
recorded pass output, and no second writer is authorized — so no same-run resume
exists for this failure: the stop record states that fact and the route is the
explicit recorded abandonment or the user's changed-spec supersession followed by
a fresh run, as "Stop conditions" and "Workspace" define. The run never rewrites
the queue row's `Why a real block` to correct it.

A requirement-level item that is **not pass-raised** — any requirement-level item
written outside a pass by the requirement analyst, the queue's writer, of which
the intake-raised human-sign-off item and the Build no-authorable-check item are
the standard cases — is not immutable that way. Where its recorded
`Why a real block` fails P6's adequacy test, the analyst records, in the fix loop
before the next freeze, a corrected `Why a real block` that meets the real-block
test **with the evidence the test reads** — the recorded concrete requirement,
doc or authority fact that makes a wrong guess a real block, never a restatement
of the conclusion — and the next pass re-tests the corrected record by the same
adequacy test. A correction that rewrites the cell into the test's vocabulary
without that recorded basis is a bare rewrite and fails exactly as the
uncorrected cell does, so the correction route is never a way to make a false
justification pass; it changes the recorded basis only, never the item's status
or a requirement's parked state, and an open item stays open with its
requirements parked. The pass-raised no-same-run stop above is never extended to
these items: a corrected record the next pass still fails is judged under the
ordinary repeated-check stop's rules, never the pass-raised branch.

A **decision item** is only for a **real block** that is not a stop condition: a
wrong guess would change what gets built, contradict the doc, or needs authority
the run does not hold — for a doc open question, the requirement-row test governs,
as the sentences below state. A doc open question whose answer would add, remove or
alter no requirement row — leaving both the set of requirement rows and every
requirement row's content unchanged — blocks no
requirement and is not a decision item even where the
answer needs authority the run does not hold: it is the recorded gap defined
below. A question whose answer would add, remove or alter a requirement row is
the decision-item case above, and a requirement-adding question's affected row or
rows are recorded and parked with that item, never a recorded gap. Apart from a stop
condition, decision items never halt the
run: **blocking** here means the item decides the completion state, never that
work stops. A real block that also meets one of the "Stop conditions" — a
missing access or credential, a high-severity risk, an irreversible or
destructive action, a pre-existing uncommitted tree awaiting the user's
approval, a spec contradiction, a missing declaration field, the file-target
stop, or any other condition that list names — halts the run under that list;
it is never converted into a decision item that lets the build continue. A
decision item is numbered and carries the question, options, recommendation,
cost if wrong, the blocked requirements and why the block is real, and its
status is `open` or `answered`. The blocked-requirements
field names requirement IDs, or, for a run-material item that parks no
requirement (the P8 production gap), records `none (run-material P8)`; either
kind is a real block and keeps the run from being
`achieved` while it is open. P6 checks the field's agreement in both directions
with the parked requirements it blocks and the answers that unblocked and built
them: every requirement ID it names is `parked` with this item's ID in its ledger
and matrix evidence pointer — or, in an answered item, one the recorded answer
unblocked and built with evidence, one a later real block re-parked behind a
different item under the re-block case below, or one a recorded
**requirement-removal ruling** removed under the removal route below, whose row
the ruling archives with the quoted doc question and recorded answer and whose ID
the item's `Blocked requirements` cell keeps naming — every parked requirement is
named in its
item's field, and `none (run-material P8)` is used only by the run-material item.
At an increment check, the rule that a named requirement is `parked` with its
pointer naming the item, and the prohibition on a named requirement being
`pending`, are judged for a requirement in that check's scope — the increment's
claimed requirements plus the accumulated proven set P1's *Must reach* rule in
`reference/check-dimensions.md` defines: an answered item's requirement that is
outside the scope, not yet started and unblocked by the answer stays `pending`
with the `—` evidence pointer — its `Blocked requirements` cell keeping the ID
and its `What changed` recording the increment the Plan amendment maps it to —
until its mapped build lands, and it is judged at the first pass that brings it
into scope. At the gate pass every requirement is in scope and the agreement is
total.

A **recorded gap** is the run's non-blocking recorded form: it carries a closure
attempt that meets the canonical definition in `reference/artifact-formats.md` —
never a placeholder — and is never a requirement's state. It lives in report §16 (the no-code
run's absent runner is the standard case) and stays there for the whole run: its
state is
`open` or `settled`, a settled gap records the settlement, the closure
attempt's outcome and what changed, and the entry is never removed — §16 is the
record of every recorded gap the run raised and is never emptied of one. The
orchestrator records the gap in §16 outside any pass and records its settlement
there the same way; no pass writes §16. It is
not a decision queue row, never parks a requirement, and never substitutes for
a decision item; a parked requirement is a decision item's resulting state,
never a recorded gap. **C11 audits the §16 record** — every doc open question the
frozen spec carries is a ruling, a decision item or a recorded gap; every recorded
gap carries its closure attempt and its `open`/`settled` state, with the closure
attempt meeting the canonical definition, plus what settling it would need: for a
doc-question gap that is what settling its question would need, and the entry also
carries its question and why no requirement row would be added, removed or
altered; for the recorded-absence gap — the no-code run's absent runner — which
has no question, it is what would make the absent runner or check present and the
evidence it would produce, and that gap never invents a question to fill the
field; no doc open question whose answer would add, remove or alter no requirement
row sits in the decision queue or as a parked requirement; and the §16
no-removal rule above holds — as
`reference/check-dimensions.md` defines, so the no-silent-drop guarantee is
checked, never self-attested. A gap that leaves a
requirement unbuildable is a real block, so it is a decision item. The
unsettled doc question is one instance
of this form: its non-blocking form is
the recorded gap and its blocking form is the decision item; the no-code run's
absent runner is another instance — the recorded-absence fallback — and both
carry a closure attempt and live in §16. The form is assigned by the rules that
name it, never a catch-all for any absence: an absence no rule places here is
not recorded as a recorded gap.

An item answered while the run is active — before the second counted clean pass
completes — is **recorded and built in the same
run**: the unblocked requirements return to the ledger, to the plan and to a
build or fix increment — the on-demand planner records the Plan-section
amendment outside any pass — the answer and what changed are recorded by the
requirement analyst, the queue's outside-pass writer, in the same outside-pass
step (the item's `Status`, `Answer used` and `What changed` cells in
`decisions.md`; where the answer unblocks a build or fix increment, the `What changed`
cell names the increment the Plan amendment maps the requirement to, and when
that increment's build lands the analyst updates the cell outside any pass to
name the increment that actually built it, before the next freeze, so the cell
P6 reads is the built increment and never only the mapping), the analyst updates the ledger table and the matrix together
outside any pass, and the affected checks re-run before the gate can close. An answer that arrives
during a pass — an increment check or a gate pass — is held: the pass completes
and records its own verification result (clean or not) outside the answer, the
answer is then recorded outside the pass and, where it unblocks a build, built in
a fix increment (an acceptance answer owes no build increment); the affected
checks re-run, and at a gate pass the streak resets to 0 before the next freeze,
while at an increment check the affected increment check re-runs — that check has
no gate pass number and no counted window, so no streak reset applies to it. An answer that
changes the artifact, the spec or a claim cannot be incorporated into a clean
pass. An answered item whose work never ran is not answered.

An answer arriving after the second counted clean pass completes changes no
recorded state: the post-final-pass classification that Phase 4's
post-final-pass bullet states governs it, so the answer is not recorded into the
item. The item's `Status`, its parked requirements and every claim stay as the
final clean pass verified them, and no build, re-check or re-gate follows from it.

**A decision item's answer comes from the user, the authority the run does not
hold.** Its answer is the user's stated answer — for the human-sign-off item,
that answer carries the answer-time form "Requirements, evidence and rank"
defines — and the requirement analyst, the queue's writer, records that answer
and its provenance in `Answer used`: that the answer is the user's, and the
user's stated answer as given. The run never supplies, infers or self-accepts an
answer of its own, and the user's silence is never an answer: an item the user
has not answered stays `open` — the run-material item's captured-run route below
is the one recorded closure that is not an answer, and it sets `answered` only
on the evidence that route records. An `answered` status without that recorded
external answer and its provenance — the human-sign-off item's answer-time form
or its later pointer re-recording included — or without that captured-run
route's record for the run-material item, is not answered, and C11 fails it. A
run-material
item is never self-accepted: its `answered` status comes only from the user's
recorded answer or from that captured-run route, never from the run accepting
its own gap.

An answer to a decision item that arrives while the run is active takes one of
the routes below, and the route it takes is worked. An
answer that supplies what the block lacked — a checkable acceptance criterion,
an allowed evidence type, or the authority the run did not hold — unblocks its
requirements: they return to the ledger with that criterion or evidence type,
are built in a build or fix increment, and become `implemented` only on real
evidence against the new criterion. For a requirement that closes on a recorded
human sign-off, the answer supplies the signer and the acceptance route, not the
verdict: the requirement is built under this rule and becomes `implemented` only
on the post-build sign-off against the built revision that P3's sign-off revision
rule accepts, as "Requirements,
evidence and rank" states — an answer that merely reports the signer's approval,
or any pre-build sign-off, is never that evidence. An answer of "your call" takes this route:
it supplies the authority, and the recommendation used is recorded as a ruling
with its rationale and the cost if wrong. **It cannot supply the signer a
human-sign-off item requires**: "your call" supplies the run's authority to
choose, never a signing party or that party's consent, so for a requirement that
closes on a recorded human sign-off it does not unblock the requirement unless
the recorded answer also carries the answer-time form "Requirements, evidence and
rank" defines — a real signer, that party's agreement, and the post-build route
and timing.
Without an identified signer the requirement stays `parked` with its item, and the
item's `answered` status comes only from an explicit recorded acceptance of that
park — the run never converts "your call" into a signer, an approval or a
sign-off. An unverifiable requirement answered
with a checkable criterion or evidence type stops being unverifiable: its
`Unverifiable (proxy)` cell is cleared in the ledger row and the matrix row by
the analyst outside any pass, and it then follows the normal implemented route
under P2 and P3. An answer that **accepts the park** has no build to make: the
item's blocked requirements stay `parked` with their item, the item is
`answered` and records the answer and what changed, the parked state stays
recorded in the ledger table and the matrix, and the parked requirements
fix the completion state as `complete-with-decision-owed` — a parked requirement
never yields `achieved`. An unverifiable requirement answered by accepting its
park stays unverifiable and `parked`; only an answer that supplies a checkable
criterion or evidence type can make it `implemented`. A run-material item
answered by the user's recorded acceptance of the production gap parks no
requirement and owes no build increment: the acceptance is the user's recorded
answer — never the run's own, because the run never self-accepts a run-material
item — and its `answered` status and the named constraint stay recorded, and its
`What changed` cell records `none (accepted production gap)`, never the
requirement-level `none (accepted park)`, which would claim a park that does not
exist; the run's completion state follows the canonical rule — `achieved` only
when nothing is parked and no run-material item is open. **Acceptance answers the
item, never the gap:** an explicit recorded acceptance sets the item `answered`
and keeps the named constraint and its gap recorded — it supplies no captured
run, and the named-constraint route, not the acceptance, is what carries the
missing run — so acceptance never stands in for the captured-run route. Where a
fix increment's Build capture under
`evidence/<increment>-build/` and the
declaration amendment `reference/capabilities.md` defines establish the
production run, the item is recorded `answered` on that captured run — never on a
bare amendment and never as an acceptance of a gap that no longer exists — with
`Answer used` naming the declaration amendment and its captured run's
evidence-index entry and `What changed` recording that the named constraint is
superseded, the requirement analyst recording it outside any pass in the same
fix-loop step before the next freeze, as the queue's writer; the item then no
longer keeps the run from `achieved`. P8's closure is unchanged — the next gate
pass's own captured run, as the canonical P8 rule in
`reference/check-dimensions.md` defines — and no run is recorded `achieved` on
the amendment alone. An
acceptance answer that arrives during a pass is held the same way: the pass
records its own verification result, the acceptance and, for a requirement-level
acceptance, the parked state are recorded outside the pass before the next
freeze, no fix increment is opened, and the affected pass re-runs — the gate with
the streak reset to 0, an increment check with no gate pass number and no streak
reset. For an acceptance answer, the recorded acceptance is the work the
answered-item rule requires: an item marked `answered` without the recorded
answer and its effect is not answered.

A third route applies to a doc open question whose answer **removes** a
requirement row — including a requirement-adding question answered "do not add".
The recorded answer is the authority, and it is applied only through a
**requirement-removal ruling**: the requirement analyst records the ruling in the
ledger's Rulings table, its `Requirements` cell naming the removed requirement ID
or IDs, quoting the doc open question and the recorded answer, and archiving the
removed row inside the ruling — its ID, `Source`, restated requirement,
acceptance criterion, evidence type, evidence pointer, rank, rank reason,
`Rulings`, `Unverifiable (proxy)` and state before removal —
with the reason the answer removed it. The row is then removed from the ledger's
requirement table and from the matrix by the analyst, from the Plan section by a
fresh on-demand planner's recorded amendment, and from every affected Increments
`Requirements` cell by the orchestrator — all outside any pass, in the same
outside-pass step, before the next freeze. **In the same step the analyst updates
every goal coverage row's evidence-pointer cell that named a removed requirement
ID — in the ledger's requirement table and in the matrix — to the remaining
requirement IDs beneath the goal** (a non-goal row's pointer names no requirement
ID, so the cascade touches no non-goal row); no coverage row is left pointing at
a removed row, and a goal row the cascade leaves naming no requirement ID beneath
it is never `covered` — P7 fails it, and the ruling records that consequence
rather than hiding it. The item is `answered` and records
the answer, the ruling ID and what changed, and its `Blocked requirements` cell
keeps naming the removed requirement ID or IDs. The doc open question itself is
not an obligation, so removing the row it settled leaves P1's spec-completeness
intact where the removal is accounted for by that recorded ruling; where the
removed row restated a spec obligation, the ruling records that the recorded
answer supersedes that row, and P1 accepts the absent row only against that
ruling. P7's goal-beneath derivation applies the same account: the obligation the
removed row restated is excluded from the goal's derived beneath set against that
ruling — never a missing obligation and never a pointer omission — and an
obligation with no row and no such ruling remains P1's missing-obligation
failure, as `reference/check-dimensions.md` states. P7 fails a coverage pointer
that names an ID absent from the ledger
requirement table: the ruling accounts for the absent requirement row, never for
a pointer that still names it, so a pointer left un-cascaded is the same P7
failure as any other absent ID. A row removed without a recorded
requirement-removal ruling is a silent
drop — the no-silent-drop rule — and P1 fails it: no ruling recorded after the
removal covers it, and an agent's own judgment, or a generic instruction to
remove a requirement that is not a recorded answer to a doc open question, is
never this route. The removal completes no build: the removed requirements are
not parked and not built, and the run's completion state follows the remaining
rows. An answer that keeps the row or rows takes the first route instead: the recorded
answer supplies the authority, and each requirement it keeps is built and
evidenced as written.

A requirement an answer unblocked and built can still be **re-parked** by a
**later real block** — a block that arises after the answer and stops the
requirement's evidence from being accepted. The standard case is a post-build
sign-off that a change to the requirement's implementation invalidated, where the
required re-capture cannot be obtained; the missing evidence is handled under the
real-block rule like any other missing evidence, and the block is real only where
it meets the canonical real-block test. The later block must block that
requirement itself — its evidence no longer closes it, as when the re-capture its
closing evidence needs cannot be obtained — never an unrelated real block applied
to it. A re-block is never the answer re-parking
its own requirement and never a route by which an answer parks one: the run
raises a **new decision item** for the later block — the pass that finds it, or
the analyst outside a pass — and only that item parks the requirement. The
re-blocked requirement is `parked` with that **different** item, whose
`Blocked requirements` cell names it and whose recorded `Why a real block` passes
P6's adequacy test; its ledger and matrix evidence pointer name that item, never
the answered item. The item is open when it re-parks the requirement; if it is
later answered by an explicit recorded acceptance of the park, the requirement
stays parked with it under the acceptance rule. The new item's consequence — the parked state and
pointer in the ledger and the matrix, the Plan-section amendment and the affected
Increments `Requirements` cells — is recorded outside any pass exactly as a
pass-raised item's consequence is; the requirement analyst records in the
answered item's `What changed` the later real block, why the answer stopped being
sufficient and the new item's ID, and the answered item keeps naming the
requirement in its `Blocked requirements` cell. Until a later real block re-parks
it, a requirement an `answered` item built stays `implemented`: an answer never
parks its requirement by itself, and a requirement without a new decision item
that was open when it parked the requirement, that names the requirement, and
whose recorded block passes the adequacy test is never `parked` this way.

The decision queue is not a parking lot. Doc-silent detail gets a ruling, not a
question.

## Run structure

A run is Phases 0-5 — one loop, not a straight line: intake and plan (Phases 0-1),
each increment through Build and its increment check (Phases 2-3), the gate pass
(Phase 4) and handoff (Phase 5). Each phase's rules, the route from a failed check
back to Build or into a fix increment, the regression repair outside the closed
increment that proved the requirement, gate entry, the run-global pass numbers,
the streak and the counted window are stated at their points of use in Phases 2-4
and `reference/check-dimensions.md`; they govern, and this section is the map, not
a second statement of them.

## Process

Each phase has a checkable exit. No phase is left implicitly.

### Prelude — before Phase 0 work

In this order, before any phase work starts:

1. Arm the harness goal with the run's terminal condition. **The run's terminal
   condition is the gate's completion in either completed state** — `achieved` or
   `complete-with-decision-owed`, the two consecutive clean gate passes over the
   same revision that Phase 4's Exit requires (the same manifest identifier where
   the target has no version control), followed by Phase 5's run close, whose
   post-final-pass C10 re-confirmation must succeed before the gate verdict, the
   run close and the goal close. A stop is not that condition: a stopped run
   leaves the goal open (paused where the primitive supports it), so the condition
   is reached only by completing the gate — after a resume, where the stop had one
   — and the explicit recorded abandonment or supersession of the stopped run
   closes the goal `abandoned` / `superseded` instead, never `achieved` or
   `complete-with-decision-owed`. Every other record of the goal's terminal
   condition — the ledger header field and the capability row — means this
   condition. Goal arming is a
   prelude operation, not phase work; it happens **before any other work
   starts**. The arming attempt is also how the goal capability's presence is
   established: the Phase 0 probe records it and never creates a second goal
   (`reference/capabilities.md`). If the primitive is absent, log the absence and the fallback taken;
   the report's §1 goal record states the absence and the fallback when the
   report opens, or the ledger header records it for a refused or redirected
   intake. **The goal armed at this step is this invocation's own, never a
   different run's:** where
   the primitive holds a single goal that is still open for a prior run, the
   arming is refused, and that refusal is recorded as the limitation — a fresh run
   opened through a prior run's recorded abandonment or supersession then arms
   its own goal at its new ledger's open, once that close is recorded, as
   "Workspace" states. Every no-run close this skill defines — a refused or
   redirected intake, a declaration stop, an uncreatable workspace, an unreadable
   marker or guard, a workspace-level refusal, or a resume declaration refusal — closes only the goal this
   invocation armed; where it armed none, the recorded close is **the
   arming-limitation close** — that refusal's limitation, recorded with the prior
   goal's id in place of a close state, with the prior run's goal never closed or
   otherwise touched by this invocation; only that run's own completion, or the
   recorded abandonment or supersession a fresh run takes, closes it. Every
   no-run outcome's goal close stated in "Process" and "Workspace" that needs
   that refusal names this close (the arming-limitation close) and cites this
   step, without restating its definition; each site keeps its own close reason.
2. Normalize the declaration and read it back (`Input forms` defines the
   read-back: every field, with its value and whether it was stated, defaulted or
   inferred). Correct it before any phase work. **Before any missing-field ask or step-2 declaration
   stop, apply the kind-and-size precedence** that Phase 0
   defines — kind first: a
   request out of scope by its kind, or an in-kind request whose too-small size
   the verdict's judgment finds evident, is refused or redirected
   — it is not asked for a missing required field, and a missing `target=` is
   never converted into a kind refusal — and it proceeds through the rest of the
   prelude to Phase 0, which records the verdict and ends it; the prelude's
   workspace and guard checks still apply, but no declaration stop in this step
   does. The step-2 declaration stop — the missing-field ask, the `branch=`
   contradiction, the file-target/`spec=` contradiction and the `refs=` overlap
   — applies only to a request that
   judgment leaves in scope and not too small. **Make the read-only
   version-control check** that capability probe 5 in
   `reference/capabilities.md` states — `git rev-parse
   --is-inside-work-tree` from the target when it is a directory, from the target
   file's containing directory when the target names a file, and from the
   nearest existing ancestor (or the working directory) where the chosen
   location does not exist, as that probe states —
   so that a target path inside a work tree, including a not-yet-created target
   under an existing repository, is established before the guard claim; record
   the result in the read-back and the announcement. A supplied `branch=` when
   that check finds the target outside a work tree is a contradiction this step
   cannot resolve, and it is the declaration stop here, before any workspace,
   ledger, report or target-guard claim exists. A declaration that cannot be
   resolved here — other than a missing `spec=`, which Phase 0's
   `stopped-no-spec` stop governs — is the declaration stop "Stop conditions"
   defines: a **pre-run ask** that opens no run, so no workspace, ledger, report
   or target-guard claim is opened before the declaration is valid. Resolve every
   local `refs=` path and validate it against the artifact's recorded scope as
   "Target declaration" and "Reference forms" require; a path that overlaps it in
   either direction is the same declaration stop. Resolve the target path and the
   supplied spec-document paths as well: where `target=` names a file that is one
   of the supplied spec documents — compared by resolved path — the declaration
   contradicts itself, because the target cannot be both the frozen read-only
   spec and the artifact, and that is the declaration stop here, before any
   workspace, ledger, report or target-guard claim; the ask is "Stop conditions"
   defines.
3. Announce the skill and the resolved declaration.
4. Resolve both workspace candidates and the target guard, read the active-run
   marker and every target-guard record whose recorded workspace path names
   either candidate, and claim the target guard when the check passes, as
   "Workspace" defines. The workspace candidate in use, the guard path and — for
   a prior run this invocation would archive — that prior run's recorded
   workspace and its archive path are
   confirmed clear of the artifact root before the claim — outside it in both
   directions, over both resolved forms, as "Workspace" defines; a containment failure is
   the declaration stop and ends the invocation there, with no claim. Before the
   claim, also compare every resolved local `refs=` path against the complete
   record set "Reference forms" defines, over both resolved forms, exactly as that
   section defines: a symmetric overlap — in either direction, any combination of
   those forms — is the declaration stop "Reference forms" defines — the run's own
   workspace, a prior run's archive and the guard paths are never references — and
   it ends the invocation here, with no claim. **That overlap check is gated by
   the step-2 kind-and-size judgment**: it applies
   only to a request judgment leaves in scope and not too small, so an out-of-scope
   or too-small request never has its `refs=` validated and is never stopped by
   that overlap.
   The containment check above is not gated: a refusal record still needs a
   placeable workspace, so a containment failure is the declaration stop for that
   request too; because that stop ends the invocation before Phase 0, the kind
   verdict is never reached or recorded and no refusal record is written — the
   declaration stop, which leaves no run record, is the outcome. For a
   same-target pre-ledger interruption takeover (no ledger and no stop record),
   and for the started-pre-freeze takeover of a ledger that opened `active` and
   never froze its spec set, the resolved `spec=` set is compared with the
   guard record's recorded identity here, as "Workspace" defines. A second
   invocation — one that is neither the same-target
   resume path "Workspace" defines nor a fresh run that the explicit
   abandonment or supersession of a prior run that is not live permits — while
   any run is
   `active` or `stopped`, whether it is in either working-directory candidate or
   recorded by the target guard, is the workspace-level refusal "Workspace"
   defines: it is refused there and ends before Phase 0, naming the prior run,
   its recorded working directory, its workspace path and its resume path, with
   its goal close as "Workspace" defines. A live `active` run is never
   abandoned or superseded. It is not an intake verdict, opens no
   new ledger, and writes no intake-verdict field. For a request the step-2
   judgment refuses or redirects with no `target=` supplied, no artifact
   root and no target guard are resolved or claimed: the refusal or redirect
   record's target field is `none (not supplied)`, its guard field is
   `none (no target supplied)`, and there is no claim to release. The workspace
   candidates are still resolved and inspected for an `active` or `stopped` prior
   run, and such a prior run is still the workspace-level refusal; the containment
   case is not reached
   because no artifact root is named.
   **Where the containment failure and the workspace-level refusal both hold, the
   containment check is performed first and its outcome is the one reported.** This step confirms the
   candidate in use, the guard path and — for a prior run this invocation would
   archive — that prior run's recorded workspace and its archive path clear of
   the artifact root, over both resolved forms, before the claim, and that
   comparison is the ungated check
   above; so an invocation whose workspace, guard path or archivable prior-run
   records cannot be placed outside the artifact root takes the containment
   declaration stop even where a prior `active` or `stopped` run also makes it a
   workspace-level refusal. In that case the refusal is not announced and no
   prior run is named, and the refusal applies, exactly as stated above, to every
   invocation whose containment comparison passes — and to one whose containment
   case is not reached because no artifact root is named. The containment stop
   grants nothing over that prior run: it opens no record, is no resume,
   fresh-run or investigation route, and leaves the prior run's recorded state
   untouched, so any later invocation that passes containment still takes the
   refusal.

Phase 0 then begins with the intake verdict.

### Phase 0 — Intake

- **Determine the intake verdict first**, before the probes and, for an accepted
  run, before the run ledger opens. The verdict names what happened: `accepted` —
  the document states obligations with identifiable scope and the run proceeds;
  `refused-too-small` — an in-kind request whose one-edit, crash-fix or
  single-small-change size is evident from the request itself, or — for an
  existing-artifact change that supplies documents and whose size the request
  does not settle — from the supplied documents' scope;
  `refused-out-of-scope` — a spike or prototype, a docs-only deliverable (as
  "When to use" defines it; a Markdown-only skill or plugin is not one), or
  hardening or verify-and-fix work, that no named destination claims;
  `redirected` — only when the request belongs to a
  named other skill or workflow (for example `hardening-loop` for hardening or
  verify-and-fix work), with that destination recorded. **Kind takes precedence
  over evident size — the kind-and-size precedence, kind first:** a request that
  is both out of scope by its kind and evidently too small is refused or
  redirected by its kind — `refused-out-of-scope`, or `redirected` where a named
  destination claims it — never `refused-too-small`, which is only for an in-kind
  request whose too-small size is evident from the request itself or, where the
  request does not settle it, from the supplied documents' scope. **The request's
  kind and its evident size are judged before its spec is asked for, before any
  missing declaration field is asked for, and before any freeze**; the prelude
  applies this judgment before its missing-field ask, as "Prelude" states. No
  document is needed to refuse or redirect a request on its kind or on an evident
  size: a spike or prototype, a docs-only deliverable, hardening or verify-and-fix
  work and a request that belongs to a named other skill or workflow are
  `refused-out-of-scope` or `redirected`
  whether or not a requirements document is supplied — their kind decides — and
  an in-kind request whose too-small size is evident is `refused-too-small`
  before the spec question. **The no-document-read rule:** a document is read
  for the verdict only where the request itself does not decide it — an `accepted`
  verdict's scope read, the qualification read that establishes whether a supplied
  set has a qualifying document (the `stopped-no-spec` route, and the `*.md`
  selection a `spec=` directory makes), or the supplied documents' scope that
  settles what the request leaves open — a kind it does not settle (a docs-only
  deliverable the documents establish) or a too-small size it does not settle (a
  doc-scope `refused-too-small`); the guard's
  claim-time spec-set identity hashes the supplied files by command and is not
  such a read. Each verdict
  records its doc-scope reason and, for `redirected`, the named destination: the
  doc scope that qualified an `accepted` verdict or grounded a doc-scope refusal
  — a too-small verdict decided from that scope, or a kind refusal
  (`refused-out-of-scope`) decided from the document's own scope, as when the
  document describes a docs-only deliverable — or — for a request-only refusal
  or redirect, which reads no document and never uses the field as a reason to
  read one — `none (decided on the request: too small)`, `none (decided on the
  request: <spike|prototype|docs-only>)`, `none (decided on the request:
  <hardening|verify-and-fix>)` or `none (decided on the request:
  redirect <named destination>)`. `redirected` is never a generic soft refusal,
  and `refused-out-of-scope` never means too small. The orchestrator judges it
  from the request and the supplied documents' scope; a scope read is not a spec
  freeze. Only an in-scope
  development request that is not refused as too small reaches the spec question:
  **a request with no requirements
  document — or a supplied set with no qualifying document (a `spec=` that
  selects no document at all, or a set whose every supplied path is empty or
  non-qualifying, included) — is not an intake verdict and not a
  refusal:** no verdict
  is determined, and the run takes the pre-verdict stop `stopped-no-spec`; it
  does not start, and the pre-ledger stop record below records `stopped-no-spec`
  in place of an intake verdict. All four Phase 0 non-acceptance outcomes remain
  reachable — the
  three non-acceptance verdicts (`refused-too-small` as a size-based refusal,
  `refused-out-of-scope` as a kind-based refusal, and `redirected`) and the
  no-spec stop for an in-scope request that is not evidently too small — while
  `accepted` is the start, never one of them. **A refused
  or redirected intake is recorded and ended now**: first archive any completed
  prior run and any prior `not started` record as "Workspace" defines, and record
  the archive path and time in the refusal record's header — then create the
  workspace and open `ledger.md` (the exclusive acquisition "Workspace" defines)
  solely to hold the refusal record — header, intake verdict and run state
  `not started` (a record
  state, not a run state) — with no probe, no spec freeze, no intake artifact,
  no `active` marker; the target guard's claim is released by removing its guard
  record, since a `not started` record never blocks a new invocation — where no
  `target=` was supplied, the header records `target = none (not supplied)` and
  the guard field `none (no target supplied)`, and no claim is released because
  none was made; close the
  goal this invocation armed as `not started` with the refusal as its close
  reason, never
  `achieved` or `complete-with-decision-owed`, and end. Where it armed none
  because the primitive holds a single goal still open for a prior run, its
  arming-limitation close (Prelude step 1) is the recorded close. The
  ledger header records the `not started` close and the refusal reason whether or
  not the goal primitive can express that state; where it cannot, its own goal is
  closed in the primitive's nearest non-success state and the header records that
  limitation and the refusal reason. The record is the ledger header — including
  its prior-run archive field — and the
  intake verdict field and nothing else; it is not the resumable stopped state and
  is never archived as a stopped run. A later invocation archives the `not started`
  record like a completed prior run before opening its own ledger, as "Workspace"
  defines. **The intake verdict routes the rest of this phase.** An `accepted`
  verdict continues to the capability probe sequence below, and where that
  sequence passes, to the ledger-open bullet below, which records the verdict in
  the ledger header. A stop the probe sequence takes, a request the
  `stopped-no-spec` route ends, and a recordable prelude guard failure take the
  **pre-ledger stop record** bullet instead; the probe sequence runs only on an
  `accepted` verdict, so no probe is run for a request the no-spec route ends
  before any verdict.
- On an `accepted` verdict, run the capability probe sequence in
  `reference/capabilities.md` and resolve the capability declaration; the
  sequence, its ordering, its rule that no run artifact precedes the run's
  initial probe sequence and that the probes write nothing, and its report and
  evidence records are defined
  normatively there and govern here. The declaration is evidence, not an
  assumption.
- **A pre-ledger stop is recorded — except where the prelude cannot establish the
  workspace's liveness.** The probe sequence can stop the run
  (the delegation probe stop and the spec-documents probe stop), `stopped-no-spec` stops an
  in-scope request that is not refused as too small before any intake verdict,
  and a prelude guard failure stops
  before the verdict: the unwritable guard takes this record, while a guard
  record that cannot be read establishes no workspace liveness and writes no
  record at all, as "Workspace" defines; all happen before the run ledger opens. A declaration stop
  is not this record: it is the pre-run ask "Stop conditions" defines, it never
  reached the guard or the workspace, and it writes nothing. Before it opens
  `ledger.md`, the pre-ledger stop record establishes that neither candidate
  workspace holds an `active` or `stopped` prior run or an unreadable marker: such
  a prior run has already produced the workspace-level refusal instead, and an
  unreadable marker produces the guard-failure stop above with no record. A
  pre-ledger stop record is written only where the workspace is safe to open; it
  is never written over an `active` or `stopped` run's or an unreadable marker's
  ledger. **A workspace that cannot be created
  has no stop record**, and the pre-ledger stop record is never written over a
  path that cannot be opened: where the workspace this run uses — the default
  candidate, or the temp candidate where the containment rule selected it —
  cannot be created, or that candidate exists but cannot be opened for writing,
  no run record can be opened — this is the access stop, no pre-ledger stop
  record, ledger, report, refusal record or other run artifact is written, and
  the artifact scope is never
  widened to find a writable place. The target-guard claim the prelude took is
  released by removing its guard record, so that a claim with no run record behind
  it is never left `active`. Where the guard path cannot be written either, the
  claim stays recorded, the ask names the guard path and the unreleased claim, and
  the same-target pre-ledger takeover, once the interruption is established, is the
  recovery path "Workspace" defines. The goal this
  invocation armed closes as `not started` — or, where the primitive cannot
  express that state, in its nearest non-success state with the limitation
  stated — with the uncreatable workspace as the close reason, since no run
  record is opened; where it armed none because the primitive holds a single goal
  still open for a prior run, its arming-limitation close (Prelude step 1) is
  the recorded close. The
  run does not continue; the ask names both candidate paths and the failed
  operation, and nothing that invocation would have recorded exists to resume: a
  later invocation is a fresh run once the workspace it resolves can be created
  and written, or, where the guard claim was left recorded, the same-target
  pre-ledger takeover, as
  "Workspace" defines. Write the
  **pre-ledger stop record** — this bullet and its liveness precondition are its
  canonical definition — after the stop, where that liveness precondition
  holds: update the target guard's claim to
  `stopped` where the prelude claimed one, record an unwritable guard as
  `unwritable` without blocking the stop record, first archive any completed
  prior run and any prior `not started` record as "Workspace" defines — then
  create the run workspace as
  "Workspace" defines, open `ledger.md` there (the exclusive acquisition
  "Workspace" defines) solely to hold the header — run id,
  target, working directory, workspace path, the time it opened, the prior-run
  archive path and time (or `none`), the intake verdict
  (`accepted` for a probe stop, `stopped-no-spec`, or `none (prelude guard
  failure)`, the last two with no intake verdict determined), run state `stopped`,
  the stop condition and what a resume needs —
  and open a **stop-only report** whose §1 records the run identity, declaration,
  goal state and run state as far as reached, and whose §16 records the stop
  condition and what a resume needs, with its other sections saying the run
  stopped before they were reached. **The stop-only report's §1 goal state is the
  stopped run's goal record: a pre-ledger stop writes no
  `evidence/intake/GOAL-<seq>.<ext>` and no §7 goal entry** — §7 says the run
  stopped before it was reached — because the goal evidence record belongs to the
  report-opening step this stop did not reach; when a resume takes the stop record's ledger and
  report over and completes them as the run's, the report-opening step below
  writes the goal evidence record and its §7 entry then, before the spec freeze.
  No other fixed file is opened: the run never
  reached `traceability.md`, `reuse.md`, `decisions.md` or `findings.md`. The record is written after the stop; it is the
  stop record, not an intake or probe artifact, it is not a pass write, and no pass
  exists when it is written. Leave this invocation's goal open (paused where the
  primitive supports it); where it armed none because the primitive holds a single
  goal still open for a prior run, the stop record carries its arming-limitation
  close (Prelude step 1). The run stays resumable: the resume path re-enters the process at
  the step that stopped — the prelude guard check for a guard failure, or Phase
  0 — after the cause is resolved, takes the marker over as
  "Workspace" defines, and continues in the stop record's ledger; no new run is
  opened. Because no spec was frozen, a resume may supply or correct the spec set
  without being the changed-spec fresh run. A probe stop, `stopped-no-spec` or a
  prelude guard failure that writes a stop record is never relabelled `refused`
  or `not started`; the unreadable-marker or unreadable-guard failure and the
  uncreatable-workspace stop write no record and close their goal as `not started`,
  as "Workspace" and this bullet define.
- Create the run workspace, as "Workspace" defines, before any run artifact is
  written, and open `ledger.md` there as the first run artifact (the exclusive
  acquisition "Workspace" defines; on a resumed
  pre-ledger stop, take over the stop record's ledger) with its header —
  run id, target, working directory, workspace path, the time it opened, the
  intake verdict and run state `active` — before the spec is frozen or any intake
  record is written; for a fresh run opened through a prior run's recorded
  abandonment or supersession the header records the prior goal's close here and
  the run then arms its own goal, immediately, before the freeze, as "Workspace"
  states; the
  rest of the header is filled as each fact is established, and the requirement
  table is built later in this phase. Open the report, the evidence index and
  `findings.md` as live records too — maintained from this point, not written at
  the end. `findings.md` opens with its residue table header and no entry: it
  stays empty until a residue is promoted outside any pass before the next freeze,
  and Phase 5 finalizes and emits it, adding no entry. **This step is the one
  that produces the goal evidence record of the Prelude's goal-arming step:**
  when the report opens — or, on a resume of a pre-ledger stop, when that stop's
  stop-only report is completed as the run's report — record the goal id, the
  resumed goal id or the logged absence in §1, and write
  `evidence/intake/GOAL-<seq>.<ext>` — the armed goal id and its terminal
  condition; or, where this invocation resumed the run's own goal instead of
  arming one, the resumed goal id and its terminal condition with the recorded
  resume operation, never the arming-limitation close for a run that is
  continuing with its goal live; or, where no goal was armed and none was
  resumed, the arming-limitation close (Prelude
  step 1) where the primitive refused it, or the absence with the fallback taken — with its §7 evidence-index entry, in this same
  outside-pass step; the goal record's revision cell carries `starting-state`, as
  `reference/artifact-formats.md` defines, and §7's goal entry is the
  orchestrator's non-pass entry `reference/report-template.md` defines. **Freeze the
  spec set before the probe evidence is written:** read every supplied spec
  document, compute its SHA-256 and record path, hash, size and capture time in
  the ledger header together with the selected spec file list, and freeze the set
  from this moment. That read is the read whose bytes the frozen hash pins, and
  the header records that read's own hashes, never a pre-freeze or claim-time
  value. The spec-documents probe's evidence-index entry follows the revision
  rule the **Write the capability declaration and the probe evidence** bullet
  below states. The freeze read
  does not re-run the probe's qualification test — the qualification the probe
  entry records is the probe run's own observation of the documents it read —
  and no rule compares the target guard's claim-time spec-set identity with the
  frozen hashes: the freeze establishes the frozen bytes the header records, not
  a second qualification. **One known limitation follows, and it is bounded and
  auditable:** a supplied document, or a `spec=` directory's selected `*.md`
  file list, that changes between the probe read and the freeze read is frozen
  without its qualification observed on the frozen bytes, because the freeze
  read accepts those bytes as the spec while the qualification the probe
  recorded applies only to the bytes the probe read; the probe entry truthfully
  names the probe's bytes and the header truthfully records the frozen bytes'
  hashes, so the two records are expected to differ, and those recorded hashes
  are the audit trail for the difference — never a second qualification of the
  frozen set, and never a rule that the two records must agree.
  The capability declaration and the probe evidence are
  written after the initial version-control state is resolved (below), so each
  probe entry can carry the target state observed by the probe run whose
  evidence is written. On a resumed pre-ledger
  stop, the stop record's ledger and stop-only report are taken over and completed
  as the run ledger and report instead of being opened anew.
- **Validate the file target against the spec.** Phase 0 takes the **file-target
  stop** under "Stop conditions" where "Target declaration" says the file target
  is invalid for the spec — the spec requires an artifact file outside the
  recorded scope, or the check needs a separate runner or test file. This is the
  post-start step that takes it; it is not the declaration stop, and the recorded
  scope is never widened here. A file target whose target file is itself one of
  the supplied spec documents never reaches this step: the prelude's declaration
  validation took it as the invocation contradiction before the ledger opened, so
  no file-target stop is taken for it.
- **Resolve the initial version-control state**, recorded in the ledger header:
  a version-controlled target is a target path that lies inside a git work tree,
  including a not-yet-created target under an existing repository; in it record
  the repository root, the starting revision and whether the artifact tree is
  clean — recorded only after a supplied `branch=` that already exists has been
  resolved (below). The prelude's read-only check has already established whether the
  target lies in a work tree for the declaration; this resolution records the
  repository root and the run's initial state. The **artifact tree** here is the recorded artifact scope the Target
  declaration defines — for a directory target, the target tree; for a file
  target, the recorded file scope — the same scope the gate freeze checks; the
  cleanliness check, the approved resolution and the dirty-tree stop are scoped
  to it, and unrelated repository paths are outside the check and are never
  staged into a run commit. A pre-existing uncommitted tree in the artifact is
  inventoried — the pending changes listed by path and by kind (a tracked
  modification, an untracked file), shown in the dirty-tree stop's ask under
  "Stop conditions" — and resolved with the user's explicit approval before it
  enters the starting revision; the inventory and the approved resolution
  together are recorded beside the initial-tree state in the ledger header and in
  report §16's resume record, so a resume reads the pending changes it must
  reconcile from the record, not from memory. Only a commit, or a stash that is
  path-limited to the recorded scope's paths and also clears that scope's
  untracked files, is a resolution the run itself applies — a plain
  whole-repository stash is not one: it would move changes outside the recorded
  scope that were never inventoried or shown in the ask, so the stash is the
  equivalent of `git stash push -- <recorded-scope paths>`, with that pathspec
  omitting every one of the ledger header's recorded spec-document paths and
  `-u` applying only to that scope's untracked files, and no path outside the
  recorded scope is moved by it — and each produces the clean tree the
  initial-state step requires —
  the cleanliness that step checks counts untracked files, so a stash that
  leaves them in place leaves the tree dirty exactly as an unresolved change does.
  A tree the user resolves by other means — reverting the tracked modifications or
  deleting the untracked files — is clean too: this step verifies that tree clean
  before the starting revision is recorded and records the user's resolution as the
  approved one, and the run itself only commits or stashes — it never reverts,
  deletes or discards — and never does so silently. **A supplied spec document
  inside the recorded scope whose path is one of the ledger header's recorded
  spec-document paths is carved out of the stash and the by-other-means
  routes:** the run-applied stash excludes every such path — its path limit
  never includes a recorded spec document — and the "resolves by other means"
  route never covers one either, because reverting or deleting it is not offered.
  The only resolution offered for such a document's pending change is a commit
  that preserves its frozen content — the bytes the spec freeze hashed,
  unchanged — made before the starting revision is recorded; because the stash
  excludes it and no revert or deletion is offered, only a resolution that
  includes that commit can leave the tree clean and let the run enter its
  starting revision. This step
  then re-hashes every recorded spec document against the SHA-256 the ledger
  header records for it, before the starting revision is recorded: a mismatch
  means the tree the user presents is not a resolution this step accepts — it is
  the mid-run spec-change stop, never a dirty-tree resolution. The resolution
  rules for every other path of the recorded scope are unchanged. Choosing to
  leave the changes in place leaves
  the tree dirty, so
  the build does not begin — the run records the run state `stopped` and stays
  resumable until the tree is resolved. The inventoried pending changes, the approved resolution and the
  resulting clean tree are recorded. An approved
  resolution that is a commit is the user's baseline, not a run task commit: the
  orchestrator makes it — outside any pass, in this initial-state step, after the
  user's approval. The user may make it instead; in that case this step verifies
  the resulting tree clean and records the resolution before the starting revision
  is recorded. Either way it is made on the base the run starts from before the
  run's work commits on the work branch — the pre-existing branch, or the base
  the branch-base resolution below establishes where a supplied existing
  `branch=` is resolved first — and it becomes the recorded starting revision; the header records
  it as the starting revision and as the approved resolution, and C5 counts it as
  the approved resolution, never as one of the run's task commits and never as a
  run commit on another branch. A stash leaves no commit to account for. **Where
  the branch-base stop below also applies, it governs first, as the both-stops
  case below states.**
  **When `branch=` is supplied and that branch already exists, resolve it before
  the starting revision and the clean state are recorded**: check it out (or
  establish that it can be checked out) and compare its actual head revision with
  the starting revision the invocation otherwise implies (the pre-existing
  branch's head, before any dirty-tree resolution commit). When the two are the
  same, the branch base is that branch's head: record the starting revision as
  that branch's head revision and the clean state of the artifact tree at it, so
  the header describes the tree the run builds from — except that where a
  dirty-tree resolution is also pending, the both-stops rule below governs the
  starting revision, the resolution and the clean state that resolution leaves.
  When they differ, the branch is
  not silently adopted in either direction: the run stops and asks under the
  branch-base stop "Stop conditions" defines, naming both revisions and the
  branch, before it records the initial state, and the user
  chooses; that stop defines each choice's effect on the work branch, and the
  work branch this step creates or checks out is the one it defines. **Where the
  artifact tree is also uncommitted — the both-stops case — the branch base is
  resolved first:** the
  branch-base resolution runs before the dirty-tree resolution above is asked for
  or applied — the stop is taken and answered first where the heads differ, and
  the comparison is made first where they match — so a supplied branch is never
  compared against a head a resolution commit has already moved; the dirty-tree
  resolution is then made on the resolved base (the stop's chosen base, or the
  supplied branch's head where the heads matched). Where the resolution is a
  commit, that commit, made on the resolved base, is the recorded starting
  revision, and the branch-base stop's "the branch's head" choice names that head
  as the base before that commit; where the resolution is a stash or another
  clean-tree route, the resolved base's head is the recorded starting revision.
  The inventory, the approved resolution and the starting revision are recorded as
  above, and neither stop nor approval leaves the user's baseline off the recorded
  starting revision. The run never
  resets, force-moves or otherwise rewrites that branch —
  no history rewriting — and a branch that cannot be checked out cleanly (checked
  out in another work tree, or a checkout that would overwrite uncommitted work)
  takes the same stop, whose ask for that cause "Stop conditions" defines.
  Otherwise create or check out the **work branch** from the recorded starting
  revision — `branch=` when supplied, except that a base the branch-base stop
  resolved to another branch or a resolved starting point takes the separate work
  branch that stop's resolution records and the header carries; with no supplied
  `branch=`, a generated work-branch name recorded in the header — and the run's
  own work commits only on that recorded work branch. A repository with no commit
  at that point has no revision to start from: its starting revision is recorded
  as `none (no commits)`, and the work branch is created as the repository's initial branch,
  so the run's first commit — the first task's commit, or the run's one skeleton
  commit — is the root commit. No empty commit is added as a baseline for that
  case, the one-commit-per-task rule is unchanged, and until that first commit lands
  the tree is not clean and no pass can freeze. When no `branch=` is
  supplied, the run never commits its own work on the pre-existing branch (the
  only commit it may make there is the approved resolution that establishes the
  starting revision); a supplied `branch=` that names it is the user's explicit
  choice and is recorded as such. **A post-ledger resume that begins
  after this initial-state step resolved does not re-enter it:** the run's
  starting revision and work branch are then
  recorded facts, so a supplied `branch=` is compared with the header's recorded
  work branch by the resume's declaration comparison "Workspace" defines — never
  re-resolved here from an existing branch's head — and a differing value is that
  comparison's declaration contradiction, not a new base. A resume of a stop
  taken before this step resolved — the branch-base stop and the dirty-tree stop —
  re-enters it: where both apply the base is applied first and the approved
  resolution on it, and otherwise the base or approved resolution the user
  chooses is applied here, as "Stop conditions" defines.
- **Write the capability declaration and the probe evidence**, after the initial
  version-control state is resolved and before the requirement ledger's content,
  the reuse inventory and the decision queue are built: enter
  the declaration in report §2 and its evidence-index entries in §7, with the
  probe outputs under `evidence/intake/`. The spec-documents probe's
  evidence-index entry carries, per selected document, the SHA-256 of the bytes
  the probe read — the revision its qualification actually ran against, never a
  later freeze value the evidence did not run against and never an empty
  revision; the frozen hashes the spec freeze read are recorded in the ledger
  header. For each
  capability probe, the revision cell carries the per-kind value
  `reference/artifact-formats.md` defines. A probe entry never names a
  revision the probe did not run against, it never carries a pre-resolution or
  stop-time observation, and it is never empty or a
  placeholder.
- **Staff intake.** Two fresh independent agents do the intake work: the
  **requirement analyst** owns the ledger's requirement content — the requirement
  table, the acceptance criteria and the rank — its Rulings table, the doc
  open questions (settled as rulings, carried into the decision queue, or
  determined as recorded gaps for report §16), and the
  **traceability matrix**; the
  **reuse/provenance auditor** owns the reference
  inventory and the header's `Reference manifest` field, the consistency
  checklist, the reuse inventory,
  the provenance rows, the dependency table, the target conflict inventory and
  the repo-ready skeleton. The
  orchestrator assembles the
  intake artifacts and records the declaration; it authors none of the
  role-owned content. Section-level ownership is fixed: the
  analyst owns the ledger's requirement table and the Rulings, and owns
  `traceability.md` — it initializes the matrix from the ledger in this phase and
  keeps the two records in step outside any pass, as Phase 3 states; it also owns
  `decisions.md` — it builds the queue at intake, and outside any pass it is the
  queue's writer for a decision item raised outside a pass (the Build
  no-authorable-check real block Phase 2 defines, whose row it writes in full,
  `Blocked requirements` cell included) and for every answer, recording the
  item's `Status`, `Answer used` and `What changed`, and updating `What changed`
  outside any pass when the answered item's build lands so it names the increment
  that actually built the requirement — while a pass remains the
  sole writer of the items it raises and of their `Blocked requirements` cell,
  and the analyst writes an answered pass-raised item's answer cells only, never
  that cell; the
  auditor owns the target conflict inventory and `reuse.md` — the reuse inventory,
  its existing-artifact table, its dependency table, the provenance rows and the
  consistency checklist — which it keeps current outside any pass, and it
  initializes the Manifest map in this phase for a target without version
  control; the planner
  authors the Plan section, on demand for an amendment outside any pass; the
  implementer appends the Task log, records the change-set record a target
  without version control requires (`reference/artifact-formats.md`), and keeps
  the Manifest record
  current as it lands work — and, in a run with no Build increment, the
  reuse/provenance auditor updates the rows of the created skeleton files it
  completes, in the outside-pass pre-gate step Phase 4 defines; the orchestrator
  owns the header's identity, declaration, initial-state and run-state fields
  (every header field except the `Reference manifest`), records the
  Increments table's `State`, `Requirements` and `Revision` cells outside any
  pass, and records the handoff baseline in the Manifest section outside any pass
  after the final clean pass, as `reference/artifact-formats.md` defines.
  The
  `Requirements` cell is the orchestrator's record of the Plan section's
  increment mapping — every requirement the increment claims, from the Phase 1
  base plan and every recorded amendment — and when a requirement is parked,
  re-mapped, or added to or removed from an increment, the orchestrator updates
  every affected cell outside any pass, in the same outside-pass step as the
  Plan amendment and before the next freeze; no pass writes the table. The
  `Revision` cell is the orchestrator's too: its value and writer rule are those
  `reference/artifact-formats.md` defines. The
  report's mirror sections follow
  the same section ownership outside any pass: the analyst owns §3, §4, §5 and
  §6; the auditor owns §9, §10 and §12; and the orchestrator owns §1, §2, §8,
  §11, §13–§17 and §7's non-pass entries — the run-level evidence (the intake
  probe, the goal, the per-change security-scan evidence and a fix increment's
  captured production run) and human sign-off evidence
  entries — as `reference/report-template.md` defines, while a pass
  writes only its own declared §7 entries. The orchestrator
  records §11 from the security/privacy scanner's recorded C4 capture that §11
  names, as `reference/report-template.md` §11 defines — never the pass's own C4
  capture, which is that pass's check. A role
  authors its own sections and no other role's; the one field-level exception is
  the header's `Reference manifest` field, which is the reuse/provenance
  auditor's — it creates each row with its freeze identity and capture time and
  removes a removed reference's row on the outside-pass route the resume's
  declaration rule in "Workspace" defines. Because the ledger is one mutable
  path, writes to it are serialized as the writer-discipline rule requires.
- Inventory the references (reuse/provenance auditor): hash or manifest their
  state by reference form; derive the **consistency checklist** (file and
  directory layout, naming conventions, document structure, CLI/API surface,
  visual design tokens, output and error format, architecture and layering) from
  the spec and the references, with the spec winning where it is explicit. The
  durable checklist records those dimensions,
  the merged reference expectation and the family determination; its per-line
  `Artifact state` / `Result` / `Ruling` cells hold the current assessment that
  the consistency reviewer records in its own pass record and the auditor copies
  into the durable checklist after each increment check and again whenever a
  ruling recorded in the fix loop changes a line's assessment — including a fix
  loop that opens no increment check — outside any pass and before the next
  freeze, never inside a live counted streak. The `Ruling` cell names the ruling
  the line's current assessment rests
  on, so a line assessed under a new ruling is never left carrying the old one. A
  pass never writes `reuse.md`, and the reviewer's pass
  record is the authoritative per-pass assessment.
- Inventory the target's conflicts (reuse/provenance auditor): every existing
  file in `target=` that conflicts with the doc's target state gets a row in the
  ledger's target conflict inventory — path, conflicting doc requirement, a
  disposition that is one of the values `reference/artifact-formats.md` defines,
  and its approval / evidence — and is left in place unless the doc itself
  requires the removal. For a file target, the target file itself is the existing
  file of the recorded file scope: when it exists and conflicts with the doc's
  target state it gets a row under this rule, and that row is the one the reuse
  rule's content-change route acts under; every existing artifact-root skeleton
  file (`README.md`, `LICENSE`, `.gitignore`, `.gitattributes`) and every
  existing `NOTICE` file also gets a row, with its disposition, its
  conflicting-requirement cell and its approval / evidence as
  `reference/artifact-formats.md` defines; no other file of the containing
  directory is inventoried. A supplied spec document that lies inside `target=`
  is never a row here: "Target declaration" makes it a read-only input that the
  run never adapts, replaces or removes, and the inventory leaves it out. A run
  with no conflicting file and, for a file target, no
  existing skeleton or `NOTICE` file records `none` in the inventory.
- Judge the existing artifact as a reuse source (reuse/provenance auditor): when
  `target=` already holds an artifact, every existing reuse candidate — for a
  directory target every file of the artifact's tree under `target=`, never a
  supplied spec document and never the repository's VCS metadata the Target
  declaration places outside the artifact's content; for a file
  target the target file — gets a
  row in the reuse inventory's existing-artifact section: path, disposition
  `reuse` / `adapt` / `replace` / `ignore`, reason, and the requirement or
  target-state obligation it serves. A supplied spec document that lies inside
  `target=` is not an existing reuse candidate: "Target declaration" carves it
  out as a read-only input, so it takes no row and no disposition, and the
  artifact's other files still take theirs. The other files of a file-target
  artifact
  scope — the artifact-root skeleton files and an existing `NOTICE` — are not
  reuse candidates: the target conflict inventory and the repo-ready skeleton
  rules govern them. This makes existing code one more reference
  to reuse or replace, as a recorded decision rather than a silent rebuild from
  the doc. The doc still wins: the disposition serves the doc's target state, and
  a file that conflicts with it also has a target conflict inventory row. The
  disposition is a reuse judgment, never a write by itself: an `adapt` judgment
  records that the file's substance should serve the target state with
  modification, but the content change it calls for is made only under that
  conflict inventory row's `replace (approved)` disposition and its recorded
  approval — a `keep` row cannot carry an in-place `adapt` (that pair is
  inconsistent, C5 fails while the two records disagree, and the auditor resolves
  it before the gate), and the run never rewrites a file under `keep`. A doc
  requirement to change an existing file's content, with no recorded
  approval, is the irreversible-or-destructive-action stop ("Stop conditions"),
  never a silent rewrite and never a decision item that lets the build continue;
  a doc requirement that removes the file is the `remove (doc-required)` route.
  A `replace` disposition records the judgment only; it neither removes nor
  overwrites the file, whose removal and replacement follow the target conflict
  inventory, "Constraints of the target" and the leave-in-place rule. A run with
  no existing artifact records `none`.
- Build the **requirement ledger** (requirement analyst): IDs, source, restated
  requirement, acceptance criterion (or the recorded proxy for an unverifiable
  requirement), evidence type, evidence pointer, rank, rank
  reason, state, rulings, and the `Unverifiable (proxy)` cell where the flag
  applies. The
  `Source` cell carries the source path, heading and position in the composition
  `reference/artifact-formats.md` defines.
- Initialize the **traceability matrix** (requirement analyst): `traceability.md`
  is written in this phase from the ledger, with every requirement row — ID,
  source, criterion, evidence pointer, state, rank, rulings and the
  `Unverifiable (proxy)` cell where the flag applies — plus the goal and non-goal
  coverage rows and their coverage / absence convention. Its layout is
  `reference/artifact-formats.md`; the matrix starts in step with the ledger and
  is never left for the first increment check to create.
- Build the **reuse inventory** (reuse/provenance auditor): for each reference
  candidate, `copy` / `adapt` / `imitate` / `ignore`, with a reason; provenance
  rows for what will be copied, and the why-changed note owed for each adapted
  copy. The existing-artifact section above is the same inventory's other table,
  with its own `reuse` / `adapt` / `replace` / `ignore` dispositions; the
  reference-candidate dispositions are unchanged. The inventory also carries the
  **dependency table** `reference/artifact-formats.md` defines, created here with
  an initial row for every dependency established at intake — each declared
  external dependency, and any dependency the frozen spec names — or recording
  `none`. A dependency chosen later in Build, a newly discovered lift's
  provenance row and a target-conflict row whose approval or evidence arrives
  mid-run are recorded the same way: by the auditor on demand, as a fresh
  independent agent outside any pass in Phases 1-4, before the next freeze, with
  its delegation recorded in report §15; a
  pass never writes these records.
- Build the **decision queue** (requirement analyst): each doc open question the
  analyst can settle and whose answer would change no requirement row becomes a
  ruling; a doc open
  question whose answer would add, remove or alter a requirement row is a real
  block — whether or not the analyst could settle it, a guess
  would change what gets built — and joins the queue as a decision item, with the
  affected requirement row or rows recorded and parked with it in the ledger's
  requirement table and the matrix — for an addition, one row per requirement the
  answer would add, each `Source` resolving to the spec's statement of the
  question — so its `Blocked requirements` cell names every row; a doc
  open question the analyst cannot settle whose answer would add, remove or alter
  no requirement row blocks no requirement and is a **recorded gap** in report
  §16 — the analyst determines the question, why no requirement row would be
  added, removed or altered, and the closure attempt, and the orchestrator
  records it in §16 — not in the queue; doc-silent detail follows the ruling
  rule. When the production probe
  establishes a named constraint (the canonical P8 rule in
  `reference/check-dimensions.md`), the analyst records the run-material decision
  item with blocked scope `none (run-material P8)` in the queue here at intake,
  carrying the probe evidence. The item the production probe establishes is
  raised here at intake, where the probe establishes it, before any gate pass —
  never at a pass as a route to cleaning it: a pass that raises one is not clean.
  A named constraint first established at a pass is recorded in §2 outside the
  pass in the fix loop before the next freeze, by the orchestrator, as "Rulings
  and decision items" states — the decision item itself is the pass's own declared
  queue write, which is why **that pass is not clean**, while the §2 record is
  never written by the pass and never between the two counted passes.
- Prepare the **repo-ready skeleton** (reuse/provenance auditor): `README.md`,
  `LICENSE`, `.gitignore`, `.gitattributes`; **where the run creates the
  `LICENSE`,** the auditor copies the family's
  LICENSE (the family defined in "References versus dependencies"), or MIT when
  no family exists, records the choice, the rationale and which references were
  treated as the family (or "no family") in its delegation record, and the
  requirement analyst records it as a ruling in the ruling ledger — its
  `Requirements` cell `none (run-level)` — with its rationale and cost if wrong.
  **Where the run copies the family's LICENSE, the copied text is taken
  material:** it takes a provenance row in the reuse inventory (source path, what
  was taken, `Changed` `none` for a verbatim copy, why changed, `License` and
  `NOTICE` cells) in addition to that delegation record and the ruling; the
  ruling records the license the artifact carries and is never a substitute for
  that row. An MIT default where no family exists copies nothing and takes no
  provenance row.
  **A `LICENSE` that already exists is not the skeleton's to create:** it is
  left in place as the create-missing-files rule below says, or replaced only
  under a `replace (approved)` row with its recorded approval and evidence, and
  the family/MIT copy above applies only where the run creates the file. The
  LICENSE ruling then records the license the artifact
  actually carries — the existing license, or the approved replacement — with the
  family comparison as information and never as a copy the run made; the
  artifact's actual `LICENSE` is the license the run's copied units are checked
  against either way. Never `git init`. The
  skeleton **creates missing files only**: a skeleton or `NOTICE` file that
  already exists is never created over or overwritten by the skeleton, and a
  skeleton file the run did not create is never "completed" by the build — for a
  file target its artifact-root skeleton rule and conflict inventory row govern
  it, and for a directory target an existing file that conflicts with the doc's
  target state is already in the target conflict inventory, is left in place
  unless the doc requires its removal, and is replaced only under a `replace
  (approved)` row with its recorded approval and evidence. Appending a required
  attribution to an existing `NOTICE` without removing existing content is not a
  replacement (the `keep` disposition's rule). The content of a skeleton file this
  run creates is completed as an artifact file and as the doc requires — by the
  implementer in a run with a Build increment (the file's creation and the LICENSE
  choice remain the reuse/provenance auditor's), and, in a run with no Build
  increment, by the reuse/provenance auditor in the outside-pass pre-gate step
  Phase 4 defines — and it reaches its gate-ready content — complete to what the
  doc requires, never a stub left for the gate to discover — before the first
  gate pass. After that it is an artifact
  file like any other: a not-clean pass may require a fix increment that changes
  it, exactly as a fix increment may change any artifact file, and the gate then
  re-runs against the changed revision with the streak reset. That fix route
  never relaxes the gate-ready-before-the-first-gate-pass requirement and never
  exempts a skeleton file from a gate check.
  On a version-controlled target these intake-created files are untracked when
  created: they are committed in the first commit the run makes on the recorded
  work branch — the first task's commit, recorded in the Task log with that task —
  and a run that created skeleton files and lands no task commit makes one
  skeleton commit before its first gate pass, recorded in the header's work-branch
  commit list: **the orchestrator makes that commit**, outside any pass, in the
  pre-gate step Phase 4 defines — after the auditor completes the files that step
  assigns it and before the first gate freeze — as a run-level commit, never a
  task commit or a pass output; the implementer makes
  only the task commits, and no pass writes the header. There is no other skeleton
  commit, and it is
  never a run commit on another branch. A run that created no skeleton file — for
  example a version-controlled target that already holds all four skeleton files,
  with every requirement parked at intake and no task commit landed — has nothing
  to commit: its tree is already clean, it makes no empty skeleton commit, and the
  freeze's run-accounted rule in `reference/check-dimensions.md` accepts the
  header's recorded starting revision with the header's work-branch commit list
  recording no run commit.
  Until the commit that carries created intake files lands, the artifact tree is
  dirty, and no pass can freeze. In a target without version control the same
  files carry the Manifest rows the initialization step below records from
  intake, so the first freeze's recomputation accounts for them; where the run has
  no Build increment, the auditor that completes a created skeleton file updates
  that file's Manifest row to the completed file's hash in the same outside-pass
  pre-gate step, before the first gate freeze, so a stale intake hash never
  reaches the freeze's comparison.
- **Initialize the Manifest map for a target without version control**
  (reuse/provenance auditor): write one row per existing file of the artifact's
  recorded file scope — every file recursively under a directory target, or the
  recorded file scope of a file target — with each file's SHA-256 taken at
  intake, plus one row for each repo-ready skeleton file the run creates and for
  the `NOTICE` when it creates one. This is a **declared intake step**: it is
  recorded in the Phase 0 exit and in the auditor's intake delegation record, and
  the rows are written to the ledger's Manifest section. It is never generated
  silently at
  a freeze and never left for the implementer's first change-set: an existing
  artifact's untouched files are covered by the map before the first freeze, and
  the implementer keeps the map current from the first change-set on; in a run
  with no Build increment, whose created skeleton files are completed outside the
  build, the reuse/provenance auditor updates each completed file's row in the
  outside-pass pre-gate step Phase 4 defines, before the first gate freeze, and
  the map's currency rule has that explicit route. A
  version-controlled target needs no map — its revision is the commit id — and
  the map never extends outside the recorded file scope.

**Exit.** All five intake artifacts exist — spec hash, ledger, reuse inventory,
decision queue, capability table — the traceability matrix is initialized from the
ledger with every requirement and coverage row and is in step with it, the reuse
inventory's existing-artifact section exists with a row for every existing reuse
candidate (or records `none`) and its dependency table exists with a row for every
dependency established at intake (or records `none`), its consistency checklist
records the dimensions, the merged reference expectation and the family
determination, the repo-ready skeleton exists (created here;
gate-ready before the first gate pass), for a target without version
control the Manifest map is initialized with a row for every existing file of the
recorded artifact scope and every intake-created skeleton file (and `NOTICE` when
created), and the initialization is recorded as the declared intake step by the
reuse/provenance auditor; the
ledger's
target conflict
inventory exists with a row for every existing conflicting file — for a file
target, the target file included when it exists and conflicts — and, for a file
target, every existing artifact-root skeleton file and `NOTICE` file (or records
`none`), the findings file is opened empty with its residue table header (it is
not one of the five intake artifacts), the
declaration was announced, the intake verdict is recorded, every doc open
question is settled by a ruling, queued as a decision item, or recorded as a gap
in report §16 (C11 verifies that accounting at every pass, as
`reference/check-dimensions.md` defines), any run-material
decision item the production probe established is in the decision queue, and the
intake staffing is recorded.

### Phase 1 — Plan

- Staff the phase with a **fresh planner agent** — a process agent outside the
  eight role agents, fresh, independent and holding no other role; it authors the
  plan and returns its delegation record with the plan, and the **orchestrator
  records it** in the process record — report §15, which
  carries the run-level and planner delegations; a pass agent's delegation is
  recorded in that pass's own `record.md`.
- The planner invokes the methodology framework's planning skill (`writing-plans`
  when the framework is present; a skip is recorded under the no-skip rule in
  `reference/capabilities.md`). This skill's increment, rank, no-descoping,
  per-task-check and `constraints=` rules govern the plan the framework skill
  produces; with no framework present, follow this section.
  **Superpowers is the default framework; another set is used only when
  Superpowers is absent.**
- Group requirements into **increments** — coherent groups that each deliver one
  demonstrable slice. Dependency order is the outer constraint; within a
  dependency-valid order, rank orders the increments, core first. Where grouping
  and rank conflict, dependency order wins.
- An increment never descopes a doc requirement: its claimed requirements are met
  against the requirement's ledger acceptance criterion in full, and "working" means the criterion
  is met, not a happy-path demonstration of a narrower behavior.
- Give each task its check — a failing test the independent test designer will
  author for a code-producing task, a static validation or recorded walkthrough for
  a prose or configuration task, or a recorded human sign-off for a requirement
  that closes on one — a verification command (`n/a (human sign-off)` for a
  sign-off check) and a commit or change-set. A code-producing requirement that
  closes on a recorded human sign-off still takes its RED→GREEN failing test as
  its build check; the sign-off is that requirement's acceptance check — recorded
  on its build task or on a separate acceptance task — and never replaces the
  failing test. A separate acceptance task lands no artifact change: it takes no
  commit and no change-set, and the plan gives its commit-or-change-set entry the
  value `n/a (human sign-off acceptance)` — the value the Task log's
  `Commit / change-set` cell rule in `reference/artifact-formats.md` defines —
  while the build task keeps its own commit or change-set and its kind's check,
  unchanged. **A task's kind is read from its landed commit or change-set,
  never from the plan's label alone:** a task whose landed commit or change-set
  changes the artifact's executable source — code that runs under the artifact's
  host or interpreter — is code-producing, whatever the plan called it, so its
  check is a failing-then-passing test the independent test designer authors and
  the implementer makes pass, and its increment takes the mandatory runner; a task whose landed
  change-set changes no executable source is the prose or configuration case. The
  plan's label is the prediction the verifier's code review and C12 audit against
  that landed fact, and a misclassified task is re-classified and its check
  supplied before its increment closes (C12's code-classification rule). The plan
  names which path each task takes and records
  every recorded `constraints=` limit, marking which bound a task or its check,
  which bound only the production verification, and which bound neither and are
  the run-level marking that names the run scope the limit bounds. Every non-parked
  requirement maps to at least one task; a parked requirement is recorded as
  parked with its decision item and maps to no task — a requirement parked
  behind a human-sign-off decision item maps to no task while it is parked, and
  once the item is answered it is non-parked, maps to its build task, and is
  `implemented` only on the post-build sign-off that P3's sign-off revision rule
  accepts — unless a later real block re-parks it under P6's re-block case, when
  the planner records it as parked with the new item, outside any pass.
- A pure-refactor increment may claim no requirements. It is judged on
  regression only (P5) in its Prove — the regression guard re-runs the
  accumulated proven set, which still passes, with a ruling recording why the
  increment exists; P5 is the increment's only new requirement-level Prove claim,
  and the canonical increment-check clean rule in `reference/check-dimensions.md`
  still requires every in-scope Prove row, the accumulated set's rows holding
  over that set.
  "Regression only" scopes the increment's own claim set (empty), never the
  Check: the whole-artifact Check C1–C12 still runs, and every dimension must be
  green before the increment closes.
- **Interruption re-entry.** An interruption after the spec froze but before the
  plan is saved leaves no task to resume from: the same-target resume re-enters at
  the first incomplete step — the remaining Phase 0 intake work where intake had
  not exited, otherwise this phase at the first plan step not yet recorded — and
  re-verifies any in-flight planning or intake work before it counts; it never
  resumes from a task, re-freezes the spec set, restarts the run or opens a new
  one. The resume records the takeover as "Workspace" defines.

**Exit.** Every requirement is either mapped to an increment and task or parked
with a decision item; only non-parked requirements must map. The plan is saved
in the ledger's Plan section and read back. P1's plan-mapping rule in
`reference/check-dimensions.md` verifies the mapping at the gate pass. Every
unresolved doc question is classified by the canonical rule in "Requirements,
evidence and rank" and "Rulings and decision items" — settled by a ruling, a
decision item, or a recorded gap — and those sections govern that
classification; this exit adds no separate classification.

### Phase 2 — Build (per increment, serial by default)

- Staff the increment's Build roles with **fresh agents**, and record each Build
  delegation in the increment's **Build delegation record** — the increment
  record the ledger's Increments section carries — one row per Build role staffed
  (the implementer, the independent test designer and any other Build role), with
  the fields `reference/artifact-formats.md` defines for that record. The
  orchestrator writes the record outside any pass when the
  increment's Build is staffed and updates it when a same-increment repair is
  re-staffed; it is the record P10 reads for the test designer's delegation and C12 audits
  for every Build role. The independent test designer is staffed in every Build
  increment, including one whose tasks produce no durable test to author: its row is
  present and records that outcome in the row's fields
  (`reference/artifact-formats.md` defines them), never dropped for having
  nothing to author. No pass writes it, and a Build role staffed without a
  recorded delegation is a C12 process-compliance failure while P10 has no
  delegation record to close on (the exception is the run with no durable test and
  no Build increment — hence no Build delegation record — which closes P10 on the
  auditor's `no test introduced — P10 not applicable`, as
  `reference/check-dimensions.md` P10 defines; a run that staffed a Build
  increment is never that exception).
- **Increments run strictly sequentially; within an increment the default is
  serial.** Parallel work inside an increment is allowed only with provably
  disjoint write scopes, with the evidence for that disjointness recorded in the
  process record, and never across increments; anything sharing a mutable path is
  serialized as the writer-discipline rule in `reference/capabilities.md`
  requires.
- **Invoke the framework's execution and TDD skills when the framework is
  present.** The build runs under `executing-plans` or
  `subagent-driven-development`, and the RED→GREEN loop under
  `test-driven-development`; a skip is recorded as an explicit decision with its
  reason under the no-skip rule in `reference/capabilities.md`, and a recorded
  skip remains a process-compliance finding until the skill is invoked at the
  re-performed step — recording it never makes the step compliant. A framework
  skill whose step this run does not have — no code-producing task, so there is
  no RED→GREEN step and no diff for code review — is mapped to no step and
  recorded by the planner as `no step in this run`; its validity is audited from
  the run's landed commits and change-sets, never from the plan's label alone
  (C12's code-classification rule), and that
  record is not a skip and not a process-compliance finding, and it never applies
  to a step the run has. This skill's
  role separation, serial increments, test authorship and evidence rules govern
  the work those skills direct; with no framework present, follow this section.
- A code-producing increment requires a runnable test entry point: when the
  target has none, the first code task adds a **minimal runner** and records it
  (see `reference/capabilities.md`). A minimal runner is **execution
  infrastructure, not a durable test**: it discovers and runs the independent test
  designer's tests and reports pass or fail, and it contains no assertion and no
  test case of its own. The implementer may add it; a runner that contains an
  assertion or a test case is a durable test, and the implementer neither authors
  nor modifies it. The runner is added before the designer's first failing test is
  run. Where the runner and the durable test are separate units, the first code
  task's first step is the runner, recorded in the Task log, and the designer's
  test then runs through it. For a file target whose durable test is embedded in
  the target file, the recorded region's authorship, its baseline ordering and
  the runner's placement are what the embedded-test-region ordering rule's
  canonical statement below states. For a
  file target that runner and
  its durable tests live inside the recorded file scope, as "Target declaration"
  states; a separate runner or test file is never added outside it, and where one
  would be needed the file target is invalid and takes the file-target stop
  "Stop conditions" defines, never a scope widening. **The runner
  sits in the implementer's region of the target file, outside the recorded
  embedded test region.** This is the embedded-test-region ordering rule's one
  canonical statement: the designer authors the recorded embedded test region
  first and its baseline is recorded before the implementer's change, and the
  runner is placed as this rule states. The implementer adds it there, so the
  region stays the designer's and P10's reading of that region shows no
  implementer change inside it. A runner that can only live inside the recorded embedded test region is
  authored there by the independent test designer, the region's author, and never
  by the implementer, whose change-set, read outside that region, leaves the
  region at its recorded baseline.
  Recording a
  runner's absence is never a path to
  building code without a runnable check, and the recorded-absence fallback is
  superseded for code tasks: an absence record with a closure attempt never
  substitutes for the check. Where no runnable check of any kind can be added or
  run for a code-producing task, the run does not build that code unchecked. A
  tooling or access limit that prevents adding or running the check is the
  access stop under "Stop conditions"; where no runnable check can be authored
  even with full access, the requirement is a real block — the run cannot
  establish its check and holds no authority to waive it — and becomes a decision
  item that parks it: the requirement analyst, the queue's outside-pass writer,
  records the item in the decision queue in full — its `Blocked requirements` cell
  naming the requirement — outside any pass; no task builds that code; the
  analyst records the parked state and the item's pointer in the ledger table and
  the matrix in the same outside-pass step; a fresh on-demand planner records the
  requirement in the Plan section as parked with the item, outside any pass,
  before the next freeze; and the orchestrator updates every affected
  Increments `Requirements` cell in the same outside-pass step. Neither route is a
  recorded gap, and neither permits the code to be built without its check.
- Per task: for a code-producing task the **independent test designer** writes
  or extends the accepting check first (after the minimal runner is added, where
  the runner and the durable test are separate units; for a file target whose
  durable test is embedded in the target file, the recorded region's authorship,
  its baseline and the runner's placement are what the embedded-test-region
  ordering rule's canonical statement above states); the implementer watches it
  fail (RED), implements the minimal change to green, commits or lands the
  change-set, appends the ledger line, and scans the change for sensitive
  information — a
  non-independent hygiene pre-check that never satisfies the security/privacy
  scanner role. A prose or configuration task has no RED: its check is a static
  validation or a recorded walkthrough, named in the plan. An adapted copy gets
  its provenance row and a short note at the unit saying what changed and why. A
  copied or adapted unit that requires attribution also lands or updates the
  artifact's NOTICE, recorded in the reuse inventory; C3 remains the independent
  check.
  The implementer neither authors nor modifies a durable test; a pre-existing
  durable test the run neither authored nor modified is admitted only when its
  provenance is recorded and the implementer did not modify it. For a file
  target whose durable test is embedded in the target file, the test unit is the
  recorded embedded test region — the marker or section identified in the plan —
  not the file: the designer authors or modifies that region, and the region's
  state as the designer leaves it is the recorded **embedded-region baseline**,
  returned as the designer's delegation evidence and recorded in the increment's
  Build delegation record (`reference/artifact-formats.md`) outside any pass,
  before the implementer's change begins. The implementer's change-set for P10
  is the task's recorded commit or change-set read outside that region; the
  region at that commit or change-set equals the baseline, and a difference
  inside it is an implementer change that fails P10. In a target without version
  control that change-set is the task's **change-set record** in the Task log —
  its embedded test region entry gives the region's SHA-256 before and after that
  change — as `reference/artifact-formats.md` defines, so P10 reads the region at
  the change-set from the record. P10's reading is taken at
  the region, with that comparison recorded, while the rest of the file stays
  implementable.
- Before the increment is build-complete, the fresh **security/privacy scanner**
  scans every change or change-set in the increment and records its own evidence
  as a captured output under the increment's Build evidence directory,
  `evidence/<increment>-build/` — never a pass directory. Each capture is one
  file named `<SCOPE-ID>-<seq>.<ext>` with the scope ID `SCAN-<n>` (so
  `SCAN-1-1.<ext>`; `<n>` is the run-global ordinal of the run's scan captures,
  as `reference/artifact-formats.md` defines), covering the increment and the
  change-set or commit it scanned; the orchestrator records its report §7 entry
  outside any pass as a run-level non-pass entry naming that path and the
  scanned revision or change-set. The implementer's per-task scan is never that
  evidence.
  **The increment check's own
  C4 capture is the pass's own evidence and never this one**: the Build scan is
  never offered as, adopted as or substituted for the pass's C4 result or
  evidence, and a pass captures nothing into `evidence/<increment>-build/`.
- Under version control: one commit per task that lands a change on the work
  branch recorded at intake, no history rewriting, with the intake-created
  repo-ready skeleton files landing in the first task's commit — or, where the
  run created skeleton files
  and lands no task commit, in its one skeleton commit — and
  recorded in the Task log with that task when it is a task commit. **Every task
  commit, and — where the run created skeleton files and lands no task commit —
  the run's one skeleton commit, is also recorded in the header's
  work-branch commit list — the run-accounted account the freeze rule reads — by
  the orchestrator, the writer of the header's identity, declaration,
  initial-state and run-state fields, outside any pass: it mirrors the
  commit the Task log line names into the list in the same outside-pass step as
  the increment's Increments row (`State` and `Revision` cells, the `Revision`
  value `reference/artifact-formats.md` defines) and before the
  increment check's freeze, so the before-next-freeze timing is met, and the run's
  one skeleton commit — where the run created skeleton files and lands no task
  commit, so no increment row
  step exists — is made and recorded there by the orchestrator in the pre-gate
  step Phase 4 defines, outside any pass and before the run's first gate pass. The
  implementer names the commit in the Task log line it appends and never writes
  the header; the header list's task-commit entries, the Task log's task-commit
  lines and the Increments table's `Revision` cells agree, its one skeleton-commit
  entry — where the run created skeleton files and landed no task commit — is the
  run-level skeleton commit with no task line, and C12 audits
  both.** A separate sign-off acceptance task is not one of these tasks: it lands
  no change, so it takes no commit, contributes no entry to the header's
  commit list, and its Task log line's `Commit / change-set` cell carries the
  `n/a (human sign-off acceptance)` value `reference/artifact-formats.md`
  defines. Without
  version control: one applied
  change-set per task that lands a change and the ledger's Manifest section updated, the
  intake-created skeleton files landing in the first task's change-set with the
  rows the intake initialization recorded, every file the change-set adds or
  changes getting its row as it lands, and the change-set recorded by the
  implementer as the Task log's **change-set record** — the paths added, changed
  and removed with each path's before and after SHA-256, and, for a file target
  whose change touches the target file, the embedded test region's before and
  after hash — as
  `reference/artifact-formats.md` defines. The record is the landed history P3
  and P10 read; the Manifest map stays the current-state map, and the
  change-set record is never rewritten.
- Keep going: no check-ins between increments. The report is the record.

**Exit.** The increment is **build-complete** — every change committed or landed,
the tree clean, nothing in flight, no background implementation still running,
the security/privacy scanner's per-change evidence recorded under
`evidence/<increment>-build/` and its report §7 run-level entry recorded by the
orchestrator outside any pass, every requirement a task in this increment closes
on a human sign-off carrying its captured sign-off under the same directory with
its report §7 entry recorded by the orchestrator outside any pass, a captured
production run where the fix increment makes one, under the same directory with
its run-level §7 entry recorded the same way, and workspace
scratch and generated debris from the increment removed with the removal and the
workspace listing C10 reads at the increment check recorded in report §17,
outside any pass (C10). The tree-clean condition applies over the recorded artifact scope: in a
version-controlled target, no uncommitted change and no untracked file in that
scope, under this section's commit route; in a target without version control
there is no version-control clean state, so the condition is the Manifest's
currency over that scope — the Manifest section updated for every file each
landed change-set added or changed, so that a recomputation shows no
artifact-scope change the run did not record: every row's file present at its
recorded hash and every artifact file carrying a row. The non-VC route supplies
that equivalent and never relaxes the version-controlled clean-tree condition. A
build-complete increment is not closed: only a green increment
check closes it.

### Phase 3 — Increment check (per increment)

Fresh **verifier**, **regression guard**, **consistency reviewer**,
**reuse/provenance auditor** and **security/privacy scanner** run against the
build-complete increment, with a fresh **C12 process checker** outside the eight
roles holding no role. Phase 3 is **Prove and Check**: the Prove is scoped and
cumulative, the Check is whole-artifact; each Check dimension is checked by the
checker named in `reference/check-dimensions.md`.

- **Freeze first, as every pass must.** The increment check is a pass, though
  not a gate pass, so its
  first act is its output declaration at its freeze: it freezes the increment's
  revision — in a version-controlled target the **frozen commit**, the head
  commit of the work branch the ledger header records; in a target without
  version control the **manifest identifier** over the ledger's Manifest map —
  and verifies **that** revision only, by the freeze method Phase 4 states and
  `reference/check-dimensions.md` defines. The freeze also recomputes every
  ledger-header-recorded spec document's hash, and a recorded document that no
  longer matches its frozen hash — or is absent where the header records it — is
  the mid-run spec-change stop, as that rule defines. Record the frozen revision in the pass
  record, `evidence/<increment>-<attempt>/record.md`; when the check is green, the
  orchestrator records it as the revision of the increment's `closed` row
  outside the pass. Artifact-tree immutability, the pre-verdict freeze re-check,
  expiry and freeze failure are the pass rules `reference/check-dimensions.md`
  defines; the increment check carries no gate pass number and opens no counted
  window, so its expiry consumes no pass number and resets no streak. **Before
  its verdict is recorded it repeats the freeze comparisons and recomputes every
  ledger-header-recorded spec document's hash** — the
  `HEAD`-equals-frozen-commit comparison, the work-branch identity comparison and
  the clean-status check in a version-controlled target, the recomputed Manifest
  map and identifier in a target without version control, and the recorded
  spec-document hash comparison — by the same method and
  with the same outcome as the gate pass's pre-verdict repetition, as
  `reference/check-dimensions.md` defines; the writer-based outcome a
  freeze-comparison mismatch takes, the mid-run spec-change stop a spec-document
  mismatch takes and the rule for a mismatch with an additional cause are that
  rule's and govern here. An expired
  attempt — a freeze failure included, since a freeze failure takes the expiry
  outcome — is never counted as a check result, and the increment stays not
  closed: the whole increment check re-runs with fresh agents as a new
  `<increment>-<attempt>`. An expired attempt never closes an increment. A
  **not-clean** attempt is different: it records `not clean` in its own
  `record.md` with the findings and decision items it raised. Two not-clean
  causes need no Build work of their own: a decision item the pass raises, which
  the pass records in its own `record.md` and in the decision queue as its
  declared output and whose blocked requirements are parked outside the pass
  before the next freeze as "Rulings and decision items" states, and a ruling
  the Check needs that the run has not recorded, which the requirement analyst
  records in the fix loop before the next freeze. For either cause the increment
  check alone reruns, as "Rulings and decision items" and
  `reference/check-dimensions.md` define, and neither cause by itself opens a
  fix increment. A not-clean attempt whose findings require a fix returns the
  increment to Build or opens a fix increment.
- **Prove (scoped, cumulative):** run the increment's claimed requirements'
  checks and re-run every previously proven requirement's checks. Capture the
  output into the evidence index and update the matrix — the increment check's
  state-and-evidence record inside its declared pass-scoped outputs, as
  `reference/check-dimensions.md` defines. Never judge an unstarted requirement.
  Where one re-run serves both an original increment's whole-increment re-check
  and a fix increment opened from that increment's check, the run's in-scope
  Prove set is the **union** of the original increment's claimed requirements,
  the fix increment's claimed requirements — including an answered decision
  item's unblocked requirement — and the accumulated proven set; the union is
  never narrowed to one increment's claim set, and the fix increment is recorded
  `closed` only when that same re-run judged every requirement it claims.
  Every Prove command runs in a disposable copy of the artifact or with every
  output, cache, snapshot and temp path redirected outside it, as Phase 4 states,
  so an ordinary test runner's writes cannot touch the artifact.
  The verifier's Prove includes an independent code review of the increment's
  revision and diff — the framework's code-review skill when the framework
  provides one, otherwise a fresh-agent review of the diff against the doc, the
  acceptance criteria and the hermeticity rule for acceptance tests (no real
  external services; only the isolated production verification may use them) —
  and its findings enter the same fix loop. That review also classifies the
  landed revision and diff against the plan's task kinds — which tasks changed
  the artifact's executable source — and a task whose landed commit or change-set
  changes executable source but carries no test-designer-authored
  failing-then-passing check is a
  review finding that enters the same fix loop; the code-review and
  `test-driven-development` steps are never `no step in this run` for it (C12's
  code-classification rule). The pass records that invocation in
  its own `record.md` — the skill invoked and the evidence it returned, or the
  recorded skip — as the pass record `reference/artifact-formats.md` defines, and
  C12 audits it there. The
  reuse/provenance auditor takes the P10 test-provenance reading within the
  Prove; the verifier's Prove covers P1–P4, P6–P7 and P9 — P5 is the regression
  guard's row and P8 is the gate pass's row, evaluated only in Phase 4.
- **Check (whole artifact):** every dimension C1–C12 in
  `reference/check-dimensions.md`, over the whole artifact and the workspace and
  run state that dimension concerns as it stands at that point; each dimension is
  checked by its named checker.
- Any failure returns the build-complete increment to Build or opens a fix
  increment in Phase 2. A failed Prove of the current increment's claimed
  requirement resumes at that task's action step — the task line in the ledger's
  task log whose check failed, in the current increment's Build. A Prove failure
  on a previously proven requirement — a regression, including the regression
  guard's P5 failure — has no task line in the current increment and is not
  resumed in the closed increment that proved it: it is fixed by a new repair
  task in the current increment's Build, or in a fix increment,
  and the whole increment check re-runs. The Increments row follows that route
  outside any pass: when the repair is taken in the increment's own Build, the
  orchestrator records that row `open` again — a
  `build-complete` row returns to `open`, while a `closed` row never reopens and
  that increment's ledger rows are never rewritten to an open state — and when
  the repair is delegated to a fix increment, the row stays `build-complete` and
  is closed by that fix increment's check or the shared re-run, as below; the
  repair is a new task line. A failed Check
  dimension is a property of the whole artifact, not of one task line: it opens
  a fix increment scoped to that dimension (or returns the increment to Build),
  and then the whole increment check re-runs. A fix increment opened here is
  verified by that same whole-increment-check re-run: that green re-run is the
  fix increment's check, and the orchestrator records the fix increment's
  `closed` state in the ledger's Increments table outside the pass, alongside the
  original increment's close when the re-run is also that increment's own check —
  one check, and no separate check for the fix increment. That re-run's scope is
  the union the Prove bullet states, never narrowed to the original increment's
  claim set, so a requirement the fix
  increment claims is judged by the re-run that closes it. A fix increment opened
  from a gate pass goes through its own Phase 2 Build and Phase 3 increment check,
  and closes only on that green check. **Two
  failed attempts at the same check for the same reason, then stop and ask.**
- **After the check, the ledger table follows the matrix — outside the pass.**
  The check records the proved requirements' state and evidence pointer in the
  matrix; it writes no ledger row. Once the pass has ended — after every
  increment check, green or not — a fresh **requirement analyst** (the section
  owner) records those same state and evidence-pointer cells in the ledger's
  requirement table for each requirement the check proved, and the parked state
  and decision-item pointer — in the matrix and in the ledger table — of each
  requirement parked in the fix loop, in serialized writes outside any pass.
  These writes precede the increment's `closed` record and the next gate freeze;
  they are not pass writes and no pass may make them, and they keep the ledger —
  the resume record — in step with the matrix. The analyst also records, in the
  same writes, the coverage state (`covered` / `holds`) of each goal and non-goal
  row that P7 confirmed, in the ledger's requirement table and the matrix; a
  coverage row P7 has not confirmed stays `pending`. When no increment check has
  run, the first confirmation comes at a gate pass: that pass is not clean, and
  the analyst records the confirmed state the same way outside the pass from
  that pass's own P7 record before the next freeze — a record update, not a
  build increment — as `reference/check-dimensions.md`'s P7 no-increment
  recovery defines; no pass writes a coverage row.

**Exit.** Green, at the frozen revision the check took at its freeze, with the
ledger's requirement table in step with the matrix for
every requirement the check proved and every requirement parked, and every
coverage row P7 confirmed recorded in both; the increment is
then **closed** at that revision, which the orchestrator records in its
Increments row outside the pass. Otherwise it is not closed: an expired attempt
re-runs the whole increment check with fresh agents as a new
`<increment>-<attempt>`, and a not-clean attempt follows this phase's not-clean
route.

### Phase 4 — Gate pass (two consecutive clean passes)

**Enter only when every increment is closed, the report already holds every
pre-pass claim C9 and C11 assess — the report's substantive sections and the
evidence index as they stand at entry; a pass's own declared §7 entries are its
declared outputs and are assessed in the same pass — the repo-ready skeleton is
gate-ready (complete as the doc requires), and workspace cleanup is complete and recorded (C10).** A run
with an increment not closed is still in Phase 2/3, whatever the gate would say.

**A run with no Build increment takes the outside-pass pre-gate step before its
first gate pass.** Where no Build increment runs — as when every requirement is
parked at intake — no build-complete exit performs an increment's cleanup or
completes a run-created skeleton file. Before the first gate pass, outside any
pass, one step produces that entry state and records it: the orchestrator
removes the workspace's scratch, temp and generated debris and records the
removal and the workspace listing in report §17 — the cleanup record C10 reads
at that pass and the listing of the cleanup this step performed, while the
gate pass's own pre-pass listing is the C10 checker's, as §17 defines — and the reuse/provenance auditor completes
every skeleton file the run created to its gate-ready content (complete to what
the doc requires, never a stub), recording the completion in report §12 and, in a
target without version control, updating each completed file's row in the
ledger's Manifest map to the completed file's hash so the map describes the tree
as it now stands. Where the run created skeleton files and lands no task commit,
the orchestrator then makes the run's one skeleton commit on the recorded work
branch in the same outside-pass step and records it in the header's work-branch
commit list: a run-level commit, never a task commit or a pass output, the
implementer making only the task commits and no pass writing the header. The
step runs after Phase 1's exit and, in that order, before the first gate freeze —
the completion and the Manifest update before the skeleton commit, and the commit
before that freeze — never during a pass, and it never exempts this run shape
from C10, from the gate-ready requirement above, or from any gate check. Where
the run created no
skeleton file, the auditor records that outcome in §12 in place of a completion,
the map takes no skeleton row for one, and no skeleton commit is made.

A pass is one full Prove plus one full Check over a frozen revision, run in a
fixed order: **freeze revision → Prove (including production verification) →
Check → verdict**. Fresh agents staff every pass: the **verifier** and
**regression guard** run the Prove — with the **verifier** taking the
production-execution evidence (P8 is the verifier's gate row), the independent
code review and P1's spec-completeness reconciliation of the ledger's row set
against the frozen spec, and the **regression guard** taking P5 — and the
**reuse/provenance auditor** takes the P10 test-provenance reading; each
Check dimension is checked by the checker named in
`reference/check-dimensions.md` — C2, C5 and C11 by the **consistency
reviewer**, C3, C7 and C8 by the **reuse/provenance auditor**, C4 by the
**security/privacy scanner**, and C1, C6, C9 and C10 by the **verifier** — with
a fresh **C12 process checker** outside the eight roles for C12. No agent carries
a role from the build or from another pass.

**What a pass may write.** The pass write scope, the pass's end, the
stop-abort, interruption, expiry and resume rules, the rule that the report's
substantive sections are not pass outputs, and the rule that the durable ledger,
matrix and evidence index are the record a pass audits, never evidence it adopts,
are defined normatively in `reference/check-dimensions.md`; they govern here. A
pass's outputs are its own: they never supply evidence for another pass or satisfy
another pass's claim, and no pass may reuse, copy or cite another pass's evidence
as its own result or claim, or overwrite it; a pass's evidence is re-captured,
never recalled, and none of the recorded entries substitutes for the pass's own
re-run and capture. §13 is assembled as `reference/report-template.md` §13
defines.

- Freeze: take the revision — in a version-controlled target the **frozen
  commit**, the head commit of the work branch the ledger header records (the
  branch created or checked out at intake), taken at this freeze; in a target
  without version control the manifest identifier over the ledger's Manifest map
  — and verify **that** revision only. In a target without version control the
  freeze recomputes every path in the Manifest map against the artifact tree,
  rejects a row whose hash does not match, a row whose file is absent from the
  tree and a file present in the tree with no row, and records the comparison and
  the recomputed identifier in the pass's evidence. The tree it checks is the recorded
  artifact scope the Target declaration defines — the same artifact tree Phase 0's
  intake resolved — and for a file target it is never every file of the
  containing directory. In a version-controlled target the freeze
  requires the artifact tree to be **at** the frozen commit, on the recorded work
  branch, and clean: it records the frozen commit's id, the checked-out `HEAD`
  commit id of the work tree the artifact sits in, and the checked-out branch
  identity of that work tree (the branch name — for example
  `git symbolic-ref --quiet --short HEAD` — or the harness's equivalent), and
  requires the `HEAD` to equal the frozen commit and the branch identity to
  equal the work branch the ledger header records, with no detached `HEAD`. A
  clean tree on another commit — a branch or worktree switch between passes, or
  a detached `HEAD` at another commit — is a mismatch; a detached `HEAD` at the
  frozen commit, or another branch checked out at it, is not the recorded work
  branch and is a mismatch too. It also requires a clean artifact tree at the
  frozen commit: no uncommitted change in the artifact scope, untracked files
  included. The `HEAD`-equals-frozen-commit comparison, the branch-identity
  comparison and the clean-status check over that scope are all recorded in the
  pass's evidence and together are the freeze's proof; none of the checks
  substitutes for another. The freeze also recomputes every
  ledger-header-recorded spec document's SHA-256, after it takes the revision and
  before any Prove or Check work, and records the comparison and its result in
  the pass's evidence. The freeze failure and its expiry outcome, its narrow
  supplied-spec-document exception, the mid-run spec-change stop a recorded
  document's mismatch takes, the run-accounted determination and the
  external-change stop a frozen commit that fails it takes (the three commits it
  accepts and the outcome for one that is none of them), the account check in a
  target without version control, the between-pass revision comparison and the
  re-establish-clean-state route outside any pass are defined normatively by the
  freeze rule in `reference/check-dimensions.md`, and that rule governs here.
  **The run-accounted reset's prohibition belongs to the streak rule in
  `reference/check-dimensions.md`, and that rule governs here.** The artifact
  tree is immutable for the duration of the pass: every change to it **ends the
  attempt**, and who wrote it decides the outcome — a change the run's own command
  or a leaked background process wrote expires the attempt (`expired — no
  verdict`), while a change the run did not make aborts it under the external-change
  stop (`aborted by stop — no verdict`, with the stop record the pass write scope
  requires, written immediately after the abort, outside the pass); in both, the
  attempt is uncounted and takes no verdict. Every Prove
  and Check command — and the Phase 0 test-runner probe — runs in a disposable
  copy of the artifact, or with every output, cache, snapshot and temp path
  redirected outside it, so that an ordinary test runner's writes cannot touch
  the tree; the method is recorded, and a command that writes into the tree is a
  change that expires the pass. An attempt that expires here takes the
  pass-number and expiry outcome the pass-number bullet below states.
  A change the run's own command or a leaked background process wrote is a run
  defect fixed in the fix loop before the gate reruns; a change the run did not
  make — whether or not the user authorized it — is outside the run's authority
  and is the external-change stop, so the pass does not continue against a tree
  the frozen revision no longer describes. The disposable copy is made outside the artifact
  and the workspace and discarded; it is not a pass output. The frozen
  spec set is immutable for
  the whole run, and its hash is recomputed at every freeze and again before
  every verdict: a change to it is the mid-run spec-change stop "Stop
  conditions" defines, never a pass expiry and never the external-change stop,
  even where the changed document also lies inside the artifact tree the rule
  above covers, as C6 and "Target declaration" state.
- Prove (total): every requirement in a terminal state. Implemented
  requirements re-run their checks; parked ones are named with their decision
  item. No requirement is skipped.
- **Production verification** (part of the Prove, before the Check; as
  applicable): the required production run and its methods are defined
  canonically by the **P8 — production (gate)** *Must reach* in
  `reference/check-dimensions.md`; that definition governs here, including the
  production-scale load where meaningful and its production-method
  prohibitions, and the methods are not restated here.
  If the only host is production, record the constraint and use the reduced
  verification. Every recorded `constraints=` limit that bounds the production
  verification is recorded in the pass's own P8 record together with where it was
  applied; §8 is never written by a pass, and its run-close record carries it,
  assembled in Phase 5 from that pass record — never between the two counted
  passes — as Phase 5 and `reference/report-template.md` §8 define. §8 also
  carries every task- or check-bounding limit and every run-level limit — one
  that bounds no task, check or production run — with where each was applied,
  mirrored from the Plan section's recorded markings — a durable-record mirror,
  not a new pass claim — so §8's every-recorded-constraint record has all of its
  sources; `reference/report-template.md` §8 defines them. The **P8 outcome**, the named-constraint route, what is
  never a constraint, and the production row's `Evidence` forms are defined
  canonically by the **P8 — production (gate)** definition and the clean verdict
  in `reference/check-dimensions.md`, with §2 in
  `reference/report-template.md`; those definitions govern here. The pass's own
  P8 evidence is its own record and captured evidence.
- Check: every dimension in `reference/check-dimensions.md`, over the whole
  artifact and the run's materials.
- Verdict: the pass's own verification result — `clean`, `not clean`, or
  `expired — no verdict` when it expires, as the freeze rule states; it is the
  pass record's result, not the orchestrator's gate verdict. The canonical definition, what closes every row and
  dimension, how a defect and a process-compliance failure are handled, where a
  pass records the findings it raises, and the residue rule are in
  `reference/check-dimensions.md`; they govern here, and a pass is clean only as
  that canonical clean verdict defines it — including its terminal-requirement
  condition and its no-decision-item and no-new-finding conditions. A decision
  item the pass raises
  makes that pass not clean, as "Rulings and decision items" states; a new
  finding it raises makes the pass not clean and enters the fix loop, while a
  defect already recorded as `open` residue in `findings.md`, still the same
  defect, may
  be noted without making the pass not clean (a `closed` entry that recurs is a
  new finding, never the known residue). Before the verdict is recorded, the
  pass repeats the freeze comparisons and recomputes every
  ledger-header-recorded spec document's hash: the comparisons it takes, the
  writer-based outcomes a mismatch takes, the mid-run spec-change stop a
  spec-document mismatch takes and the rule for a mismatch with an additional
  cause are defined normatively by the pre-verdict repetition rule in
  `reference/check-dimensions.md`, and that rule governs here; they are not
  restated in this phase. The
  repeated comparisons and their results are recorded in the pass's evidence.
- A not-clean pass creates fix increments where a defect must be fixed and
  returns to Phases 2-3 — after its final act, the orchestrator records each fix
  increment in the ledger's Increments table, and the fresh on-demand planner
  records the Plan-section amendment, before the next freeze, outside the pass,
  and the defect is fixed in the run whenever it can be. A decision item the pass raises
  needs no build increment: any blocked requirements are parked in the fix loop
  as "Rulings and decision items" states, a run-material item records its scope
  there instead, and the gate reruns with the streak reset. Only a defect that
  cannot be closed, with its closure attempt recorded, enters the findings file.
- An item answered while the run is active, including an answer that arrives
  during a pass, follows "Rulings and decision items" — where "while the run is
  active" is bounded there to an answer arriving before the second counted clean
  pass completes; the gate does not close until any fix increment the answer
  unblocked is closed (an acceptance answer owes none), the affected checks have
  re-run, and the streak has been reset to 0.
- When every fix increment is closed, the gate runs again with the streak reset
  to 0. Pass numbers are run-global and continue in sequence — an attempt is
  assigned its number when it starts, before its freeze, as
  `reference/check-dimensions.md` defines — so no failed, expired or aborted
  attempt is hidden or renumbered. The abort, interruption, expiry, resume and
  next-attempt rules, with each attempt's carried entry in the gate record, the
  streak treatment and the next attempt's number, are defined normatively in
  `reference/check-dimensions.md`; they govern here, and the gate re-runs with
  fresh agents.
- **Two consecutive clean passes over the same revision, with nothing written
  between them, complete the initial full version.** The counted window, the
  window identity comparison and the same-revision comparison that
  evidence it, what resets the streak
  (including a resume that records the ledger marker or the §1 resume record
  between two counted passes), the permission for a not-clean pass's fix
  increments outside any counted window, the streak's treatment of a not-clean,
  expired, stopped or interrupted pass, and the second pass's full re-run are
  defined normatively in `reference/check-dimensions.md`; they govern here.
  The orchestrator records its gate verdict
  — the run-level decision that these two passes complete the gate — at run
  close, after the second pass's record is frozen, never between the passes.
- After the final clean pass, Phase 5 assembles the report from the live record,
  verifies the recorded cleanup and hands off; nothing after the final pass
  changes a claim. A post-final-pass change to the artifact, the spec or a claim
  takes the classification its kind and writer already have, never a re-gate in
  place: a change to the spec is the mid-run spec-change stop — no same-run
  resume against the changed spec, its recorded resume a same-target same-spec
  invocation once every recorded spec document is restored to its frozen bytes,
  and a resumed run with a new spec a fresh run; a change to the artifact takes
  the writer-based outcome the freeze rule in `reference/check-dimensions.md`
  states — a run defect fixed in the fix loop, or the external-change stop "Stop
  conditions" defines; and a changed claim is a C11 truthfulness failure, never a
  re-gate — the write that changed it is a process-compliance failure whose fact
  can no longer be changed, so the process-compliance stop's route, which has no
  same-run resume, governs. Phase 5 holds the post-final-pass cleanup and
  removal, the C10 re-confirmation (Phase 5's C10 bullet) and the run-close
  records — the handoff baseline in the ledger's Manifest section, §1's
  close-time fields, §2's production-row close record and §8's
  production-verification record of the gate's captured run or named constraint —
  assembled from the final pass's own record and evidence, plus §13's gate record
  with the orchestrator's gate verdict decided on that record.
- A nondeterministic check never counts as clean: a quarantined
  **requirement-level** check carries its stated reason and a decision item and
  parks its requirement with that item; that item's real-block basis is the
  **authority limb** of the canonical real-block test — the run may not waive the
  deterministic-check/clean requirement, so accepting the quarantine as evidence
  or as the park is authority the run does not hold — and the item's `Why a real
  block` cell records that basis, which P6's adequacy test reads; a
  **dimension-level** quarantine parks no
  requirement of its own and gets no decision item of its own; where it blocks a
  specific requirement, that requirement is parked with the item the quarantine
  carries for it, its parked state and decision-item pointer recorded by the
  analyst outside the pass; that item is requirement-level — it parks a
  requirement — so its `Why a real block` cell records the same **authority
  limb** basis, which P6's adequacy test reads there, not as the bare quarantine
  reason; the item is pass-raised and the cell is immutable, so an inadequate
  basis makes the pass not clean, recurs, and the second failure is the
  repeated-check stop whose pass-raised branch has no same-run resume. The
  quarantine is recorded in the pass record with its
  reason and what a deterministic check would need, and is made deterministic and
  re-run — a dimension is never green on a quarantined check. The two routes are
  defined in `reference/check-dimensions.md`; they govern here.

**Exit.** Two consecutive clean passes, both naming the same revision — or, in a
target without version control, the same manifest identifier — with the later
pass's own `record.md` carrying the matching same-revision comparison and the
matching window comparison.

### Phase 5 — Handoff

**The run-close order is fixed.** Finalize the report's substantive content,
complete the post-final-pass removal, and take the post-final-pass C10
re-confirmation with the fresh verifier the C10 bullet below staffs — with another
fresh verifier after any debris removal, as that bullet defines. Only after a
re-confirmation succeeds are the remaining records written: §13's assembly from
the pass records together with the orchestrator's gate verdict it records; the
handoff baseline in the ledger's Manifest section (a run-close record written
here, from the final clean pass's own `record.md`, before §14's handoff paths
record that names it); §14's
handoff paths — the post-final-pass exception the report-finalization bullet
below names, written here after the re-confirmation; §15's
per-gate-pass staffing and skill-invocation rows for the two passes that complete
the gate and for every earlier gate pass whose rows are still missing, with the
C10 verifier's delegation; §17's record of the removal and the
C10 re-confirmation; and the remaining run-close records — §1's close-time fields,
§2's
production-row close record and §8's
production-verification record. Then the
ledger's run state and the target guard are set to `completed` and the goal is
closed. Neither the gate verdict nor any run-close record is written before a
C10 re-confirmation succeeds.

- Finalize the report from the live record, in the sections of
  `reference/report-template.md`. Its substantive content — everything except the
  final pass's own record, the ledger's Increments table, and the
  post-final-pass records the run-close order above lists — is what the
  second clean pass checked. A pass record, the post-final-pass records, §13 and the
  assembled §15 staffing and skill-invocation rows are records, not new claims
  needing evidence: the
  run-close records are assembled
  here in
  Phase 5 from the final pass's own record and evidence — never in the fix loop
  and never between the two counted passes — and they state the state reached
  rather than a new claim; the C10 re-confirmation is the fresh verifier's
  recorded check, with the listing it took, not a claim the run makes for itself.
  The final pass's process facts are checked from its own `record.md`. The report's
  mirror sections were kept current by their named writers outside any pass
  before the final pass, as `reference/report-template.md` defines; Phase 5
  finalizes the report and changes no claim. A changed
  claim takes the C11 truthfulness-failure classification Phase 4's
  post-final-pass bullet states, never a re-gate in place.
- Finalize and emit the five handoff artifacts: the handoff baseline from the
  ledger's Manifest section (`ledger.md`), recorded there by the orchestrator
  outside any pass after the final clean pass and before this handoff — in the
  run-close order above, after the C10 re-confirmation succeeds and before §14's
  handoff paths record that names it —
  from that pass's own `record.md` — the frozen commit id in a
  version-controlled target, or the manifest identifier in a target without
  version control — the traceability matrix (`traceability.md`), the ruling
  ledger (`ledger.md`, Rulings section), the decision queue (`decisions.md`), and
  the findings file (`findings.md`), opened at intake, empty unless a residue was
  promoted outside any pass before the next freeze, and finalized and emitted
  here as audited — Phase 5 adds no entry and deletes none. An entry promoted
  `open` stays in the file if a later fix increment closes it: it becomes `closed`
  on that increment's recorded closing evidence, recorded by the orchestrator
  outside any pass before the next freeze as `reference/artifact-formats.md`
  defines, and a bare deletion is never its route.
  Only defects that could not be closed when they were promoted enter the
  findings file, each with
  its closure record — an attempt, or the no-attempt determination the canonical
  definition allows. The finding itself is promoted from the pass records by the
  orchestrator outside any pass before the freeze that follows the closure
  attempts, transcribing the entry the pass record carries — title, severity,
  reproduction, recommendation and the requirement IDs it names (or `none
  (run-level)`) — and the closure record made in the fix loop — the fix
  increment and its evidence, carried in the ledger's Task log and Increments
  table, or, where no attempt was possible, the no-attempt determination — is
  recorded in the entry, meeting the canonical definition in
  `reference/artifact-formats.md`, with every recorded closure record carrying
  that definition's content and its survived-every-attempt test met, so the
  findings file's
  `Requirements` cell C12 checks is auditable against the pass record. A defect fixed before
  promotion is evidenced by the captured closing evidence of the check whose
  failure raised the finding — its test where a test detects the defect,
  otherwise the capture of that same check in the pass that proves the fix (the
  P8 production run for a production defect, the C4 scan for a hygiene defect);
  a different check's capture is never that evidence, and a written argument
  never substitutes for the capture.
- The handoff gives artifact paths only. The user composes the downstream
  hardening invocation; this run does not invoke, preconfigure or write that
  invocation.
- The repo-ready skeleton reached its gate-ready content before the first gate
  pass, and every gate pass checked the artifact as it stood; a fix increment
  that changes a skeleton file changes it like any artifact file, with the gate
  re-running. Phase 5 does not
  modify the artifact. Never `git init`, never commit outside
  an existing repository, never push.
- Verify the workspace cleanup that was completed and recorded before the first
  gate pass and kept complete before every pass, with each pass's pre-pass
  listing confirming it; remove only debris
  created after the final pass and record what was removed. Never clean in the
  artifact. The post-final-pass **C10
  re-confirmation** is a dimension check, so its named checker performs it, not
  the orchestrator: staff a **fresh verifier** here — independent, carrying no
  role from any pass and holding no other role — to take the workspace listing
  after the removal, confirm against that listing — the workspace as it stands
  before the records the run-close order above writes after this re-confirmation
  — that no scratch, temp or generated debris remains and that everything added
  after the final pass and before this re-confirmation — every file or entry
  added to the workspace — is a run-close record; the
  records the run-close order writes after this re-confirmation are authorized
  by this confirmation. Return that
  confirmation with
  the listing as its delegation evidence. The orchestrator records the removal and
  the verifier's C10 re-confirmation, with the listing, in report §17 and records
  the verifier's delegation in §15; it performs no dimension check itself. A
  re-confirmation that does not establish the cleanup is never recorded as
  passed: the debris is removed and another fresh verifier re-confirms C10
  before the run closes, and the run does not close as `completed` until it does.
  A re-confirmation that fails twice for the same reason is the repeated-check
  stop under "Stop conditions". That stop is taken after the final pass, with no
  pass open: no pass record is voided and no gate verdict is decided — the run
  does not close as `completed` — and its stop record is the ledger run state
  `stopped` and report §16, plus §1's run state, written outside any pass, with
  the goal left open (paused where the primitive supports it). Its recorded
  resume is the same-target same-spec resume "Workspace" defines, which re-enters
  this C10 re-confirmation once the cause is resolved, staffing another fresh
  verifier.
- **Interruption re-entry (non-gate-pass abort).** An interruption after the
  final clean pass and before the run closes is not a gate-pass abort, a stop or a
  fresh run: the same-target resume continues the run in the same ledger and
  re-enters this phase at the remaining run-close work, assembling the rest of the
  report and the five handoff artifacts from the final pass's own record,
  completing the post-final-pass cleanup and its record — re-running the
  post-final-pass C10 re-confirmation with another fresh verifier where it had not
  completed — and leaves the goal open until the run-close goal step after the
  handoff. It never re-opens the gate, voids either clean pass, resets the streak or
  resumes from a task. The resume records the takeover as "Workspace"
  defines; where the marker still reads `active` with its holding session ended,
  the resume rule above governs the takeover.
- **Close the run state and the target guard.** Set the ledger header's run
  state, with its time, and the target guard's recorded state both to `completed`
  — the state a second invocation reads — outside any pass, as "Workspace"
  defines. Both writes record the state the run reached rather than a new claim,
  and a run that stops in this phase instead keeps the state its stop record set.
- Close the goal in the state the run reached; a stopped run leaves it open.

**Exit.** The report and five artifacts exist; the ledger's run state and the
target guard record `completed`; the goal is closed; nothing is pushed.

## Workspace

- The run workspace is `.development-loop/` under the working directory, never
  inside the artifact and never enclosing it. Resolve the workspace path, the target and the artifact
  root to their lexical absolute paths and their real absolute paths — a path
  that does not exist yet is resolved through its nearest existing ancestor — and
  use both forms in every containment comparison in this section and in the
  target-guard rule below: the containment case is any lexical or real form of a
  candidate workspace, the target-guard path, or a prior run's workspace or
  archive path where this invocation would archive that prior run, overlapping
  any lexical or real form of the artifact root. The artifact root is `target=` for a directory
  target, or the file's containing directory for a file target. Two workspace
  paths are candidates, both functions of the working directory alone: the
  default `<working directory>/.development-loop/`, and the deterministic temp
  path `<temp root>/development-loop-<hex>/`, where `<temp root>` is the system
  temporary directory (`/tmp` on POSIX systems) and `<hex>` is the lowercase hex
  SHA-256 of the UTF-8 resolved absolute working directory with no trailing
  separator. The `<hex>` name is computed from that lexical resolved absolute
  working directory — a deterministic name, not a containment decision. If the
  default path would overlap the artifact root in either direction, the run
  uses the temp workspace instead and records the move; the condition is: for a
  directory target, `target=` equals the working directory, the working
  directory is nested inside it, or the artifact root equals or is nested inside
  the default `.development-loop/` path — the default candidate would then contain
  the artifact root; for a file target, the default path is inside
  the file's containing directory — which it is not when that directory is
  neither the working directory nor an ancestor of it — or the file's containing
  directory equals or is nested inside the default path. Both candidates and the
  target-guard path are resolved against the artifact root before the guard is
  claimed: the temp workspace is used only when the temp candidate is outside the
  artifact root in both directions, and a run does not start when neither
  candidate is outside the artifact root in both directions, or when the artifact
  root and the target-guard path overlap in either direction over both resolved
  forms — the workspace or the guard would have to be written inside the
  artifact, or the artifact inside a workspace that encloses it. That is the declaration stop
  "Stop conditions" defines (a pre-run ask that opens no run): no workspace,
  ledger, report or guard claim is opened, the artifact root and the path it
  overlaps are named as the reason, and the goal this invocation armed is closed as `not started`, or its
  arming-limitation close (Prelude step 1) where the arming was refused for a
  still-open prior goal — the goal close the declaration stop "Stop conditions"
  defines. A workspace that cannot
  be created — or an existing candidate that cannot be opened for writing — is a
  different failure and is not the declaration stop: **the workspace is the one
  this run uses — the default candidate, or the temp candidate where the
  containment rule above selected it — and a failure to create or open it is
  never a reason to use the other candidate, since the temp candidate is selected
  only by the containment rule and only that move is recorded; the failure takes
  the access stop** Phase 0's pre-ledger stop record defines, where no run record
  is written at all, the guard claim is released where its record is writable, the goal this
  invocation armed closes as `not started` — or its arming-limitation close
  (Prelude step 1) where the arming was refused for a still-open prior goal — the ask
  names the paths, and the run does not continue. Every invocation
  resolves **both** candidates and inspects both for a prior `active` or
  `stopped` run — reading each
  candidate's active-run marker and the target-guard records that name it —
  before it opens or writes any run artifact for this invocation, so a run in
  either path is always discoverable. A pointer to the workspace is never placed
  inside the artifact root.
- **A prior run's records are contained against the new artifact root too.** An
  invocation that would archive a prior run — the fresh run, the refusal or
  redirected intake's record and the pre-ledger stop record all archive first —
  resolves that prior run's recorded workspace path and its archive path
  `<prior-run-workspace>/archive/<prior-run-id>/`, as the active-run marker or
  target-guard record it reads records them, to their lexical absolute paths and
  their real absolute paths — a path that does not exist yet is resolved through
  its nearest existing ancestor — and compares both with the artifact root's
  lexical and real forms, exactly as the candidates and the target-guard path are
  compared above. An overlap in either direction, in any combination of those
  forms, is the containment case too and takes the same declaration stop "Stop
  conditions" defines (a pre-run ask that opens no run): no workspace, ledger,
  report, guard claim or archive is opened or written for it, the ask names the
  prior run, its recorded workspace, its archive path and the artifact root with
  the direction of the overlap, and requires the user to reposition — re-invoke
  with a directory target whose artifact root does not overlap the prior run's
  workspace or archive in either direction, or move the prior run's retained
  records out of the new artifact root before re-invoking; the goal close is the one the placement
  rule above states. The run never relocates or deletes those
  records itself, never writes the archive inside the artifact root,
  and never treats the contained prior run's fixed files, `evidence/` or archive
  as this run's artifact content or as its evidence. This is a containment rule, not an
  artifact-scope carve-out: no `.development-loop` path is excluded from the
  artifact's recorded scope by its name.
- Fixed files: `ledger.md`, `traceability.md`, `reuse.md`, `decisions.md`,
  `findings.md`, `report.md`, and `evidence/` for captured outputs. Each pass
  captures into its own directory under `evidence/` — `pass-<n>/` at the gate,
  `<increment>-<attempt>/` at an increment check; intake evidence is captured
  under `evidence/intake/`, and an increment's Build-time evidence — its
  per-change security/privacy scan, a captured human sign-off, and a fix
  increment's captured production run (the run a production-row declaration
  amendment rests on included) — is captured
  under `evidence/<increment>-build/`, never a pass directory. A fresh-run reset archives a completed prior run, or
  a stopped or interrupted prior run only after its explicit recorded abandonment
  or supersession, under `archive/<prior-run-id>/` inside the prior run's
  workspace (see below). The archive is written only outside the new artifact
  root: the containment rule above stops the invocation where the prior run's
  workspace or its archive path overlaps the artifact root, so no archive is ever
  written inside the artifact root and the records of that prior run are never
  artifact content. The archive path is recorded in the new ledger header and
  its files are part of the between-pass window identity wherever the prior run's
  workspace lies — the prior run's workspace may be the other
  working-directory candidate — as `reference/artifact-formats.md` and
  `reference/check-dimensions.md` define. Formats are in `reference/artifact-formats.md`.
- **One active run per working directory at a time.** This is deliberately
  stricter than one run per target: the workspace is one of the two
  working-directory-keyed candidates above, so two artifacts in that working
  directory are sequential runs, and a second invocation must never miss the
  first because its target selected the other candidate; per-target concurrency
  would require a per-target workspace, which this skill does not use, so several
  artifacts are several sequential runs in that working directory.
  Because an
  accepted run claims its target guard before the capability probes and opens no
  ledger, and therefore no active-run marker, until they finish, the prelude's
  check also reads the target-guard records the temp root holds
  (`development-loop-target-*.md`): a target-guard record whose recorded
  workspace path equals either candidate and whose recorded state is `active` or
  `stopped` is a blocking prior run in that working directory, and an invocation that is
  not that run's same-target resume path is the workspace-level refusal even
  when its own target differs and it has no guard record of its own. The
  refusal names the run that guard records — its run id, target, state, recorded
  working directory and workspace, and its resume path. No file is added: the
  guard records already carry the recorded workspace path, and the workspace
  path is a function of the working directory alone, so the match is exact. A
  target-guard record for a run in another working directory — its recorded
  workspace path is neither of this invocation's candidates — does not trigger
  this working-directory workspace-level refusal; it blocks nothing under this
  candidate check, while the target guard's same-target rule below still refuses
  a same-target invocation from any working directory — unless it is the recorded
  same-target resume path or a fresh run the fresh-run rule below permits through
  the recorded abandonment or supersession of a prior run that is not live. From
  different working directories neither guard can discover the sibling run: the
  working-directory guard inspects only its own working directory, and the target
  guard keys the exact resolved target, so a directory target and a file target
  whose artifact root is that directory — or any two distinct targets whose
  artifact roots overlap — take different guard keys in different workspaces, and
  neither guard refuses the second invocation. No third, artifact-root-keyed
  guard exists by design, so an invocation cannot detect such a sibling from
  inside its run; the serialization rule remains binding on the invocations: two
  runs whose artifact roots overlap are sequential only, one at a time, and the
  second is not started while the first
  is live. A guard record in the temp root that cannot be read is never read as
  absent: it
  could name either candidate, so it is the same guard failure and access stop
  the target-guard rule below defines — and, like an unreadable active-run
  marker, it writes no refusal record, pre-ledger stop record or other run
  artifact at either candidate, because liveness cannot be established.
  The ledger header's run
  state is the active-run marker: for an accepted run it is set `active` when the
  ledger opens, set `active` again with the time by the resume path before work
  resumes (never inside a pass), set `stopped` at a stop and `completed` in Phase
  5, is never updated during a pass, and is the state a second invocation reads.
  An interruption is not a stop: it writes no stop record and leaves the marker
  `active` with its holding session ended, and the same-target resume re-sets it
  `active` with the time. The run is **held** by the session that
  opened or took it over; where the harness exposes session identity, the header
  records it. The **liveness check** for an `active` run is: the run is live
  unless the harness shows that its holding session has ended, or the user
  explicitly states that it has,
  and that evidence is recorded. Until one of those is established the run is
  live and is not resumable — the workspace-level refusal applies to every
  invocation. The explicit abandonment or supersession is the route for a
  prior run that is not live — a `stopped` run or an interrupted `active` run —
  never for a live `active` one: a live `active` run is never abandoned or
  superseded, and a fresh run is refused until it stops or completes. Once an
  interruption is established, the same-target resume path applies.
  A ledger whose run state cannot be read is never read as no-run and is never
  treated as absent: it is the same guard failure and access stop the target-guard
  rule defines. **The no-record liveness rule:** the invocation stops and asks,
  and no refusal record, pre-ledger stop record or other run artifact is written
  at a workspace path whose liveness cannot be established — the unreadable ledger
  may be a live run's resume record, and the run never overwrites it. The goal this
  invocation armed closes as `not started`, or its arming-limitation close
  (Prelude step 1) where the arming was refused for a still-open prior goal — with
  the unreadable marker as the close reason, since no run record is opened. A pre-ledger stop record opens `stopped`; a refused or redirected
  intake's record opens `not started`, which is a record
  state and never the active-run marker. A stop during
  a pass aborts the
  pass before the marker changes; the `stopped` record is then written outside
  the aborted pass, as Phase 4 and `reference/check-dimensions.md` state.
  **The fixed `ledger.md` is the workspace-level claim, and it is acquired
  exclusively.** Opening it is a single exclusive acquisition, never a
  read-then-write: the invocation creates the file with an exclusive
  create-if-absent operation — an exclusive create/`O_EXCL`-equivalent, or an
  equivalent single atomic operation the harness provides — before it writes any
  other run artifact at that workspace, and then re-reads what it wrote and
  verifies that the record names this run's id and the run state it claimed. A
  create that finds `ledger.md` already present has claimed nothing: the present
  record is read and handled by the rule that governs it — a record whose run state
  is `active` or `stopped` is the
  workspace-level refusal naming that run, with the same outcome, naming and goal
  close that refusal has at the prelude, a record whose run state cannot be
  read is the guard failure, and a completed prior run or a prior `not started`
  record, which the archive rule should already have archived before this open,
  is archived as that rule requires and the exclusive create is attempted once
  more — and no present
  record is ever overwritten in place. In the refusal and guard-failure outcomes
  the invocation also releases its own target-guard claim by removing that guard
  record where it is writable — a claim with no run record behind it is never
  left `active` — and writes no run artifact. A re-read that finds a different run id,
  or a record that cannot be re-read, is handled the same way: a record whose run
  state is `active` or `stopped` is the workspace-level refusal naming that run,
  and an unreadable one is the guard
  failure, with no write over it. Every creation of `ledger.md` — the accepted
  run's first artifact, a pre-ledger stop record, a refusal or redirected
  intake's record, and a fresh run after its archive — is this same exclusive
  acquisition; a resume opens the existing record its resume check verified and
  never recreates or overwrites it. A
  second invocation — one that is neither the same-target resume path the resume
  rule below defines nor a fresh run that the explicit abandonment or
  supersession of a prior run that is not live permits — while any run in
  either working-directory candidate is
  `active` or `stopped` is refused, naming that run (run id, target and state), its
  recorded working directory, its workspace path and its resume path — for an
  `active` run the same-target takeover once the
  run is established interrupted — and for one interrupted after the guard
  claim but before its ledger opened, the pre-ledger takeover below — or, for a
  live run, the same-target
  re-invocation after it stops or completes; for a `stopped` run the recorded
  resume path — even when it targets a different artifact; only the same-target
  resume path, or the explicit abandonment or supersession of a prior run that
  is not live (a `stopped` or interrupted run) stated below, proceeds, and a
  live `active` run is never abandoned or superseded. That refusal is a
  **workspace-level refusal**, not an intake verdict and not a run state: its
  outcome is `refused-active-run` for an `active` prior run or
  `refused-stopped-run` for a `stopped` one, the named prior run is its reason
  (there is no doc-scope reason), it opens no new ledger, writes no
  intake-verdict field and produces no run artifact, and it is never silent. The
  prelude makes this check before any Phase 0 work and arms this invocation's own
  goal before it, so the refused invocation closes that goal as
  `not started` with the named prior run as its close reason, never `achieved` or
  `complete-with-decision-owed`; where the primitive cannot express `not started`,
  that goal is closed in its nearest non-success state, and the refusal output
  itself —
  the announcement that names the prior run, its recorded working directory, its
  workspace path, its resume path and the goal close — states that limitation and
  the close state used, and the
  goal close reason carries it too where the primitive supports a close reason,
  since no ledger, report or workspace record is opened for the refusal. **Where
  the arming was refused because the primitive holds a single goal still open for
  the named prior run, the refusal records its arming-limitation close (Prelude
  step 1), never a close of the prior run's goal.** A re-invocation of the
  same target after an interruption with the same spec — or, for a pre-ledger stop
  record, with the spec set supplied or corrected — is the resume path, not a
  second run, **when the interruption is established**: the harness shows that the
  run's holding session has ended, or the user explicitly states that it has, and
  that evidence is recorded. It is never the resume path for a live `active` run,
  or for one whose holding session's end is not established; that invocation is
  the workspace-level refusal. Where no ledger and no marker exist — an
  interruption after the target-guard claim and before the ledger opened — the
  pre-ledger takeover below applies instead. Where a ledger and its marker exist
  but the spec set was never frozen — an interruption after the ledger opened and
  before the spec froze — the started-pre-freeze takeover below applies instead, and
  never a comparison against a frozen set that does not exist. The resume reads
  the marker, records the
  **takeover of the interrupted run** in the ledger header and §1 — the
  interruption, the takeover, the evidence that the prior session had ended, the
  spec-set comparison and its result where the resume compares a frozen spec set,
  the declaration comparison the paragraph below defines and each field's route
  where one adds or changes a field,
  and any aborted attempt's identity the ledger header defines
  (`reference/artifact-formats.md`) — sets the marker `active`
  with the time,
  takes it over and continues the run, and it
  resumes or re-arms the goal where the primitive supports it before resuming
  work, recording the operation and the resulting goal state in the same record;
  where the primitive cannot resume, it records the absence and the fallback.
  For a post-ledger resume with a frozen spec set — not a
  pre-ledger stop record's resume, and not a run interrupted after its ledger
  opened but before its spec froze — "the same spec" is decided by comparing the
  invocation's resolved `spec=` set with the ledger header's frozen spec set: the
  same resolved absolute document paths — the header's recorded spec paths
  resolved against the run's recorded working directory — with the same recorded
  SHA-256, the set expanded as the declaration selects it, and the same selected
  file list. That
  comparison and its result are recorded in the ledger header and §1 with the
  takeover. Any difference — a changed document, an added or removed document, a
  different selection — is a changed spec, the user's explicit supersession, and
  a fresh run, never a resume against the old spec. A frozen spec set that cannot
  be read never matches: sameness cannot be established, so the invocation is not
  the resume path — an interrupted or stopped run takes the changed-spec route,
  exactly as the pre-ledger takeover's unhashable identity does, and a live
  `active` run is refused as the resume rule above states. A run interrupted after
  its ledger opened and before its spec froze has no frozen spec set to compare:
  its same-spec test is the guard record's recorded identity, which the
  started-pre-freeze takeover below states.

- **A resume's declaration is the run's recorded declaration, not the
  invocation's.** `target=` and the frozen `spec=` set must match as above. Once the
  initial version-control state is recorded, a
  supplied `branch=` must equal the work branch the ledger header records — a
  different value is a declaration contradiction the resume does not resolve: the
  work branch and the run's commit account are fixed by the header, so it is
  neither applied nor re-resolved, and the invocation is refused, naming the
  recorded work branch. The refusal ends only that invocation: the run keeps its
  recorded declaration and its recorded state — `stopped`, or interrupted — and the
  wrong `branch=` is never adopted; its recorded resume path is intact, so a later
  same-target invocation that supplies the header's recorded work branch and the
  same frozen spec resumes the run (once the interruption is established, where the
  prior run is live `active`). The
  explicit recorded abandonment and, where the spec also changes, the user's
  changed-spec supersession followed by a fresh run are the routes that end the
  run — each only for a prior run that is not live, as "Workspace" states — never
  the only routes a refusal leaves. A stop taken before that state was recorded
  keeps its own resume route instead: the branch-base stop's chosen base is applied
  first, and the dirty-tree stop's approved resolution is then applied on that base,
  when that resume re-enters
  Phase 0's initial-state step, and neither is this declaration contradiction. The other
  supplied fields — `refs=`,
  `constraints=`, `skills=` — are compared with the run's recorded declaration
  and are never silently adopted: report §1 records the full resolved declaration,
  with the Plan section's `constraints=` markings as that field's record and §15's
  skill-invocation and recorded-skip entries as `skills=`, while `refs=` is judged
  against the reference manifest `reference/artifact-formats.md` defines (the
  ledger header's `Reference manifest`, one row per supplied reference). A
  supplied `refs=` path the recorded reference manifest carries is judged against
  that manifest: a differing state is C7's recorded change and re-evaluation, not
  a new declaration. A path,
  limit or skill the recorded declaration does not carry, a changed limit, and a
  `refs=` set that removes a path the manifest froze are mid-run changes to the
  declaration, and each is applied only through the run's recorded outside-pass
  route for its field, before it is used and before the next freeze: for `refs=`,
  the reuse/provenance auditor first resolves a reference the declaration adds
  against the complete record set "Reference forms" defines — the artifact's
  recorded scope, both workspace candidates, the run's actual workspace, the
  recorded prior-run archive path and the target guard — over the path's lexical
  and real forms and each record's lexical and real forms, and applies that
  section's symmetric overlap test; an overlap in either direction in any
  combination of forms is the invalid declaration that section defines, which is
  never frozen, inventoried, given a manifest row or read as reference substance,
  and the invocation that supplied it is refused under the resume declaration
  refusal below, because the field's route cannot be taken for it, with that
  refusal's outcome and goal close. A path that passes the placement validation is
  then inventoried and, where a form can read it, frozen by its form, with its
  manifest row and capture time recorded and the affected reuse and consistency
  records re-established; where no form can read or freeze it, it is recorded as
  the unusable supplied reference "Reference forms" defines, with that record's
  manifest row, inventory row and usability-check time recorded, and with no freeze
  and no reference substance taken; for a path the declaration removes,
  the auditor retains that path's reuse-inventory row and every provenance cell it
  carries — `Source`, `Taken`, `Changed`, `Why changed`, `License` and `NOTICE` —
  records the mid-run removal and its capture time in that row's `Reason` cell
  beside its existing reason, and removes only its reference-manifest row: the row
  keeps its `Kind` and one of the four defined `Disposition` values, never a fifth
  value for a removal; a lifted piece's provenance is never deleted by a reference
  removal, and C3 continues to read the retained row; the auditor
  re-evaluates and re-records every reuse and consistency record that depended on
  it; C1 and C7 judge the run against the updated manifest, and
  the removal is applied through this same outside-pass route, never as a new
  declaration and never by keeping the removed reference's manifest row silently;
  for `constraints=`, the fresh on-demand planner's Plan-section
  amendment carrying the limit and its task-, check- or run-level bounding marking,
  with §8's
  mirror of the recorded markings, the amendment recording every recorded limit it
  changes and dropping none silently; for `skills=`, the entry's mapping to the
  step it serves and its invocation, recorded skip or `no step in this run` record,
  as the no-skip and no-step rules require and C12 audits. The takeover record
  states each such field, its supplied value, the recorded value and the route
  taken, so the declaration record stays truthful. An invocation that supplies one
  of these fields without taking its field's route — a `refs=` path the placement
  validation above rejects included, whose route cannot be taken — adopts nothing,
  the run keeps its recorded declaration and its recorded state, and the
  invocation is refused under the resume declaration refusal below.
  **A resume declaration refusal is a no-run outcome of its own.** It opens no new
  ledger and no run artifact, and the prior run's record, state, declaration, goal
  and resume path stay untouched: the refusal announcement names the prior run, its
  recorded working directory, its workspace path, its resume path and the
  conflicting or unrouted field, and closes only the goal this invocation armed as
  `not started` with the refusal as its close reason — or, where the prelude's
  arming was refused because the primitive holds a single goal still open for the
  prior run, records its arming-limitation close (Prelude step 1). The recorded
  resume path stays intact: a later
  same-target invocation that supplies the recorded declaration (the header's
  recorded work branch included) and the same frozen spec is the resume path once
  the interruption is established, where the prior run is live `active`.
  A **resumable** stop record's resume re-declares at the step it re-enters, but only within what
  its record leaves unbuilt. A **pre-ledger stop record** — its resume re-entering
  Phase 0 — has no frozen spec set, so its spec set and any field whose record it
  has not yet built may be supplied or corrected, as that record's resume allows. A
  **post-ledger stop taken before the initial version-control state was recorded**
  — the branch-base and dirty-tree stops — may supply or correct only the fields
  whose record it has not yet built: the initial-state fields, the chosen branch
  base, or the approved dirty-tree resolution. Where the chosen branch base is not
  the supplied branch's head, the work branch the branch-base stop makes necessary
  is one of those initial-state fields: the resume supplies it, the header records
  it, and the supplied `branch=` is that explicit re-declaration — applied here, and
  not the declaration contradiction above, because this step has recorded no work
  branch yet; a resume that names no such work branch keeps the run `stopped` and
  asks. Its frozen spec set is still the
  run's recorded declaration and is compared under the resume rule above; a
  difference there is a changed spec — the user's explicit supersession and a fresh
  run — never a re-declaration, and such a stop never resumes against a changed
  spec.
- **A pre-ledger interruption has its own takeover.** An accepted run claims its
  target guard before the capability probes and opens no ledger — and therefore
  no active-run marker — until they finish. If the holding session ends in that
  window, the guard record is left `active` with no workspace, no ledger and no
  stop record. The guard record's recorded spec-set identity is the only spec
  record in this window, so "the same spec" is decided by comparing it with the
  invocation's resolved `spec=` set: the same resolved absolute paths with the
  same SHA-256, the set expanded as the declaration selects it (a `spec=`
  directory's top-level `*.md` selection included). Once the interruption is
  established as the resume rule above requires, a same-target invocation whose
  resolved set matches that identity is that run's recorded resume path; a set
  that differs is a changed spec, which is the user's explicit supersession and
  a fresh run under the fresh-run rule below, never a takeover, and the
  comparison never proceeds against a spec the guard record did not record. A
  recorded identity of `unhashable at claim time` never matches: sameness
  cannot be established, so that invocation follows the changed-spec route
  too. For a matching resume the guard claim stays in place and `active` with
  the run id it records, and the invocation re-enters Phase 0 at the intake
  verdict. An
  `accepted` verdict then re-runs the probe sequence — which wrote nothing, so
  there is no record to recover — creates the workspace and opens the ledger,
  records the **takeover of the interrupted run** in the ledger header and §1
  (the interruption, the evidence that the prior session had ended, that no
  ledger had opened, the guard-recorded spec-set identity and the comparison
  result, and that the probe sequence re-ran), resumes or re-arms the goal as
  the resume rule above requires, and continues; a refused or redirected verdict
  writes its refusal record and releases the guard claim, as Phase 0 defines,
  and is not a takeover. The explicit recorded
  abandonment remains the alternative for an interrupted run. A different
  target, and any second live run, is still the workspace-level refusal: the
  pre-ledger takeover is never a second run and never a fresh run.
- **An interruption after the ledger opens and before the spec freezes has its
  own takeover.** An accepted run opens `ledger.md` with run state `active`
  before it freezes the spec set, so a session end in that window leaves an
  `active` ledger carrying no frozen spec set: the **started-pre-freeze** record.
  The guard record's spec-set identity is the only recorded spec identity in this
  window — the ledger never froze one — so "the same spec" is decided by comparing
  the invocation's resolved `spec=` set with it exactly as the pre-ledger takeover
  above compares it; that comparison, not a summary here, governs. Once
  the interruption is established as the resume rule above requires, a same-target
  invocation whose resolved set matches that identity is the run's recorded resume
  path: the guard claim stays in place and
  `active` with the run id it records, and the invocation re-enters Phase 0 at the
  capability probe sequence — which wrote nothing, so there is no probe record to
  recover — re-runs it, re-runs the spec freeze before the declaration and probe
  evidence are written, records the **takeover of the interrupted run** in the
  ledger header and §1 (the interruption, the evidence that the prior session had
  ended, that the ledger opened with no frozen spec set, the guard-recorded
  spec-set identity and the comparison result, and that the probe sequence re-ran
  and the freeze was re-run), sets the marker `active` with the time, resumes or
  re-arms the goal as the resume rule above requires, and continues in the same
  ledger. The run is never resumed against an unverified set: the comparison is
  against the guard's recorded, command-hashed identity, and a set that differs,
  or a recorded identity of `unhashable at claim time`, is a changed spec — the
  user's explicit supersession and a fresh run under the fresh-run rule below,
  never a resume, exactly as the pre-ledger takeover states. The explicit
  recorded abandonment remains the alternative for an interrupted run, and a
  different target, or any second live run, is still the workspace-level refusal:
  this takeover is never a second run and never a fresh run.
- **One run per target across working directories.** A deterministic,
  target-keyed guard under the system temp records the target's run, so two
  working directories cannot run the same target at once. The guard path is
  `<temp root>/development-loop-target-<target-hex>.md`, where `<target-hex>` is
  the lowercase hex SHA-256 of the UTF-8 resolved absolute target with no trailing
  separator. It records the run id, the resolved absolute target and working
  directory, the workspace path, the run state, the resolved `spec=` set
  identity — each selected document's resolved absolute path and its SHA-256
  as observed at claim time, the set expanded as the declaration selects it
  (for a `spec=` directory, its top-level `*.md` selection), or that path with
  `unhashable at claim time` where the document or the selection cannot be read
  at claim time — and, where the harness exposes it, the holding session. The
  spec-set identity is a declaration fact, not a spec freeze and not the
  ledger's frozen spec set: its bytes are hashed by command, not read for the
  intake verdict, so it changes nothing about a request refused on its kind or
  evident size, and it exists for the pre-ledger and started-pre-freeze
  takeovers' same-spec comparison. The record carries no requirement, evidence or claim content. It is
  a guard record, not a run artifact, a pass output or a handoff item; it is never
  written inside the workspace or the artifact, C10 does not remove it, and the
  archive rule does not archive it. Its path is resolved to its lexical absolute
  path and its real absolute path — the real form through the nearest existing
  ancestor where the guard record does not exist yet — and both forms are
  compared with the artifact root's lexical and real forms before the claim: an
  artifact root and the target-guard path overlapping in either direction, in any
  combination of those forms, takes the declaration stop "Stop conditions" defines
  (the containment case "Workspace" states), and no guard record is written
  there. The prelude checks it before Phase 0: while it
  records an `active` or `stopped` run for the same target — from any working
  directory — the invocation is refused unless it is the recorded same-target
  resume path or a fresh run the fresh-run rule below permits through the
  recorded abandonment or supersession of a prior run that is not live, and the
  refusal names that run, its
  recorded working directory and workspace, its resume path and the guard path.
  An invocation that passes the check claims the guard before any Phase 0 work,
  recording this run's id, target, working directory, workspace path, run state
  `active` and its resolved `spec=` set identity (a same-target resume keeps
  the recorded run id and, where the spec is the recorded one, the recorded
  identity; a pre-ledger stop record's resume that supplies or corrects the
  spec set records the identity of the set it will freeze; a changed-spec fresh
  run records its own identity); a refused or
  redirected intake releases the claim by removing
  its guard record, and a pre-ledger stop on a claimed guard updates it to
  `stopped`. **The run id that claim records is generated by the invocation when
  it claims the guard**, before any other run work: a fresh, unique identifier —
  for example a UTC timestamp plus a random suffix — that differs from every run
  id the invocation can read, the prior runs' ids in the target-guard records it
  inspected, the candidate workspaces' ledgers, and the prior-run archive paths
  under them. It is opaque and never derived deterministically from the target or
  the spec, so two sequential runs of the same target never share it; the guard's
  different-run-id refusal, the exclusive `ledger.md` acquisition's re-read and
  the archive's `<prior-run-id>` path component depend on that uniqueness. A
  same-target resume and a pre-ledger takeover keep the recorded run id and
  generate no new one. **The claim is an exclusive acquisition too, and it is
  verified.**
  Where the guard record does not exist, it is created with a
  create-if-absent/exclusive create operation; where the record carries a
  completed prior run, or a prior run whose recorded abandonment or supersession
  permits a fresh run, the replacement is a compare-and-set that succeeds only
  while the record still carries the prior run id and state the check read — and
  the holding session where the record carries one — or an equivalent single
  atomic operation — and never a plain overwrite. A create
  or compare-and-set that fails because the record was created or changed since
  the check, or because another invocation won the race, is not this
  invocation's claim: the record now present is read — a live or stopped run it
  names is the workspace-level refusal naming that run, a record that cannot be
  read is the guard failure, and a completed prior run is archived as the
  fresh-run rule requires and the claim attempted once more — and it is never
  overwritten in place. After the claim is written, the invocation re-reads the
  guard record and verifies that it records this run's id, run state and
  spec-set identity; a record that names a different run id is the workspace-level
  refusal naming that run, and a record that cannot be re-read is the guard
  failure, with no run artifact written for this invocation. A same-target
  resume and a pre-ledger takeover of the recorded run keep the recorded run id
  and update the record they verified; they are not a second claim. A same-target resume from another working directory reads the
  guard's recorded workspace and continues in it, never in a workspace the
  current working directory would resolve, and does not change the run's recorded
  working directory; a permitted fresh run archives the prior run in that prior
  run's recorded workspace, as the fresh-run rule below requires, and its own
  ledger records the archive path. The run updates the guard's state at every
  active-run marker change — `active` on a resume, `stopped` at a stop,
  `completed` in Phase 5 — outside any pass and never during one, and records the
  guard path and the check result in the ledger header. A guard record that
  exists for the target is never read as a clear one when it cannot be read or
  written. If the guard cannot be **written** — the candidate records were read
  and the target is clear, but the claim cannot be recorded — the invocation
  stops and asks under the access stop, and, because workspace liveness is
  established, the pre-ledger stop record records the guard failure, with the
  guard field `unwritable` and no intake verdict determined. A guard record that
  cannot be **read** is the guard failure too, but it writes **no record at
  all**: it may name either candidate, so the workspace's liveness cannot be
  established, and the no-record liveness rule in "Workspace" governs — no
  pre-ledger stop record, report, ledger, workspace or refusal record is written
  at either candidate. Only a genuinely absent guard — no guard
  record for this target — is recorded as the `none (clear)` state the ledger
  header records: it means no prior run holds the target, and this invocation
  claims the guard before any Phase 0 work. A same-target invocation refused by
  the guard is the workspace-level refusal above, with the guard's recorded run
  as the named run: it opens no ledger, report or run artifact, and closes the
  goal as that refusal defines.
- **A fresh run archives first.** A new invocation that is not the same-target
  resume path — a different target, a changed spec, or a run after a completed
  one — is a fresh run **only where the workspace-level refusal does not apply**:
  no prior run is `active` or `stopped` in either working-directory candidate or
  recorded by the target guard, or that prior run's explicit recorded
  abandonment or supersession — a run that is not live — permits the fresh run,
  as "Workspace" defines. A completed prior run is archived before the new ledger
  opens: whatever exists of the prior run's fixed files and `evidence/` moves to
  `archive/<prior-run-id>/` inside the prior run's workspace, and the archive path
  and time are recorded in the new ledger header. A `not started` refusal record is
  archived the same way before a new ledger opens, and it never blocks a new
  invocation. A `stopped` prior run is never silently
  archived and a fresh run is refused while it exists: it may be superseded only
  by an explicit, recorded abandonment, or by the user's same-target invocation
  with a changed spec, which is the user's explicit supersession. Only after that
  abandonment or supersession is whatever exists of the stopped run's fixed files
  and `evidence/` archived and the fresh run opened, with the same archive path
  and record; the abandonment or supersession is recorded in the new ledger
  header. With that abandonment or supersession the prior run's goal is closed in
  the state its route implies — `abandoned` for the explicit recorded
  abandonment, `superseded` for the user's changed-spec supersession — or, where
  the primitive cannot express that state, in its nearest non-success state with
  the limitation recorded; where no goal primitive is present, the prior goal's
  recorded state and the missing close are recorded in the new ledger header and
  report §1. It is never closed `achieved` or
  `complete-with-decision-owed`, and the fresh run never leaves it open. The
  prior goal's id, the close and its recorded state (or the primitive's
  limitation, or the absent primitive's record) are recorded in the new ledger
  header when that ledger opens, and where the primitive
  holds a single goal that close is what frees it: a prelude arming refused only
  because the prior goal was still open is recorded as that limitation, and the
  fresh run arms its own goal at that ledger open, immediately after the header
  has recorded the close and before the spec freeze and the rest of Phase 0 —
  never before the recorded close, because the primitive still holds the prior
  goal until then, and never deferred to a later Phase 0 step, because the
  ledger-open act is the first point at which the close exists as a record. The fresh
  run's own goal is separate, and its id and state are recorded in the new
  report. A live `active` prior run is never superseded: the fresh run is refused
  until that run stops or completes. An interrupted `active` run — one whose
  holding session is established to have ended — is not live: an invocation
  against it is refused unless it takes one of the prior run's own routes; those
  routes are the same-target resume, the explicit recorded abandonment, or the
  user's same-target invocation with a changed spec — each of the latter two is
  followed by a fresh run, as for a `stopped` run and with the same recorded
  prior-goal close; an `active` run whose
  holding session's end is not established is live for this rule. The new run's
  files start empty and never
  read the archived files as their own evidence. A changed spec therefore forces
  a fresh run, never a resume against the old spec — except for a pre-ledger stop
  record, which has no frozen spec: a same-target invocation that supplies or
  corrects that spec set is the record's resume, not a changed-spec fresh run,
  while a different target still needs the explicit abandonment or supersession.
- **A refusal or pre-ledger stop record archives first.** A refusal or redirected
  intake's record and a pre-ledger stop record open a new `ledger.md` at the
  fixed workspace path by the exclusive acquisition "Workspace" defines, so the
  archive rule above applies to them too: before either opens `ledger.md`, a
  completed prior run and any prior `not started` record are archived as that
  rule defines, and the new record's header carries the archive path and time
  (or `none`). The archive
  protects the prior run's retained records; it changes neither the refusal or
  stop outcome, nor that record's other fields, nor its goal close. Nothing is
  archived here for a `stopped` or `active` prior run: the prelude has already
  refused the invocation, and a refusal record or pre-ledger stop is written only
  where the prelude established that no stopped, active or unreadable run holds
  either candidate — it is never written over such a run's records.
- Re-invoking the same target after an interruption — once the interruption is
  established as the resume rule above requires — resumes from the ledger at
  the first task without a completion entry; in-flight work is re-verified before
  it counts. An interruption after the ledger opened but before the spec froze is
  the started-pre-freeze takeover the resume rule above defines: the resume
  compares the guard's recorded identity, re-runs the probe sequence and the
  freeze, and records the takeover, and it never resumes from a task, because no
  spec, plan or task exists yet. An interruption after the spec froze but before
  the plan is saved is Phase 1's interruption re-entry: there is no first task to
  resume, so the resume re-enters at the remaining Phase 0 intake work where intake
  had not exited, otherwise Phase 1, and never re-freezes the spec set or restarts
  the run. An interruption during a gate pass aborts that attempt as Phase 4
  defines, and the resume records it outside any pass; an interruption during an
  increment check leaves the increment not closed, so the whole increment check
  re-runs. An interruption after the final clean pass, outside a gate pass, is
  Phase 5's interruption re-entry: the resume continues the remaining run-close
  work and handoff, and never re-opens the gate, voids either clean pass or starts
  a new run. A resume that writes the marker or
  the §1 resume record between two counted clean passes is a write in the counted
  window: the streak resets to 0 and the run needs two new clean passes. A check
  failure is not an interruption: a failed Prove of the current increment's
  claimed requirement resumes at that task's action step; a regression in a
  previously proven requirement — including the regression guard's P5 failure —
  is fixed by a new repair task in the current increment's Build
  or in a fix increment, never by reopening the closed increment that proved it;
  and a failed Check dimension opens a fix increment scoped to that dimension,
  then the whole increment check re-runs (Phase 3). A pre-ledger stop record is
  resumed by re-entering at the step that stopped — the prelude guard check for a
  guard failure, otherwise Phase 0 — after the cause is resolved; because no spec
  was frozen, supplying or correcting the spec set is
  part of that resume, not a changed-spec fresh run.
- **A stopped run resumes at the step that stopped.** A same-target invocation
  with the same spec — decided, for a run whose spec was frozen, by the comparison
  the resume path above defines, while a pre-ledger stop record has no frozen spec
  and takes the spec set supplied or corrected as that path states — for a
  `stopped` run is that run's
  recorded resume path, not
  a second run and not a fresh run. It reads the stop record — the ledger
  header's stop condition and report §16 — and, once the cause is resolved,
  records the **takeover of the stopped run** in the ledger header and §1 (the
  stop condition, the resolved cause, the spec-set comparison and its result where
  a frozen spec set was compared, the declaration comparison the resume rule above
  defines and each field's route where one adds or changes a field, and
  the aborted attempt's identity the ledger header defines
  (`reference/artifact-formats.md`)),
  sets the marker `active` with the time and the guard `active`, resumes or
  re-arms the goal where the primitive supports it, and re-enters at the step
  whose stop condition fired, continuing in the same run ledger; no new run,
  workspace or ledger is opened. The re-entry point is the prelude guard check
  for a guard failure, Phase 0 for `stopped-no-spec` or a probe stop, and
  otherwise the step that stopped, with a pass or increment check the stop
  aborted written off as an aborted attempt under the phase that defines its
  route — Phase 4 for a gate pass, Phase 3 for an increment check — and
  `reference/check-dimensions.md`. **For the repeated-check stop of a
  new-artifact run whose every requirement was parked at intake, "the step that
  stopped" is not re-entered directly:** the cause is the unbuilt requirement,
  which no pass can supply, and "Stop conditions" states the condition and its
  resume condition. The resume records the answer and performs the answered
  item's build or fix increment under the answered-item rule (the on-demand
  planner's Plan-section amendment,
  the Phase 2 Build staffed with fresh agents, the Phase 3 increment check) and
  re-enters the gate only once that increment has closed — a direct re-entry would
  fail C1 and P8 and re-trigger the stop. **Only an answer that changes the park
  to a build resumes it**; an acceptance answer leaves the run `stopped`, its
  record recoverable, with the forward route "Stop conditions" states. **For the
  inconclusive-production-probe cause, "the step that stopped" is likewise not
  re-entered directly:** the resume performs the fix increment that captures the
  command, inputs and host, records the declaration amendment
  `reference/capabilities.md` defines in report §2 outside any pass and before the
  next freeze — with the Build capture under `evidence/<increment>-build/`, as
  `PROD-<n>-<seq>` — and re-enters the gate only once that increment has closed, a
  direct re-entry failing P8 and re-triggering the stop. The amendment is evidence
  for the corrected result, never a substitute for the pass's own captured run,
  whose closure the canonical P8 rule in `reference/check-dimensions.md` defines;
  the row is never set `present` from the spec or the intake declaration alone.
  Where a
  stop is taken after the probe sequence but before the capability declaration
  and its probe evidence are written — the dirty-tree stop, for example — the
  resume re-runs the probe sequence before the declaration is written, as the
  pre-ledger takeover does: the probes wrote nothing, so there is no probe record
  to recover, and the declaration is never reconstructed from recollection. The
  resume records that it re-ran the sequence. A cause
  that is not resolved leaves the run `stopped` and the invocation refused. A
  cause no fix or re-run can resolve — the process-compliance stop, a spec
  contradiction neither a ruling nor a user decision can settle, the
  repeated-check stop when its cause is a P6 adequacy failure of a pass-raised
  decision item's recorded `Why a real block` (or a childless goal whose frozen
  spec carries no requirement-adding question), or the repeated-check stop when
  its cause is a dimension-level check that cannot be made deterministic (the
  pass record carries the quarantine reason and what a deterministic check would
  need, and the dimension fails twice for the same reason) — cannot be met by
  waiting: the
  run stays `stopped`, its record stays recoverable, and no same-run resume
  exists — the stopped run is never resumed as the same run. Its route is the
  explicit recorded abandonment or the user's changed-spec
  supersession followed by a fresh run, which may use the same target; none of the
  stops that have no same-run resume has a same-target same-spec resume, and
  a file-target stop's only same-target route is its changed-spec-supersession
  branch, in which the changed spec re-validates the file target, as "Stop
  conditions" defines. The file-target stop's cause cannot be
  resolved on the file target against the same frozen spec, so its recorded route
  is the explicit abandonment or the changed-spec supersession, each followed by a
  new run, as "Stop conditions" defines. The external-change stop's cause is
  resolved only by restoring the artifact to a run-accounted revision or by the
  explicit recorded abandonment or supersession of the stopped run followed by a
  fresh run, as "Stop conditions" defines; the same-target resume re-enters at the
  step that stopped only after that restoration. A
  changed spec is the user's explicit supersession and makes a fresh run, except
  for a pre-ledger stop record, which has no frozen spec and resumes as above.

## Roles and independence

All eight roles are accounted for across every run at the phases the role table
names: each is staffed where its phase runs, a role whose phase runs with
nothing to do records that outcome rather than being dropped — for a Build role,
in its row in the increment's Build delegation record — and a role whose phase
does not run at all is recorded among the roles not engaged on the run. Not all
eight are re-staffed at every increment; the independent test
designer is staffed in every Build increment, as Phase 2 states. The verifier's Phase 5
staffing is the one post-final-pass C10 re-confirmation: it happens after the
last audited pass, so no pass's process audit sees it; the orchestrator records
it, with its result, in report §17. At every increment
check, that check's pass record names the roles not engaged on that increment and
why ("nothing to do for this increment"); every gate pass's record names the
roles not engaged on the run and why — in a run with no Build increment, as when
every requirement is parked at intake, the implementer and the independent test
designer among them, recording that their phase had nothing to do. Each is a
record, not a staffing of those roles: it does not contradict the "not all eight
re-staffed" rule, and it is never an exemption from this requirement or from C12.
The ownership column names each role's Prove rows and Check dimensions;
`reference/check-dimensions.md` remains the single authority for what each one
requires.

| Role | Runs in | Owns |
|---|---|---|
| Requirement analyst | Intake; after each increment check, outside the pass; on demand in Phases 1-4, outside any pass | the ledger's requirement content — requirement table, acceptance criteria, rank — its Rulings table, the doc open questions (rulings, the decision queue, or recorded-gap determinations for §16), and the traceability matrix: initialized from the ledger in Phase 0 and kept in step with it outside any pass |
| Reuse/provenance auditor | Intake; on demand in Phases 1-4, outside any pass; Prove (P10); Check | reuse inventory including its dependency table, provenance, unrecorded-lift audit, repo-ready skeleton including the LICENSE choice, the intake Manifest-map initialization for a target without version control, consistency checklist, target conflict inventory, the P10 test-provenance reading; Check C3, C7 and C8 |
| Implementer | Build | implementation only — never durable tests |
| Independent test designer | Build | durable tests authored or modified in the run, acceptance and regression, derived from the doc |
| Verifier | Increment check, Gate pass; Phase 5, for the post-final-pass C10 re-confirmation only | Prove P1–P4, P6–P7 and P9 at an increment check, and P1–P4, P6–P9 at the gate pass (P5 is the regression guard's; P8 only at the gate), including P1's spec-completeness reconciliation of the ledger's row set against the frozen spec; Check C1, C6, C9 and C10 at every increment check and gate pass; the post-final-pass C10 re-confirmation; the production-execution evidence and the independent code review |
| Consistency reviewer | Check | Check C2, C5 and C11 — family form, repo-ready shape and truthful documentation, the §16 recorded-gap accounting included |
| Security/privacy scanner | Every change, Check | secrets, PII, internal identifiers; Check C4 |
| Regression guard | Increment check, Gate pass | Prove P5: previously proven requirements still pass |

The **Build roles** are every role staffed for Build work in an increment — the
implementer, the independent test designer, and any other role Phase 2 staffs for
Build work there, such as the security/privacy scanner: each increment's Build
delegation is recorded in that increment's **Build delegation record** in
`ledger.md`, one row per Build role staffed, with the fields
`reference/artifact-formats.md` defines, as Phase 2 states; the orchestrator
writes it outside any pass, P10 and C12 read it there, and no pass writes it. The
implementer never authors or modifies a durable test (a minimal runner with
no assertion and no test case is execution infrastructure, not a durable test, as
Phase 2 defines). TDD runs as
designer-written RED, implementer GREEN; a test the implementer authored or
modified is a finding, not evidence — for a file target whose durable test is
embedded in the target file, that is read at the recorded embedded test region
Phase 2 defines, and the rest of the file is the implementer's to change. P10
closes on the reuse/provenance
auditor's provenance reading — or, for a run with no durable test and no Build
delegation record, on the auditor's recorded `no test introduced — P10 not
applicable` with the reason, as `reference/check-dimensions.md` P10 defines.

The Phase 1 planner and the C12 process checker are **process agents outside the
eight**, not additional roles: each is fresh, independent, holds no other role,
and returns its delegation record to the orchestrator, which records it. The
planner authors the plan (Phase 1); a fresh
on-demand planner, staffed the same way outside any pass, authors a Plan-section
amendment in Phases 2-4 — the Phase-1 plan stays the base and each amendment is
recorded as an amendment — and returns its delegation record, which the
orchestrator records in report §15; the process
checker checks C12 at every increment check and every gate pass.

- No agent holds two roles and no agent carries a role into another phase, check
  or pass. The orchestrator, the planner (the Phase 1 planner and any on-demand
  planner authoring an amendment) and the C12 process checker hold
  no role; the orchestrator decides the gate on the independent evidence and
  checks no dimension. Its gate verdict is its run-level decision that the gate is
  passed, recorded at run close after the two consecutive clean passes and never
  between them. A pass writes and freezes its own verification result as its
  final act; that result is the pass's record of its Prove and Check rows and not
  the gate verdict, and the orchestrator never rewrites it. Every Prove row and
  every Check dimension has exactly one
  named checker in `reference/check-dimensions.md`.
- Context isolation, the delegation contract (including its pre-build form) and
  the failed-delegation rule are defined normatively in
  `reference/capabilities.md`; they govern here.
- Fresh agents staff every phase, every increment check and every gate pass.
- The adversarial sweep is deliberately absent; it belongs to `hardening-loop`.

## References versus dependencies

- **The reference family.** The family is the supplied references that share the
  artifact's kind or lineage; when no supplied reference qualifies, there is no
  family. The run records which references it treated as the family, or "no
  family", in the consistency checklist and in the LICENSE ruling.
- **The spec decides; the family only fills.** Where the spec is explicit, the
  doc wins; the reference family fills what the spec leaves silent. A real
  conflict between them is recorded as a ruled deviation from the family, with
  the spec's text cited.
- **Given references** are design, implementation and build sources. Copy and
  adapt their substance; imitate their form; record provenance. The reference
  artifact — the supplied path and the objects it holds — is never linked,
  invoked, imported or read at runtime, and the deliverable never points at the
  reference path. Copies of its substance are part of the deliverable and run as
  the deliverable; they are not the reference.
- A given reference that is a published library is judged per case: copy when it
  must be adapted or vendored, depend when it is stable and published. The
  judgment chooses between two different objects, and the boundary is exact:
  - the **reference artifact** stays a read-only source; the supplied path is
    never linked, invoked, imported or read at runtime, and the artifact never
    resolves anything from it;
  - the library's **published package** may be depended on when depending is the
    judgment. It is consumed through the package manager from the library's
    published source, pinned to an exact version, and recorded as a dependency
    with the requirement it serves;
  - a package built from, vendored from or pointed at the supplied reference path
    is a copy of the reference, not a package dependency, and follows the copy
    rule. "Depend on the published package" never means "point the artifact at
    the reference path".
- **Outside the given references**, the agent judges whether to copy code
  (under the same provenance, sanitization, license and review obligations) or
  consume it as a package or service, following best practice. The choice and
  its reason are recorded. Do not reinvent what a dependency does well.
- **Copied code is reviewed like new code.** A copied unit is reviewed for safety
  and enters the independent review, not only the provenance audit. A buggy
  copied unit is fixed like new code — failing test first, then the fix — with
  the defect recorded in its provenance.
- Every dependency records the requirement it serves and is weighed on license
  compatibility, maintenance and activity, security posture, standardness, cost
  and footprint; the dependency table carries a cell for each of those criteria.
  Paid services are allowed when they serve a requirement; a paid service's cost
  is weighed and recorded in the dependency table's `Cost` cell, and its
  credentials and availability constraints are recorded in that table's `Reason`
  cell.
- Versions are pinned exactly. An upgrade, or a dependency found to fail the
  criteria, is a new change that re-runs the evidence it affects.
- A copied unit's dependency is adopted unless it fails the criteria; if it
  fails, the unit is adapted, replaced or excluded, and the choice is recorded.
- A copied unit whose license is incompatible with the artifact's LICENSE is
  excluded and replaced, with the incompatibility recorded.
- **Self-contained** means no given reference is needed to build, test or run:
  every supplied reference path is absent and the artifact still builds, tests
  and runs, with no supplied reference path referenced or read. An artifact
  with no code of its own — a
  Markdown-only skill or plugin — runs on its own kind's route instead: its static validation, and its
  exercise in its real host or harness where that host or harness exists, as
  C1's non-executable route defines that exercise for the artifact's kind, each
  with every supplied reference path absent and captured with its command or
  method, the revision and the timestamp. That route is never "n/a" and never
  exempt: the static validation and
  the reference-path scan are always run and captured, and a genuinely absent
  host or harness takes the P8 named-constraint route with its evidence and
  decision item, as
  `reference/check-dimensions.md` C1 defines; the increment-check absent-host
  deferral, its late-establishment package and its never-a-bare-assertion rule
  are C1's. **A library is never this no-code
  route**: it has build and test commands, it takes C1's executable route with a
  load/import smoke as its run, and its missing command-line entry point is never
  a P8 named constraint and never a P8 gap. A declared
  external service or binary is allowed, with its interface
  reproduced in the deliverable and a stand-in under test; the dependency is
  recorded with its reason. A dependency installed from its published package is
  not a given reference and is not a self-containment failure.
- Acceptance tests are hermetic; only the isolated production verification may
  use real external services.

## Hygiene

Nothing the run emits — code, tests, fixtures, commits, docs, matrix, decision
queue, report — carries secrets, tokens, credentials, PII, internal URLs or org
identifiers. **Every lifted unit passes a sanitization pass before it lands** —
the scan C4 applies to every emitted path, applied at the point of copy — so
nothing lifted is copied verbatim without it, whether or not the source carries
sensitive material. A reference containing any of the sensitive material is
sanitized or replaced with a placeholder, and the exclusion is recorded in the
reuse inventory: a unit whose sanitization changed it records the sanitization
and its reason in its provenance row's `Changed` and `Why changed` cells,
together with the on-unit note C3 audits; a reference excluded from the copy
records the exclusion in its `Reason` cell (the worked run,
`examples/worked-run.md`, records `contains credentials` there). C3's close
condition reads that record.

The one narrow exception is the signer-identity field of the recorded human
sign-off: the sign-off evidence and its evidence-index entry name the signer only
as a role or identifier the signer chooses and consents to record, that choice
and consent are recorded with it, and that single field — the signer's personal
identity in those two places — is mandated evidence rather than a hygiene
failure. The general hygiene scan still runs over every emitted path, the
decision queue and the sign-off record's other content and the rest of its
evidence-index entry included, and every other PII, secret, token, credential,
internal URL and org-identifier rule applies unchanged. **The decision queue is
not a third place, and the exception is never extended to it**: the sign-off
item's `Answer used` cell carries a role title for the signing function
— or, only after the evidence exists, the pointer to the sign-off evidence the
later re-recording in "Requirements, evidence and rank" defines — with that
party's agreement and the route
and timing, never the
signer's personal identity. No other exception exists: the signer's personal
identity recorded outside that narrow field — in the decision queue or anywhere
else — or any other PII, is a C4 failure like any other.

## Constraints of the target

Existing files in `target=` that conflict with the doc's target state are
inventoried in the ledger's target conflict inventory and left in place — Phase
0's inventory rule, `reference/artifact-formats.md` and C5 define the inventory,
its rows, the disposition values and the file-target cases — and a removal
waits for explicit approval, unless the doc itself requires the removal. A
removal the doc requires is authorized by that requirement: the removal, the
authorizing requirement and its evidence are recorded, and it is not the
irreversible-or-destructive-action stop. **The two cases differ because the doc's
removal requirement names the destructive act itself, while a doc's target state
names only the result:** the requirement does not by itself choose to overwrite
the existing file, so the run's in-place content change is made only under that
file's target-conflict row's `replace (approved)` disposition and its recorded
approval (the Phase 0 content-change rule above), never on the doc requirement
alone. Any other irreversible or destructive action stops the run.

## Reporting

Every run ends with the report in `reference/report-template.md`; a completed run
also emits the five handoff artifacts. Which run shapes open a report, and which
no-run outcomes open none — a refused or redirected intake among them, which
assembles no handoff — are defined in `reference/report-template.md`'s intro and at
the phase that produces the outcome; those definitions govern here. The report and the evidence index are
live records from intake, so the gate checks them as they stand; the pass write
scope, including
that a pass adds only its own declared evidence-index entries in §7 with its
declared outputs, is defined normatively in `reference/check-dimensions.md` and
governs here. The exception is §13 and the run-close records Phase 5 assembles
from the final pass's own record and evidence, as `reference/report-template.md`
defines. The report, the matrix and the evidence
index are what make the gate checkable; none is omitted because it "obviously
passes".

## Stop conditions

Stop and ask only when:

- access or credentials needed for the run or its checks are missing — the
  **access stop**, taken for every case this bullet names; a gap that
  prevents only the production verification is never this stop — it is the P8
  named-constraint route, a run-material decision item, as the closing paragraph
  below and `reference/check-dimensions.md` P8 define; the target guard cannot be
  read or written
  (an unwritable guard takes the recorded pre-ledger stop, while an unreadable
  guard record writes no record at all, as "Workspace" defines); the active-run
  marker or a candidate workspace's ledger cannot be read — the same guard failure
  and access stop, which writes no record at all, because a ledger whose run state
  cannot be read is never read as no-run and never treated as absent; the run
  workspace cannot be created, or an existing one cannot be opened for writing
  (the uncreatable-workspace case Phase 0's pre-ledger stop record defines: the
  access stop with no record); or the tooling needed to add or run a
  code-producing task's check cannot be obtained;
- a high-severity risk appears — security, data loss, production disturbance: a
  genuine risk in the run's environment, inputs or operational effect, such as a
  production disturbance, a data loss or a security exposure. It takes this stop
  and is never converted into a fix increment or a decision item, and an in-run
  fix that seems to contain it is never a licence to continue. A High-severity
  defect in the artifact that a check finds is a finding fixed in-run — parked
  only where the real-block test is met for a requirement's acceptance-check
  defect, never for a C1–C12 dimension defect — unless the defect is itself that
  risk; then this stop governs. The severity label alone never turns a defect
  into the high-severity-risk stop, and a genuine high-severity risk is never
  an in-run fix, as `reference/check-dimensions.md` and
  `reference/artifact-formats.md` state;
- an irreversible or destructive action is required, other than a removal the doc
  explicitly requires and authorizes as "Constraints of the target" defines;
- a pre-existing uncommitted artifact tree — the recorded artifact scope Phase 0
  defines — needs the user's explicit approval of its resolution — the
  **dirty-tree stop**. Phase 0's
  initial-state step defines the resolutions the run itself applies — a commit,
  or a stash path-limited to the recorded scope's paths that also clears that
  scope's untracked files, never a plain whole-repository stash — the
  recorded-spec-document carve-out (a recorded spec document is never stashed,
  reverted or deleted; its pending change is resolved only by a commit that
  preserves its frozen content, the bytes the spec freeze hashed), the
  by-other-means route, the re-hash whose mismatch is the mid-run spec-change
  stop, and the both-stops precedence that stop and Phase 0 define; those rules
  govern here. Each accepted resolution leaves the tree
  clean and lets the run enter its starting revision, and the run itself only
  commits or stashes — it never reverts, deletes or discards — and never silently
  commits or discards the user's changes. Choosing to leave the changes in place
  leaves the tree dirty, so the build does not begin: the run records the run
  state `stopped` and stays resumable until the tree is resolved. The ask shows
  the inventory of pending changes — each path and whether it is a tracked
  modification or an untracked file — and the approved resolution is recorded
  with that inventory beside the initial-tree state in the ledger header and in
  report §16's resume record, as Phase 0 defines; where a supplied `branch=`
  that already exists also takes the branch-base stop, that stop governs first
  and this resolution is then made on the base the branch-base stop's answer
  chooses, as that stop defines;
- a supplied `branch=` that already exists at a head revision other than the
  starting revision the invocation otherwise implies, so the branch's base and
  the recorded starting revision cannot both be honoured without rewriting
  history. This is the **branch-base stop**: taken before the initial state is
  recorded, it names the branch and both revisions and asks the user to choose
  the base — the branch's head as the recorded starting revision (or, where the
  dirty-tree resolution is a commit, as the base that commit is made on, the
  commit then being the recorded starting revision), another branch, or a
  resolved starting point — and the run never resets, force-moves or rewrites
  the branch. **Each choice's effect on the work branch is defined**: choosing the
  branch's head as the starting revision keeps the supplied branch as the work
  branch, checked out at that head; choosing another branch or a resolved starting point
  leaves the supplied branch untouched and never makes it the work branch, so the
  work branch is a different branch — the same-target resume supplies it as an
  initial-state field and the header records it as the work branch, the
  declaration's `branch=` being re-declared explicitly to that value in the same
  resume rather than silently ignored (a resume that names no work branch keeps the
  run stopped and asks) — and the run never generates a second work branch behind
  the declaration's back. A branch that cannot be checked out cleanly takes the
  same stop, not a second one, and **for that cause the stop's ask is its own:** it
  names the branch, the failed checkout and the conflicting state (another work
  tree holding the branch, or a checkout that would overwrite uncommitted work),
  states the resolution (free the branch or that work tree, or choose a different
  supplied branch), and never asks for a base choice that cannot resolve it; the
  base-choice ask above is the head-mismatch cause's. **Where the
  artifact tree is also uncommitted, this stop governs first:** it is taken before
  the dirty-tree stop's resolution is asked for or applied, its comparison is
  against the pre-existing branch's head before any dirty-tree resolution commit,
  and the chosen base is the base the dirty-tree resolution is then made on —
  where that resolution is a commit, that commit on the chosen base is the recorded
  starting revision and this stop's "the branch's head" choice names that head as
  the base before it, as Phase 0 states. It
  is a post-start stop, not the declaration stop: the run ledger is already open,
  so its stop record is the ledger run state `stopped` and report §16, and the
  same-target resume re-enters this initial-state step once its cause is
  resolved — the base chosen for the head-mismatch cause, the conflicting state
  freed or a different supplied branch chosen for the checkout cause;
- the spec contradicts itself in a way neither a ruling nor a user decision can
  settle — the **spec-contradiction stop**. No ruling, no user decision within
  that spec and no fix increment settles the contradiction, so it has no
  same-target same-spec resume: a same-target same-spec invocation is refused as
  an unresolved cause.
  Its route is the explicit recorded abandonment, or the user's changed-spec
  supersession followed by a fresh run; the changed-spec fresh run may use the
  same target. The stop record states that no same-run resume exists and names
  that route;
- a required declaration field other than `spec=` is missing, a local `refs=`
  path overlaps the artifact's recorded scope, a workspace path (either candidate
  or the run's actual workspace), a recorded prior-run archive path, or the
  target-guard path — the complete record set, the symmetric any-form overlap
  test and the two resolutions are defined in "Reference forms", and both `refs=`
  overlap checks are declaration validation — so a supplied reference would sit
  inside the artifact's recorded scope, a workspace the run writes or the prior
  run's archive, or would enclose the artifact's recorded scope, the run's
  workspace, that archive or the guard; or the invocation
  contradicts itself in a way that cannot be resolved before work starts — for
  example `branch=` on a non-repository target, a file target whose target file
  is one of the supplied spec documents, or a `target=` over which the workspace
  and the artifact root cannot be separated, as "Workspace" defines:
  the artifact root contains both workspace candidates or the target-guard path,
  or neither workspace candidate is outside the artifact root in both
  directions, over both resolved forms, so the run's workspace and guard could
  never be placed outside the artifact and the artifact could not be kept outside
  the workspace written around it; or a `target=` whose artifact root and a prior
  run's recorded workspace or its archive path overlap in either direction over
  both resolved forms, where this invocation would archive that prior run — the
  same containment case, because the prior run's records would land inside the
  artifact root, and never an artifact-scope carve-out for a `.development-loop`
  path. This is the
  **declaration stop**: a pre-run ask, not a run. The `branch=` case, the
  file-target/`spec=` contradiction and the artifact-scope `refs=` overlap are
  established by the prelude's declaration validation — its read-only
  version-control check, its target-and-spec path resolution and its `refs=`
  scope resolution — and the containment case and the workspace, archive and
  guard `refs=` overlap by the prelude's candidate, target-guard-record and
  guard resolution, all before the target guard is claimed. No run workspace, ledger, report,
  target-guard claim, prior-run archive or run artifact is
  opened or written for it, and the run does not start. The ask names the missing
  field or the contradiction — for a containment stop, the artifact root and the
  workspace candidate, guard path, prior run's workspace or prior run's archive
  path it overlaps, with the direction of the overlap; where a prior run's
  records are what overlaps, it also names that prior run, its recorded workspace
  and its archive path, with the two resolutions "Workspace" states — a directory
  target whose artifact root does not overlap the prior run's workspace or archive
  in either direction, or the user's relocation of the prior run's retained
  records out of it; for a file target whose target file is one of the supplied spec
  documents, the target file and that supplied document, with the two
  resolutions — a directory target or a spec outside the target — and the target
  file's read-only status, never an exemption; for an artifact-scope `refs=`
  overlap, the artifact's recorded
  scope and the overlapping path; for a workspace, archive or guard overlap, the
  workspace candidate, the run's actual workspace, the archive path or the guard
  path and the overlapping path — with, for either `refs=`
  overlap, the two resolutions "Reference forms" states for that scope, and the
  goal this invocation armed is closed as
  `not started` with
  it as the close reason — or in the primitive's nearest non-success state with
  the limitation stated in the ask, as a workspace-level refusal closes its goal;
  where it armed none because the primitive holds a single goal still open for a
  prior run, its arming-limitation close (Prelude step 1) is the
  recorded close — and the ask states that close. The stop is resolved only by a new invocation
  that supplies the field or resolves the contradiction; it runs the prelude
  again, and the declaration stop leaves no run record and has no resume path. A
  missing `spec=` is not this stop: an in-scope request without a requirements
  document is the pre-verdict stop `stopped-no-spec` below unless it is refused as
  too small first, and a request out of scope by its kind is refused or
  redirected first. The missing-field ask, the `branch=` contradiction,
  the file-target/`spec=` contradiction and the `refs=` overlap checks this stop
  makes apply only to an in-scope request that is not refused as too small — kind
  first, as Phase 0's kind-and-size precedence defines — and a missing `target=`
  is never converted into a kind refusal;
- the target is a file and an artifact file outside the file target's recorded
  scope is needed — by the supplied spec, or by the code it requires whose check
  needs a separate runner or test file — the file target is invalid for this spec; stop and
  ask for a directory target, record the requirement (the doc requirement, or the
  code requirement that needs the separate runner or test file) and the artifact file
  it requires, and never widen the recorded scope. This is the **file-target
  stop** — its canonical definition — and not the declaration stop: Phase 0's
  file-target validation takes it after the run has started; its stop record is
  the ledger header with run state `stopped` and report §16, and the declaration
  stop's
  no-record and no-resume rules do not apply to it; its only route is the
  recorded route below, which has two branches. **Branch one — explicit
  abandonment:** the user records the explicit abandonment of the stopped run,
  and a fresh run then opens — with the directory target this stop asks for, or
  any other target. That fresh run is a new run, never a **target swap** — the
  stopped run continuing with a different target — which no route permits.
  **Branch two —
  changed-spec supersession:** the user's same-target invocation with a changed
  spec is the user's explicit supersession of the stopped run and a fresh run
  against the changed spec, in which Phase 0's file-target validation re-validates
  the file target under that spec; a changed spec that needs no artifact file
  outside the recorded scope can make the file target valid again. Neither branch
  is a resume: a file-target stop has no same-target same-spec resume — the cause
  cannot be resolved on the same target with the same
  frozen spec, so a same-target same-spec invocation is refused as an unresolved
  cause. The stopped run is never re-targeted in place: branch one's directory
  target is a **new run**, never a target swap inside this run and never a
  same-target resume, and a directory target is never a same-target supersession;
  branch two's fresh run is the changed-spec supersession, never a resume against
  the old spec. The stop record names
  the route the user must record — the explicit abandonment of the stopped run, or
  the user's same-target invocation with a changed spec, as "Workspace" defines —
  and the fresh run archives the stopped run's fixed files and `evidence/` under
  `archive/<prior-run-id>/` before its own ledger opens. A file target whose
  target file is itself one of the supplied spec documents is never this stop:
  the invocation contradiction above and its declaration stop govern it;
- `spec=` selects no qualifying document, the target has no requirements
  document, or the supplied spec set includes a non-qualifying selection — a
  document that is not a source of obligations, or a `spec=` path whose
  directory selects no document: one is required, and a document that states no
  obligations is not one. A set that mixes a qualifying document with a
  non-qualifying one takes the spec-documents probe stop (name the qualifying
  documents explicitly or remove the non-qualifying one); a set with no
  qualifying document — every supplied path empty or non-qualifying, a `spec=`
  that selects none included — is the pre-verdict stop `stopped-no-spec`, for a
  request whose kind is in scope and whose size is not evidently too small, both
  as Phase 0's intake verdict defines; a kind-based refusal or redirect, or an
  in-kind too-small refusal, comes first; every supplied document is frozen
  together once the set is accepted;
- delegation is unavailable, or a delegation fails a second time after its one
  re-dispatch;
- the held spec hash changes mid-run — stop and ask; the hash is recomputed at
  every freeze and again before every pass's verdict, and the run does not
  continue while any ledger-header-recorded spec document differs from its frozen
  SHA-256, so it never continues against the changed spec; a same-target
  same-spec invocation after every recorded spec document is restored to its
  frozen bytes is the run's recorded resume path, as "Workspace" defines —
  a restored document is not a changed spec — and a resumed run with a new spec
  is a fresh run;
- the same check fails twice for the same reason, including a dimension-level
  check that cannot be made deterministic and an inconclusive production probe
  that, with no recorded declaration amendment, leaves P8 unclosable — the
  **repeated-check stop**. In a
  new-artifact run whose every requirement was parked at intake, this stop's
  cause is the unbuilt requirement, so its resume records the answer and performs
  the answered item's build or fix increment before it re-enters the gate, as
  "Workspace" defines — only an answer that changes the park to a build resumes
  it; an acceptance answer does not, and the stop record then states that the run
  stays `stopped`, its record recoverable, with the explicit recorded abandonment
  or the changed-spec supersession followed by a fresh run as its forward route,
  never a `complete-with-decision-owed` completion on an unbuilt artifact. Where
  the repeated failure is an inconclusive production probe with no recorded
  declaration amendment, a fix increment can establish what the probe could not —
  the command, the inputs and the host — and resolve this stop's cause, so the
  resume performs it and re-enters the gate only once that increment has closed,
  as "Workspace" defines: the declaration amendment
  `reference/capabilities.md` defines is recorded in report §2 outside any pass
  and before the next freeze, with the fix increment's Build capture under
  `evidence/<increment>-build/`, as `PROD-<n>-<seq>`, that capture's
  evidence-index entry, and the exact command and inputs, so the row is
  no longer `inconclusive` at the next gate pass. The amendment is evidence for
  the corrected result, never a substitute for the gate pass's own captured run:
  P8's closure is the canonical P8 rule's — the next gate pass's own captured
  run — and the row is never set `present` from the spec or the intake
  declaration alone. A direct re-entry at the
  gate without that increment would fail P8 on the still-`inconclusive` row and
  re-trigger this stop. Where
  the repeated failure is P6's adequacy test of a pass-raised decision item's
  recorded `Why a real block`, the pass-raised immutability rule in "Rulings and
  decision items" above governs: the cause is never resolved. Where the repeated
  failure is
  a dimension-level check that cannot be made deterministic — the case the
  quarantine rule in `reference/check-dimensions.md` records, with the quarantine
  reason and what a
  deterministic check would need — the cause is one no fix or re-run can resolve
  either: the dimension's own check is what twice failed. In both cases no
  same-run resume exists for this failure: the stop record states that fact, and
  the route is the explicit recorded abandonment or the user's changed-spec
  supersession followed by a fresh run, as "Workspace" defines. Where the repeated failure is P7's goal-beneath rule
  failing a goal with no requirement beneath it — a childless goal — the route is
  P7's goal-beneath derivation rule in `reference/check-dimensions.md`: where the
  frozen spec carries a requirement-adding question whose row or rows are missing
  from the ledger, the existing requirement-adding route records each missing
  requirement row beneath the goal outside any pass before the next freeze, and
  the resumed pass judges the goal against that row, so that case has a same-run
  resume; a childless goal whose frozen spec carries no such question has only
  the fresh run against a revised spec — the user's changed-spec supersession of
  the stopped run — so it has no same-run resume, and the stop record states that
  fact, as "Workspace" defines;
- the external-change stop, taken on any of three limbs: the artifact tree
  changes from outside the run — during a pass it aborts that pass under this
  stop (`aborted by stop — no verdict`, with the stop record written immediately
  after the abort, outside the pass) and the frozen revision no longer describes
  the artifact; or, inside a live counted streak, the frozen revision differs
  from the revision the prior counted clean pass recorded — a between-pass
  revision change, whichever writer produced it, which the between-pass revision
  comparison detects and which governs even where the run-accounted determination
  accepts the frozen commit; or, at any freeze (the first gate freeze and the
  first after a reset included), the frozen commit is not run-accounted from the
  run's own records — it is none of the commits the run-accounted freeze rule
  `reference/check-dimensions.md` defines as accepted. In every limb the attempt is not counted and takes no
  verdict, and the run stops and asks before any further work; the
  external-change stop's cause is
  resolved only by restoring the artifact to a run-accounted revision — the tree
  again describing a revision or manifest the run's own records account for — or
  by the explicit recorded abandonment or supersession of the stopped run
  followed by a fresh run; no route accepts the external revision in-run, and
  the stop record states that resolution. A change to a supplied spec document is
  never this stop even where the document lies inside the artifact tree, and that
  holds for a committed edit whose difference names only the ledger header's
  recorded spec-document paths and at least one of those documents no longer
  matches its recorded SHA-256: it is the mid-run spec-change stop above (the
  held spec hash changing), as "Target
  declaration" and C6 define;
- a process-compliance failure cannot be repaired in-run — the fact it records can
  no longer be changed and no fix increment can make it true — the
  **process-compliance stop**. The run stops and
  asks, and the stop is not a dead end: the record stays recoverable, but there is
  no same-run resume — the stopped run is never resumed as the same run — because
  no fix or re-run can resolve a fact that can no longer change. Its route is the
  explicit recorded abandonment or the user's changed-spec supersession of the
  stopped run followed by a fresh run, which may use the same target, as
  "Workspace" defines; the stop record states that no same-run resume exists.

A real block that meets none of the conditions above is not a stop: it becomes a
decision item and the build continues. A real block that meets one of them halts
the run under that list and is never recorded as a decision item instead; the
list above is the complete stop list, and no condition in it is convertible into
a decision item. A production verification that a named, evidenced constraint
genuinely prevents
is escalated as a decision item, not a halt; the canonical
**P8 — production (gate)** definition in `reference/check-dimensions.md` defines
the named-constraint route and what is
never a constraint.

## Invocation examples

Canonical:

- `development-loop target=word-count spec=docs/word-count-design.md`
- `development-loop target=reports spec=docs/reports-design.md refs=../sibling-tools/`
- `development-loop target=auth spec=docs/auth.md refs=refs/,samples/ branch=feature/auth`

Prompts that resolve to the same declarations:

- "build the word-count tool from docs/word-count-design.md" →
  `target=word-count spec=docs/word-count-design.md`
- "implement the auth plugin to the design doc, reusing the sibling tools" →
  `target=auth spec=docs/auth.md refs=../sibling-tools/`

A run against a large artifact usually belongs in its own session: the loop is
long, and the report and the five handoff artifacts are what the run hands back.

## Reference

| File | Contents |
|---|---|
| `reference/capabilities.md` | Capability probes, the declaration table, fallbacks, framework and delegation defaults |
| `reference/check-dimensions.md` | The Prove rows and the Check dimensions, and what closes each |
| `reference/report-template.md` | The report's fixed sections |
| `reference/artifact-formats.md` | The ledger's header, plan, manifest, requirement table, rulings, task log, change-set record, increments, Build delegation records and target conflict inventory; the matrix, the reuse inventory and its consistency-checklist and dependency-table formats, the decision queue, findings, evidence, pass-record and `report.md` pointer formats |
| `examples/worked-run.md` | A condensed run from doc to handoff |

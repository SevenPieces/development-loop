# Artifact formats

The workspace holds fixed files. A run that reaches Phase 1 writes every one of
them; an empty section says so rather than being omitted. A run stopped earlier
writes only the fixed files its stop record and Phase 0 have opened — a
pre-ledger stop opens `ledger.md` and the stop-only `report.md` only — and a
fixed file the run never reached is absent, not empty: its absence records the
step the run never reached, and a resumed run opens it when it reaches that
step. The run never creates an empty placeholder for a fixed file it has not
reached, and the absence of one is never read as an omission to backfill. A fresh-run reset archives a completed
prior run's fixed files and `evidence/`, or a stopped or interrupted prior run's
only after its explicit recorded abandonment or supersession, under
`archive/<prior-run-id>/` inside the prior run's workspace; the archive is a
retained prior-run record, not scratch or generated debris, and cleanup never
removes it. The archive is written only outside the new artifact root:
`SKILL.md` "Workspace" contains the prior run's workspace and its archive path
against the new artifact root and stops the invocation where either overlaps it,
so prior-run records are never archived inside it. The archive is inside the prior run's workspace, which may be the other
working-directory-keyed candidate, and its files are part of the between-pass
window identity `reference/check-dimensions.md` defines wherever they lie: the
archive path is recorded in the new ledger header, and the identity covers the
archived files at that recorded path — inside the new workspace when the prior
run's workspace is the same candidate, or in the other candidate when it is the
other one. A write to an archived file between the counted passes is a
between-pass window write like any other, and the archive is never excluded from
that identity.
The archived files are never read as the new run's evidence. A refusal or
redirected intake's record and a pre-ledger stop record archive a completed prior
run and any prior `not started` record by the archive rule `SKILL.md` "Workspace"
defines, before they open `ledger.md` (the exclusive acquisition `SKILL.md`
"Workspace" defines), and their header carries the archive path and time.

## `ledger.md`

### Header

- Run id (generated fresh and unique at the guard claim, and kept unchanged
  across a same-target resume or a pre-ledger takeover, as `SKILL.md`
  "Workspace" defines), the resolved absolute target, the resolved absolute
  working directory,
  workspace path — the default `.development-loop/` or the deterministic temp
  path defined in `SKILL.md` "Workspace" when the workspace would have overlapped
  the artifact root in either direction, with the recorded temp move — and, where the harness
  exposes session identity, the session that holds the run (the holder the
  liveness check in `SKILL.md` "Workspace" reads), plus the time the header
  opened
- Workspace and target guard: both candidate workspace paths and the candidate
  check result, the target-guard path, the run id and state it recorded at the
  check (or `none (clear)` when no guard record existed for this target), any
  other target-guard record whose recorded workspace path matched a candidate
  and did not refuse this invocation — with its run id, target and state, or
  `none (no matching guard)` — and whether
  this run claimed it (a refused or redirected intake claims it `active` and then
  releases the claim by removing its guard record, so the refusal record names the
  guard path, the run id and state the check saw — or `none (clear)` — and the
  release; the record state `not started` is never a target-guard value; a
  pre-ledger stop records it `stopped`, or `unwritable` when the guard could not
  be written)
- Artifact root when `target=` names a file (its containing directory);
  otherwise record it only when it differs from `target=`
- Prior-run archive (path and archived-at time) when this ledger was opened by
  archiving a previous run's fixed files and `evidence/` — a fresh run, a refusal
  or redirected intake's record, or a pre-ledger stop record. The archived set is
  a completed prior run, a prior `not started` record, or a `stopped` or
  interrupted `active` run archived only after its recorded abandonment or
  supersession; otherwise `none`
- Intake verdict (`accepted` / `refused-too-small` / `refused-out-of-scope` /
  `redirected`; for a pre-verdict stop `stopped-no-spec` or
  `none (prelude guard failure)`, with no intake verdict
  determined), with the doc-scope reason — the doc scope for `accepted`, or for a
  refusal grounded in the doc's scope: a too-small verdict decided from that
  scope, or a kind refusal decided from the document's own scope (a docs-only
  deliverable the document describes) — and, for a request-only refusal or
  redirect that reads no document, one of the four literal forms
  `none (decided on the request: too small)`,
  `none (decided on the request: <spike|prototype|docs-only>)`,
  `none (decided on the request: <hardening|verify-and-fix>)` or
  `none (decided on the request: redirect <named destination>)`, as `SKILL.md`
  Phase 0 defines — for `redirected` the named destination, and the deciding
  orchestrator
- Spec documents with path, SHA-256, size and capture time, and the selected spec
  file list; in a ledger interrupted after it opened and before the spec froze,
  the fields stay empty and the record carries
  `none (not yet frozen — started-pre-freeze)` until the resume re-runs the freeze
  and fills them
- Reference manifest, one row per supplied reference: the reference as supplied
  (`refs=` path, URL or service name); its accepted form — the form `SKILL.md`
  "Reference forms" freezes it by; its freeze identity for that form — a local
  file or directory's per-file SHA-256 map (the `path` and `SHA-256` pair shape
  the Manifest section below defines), a repository or clone's revision together
  with per-file SHA-256 for what the run reads from it, a URL or remote page's
  captured content hash with its retrieval time, a data sample or export's
  SHA-256 together with its schema or row-count manifest, or a declared external
  dependency's captured interface — and the capture time of that reference's
  freeze. This is the reference manifest C7's reference-integrity
  comparison reads. An unusable supplied reference — one no form can read or
  freeze: a missing, mistyped or unreadable path, an empty or unusable directory,
  an inaccessible repository or clone — keeps this one row rather than losing it:
  its accepted-form and freeze-identity cells carry the defined no-form, no-freeze
  value `none (unusable — <reason>)`, the reason naming the failed read, and its
  capture time is the time its usability check ran, since no freeze read
  occurred. The row is never omitted: the manifest carries one row per supplied
  reference whether or not one is usable, and C7 compares this recorded state like
  any other reference state. Its `reuse.md` row is kept too, as the `reuse.md`
  section below defines. Its writer is the reuse/provenance auditor, which creates
  each row with its freeze identity and capture time —
  or, for an unusable reference, with the defined no-freeze value and the
  usability-check time — and removes a removed
  reference's row on the outside-pass route the resume's declaration rule in
  `SKILL.md` "Workspace" defines — that removal is the field's own writer
  acting, never a foreign write to the header. A reference the declaration
  removes has only this row removed while its reuse-inventory row is
  retained, as `reuse.md` below defines
- Goal id and its terminal condition (the condition `SKILL.md` Prelude step 1
  defines: gate completion in either completed state), and the goal's current state (including
  any resume or re-arm operation and the state after it; the interruption-resume
  and stop-resume sub-clauses below each require the **aborted attempt's
  identity** — its gate pass number, or its `<increment>-<attempt>` at an
  increment check — and the revision or manifest identifier it had frozen at its
  freeze, where it had taken one; for a resume after an
  interruption, the takeover of the interrupted run, the interruption, the
  evidence that the prior session had ended, the spec-set comparison and its
  result — the guard-recorded identity for a pre-ledger interruption and for one
  interrupted after the ledger opened but before the spec froze (with the record
  stating that no frozen spec set existed there and that the probe sequence and
  the freeze re-ran), the frozen spec set recorded above for a post-ledger resume
  with one, the declaration comparison the resume's declaration rule in `SKILL.md`
  "Workspace" defines with each field's supplied value, recorded value and route
  — and that identity; for a resume after a stop, the takeover of the stopped
  run, the stop
  condition, the resolved cause, the spec-set comparison and its result where a
  frozen spec set was compared, the same declaration comparison and each field's
  route, and that identity; for a
  refused or redirected intake the `not started` record and, where
  the primitive cannot express that state, the nearest non-success close state and
  the limitation; for a pre-ledger stop the goal left open or paused where the
  primitive supports it — or its arming-limitation close (`SKILL.md` Prelude
  step 1) — the limitation and the prior goal's id as the reason, never a close of
  the prior goal; for a fresh run
  opened through a prior run's recorded
  abandonment or supersession, the prior run's goal id, the close
  (`abandoned` / `superseded`) and the recorded state, or the primitive's nearest
  non-success state with the limitation, or, where no goal primitive is present,
  the prior goal's recorded state and the missing close)
- Starting revision (or `no version control — hash manifest`; in a
  version-controlled target whose repository has no commit, `none (no commits)`,
  the empty repository's recorded starting state) and, in a
  version-controlled target, the repository root — the pre-run
  point the run started from — and whether the initial artifact tree — the
  recorded artifact scope — was clean;
  when it was not, the inventoried pending changes — each path and whether it is
  a tracked modification or an untracked file — recorded beside the initial-tree
  state together with the approved resolution, and the same inventory and
  resolution carried in report §16's resume record, so the two records agree; an
  approved resolution
  commit is that starting revision — the user's baseline made on the base the run
  started from (the pre-existing branch, or the base the branch-base resolution
  established where a supplied existing branch was resolved first) before the
  run's work commits, not a run task commit. The header also
  records the **probe-time target state** — the `HEAD` commit id the target-state
  capability probes observed in the probe run whose evidence is written (after a
  dirty-tree stop, the post-resolution re-run the resume takes),
  `none (no commits)` where the work tree has no commit yet, or `no version
  control — hash manifest` — so a probe entry names the state that run
  observed, never a pre-resolution or stop-time state, and not a later starting
  revision it did not run against
- Work branch (in an existing repository: the branch created or checked out at
  intake, or the supplied `branch=`; outside a repository: `none`) and the
  commit or commits it received — the run's work-branch commit list, maintained
  by the orchestrator outside any pass from the Task log's task-commit lines, in
  the same outside-pass step as the increment's Increments row (`State` and
  `Revision` cells) and before the next freeze, with the run's one skeleton commit
  recorded there where the run created skeleton files and landed no task commit,
  and no run commit recorded where the run created no skeleton file and landed
  no task commit — where no Build increment ran, that commit is the
  orchestrator's too: it is made
  outside any pass in the pre-gate step `SKILL.md` Phase 4 defines, and the list
  records it in that same outside-pass step, before the run's first gate freeze.
  The list is the run-accounted
  account the freeze rule in `reference/check-dimensions.md` reads; its
  task-commit entries agree with the Task log's task-commit lines and the
  Increments table's `Revision` cells, its one skeleton-commit entry — where the
  run created skeleton files and landed no task commit — is the
  run-level skeleton commit with no Task log line to agree with, and C12 audits
  both. The implementer names the commit in the Task log line
  it appends and never writes this list.
- Run state (`active`, `stopped` or `completed`; a refused or redirected intake
  records `not started`, a record state) and the time it was last set — the
  active-run marker a second invocation reads (for an accepted run set `active`
  when the ledger opens, set `active` again with the time by the resume path
  before work resumes and never inside a pass, left `active` by an interruption
  with its holding session ended, `stopped` at a stop and `completed`
  in Phase 5; never updated during a pass; a stop aborts the pass first and its
  `stopped` record is written outside the aborted pass; a pre-ledger stop record
  opens `stopped`; a refused or redirected
  intake's record opens `not started` and that is never the active-run marker)

A refusal record fills only the run identity fields, the prior-run archive field
(the path and archived-at time when it archived a completed prior run or a prior
`not started` record, otherwise `none`), the goal id and its
`not started` close (with the limitation where the primitive cannot express it,
and, where the arming was refused because the primitive holds a single goal still
open for a prior run, its recorded arming-limitation close (`SKILL.md` Prelude
step 1) in place of a close — never
a close of the prior run's goal),
the intake verdict and run state `not started`; the workspace-candidate check
result and the target-guard path are recorded, and the target-guard field records
the run id and state the check saw (or `none (clear)`), the `active` claim this
run made, and the claim's release by removing its guard record at the refusal —
never the record state `not started`, which is not a target-guard value; where
no `target=` was supplied, the target field records `none (not supplied)`, the
workspace-candidate check records that no artifact root was resolved, the
target-guard path and state record `none (no target supplied)`, and no claim was
made, so none is released; the spec, reference, version-control and later header
fields are not reached and say so. No spec is frozen and no probe runs for it.

A **pre-ledger stop record** — `SKILL.md` Phase 0 defines when it is written —
fills the run identity fields
(including the workspace-candidate check and the target-guard path and state), the
prior-run archive field (the path and archived-at time, or `none`), the
intake verdict (`accepted` for a probe stop, `stopped-no-spec`, or
`none (prelude guard failure)`, the last two with no verdict determined), the
goal state — this invocation's goal left open or paused, or, where the arming
was refused because the primitive holds a single goal still open for a prior
run, its recorded arming-limitation close (`SKILL.md` Prelude step 1) — the
limitation and the prior goal's id as the reason — in
place of `left open` / `paused` (the prior goal is never closed or otherwise
touched) — run state `stopped`, the stop condition and what
a resume needs; it has **no probe evidence** — the probes write nothing and the
stop record is written without them — so the stop-only report's §16 records
`none` for probe evidence. **No goal evidence record is written either:** the
stop-only report's §1 goal state is the stopped run's goal record, and no
`evidence/intake/GOAL-<seq>.<ext>` or §7 goal entry is written; a resume that
completes the stop-only report as the run's report writes them then, before the
spec freeze. Only `ledger.md` and the stop-only
`report.md` are opened; `traceability.md`,
`reuse.md`, `decisions.md` and `findings.md` are not reached. The spec, reference,
version-control and later header fields are not reached and say so. No spec is
frozen, and on resume the header is filled as each fact is established. A
declaration stop is not a pre-ledger stop record: it is detected by the prelude's
declaration validation — the missing-field case, the `branch=` case its read-only
version-control check establishes, the file-target/`spec=` contradiction its
target-and-spec path resolution establishes, and the `refs=`-overlap case its
scope resolution establishes — or by the prelude's candidate and target-guard
resolution, which establishes the containment case; either way it is decided
before any guard claim. It opens no workspace, ledger or report, and leaves no
record to resume; `SKILL.md` "Stop conditions" defines it. A guard
failure caused by an unreadable active-run marker, or by a target-guard record
that cannot be read, is the access stop `SKILL.md` "Stop conditions" defines;
its no-record outcome is defined in `SKILL.md` "Workspace" and governs here: no ledger or stop-only report
is opened over the unreadable marker or guard. A workspace that cannot be created,
or an existing one that cannot be opened for writing, writes no record either —
there is nowhere to write it — and is the access stop `SKILL.md` Phase 0's
pre-ledger stop record defines: the guard claim is released where its record is
writable and the goal closes as `not started`. The record is written only for a
guard failure whose candidate records were read and are clear but whose guard
could not be written — the `unwritable` guard failure Phase 0 records.

### Plan

The saved plan — the Phase 1 plan and every recorded amendment — read back
before building: increments in order; per task
its requirements, the check path (a failing test by the independent test
designer, a static validation or recorded walkthrough, or a recorded human
sign-off for a requirement that closes on one), the verification
command (`n/a (human sign-off)` where that path is the sign-off), the commit or
change-set, and every recorded `constraints=` limit,
marking which bound a task or its check, which bound only the production
verification, and which bound neither and are the run-level marking, naming the
run scope the limit bounds. Where a code-producing requirement closes on a recorded human
sign-off, the plan records the sign-off as that requirement's acceptance check —
on its build task or a separate acceptance task — and the build task keeps its
kind's failing test; only the sign-off closes the requirement. Where the sign-off
is recorded on a separate acceptance task, that task's commit-or-change-set entry
is the value `n/a (human sign-off acceptance)` the Task log's cell rule below
defines, it takes no commit and no change-set, and the build task's own commit or
change-set entry and check are unchanged. Every non-parked requirement maps to at least one task; a
parked requirement is recorded as parked with its decision item and maps to no
task. P1's plan-mapping rule verifies this at the gate pass, over the Plan
section, the Increments table and the Task log. The Phase 1 plan is the base; a Phase 2-3 discovery, or an answered item
that changes the mapping, is a **recorded amendment** the fresh on-demand planner
writes here outside any pass, naming what it changes and why, and an amendment is
never presented as part of the Phase-1 plan. The plan is a durable record here.

### Manifest

The hash manifest is the freeze identity for a target without version control:
the artifact's final state, one row per file of the artifact's recorded file
scope. For a directory target that is every file recursively under the artifact
root; for a file target it is exactly the scope `SKILL.md` "Target declaration"
defines, and no other file of the containing directory. That recorded set
is the artifact's file scope: for a file target no other file in the containing
directory is an artifact file, none takes a row, and none counts as a file
present with no row. The scope is recorded with the manifest. The repository's VCS
metadata is outside the artifact's content, as `SKILL.md` "Target declaration"
defines, and takes no row.

| Path | SHA-256 |
|---|---|

The **manifest identifier** is computed from the map's `path` and `sha256` pairs:
sort the rows by the UTF-8 bytes of the recorded path, and for each row
concatenate the path, a NUL byte, the lowercase hex SHA-256 and a newline; the
identifier is the lowercase hex SHA-256 of the concatenated UTF-8 bytes, written
`manifest:<hex>`. The path is recorded relative to the artifact root, uses `/` as
the separator, and carries no leading `./` and no `.` or `..` segment. A path
appears in the map once — the map's scope is one row per file — so this path-only
sort is a total order over the map's rows, and a duplicate path row is not a
valid Manifest. The between-pass window identity's root-tagged row order is stated
in `reference/check-dimensions.md` and applies to that identity only. In a target
without version control the identifier is the revision a pass names and the
handoff baseline; in a version-controlled target the revision is the commit id —
the frozen commit, the head commit of the work branch the ledger header records
(the branch created or checked out at intake) — and this section records the
frozen commit (no path map is
required) while the Task log holds the landed change-set history — in a target
without version control, the change-set records the Task log section defines, and
in a version-controlled target the task commits its lines name.

In a target without version control the map is **initialized in Phase 0 as a
declared intake step**, never generated silently at a freeze and never left to
the first change-set: the reuse/provenance auditor writes one row per existing
file of the recorded file scope — its SHA-256 taken at intake — plus one row for
each repo-ready skeleton file the run creates (and the `NOTICE` when it creates
one), and records the initialization in its intake delegation record and in
Phase 0's exit. An existing artifact's untouched files are therefore covered by
the map before the first freeze; a file outside the recorded file scope never
takes a row.

The run keeps the map current as it lands work: an added file gets a row, a
changed file's row is updated, and a deleted file's row is removed with the
deletion recorded in the Task log. In a run with no Build increment, whose
created skeleton files are completed outside the build, the reuse/provenance
auditor updates each completed file's row to the completed file's hash in the
outside-pass pre-gate step `SKILL.md` Phase 4 defines, before the first gate
freeze, so the row never carries the pre-completion intake hash at that freeze.
At the freeze the map must describe the tree
exactly — every row's file present with the recorded hash, and every artifact
file carrying a row. The tree the freeze checks is bounded by the recorded scope;
for a file target it never includes every file of the containing directory. The
freeze recomputes every row against the
artifact tree,
recomputes the identifier from the result, and records the comparison in the
pass's evidence; a row that does not match, a row whose file is absent, or a file
present with no row is a mismatch. A mismatch's outcome is not an expiry by
default: the freeze rule in `reference/check-dimensions.md` classifies it — the
freeze-failure/expiry outcome, the external-change stop, or the mid-run
spec-change stop, by the comparison's cause and its writer — and that
classification governs, so a mismatch whose only cause is a changed supplied spec
document lying inside the artifact tree is the mid-run spec-change stop, never an
expiry. The header's Starting
revision line records the pre-run starting point. The frozen commit or manifest
identifier recorded here is the handoff baseline, and the orchestrator records it
in this section outside any pass — after the final clean pass and before
the handoff, never between the two counted passes, and in the run-close order
`SKILL.md` Phase 5 fixes after the post-final-pass C10 re-confirmation succeeds
and before report §14's handoff paths record — from that pass's own
`record.md`: the frozen commit the final clean pass froze in a
version-controlled target, or the manifest identifier that pass recomputed and
froze in a target without version control. The write records the pass's frozen
revision, a state reached rather than a new claim; Phase 5 emits the value as one
of the five handoff artifacts.

### Requirement table

| ID | Source | Requirement (restated) | Acceptance criterion | Evidence type | Evidence pointer | Rank | Rank reason | State | Rulings | Unverifiable (proxy) |
|---|---|---|---|---|---|---|---|---|---|---|

A requirement row's `Evidence type` cell is one of the six allowed evidence
types `SKILL.md` "Requirements, evidence and rank" defines — `automated tests`,
`command execution with captured output`, `recorded manual walkthrough`,
`visual capture`, `static validation`, or `recorded human sign-off` (naming the
signer and recording the verdict, as that section requires) — and it is never
empty or any other value, whether the row is `pending`, `implemented` or
`parked`; an empty or other value fails C11, as
`reference/check-dimensions.md` states. An **unverifiable** requirement — one no
allowed evidence type can check — takes the cell from its recorded proxy check:
the cell names the evidence type that proxy check is run or recorded under, one
of the six, the same check the `Unverifiable (proxy)` cell carries and the
`Acceptance criterion` cell states as the recorded proxy. That value records how
the proxy is checked, never that the requirement is checkable: the row is never
exempt from C11, the cell is never empty or a seventh marker, and the proxy is
never closing evidence, so the row stays `parked` with its decision item. The
markers `coverage` and `absence` are
coverage-row markers only, never a requirement row's `Evidence type`.

`State` is `pending`, `implemented` or `parked` for a requirement. A requirement
row removed by a recorded **requirement-removal ruling** — a doc open question's
recorded answer that removed it, `SKILL.md` "Rulings and decision items" — is
absent from this table and from the matrix, and the ruling that removed it
archives the row there, with every cell the row carried before removal: its ID,
`Source`, restated requirement, acceptance criterion, evidence type, evidence
pointer, rank, rank reason, `Rulings` and `Unverifiable (proxy)` cells, and its
state; a requirement
row never disappears without that ruling, and a row missing without one is a P1
failure. The same outside-pass step updates every goal coverage row's
evidence-pointer cell that named the removed requirement ID — in this table and
in the matrix — to the remaining requirement IDs beneath the goal (a non-goal
row's pointer names no requirement ID, so no non-goal pointer is affected); a
coverage row is never left pointing at a removed row, and the goal row the
cascade leaves naming no requirement ID is never `covered`, as P7 defines. The
same outside-pass step that records a requirement row for a requirement-adding
doc open question adds its ID to every goal coverage row's evidence-pointer cell
whose goal P7's goal-beneath derivation places it beneath — in this table and in
the matrix — so the goal's pointer names the added requirement ID; the pointer
records the derivation's set and never defines or widens it, and an added row
the derivation places beneath no goal changes no pointer. Goal and
non-goal rows are coverage rows, not requirements: their evidence-type cell
carries the marker `coverage` (goal) or `absence` (non-goal) — the only two
values of that cell for a coverage row; their evidence-pointer cell carries the
requirement IDs beneath it (goal) — every requirement ID beneath the goal,
whatever its state, and no other — or `n/a (coverage — no evidence-index entry)`
(non-goal), and a goal row that names no requirement ID beneath it is never
`covered` and P7 fails it — including a goal with no requirement beneath it,
where there is nothing beneath it to be terminal; their `State` is
`covered` (goal) or `holds` (non-goal) once P7 confirms — `pending` before — and
they are excluded from the requirement terminal-state count. A goal row is
`covered` only when its evidence-pointer cell names exactly the requirement IDs
beneath it — every one, and no other — and every requirement beneath it is
terminal — implemented with evidence, or
parked with its decision item — and a non-goal row `holds` only when its recorded
absence check passes — the check and what it observed are the pass record's, as
P7's non-goal absence check rule in `reference/check-dimensions.md` defines.
The requirement IDs beneath a goal are those the frozen spec places
under it — with a requirement row lawfully removed under a recorded
requirement-removal ruling accounted for by that ruling, which excludes the
removed obligation from the set and its archived ID from the pointer, as P7's
goal-beneath derivation states: the coverage row's pointer records exactly that
set and never defines or widens it, and
P7's goal-beneath derivation in `reference/check-dimensions.md` has the verifier
derive the set from the frozen spec and record the comparison in the pass
record.

The ledger carries the marker only in its `Evidence type` cell and the pointer
value only in its `Evidence pointer` cell; `n/a (coverage — no evidence-index
entry)` is a pointer value, not a marker. The matrix has no `Evidence type`
column, so a matrix coverage row carries both parts in its single `Evidence
pointer` cell, composed as **`<marker> › <pointer value>`** — the marker first,
then the pointer value (the requirement-ID list for a goal, in the canonical form
below, the n/a text for a non-goal), as this section defines. **The composition has one
delimiter: ` › ` (space, U+203A, space), the same delimiter the `Source`
composition uses; it is the only split a checker takes, so the marker part is the
text before the first ` › ` and the pointer-value part is everything after it.**
Every comparison maps the parts by cell: the matrix's marker part against the
ledger's `Evidence type` marker, and the matrix's pointer-value part against the
ledger's `Evidence pointer` cell. P1's matrix reconciliation and P7's
coverage-pointer integrity split the cell on that delimiter and compare the two
parts; C11's comparison of §4's matrix (or its recorded path) with
`traceability.md` reads the composed cell as one exact value. The marker is never
read as a pointer, and neither the marker nor the pointer is dropped from the
comparison.

**The requirement-ID list has one written form.** The IDs are written in the
ledger requirement table's row order — the order the run assigned them, a
requirement-adding row's ID after the rows recorded before it, and a removed
requirement's ID, whose row the removal ruling archives, where its assignment
placed it — each ID separated from the next by a comma and one space (`R-001,
R-002, R-003`), with no other separator, no space before a comma, no trailing
comma and no text other than the IDs; a list of one ID is that ID alone, and a
goal with no requirement ID beneath it has no list to write — the cell carries no
ID and no placeholder, and P7 fails that row, as above. A cell whose rule defines
a non-ID value carries that value instead of a list — `none (run-level)` for a
`Requirements` cell, `none (run-material P8)` for `Blocked requirements`. It is
the form of a goal coverage row's pointer value — in this table and, after the
matrix composition's ` › ` delimiter, in the matrix's `Evidence pointer` cell —
and of the decision queue's `Blocked requirements` cell in `decisions.md` below;
each of those cells is written and read by it, never by a local convention. The
pointer's two records are therefore the same string for the same set, so P1's
exact-string comparison of the pointer-value part and P7's ID-for-ID comparison of
the ledger's and the matrix's lists can never disagree on it, and a list written
in another order or with another separator is a wrong cell.

`coverage` and `absence` are coverage
markers, not evidence types, and are distinct from the `State` cell's `covered` /
`holds` / `pending`; an empty or other marker on a coverage row is a P7 failure.
Coverage rows have no separate evidence-index
entry. A coverage row's other cells carry defined values, never invented ones:
its `Requirement (restated)` cell restates the goal or non-goal statement from
the frozen spec; its `Acceptance criterion`, `Rank` and `Rank reason` cells each
carry `n/a (coverage row)`; its `Rulings` cell carries `n/a (coverage row)` or
the shaping ruling IDs; and its `Unverifiable (proxy)` cell is empty. A coverage
row's `Rank` is never `core` or `detail`, none of these cells is left blank or
left to a local convention, and P1's spec-completeness and matrix-reconciliation
rules and C11's check
require these values. A requirement row's `Requirement (restated)` cell restates
the frozen spec's obligation at that row's `Source` — the obligation itself,
never a summary of it, never a narrower behavior and never a silently re-scoped
one — and it is never empty or left to a local convention; a row recorded for a
requirement-adding doc open question, whose `Source` resolves to the spec's
statement of the question, restates the requirement the answer would add, as
`SKILL.md` Phase 0's decision-queue rule defines. C11 requires it, and P1's
spec-completeness rule reconciles it with the obligation its `Source` resolves
to, or, for that question row, with the requirement the answer would add.
`Rulings` lists ruling IDs, or the stated no-ruling
placeholder `—` for a requirement row no ruling shaped; the cell is never empty
and never a local convention, and C11 checks it as
`reference/check-dimensions.md` states. `Source` is
`<spec path> › <heading> › <position>`: the path as recorded in the header's spec
list, the heading text, and the position (section number, row, bullet or line
range), so the obligation resolves in the frozen spec; a bare section number is not
the full source. P1 checks the cell — a missing component, a bare section number
or an empty cell fails P1 — and the matrix row's `Source` is checked the same way. Every requirement row's rank carries its reason — a coverage
row's `Rank` is `n/a (coverage row)`, as above — and every
requirement row's evidence pointer agrees with the matrix's pointer for the same
requirement. The matrix is initialized from this table in Phase 0; an increment
check records the proved requirements' state and evidence pointer in the matrix,
and the analyst copies those cells back here outside the pass before the
increment is recorded `closed` and before any gate freeze, so the two records
agree for every requirement (`SKILL.md` Phase 3). P1's matrix reconciliation
rule in `reference/check-dimensions.md` also checks the matrix's row set and
every cell that restates a ledger cell; a matrix row the ledger does not have,
or a matrix cell that differs from its ledger row, fails P1. Only an
`implemented` row's `Evidence pointer` resolves to an evidence file and an
evidence-index entry. For a `parked` row the evidence pointer names its decision
item (for
example `D-1`), and the decision queue entry is the linked record; it resolves to
no evidence file and gets no evidence-index entry. A `pending` row's `Evidence
pointer` carries the placeholder `—` — the stated no-pointer value, never an
evidence path, a decision-item ID or any other value — until the row becomes
`implemented` or `parked`; it is the cell's only pending value, and C11 checks it
as `reference/check-dimensions.md` states.
`Unverifiable (proxy)` is empty unless the requirement is unverifiable: it then
carries the flag, the closest proxy check and the decision-item ID, the
`Acceptance criterion` cell names that recorded proxy rather than a measurable
criterion, and the requirement's `State` is `parked` with that item. It is a
cross-cutting flag, never a third terminal state, and its count is the report §3
unverifiable count.

### Rulings

| ID | Requirements | Decision | Evidence | Rationale | Cost if wrong |
|---|---|---|---|---|---|

`Requirements` names the requirement IDs the ruling shaped; for a ruling that
shapes no requirement — the LICENSE ruling (which also records the family
determination), and a run-level policy ruling — it records `none (run-level)`.
It is never empty, and C11 checks that it is present and uses one of those two
conventions. A
**requirement-removal ruling** — the only form that removes a requirement row —
names the removed requirement ID or IDs in `Requirements`, quotes the doc open
question and the recorded answer in its `Rationale` cell, together with the
reason the answer removed it, archives the removed row (ID, `Source`, restated
requirement, acceptance criterion, evidence type, evidence pointer, rank, rank
reason, `Rulings`, `Unverifiable (proxy)` and state before
removal) in that same `Rationale` cell, one labelled field per archived cell, and
gives the cost if wrong; the removal is applied only through it, as `SKILL.md`
"Rulings and decision items" defines.

The ruling ledger is this `Rulings` section of `ledger.md`; the handoff names
`ledger.md` and the section, never a separate file. It is one of the five handoff
artifacts and does not change that count.

### Task log

| Task | Requirements | Increment | Commit / change-set | Check command | Result | At |
|---|---|---|---|---|---|---|

`Result` is `pass` or `fail`, the outcome of the recorded `Check command` on the
recorded commit or change-set; a line is a completed line only when its result is
`pass`, and a task with no completed line is not done, whatever the diff says.
`At` is the timestamp at which the recorded `Check command` produced the recorded
`Result` — when the check ran and the line was appended — and it is a record
cell, never blank: `reference/check-dimensions.md` C12 checks that every line
carries it and, where the check's captured output is an indexed evidence item,
that it agrees with that entry's timestamp. The `Requirements` cell names the
requirement IDs the task serves — every requirement ID whose implementation or
proof the task carries — or `none (run-level)` for a task that serves only a
run-level defect or a pure refactor and claims no requirement; it is never
blank, and C12 checks that its value is one of those two.

**The change-set record (a target without version control).** The
`Commit / change-set` cell of a task line that lands a change names the task's
change-set ID,
`cs-<increment>-<task>` (`<increment>` is the increment's `Increment` value in
the Increments table — the value that line's `Increment` cell carries — and
`<task>` is that line's `Task` value), and the implementer records that
change-set in this section, with the task line it appends and the Manifest-row
updates the change lands: one entry per path the applied change added, changed
or removed, and,
for a file target whose change touches the target file, one entry for the
recorded embedded test region of that file. The record is written outside any pass, is part of the
history the Manifest map's current state does not keep, and is never rewritten;
a pass writes no change-set record. It is the landed change-set history P3's
sign-off revision rule and P10's embedded-region reading read.

| Change-set | Path | Change | SHA-256 before | SHA-256 after |
|---|---|---|---|---|

`Change` is `add`, `change`, `remove` or `embedded region`. A path entry's
`SHA-256 before` is the Manifest row's hash before the change — `none (file
added)` for an add — and its `SHA-256 after` is the file's hash after it —
`none (file removed)` for a remove; those are the values the Manifest row is
updated from and to, and the file hash is the whole file's, not a region's. An
`embedded region` entry names the target file in `Path` and carries the recorded
embedded test region's SHA-256 before and after the change, which a change that
does not touch the region leaves equal. Where the change introduces a region that
did not exist before, the `SHA-256 before` is `none (region added)` and the
`SHA-256 after` is the introduced region's hash after the change — where the
independent test designer introduces the region, that is the designed region's
hash recorded as the embedded-region baseline; where the change removes the
region, the `SHA-256 before` is the region's hash and the `SHA-256 after` is
`none (region removed)`; where the region exists on both sides, both cells carry
the region's hash. The
entry is never omitted because the region does not exist on one side, it is never
a second file entry, and the file's own path entry still records the file's
hashes. Every
change-set that touches a file target's target file carries that region entry,
with equal before and after hashes where the region itself was not changed; a
change-set whose entries name no path of the target file leaves the region
unchanged at that change-set. Read the entries by path and time: P10 compares the
region's `SHA-256 after` at the task's change-set with the recorded
embedded-region baseline the Build delegation record carries, and
P3 reads every change-set recorded after a sign-off — its Task log line's `At`
after the sign-off's recorded time — for the paths of the requirement's
implementation. For a file target the target file's own path entry and its
`embedded region` entry are both that implementation: a change to either after
the sign-off — a change confined to the region included — is a change to the
requirement's implementation and requires a new post-build sign-off, and P10's
region-authored reading does not narrow P3.

**The no-change value for a separate sign-off acceptance task.** A requirement
that closes on a recorded human sign-off records that sign-off as its acceptance
check on its build task or, as `SKILL.md` Phase 1 permits, on a **separate
acceptance task** beside it. That acceptance task lands no artifact change — its
only product is the captured sign-off, which is workspace evidence under
`evidence/<increment>-build/` and not artifact content — so its
`Commit / change-set` cell carries
`n/a (human sign-off acceptance)`: never a commit id, never a `cs-<increment>-<task>`
change-set ID, and never an empty commit in its place — the task takes no run
commit at all, so there is no commit for it to name. The task takes no change-set
record either, and its line is neither a task-commit line nor a change-set
record, so the header's
work-branch commit list records no entry for it and P3 reads no change-set of
its. Its other cells are the ordinary ones: `Check command` is
`n/a (human sign-off)` — the recorded sign-off is that task's check, and no
static validation or walkthrough is substituted for it — its `Result` is `pass`
only when the captured post-build
sign-off exists against the built revision — the task's own completeness
condition under `SKILL.md` "Requirements, evidence and rank", and a necessary
condition of the increment's build-complete state — its `At` is that capture's
recorded time, in agreement with the evidence index that the `At` cell's rule
above requires, and its `Requirements` cell names the requirement it closes. The
build task beside it is unaffected: it names its own commit or change-set, keeps
its kind's check, and its line is the ordinary change-landing line. The default
route — the sign-off recorded on the build task — creates no such task: that
build task's cell names its own commit or change-set as any change-landing
task's does, and this rule changes nothing on it.

### Increments

| Increment | Requirements | State | Revision |
|---|---|---|---|

`State` is `open`, `build-complete` or `closed`: `build-complete` is the Phase 2
exit (all writes landed, nothing in flight), and `closed` only after a green
increment check. `Revision` is the revision or manifest identifier the recorded
state was reached at; an `open` row records `none (build in progress — no frozen
revision)`, because no such state or revision is reached yet; a `build-complete`
row records the revision or manifest identifier the row is build-complete at — in
a version-controlled target, the work-branch head commit over the clean
build-complete tree, which is the increment's latest task commit — or, where a
later fix increment's landed build changed the tree the row was waiting on, that
fix increment's latest landed commit — and the entry the header's work-branch
commit list records for it, and in a target without
version control, the manifest identifier recomputed over the recorded artifact
scope at that clean tree, from the Manifest map as the records stand when the
cell is written; the orchestrator records it with the `State` cell
outside any pass, and updates it outside any pass and before the next freeze
whenever a change landing before that freeze changes the revision or manifest
identifier the row is build-complete at — a fix increment's landed build that
changes the tree the row was waiting on, or a change to the recorded artifact
file scope or to the Manifest map the identifier is computed from, the
outside-pass re-establishment that follows a freeze failure under the freeze
rule in `reference/check-dimensions.md` included — so the cell is never stale
when a check freezes; a `closed` row
records the frozen revision its increment
check took at its freeze and passed on, as that check's pass record names it —
the same value the row was build-complete at when the check froze, never a
different or earlier one. An
increment opened as a fix increment closes by the same rule: one
opened from an increment check is verified by that whole-increment-check re-run,
and the orchestrator records its `closed` state on that green result; one opened
from a gate pass closes on its own green increment check. Every increment — a
plan increment or a fix increment opened later — takes its own `Increment`
identifier and its own row in this table, so a fix increment never reuses a plan
increment's identifier or overwrites a plan increment's evidence; its Build
evidence goes under `evidence/<increment>-build/` and its check evidence under
the `evidence/<increment>-<attempt>/` directory of the check that closes it, as
the `evidence/` section defines. A failed increment check that returns the
increment to Build — for a same-increment repair or a
dimension fix taken there — records that row `open` again: the orchestrator
makes the transition outside any pass,
and the `Revision` cell records `none (build in progress — no frozen revision)`
until the row next reaches `build-complete`. A row kept `build-complete` because
the repair is delegated to a fix increment stays `build-complete`, its `Revision`
cell following that fix increment's landed build by the update rule above, and is
closed by that fix increment's own check or the shared whole-increment-check
re-run, as `SKILL.md` Phase 3 states. Only a `build-complete` row returns to
`open`: a `closed` row is
never reopened, and its state and `Revision` cell are never rewritten to an
earlier state. A regression in a requirement the row proved is repaired by a
new task — in the current increment's Build at an increment
check, or in a fix increment — as `SKILL.md` Phase 3 states, and not by
reopening the row. The
`Requirements` cell is the orchestrator's record of the Plan section's increment
mapping — every requirement the increment claims — and it is updated outside any
pass, in the same outside-pass step as the Plan amendment, whenever a
requirement is parked, re-mapped, or added to or removed from the increment; no
pass writes it, and P1's plan-mapping rule reads it at the gate pass. A fix
increment that claims no requirement — one opened for a run-level defect such as
a failed Check dimension or a failed gate row that no requirement owns, or a
pure-refactor increment — records `none (run-level)`; an increment that claims
requirements names their IDs. The cell is never blank, and C12 checks that it
carries requirement IDs or that marker. The
`Revision` cell is the orchestrator's as well: it records the value defined
above, and it is written outside any pass with the `State` cell. No pass writes
the Increments table.

### Build delegation records

Each increment's **Build delegation record** is part of that increment's record
and lives in this Increments section of `ledger.md`. It records, for every Build
role the increment is staffed with — the implementer, the independent test
designer and any other Build role — the role, the fresh agent, the scope the
delegation covers (its inputs and deliverables), the **what each received**
receipt recorded in the row's `Scope` cell — the material the delegation gave
the role, and, for an independent role, the target, the change, the acceptance
criteria and the frozen spec — the delegation's constraints (its `constraints=`
limits and any other constraint it is given), the evidence the agent must
return, the exact revision or manifest it covers (or, before one exists, the
frozen spec set and the target's starting state) and the fresh-per-increment
confirmation. That enumeration is canonical: a section that writes, reads or
audits the record binds to it here rather than restating its fields.

| Increment | Role | Fresh agent | Scope | Constraints | Evidence to return | Revision or manifest covered | Fresh-per-increment confirmation |
|---|---|---|---|---|---|---|---|

The `Scope` cell carries the delegation's inputs — the **what each received**
receipt — and its deliverables, and the `Constraints` cell carries its
constraints; a record missing either is an incomplete delegation record.
The `Fresh-per-increment confirmation` cell
records the confirmation that the agent was staffed fresh for this increment —
a new, independent agent that held no role in an earlier increment, check or
pass — and is the cell C12 audits for that rule. The orchestrator writes the record outside any pass when the increment's Build is
staffed, updates it when a same-increment repair is re-staffed, and records the
test designer's returned embedded-region baseline in it where the target is a
file target whose durable test is embedded, as the embedded-region baseline
paragraph below defines; a fix
increment opened as its own increment has its own record. It is a delegation
record, not a pass output: no pass writes it, and it is not written between the
two counted passes. It is the delegation record P10 closes on for the independent
test designer, and C12 audits every Build role's row against the fresh-agents and
no-double-role rules and audits each independent Build role's `Scope` receipt for
the context isolation `reference/capabilities.md` defines; a Build role staffed
with no recorded row is a C12 process-compliance failure, and P10 has no
delegation record to close on. The
record exists only where a Build increment is staffed: a run with no durable test
and no Build delegation record — no Build increment ran, as when every
requirement is parked at intake — owes none, and P10 closes on the
reuse/provenance auditor's recorded `no test introduced — P10 not applicable`
with the reason, as `reference/check-dimensions.md` defines.

The independent test designer's row names hermetic acceptance tests — no real
external services; only the isolated production verification may use them — as a
deliverable and in the evidence it must return, the authored test files being
that evidence. Every Build increment staffs the independent test designer, so
its row is present in every increment's record, including where the increment has
no durable test to author: the row records that outcome in its `Scope` cell, with
its `Evidence to return` and `Revision or manifest covered` cells filled as this
format requires, and it is never dropped for having nothing to author. The verifier's independent code review of the
diff is the check for it, as `SKILL.md` Phase 3 states; no separate dimension is
created.

For a file target whose durable test is embedded in the recorded test region, the
test designer's row also carries the **embedded-region baseline**, one entry per
task whose durable test is embedded: the task, the region's marker or section,
and the SHA-256 of the region's content as the designer authored or modified it.
The designer returns that baseline with its deliverable, and the orchestrator
records it in the row's `Evidence to return` cell outside any pass, before the
implementer's change begins. It is the pre-implementation state P10 compares the
region against: the implementer's change-set for P10 is the task's recorded
commit or change-set read outside that region, and a region that differs from the
baseline at that commit or change-set is an implementer change inside it. The
record makes the required order observable: the baseline entry — the task and the
region's hash as the designer left it — is written before that task's change-set
is recorded, and the change-set shows no implementer change inside the region, so
the region's hash at that change-set equals the baseline. In a target without
version control the change-set record's `embedded region` entry carries that
state: its `SHA-256 after` equals the baseline hash and, where that change
introduced the region, its `SHA-256 before` is the `none (region added)` form; a
`SHA-256 after` that differs from the baseline is an implementer change inside
the region and fails P10. In a version-controlled target the region at the task's
recorded commit equals the baseline, and that commit is the change-set read
outside the region. The baseline is a returned-evidence record, not a pass output:
no pass writes it.

### Target conflict inventory

| Path | Conflicting doc requirement | Disposition | Approval / evidence |
|---|---|---|---|

Existing files in `target=` that conflict with the doc's target state are left
in place unless the doc itself requires the removal; a removal records the doc
requirement that authorized it and its evidence. A removal the doc explicitly
requires is authorized by that requirement and is not the
irreversible-or-destructive-action stop; any other removal waits for explicit
approval. For a file target, the target file itself is an existing file of the
recorded file scope: it gets a row when it exists and conflicts with the doc's
target state, and that row is the one the reuse rule's content-change route acts
under. The inventory also includes, for a file target, every existing
artifact-root skeleton file (`README.md`, `LICENSE`, `.gitignore`,
`.gitattributes`) — a file the repo-ready skeleton creates only when it is
absent, and whose content the run may replace only under the target-conflict
row's `replace (approved)` approval and evidence — and
every existing `NOTICE` file, with its conflicting-requirement cell naming a
conflicting doc requirement or `none (artifact-root skeleton)` (or `none
(artifact NOTICE)` for the NOTICE file), and the approval / evidence required
before the run replaces its content; no other file of the containing directory is
inventoried. A supplied spec document that lies inside `target=`'s scope is never
a row here: `SKILL.md` "Target declaration" makes it a read-only input that the
run never adapts, replaces or removes, and the inventory excludes it — it is
never a conflicting file for this inventory, and its exclusion is never a
missing row. The inventory is built in Phase 0 by the reuse/provenance auditor
and is a Phase 0 exit artifact: every existing conflicting file — for a file
target, the target file included when it exists and conflicts — and, for a file
target, every existing artifact-root skeleton or `NOTICE` file gets a row, or a
run with neither records `none`. A row whose approval or evidence arrives mid-run
is updated by the auditor outside any pass, before the next freeze; a pass writes
no row here. C5 checks that it exists, that every existing conflicting file has a
row — for a file target, the target file itself when it exists and conflicts,
and every existing artifact-root skeleton and `NOTICE` file — and that each row's
`Disposition` and
`Approval / evidence` are as defined below.

`Disposition` is one of:

- `keep` — the file is left in place and its content is not replaced; appending a
  required attribution without removing existing content is not a replacement.
  The `Approval / evidence` cell records `n/a (left in place)`.
- `remove (doc-required)` — the doc requirement named in the previous cell
  requires the removal; the `Approval / evidence` cell records that requirement's
  citation and the removal's evidence (the command or change-set and its
  capture). This removal is not the irreversible-or-destructive-action stop.
- `remove (approved)` — the removal is not doc-required; the
  `Approval / evidence` cell records the user's explicit approval (who, when and
  the approval record) and the removal's evidence. Without that approval the row
  may not be acted on.
- `replace (approved)` — the run replaces the file's content; the
  `Approval / evidence` cell records the user's explicit approval and the
  replacement's evidence (the new content and the check that covers it).

An empty or other `Disposition`, or an `Approval / evidence` cell missing what
its disposition requires, is a C5 failure.

## `traceability.md`

The matrix Prove reads. It is initialized in Phase 0 by the requirement analyst
from the ledger's requirement table — every requirement row plus every goal and
non-goal coverage row — and starts in step with the ledger. An increment check
then records, inside its declared pass-scoped outputs, the state and evidence
pointer of the requirements it proved — including a requirement it re-proved in
its cumulative Prove, whose pointer follows the latest proving capture, while the
earlier capture stays indexed as pass evidence and is never overwritten; the gate
pass writes no matrix row; and
the analyst keeps the ledger's requirement table in step with the matrix outside
the pass, as `SKILL.md` Phase 3 states. A requirement parked by a decision item
gets its parked state and decision-item pointer in the matrix and in the ledger
table from the analyst outside the pass. A goal or non-goal coverage row is
`covered` / `holds` only once P7 confirms it, recorded by the analyst in the
matrix and the ledger table outside the pass; before that it is `pending`, and a
goal row is `covered`, and a non-goal row `holds`, only under the condition the
Requirement table's coverage-row rule states above.

| ID | Source | Criterion | Evidence pointer | State | Rank | Rulings | Unverifiable (proxy) |
|---|---|---|---|---|---|---|---|

A matrix coverage row carries both parts of its ledger coverage record in its
single `Evidence pointer` cell, composed as the Requirement table section
defines — `<marker> › <pointer value>`, marker first: the marker `coverage`
(goal) or `absence` (non-goal), then the pointer value — for a goal, the
requirement-ID list the ledger's `Evidence pointer` cell carries, in the canonical
list form the Requirement table section defines; for a non-goal,
`n/a (coverage — no evidence-index entry)`. The cells, their values, the
composition (including its single ` › ` delimiter) and the comparison mapping are
the Requirement table section's, which defines them once;
P1's matrix reconciliation and P7's coverage-pointer integrity split the cell on
that delimiter and apply that mapping, and neither the marker nor the pointer is
dropped from the comparison.
The `Unverifiable (proxy)` cell mirrors the ledger's: it carries the flag, the proxy
and the decision-item ID for an unverifiable requirement and is empty otherwise.
For a coverage row, the `Criterion`, `Rank` and `Rulings` cells carry the
coverage-row values the Requirement table section defines — `n/a (coverage row)`
in `Criterion` and `Rank`, and `n/a (coverage row)` or the shaping ruling IDs in
`Rulings` — and `Unverifiable (proxy)` is empty; a matrix coverage row that
differs from its ledger row in any of those cells, or that carries a non-empty
`Unverifiable (proxy)` cell, fails P1.
`Source` uses the ledger's composition, and the requirement rows' `Evidence
pointer` and `Rulings` values are the Requirement table section's, which defines
them once; the matrix mirrors the ledger row for row and agrees with it, as
P1's matrix reconciliation checks. A coverage row follows the coverage
convention above and gets no evidence-index entry.

## `reuse.md`

### Inventory

| Candidate | Kind | Disposition | Reason | Source | Taken | Changed | Why changed | License | NOTICE |
|---|---|---|---|---|---|---|---|---|---|

`Kind` is `substance` or `form`; `Disposition` is `copy`, `adapt`, `imitate` or
`ignore`. An `ignore` still carries its reason. An unusable supplied reference —
one no form can read or freeze — keeps its row here with `Disposition` `ignore`,
`Kind` `substance` (the closest defined value for a reference whose content was
never read), and its `Reason` cell recording the failed read and that no material
was taken, as its `Reference manifest` row records it; the row is never omitted.
An adapted copy also carries a
short note at the unit saying what changed and why, and the row and the note
agree. The `NOTICE` column records the path of the artifact's NOTICE file when
one is required, or why none is; a required NOTICE file that is absent from the
artifact is a C3 failure. Any material taken from a reference or an existing
artifact that later shows up in the artifact without a row is an unrecorded
lift — except a supplied spec document that lies inside `target=`, which
`SKILL.md` "Target declaration" makes a read-only input and which takes no row
here. The run's own authored files — the run-created repo-ready skeleton files
included — are not lifts merely because the run wrote them: a file authored from
no reference and no existing artifact takes no row, and material inside one that
is taken from a reference or an existing artifact is inventoried like any other
taken material. **A copied family `LICENSE` is that taken material:** it takes a
provenance row — source, what was taken, `Changed` `none` for a verbatim copy,
why changed, `License` and `NOTICE` — and its run-level LICENSE ruling records
the license the artifact carries without standing in for the row.

**A lifted unit's sanitization pass is recorded in its row where the pass changed
the unit:** the `Changed` cell records the sanitization or what was replaced, and
`Why changed` records why — the sensitive material the pass removed — so the row
and the on-unit note agree and C3 reads the record. A reference excluded from the
copy because it carries sensitive material records the exclusion in its `Reason`
cell (the worked run, `examples/worked-run.md`, records `contains credentials`
there);
a row that sanitized
silently, or copied a unit without passing it through the sanitization pass, is a
C3 failure.

A reference the run's declaration removes mid-run keeps its row here: the row and
every provenance cell it carries (`Source`, `Taken`, `Changed`, `Why changed`,
`License`, `NOTICE`) are retained, its `Reason` cell records the mid-run removal
and the capture time beside its existing reason, and only the ledger header's
reference-manifest row is removed. `Kind` and `Disposition` stay within the value
sets above — a removal is recorded in `Reason`, never as a new `Disposition`
value — and C3 continues to read the retained row, so a lifted piece's provenance
is never deleted by a reference removal.

### Existing artifact

When `target=` already holds an artifact, every existing reuse candidate
`SKILL.md` Phase 0 defines gets a row here;
a supplied spec document that lies inside `target=`'s scope is not a reuse
candidate and takes no row — `SKILL.md` "Target declaration" makes it a read-only
input the run never adapts or replaces — and
the other files of a
file-target artifact scope — the artifact-root skeleton files and an existing
`NOTICE` — are not reuse candidates, because the target conflict inventory and
the repo-ready skeleton rules govern them. Existing code is thereby treated
as one more reference to reuse or replace rather than silently rebuilt from the
doc:

| Path | Disposition | Reason | Requirement / target-state obligation |
|---|---|---|---|
| | `reuse` / `adapt` / `replace` / `ignore` | | |

`reuse` keeps the file's substance because it already serves the target state;
`adapt` records that its substance should serve the target state with
modification; `replace` records that the doc's target state replaces its content
or role; `ignore` records that it is outside the content the target state
governs and is left untouched. The doc wins: each disposition serves the doc's
target state. The disposition is a reuse judgment, not a removal or a write by
itself: a file that conflicts with the target state also has a target conflict
inventory row, and the leave-in-place rule, a doc-required removal and that
row's approval / evidence govern what happens to the file itself. A content
change to an existing file — including the change an `adapt` judgment calls for —
is authorized only by that row: it is made under `replace (approved)`, with the
user's explicit approval and the replacement's evidence recorded. A `keep` row
means the content is not replaced, so it cannot carry an in-place `adapt`: a
`keep` + `adapt` pair is inconsistent, C5 fails while the two records disagree,
and the auditor resolves it — a `reuse` / `ignore` judgment, or a `replace
(approved)` row with its approval — before the gate. A doc requirement to change
an existing file's content, with no recorded approval, is the
irreversible-or-destructive-action stop in `SKILL.md` "Stop conditions", never a
silent rewrite and never a decision item that lets the build continue; a doc
requirement that removes the file is the `remove (doc-required)` route, whose
reuse judgment is `replace` — an `adapt` judgment retains the file and changes
its content — and the
target content is built at that path after the removal. A `replace` disposition
alone neither removes nor overwrites the file.

**A pre-existing durable test admitted by P10 is recorded in its existing-artifact
row, and that row is the provenance record P10 requires.** The row is written at
intake, before any Build work: its `Path` cell names the test file — the record's
source — for a separate test file its `Disposition` is `reuse`, the judgment that
admits the file
unchanged, and its `Reason` cell states that the file pre-exists as a durable
test and is admitted without modification, with the source and license the
material the run read establishes, or `none established` where it establishes
none. The row's intake record is the pre-existence record, corroborated by the
intake state the ledger header
carries: in a target without version control the Manifest map's row with the
file's intake SHA-256, in a version-controlled target the starting revision the
ledger header records or, for a pre-existing uncommitted file, the inventoried
pending changes it records — and
the implementer's recorded change-sets evidence the non-modification: the task
commits or change-sets the Task log records touch no such test file, and in a
target without version control its Manifest row still carries the intake
SHA-256. For a file target whose pre-existing durable test is the embedded test
region, the target file's existing-artifact row is that record — its `Reason`
cell naming the pre-existing embedded test region the plan identifies — and the
region's admitted state is the embedded-region baseline, its non-modification
read from the change-set outside the region as P10 defines. A test claimed
pre-existing with no
such row is not admitted: P10 fails.

A run with no existing artifact records `none`.

### Consistency checklist

| Dimension | Reference expectation | Artifact state | Result | Ruling |
|---|---|---|---|---|

The checklist is derived from the spec and the references, with the spec winning
where it is explicit; the `Reference expectation` column records that merged
expectation. Dimensions: file and directory layout, naming conventions,
document structure, CLI/API surface, visual design tokens, output and error
format, architecture and layering. The checklist
records which references were treated as the family (the supplied references that
share the artifact's kind or lineage), or `no family`. The durable `Artifact
state`, `Result` and `Ruling` cells are the **current per-line assessment**: at
intake they record `none (no pass yet)`, and after
each increment check, outside any pass and before the next freeze, the
reuse/provenance auditor copies the assessment the consistency reviewer recorded
in that check's `record.md` into the durable checklist. The same auditor updates
those cells whenever a ruling recorded in the fix loop changes a line's
assessment — including a fix loop with no increment check — outside any pass and
before the next freeze; the `Ruling` cell then names the ruling the current
assessment rests on. Inside a live counted
streak `reuse.md` is not rewritten — the artifact cannot change there, so the
assessment stands — and no write touches it between the two counted passes. The
consistency reviewer records its per-pass assessment in its own pass record, which
is the authoritative assessment for that pass; a pass never writes `reuse.md`.
**When no increment check has run** — a run with no increments, every requirement
parked at intake — the first assessment is the consistency reviewer's gate-pass
assessment, and the durable cells are still `none (no pass yet)`; C2's
no-increment rule in `reference/check-dimensions.md` defines that first gate
pass's failure and the auditor's copy of the assessment into these cells outside
the pass before the next freeze. No pass writes the durable cells, and a
`none (no pass yet)` cell is never treated as an assessment.
`Result` records `pass` or the deviation together with its ruling; a deviation
from the family cites the spec's text in its `Ruling`.

### Dependencies

| Name | Version (pinned exactly) | Requirement served | Reason | License | Maintenance | Activity | Security | Standardness | Cost | Footprint | Decision |
|---|---|---|---|---|---|---|---|---|---|---|---|

The table is created in Phase 0 as part of the reuse inventory, with a row for
every dependency established at intake — each declared external dependency and any
dependency the frozen spec names — or recording `none`; a dependency chosen during
Build is added by the reuse/provenance auditor on demand, outside any pass, before
the next freeze, like a new provenance row. A pass writes none of these records.
A dependency with no row is a Check failure. `Decision` is `adopt`, `replace` or
`exclude`: `adopt` when the dependency is used as recorded; `replace` when it is
the replacement for one that failed the selection criteria, with the replaced
dependency named in `Reason`; `exclude` when it failed and the unit that needed
it was adapted, replaced or excluded, with the reason in `Reason`. An empty or
other value is a C8 failure.
Every selection criterion has its
own cell — license compatibility (`License`), maintenance and activity
(`Maintenance`, `Activity`), security posture (`Security`), standardness
(`Standardness`), cost (`Cost`) and footprint (`Footprint`) — and each records
the weighing, not a bare default; C8 reads every one of those cells.
`Reason` records why the dependency
exists and, for a declared external dependency, why it cannot be copied and where
its interface is reproduced. A paid service's cost is its `Cost` cell's weighing,
and its credentials and availability constraints are recorded in `Reason` beside
the dependency's reason. A dependency that fails the criteria mid-run is
replaced and the replacement recorded. A dependency is a package consumed from
its own published source and pinned to an exact version here. A library that is
also a given reference is depended on through its published package, never
through the supplied reference path; a package built from or pointed at the
reference path is a copy and follows the copy rule.

## `decisions.md`

| ID | Question | Options | Recommendation | Cost if wrong | Blocked requirements | Why a real block | Status | Answer used | What changed |
|---|---|---|---|---|---|---|---|---|---|

`Status` is `open` or `answered`. An answered item records the answer used and
what changed — `What changed` carries the increment that built it: when the
answer unblocks a build or fix increment, the cell names the increment the
answer's Plan amendment maps the requirement to, and when that increment's build
lands the analyst updates the cell outside any pass to name the increment that
actually built the requirement, before the next freeze, so P6 reads the built
increment and never only the mapping; a
requirement-level acceptance answer that needed no build records
`none (accepted park)` in place of the increment; the run-material P8 item, which
parks no requirement and whose named-constraint acceptance owes no build, records
`none (accepted production gap)`; where a fix increment's Build capture under
`evidence/<increment>-build/` and its
recorded declaration amendment establish the production run, that item instead
records the amendment and its captured run in `Answer used` and the named
constraint's supersession in `What changed`, as `SKILL.md` "Rulings and decision
items" defines; a removal
answer records the **requirement-removal ruling**'s ID and the removal there;
and a **re-block** records the later real block that re-parked the requirement,
its cause and the new item's ID — the timing and
streak rule for an answer that arrives during a pass is stated in `SKILL.md`
"Rulings and decision items". For the human-sign-off item, `Answer used` records
the answer-time form `SKILL.md` "Requirements, evidence and rank" defines — the
signer by a role or function title for the signing function with a specific
occupant who will sign, that party's agreement to give the sign-off, and the
route and timing of the post-build capture. That role title, the party's
agreement and the route and timing are the minimal recorded answer that satisfies
the requirement, and the role title is its only answer-time form; the later
pointer re-recording, the occupant's establishment by that recorded agreement,
and the post-build sign-off's naming of the signer and recording of the verdict
are that block's. The signer's personal identity (the consented role or
identifier the sign-off evidence carries, and any name) appears only in that
evidence and its evidence-index entry, as `SKILL.md` "Hygiene" defines, and never
here. The
`Blocked requirements` cell names the blocked
requirement IDs in the canonical requirement-ID list form the Requirement table
section defines, or, for a run-material item that parks no requirement (the P8
production gap), `none (run-material P8)`: either kind is a real block, never an
empty cell, and either keeps the run from being `achieved` while the item is open.
A removed item keeps naming the removed requirement IDs and its `Status` is
`answered` with the ruling ID in `What changed`, as P6's removal case in
`reference/check-dimensions.md` defines. The answered item whose requirement a
later real block re-parked keeps naming the requirement IDs its answer built, and
its `Status` is `answered` with the re-block, its cause and the new item's ID in
`What changed`, as P6's re-block case defines.
A decision item raised at a pass is written in full by that pass, this cell
included, as its declared output; the pass knows what it blocks, and the
orchestrator records the parked states and the item's consequence outside the
pass and never fills this cell later, so there is one writer for a pass-raised
item. Outside any pass the queue's writer is the **requirement analyst**: it
writes a decision item raised outside a pass — the Build no-authorable-check
real block `SKILL.md` Phase 2 defines — in full, this cell included, and for
every answer it records the item's `Status`, `Answer used` and `What changed`,
`Answer used` recording the user's stated answer and its provenance — that the
answer is the user's, and the answer as the user gave it — never an answer the
run supplied, inferred or self-accepted, as `SKILL.md` "Rulings and decision
items" defines,
updating `What changed` outside any pass when the answered item's build lands so
it names the increment that actually built the requirement;
the orchestrator never writes a queue row or an answer cell. A pass remains the
sole writer of the items it raises and of their `Blocked requirements` cell, and
the analyst writes an answered pass-raised item's answer cells only, never that
cell, so each row keeps one writer at each stage. A pass-raised item's recorded
`Why a real block` is immutable, as the pass-raised immutability rule in
`SKILL.md` "Rulings and decision items" defines: no later writer fills or
rewrites it. A P6 adequacy failure on that cell makes the pass not clean and
recurs, and the second failure for that same reason takes the repeated-check
stop with its no-same-run route, as `SKILL.md` "Stop conditions" defines. That
immutability is scoped to a pass-raised item: for a
requirement-level item that the analyst writes outside a pass, where P6's
adequacy test fails the recorded `Why a real block`, the analyst corrects that
cell in the fix loop before the next freeze only together with the evidence the
test reads — the recorded concrete requirement, doc or authority fact that makes
a wrong guess a real block, never a restatement of the conclusion — and the next
pass re-tests it; a rewrite of the cell alone to pass P6 is the same failure,
and the pass-raised no-same-run stop is not extended to these items, as
`reference/check-dimensions.md` defines.
P6 checks the agreement in both directions, as the canonical P6 rule in
`reference/check-dimensions.md` defines.
A recorded gap is not a row here: it
lives in report §16 and stays recorded there after settlement, with its state
(`open` or `settled`) and its settlement. The queue is never emptied; it is the
record of what was asked and decided.

## `findings.md`

| ID | Title | Severity | Reproduction | Current state | Recommendation | Closure attempt | Closed by | Requirements |
|---|---|---|---|---|---|---|---|---|

Severity: `High` (correctness, security, data loss), `Medium` (functional
defect, reliability, significant deviation), `Low` (maintainability, docs),
`Trivial` (cosmetic). Severity classifies a defect's impact; it is not the
`SKILL.md` "Stop conditions" high-severity-risk test. A High-severity defect
that is itself such a risk — a production disturbance, a data loss, a security
exposure — takes that stop and is never fixed in-run or parked; a High-severity
defect that is not such a risk is fixed in-run — a C1–C12 dimension defect is
never parked — or, for an acceptance-check defect, parked only where the
real-block test is met, as `reference/check-dimensions.md` states. `Current
state` is `open` — the defect remains in the
delivered artifact — or `closed` — a later fix increment closed it on recorded
evidence, as the closing route below defines. `Requirements` names the
requirement IDs the defect affects,
or `none (run-level)` for a defect that no single requirement owns; it is never
empty, and C12 checks it. `Closed by` carries `n/a (open — no closing fix)` for
an `open` entry, and for a `closed` entry the closing record below. The file is
the **residue record**: only defects the run could not close when it promoted
them enter it, each with its closure attempt, and an entry enters as `open` — so
a defect fixed before promotion is never present and `closed` is set only by the
closing route. A promoted entry that a later fix increment closes is never
deleted and does not stay `open`: it moves to `closed` on that increment's
recorded closing evidence, so the file records both the residue the run carried
and the residue it later closed; a workaround or partial
mitigation is recorded in the entry's `Closure attempt`, not as a different
state.

**The closing route.** A promoted `open` entry closes only on the fix
increment's recorded closing evidence, and only the orchestrator, the file's
outside-pass writer, records it: the entry's `Current state` becomes `closed`,
and its `Closed by` cell carries the fix increment's ID, the revision or manifest
identifier it closed at, the captured closing evidence path — the test that would
have caught the defect or, where the defect's check is not a test, the capture of
that same check in the pass that proves the fix (the P8 production run for a
production defect, the C4 scan for a hygiene defect), indexed as C9 requires —
and the green increment
check or gate pass acceptance that closed it, all from the ledger's Task log and
Increments table and the accepting pass's record. The update is made outside any
pass, before the next freeze. An entry is never deleted or dropped in an update:
a bare delete, or a `closed` entry whose `Closed by` cell carries no closing
evidence, is a C12 failure and a truthfulness failure. A `closed` entry is the
record of a defect the run found and later closed — not open residue — and is
never rewritten to `open`.

**The closure attempt.** The `Closure attempt` cell carries what was actually
tried, in three parts: (i) the **action attempted** — the exact command, method,
walkthrough or step taken to close the defect, never an intention or an
assertion; (ii) the **evidence** — for an executed attempt the command and its
captured output path under the run's evidence (indexed as C9 requires where it is
an evidence item), for a non-executed attempt the recorded observation and where
it was taken; and (iii) **why it did not close** — what that evidence shows about
the item still standing, or what the attempt demonstrated about why the item
cannot be closed the way tried. A workaround or partial mitigation is recorded
here as what was tried and what it left. A `closed` entry keeps in this cell the
attempts it survived before the closing fix; the closing fix's own evidence is
the `Closed by` record, never a rewritten attempt. Where no attempt is possible at all, the
cell instead carries a **no-attempt determination**: the concrete obstacle, the
observation that establishes it, and what would unblock the attempt; it is never
accepted where an attempt could have been made, and it never replaces an attempt
the run could make. It is a last resort, never a first record: an obstacle the
run could remove, or one that only makes the attempt slow, costly or
inconvenient, does not establish that no attempt is possible. A
**placeholder** — an entry that says only that closing was attempted, is
impossible, is out of scope or will not be fixed, without the action, the
evidence and the reason — **is not a closure attempt**, satisfies no rule that
requires one, and never promotes a defect here. A defect has **survived every
recorded closure attempt** only when every attempt recorded for it has that
content and the last recorded attempt's evidence shows the defect still stands as
its `Reproduction` describes at the recorded state, or where no attempt could be
made and the no-attempt determination carries that content and its evidence
establishes the obstacle; an entry whose last attempt's evidence shows the defect
closed is not `open` residue — it is `closed` on that evidence through the
closing route, never deleted — and one that carries neither an evidenced attempt
nor such a determination does not belong in this file at all. The recorded gaps
in report §16
carry the same closure-attempt content, and a recorded gap's closure attempt also
records what settling it would need, by the per-kind value `SKILL.md` "Rulings and
decision items" defines; C11 audits them there and C12
audits this file. An empty or other `Current state` or `Severity` value is a C12
failure, and so is a
`closed` entry without its `Closed by` closing record. The residue rule,
including how a pass's raised findings are recorded and how an entry is promoted
here and closed, is stated canonically in `reference/check-dimensions.md`. C12
checks that each entry's provenance is accounted for: a defect fixed before it
was ever promoted, or one with no closure attempt, is not present as an entry,
and a promoted entry closed later carries its closing record. A parked
requirement-level defect is not present
either: its decision item and the parked requirement's ledger and matrix pointer
carry it. A defect fixed
before promotion is evidenced by the captured closing evidence of the check whose
failure raised it — its test where a test detects the defect, otherwise the
capture of that same check in the pass that proves the fix — and does not appear
here; a different check's capture is never that evidence, and a written argument
never substitutes for the capture. The file is opened at intake as
an empty live record with its table
header,
stays empty until the orchestrator promotes a residue outside any pass before the
next freeze, and is finalized and emitted by Phase 5, which adds no entry; it is
not a pass output and no pass writes it. The file
seeds `hardening-loop`'s findings-driven mode: its `open` entries are the known
defects, and a `closed` entry is the record of a defect the run later closed, not
an open one — the triage reads each entry's `Current state` and `Closed by` cell.

## `evidence/`

One captured output per file, named `<SCOPE-ID>-<seq>.<ext>`, under the directory
that captured it: `evidence/intake/` for intake evidence, `evidence/pass-<n>/` at
the gate, `evidence/<increment>-<attempt>/` at an increment check, and
`evidence/<increment>-build/` for an increment's Build-time evidence — its
per-change security/privacy scan, a requirement's human sign-off, and a fix
increment's captured production run (the run a production-row declaration
amendment rests on included) — Build captures, never a pass directory. **The
`<increment>` and `<attempt>` placeholders resolve to recorded values:**
`<increment>` is the increment's `Increment` value in the Increments table (the
value the change-set ID `cs-<increment>-<task>` carries) and `<attempt>` is the
run-chosen attempt discriminator, unique within that increment's attempts — the
worked run's letters are an example, not the rule. `SCOPE-ID` is a
requirement ID or a run-material scope ID, and a run-material scope ID is
either a pass-entry scope ID — `P<n>` for a Prove row, `C<n>` for a
Check dimension (C12 included, as `C12-<seq>`) — or one of the four run-level
scope IDs — `CAP-<n>` for a capability probe,
`GOAL` for the goal, `SCAN-<n>` for an increment's per-change
security/privacy scan capture, and `PROD-<n>` for a fix increment's captured
production run, the run a production-row declaration amendment rests on
included. For `CAP-<n>`, `<n>` is the capability probe's own number in the Phase 0
probe sequence `reference/capabilities.md` defines — `CAP-1` is the methodology
framework probe's capture, `CAP-5` the version-control probe's, and `CAP-8` the
spec-documents probe's — a stable per-capability number, never a capture ordinal;
a later capture of the same probe in the same directory is `CAP-<n>-<seq>`, with
`<seq>` the capture ordinal below. For `SCAN-<n>` and `PROD-<n>`, `<n>` is the run-global ordinal of the
capture of that kind — the run's first per-change scan capture is `SCAN-1`, the
next `SCAN-2`, and the run's first captured production run is `PROD-1`,
whichever increment produced it (`fix2`'s in the worked run is `PROD-1`) — never
the covering increment's index and never a fix-increment sequence: the
identifiers the increments carry, `inc1` and `fix2`, are not numbers. The
`<seq>` component is the **per-directory, per-scope capture ordinal**: the first
capture of a given scope ID in a given evidence directory is `-1`, the next
`-2`, and so on, in the order the captures land in that directory, so the name
is unique within the directory and no capture overwrites another; the `<n>`
values above are separate from `<seq>` and unchanged. A
pass-entry scope ID names a pass's own capture, written by that
pass; the four run-level scope IDs name the run-level non-pass entries report
§7 defines, recorded outside any pass and never by a pass. A
capability probe is captured as
`evidence/intake/CAP-<n>-<seq>.<ext>`, and the goal record as
`evidence/intake/GOAL-<seq>.<ext>`; the evidence index points both there.
Requirement evidence keeps its `<REQ-ID>-<seq>` name — a human sign-off captured
in Build at `evidence/<increment>-build/<REQ-ID>-<seq>.<ext>` — and the
per-change scan's
capture keeps its `SCAN-<n>-<seq>` name under `evidence/<increment>-build/`, with
its index entry a run-level non-pass entry naming the increment and the
change-set or commit it scanned; the sign-off's index entry is the orchestrator's
non-pass entry naming the requirement, the signer, the verdict, the capture path
and the built revision, recorded outside any pass when the sign-off is captured.
A fix increment's captured production run keeps its `PROD-<n>-<seq>` name under
`evidence/<increment>-build/`, and its index entry is a run-level non-pass entry
naming the fix increment, the exact command and inputs, the host, the capture
path and the revision or manifest identifier the run executed against, recorded
by the orchestrator outside any pass; where the run is the one a production-row
declaration amendment rests on, the amendment's §2 record names this entry. It is
Build evidence and never a pass's own P8 result.
A pass captures evidence
only into its own directory and never overwrites another pass's evidence; it
captures nothing into `evidence/<increment>-build/`, and the Build scan's
capture is never offered as, adopted as or substituted for the pass's own C4
evidence. The
report's evidence
index names, for every evidence claim: requirement or run-material
scope ID, command or method, output path, revision and timestamp. The revision
cell is never empty and never names a revision the evidence did not run against:
for pre-revision intake evidence it is the pre-revision
identity — for a target-state capability probe on an existing target, the target
state observed by the probe run whose evidence is written (the post-resolution
re-run after a dirty-tree stop), carrying the observed `HEAD` commit id,
`none (no commits)` where the work tree has no commit yet, or `no version
control — hash manifest`; the entry carries that one observation and never a
pre-resolution or stop-time state, and never a later starting revision the
written evidence did not run against; for a probe on a not-yet-existing target,
`starting-state`;
for a session-capability probe (framework, delegation or goal), `starting-state`;
for the references probe, the reference state captured at intake (the recorded
reference manifest identity and its capture time); for the spec probe, the
SHA-256 of each selected document as the probe read it, with the freeze read's
own hashes recorded in the ledger header; and for the goal record,
`starting-state` — the goal record is
written before the spec freeze, so no revision exists to name. For implementation
and execution evidence it is the revision or manifest identifier the evidence ran
against. A parked-state claim is not an evidence item and gets no index entry; the
ledger and matrix pointers and P6 close it. The command is exact for executed
evidence; a recorded walkthrough or visual capture names the capture method and
tool; a recorded human sign-off names the signer — only in the narrow
signer-identity field `SKILL.md` "Hygiene" defines, a role or identifier the
signer chooses and consents to record — records the verdict, gives the
sign-off capture path and timestamp, and names the revision it signed, with
`n/a (human sign-off)` in the command field. That revision is the built revision
the sign-off addresses: a sign-off captured before the requirement's
implementation exists, or naming a revision that predates it, is not evidence for
that requirement and closes nothing. At every gate pass the signed revision is
compared with that pass's frozen revision: the sign-off closes the requirement
there only when the two match, or when the requirement's implementation is
unchanged since the signed revision with the comparison recorded as P3's
sign-off revision
rule in `reference/check-dimensions.md` defines, and a change to the
implementation after the sign-off invalidates the entry exactly as that rule
states. Evidence that cannot be pointed at is not
evidence.

### Pass record

Each pass writes its own record as `record.md` in its evidence directory —
`evidence/pass-<n>/record.md` at the gate,
`evidence/<increment>-<attempt>/record.md` at an increment check. It is part of
the pass's declared pass-scoped outputs and is the pass record, not a captured
output, so it does not take a `<SCOPE-ID>-<seq>.<ext>` name. It carries: its
identity — the run-global pass number at the gate pass, or
`<increment>-<attempt>` at an increment check, which carries no gate pass
number; the revision or manifest identifier it froze — for a freeze-failure
attempt, which froze no revision,
`none (freeze failure — no revision established)`; the freeze's recorded
comparisons — the run-accounted frozen-revision comparison and its result, the
recorded spec-document hash comparison and its result, in a version-controlled
target the `HEAD`-equals-frozen-commit comparison, the work-branch identity
comparison and the clean-status check, and in a target without version control
the Manifest-map recomputation and the recomputed identifier — and the repeated
comparisons before its verdict with their result, the recorded spec-document
hash comparison included;
inside a live streak at
the gate, the window identity or window comparison, and, where
`reference/check-dimensions.md`'s between-pass window rule requires it, the
same-revision comparison against the previous counted clean pass's recorded
revision, the observed hash of that previous `record.md` (recorded for audit) and its observed
state under that route — which a counted window requires to be the read-only
state the closing clean pass recorded — and the between-pass account
determination when the revisions differ; when the pass seals the record that
opens the counted window — the closing clean pass's own `record.md`, the closing
record the between-pass window rule defines — the
read-only mechanism and the state it applied to its own `record.md`; where the
platform cannot enforce the read-only state, the mechanism failure, the state it
could apply and the `not clean` result, with the process-compliance stop the run
took recorded outside the pass, as the named mechanism
constraint
`reference/check-dimensions.md` defines; when the
pass's consistency reviewer
checked C2, its per-line `Artifact state` / `Result` / `Ruling` assessment of every
durable checklist line, which is the authoritative assessment for that pass; the
declared output
paths; the P7 goal-beneath derivation — for each goal coverage row the pass
judges, the requirement-ID set derived from the frozen spec and its comparison
with the coverage row's pointer, which the verifier records; the P7 non-goal
absence checks — for each non-goal coverage row the pass judges, the absence
condition derived from the frozen spec, the method or command run, and what it
observed, which the verifier records, as `reference/check-dimensions.md` P7's
non-goal absence check rule defines; every finding
it raised (ID, title, severity, description with its reproduction — the observed
current-state evidence of the defect — its recommendation, and the affected
requirement IDs or `none (run-level)`, plus `closure attempt: pending` — the pass
is a raise record, not a resolution record, because no closure attempt exists
when it raises a finding; the attempt is made in the fix loop, and a defect
promoted to the findings file carries its attempts in that file's `Closure
attempt` column; the title, severity, reproduction, recommendation and
requirement IDs are exactly what the promotion transcribes into the findings
file); every decision item it
raised; every quarantined check it recorded, with its scope (requirement-level or
dimension-level), reason and what a deterministic check would need; its own
verification result (`clean`, `not clean`, or `expired — no verdict` with the
recorded change or failed freeze comparison that expired it; `green` is never a
value here — it is the informal synonym for `clean` defined in
`reference/check-dimensions.md`), which is the pass's
record of its Prove and Check rows and not the orchestrator's gate verdict;
and its delegation record (the roles and the fresh agents
that staffed them, what each received, and the fresh-per-check confirmation) —
the staffing record report §15 reproduces for this pass — its skills record (the
skills it invoked at the steps it runs, with the evidence of each invocation and
any skip recorded as an explicit decision with its reason — its Prove's
independent code review included), which report §15 reproduces for this pass —
and,
at an increment check, the roles not engaged on that increment and why, and at a
gate pass, the roles not engaged on the run and why (the Build roles included in
a run that staffed no Build increment) — a record, not additional staffing. A
known residue the pass notes is not a raised finding:
it keeps its existing findings-file entry and is not recorded with a new
`closure attempt: pending`. The
report's §13 is assembled from the gate passes' records as `report-template.md` §13
defines,
with the fix increments between passes named from the ledger's Increments table.
The record also carries the method used to keep each command's writes out of the
artifact tree, where the pass used a disposable copy or redirected paths. The
orchestrator's gate verdict is not part of this record: it is the run-level
decision recorded at run close in report §13, never between passes.

## `report.md`

See `report-template.md`. The report is the human-facing record; the files above
are the machine-checkable one. The report's substantive sections are not pass
outputs; a pass writes only its declared evidence-index entries in report §7.

# Run report template

Every run writes this report to `report.md` in its workspace. All sections are
present in every run. A section that does not apply says so and why; it is never
dropped for "obviously passing". A refused or redirected intake is not a run:
its fixed record is the ledger header and the intake verdict field, as `SKILL.md`
Phase 0's intake verdict governs, and it opens no report and owes none. A
workspace-level refusal is not a run either and opens no report; `SKILL.md`
"Workspace" governs it. A resume declaration refusal — a same-target resume
invocation refused for a contradicting `branch=` or an unrouted `refs=`,
`constraints=` or `skills=` — is not a run either and opens no report; `SKILL.md`
"Workspace" governs its announcement and goal close. A pre-ledger stop writes a **stop-only report**:
§1 and §16 are filled as far as the run reached, and §2–§15 and §17 say that
the run stopped before they were reached. Its §1 goal state is the stopped run's
goal record: a pre-ledger stop writes no `evidence/intake/GOAL-<seq>.<ext>` and no
§7 goal entry, and a resume that completes the stop-only report as the run's
report writes that goal evidence record and its §7 entry then, before the spec
freeze, as `SKILL.md` Phase 0 defines. The exception is the guard-failure stop
taken because the active-run marker or the target-guard record cannot be read: it
opens no ledger and no
report, as `SKILL.md` "Workspace" defines. The uncreatable-workspace stop is the
same: no workspace can be opened, so it writes no ledger and no report, as
`SKILL.md` Phase 0 defines. A declaration stop writes no report: it
is a pre-run ask that opens no run, as `SKILL.md` "Stop conditions" defines.
## §1 Run record

- Run id (from the ledger header):
- Workspace path (also recorded in §17):
- Target:
- Intake verdict: `accepted`, with the doc-scope reason (the doc's scope, as
  `SKILL.md` Phase 0 defines) and the deciding
  orchestrator; or, for a pre-verdict stop, `stopped-no-spec` or
  `none (prelude guard failure)`, with no intake verdict determined, as
  `SKILL.md` Phase 0 defines.
- Resolved declaration (every field, with stated / defaulted / inferred, and the
  prelude's read-only version-control check result where a `branch=` was
  supplied):
- Spec documents with SHA-256 and size (with the selected file list):
- Reference state (per-form freeze, captured at intake):
- Goal id and final state (`achieved` / `complete-with-decision-owed`; the
  canonical completion-state rules, including open decision items and
  run-material items, are in `SKILL.md` "What this is"; a stopped run records the
  goal left open or paused — or its arming-limitation close (`SKILL.md` Prelude
  step 1) in place of `left open` / `paused`, never a close of the prior goal; a resumed run records the goal
  resume or re-arm operation and the state after it; a fresh run opened through a
  prior run's recorded abandonment or supersession also records, from the new
  ledger header, the prior run's goal id and its `abandoned` / `superseded` close
  — or the primitive's nearest non-success state and the limitation, or, where no
  goal primitive is present, the prior goal's recorded state and the missing
  close):
- Interruption record: the interruption record defined by the ledger header's
  `Goal id and its terminal condition` field in `reference/artifact-formats.md`,
  from the ledger header, or `none`:
- Stop-resume record: for a resume after a stop, the stop-resume record defined
  by that same ledger header field in `reference/artifact-formats.md`, from the
  ledger header, or `none`:
- Run state: `active` / `completed` / `stopped` — the state as of the report's
  last update; the ledger header is authoritative for the live state, and a pass
  never updates it.
- Started / finished (or stopped at):

The close-time fields of §1 (goal final state, run state, finished time),
§2's production-row close record and §8's production-verification record — the
captured run, or the named constraint and its evidence — are assembled
in Phase 5 after the final clean pass, as `SKILL.md` "Phase 5" governs; they are
run-close records, never pass outputs, and are never written between the two
counted passes.

## §2 Capability declaration

One row per capability: probe, result, behavior used, fallback, evidence. The
production row names the host or harness, the command and the inputs; a new
artifact's row is `present-unexercised` where its host or harness exists, and
`absent` where the host or harness itself is absent. The production row's result
cell, its `Evidence` cell and what the row must reach are defined by the
canonical P8 rule in `reference/check-dimensions.md`; it governs here, and the
named constraint's record, with its decision item, is also kept in §8. The
production row's `Evidence` cell carries the Phase 0 probe observation that
established the result
— and, where the result cell was amended, the amendment's captured-run evidence
with that observation — and states its P8 route, whose evidence at every gate
pass is the pass's own P8
record and captured evidence; C11 audits the route against that record. In Phase
5 the cell also names that §8 record, assembled from the final pass's own record
and evidence: it is derived from the pass record, not a new claim, no pass writes
§8, and a gate pass depends on its own record, never on an unwritten §8 record.
The orchestrator records this section from the probe evidence at intake and, at
intake staffing, from the delegation row's first successful dispatch: that update
sets the row's result cell to `present` and its `Evidence` cell to carry the probe
observation and the dispatch record — what was dispatched and what it returned —
as `reference/capabilities.md` defines. Outside any pass in the fix loop it
records the production row's named-constraint route,
and outside any pass before the next freeze it records a declaration amendment of
the production row with the fix increment's Build capture under
`evidence/<increment>-build/` and that capture's evidence-index entry — never an
increment-check capture, because P8 is not evaluated at an increment check;
Phase 5 adds only the close-time pointer to §8. No pass writes this section.

## §3 Requirement summary

| Count | Value |
|---|---|
| Tracked requirements — the ledger's requirement rows (goal and non-goal coverage rows excluded; a removed requirement is counted in its removed row below, not here) | |
| Implemented with evidence | |
| Parked with decision item | |
| Removed under a recorded requirement-removal ruling (not a terminal state; the ruling is recorded in §5 and archives the row) | |
| Pending (no terminal state yet — a stopped or in-progress run; never a terminal state) | |
| Unverifiable with proxy (a cross-cutting flag; each is also counted in its terminal state) | |

In a completed run the ledger's requirement table holds no `pending` row: every
requirement row it holds is counted in exactly one terminal state — implemented
with evidence or parked with a decision item — and the pending count is 0, because
the gate requires every requirement terminal. A requirement lawfully removed under a
recorded requirement-removal ruling is no longer a ledger requirement row — the
ruling archives it — so it is counted in the removed row, from the archived rows
the ruling ledger's removal rulings carry, and disclosed in §5; it is neither
implemented nor parked, and it is never `pending`. A stopped or in-progress
run reports the counts it reached and the pending remainder: a requirement with no
terminal state yet stays `pending`, the ledger state `reference/artifact-formats.md`
defines, and is counted in the pending row, never reported as implemented or
parked. Unverifiable is a flag, never a third terminal state, and an unverifiable
requirement is `parked` with its decision item. The unverifiable count reads the
ledger rows whose `Unverifiable (proxy)` cell carries the flag. Goal and non-goal
coverage rows are not requirements for this count; P7 reports their coverage.

## §4 Traceability matrix

The matrix itself, or its path in `traceability.md`. Every requirement row —
ID, source, criterion, evidence pointer, state, rank, rulings, and the
`Unverifiable (proxy)` cell where the flag applies; a parked row's evidence-pointer
cell names its decision item — plus the goal and non-goal coverage rows. The
coverage rows carry the coverage-row convention `reference/artifact-formats.md`
defines: `n/a (coverage row)` in `Criterion` and `Rank`, `n/a (coverage row)` or
the shaping ruling IDs in `Rulings`, and an empty `Unverifiable (proxy)` cell.

## §5 Rulings

Each ruling: ID, requirement IDs (or `none (run-level)` for a ruling that shapes
no requirement), decision, evidence, rationale, cost if wrong. A
requirement-removal ruling also quotes the doc open question and the recorded
answer and archives the removed row, as `reference/artifact-formats.md` defines.

## §6 Decision queue

Each item: ID, question, options, recommendation, cost if wrong, blocked
requirements (or the run-material scope it blocks, `none (run-material P8)`, when
it parks no requirement), why the block is real, status, and for an answered item
the answer used and what changed — the canonical `decisions.md` columns, with no
increment column of its own. `What changed` carries the increment that built the
unblocked requirement (the durable `decisions.md` cell, updated outside any pass
when the build lands, as `reference/artifact-formats.md` defines), `none
(accepted park)` for a requirement-level acceptance
answer that needed no build, `none (accepted production gap)` for the
run-material P8 item's named-constraint acceptance (that item parks no
requirement), the named constraint's supersession for a run-material P8 item that
a fix increment's declaration amendment closes (that route never accepts a gap
that no longer exists), the requirement-removal ruling's ID
and the removal for a
removal answer, or the later real block, its cause and the new item's ID for
a re-block. Where a fix increment's declaration amendment closes the run-material
P8 item, its `Answer used` names the declaration amendment and its captured run's
evidence-index entry, as `reference/artifact-formats.md` defines. For the
human-sign-off item's `Answer used`, the cell content and the
no-personal-identity rule are those `reference/artifact-formats.md` defines; §6
reproduces the cell.

The report's mirror sections reproduce durable records and must agree with them:
§3's counts reproduce the ledger's requirement table, §4 reproduces the
traceability matrix (or its recorded path), §5 reproduces the ledger's `Rulings`
table (`ledger.md`) and §6 reproduces
`decisions.md`; §9 reproduces the consistency checklist in `reuse.md`; §10 mirrors
`reuse.md` and its dependency table, §11 reproduces the security/privacy
scanner's C4 capture that §11 names, and §12 mirrors
the ledger's target conflict inventory and the repo-ready record C5 checks. For
every entry a mirror section carries, its content must agree with the durable
record, and the section states no fact the record does not; a discrepancy is a
finding, and the durable record is authoritative. C11's close condition scopes
the mirror comparison at an increment check and keeps the gate pass's comparison
total. At a gate pass, §3's counts are
checked against the ledger's requirement table, §4's matrix (or its recorded
path) against `traceability.md`, and §11 against the C4 capture it names, whose
identity §11's own definition below fixes.

Each mirror section has a named writer, working outside any pass, so a durable
record that changes outside a pass has a resolver: the **requirement analyst**
owns §3, §4, §5 and §6, and updates them with the ledger's requirement table,
`traceability.md`, the ledger's `Rulings` table and
`decisions.md`; the **reuse/provenance auditor** owns §9, §10 and §12, and
updates them with `reuse.md`, its dependency table and the target conflict
inventory — the §9/checklist pair is one such update; the **orchestrator**
records §11 from the security/privacy scanner's recorded C4 capture that §11
names, which is the
source, and also owns §1, §2, §8 and §13–§17. The orchestrator also owns §7's
non-pass entries, written outside any pass; a pass writes only its own declared
§7 entries and never a non-pass entry or another pass's entry. Each mirror-section writer
updates its section from the durable record it mirrors, outside any pass and before
the next freeze, never inside a pass and never between the two counted passes.
The durable record remains authoritative, a pass never writes a mirror section,
and C11's stale-section finding is resolved by that section's named writer
outside the pass before the next freeze. Phase 5 assembles the orchestrator's
run-close records from the final pass's own record and evidence, as
`SKILL.md` Phase 5 defines.

## §7 Evidence index

Each evidence claim: requirement or run-material scope ID, command
or method, output path, revision, timestamp; for a human sign-off, the signer, the
verdict recorded, the sign-off capture path and the built revision it signed. C1's own capture is recorded in
that form on either route: at the gate pass, the executable route's build, test
and run commands with their isolation method and the reference-path scan; at an
increment check, its build and test commands with their isolation method and the
reference-path scan; and, on
the non-executable route, its static-validation command or method and its real
host/harness exercise — or, at an increment check under the P8 named-constraint
route for a genuinely absent host — established at intake, or established late
with the same full package — the static validation
and the record of the exercise's deferral to the gate; each with its revision
and timestamp. Neither route is
omitted or recorded as "n/a". The revision is never an empty
cell: a pre-revision intake item carries the pre-revision identity
`reference/artifact-formats.md` defines; a parked-state claim is not an evidence
item and gets no entry, and P6 closes it. A pass writes only its own declared
evidence-index entries here, never a non-pass entry or another pass's entry; the
section's non-pass entries — the run-level evidence (the intake probe, the goal,
the per-change security/privacy scan and a fix increment's captured production
run) and the human sign-off's requirement evidence — are the orchestrator's,
written
outside any pass. The per-change scan's entry is a run-level non-pass entry whose
scope ID is `SCAN-<n>`, whose path is under `evidence/<increment>-build/`, and
whose revision cell names the change-set or commit the scan covered; the
increment check's own C4 capture is that pass's evidence and never this entry,
and no pass writes a non-pass entry. The human sign-off's entry is the
orchestrator's from the moment the sign-off is captured in Build, before the
increment is build-complete: its scope ID is the requirement ID, its path is
`evidence/<increment>-build/<REQ-ID>-<seq>.<ext>`, and its signer, verdict,
capture path and built revision are the cells above. **Run-level evidence** is
exactly the non-pass entries whose scope ID is one of the four run-level scope
IDs `reference/artifact-formats.md` defines, and never an open category. A pass's own
Prove-row and Check-dimension captures carry the pass-entry scope IDs `P<n>` and
`C<n>` that same definition names, and its re-captured requirement evidence
keeps the requirement ID; none of those is run-level evidence, and none is one
of those four run-level scope IDs. A `PROD-<n>`
entry names the fix increment, the exact command and inputs, the host, the
capture path and the revision or manifest identifier the run executed against;
where the run is the one a production-row declaration amendment rests on, the
amendment's §2 record names this entry; it is Build evidence,
so it is never a pass's own P8 result, and P8's closure is the canonical P8
rule's — the next gate pass's own captured run. The report's other sections are
not pass outputs.

## §8 Production verification

The declared command and inputs; the isolated instance used; what ran; captured
outputs; repeated or concurrent runs; production-scale load where meaningful;
any named constraint, the evidence that it genuinely prevents the required run,
and what it removed; every recorded `constraints=` limit and where it was
applied; the decision item if it could not run, with its run-material scope
`none (run-material P8)`. §8's every-recorded-constraint record has three sources:
the production-bounding limits come from the final pass's own P8 record, while the
task- or check-bounding limits, and the run-level limits — ones that bound no
task, check or production run, a time limit for example — are mirrored from the
Plan section's recorded markings outside any pass — a durable-record mirror, not a
new pass claim — and all are assembled here by the orchestrator in Phase 5. What counts as a captured run, a named constraint or a
failure is the canonical P8 rule in `reference/check-dimensions.md`; it governs
here. The gate's production-verification record — the captured run, or the named
constraint and its evidence — is assembled here
by the orchestrator in Phase 5, as a run-close record from the final pass's own
record and evidence; the pass's own P8 evidence is that pass record, not this
run-close record; this record is not a pass output and is never written between
the final two counted passes. For a library (a code artifact with no entry
point of its own), the captured run recorded here is the load/import smoke C1
defines — never a named constraint and never a production gap. For a no-code
artifact with no executable entry point of its own, the host/harness exercise recorded here — where the host or harness
exists — is the same exercise C1's non-executable route requires; a genuinely
absent host or harness is the named constraint recorded here, whose exercise C1
defers to the gate at an increment check. C1's evidence is the pass's own §7
capture of its required route with every supplied reference path unavailable —
the P8 record's run when that run also had every supplied reference path
unavailable, otherwise C1's own capture — and this run-close record is derived
from the pass's capture, never the capture itself.

## §9 Consistency

Reproduces the consistency checklist in `reuse.md`: the checklist derived from
the spec and the references, each line pass or deviation with its ruling. The
durable checklist's per-line assessment is copied by the auditor from the
consistency reviewer's pass record under C2's copy rule in
`reference/check-dimensions.md`; §9 mirrors the durable checklist, and a
disagreement — with the durable checklist or with the
current ruling ledger — is a finding. The durable checklist and §9 are updated
together by the reuse/provenance auditor outside any pass, so C11's mirror check
sees the assessment C2 compares.

## §10 Provenance

The reuse inventory and the audit result: every lifted piece recorded, no
unrecorded lift, the NOTICE file path when one is required (or why none is),
license exclusions, the dependency table from `reuse.md` — every dependency with
its requirement served, its exactly pinned version, weighed criteria cells and
`Decision`, or that table's path in `reuse.md` — and — when `target=` already
held an artifact — the existing-artifact dispositions from `reuse.md`.

## §11 Hygiene

The scan performed over every emitted path, the command, and the result, and the
source record the section reproduces: the security/privacy scanner's C4 capture
that §11 names — its path and the pass or increment that made it. A C4 capture is
a whole-artifact Check scan, never the Build per-change `SCAN-<n>` capture, which
covers one change-set. §11's source is the most recent recorded C4 capture at the
point §11 is recorded — an outside-pass recording before the next freeze:
an increment check's capture, or a prior gate pass's. It is never the C4
capture the comparing pass itself takes, which is that pass's own check. §11 is
not re-recorded between the two counted passes, so both counted passes' C11
compare it with the same source record it names. Where no C4 capture has been
recorded at that point — a run with no Build increment at its first gate pass —
§11 records that absence, and why (no Build increment and no earlier pass
produced a C4 capture), as its content, never a claim that no scan ran: each gate
pass's own C4 scan is that pass's check. The section
is never omitted, never `n/a` and never optional, and it is re-recorded outside
any pass in the fix loop before the next freeze, naming the
most recent recorded C4 capture at that point. The one
narrow exception is recorded: the signer-identity field of the recorded human
sign-off, in the sign-off evidence and its evidence-index entry, as `SKILL.md`
"Hygiene" defines — a role or identifier the signer chooses and consents to
record — is mandated evidence and not a hygiene failure; the scan still covers
every other emitted path, the decision queue included, the sign-off record's
other content and the rest of its evidence-index entry. The decision queue is not
a third exception: its sign-off `Answer used` cell identifies the signer only by a
role title for the signing function — or, once the evidence exists, by the
pointer to it that the later re-recording in `SKILL.md` "Requirements, evidence
and rank" defines — so
a signer's personal identity there
is a hygiene failure, and no other exception exists.

## §12 Repo-ready state

The four skeleton files present; the `NOTICE` attribution artifact file present
when third-party attribution requires one (C3), never counted as a skeleton
file; the artifact files the doc required and the process
required — the minimal test runner and the independent test designer's durable
tests included; the target
conflict inventory and each disposition; confirmation that no repository was
initialized and nothing was pushed; in an existing repository the repository root,
the starting revision, the initial artifact tree state, the inventoried pending
changes and approved resolution where it was not clean (the record the ledger
header and §16's resume record carry), the work branch and its commits; in a
non-repository target no branch and
no commits.

## §13 Gate record

The source for each gate-pass entry is the pass's `record.md`
(`evidence/pass-<n>/record.md`), except an attempt aborted by a stop, whose entry
comes from the stop record — the ledger run state `stopped` and §16 — and an attempt
aborted by an interruption, whose entry comes from the resumed run's interruption
record in the ledger header and §1. An attempt that expired also comes from its
own `record.md`, which carries `expired — no verdict` and the recorded change or
failed freeze comparison that expired it; its follow-up is the freeze rule's, in
`reference/check-dimensions.md`. The revision or manifest identifier cell is the
one the entry's own source names: for an attempt aborted by a stop or an
interruption, the stop record or the interruption record carries the revision
that attempt had frozen at its freeze, and where the attempt was aborted before
its freeze the cell records `none (aborted before its freeze — no revision
taken)`; a freeze-failure attempt froze no revision, so its entry records
`none (freeze failure — no revision established)`, the value its own `record.md`
carries. The cell is never blank and never names a revision the attempt did not
freeze. The fix
increments between passes are named from the ledger's Increments table. This
section is assembled after the final clean pass, never between the two counted
passes, and records no new claim of fact; the orchestrator's gate verdict it
records is a decision on that audited record, not a new claim. The entries are
complete mechanically: they are every gate attempt, 1 through the last, in
run-global order with no gap, each naming the record it was taken from — its pass
`record.md`, the stop record, or the interruption record — so no attempt is
omitted and none is renumbered.

- Every **gate pass** in order, including failed, expired and aborted attempts:
  **gate-pass number**,
  revision or manifest identifier, the attempt's recorded verification result as
  its own source record states it (the pass `record.md`, the stop record or the
  interruption record; an attempt aborted by a stop records
  `aborted by stop — no verdict`, one aborted by an interruption records
  `aborted by interruption — no verdict`, and one that expired records
  `expired — no verdict`; an attempt aborted by a stop or an interruption carries
  no findings and no fix increments, and an expired or interrupted attempt's
  partial output is not evidence), the findings it raised in its own `record.md`
  (a new finding makes that pass not clean and is worked in the fix loop; a defect
  already recorded as `open` residue in `findings.md`, still the same defect, is
  not a new finding and may be noted without changing the pass's result, while a
  `closed` entry that recurs is a new finding), and the fix
  increments between passes.
- Gate-pass numbers are run-global and never restart. A number is assigned when
  the attempt starts, before its freeze — `reference/check-dimensions.md` defines
  the assignment and a pre-freeze abort's carried number — so the entries above
  cover a pre-freeze abort as well. The streak, the counted
  window and what resets, voids or expires an attempt are
  `reference/check-dimensions.md`'s and govern here; this section records their
  outcomes for each attempt — a between-pass revision change and a between-pass
  change to the frozen spec are the stops the between-pass window rule in
  `reference/check-dimensions.md` classifies, never a reset, and each aborts its
  attempt, so the abort void that file defines leaves the streak 0 — and the first
  clean pass after a reset makes the streak 1.
- Final two clean passes: their gate-pass numbers, the same revision (or, without
  version control, the same manifest identifier), the recorded same-revision
  comparison, each pass's recorded run-accounted frozen-revision comparison, and
  the streak length; the orchestrator's gate verdict — its
  run-level decision that the gate is passed, decided on those two pass records
  and their captured evidence — recorded at run close, never between the two
  passes.
- Anything written between the final two passes: "nothing" means no write
  outside each pass's own declared outputs, evidence and verification result — the
  declaration at the freeze and the outputs frozen as the final act of that pass
  belong to the pass. Any other write to the ledger, the matrix, a claim or
  result, a record, or an undeclared workspace file resets the streak; a
  between-pass change to the artifact tree, the frozen revision or the frozen
  spec takes the outcome the between-pass window rule in
  `reference/check-dimensions.md` classifies for it. The window is
  verified, not
  asserted: the second pass takes the comparisons that rule defines, and this
  section records the fields it yields — the recomputed window
  identity and the recorded prior-run archive the first clean pass recorded in
  its own record, the freeze's revision compared
  with the revision the first clean pass recorded, the hash of the closing
  record it read for audit (the identity excludes both bookend records, so there
  is no expected hash to compare it with), the observed state of the closing
  record — which a counted window requires to be the read-only
  state the closing clean pass recorded — and the
  identity and
  revision comparison results. The result is recorded here: either no
  between-pass change persisted — the identity comparison matched, the closing
  record was observed in that recorded read-only state and the revision
  comparison matched — or a window mismatch (an identity mismatch or a closing
  record observed in another state) and the streak reset. The matching
  comparisons are the recorded evidence that no between-pass change persisted,
  not that nothing was written: a write restored before the comparison leaves
  them equal and is still a between-pass write and a C12 process-compliance
  failure, never a licence for it.
  Each outcome — the window mismatch and its streak reset, the unobservable or
  unenforced closing record and its stop, the revision mismatch and the
  spec-document change — is the one the between-pass window rule in
  `reference/check-dimensions.md` defines; this section records which one
  occurred. Where the pass that recorded the mechanism failure would have opened
  the counted window, this section carries it as the named mechanism constraint,
  with that pass's `not clean` result.

Increment checks are not gate passes and are not recorded here: an increment
check carries no gate-pass number and no `evidence/pass-<n>/` source, and its
attempts are carried by their own `<increment>-<attempt>` records and the
ledger's Increments table, never by this section.

## §14 Handoff

The five artifacts with paths: the handoff baseline from `ledger.md` (Manifest
section), recorded there by the orchestrator outside any pass after the final
clean pass and before the handoff — in the run-close order `SKILL.md` Phase 5
fixes, after the post-final-pass C10 re-confirmation succeeds — from that pass's
own `record.md` — the
frozen commit id in a version-controlled target, or the manifest identifier in a
target without version control — the traceability matrix in
`traceability.md`, the ruling ledger in `ledger.md` (Rulings section), the
decision queue in `decisions.md`, and the findings file in `findings.md`.

This section's path record is the post-final-pass exception `SKILL.md` Phase 5
names: it is written after the post-final-pass C10 re-confirmation succeeds, in
the run-close order that phase fixes, and never between the two counted passes.
The baseline's Manifest-section write is that same post-final-pass exception — a
run-close record, as `SKILL.md` Phase 5 enumerates it — and precedes this path
record.

## §15 Process record

Each pass's staffing record is that pass's own delegation record: every gate pass
and every increment check writes the roles, the fresh agents that staffed them,
what each received and the fresh-per-check confirmation in its own `record.md`
(the delegation record `reference/artifact-formats.md` defines), not in this
report. The Build roles are staffed in Phase 2, not in a pass: each increment's
Build delegation record — one row per Build role staffed (the implementer, the
independent test designer and any other Build role), with the fields
`reference/artifact-formats.md` defines — lives in
the ledger's Increments section, written by the orchestrator outside any pass, and
this section
reproduces it per increment. The orchestrator reproduces a pass's rows here —
its staffing rows and its skill-invocation rows — from its `record.md`,
outside that pass and before the next freeze, wherever the counted-window rule
permits that write. A gate pass's rows that a live counted window bars from that
in-time write — every clean pass whose streak is still live at the following
freeze — are written outside any pass at the first point the streak is no longer
live: after the later pass whose not-clean or expired outcome resets it, and in
every case before the freeze that follows; the completing pair's rows are never
written there, and Phase 5 assembles them as below. No write occurs between
two consecutive clean gate passes, so the two passes that complete the gate have
those rows assembled here in Phase 5 from their own `record.md` files, exactly as
§13 is assembled from the pass records, and Phase 5 also assembles every earlier
gate pass's rows still missing, from that pass's own `record.md`; a clean gate
pass's rows are never written into this report while its streak is live, and the
report is complete at handoff. The Build delegation rows are not pass rows: they are the orchestrator's
live record, written outside any pass as each increment is staffed, and are never
written between the two counted passes either. No pass writes this section; its
per-gate-pass rows are the one part assembled outside the passes — in Phase 5
for the completing pair and for any earlier gate pass's rows still missing, and
at the first point its streak is no longer live for any other gate pass's — and
its other content is the orchestrator's live record,
maintained outside any pass. A C12 checker at a pass audits that pass's own
`record.md` delegation record, its skill-invocation record and, for the Build
roles, the increment's Build delegation record in the ledger; the absence of a
pass's rows here at that pass is
expected and is not a process-compliance failure, and no write to §15 is
made between the two counted passes to satisfy C12.

- Methodology framework and the skills invoked (or the recorded skips and
  `no step in this run` records); a pass's own invocations at the steps it runs —
  its Prove's independent code review included — are recorded in that pass's
  `record.md` and reproduced here from it, with a gate pass's rows assembled from
  that record like its staffing rows — the two counted passes' and any earlier
  gate pass's rows still missing in Phase 5, and any other gate pass's at the
  first point its streak is no longer live.
- Intake staffing: the requirement analyst and reuse/provenance auditor, and what
  each authored — including the auditor's repo-ready skeleton and LICENSE choice,
  which the analyst records as a ruling.
- Roles and the agents that staffed them, per phase, increment check and gate
  pass — the Build roles from each increment's Build delegation record (one row per
  Build role staffed, with the fields `reference/artifact-formats.md` defines),
  the Phase 1
  planner and any on-demand planner's recorded Plan amendment, any on-demand
  requirement analyst, any on-demand reuse/provenance auditor's record update, the
  C12 process checker, and the per-change security/privacy scan — with
  fresh-per-check confirmation; at each increment check, the roles not engaged
  there and why, and at each gate pass, the roles not engaged on the run and why
  (the Build roles included in a run that staffed no Build increment). The
  Phase 1 planner delegation, any on-demand planner
  delegation and any on-demand requirement analyst or reuse/provenance auditor
  delegation are run-level records kept here, not pass rows, so they are not
  part of the per-gate-pass rows assembled outside the passes; the Build delegations are kept in the
  ledger's increment records and reproduced here, not pass rows either. The fresh
  **requirement analyst** staffed after each increment check — the outside-pass
  ledger-follows-matrix step Phase 3 of `SKILL.md` defines, and the mandated
  staffing distinct from the on-demand analyst delegation above — is a run-level
  record kept here, one entry per increment check: the fresh agent, what it
  received and the cells it wrote in the ledger's requirement table and the
  matrix, with its fresh-per-check confirmation. The orchestrator records it here
  outside any pass as each check's analyst is staffed; it is neither a pass row
  nor a Build row.
- Serialization: increment order; within an increment, any parallel work with
  provably disjoint write scopes and the evidence for that disjointness; no
  parallel work across increments.
- Spec-hash checks and their results.
- Stop conditions encountered, and any interruption that aborted a gate pass with
  its gate-pass number.

## §16 Recorded gaps and stop record

Recorded gaps — the run's non-blocking recorded form, each with a closure attempt — live here; a real
block is a decision item in §6, not a recorded gap. A doc open question the
analyst cannot settle whose answer would add, remove or alter no requirement row
is a recorded gap here — the question, why no requirement row would be added,
removed or altered, and the closure attempt — never
a decision queue row and never
a parked requirement; a question whose answer would add, remove or alter a
requirement row is a real block and a decision item in §6, and a
requirement-adding question's affected row or rows are recorded and parked with that item,
not recorded here, while a removal answer is applied by its recorded
requirement-removal ruling (§5) and the row it archived, never recorded here. Every recorded gap, with its current state (`open` or `settled`), what settling it
would need — for a doc-question gap the answer that would settle its question,
for the recorded-absence gap what would make the absent runner or check present
and the evidence it would produce, as `SKILL.md` "Rulings and decision items"
defines — its
closure attempt and, for a settled gap, the settlement, the closure attempt's
outcome and what changed; a settled gap stays recorded and is never removed —
§16 is never emptied of a recorded gap; unclosed defects are the findings file's
residue in `findings.md`, not §16. Every closure attempt meets the canonical
definition in `reference/artifact-formats.md`, and a placeholder is not a closure
attempt; C11 audits them here. The stop condition and everything a resume needs when the
run stopped early — the ledger path, the last completed task, open increments and
pending decisions, and the aborted attempt's identity the ledger header defines
(`reference/artifact-formats.md`). For the dirty-tree stop the
resume record carries the inventoried pending changes — each path and whether it
is a tracked modification or an untracked file — and the approved resolution,
matching the inventory beside the initial-tree state in the ledger header; that
inventory and resolution are the record a resume reads, and C5 checks them
against the header's initial artifact tree state. For a stop with no same-run
resume — a cause that cannot be resolved in the run — the resume record says
that no same-run resume exists and names
the explicit recorded abandonment or the user's changed-spec supersession route
to a fresh run, instead of a resume step. For the all-parked new-artifact
repeated-check stop the resume record states its only same-run resume — an answer
that changes the park to a build, the answered requirement built before re-entry —
and that an acceptance answer does not resolve it, naming the explicit recorded
abandonment or the changed-spec supersession route to a fresh run; no run is
completed `complete-with-decision-owed` while the artifact is unbuilt. A pre-ledger
stop records the step that stopped and the cause, in place of a last completed task,
and records `none` for
probe evidence: the probes write nothing and the stop record is written without
them, so there is no probe evidence under `evidence/intake/` to name.

## §17 Cleanup

What was removed, what was retained, and the workspace path — the cleanup
record: the cleanup completed at each increment's build-complete and before the
first gate pass, kept complete before every pass — the pre-pass workspace
listing is what confirms it at the pass — any debris created after the
final pass and its removal, and the C10
re-confirmation before the run closed — performed by the fresh verifier Phase 5
staffs for it, with the workspace listing it took and the removal the
orchestrator recorded here. The **pre-pass workspace listing** C10 reads has
two routes, both taken before the C10 dimension check is performed: at an
increment check the orchestrator records the listing in this section at the
increment's build-complete step, with the removal and outside any pass, before
the check's freeze; at a gate pass the listing is the C10 checker's own — taken
at the pass's freeze, before its Prove and Check work, and recorded in that
pass's `record.md` — because it is a pass output, and nothing may be written in
this section between the two counted passes. The orchestrator records this
section; it does not perform the C10 check.

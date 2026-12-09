# Conditional capabilities

Detected in Phase 0 — except the **goal** capability, whose presence the
prelude's arming attempt establishes before Phase 0 (the arming itself is the
observation; Phase 0 probe 3 records that fact and never creates a second goal).
The **version control** capability is still detected in Phase 0 by probe 5; the
prelude's read-only declaration check is a separate observation of the same fact,
made to validate a supplied `branch=` before the guard claim, not the detection.
A capability that is **present** makes its "if present"
column mandatory; an **absent** one takes the fallback, and the run records the
absence, the fallback and why in the capability declaration (report §2).

Detection is a fact to establish, not an assumption. Check the session or the
target for the capability; do not infer it from the name of the tool you happen
to be holding. `present-unexercised` is a capability that is established but not
yet exercised; its mandatory behavior is still required before the run can
complete — the first dispatch for delegation, and the gate pass's own captured
run for production, where a Build-time capture is never that run — and it never
substitutes for that exercise.

| Capability | Detection | If present | Fallback |
|---|---|---|---|
| Methodology framework (for example Superpowers) | The named methodology set is available and identifiable — its skill index or dispatch list names the set | Enumerate it; map skills to the steps they serve (planning `writing-plans`, execution `executing-plans` or `subagent-driven-development`, `test-driven-development`, code review); invoke them; log the evidence; the no-skip rule applies; a framework skill whose step this run does not have is recorded as `no step in this run`, as the no-step rule below states | Follow the built-in process in `SKILL.md`; log the unavailability |
| Subagents / delegation | The session exposes a delegation tool | Staff every role with its own fresh agent; no agent holds two roles; log the evidence | **Stop** — independence cannot be met; record the absence and ask |
| Goal tracking | The session exposes a goal primitive (create / get / update); the prelude's arming attempt establishes its presence before Phase 0, and Phase 0 probe 3 records that fact | Arm the goal **before any other work starts** — before intake — with the run's terminal condition (gate completion in either completed state, as `SKILL.md` Prelude step 1 defines); close it in the state the run reached. The full `If present` cell — every intake, stop, refusal, fresh-run and resume route, including the no-record closes and the declaration stop — is **Goal tracking — if present, in full** below. | Log the absence; the report's §1 goal record states the absence and the fallback taken, written when the report opens, or the ledger header records it for a refused or redirected intake |
| Test suite / runner | A runnable local test entry point exists (a script or a tests directory); a CI configuration counts only when it can be run locally and reports a result | The independent test designer extends it with acceptance and regression tests | A code-producing increment requires a runnable test entry point; only a run with no code-producing task falls back to a recorded gap with a closure attempt; the full fallback and its routes are **Test suite / runner fallback** below |
| Version control | The target path lies inside a git work tree — including a not-yet-created target under an existing repository; probe 5's command and location rule, below | Create the work branch at intake from the recorded starting revision — or, when a supplied `branch=` already exists, check it out and compare its head with the starting revision the invocation otherwise implies before the initial state: record the starting revision at that head only when the two match (the branch base is resolved before any dirty-tree resolution, and a dirty-tree resolution commit made on that base is the recorded starting revision instead), and take the branch-base stop where they differ, never adopting either base silently and never resetting the branch — `none (no commits)` in a repository with no commit, whose work branch is the repository's initial branch and whose first run commit is the root — one commit per task that lands a change, never rewrite history; record the repository root, the starting revision and the initial artifact tree state | No `git init`; land change-sets in place and record a hash manifest instead of a revision |
| Production / real-workload mode | For an existing artifact, a documented way to run it on real inputs — README, Makefile, package scripts, CLI help, service unit, host harness; for a library, its documented import or load path or a sample consumer, whose captured run is the load/import smoke C1 defines. For a new artifact, a host or harness that can run the spec's declared entry point once it exists | For an existing artifact, run its own entry point on real inputs, in an instance isolated from production, as part of every gate pass; name the exact command and inputs in the declaration. For a new artifact, record the spec's declared command, inputs and host as `present-unexercised`; P8 must capture the actual run before the gate can be clean | Run the same entry point reduced only in inputs where a restricted host exists. An absent host or harness is declared `absent`; every constraint form and the required reduced run are **Production / real-workload mode — fallback, in full** below, and the `present-unexercised`, `absent` and `inconclusive` outcomes are **Production mode probe (row 6) — in full** below; the canonical P8 rule in `reference/check-dimensions.md` governs. |
| Reference artifacts | References were supplied at invocation, in any accepted form | Freeze each by its form (hash or manifest, revision, capture, or the external dependency's captured interface); treat them as read-only sources for reuse; derive the consistency checklist from the spec and the references, the spec winning where explicit | Legal: no reuse candidates; LICENSE defaults to MIT as a recorded ruling |
| Spec documents | Every selected document opens and states obligations with identifiable scope | Freeze the set: SHA-256 per document, recorded with path, size, capture time and the selected file list | **Stop and ask** — without a frozen spec there is no source of truth: a set that mixes a qualifying document with a non-qualifying one — a `spec=` path that is a directory selecting no document is such a non-qualifying selection — takes the spec-documents probe stop, naming the qualifying documents explicitly or removing the non-qualifying one, and a set with no qualifying document — including a single supplied document that states no obligations and a set whose every supplied path is empty or non-qualifying — is `stopped-no-spec`; never freeze a set as supplied |

### Goal tracking — if present, in full

The capability row's `If present` cell in full.

Arm the goal **before any other work starts** — before intake — with the run's
terminal condition — gate completion in either completed state, as `SKILL.md`
Prelude step 1 defines; close it in the state the run reached; **the goal armed is
this invocation's own, never a different run's:** where the primitive holds a
single goal that is still open for a prior run, the arming is refused, and that
refusal
is recorded as the limitation. A no-run close — a refused or redirected intake, a
declaration stop, an uncreatable workspace, an unreadable marker or guard, a
workspace-level refusal, or a resume declaration refusal — closes only the goal this invocation armed; where it
armed none, the recorded close is its arming-limitation close (`SKILL.md`
Prelude step 1), and the prior run's
goal is never closed or otherwise touched — only its own run, or the recorded
abandonment or supersession a fresh run takes, closes it. For a refused or
redirected intake, close its own goal as `not started` where the primitive can
express that
state, otherwise in the primitive's nearest non-success state with the limitation
recorded in the ledger header (a refused intake opens no report), never
`achieved` or `complete-with-decision-owed`; for a pre-ledger stop, leave this
invocation's goal open (paused where the primitive supports it) and record it in
the stop record — where it armed none because the primitive holds a single goal
still open for a prior run, record its arming-limitation close (`SKILL.md`
Prelude step 1) — the limitation and the prior goal's id — instead, and never
close or touch the prior goal — except the unreadable-marker
or unreadable-guard failure, which writes no record
and closes it as `not started` (or the primitive's nearest non-success state,
with the limitation recorded), as `SKILL.md` "Workspace" defines; the
uncreatable workspace and the workspace-level refusal are the other no-record
closes — the uncreatable workspace closes it `not started` with the
uncreatable-workspace ask as the close reason (or the primitive's nearest
non-success state, with the limitation stated), and a workspace-level refusal
closes it `not started` with the named prior run as the close reason (or that
nearest non-success state, with the limitation stated) — as `SKILL.md` Phase 0
and "Workspace" define; a resume declaration refusal closes it `not started` with
the refusal as the close reason (or records its arming-limitation close where the prior
run's goal is still open) and leaves the prior run's goal, declaration and resume
path untouched, as `SKILL.md` "Workspace" defines; a declaration stop is a pre-run ask that closes it as
`not started` with the ask as the close reason and opens no run record; for a
fresh run opened through the explicit recorded abandonment or supersession of a
prior run, close that prior run's goal `abandoned` / `superseded` — or, where the
primitive cannot express that state, in its nearest non-success state with the
limitation recorded; where no goal primitive is present, record the prior goal's
recorded state and the missing close in the new ledger header and report §1 — and
record the prior goal's id, the close (or the missing close) and its state in the
new ledger header; it is never closed `achieved` or
`complete-with-decision-owed` and never left open, and where the primitive holds
a single goal that close frees it for the fresh run's own arming; on the resume
path, resume or re-arm it before work resumes; record its id and final state in
the report — or, for a refused or redirected intake, in the ledger header.

### Production / real-workload mode — fallback, in full

The capability row's `Fallback` cell in full.

Run the same entry point reduced only in inputs where a restricted host exists.
An absent host or harness is declared `absent`; an absent or inaccessible host,
a network or access limit and an only-production host are each a named,
evidenced constraint only as the canonical P8 rule in
`reference/check-dimensions.md` defines — that rule governs. A run the
environment can perform is still required. A new artifact's not-yet-built entry
point and an `inconclusive` production probe take the **Present when** and
**If inconclusive** rules of "Production mode probe (row 6) — in full" below:
that section states in full the `present-unexercised`, `absent` and re-check
outcomes, and it governs here.

### Test suite / runner fallback

The capability row's `Fallback` cell in full.

A code-producing increment requires a runnable test entry point: the first
code increment's first code task adds a minimal runner when none exists and
records it (execution infrastructure, with no assertion and no test case of
its own — the independent test designer authors the tests it runs — as
`SKILL.md` Phase 2 defines; for a file target the runner and its durable tests
live inside the recorded file scope — the embedded test region, the implementer's
region and the test-designer authorship split are Phase 2's, and where a separate
runner or test file would be needed the file target is invalid for the spec and
takes the file-target stop `SKILL.md` "Target declaration" and "Stop conditions"
define, never a scope widening). Only a run
with no
code-producing task — one whose landed commits and change-sets change no
executable source of the artifact, by the code-classification rule `SKILL.md`
Phase 1 states and C12 audits, never the plan's label alone — falls back to
recording the absence as a recorded gap with
a closure attempt in report §16 (a recorded gap — the non-blocking form of the
recorded-absence fallback: closure attempt and §16, not a decision item); a
code task's minimum is a test-designer-authored, captured failing-then-passing
command check, and the recorded-absence fallback is superseded for code tasks:
an absence record never substitutes for the check. Where no runnable check can
be added or run, a tooling or access limit is the access stop in `SKILL.md`
"Stop conditions"; where no runnable check can be authored even with full
access, the requirement is a real block, parked with a decision item, and its
code is not built unchecked — never a recorded gap. A no-code artifact's
self-containment is not this fallback: it takes C1's non-executable route —
the static validation and the real host/harness exercise
`reference/check-dimensions.md` C1 defines, the static validation run and
captured, and the exercise run and captured where the host or harness exists,
each with every supplied reference path unavailable; at an increment check a
genuinely absent host or harness under the P8 named-constraint route —
established at intake, or established late with the same full package when it
becomes genuinely absent after intake — defers the exercise to the gate, as C1
defines — and the recorded
test-runner absence never substitutes for that check. A library is not the
no-code route either: it has a build and test command, it takes C1's executable
route, its run is the load/import smoke C1 defines, and its missing
command-line entry point is never a P8 named constraint and never a P8 gap.

## Phase 0 probe sequence

Run the probe sequence after the prelude and an `accepted` intake verdict — the
goal armed; the resolved declaration normalized, read back and announced, its
read-only version-control check recorded in the read-back; the
workspace-candidate and target-guard check and claim made; and the intake verdict
determined — and
resolve the declaration table. The prelude's read-only version-control check is
the same `git rev-parse --is-inside-work-tree` observation probe 5 makes, taken
before the guard claim to validate a supplied `branch=`; it is a declaration
check recorded in the read-back, not a probe, and it writes no probe evidence.
A refused, redirected or workspace-refused
invocation runs no probe. No build, intake or other run artifact is produced
before the run's initial probe sequence — the Phase 0 sequence, run before the
ledger opens — and no probe-dependent record is
produced before it; the probes
themselves write nothing. A resume that re-runs the sequence after a post-ledger
stop writes the declaration and probe evidence after the re-run and produces no
probe record before it: the records the stopped attempt already holds are its
own, and no probe record from the first sequence exists to recover. The goal
evidence record — §1's goal id or logged absence
and its `evidence/intake/GOAL-<seq>.<ext>`, with its §7 evidence-index entry —
is written first, in the same outside-pass step that opens the report and
before the spec set is frozen. The exception is the pre-ledger stop's stop-only
report, which writes no goal evidence record and no §7 goal entry, as `SKILL.md`
Phase 0 and `reference/report-template.md` define. The declaration and its probe
evidence are then written to report §2 and the evidence index as the first §2
record and the first §7 entries the probe sequence writes, the probe entries
following the goal record in §7, with the probe outputs under
`evidence/intake/` — the spec set is
frozen in the ledger header, and the probe-time target state resolved and
recorded, before those records are written, and each probe entry carries the
per-kind revision value `reference/artifact-formats.md` defines — the revision
its qualification ran against, never a later frozen value it did not run
against — while the ledger header carries the freeze read's own frozen hashes.
**A document or selection that changes between the probe read and the
freeze read is accepted as frozen without its qualification observed on the
frozen bytes** — the probe entry names the bytes it read and the header records
the frozen bytes' hashes, and the difference between the two records is the
audit trail; the limitation's canonical statement, and its two prohibitions, are
in `SKILL.md` Phase 0 and govern here.
Two records are written without the
probes: the record of a refused or redirected invocation — the ledger header and
the intake verdict, and nothing else, since it builds nothing and starts no run
and has no capability to resolve — and the pre-ledger stop record of a stop that
ends the attempt (the delegation-probe stop, the spec-documents-probe stop,
`stopped-no-spec`, and the prelude guard failure that can be recorded — the
unwritable case), written after the stop as
`SKILL.md` Phase 0 defines, with the field format `reference/artifact-formats.md`
gives. A guard
failure caused by an unreadable active-run marker or an unreadable target-guard
record is the access stop `SKILL.md` "Stop conditions" defines; its no-record
outcome and liveness precondition are defined in `SKILL.md` "Workspace" and
govern here, and the workspace is never opened
over the unreadable marker or guard. Neither is
an intake artifact, a probe or a pass write; the stop record is written only after
the attempt has ended, so it does not make a probe depend on a run artifact. A
workspace that cannot be created, or an existing one that cannot be opened for
writing, writes no record either — there is nowhere to write it — and is the same
access stop, as `SKILL.md` Phase 0 defines. A
declaration stop writes no record at all: it is the pre-run ask `SKILL.md` "Stop
conditions" defines, and it never reaches the probes.

| # | Capability | Probe | Present when | If inconclusive |
|---|---|---|---|---|
| 1 | Methodology framework | List the skills this session exposes and identify the set by name; record its name. The dispatched list is authoritative; a skills-root listing is corroboration. Superpowers is identified by its own skill index; another methodology set counts only when it identifies itself as one and Superpowers is absent. A general skill list is not a methodology framework. | The Superpowers skill set is identifiable, or a named alternative methodology set is present and Superpowers is absent. | Re-check once; if still unidentifiable, treat as absent, record it, and never map a general skill list as a framework. |
| 2 | Delegation | Check whether the session exposes a subagent or teammate tool. | The tool is exposed. | Treat as absent; **stop** — the roles cannot be staffed independently, and the pre-ledger stop record `SKILL.md` Phase 0 defines is written. |
| 3 | Goal | Check whether a goal primitive is exposed — the prelude's arming attempt established it before Phase 0; record the primitive here and do not create a second goal during the probe. | A goal tool is exposed. | Treat as absent; log the absence, and the report's §1 goal record states it with the fallback when the report opens. |
| 4 | Test runner | Find the test entry point and run it once in a disposable copy of the artifact, or with every output, cache and temp path outside the artifact. | A runnable local suite exists and reports a result. | Treat as absent; the Phase 1 plan decides the runner, and a run with any code-producing task adds a minimal runnable entry point (see the capability table). |
| 5 | Version control | `git rev-parse --is-inside-work-tree` from the target when it is a directory, from the target file's containing directory when the target names a file, and from the nearest existing ancestor (or the working directory) where the chosen location does not exist; record the repository root. The prelude's read-only declaration check makes this same observation before the guard claim. | The target path is inside a work tree — including a not-yet-created directory or file under an existing repository. | Treat as absent: change-sets and a hash manifest, never `git init`. |
| 6 | Production mode | For an existing artifact, look for a documented way to run it on real inputs — for a library, its import or load path or a sample consumer; for a new artifact, establish that the host or harness can run the spec's declared entry point. The full probe procedure — the exact command line and input set to record, the library load/import smoke, the read-only probe rule and the no-invented-entry-point rule — is **Production mode probe (row 6) — in full** below. | The host or harness, the command and the inputs can be named — the row is `present` — and its `present-unexercised` cases are **Production mode probe (row 6) — in full** below. | Re-check once, then apply **Production mode probe (row 6) — in full** below, its `present-unexercised`, `absent` and still-inconclusive outcomes included; the canonical P8 rule in `reference/check-dimensions.md` governs. |
| 7 | References | Read `refs=`; confirm each reference is usable; freeze each by its form ("Reference forms" in `SKILL.md`). | At least one supplied reference is usable — frozen by its form, or declared external with its interface captured. | Treat unusable references as none for the run's evidence and record each one in the records "Reference forms" in `SKILL.md` defines — its `Reference manifest` row and its `reuse.md` row, with the defined no-freeze value and the `ignore` reason; the usable ones remain evidence. A reference that cannot be copied is declared external, never read ad hoc. |
| 8 | Spec documents | Read `spec=`; expand a directory to its selected file list (top-level `*.md`, see `SKILL.md`); open each document, record the SHA-256 of the bytes read for the probe's evidence entry, and confirm it states obligations. | The selected set is non-empty; every supplied `spec=` path is a qualifying selection — a named document, or a directory that selects at least one document — and every selected document is readable and states obligations with identifiable scope. This is the probe run's own observation of the bytes it read: a document or selection changed between this read and the freeze read is frozen without that qualification being observed on the frozen bytes, the known limitation the evidence rule above states, and its recorded hash difference is not a probe failure. | **Stop and ask** — the set cannot be frozen as supplied. A set that mixes a qualifying document with a non-qualifying one takes the spec-documents probe stop: a non-qualifying document is one the probe cannot read, cannot qualify as supplied, or finds stating no obligations, and a `spec=` path that is a directory selecting no document is such a non-qualifying selection — name the qualifying documents explicitly or remove the non-qualifying one, and never freeze a set as supplied. A set with no qualifying document — every supplied path empty or non-qualifying, a single supplied document that states no obligations included — is not this probe's case: it is decided by the verdict's own qualification and scope read before the probes — the reads the no-document-read rule in `SKILL.md` Phase 0 permits — and is the `stopped-no-spec` pre-verdict route, so the two stops are mutually exclusive by timing and a set with no qualifying document never takes this probe stop. The probe sequence runs only on an `accepted` verdict — its accepted-verdict precondition is unchanged — so a probe stop's pre-ledger stop record records the `accepted` verdict per that record's own field rule. The applicable stop writes the pre-ledger stop record `SKILL.md` Phase 0 defines. |

None of the probes dispatches a subagent or changes the target. A probe that would
write into the artifact runs against a disposable copy or writes outside it.

### Production mode probe (row 6) — in full

The probe row's `Probe`, `Present when` and `If inconclusive` cells in full.

**Probe.** For an existing artifact, look for a documented way to run it on real
inputs — for a library, its import or load path or a sample consumer — and record
the exact command line and input set; the library's captured run is the
load/import smoke C1 defines. For a new artifact, establish that the host or
harness can run the spec's declared entry point and record that command and input
set (for a new library, its declared load/import path stands as that entry,
command and input set, and its run is the load/import smoke C1 defines); do not
invent an entry point. Read-only probes may write to stdout or a
scratch path outside the artifact.

**Present when.** An existing artifact's documented entry point exists and its
host, command and input set can be named — a library's load/import path and the
load/import smoke C1 defines stand as that entry, command and input set — a
documented entry point that exists but does not start is a P8 defect to fix
in-run, not a reason for a non-`present` row — or a new artifact's host/harness
can run the spec's declared entry point; in both cases the run can state the
command, the inputs and the host. A new artifact's row is `present-unexercised`
where its host or harness exists, and the gate's captured run (P8) is the
production evidence; an absent host or harness makes the row `absent`, while a
new library's row is `present-unexercised` on its declared load/import path, which
stands as that entry, command and input set, with the load/import smoke C1 defines
as its run, and its missing command-line entry point never makes the row
`absent`.

**If inconclusive.** Re-check once. A new artifact's not-yet-built entry point is
`present-unexercised` where its host or harness exists, and a new library's is
`present-unexercised` on its declared load/import path, with the load/import
smoke C1 defines as its run, never `inconclusive`; an absent host or harness is
`absent` for every other new artifact and takes the named-constraint route. The
named-constraint route is the canonical P8 rule in
`reference/check-dimensions.md`; that rule governs here, and a constraint is
recorded with its probe evidence. A named constraint the probe establishes is
carried by the run-material decision item with blocked scope `none (run-material
P8)` that `SKILL.md` Phase 0's decision queue records at intake, before the first
gate pass; a pass never raises it to clean itself. A probe still inconclusive
after the re-check is recorded, is never a named constraint, and cannot close P8:
P8 fails, and the second P8 failure for that same reason is the repeated-check
stop in `SKILL.md` (a fix increment may establish the command, inputs and host
before it and record the declaration amendment the declaration rules below
define, so the row is no longer `inconclusive` at the next gate pass).

## The declaration

Emit one row per capability:

| Capability | Probe run | Result | Behavior used | Fallback | Evidence |
|---|---|---|---|---|---|
| <name> | <the check above> | present / present-unexercised / absent / inconclusive | the mandatory behavior, or "fallback" | the fallback taken, or "none needed" | the command or output that decided it |

Rules for the declaration:

- Every row carries evidence. "Assumed present" is not evidence.
- An inconclusive row records the fallback in the `Fallback` column and the
  deciding observation in `Evidence`; it is never a guess in the convenient
  direction.
- For delegation, record `present-unexercised` until a dispatch succeeds. A
  successful dispatch is the capability's exercise: the orchestrator, outside any
  pass at intake staffing when a role delegation first succeeds, updates the
  delegation row — its result cell to `present`, and its `Evidence` cell to carry
  both the probe observation that established the tool and the dispatch record:
  what was dispatched and what it returned. A `present` delegation row whose
  `Evidence` cell still carries only the probe observation is not an exercised
  capability and fails C11; the probe established the tool, never a dispatch. The
  production row's result cell is not rewritten in-run: it keeps its Phase 0 probe
  result, except for the recorded declaration amendment the production-row rule
  below defines, and the canonical P8 rule in `reference/check-dimensions.md`
  governs the
  row's `Evidence` cell. The §8 record that cell names is assembled from the final
  pass's own record and evidence, is derived from the pass record rather than a
  new claim, and no pass writes it. A plan with Build work that ends up delegating
  none of it while delegation is present is a process-compliance finding; a run
  with no Build increment is not this finding — its Build roles are recorded as not
  engaged under C12, as `reference/check-dimensions.md` defines, and that record is
  not a process-compliance failure.
- A declared-present goal that was never armed is a process-compliance finding —
  except where the arming was refused because the primitive holds a single goal
  still open for a prior run: for a no-run close its arming-limitation close
  (`SKILL.md` Prelude step 1) is the recorded close, and in a run the goal is armed at the
  new ledger's open after the header records the prior goal's close, as C12
  defines. Neither is a finding, and the prior goal is never closed or otherwise
  touched.
- For production mode the row carries the host or harness, the command and the
  inputs, not just the word `present`. Where the host exists but no executable
  command and inputs can be named, the row is `inconclusive`, never `present`, and
  an `inconclusive` row is not a named constraint — the canonical P8 rule in
  `reference/check-dimensions.md` and the repeated-check stop govern what follows.
- **The production row's result cell is amended, not rewritten.** When a fix
  increment establishes what the Phase 0 probe could not — the command, the
  inputs and the host, captured by a run of them — the production row's result is
  corrected by a recorded **declaration amendment**. That covers an `inconclusive`
  result and an `absent` row whose host or harness has since become runnable: once
  the required run is no longer genuinely prevented, the `absent` row never stands
  while P8 can run, and it is corrected by the same amendment on the same
  captured-run evidence — the fix increment's actual run of the command and
  inputs, never a bare late assertion. The
  amendment appends the corrected result, the `Behavior used` and `Fallback`
  values that follow from it, and their evidence, and states that the row's
  current reading is the amended one; it never overwrites the Phase 0
  result, which stays recorded as the probe history. It is made in a fix
  increment, and
  the orchestrator records it in report §2 outside any pass and before the next
  freeze, with the fix increment's captured run — its Build capture under
  `evidence/<increment>-build/`, captured as `PROD-<n>-<seq>.<ext>` with that
  capture's run-level evidence-index entry — and
  the exact command and inputs; no pass writes it. The amendment's evidence is
  that Build capture, never an increment-check capture: P8 is not evaluated at an
  increment check, and no increment-check capture stands for this run. An
  amendment without that captured run does not exist — the row is never set
  `present` from the spec
  or the intake declaration alone, and the fix increment's run is the evidence
  for the corrected result. P8's closure is the canonical P8 rule's in `reference/check-dimensions.md` —
  the next gate pass's own captured run, never this amendment or an
  increment-check capture. Where that amendment
  establishes the production run, the run-material decision item the named
  constraint raised is recorded `answered` on the amendment and its captured run,
  never as an acceptance of a gap that no longer exists, as `SKILL.md` "Rulings
  and decision items" defines. No other row of the
  declaration is amended: the delegation row's update rule is its own, and no
  other result cell is rewritten in-run.
- A new artifact's production row is `present-unexercised` at intake where its
  host or harness exists, and names the spec's declared command and inputs; an
  absent host or harness makes the row `absent`, and the canonical P8 rule's
  named-constraint route follows. The result column, the `Evidence` cell and §8's
  record follow the canonical P8 rule, which governs here; the row is never
  rewritten to `present` on the strength of the spec or the intake declaration
  alone.
- The declaration lives in report §2 and is part of the gate's Check: C11 audits
  its claims and their probe evidence, and P8 audits its production row and its
  P8 route as the canonical rule defines.

## Rules that follow from detection

**Default framework.** When the Superpowers skill set is available it is the
default methodology framework; another set is used only when Superpowers is
absent. Skills named by `skills=` are added to the framework's set (or used on
their own when no framework is present), mapped to the steps they serve, and
logged like any other; the no-skip rule governs every entry and C12 audits every
entry, while the no-step record applies only as the no-step mapping below
defines — a framework skill, including a framework skill named in `skills=`,
whose step this run does not have; a non-framework entry whose step is absent is
its recorded skip, carried as a process-compliance finding, never a no-step
record.

**No-skip rule.** When a framework is present, every skill it maps to a step is
invoked, or the skip is recorded as an explicit decision with its reason. The
rule applies to every `skills=` entry too, whether or not a framework is present:
the entry is invoked at the step it serves, or its skip is recorded as an
explicit decision with its reason and carried as a process-compliance finding. A
skipped skill is a process-compliance finding until remediated; a recorded skip
does not make the step compliant and does not by itself close the C12 dimension.
It is remediated by invoking the skill at the re-performed step with fresh
agents; where the step can no longer be re-performed, the deviation is recorded
and the run stops and asks under the process-compliance stop, whose route is the
explicit recorded abandonment or the user's changed-spec supersession followed
by a fresh run — never a resume of the stopped run — as `SKILL.md` "Stop
conditions" defines. Naming a skill, or paraphrasing it from memory, is not invoking it.

**No-step mapping.** Framework skills are mapped to the steps the run actually
has. When a framework skill's step is absent from this run —
`test-driven-development` or code review where the run has no code-producing task,
for example — the planner records `no step in this run` for it, with the evidence
that the step is absent: no landed commit or change-set in the run changes the
artifact's executable source, so the RED→GREEN step and the code-review diff do
not exist in this run. That evidence is the landed change-set, never the plan's
own label: a task whose landed commit or change-set changes executable source is
code-producing whatever the plan called it, and the code-classification rule
`SKILL.md` Phase 1 states and C12 audits governs that reading. That record
is not a skip, is not a process-compliance finding, and never applies to a step
the run has; the no-skip rule above still governs every skill whose step exists. A
framework skill named in `skills=` is mapped the same way when the framework maps
it.

**Delegation-first.** When delegation is present, every role in the role table in
`SKILL.md` "Roles and independence" is staffed by its own fresh agent; no agent
holds two roles; the orchestrator holds none. When it is absent the run stops.

**Fresh per check and pass.** Every increment check and every gate pass staffs
new agents. Prior verification results are not shared with the fresh verification
agents; the C12 process checker receives the process record it audits — report
§15 — and the pass records it audits. The
durable ledger, matrix and evidence index are records a fresh agent audits, not
prior verification results it may adopt.

**Context isolation.** Every independent role — verifier, test designer,
consistency reviewer, security/privacy scanner, reuse/provenance auditor,
regression guard — receives the target, the change, the acceptance criteria and
the frozen spec. It is never given the implementer's notes, hunches,
self-assessment, risk opinions or conversation history. Prior pass results are
never given to it as context or as its own verification basis: the only prior
material it handles is the durable record under audit — the ledger, matrix and
evidence index it audits — plus, for the consistency reviewer alone, the
`Dimension` and `Reference expectation` columns of the consistency checklist in
`reuse.md`, and, for the between-pass window comparison,
the recorded path and SHA-256 of each workspace and prior-run archive file, the
observed hash and read-only state of the closing record and the frozen revision
the closing record names, observed as the
between-pass window rule requires and never used as context or as a verification
basis. For the consistency reviewer, those two columns are the frame its per-line
assessment works through; they are not evidence and are never used as its own
verification basis, so the
assessment rests on the reviewer's own inspection of the artifact. Auditing or
observing that material is not adopting it, so none of it substitutes for the
role's own re-run and capture. The requirement
analyst is independent of the implementer: it receives the spec, the references,
the declaration, and the record cells it must copy or write — the matrix's state
and pointer cells, the ledger cells it records after a check, and the ruling and
queue cells it authors, cells from a prior check or pass included; that work is a
record update, not a verification basis — and never receives the implementer's
notes, hunches, self-assessment, risk opinions, conversation history, or prior
pass results except as such a record. The C12 process checker is fresh and
independent: it receives the ledger, report §15 and the pass
records it audits, and never the implementer's notes, hunches, self-assessment or
risk opinions.

**Delegation contract.** Every delegation states its scope, inputs,
deliverables, the evidence it must return, its constraints, and the exact
revision or manifest it covers — or, before a revision or manifest exists, the
frozen spec set and the target's starting state. A pass without a named revision
covers nothing.

**Failed delegation.** Re-dispatch once to a fresh independent agent; a second
failure records the role as failed, then stops and asks (escalates), naming the
role, the two attempts and what a resume needs.

**Writer discipline.** Concurrent agents take provably disjoint write scopes,
and the evidence for that disjointness is recorded. Anything sharing a mutable
path is serialized. No write to the artifact, the ledger or another run material
overlaps a verification. The pass's write scope, and the rule
that nothing else writes while a verification runs, are defined normatively in
`reference/check-dimensions.md` and govern here.

**Evidence rule.** Every capability decision appears in the report with the
command, output or observation that established it.

**Read-only rule.** References are inputs, not workspaces. Nothing is written to
them, and nothing from them is copied without sanitization and provenance.

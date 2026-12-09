# What Prove and Check must reach

A pass is one **Prove** traversal plus one **Check** traversal. The increment
check runs a scoped Prove and a whole-artifact Check; the gate pass runs both
totally. An increment is **build-complete** when Phase 2 exits and **closed** only
when its increment check is green. **`green` is the informal synonym for a pass
result of `clean`:** an increment check is green exactly when its pass record's
verification result is `clean` — the conditions the increment-check clean rule
under Check states — a Check dimension is green when its rule below is
satisfied for the route the pass takes, and a pass record's result value remains
the closed set `clean`, `not
clean` or `expired — no verdict` — `green` is never written as a pass-record
result value.

**Pass write scope.** A pass's writes are limited to its declared pass-scoped
outputs:

- captured evidence in its own directory;
- its own `record.md` — the pass record — which holds:
  - the findings and decision items it raises;
  - the quarantined checks it records;
  - its own verification result — clean, not clean or `expired — no verdict`;
  - the pass's record of its Prove and Check rows, and not the orchestrator's
    gate verdict;
  - its delegation record, which is the staffing record report §15 reproduces
    for that pass;
  - the skills it invoked at the steps it runs, with the evidence of each
    invocation and any skip recorded as an explicit decision with its reason —
    its Prove's independent code review included; this records an invocation the
    pass was already required to make and does not widen what the pass may
    write;
  - the consistency reviewer's per-line checklist assessment where it checked
    C2;
  - at a gate pass inside a live streak, the window identity or the window
    comparison, the same-revision comparison, and the observed hash of the
    closing record and its observed state under the between-pass window rule
    where it requires them;
  - when it seals the record that opens the counted window — the closing clean
    pass's own `record.md`, the closing record the between-pass window rule
    defines — the read-only mechanism and the state it applied
    to its own record — or the mechanism failure, the state it could apply and
    its `not clean` result, with the process-compliance stop the run took
    recorded outside the pass, where the platform cannot enforce the read-only
    state;
- the evidence-index entries in report §7 that index its evidence;
- the decision items it raises in the decision queue;
- the matrix (`traceability.md`) state and evidence-pointer record of the
  requirements an increment check proved.

The output declaration is the pass's first act at its freeze and part of that
record; it does not widen what the pass may write. A pass ends when its declared
outputs are written, when a stop or an interruption aborts it, or when it
expires; nothing else writes while it runs. That matrix record is the increment
check's alone: the gate pass writes no matrix row. The ledger's
requirement table follows that record outside the pass: after the check, before
the increment's `closed` record and before the next freeze, the requirement
analyst records the same state and evidence pointer in the ledger table, as
`SKILL.md` Phase 3 states; no pass writes that table. A coverage row's confirmed
`covered` / `holds` state is recorded outside the pass by the analyst in the
matrix and the ledger table, as `SKILL.md` Phase 3 states and P7's no-increment
recovery below defines; no pass writes a coverage row. Everything else —
the artifact, the spec, the ledger, earlier findings or decision-queue content,
the report outside its §7 evidence-index entries, another pass's evidence or
records — is read-only during the pass. The durable ledger, matrix and evidence
index are read as the record a pass audits, never as evidence it adopts: reading
and cross-checking them is the audit, and none of their entries substitutes for
the pass's own re-run and capture. The ledger's Increments table is updated
outside the pass: the orchestrator records the increment's `build-complete`
state, its return to `open` when a failed check sends it back to Build, and its
`closed` state after the corresponding step. A fix increment is not a pass
output: after a not-clean gate pass's final act, the orchestrator records it in
the ledger's Increments table before the next freeze, outside the pass. A pass's decision item is written to the decision queue as its full entry —
including its `Blocked requirements` cell, which the pass populates with the
requirement IDs the item blocks or, for a run-material item, `none (run-material
P8)`; the cell is never left empty and the orchestrator never fills it later —
but
the pass records no parked state for any blocked requirement: the parked state is
recorded outside the pass, from the item, before the next freeze. A stop taken while a pass is
open aborts the pass
before any verdict: no partial pass
output counts as a result, the streak is void (set to 0) — the **abort void**:
it applies to every stop taken while a pass is open, and it is a different
mechanism from the between-pass resetting write's reset the window rule below
defines, the two never standing for each other — and the stop record — the ledger
run state `stopped` and report §16, plus §1's run state when the report has
opened — is written immediately after the abort, outside the pass. A stop taken
with no pass open — the post-final-pass C10 stop `SKILL.md` Phase 5 defines —
writes that same stop record outside any pass; no pass was open to abort, so both
counted clean passes stand and no gate verdict is decided. The stop
record is not a pass write, and C12 treats it as the abort record rather than a
write made while the pass ran. An interruption during a gate pass aborts it the same
way: no partial output counts as a result, the streak is void (set to 0), the attempt keeps
its pass number and is never counted, and its partial evidence is never evidence.
It has no stop record; the resumed run records the takeover of the interrupted
run, the interruption, the evidence that the prior session had ended, the
spec-set comparison and its result, and the
aborted attempt's identity the ledger header defines
(`reference/artifact-formats.md`), in the ledger
header and report §1, outside any
pass, and re-runs the gate with fresh agents. That resume record is a write outside a
pass: when it falls between two counted clean passes it resets the streak to 0,
and the run needs two new clean passes. An interruption during an increment check
leaves the increment not closed: no partial output counts as a result, nothing from
the interrupted attempt is evidence, and the whole increment check re-runs with
fresh agents. A stop that occurs before the run ledger opens writes the
pre-ledger stop record `SKILL.md` Phase 0 defines, after the stop; it too is
not a pass write. Which record each stop writes — and which guard failures and
workspace cases write no record at all — is defined by that Phase 0 bullet,
whose pre-ledger stop record and its liveness precondition are its canonical
definition, and by "Workspace" for the guard and liveness failures; the
`unwritable` guard case is the only guard failure that takes the recorded
pre-ledger stop record. A declaration stop is not one of these: it is a pre-run
ask that opens no workspace, ledger or report, as `SKILL.md` "Stop conditions"
defines. A
resume never treats the aborted attempt as a counted pass or as
evidence. After a gate abort it re-enters the gate with the streak at 0; an
increment check has no streak before the gate. An aborted gate attempt keeps the pass
number it used (any evidence it declared is under
`evidence/pass-<n>/`), is carried in the gate record (report §13) as
`aborted by stop — no verdict` or `aborted by interruption — no verdict`, and is
never counted; the next gate attempt takes the next number. At the gate the
number is assigned when the attempt starts, before its freeze, and the attempt
records it in the output declaration at its freeze; the assignment is not a
write, so it changes neither the pass's write scope nor the rule that the output
declaration is the pass's first act at its freeze. A pre-freeze abort has
written no declaration, so its assigned number is carried in its stop record —
or, for an interruption, in the resumed run's interruption record — and into
report §13, keeping the entries 1 through the last with no gap: no number is
reused and none is skipped. The pass record's path is
`evidence/pass-<n>/record.md` at the gate and
`evidence/<increment>-<attempt>/record.md` at an increment check; it is not a
captured output, so it does not take a `<SCOPE-ID>-<seq>.<ext>` name.

## Prove

Prove answers: *is every requirement accounted for, and does its evidence hold?*

| Row | Must reach | What closes it | Checker |
|---|---|---|---|
| P1 State | Every in-scope requirement is `implemented` or `parked`, none is `pending`, and no obligation the frozen spec states is missing from the ledger; goal and non-goal coverage rows are not requirement terminal states — P7 closes them — and their existence as ledger rows is part of the spec-completeness check. The full must-reach conditions — the in-scope set, the union rule and the gate's plan mapping — are **P1 — state — must reach and what closes it** below. | The matrix state and the ledger's agreement in state and evidence pointer; the spec-to-ledger reconciliation; the matrix's row set and restated cells; and, at the gate pass, the Plan section, the Increments table and the Task log. Every close condition is **P1 — state — must reach and what closes it** below. | Verifier |
| P2 Criterion | Every implemented requirement has a measurable acceptance criterion derived from the doc, and the implemented behavior meets that criterion in full — no descoping, and "working" means the criterion, not a happy-path demonstration of a narrower behavior | The criterion in the ledger, restating the doc's obligation (or the ruling that quantified it), or supplied by a recorded decision-item answer (the item's ID is its source record) or stated for a requirement-adding question from the question and its recorded answer, not code behavior; the criterion stays measurable and tied to the doc's obligation or that question, and the evidence is against the full criterion | Verifier |
| P3 Evidence | Every implemented requirement has captured evidence of the allowed types | A command and its output, a test run, a walkthrough transcript, a visual capture, a static check, or a recorded human sign-off naming the signer and recording the verdict, captured after the implementation exists against the revision it signed (a pre-build sign-off closes nothing); for a human sign-off, the signed revision equals the pass's frozen revision or the requirement's implementation is unchanged since the signed revision, with the comparison recorded when they differ (P3's sign-off revision rule below), and a sign-off that fails that check closes nothing at that pass | Verifier |
| P4 Pointer | Every evidence item the Prove uses is indexed as C9 defines; a parked-state claim is not an evidence item (P6 closes it) | The evidence index entry, cross-checked against the file | Verifier |
| P5 Regression | Every previously proven requirement still passes | Re-run checks, in the increment check and in every gate pass | Regression guard |
| P6 Parked | Every parked requirement names its decision item and why the block is real — the recorded reason meeting the canonical real-block test — and every decision item's blocked-requirements field agrees in both directions with the parked requirements it blocks and the answers that unblocked and built them (P6's bidirectional agreement rule below) | The decision queue entry, named in the matrix's evidence-pointer cell; the recorded `Why a real block` of each requirement-level item tested against the canonical real-block test in `SKILL.md` "Rulings and decision items" (a wrong guess would change what gets built, contradict the doc, or need authority the run does not hold), with the determination recorded in the pass record; and, in the reverse direction, the parked requirements and recorded answers the queue entry names | Verifier |
| P7 Goals | Goals are covered by the requirements beneath them; non-goals hold as absence. Each is a coverage row whose ledger evidence-type marker is `coverage` (goal) or `absence` (non-goal), defined in `reference/artifact-formats.md`; a goal row is `covered` only under the terminal-state and exact-pointer conditions `reference/artifact-formats.md`'s coverage-row rule and **P7's goal-beneath derivation** below define, a parked requirement beneath a goal is accounted for by its decision item and is not a coverage failure, and coverage rows are not counted as requirement terminal states. The full conditions are **P7's coverage-pointer integrity**, **P7's goal-beneath derivation** and **P7's non-goal absence check** below | The ledger's coverage-row marker and pointer, the matrix's marker part and pointer value compared by the mapping `reference/artifact-formats.md` defines, the terminal state of every requirement beneath each goal, and the pass record's recorded absence checks and goal-beneath derivations; every close condition is in **P7's coverage-pointer integrity**, **P7's goal-beneath derivation** and **P7's non-goal absence check** below, the pointer-mismatch recovery and the childless-goal stop/resume included | Verifier |
| P8 Production (gate) | The artifact ran as applicable in its real production setting. The full canonical definition — what applicability means, every route rule and the production-method prohibitions — is **P8 — production (gate)** below, and is not restated here | The production row of the capability declaration plus either the captured run or the named, evidenced constraint that genuinely prevents the run (with its decision item and what it removed), as **P8 — production (gate)** below defines | Verifier |
| P9 Unverifiable | A requirement no allowed evidence can check is named, with its proxy and decision item — the recorded claim and proxy meeting the canonical unverifiable definition in `SKILL.md` "Requirements, evidence and rank" | The matrix row's `Unverifiable (proxy)` cell — the flag, the proxy and the decision-item ID — the decision queue entry, never a silent pass, and the verifier's test of the recorded claim against the canonical definition (no allowed evidence type can check the requirement) and of the proxy against the proxy rule, recorded in the pass record; an over-claimed flag, where an allowed evidence type could check the requirement, fails P9 | Verifier |
| P10 Test authorship | Every durable test authored or modified during the run was authored or modified by the independent test designer, not the implementer; a pre-existing durable test is admitted only on recorded provenance with no implementer modification, the embedded-region rule applies for a file target, and a minimal runner with no assertion or test case is infrastructure while one with either is a durable test. The full conditions are **P10 — test authorship — must reach and what closes it** below. | The test files' provenance, the embedded-region authorship, its recorded baseline and the implementer diff, the runner's classification, the test designer's Build delegation record, and the no-durable-test route with the auditor's `no test introduced — P10 not applicable`. Every close condition is **P10 — test authorship — must reach and what closes it** below. | Reuse/provenance auditor |

### P8 — production (gate)

The canonical P8 definition; the table row above points here, and every other
production statement in the skill binds to it.

**Must reach.** The artifact ran as applicable: real entry point on real inputs; installed in
its real host and exercised; isolated production data; repeated or concurrent
executions; production-scale load where the artifact's nature makes it
meaningful. **The production methods are constrained:** the run never modifies
delivered artifacts, never uses live production data or schedules, and never
triggers production jobs; it uses isolated production data and its own repeated
or concurrent executions instead, and a captured run produced by triggering a
production job or by using a live production schedule is not the required run.
"As applicable" is decided by the
capability declaration: a `present` production mode requires the captured run,
reduced only in inputs when a constraint bounds the inputs, or the
named-constraint route where a constraint genuinely prevents the run; a
`present-unexercised` row is accepted only with the P8 captured run that
exercises it, or under that same named-constraint route where the host or
harness is genuinely absent and the route's full package is recorded — the
constraint, the evidence that it genuinely prevents the run and the run-material
decision item — and never on a bare assertion; a named, evidenced constraint that genuinely prevents the
required run — a genuinely absent host/harness, an inaccessible host, a
network or access limit, an only-production host — is carried with a decision
item whose blocked scope is `none (run-material P8)`, and an `inconclusive`
probe is never a named constraint. A named constraint stands in for the
required run only where it genuinely prevents it, with the evidence that it
does, and it records what it removed; the reduced verification the environment
allows still runs, a run the environment can perform is still required, and a
constraint that does not prevent the run never substitutes for it. A
documented entry point that does not start is a defect to fix in-run, not a
constraint. A constraint that blocks the run itself — not one verification —
is not a named constraint: it stops the run and asks under the
access/credentials stop where access or credentials are what is missing, and
under the applicable stop condition otherwise. **A library — a code artifact with
build and test commands but no entry point of its own — has a captured run in its
load/import smoke**: the built library is loaded or imported and a minimal public
surface is exercised, plus its exercise in its real host or harness where it has
one; that is a captured run, never the named-constraint route, and the library's
missing command-line entry point is never a named constraint, never makes the
production row `absent` and never makes the production verification a gap. A
no-code artifact is C1's non-executable route, never a P8 gap merely for having
no executable code of its own: where its host or harness exists it is exercised
there as C1's non-executable route defines that exercise for the artifact's
kind, and a harness that exists but cannot yet load the artifact is not a
genuinely absent host or harness — C1 rules that case, and it takes this route
only where the reason is the evidenced access constraint C1 defines; where the
host or harness is genuinely absent it takes the P8
named-constraint route with its full package — the constraint, the evidence that
it genuinely prevents the run and the run-material decision item — like
any other absent host.
**A new artifact with no implemented requirement.** In a **new-artifact** run
where every requirement is parked at intake, the artifact the doc requires has
not been built: there is no entry point to exercise and no run to capture. C1's
route
cannot close for it — there is no implemented artifact to build, test, run,
statically validate or exercise in a host — and where the production row is
`present-unexercised` and no named, evidenced constraint genuinely prevents the
run, P8 cannot close either, because the acceptance condition the row's
must-reach states above is not met. The first gate pass is not clean; no fix increment can supply
the missing artifact while the requirements stay parked; and the second gate pass
failing for that same reason is the repeated-check stop, not a completed run. The
run is resumable — a decision item answered and its requirement built gives the
gate route what it must exercise: the resume records the answer and performs the
answered item's build or fix increment before it re-enters the gate, as `SKILL.md`
"Workspace" defines, and a later pass can close — and there is no P8
exception for this run: parking requirements never substitutes for the production
verification. **An acceptance answer does not resolve that stop:** it owes no
build, so the artifact stays unbuilt and neither C1's route nor P8's captured run
can close on it, and the run is never completed `complete-with-decision-owed`
while the artifact is unbuilt. The stop record states that the only same-run
resume is an answer that changes the park to a build, the answered requirement
built before re-entry; an acceptance answer leaves the run `stopped`, its record
recoverable, with the explicit recorded abandonment or the user's changed-spec
supersession followed by a fresh run as its forward route unless and until an
answer changes the park to a build. An **existing-artifact** run with every
requirement parked at intake is not this case: the artifact already exists, so
C1's route and P8's
captured run judge it as it stands, and the run may complete
`complete-with-decision-owed` once its coverage rows are confirmed and two
consecutive passes are clean — the parked requirements still fix that completion
state and never yield `achieved`. **This row is the canonical
definition of the production outcome and its methods; the clean verdict and the
production-outcome statements in `SKILL.md`, `reference/capabilities.md` and
`reference/report-template.md` bind to it.**

**What closes it.** The production row of the capability declaration plus **either** the captured
run, **or** the named constraint with the evidence that it genuinely prevents
the run — recorded in the capability declaration and the pass's own record and
evidence (from the Phase 0 probe where the constraint was established there;
otherwise from the pass's own record by the orchestrator outside the pass, in
the fix loop after a not-clean pass, never by the pass itself and never
between the two counted passes) — **and its decision item** on the
named-constraint branch. §8's production-verification record is assembled in
Phase 5 from that final pass's own record and evidence; the pass's close
condition is met by its own record and captured evidence, never by the §8
pointer alone. A `present` row without the captured run where the run is
performable, a `present-unexercised` row with no captured run and no named,
evidenced constraint that genuinely prevents it, an
`inconclusive` row, a constraint that does not genuinely prevent the run
standing in for it, and a production verification neither run nor constrained
are failures. An `absent` row is a Phase 0 probe result, not a standing
constraint: where its host or harness becomes runnable during the run, the row is
corrected by the declaration amendment `reference/capabilities.md` defines, on
that amendment's captured-run evidence, and P8 still closes only on the next gate
pass's own captured run — a stale `absent` row never stands while P8 can run, and
a bare late assertion never corrects it. The production row's result cell keeps its Phase 0 probe result
and is not rewritten in-run; the one recorded change is the declaration
amendment `reference/capabilities.md` defines, made in a fix increment when it
establishes what the Phase 0 probe could not name, appended so the Phase 0
result stays recorded, and never made by a pass; the row's current result is the
amended one. The production row's `Evidence` cell has a
gate-time and a close-time form: the cell carries the Phase 0 probe observation
that established the result — and, where the result cell was amended, the
amendment's captured-run evidence with that observation — and states its P8
route, whose evidence at every gate pass is the pass's own P8 record and
captured evidence — the captured run, or the named constraint and the evidence
that genuinely prevents the run — the same material this row's close condition
names, which C11 audits against that pass record and evidence; in Phase 5 the
cell also names §8's run-close record. §8 is a run-close record, derived from the
pass record and not a new claim, and no pass writes it.

### P1 — state — must reach and what closes it

**Must reach.** Every in-scope requirement is `implemented` or `parked`, none is
`pending`, and no obligation the frozen spec states is missing from the ledger —
a spec obligation with no ledger row is a P1 failure, as P1's spec-completeness
rule below defines. The in-scope set for terminal states is the check's scope —
the increment's claimed requirements plus the accumulated proven set at an
increment check (where one re-run serves both an original increment's re-check
and a fix increment's check, the union of the original increment's claimed
requirements, the fix increment's claimed requirements — including an answered
decision item's unblocked requirement — and the accumulated proven set, never
narrowed to one increment's claim set), every requirement at the gate pass. The
**accumulated proven set** is every requirement an earlier increment check or
gate pass of this run proved with captured evidence — the requirements the
run's earlier increments and checks proved, never only the requirements proved
in the current increment attempt. `SKILL.md` Phase 3's **Prove (scoped,
cumulative)** bullet re-runs it and P5 judges it; this rule states its
membership once, and P6's increment-check scope sentence, the increment-scope
rule below and the increment-check clean rule use this set. At the gate pass,
every requirement's plan mapping also holds as P1's plan-mapping rule below
defines. Goal and non-goal coverage rows are not requirement terminal states for
this row; P7 closes them, and their existence as ledger rows is part of P1's
spec-completeness check.

**What closes it.** The matrix row's state for every in-scope requirement, and
the ledger's requirement row for the same requirement agrees with it in state and
evidence pointer, as the P1 ledger-agreement rule below requires; the verifier's
spec-to-ledger reconciliation of the ledger's requirement row set against the
frozen spec, for P1's spec-completeness rule below; the matrix's row set and its
cells that restate a ledger cell for P1's matrix reconciliation rule below; at
the gate pass, the Plan section, the Increments table and the Task log for P1's
plan-mapping rule below.

### P10 — test authorship — must reach and what closes it

**Must reach.** Every durable test authored or modified during the run was
authored or modified by the independent test designer, not the implementer. A
pre-existing durable test is admitted only when its provenance is recorded — its
existing-artifact row, as `reference/artifact-formats.md` defines — and
the implementer did not modify it. For a file target whose durable test is
embedded in the target file, the durable test is the recorded embedded test
region — a marker or section identified in the plan — and that region is the unit
these rules apply to: the designer authored or modified it, or — where it
pre-exists and is admitted unchanged under the rule above — its existing-artifact
row is its provenance record; its state as the designer left it, or as admitted
where it pre-exists, is the recorded embedded-region baseline, and the
implementer's
change-set — the task's recorded commit or change-set read outside that region —
shows no change inside it: the region at that commit or change-set equals the
baseline. In a target without version control that change-set is the task's
change-set record in the Task log, and its `embedded region` entry gives the
region's SHA-256 before and after the change, as `reference/artifact-formats.md`
defines the record. A minimal runner that contains no
assertion and no test case is execution infrastructure, not a durable test; a
runner that contains an assertion or a test case is a durable test and must be
authored by the independent test designer.

**What closes it.** The test files' provenance (including any pre-existing test
admitted and confirmation that the implementer did not modify it); for a file
target, the recorded embedded test region's marker or section, the designer's
authorship or modification of that region (or, where the region pre-exists, its
existing-artifact row) with its recorded embedded-region
baseline, and the implementer's change-set — the task's recorded commit or
change-set read outside that region — compared with that baseline and equal
inside it, and in a target without version control the change-set record read for
that comparison as above; the runner's classification as infrastructure or durable test; and the
test designer's row in the increment's **Build delegation
record** (`reference/artifact-formats.md` defines it), which carries the baseline
where one exists and is the delegation record this row closes on (every Build
increment staffs the
independent test designer, so its row is present even where the increment's only
outcome is that it introduced no durable test, and the row records that
outcome); or, for a run that introduced
no durable test and has
no Build delegation record — no Build increment was staffed, as when every
requirement is parked at intake — the reuse/provenance auditor's recorded `no
test introduced — P10 not applicable` with the reason, the artifact file scope
(and any recorded embedded test region) checked to confirm that the run
introduced no durable test. That second route is not available to a run that
introduced a durable test or staffed a Build increment: such a run closes P10 the
first way, and a missing Build delegation record there is the C12
process-compliance failure it already is; the route never requires a Build
delegation record the run never wrote. The provenance of a pre-existing durable
test admitted unchanged is its existing-artifact row, written at intake
before any Build work with the `Path` as the source and the `Reason` stating that
the file pre-exists and is admitted without modification, as
`reference/artifact-formats.md` defines; the non-modification confirmation is
that test's recorded change-sets showing no change to it — a claim with no such
row closes nothing.

Prove rules:

- Each Prove row has exactly one named checker, as each Check dimension does; the
  orchestrator checks none. The verifier's range excludes P5, the regression
  guard's row, and P10, the reuse/provenance auditor's: P1–P4, P6–P7 and P9 at an
  increment check, and P1–P4, P6–P9 at the gate pass.
- **P1's ledger agreement.** The ledger's requirement table and the matrix agree
  in state and evidence pointer for every in-scope requirement — at a gate pass
  that is every requirement, because the gate pass writes no matrix row; at an
  increment check it is every requirement the check did not prove, because the
  matrix cells of the requirements it proves are written inside the pass and the
  analyst records those same cells in the ledger outside the pass before the
  increment is recorded `closed` (`SKILL.md` Phase 3), so a just-proved row still
  `pending` in the ledger is not a P1 failure. A state or pointer disagreement
  between the two records for any other in-scope requirement fails P1.
- **P1's source traceability.** Every in-scope requirement row's `Source` — in
  the ledger's requirement table and in the matrix — carries all three components
  of the composition `reference/artifact-formats.md` defines (the spec path as
  recorded in the ledger header's spec list, the heading text, and the position)
  and resolves to the obligation in the frozen spec. For each requirement row the
  analyst records for a requirement-adding doc open question, it resolves to the
  frozen spec's statement of that question, as the decision-item rule in
  `SKILL.md` "Requirements, evidence and rank" defines. A bare section number, a
  missing component or an empty cell fails P1 for that requirement. At an
  increment check this is judged for the check's in-scope requirements; at the
  gate pass, for every requirement.
- **P1's spec-completeness rule.** `none is missing` means no obligation the frozen
  spec states lacks a ledger row — not merely that every row the ledger holds is
  terminal. The verifier reconciles the ledger's requirement row set against the
  frozen spec at every pass: every obligation the spec states, wherever it states
  it — a goal or non-goal, a use case, a functional or non-functional
  requirement, behavior or a boundary, a constraint or assumption, an applicable
  standard, or a privacy or safety obligation — has a ledger row whose `Source`
  resolves to it — the goal or non-goal coverage row for a goal or non-goal, the
  requirement row for every other obligation — and whose `Requirement (restated)`
  cell — the requirement row's for a requirement, the goal or non-goal coverage
  row's for a goal or non-goal — restates that obligation at that `Source` — or,
  for a row recorded for a requirement-adding doc open question, the requirement
  the answer would add — never a summary of it and never a narrower or re-scoped
  behavior. An obligation with no row, or whose requirement row's or coverage
  row's `Requirement (restated)` cell is blank or
  restates something other than the obligation, fails P1 for that pass; the
  requirement analyst adds or corrects the row in the fix loop before the next
  freeze, and the pass is not green. **A row removed by a recorded
  requirement-removal ruling is accounted for by that ruling**: that removal route
  is `SKILL.md` "Rulings and decision items" — the doc open question, the recorded
  answer, and the ruling that quotes them and archives the removed row — and the
  reconciliation reads the ruling against its required content: the ruling quotes
  the doc open question and the recorded answer in its `Rationale` cell, and
  archives every cell `reference/artifact-formats.md` lists — the removed row's
  ID, `Source`, restated requirement, acceptance criterion, evidence type,
  evidence pointer, rank, rank reason, `Rulings`,
  `Unverifiable (proxy)` and state before removal — in that same `Rationale`
  cell, one labelled field per archived cell, with the reason the answer removed
  it; the reconciliation reads that archive and its recorded answer,
  so the absent row is not a missing obligation, and a ruling that omits the
  quoted question, the recorded answer, the reason or any listed cell does not
  account for the absent row: the reconciliation fails P1 for that removal,
  exactly as it fails an unaccounted omission. The recorded
  answer is the authority that removed it. Any other absent row — one removed
  without that ruling, or with
  a ruling recorded after the removal — is the missing-obligation failure above;
  the ruling is the only account a removal can have, and P1 fails every
  unaccounted omission and removal. The missing obligation is
  never recorded as a decision item, a recorded gap, a known residue or a
  limitation: once recorded it is handled like every other requirement — built
  and evidenced, or parked behind its decision item — and the omission itself is
  never the recorded outcome. The reconciliation is over the whole ledger's row
  set at every
  pass — the check's scope limits which requirements' terminal states and
  evidence P1 proves, never which spec obligations must have rows — so an
  obligation the analyst omitted at intake cannot pass unseen.
- **P1's matrix reconciliation.** The matrix is checked against the ledger for
  more than the state and evidence-pointer cells the ledger-agreement rule
  names. The matrix's row set is the ledger requirement table's row set: one
  matrix row for every ledger requirement row and every goal and non-goal
  coverage row, with the same ID, and no matrix row without a ledger
  counterpart. Every matrix cell that restates a ledger cell agrees with that
  ledger row: for a requirement row, `Source`, `Criterion` (the ledger's
  `Acceptance criterion`), `Evidence pointer`, `State`, `Rank`, `Rulings` and
  the `Unverifiable (proxy)` cell — the `Evidence pointer` and `Rulings` cells
  carrying the value the row's `State` defines (`reference/artifact-formats.md`:
  an `implemented` row's evidence path, a `parked` row's decision-item ID, a
  `pending` row's stated `—` placeholder; ruling IDs or the stated no-ruling
  placeholder `—`), so a cell with any other value is a wrong cell, not only a
  disagreement; for a coverage row, its coverage/absence
  marker compared with the ledger's `Evidence type` cell and its pointer value
  compared, as one exact string in the canonical requirement-ID list form
  `reference/artifact-formats.md` defines, with the ledger's `Evidence pointer`
  cell, the cell split on the composition's single ` › ` delimiter, each by the mapping
  `reference/artifact-formats.md` defines, and its state, a `Source` that is populated in both records
  with the composition `reference/artifact-formats.md` defines, and its
  `Criterion`, `Rank` and `Rulings` cells — each carrying the coverage-row value
  `reference/artifact-formats.md` defines, equal in both records — and its
  `Unverifiable (proxy)` cell, which is empty in both records; a non-empty
  `Unverifiable (proxy)` cell on a coverage row fails P1. At an
  increment check the rule's scope is the check's in-scope requirements and the
  coverage rows P7 judges there, and the ledger-agreement rule's just-proved
  carve-out extends to the `State` and `Evidence pointer` cells; a matrix row
  with no ledger counterpart fails there regardless of scope. At the gate pass
  the rule is total: every requirement row and every coverage row is judged. A
  missing row, an extra row, a duplicated row, or a wrong cell fails P1.
- **P1's plan-mapping rule (gate pass).** At the gate pass every requirement is
  terminal, so every requirement is either mapped into the build or recorded as
  parked. Every non-parked requirement appears in at least one increment's
  `Requirements` cell and in at least one Plan-section task entry, and the
  completed Task log line for that task names it; every parked requirement
  appears in no increment's `Requirements` cell and in no Plan task, and is
  recorded as parked with its decision item in the Plan section. A non-parked
  requirement missing from the increment or task mapping, or a parked
  requirement that an increment or a plan task still claims, fails P1. A
  requirement parked behind a human-sign-off decision item is parked and mapped
  to no task while the item is open; once the item is answered it is non-parked
  and follows this rule like any other non-parked requirement, closed on the
  post-build sign-off P3's sign-off revision rule accepts against the built
  revision. Unless a later real block re-parks it under P6's re-block case, it
  stays non-parked; while it is parked with that re-block item — open, or
  answered by a recorded acceptance of the park — the requirement appears in no
  increment's `Requirements` cell and in no Plan task.
  The Plan
  section's current state — the base plan and every recorded amendment — is what
  the check reads; the on-demand planner records a mapping amendment outside any
  pass, so the check judges the record that governs the build. Goal and non-goal
  coverage rows are not requirements for this rule; P7 closes them. An increment
  or task that claims no requirement — a run-level fix increment or task, a pure
  refactor — records `none (run-level)` in its `Requirements` cell, as
  `reference/artifact-formats.md` defines; the marker names no requirement, so it
  neither claims one nor can hide one from this rule.
- **P3's sign-off revision rule.** A recorded human sign-off closes a
  requirement only when its signed revision is the pass's frozen revision, or
  when no recorded change-set after the sign-off touched the requirement's
  implementation — so the implementation is unchanged since the signed revision —
  and the pass records the comparison that proves it. The comparison is
  read-only and recorded in the pass's evidence: in a version-controlled target,
  the Task log change-sets after the sign-off over any implementation path the
  requirement's change-sets touched,
  and the empty diff between the two revisions over those paths; in a target
  without version control, no recorded change-set after the sign-off over that
  implementation, with the frozen Manifest rows confirming it: the change-set
  records `reference/artifact-formats.md` defines are read by path — for every
  change-set whose Task log line's `At` is after the sign-off's recorded time —
  and the comparison holds only when none of them names a path of that
  implementation while the frozen Manifest rows carry those paths at the hashes
  the last change-set record at or before the sign-off left them — or, where no
  change-set record touched them, at the hashes the Manifest initialization
  recorded. **For a file target, the requirement's implementation is the target
  file, its recorded embedded test region included.** A change to the target file
  after the sign-off — a change confined to the embedded test region included —
  is a change to the requirement's implementation and requires a new post-build
  sign-off; the change-set record's `embedded region` entry is read as a change to
  the target file's path, and P10's separate region-authorship unit does not
  narrow this rule. The sign-off is accepted only on a comparison showing the
  target file unchanged since the signed revision — no change-set after the
  sign-off naming the target file's path or its `embedded region` entry. A
  signed revision that is neither the frozen revision nor proven unchanged by
  that comparison fails P3 for the requirement at that pass, and the requirement
  is not accepted as `implemented` until a new post-build sign-off against the
  revision the implementation last changed at is captured. A change to the
  requirement's implementation after the sign-off invalidates it — the sign-off
  is never carried across a change to what it signed — as `SKILL.md`
  "Requirements, evidence and rank" states.
- **P6's bidirectional agreement.** The decision queue and the requirement
  records agree in both directions, for every decision item and every parked
  requirement. (i) For every requirement ID an item's `Blocked requirements` cell
  names, the requirement is `parked` in the ledger's requirement table and in the
  matrix, and its evidence-pointer cell in both records names that item's ID —
  unless the item is `answered` and the recorded answer unblocked and built the
  requirement, in which case it is `implemented` with evidence and the answer and
  the increment that built it are recorded; or unless the item is `answered` by a
  recorded answer that removed the requirement, in which case the row is absent
  from the ledger requirement table and the matrix only through the **recorded
  requirement-removal ruling** the item names, the ruling archives the removed
  row, and the item records that ruling ID and what changed; or unless, for a
  requirement the item built under its answer, a **later real block re-parked it**
  — the **re-block case**: the later real block blocks that requirement itself,
  not an unrelated real block applied to it; the requirement is `parked` with a
  *different* decision item that names it — one that was `open` when it parked
  the requirement and is either still `open` or `answered` by a recorded
  acceptance of the park which keeps the requirement parked with it — its
  evidence-pointer cell in both records names that item; that item's recorded
  `Why a real block` passes P6's adequacy test; and the answered item's `What
  changed` records the later real block and its cause. No named requirement
  is missing, `pending`, or claimed by a different item — except that, in the
  re-block case, the answered item names a requirement that is now `parked` with
  the different item that re-parked it, as (iv) states; a missing removed row
  the ruling does not account for fails this rule. **At an increment check,
  (i)'s requirement that a named requirement is `parked` with its evidence
  pointer naming the item and its prohibition on a named requirement being
  `pending` are judged for a requirement in that check's scope** — the
  increment's claimed requirements plus the accumulated proven set, as P1's
  *Must reach* rule above defines. A requirement an answered item names that is
  outside that scope, not yet started and unblocked by the answer, is not a P6
  failure at that check: the item stays `answered`, its `Blocked requirements`
  cell keeps naming the requirement (the answer never clears or rewrites that
  cell), the requirement stays `pending` with the `—` evidence pointer in the
  ledger and the matrix, the item's `What changed` records the increment the
  Plan amendment maps the requirement to, and the requirement is judged at the
  first pass that brings it into scope. A named requirement in that scope is
  judged in full: an answered item's requirement the scope includes whose
  build has not landed fails this rule. At the gate pass every requirement is
  in scope and this rule is total: every requirement an item's cell names is
  `parked` with that item, `parked` with the different item that re-parked it
  in the re-block case, `implemented` with evidence, or absent through the
  recorded requirement-removal ruling — and a named requirement still `pending`
  there fails this rule, because every requirement is terminal at the gate
  pass. (ii) `none (run-material P8)`
  names
  no requirement and is used only by the run-material decision item that parks no
  requirement (the P8 production gap); every other decision item's cell names at
  least one
  requirement ID, so the cell is never empty and a requirement-level decision item
  never names nothing. (iii) Conversely, every parked requirement is named in the
  `Blocked requirements` cell of the decision item its evidence pointer names.
  (iv) An item that unblocked and built requirements is `answered`, and each
  requirement it unblocked and built is `implemented` with evidence, not
  `parked`, from the answer until a later real block re-parks it under (i)'s
  re-block case; an item whose answer accepted the park keeps its requirements
  parked
  with it under (i). (v) An item answered by a recorded removal is `answered` and
  every requirement ID its cell names is absent from the ledger requirement table
  and the matrix only through that ruling; none of them is `parked` or
  `implemented`, and the ruling is the record that replaces their rows. With
  (i)-(iii), an open requirement-level decision item
  always has at least one parked requirement, and an open decision item that
  parks none is the run-material decision item, so the records cannot show an open
  decision item with nothing parked under it and no run-material scope: a run
  with an open decision item is `complete-with-decision-owed`, never `achieved`.
- **P6's and P9's adequacy tests.** The verifier tests the recorded justification,
  not only its presence. For every requirement-level decision item — the item that
  parks a requirement — it tests the recorded `Why a real block` against the
  canonical real-block test in `SKILL.md` "Rulings and decision items": a wrong
  guess would change what gets built, contradict the doc, or needs authority the
  run does not hold. A run-material P8 item parks no requirement, and its
  real-block basis is the canonical P8 named-constraint route P8 tests. An
  unverifiable requirement's item parks it on the same test's **authority limb**,
  as `SKILL.md` "Requirements, evidence and rank" states: the run may not waive
  the allowed-evidence requirement, so accepting the proxy or the park is
  authority the run does not hold, and the item's recorded `Why a real block`
  carries that basis; the adequacy test reads it there, not as a guessed reason.
  For every
  `Unverifiable (proxy)` flag it tests the recorded claim against the canonical
  unverifiable definition in `SKILL.md` "Requirements, evidence and rank" (no
  allowed evidence type can check the requirement) and the recorded proxy against
  the proxy rule (the closest check, carried in the `Acceptance criterion` cell
  and by the decision item). Each determination is recorded in the pass record.
  A quarantined requirement-level item parks its requirement on the same
  **authority limb**, as `SKILL.md` Phase 4 and the quarantine paragraph below
  state; the adequacy test reads that basis in the item's recorded `Why a real
  block`, not as the bare reason that the check is nondeterministic. A recorded
  reason that does not meet the real-block test
  fails P6 for that item; an over-claimed flag, where an allowed evidence type
  could check the requirement, fails P9. Where the item is pass-raised, the
  pass-raised immutability rule in `SKILL.md` "Rulings and decision items"
  governs a failing `Why a real block`: the adequacy failure makes that pass not
  clean and recurs at the next pass, and the second failure for that same reason
  is the repeated-check stop `SKILL.md` "Stop conditions" defines, whose
  no-same-run route that stop states. The parking,
  evidence and completion-state rules are unchanged: the test makes the existing
  norm auditable, and a sufficient recorded reason or proxy passes it unchanged.
- **P6's non-pass-raised adequacy-correction route.** A requirement-level decision
  item that is not pass-raised — any requirement-level item written outside a pass
  by the requirement analyst, the queue's writer, of which the intake-raised
  human-sign-off item and the Build no-authorable-check item are the standard
  cases — is not made immutable by the pass-raised rule above. A recorded
  `Why a real block` that does not meet the real-block test fails P6 for that item
  and makes the pass not clean; an open item stays open with its requirements
  parked. In the fix loop before the next freeze the analyst may record a
  corrected `Why a real block` that meets the test **with the evidence the test
  reads** — the recorded concrete requirement, doc or authority fact that makes a
  wrong guess a real block, never a restatement of the conclusion — and the next
  pass re-tests the corrected record by the same adequacy test. A correction that
  rewrites the cell into the test's vocabulary without that recorded basis is a
  bare rewrite and fails exactly as the uncorrected cell does; the correction
  changes the recorded basis only, never the item's status or a requirement's
  parked state. The pass-raised no-same-run stop above is not extended to these
  items: a corrected record the next pass still fails is judged under the
  ordinary repeated-check stop's rules in `SKILL.md` "Stop conditions", never
  the pass-raised branch.
- **The increment-scope rule.** The increment check judges only the increment's
  claimed requirements plus the accumulated proven set P1's *Must reach* rule
  above defines — where one re-run
  serves both an original increment's whole-increment re-check and a fix
  increment's check, the union that same rule defines, never narrowed to one
  increment's claim set; it never judges an unstarted requirement.
- **At an increment check**, a P5 failure is a regression in a previously proven
  requirement: it is fixed by a new repair task in the current increment's Build
  or in a fix increment, never by reopening the closed
  increment that originally proved the requirement, and the whole increment check
  re-runs after the repair. A closed increment is never reopened.
- P8 is a gate row: an increment check does not evaluate it, and no increment
  check is failed for a production run not yet made; the gate pass evaluates it.
- P7 is gate-total and increment-scoped: a goal row stays `pending` until every
  requirement beneath it is terminal, and at an increment check P7 judges the
  recorded absence checks and the coverage rows whose requirements are all terminal; a row
  still `pending` because an out-of-scope requirement is unstarted is not a
  failure there, and an out-of-scope unstarted requirement never makes an
  increment check fail. At the gate pass every requirement is terminal —
  implemented with evidence, or parked with its decision item — so every coverage
  row's state is confirmable as `covered` or `holds`.
- **P7's ledger-lag carve-out.** At an increment check the terminal state of
  every requirement beneath a coverage row is judged from the matrix — the pass's
  current record — and the ledger's post-check lag for a just-proved requirement
  is not a P7 failure: the analyst records the same cells in the ledger outside
  the pass before the increment is recorded `closed` (`SKILL.md` Phase 3), exactly
  as P1's ledger agreement states. At the gate pass the ledger and the matrix
  agree for every requirement, and no lag applies.
- **P7's no-increment recovery.** When no increment check has run — a run with no
  increments, every requirement parked at intake — the ledger's and the matrix's
  coverage rows are still `pending` when the first gate pass opens. The first
  coverage assessment is then the verifier's P7 assessment in that pass's record,
  which names each coverage row's confirmed state, and that pass is not clean: a
  coverage row still `pending` at the gate pass is a P7 failure. The requirement
  analyst records the confirmed `covered` / `holds` state in the ledger's
  requirement table and in the matrix outside the pass,
  in the fix loop before the next freeze, taking it from that pass's own
  P7 record — a record update, not a build increment — and the next gate pass
  judges those cells against its own fresh verifier's assessment, as the C2
  no-increment rule below states for the durable checklist. The
  pass itself writes no coverage row, and a gate pass writes no matrix row; the
  recording is the analyst's outside-pass write. A `pending` cell is never
  accepted as confirmed at a gate pass.
- **P7's coverage-pointer integrity.** A goal coverage row's pointer value — in
  the matrix, the pointer-value part of its `Evidence pointer` cell, after the
  composition's single ` › ` delimiter, as `reference/artifact-formats.md`
  defines — names requirement IDs that
  are present in the ledger's requirement table, and the ledger's coverage row and
  the matrix row carry the same pointer value: the matrix's requirement-ID list
  compared with the ledger's `Evidence pointer` cell, ID for ID, both in the
  canonical requirement-ID list form `reference/artifact-formats.md` defines, so
  that one form gives the same set one string and this comparison agrees with
  P1's exact-string comparison of the pointer-value part, while the
  matrix's marker part is compared with the ledger's `Evidence type` marker. A
  non-goal row's pointer value is the `n/a (coverage — no evidence-index entry)`
  text in both records, compared the same way. A pointer
  naming an ID absent from that table fails P7 — including a removed
  requirement's ID left in
  the pointer — and the one account for an absent requirement row is the
  recorded **requirement-removal ruling** that removed it, which accounts for the
  row, never for a pointer that still names it: the cascade `SKILL.md` "Rulings
  and decision items" defines updates every such pointer to the remaining
  requirement IDs beneath the goal in the same outside-pass step, before the next
  freeze, so at a pass the pointer names live IDs only. A goal row that the
  cascade leaves naming no requirement ID beneath it is never `covered`: the P7
  failure stands, and the removal ruling records that consequence.
- **P7's goal-beneath derivation.** The requirement IDs beneath a goal are
  derived from the frozen spec, never from the coverage row's pointer. At every
  pass, for each goal coverage row it judges, the verifier derives that goal's
  beneath set from the frozen spec — the goal's stated scope and the obligations
  the spec places under it, resolved to requirement rows by the `Source`
  composition those rows carry — and records in the pass record the derived
  requirement-ID set and its comparison with the coverage row's pointer value in
  the ledger and in the matrix, in the same shape as P1's spec-completeness
  reconciliation (the two pointers agree under the coverage-pointer integrity
  rule above). **The derivation applies the same recorded-removal account P1's
  spec-completeness rule applies**: a requirement row removed under a recorded
  requirement-removal ruling — the doc open question, the recorded answer, and
  the ruling that quotes them and archives the removed row, which P1's
  spec-completeness rule reads — is accounted for by that ruling, so the
  obligation it settled is excluded from the goal's derived beneath set and its
  archived ID is not required in the goal's pointer; an obligation beneath the
  goal with no row and no such ruling is P1's missing-obligation failure, not a
  pointer omission. The comparison is set equality: a derived requirement ID
  absent from that pointer fails P7 for the pass, and a pointer requirement ID
  the derivation does not place beneath the goal fails P7 for the pass too — an
  ID beneath no goal is not beneath this one — so the pass is not clean either
  way. The pointer never defines the set, so its silence
  cannot remove an obligation from the derivation, and its contents cannot add
  one. Each requirement-adding doc-question row the skill records under `SKILL.md`
  "Requirements, evidence and rank" resolves to the spec's statement of the
  question, and is beneath the goal for this derivation where that statement lies
  within the goal's stated scope. At an increment check the derivation covers the
  coverage rows P7
  judges there; at the gate pass it covers every goal coverage row. A pass that
  judges a goal coverage row without the recorded comparison fails P7. The
  derivation and its recorded comparison are the verifier's pass record, not a
  new ledger or matrix cell, and no pass writes a coverage row. **A pointer
  mismatch is recovered, not left failing.** Where a goal row's pointer is not
  exactly the requirement IDs the frozen spec places beneath it — one omitted, or
  one the spec does not place beneath the goal — the first such failure is a
  not-clean pass, and the requirement analyst corrects the coverage row's pointer
  outside the pass, in the fix loop before the next freeze — the same
  outside-pass coverage-row write the requirement-removal cascade `SKILL.md`
  "Rulings and decision items" defines — and the pass re-runs. **A goal with no
  requirement beneath it is a P7 failure at every pass:** there is nothing
  beneath it to be terminal, and no Build fix adds a requirement beneath the
  goal, so the first such failure is a not-clean pass and the second failure for
  that reason is the repeated-check stop. That stop's resume is a fresh run
  against a revised spec — a changed spec is the mid-run spec-change stop while
  the run is live, and the user's same-target invocation with the changed spec is
  the explicit supersession of the stopped run and a fresh run, never a resume
  against the old frozen spec — or, where the requirement-adding question's row
  or rows are missing from the ledger, the existing requirement-adding route
  records each missing requirement row beneath the goal (its `Source` resolving
  to the spec's statement of the question), and the goal can be covered with
  those rows in place. That route applies only to the missing row or rows: the
  intake rule the
  derivation above reads — `SKILL.md` "Requirements, evidence and rank" —
  already records, for a doc open question within the goal's stated scope whose
  answer adds a requirement, one row per added requirement, parked with its item
  and terminal beneath the
  goal, so a goal whose spec carries such a question and whose account is
  complete is not childless and this branch has no application there. A missing
  row is itself the Phase 0 requirement-adding account's defect, to fix before
  the goal can be covered: the analyst records it outside any pass, before the
  next freeze, as part of resolving the stop's cause, and the resumed pass
  judges the goal against that row. A decision item
  that parks no requirement, or that names the goal or its coverage row, is never
  that route: P6 does not record it. A childless goal whose frozen spec carries
  no such question has only the revised-spec fresh-run route.
- **P7's non-goal absence check.** A non-goal row `holds` only on a recorded
  absence check, never on an assertion: the `holds` state is the conclusion that
  record supports, never its substitute. At every pass, for each non-goal
  coverage row it judges, the verifier derives the row's absence condition from
  the frozen spec — the non-goal statement's stated scope and the behavior,
  output or state that would exhibit it, resolved through the row's `Source` and
  the spec text, never taken from the row's own restatement — then performs a
  check that would actually exhibit that behavior, and records in the pass
  record the derived condition, the method or command run, and what it observed.
  The derivation from the frozen spec is the method's basis, as the
  goal-beneath derivation's is. The method must be one that could exhibit the
  non-goal — a search of the artifact or its output for the excluded capability,
  behavior or component, or an execution that would produce the excluded
  behavior — and a review of the row's own text, a prior pass's claim or a bare
  assertion is not an absence check and is no basis for `holds`. A row judged
  without that record fails P7, and a record whose observation shows the excluded
  behavior present fails it too. The record lives in the pass record, not a
  ledger table, the matrix or the evidence index: the non-goal row still gets no
  separate evidence-index entry and no evidence row, and no pass writes a
  coverage row.
- The gate pass judges every requirement. A gate pass is total by definition.
- Evidence is re-captured, never recalled. A remembered test result is not
  evidence.
- Every Prove and Check command runs in a disposable copy of the artifact, or
  with every output, cache, snapshot and temp path redirected outside it, so that
  an ordinary test runner cannot write into the artifact tree; the method is
  recorded in the evidence index or the pass record. A disposable copy made
  outside the artifact and the workspace and discarded is not a pass write; a
  command that writes into the artifact tree is a change that expires the pass.
- A requirement may not be marked implemented on the strength of a review, a
  diff, or a plan.
- P10 closes on the reuse/provenance auditor's provenance reading — for a run
  with no durable test and no Build delegation record, on that auditor's recorded
  `no test introduced — P10 not applicable` with the reason, as the P10 row
  defines; the C12
  process checker's test-authorship audit is independent and is never a
  substitute for P10.
- An inconclusive production probe cannot close P8: P8 fails, and the second P8
  failure for that same reason is the repeated-check stop. The probe is never a
  named constraint, a substitute run or a pass. A fix increment may establish the
  command, inputs and host before that second failure and record the declaration
  amendment `reference/capabilities.md` defines; once amended, the row is no
  longer `inconclusive`; the canonical P8 rule's closure — the next gate pass's
  own captured run — governs, and the amendment is evidence for the corrected
  result, never a substitute for the pass's run.

## Check

Check answers: *does the artifact hold as a whole, and does the record support
the claims?*

| Dimension | Must reach | What closes it | Checker |
|---|---|---|---|
| C1 Self-contained | The artifact builds, tests and runs with every path supplied via `refs=` unavailable, and no supplied reference path is referenced or read. The route is fixed by what the artifact's deliverable is, never by a build/test/run conjunction: an artifact whose deliverable is code — a library included, which has a build and test command but no entry point of its own, so its "run" is a load/import smoke of the built library — takes the executable route and is never the no-code route and never a P8 gap; a no-code artifact — a Markdown-only skill or plugin — passes its run instead: its static validation — including the reference-path scan — runs, and its real host/harness exercise runs where the host or harness exists, as the exercise-by-artifact-kind rules in **C1 — self-contained — what closes it** below define, each with every supplied reference path unavailable; a genuinely absent host under the P8 named-constraint route defers the exercise to the gate and closes there under that route, as **C1 — self-contained — what closes it** below defines | The executable or non-executable route's captures, isolation method, reference-path scan and revision/timestamp, as **C1 — self-contained — what closes it** below defines; neither route is ever recorded as "n/a" or "as applicable" | Verifier |
| C2 Family consistency | The spec wins where it is explicit; the family fills what it leaves silent. File and directory layout, naming conventions, document structure, CLI/API surface, visual design tokens, output and error format and architecture and layering match the checklist derived from the spec and the references, or a ruled deviation from the family is recorded with the spec's text cited | The consistency reviewer's per-pass checklist assessment, every durable checklist line assessed, the auditor's copy into the durable checklist outside the pass, the gate-pass agreement with the current ruling ledger, and the no-increment first-pass rule; the full close conditions are **C2 — family consistency — what closes it** below. | Consistency reviewer |
| C3 Provenance | Every lifted piece has a provenance row, and every adapted copy carries a note at the unit saying what changed and why; no unrecorded lift; every lifted unit passed a sanitization pass before it landed, and every sanitization or exclusion is recorded; every reuse-inventory `Kind` and reference-candidate `Disposition` is one of the values `reference/artifact-formats.md` defines; a NOTICE file is present in the artifact when third-party attribution needs one, and its path is recorded in the reuse inventory; incompatible licenses excluded and replaced | The reuse inventory — its `Kind` and reference-candidate `Disposition` value sets included — the NOTICE file when one is required, the on-unit notes audited against the artifact's files, and the recorded sanitization exclusions: a copied unit's `Changed` / `Why changed` cells with its note, an excluded reference's `Reason` cell | Reuse/provenance auditor |
| C4 Hygiene | No secrets, tokens, credentials, PII, internal URLs or org identifiers anywhere the run emits — including copied material, tests, fixtures, commits, docs, reports and the decision queue. The one narrow exception is the signer-identity field of the recorded human sign-off, in the sign-off evidence and its evidence-index entry, as `SKILL.md` "Hygiene" defines: a role or identifier the signer chooses and consents to record, and that field alone is mandated evidence and not a C4 failure; every other PII rule applies unchanged. The decision queue is not a third exception: its sign-off `Answer used` cell identifies the signer only by a role title for the signing function — or, once the evidence exists, by the pointer to it that the later re-recording in `SKILL.md` "Requirements, evidence and rank" defines — with the route and timing, and the signer's personal identity in the queue is a C4 failure like any other | A scan of every emitted path, the decision queue included, with the scan command and result; the scan still covers the sign-off record's other content and the rest of its evidence-index entry, and only that narrow field is outside a hygiene failure; the queue's pointer or role title is scanned as ordinary text, not exempted | Security/privacy scanner |
| C5 Repo-ready | The repo-ready file scope exists and is coherent at the artifact root, and the run's repository, branch, commit, conflict-inventory and reuse records are coherent, as **C5 — repo-ready — must reach** below defines | The file list of the recorded file scope (the four skeleton files at the artifact root, plus the target file and any `NOTICE`, for a file target), content check, repository state, the target conflict inventory with every disposition and its required approval / evidence, its agreement with the reuse inventory's existing-artifact dispositions, and the ledger header's repository root, starting revision, initial artifact tree state — with its inventoried pending changes and approved resolution where it was not clean, in agreement with report §16's resume record — and work branch | Consistency reviewer |
| C6 Spec immutability | Every supplied spec document's hash still matches intake; a mismatch is the mid-run spec-change stop, never a pass expiry to continue through, and this classification governs where the document also lies inside `target=` — `SKILL.md` "Target declaration" makes a supplied spec document there a read-only input, so its change is never the external-change stop the artifact-tree change rule would take | The recorded hashes recomputed — at the freeze, during the Check traversal as C6's own dimension comparison, and again in the pre-verdict repetition: the freeze and repetition rules below define the first and third points and where each comparison and its result are recorded, and the C6 checker records its Check-traversal comparison and its result in the pass record's C6 row, the pass's record of its Prove and Check rows; on a mismatch the run stops and asks and does not continue while a recorded spec document differs from its frozen SHA-256, and that spec-change route is the one recorded | Verifier |
| C7 Reference integrity | Every reference's state still matches the state its `Reference manifest` row records — recorded at intake, or at the mid-run freeze or usability check a declaration-added reference is given — or the change is recorded and affected reuse re-evaluated | The reference manifest compared, and the re-evaluation recorded | Reuse/provenance auditor |
| C8 Dependencies | Every dependency records the requirement it serves and its reason, and is pinned exactly; every row's `Decision` is `adopt`, `replace` or `exclude`, with an exclusion's reason in `Reason`; a declared external dependency records where its interface is reproduced; every selection criterion the table carries — license, maintenance, activity, security, standardness, cost and footprint — is weighed and its cell recorded, not left at a default; no failing dependency retained | The dependency table, every criteria cell and every `Decision` value included | Reuse/provenance auditor |
| C9 Evidence index | Every evidence claim points at a requirement or run-material scope ID, a command or method, an output path, a revision and a timestamp; a pre-revision intake item carries the pre-revision identity `reference/artifact-formats.md` defines, and a parked-state claim is not an evidence item and is closed by P6 | The index, spot-checked against the files | Verifier |
| C10 No leftovers | Scratch, temp and generated debris removed before the pass runs and the removal recorded; the handoff artifacts and report retained; after the final pass, debris created after it removed by the orchestrator and C10 re-confirmed by a fresh verifier | The cleanup record and the pre-pass workspace listing report §17 defines (at an increment check the orchestrator's §17 listing, recorded with the build-complete removal outside any pass; at a gate pass the listing the C10 checker takes at its freeze, before its Prove and Check work, and records in its own `record.md`); in Phase 5, the workspace listing the fresh verifier takes after the post-final-pass removal, its re-confirmation of the recorded cleanup and that every file or entry added before that re-confirmation is a run-close record, and the removal recorded in report §17 | Verifier |
| C11 Truthful documentation | The artifact's docs and the report make no claim the evidence does not support — the capability declaration in §2 included — and the report accounts for every doc open question the frozen spec carries — in §5/the ruling ledger, §6 or §16; the full canonical definition is **C11 — truthful documentation — what closes it** below, and it governs here | The claims reviewed against the evidence index, the declaration's probe evidence and a `present` delegation row's recorded dispatch included, the report's mirror sections and §1's pre-close fields checked against the durable records behind them, §16's recorded gaps checked against the frozen spec, the ruling ledger and §6, the gate pass's §3 counts (its removed count against the ruling ledger's archived removal rows, each ruling checked for its quoted doc question, recorded answer, reason and every listed archived cell, as P1's spec-completeness rule's removal account defines), §4 matrix and §11 scan compared with their durable records, and every decision-queue `Status`, every requirement and coverage row's `Rank` and ledger `Requirement (restated)` cell, every requirement row's ledger and matrix `Unverifiable (proxy)` cells, every requirement row's `Evidence type`, every ledger rank reason and every ruling row's `Requirements` cell — as **C11 — truthful documentation — what closes it** below defines | Consistency reviewer |
| C12 Process compliance | Delegation present (an absent delegation is the delegation stop), all eight roles staffed with fresh, independent agents at the phases the role table names, the Build roles' delegations recorded in each increment's Build delegation record, and the plan, process and framework records kept as those rules require, as **C12 — process compliance — must reach** below defines | The delegation and goal logs, the increment records and Build delegation records, the pass records' freeze and window comparisons and between-pass account determination, the `skills=` and `constraints=` records, the findings file, the ledger's value sets and its header's work-branch commit list; the full close conditions are in **C12 — process compliance — must reach** below. | Fresh process checker outside the eight roles |

Each dimension has exactly one checker; the orchestrator checks none. C12 is
checked by a fresh process checker outside the eight roles, so the process audit
is not performed by a role it audits. C10's post-final-pass re-confirmation is
likewise C10's checker's — the fresh verifier Phase 5 staffs — and the
orchestrator records it in report §17 rather than performing it.

### Dimension details

#### C1 — self-contained — what closes it

**Executable artifact:** the build, test and run commands execute in a
disposable environment or copy where every supplied reference path is absent
or inaccessible, with the reference contents unmodified, and the build and test
commands must complete successfully — a non-zero or failed build or test result
fails C1, at an increment check and at the gate pass alike; the artifact's own
run or entry point is exercised there and captured with its command or method,
the revision and the timestamp; the isolation method is recorded; the route
includes the scan that no supplied reference path is referenced or read, with
the method recorded; the check fails if any supplied reference path is read.
**At an increment check** the executable route applies its build and test
commands and the reference-path scan against the increment's artifact, and a
reference read fails C1 there; only the artifact's own run or entry point is
added at the gate pass, where the artifact is complete, so a valid partial
increment is never failed for an entry point not yet built. **A library — a code
artifact with build and test commands but no executable entry point of its own —**
takes the executable route, and its run is a **load/import smoke**: the built
library is loaded or imported from its built output and a minimal public surface
is exercised, run in the disposable copy with every supplied reference path absent
or inaccessible and captured with its method, the revision and the timestamp. The
missing command-line or process entry point is never a P8 named constraint and
never makes the artifact no-code: a library is not the non-executable route, it
takes no P8 gap, and its build, tests, reference-path scan and load/import smoke
are required like any executable artifact's. At an increment check the same
reduction applies (build, tests and the reference-path scan), and the
load/import smoke completes the route at the gate pass, where the artifact is
complete. **Non-executable
artifact:** (i) the artifact's own static validation runs — its parse,
structure or lint check, including the scan that no supplied reference path is
referenced or read, with the method recorded — and (ii) the artifact is
exercised in its real host or harness; each runs with every supplied reference
path absent or inaccessible and is captured as evidence with its command or
method, the revision and the timestamp; the check fails if any supplied
reference path is read. **The exercise defined, by artifact kind.**
"Exercised in its real host or harness" is the artifact's own kind exercised
through the surface its spec declares, never a reading or static inspection of
its files. For a **skill**, it is installed or loaded into a harness that
invokes skills, invoked by its declared name on one representative task the
frozen spec states, and its invocation and outcome are captured with the harness
version and the invocation as the command or method, the revision and the
timestamp; a skill that loads but whose invocation fails fails the route. For a
**plugin**, it is installed or loaded into its real host, one representative
capability the spec declares is exercised through that host, and the invocation,
the host version and the captured output are the command or method, with the
revision and the timestamp. For **any other no-code artifact**, its documented
invocation in its real host — its declared command, entry or consumer — is
exercised and the captured output is the command or method, with the revision
and the timestamp. Where the artifact's kind has an install or registration
step, that step is part of the exercise and its result is captured. A parse, a
lint or a file-content review never substitutes for the exercise. Neither
route is ever recorded as "n/a" or "as
applicable", and neither is an exemption: every artifact takes its own kind's
route and the pass records the capture. A genuinely absent host or harness is
not an exemption either: the static validation is still run and captured, and
the missing exercise closes only under the P8 named-constraint route, with the
constraint, the evidence that it genuinely prevents the run and its decision
item; a constraint that does not prevent the exercise never substitutes for
it. **A harness that exists but cannot load the artifact is not a genuinely
absent host or harness.** Where the harness is present and the artifact cannot
be loaded — it is not yet installed, it is not yet valid, or its load or
invocation fails — the exercise is not made and C1 does not close: the run
installs or loads the artifact and exercises it, and a load or invocation
failure is a defect to fix in-run. It is never recorded as an absent host, never
earns the named-constraint route or the increment-check deferral, and never
makes the route "n/a". A harness that exists but is closed to installing or
loading the artifact's kind is that constraint
only where the pass records the evidenced access constraint that prevents
loading; an unevidenced claim that the artifact "cannot be loaded", or that the
harness "does not support this kind", is not a constraint. The named-constraint
route on this route otherwise requires the host or harness itself to be
genuinely absent or inaccessible, with the full P8 package. **At an increment check**, a genuinely absent host or harness under the P8
named-constraint route — with the constraint, the evidence that it genuinely
prevents the exercise and its run-material decision item — runs part (i) and the
reference-path scan and defers part (ii) to the gate pass, where P8's
named-constraint route closes the missing exercise with that same constraint,
evidence and decision item; C1 is green at that increment check on part (i), the
scan and the recorded deferral, and the increment can therefore close. The route
is available where the constraint was established at intake and, narrowly, where
a host or harness that was available at intake becomes genuinely absent later:
the late constraint is established with the same full P8 package and recorded by
the orchestrator outside any pass in the fix loop before the next freeze, from
the pass's own record: the named constraint and the evidence that it genuinely
prevents the exercise, with the run-material decision item the pass raised,
exactly as "Rulings and decision items" and P8 require; the pass that first
observed the absence is not green, and the increment check re-runs and then
takes the deferral. A bare late
assertion by a pass never establishes the constraint and never earns the
deferral: the pass records the absence and its evidence, and only the
outside-pass record with the full package does. The deferral is never available
where the host or harness exists, and a constraint that does not genuinely
prevent the exercise, or one whose evidence does not establish the absence,
fails C1 at the increment check. P8 itself remains a gate row. The
non-executable host/harness exercise may be the same captured run P8
records where that run also has every supplied reference path unavailable.

**The reference-path scan's scope.** On both routes the scan runs over the
artifact's own files — for a code artifact its executable, build and test files,
for a no-code artifact the Markdown or other content its static validation parses
— and over the paths the artifact resolves at build, static validation, test or
run time: its code and the configuration, fixture and capture commands that
participate in its build, tests or run. It is not a review of the frozen spec's
prose: a supplied spec document that lies inside `target=` is a read-only input
the run never edits, as
`SKILL.md` "Target declaration" makes it — a reference path its prose mentions is
not a reference use and is never a C1 failure, while the document stays inside the
artifact tree the freeze, the Manifest and the read-only rules cover, unchanged.
The scope is never an exemption for the artifact's own code: any build, test or
run that reads a supplied reference path still fails C1, and the scan's method and
the scope it applied are recorded.

#### C2 — family consistency — what closes it

The consistency reviewer's checklist, each line pass or deviation-with-ruling,
recorded in the consistency reviewer's own pass record (a declared pass output),
every durable checklist line assessed; the auditor copies it into the durable
checklist in `reuse.md` after each increment check and whenever a ruling recorded
in the fix loop changes a line's assessment (including a fix loop with no
increment check), outside any pass and before the next freeze. At a gate pass the
durable checklist's current assessment and the reviewer's own agree — the
artifact cannot have changed between the last increment check that updated the
durable cells and the gate freeze, and every ruling recorded since then has been
copied into the durable cells outside any pass — and a disagreement against the
current ruling ledger is a finding. **When no increment check has run** — a run
with no increments, every requirement parked at intake — the first assessment is
the consistency reviewer's gate-pass assessment in that pass's record, and the
durable cells are still `none (no pass yet)`; C2 therefore fails that first gate
pass, and the auditor copies the reviewer's assessment into the durable cells
outside the pass, in the fix loop before the next freeze (a record update, not a
build increment), under the same copy rule and evidenced by the reviewer's
record. The next gate pass compares the durable cells with the reviewer's own
assessment as usual. The reviewer's own assessment is still required at every
gate pass, and a stale `none (no pass yet)` is never accepted as an agreement: C2
is not weakened.

#### C5 — repo-ready — must reach

The repo-ready part of the artifact's recorded file scope exists and is
coherent at the artifact root (`target=`, or a file target's containing
directory) — the four repo-ready skeleton files `README.md`, `LICENSE`,
`.gitignore`, `.gitattributes`, plus, when third-party attribution requires one,
the separate attribution artifact file `NOTICE` (C3 is its independent check; it
is not a fifth skeleton file); no `git init`; no commits outside an existing repository. In an
existing repository: the work branch recorded in the ledger header with one
commit per task that lands a change on it, and no run task commit on another branch — the
intake-created repo-ready skeleton files land in the first task's commit or,
where the run created skeleton files and lands no task commit, in its one
skeleton commit (the
orchestrator's, made outside any pass in the pre-gate step `SKILL.md` Phase 4
defines) recorded in the
header's work-branch commit list — a run that created no skeleton file makes no
skeleton commit and the list records no run commit for one — and a separate
skeleton commit is never a
task commit; the approved resolution, where it was a commit, is the user's
baseline made on the base the run started from — the pre-existing branch, or the
base the branch-base resolution established where a supplied existing branch was
resolved first — before the run's work commits,
recorded as the starting revision, and is neither a task commit nor a run
commit on another branch; no history rewriting, nothing pushed; a repository that
still has no commit when its work branch is cut records `none (no commits)` as
its starting revision,
with the work branch as the repository's initial branch and the first run commit
as the root; the repository
root, the starting revision, the initial artifact tree state and, where it was
not clean, the inventoried pending changes beside it with the approved resolution
— the same inventory and resolution report §16's resume record carries, checked
for agreement — are recorded. In a non-repository target: no branch and no commits.
The ledger's target conflict inventory exists and every existing conflicting
file in the target has a row — for a file target, the target file itself is that
file when it exists and conflicts, and every existing
artifact-root skeleton file and every existing `NOTICE` file also has a row, as
`SKILL.md` "Target declaration" and Phase 0 define — or the inventory records
`none`; each row's `Disposition` is one of `keep`, `remove (doc-required)`,
`remove (approved)` or `replace (approved)`, and its `Approval / evidence`
cell carries what that disposition requires; the reuse inventory's
existing-artifact dispositions are one of `reuse` / `adapt` / `replace` /
`ignore` and agree with that inventory — an `adapt` row on an existing file
carries a `replace (approved)` row with its approval; where that file also has a
reuse-inventory judgment, a `replace (approved)` row
pairs only with `adapt` or `replace`, never with `reuse` or `ignore`, and a
`remove (approved)` row pairs only with `replace`, never with `reuse` or
`ignore`; a `keep` or `remove` row
carries no in-place `adapt`; a `remove (doc-required)` row's reuse judgment is
`replace`; and a doc-required content change with no
recorded approval is not acted on — and a disagreement, including a `replace
(approved)` row paired with `reuse` or `ignore` and a `remove (approved)` row
paired with `reuse` or `ignore`, fails this dimension.

#### C11 — truthful documentation — what closes it

The canonical C11 definition; the table row above points here, and every other
C11 statement in the skill binds to it.

**Must reach.** The artifact's docs and the report make no claim the evidence
does not support — including the capability declaration in §2, which has one
row per capability, whose every row carries its probe evidence and uses only
the declared result values (for the production row, its Phase 0 probe
observation, any recorded declaration amendment of the row with its
captured-run evidence, plus its P8 route as the canonical P8 rule defines — at a gate
pass the pass's own P8 record and captured evidence, and in Phase 5 also the
pointer to §8's run-close record; the captured run, or the named constraint
with the evidence that genuinely prevents it; for the delegation row, where its
result is `present`, the recorded successful dispatch — what was dispatched and
what it returned — in the same `Evidence` cell as the probe observation, so a
`present` row carrying only the probe observation fails this row; the frozen spec's content is
C6's, not audited here); and the report accounts for every doc open
question the frozen spec carries — in §5/the ruling ledger, a decision item in
§6, or a recorded gap in §16 — with every recorded gap carrying a
closure attempt that meets the canonical definition in
`reference/artifact-formats.md` (a placeholder is not a closure attempt), what
settling it would need — the value `SKILL.md` "Rulings and decision items" defines
for each gap kind — and its `open` / `settled` state, and §16
never emptied of one.

**What closes it.** The claims reviewed against the evidence index, including
the declaration's probe evidence and, for a `present` delegation row, its
recorded dispatch; the report's mirror sections (§3, §4, §5,
§6, §9, §10, §11, §12) checked against the durable records they reproduce;
§1's pre-close fields checked against the durable records behind them — the
run id, workspace path, target, intake verdict, started time, spec documents
with their SHA-256 and size and the selected file list, reference state, goal id
and the interruption and stop-resume records against the ledger header, and the
resolved declaration's fields against the record each carries (`target=`,
`spec=` and `branch=` in the header, `refs=` in the reference manifest,
`constraints=` in the Plan section's recorded markings, `skills=` in §15) —
with §1's close-time fields (goal final state, run state and finished time) left
to Phase 5 as run-close records and not part of this comparison;
§16's recorded gaps checked against the frozen spec, the ruling ledger and §6
— every doc open question the spec carries accounted for in §5/the ruling
ledger, §6 or §16; every recorded gap carrying a closure attempt
that meets the canonical definition in `reference/artifact-formats.md` (a
placeholder is not a closure attempt and fails C11) and its `open` / `settled`
state, what settling it would need — for a doc-question gap the answer that would
settle its question, for the recorded-absence gap what would make the absent
runner or check present and the evidence it would produce — every doc-question gap also the
question and why no requirement row would be added, removed or altered, and a
settled gap's settlement, the outcome and what changed; no doc open question
whose answer would add, remove or alter no requirement row appearing as a
decision-queue row or as a parked requirement; and §16 never emptied of a
recorded gap the run raised; at a gate pass, §3's counts checked against the
ledger's requirement table and, for the removed count, against the removal
rulings' archived rows in the ruling ledger, with each removal ruling required to
carry, in its `Rationale` cell, its quoted doc question, the recorded answer, the
reason and every archived cell P1's spec-completeness rule's removal account
lists, the archived row among them — a ruling missing any of them accounts for
no removed row and fails here as P1 fails it; §4's
matrix (or its recorded path) against `traceability.md`; §11 against the
security/privacy scanner's C4 capture it names, or against the recorded absence
§11 states where no C4 capture had been recorded when §11 was written — the
source rule `reference/report-template.md` §11 defines, so a §11 whose named
source is not an eligible C4 capture (a Build `SCAN-<n>` capture, or the
comparing pass's own C4 capture) and that states no such recorded absence fails
here; every ruling row's `ID`,
`Decision`, `Evidence`, `Rationale` and `Cost if wrong` cells are present and
non-empty — the ledger row and the §5 entry that reproduces it — and every
decision-queue item's `ID`, `Question`, `Options`, `Recommendation`,
`Cost if wrong` and `Why a real block` cells are present and non-empty — the
`decisions.md` row and the §6 entry that reproduces it; every decision-queue
`Status` is `open` or `answered`, and an `answered` item's `Answer used` and
`What changed` cells are present and non-empty — the `decisions.md` row and the
§6 entry that reproduces it, carrying the per-route values
`reference/artifact-formats.md` defines, with `Answer used` recording the
answer's external source and its provenance — that the answer is the user's
stated answer, and the answer as the user gave it, or, for the human-sign-off
item, that item's answer-time form or the later pointer re-recording — and never
an answer the run supplied, inferred
or self-accepted; a run-material item answered by acceptance records the user's
recorded acceptance, never the run's own, and one closed on the captured-run route
records that route's value — the declaration amendment and its captured run's
evidence-index entry — instead; an `answered` item whose `Answer used` carries
none of these — the recorded external answer and its provenance, the
human-sign-off item's answer-time form or later pointer re-recording, or the
captured-run route's value — fails here; every requirement row's ledger
`Requirement (restated)` cell is present, non-empty and restates the frozen
spec's obligation at that row's `Source` — the obligation itself, never a summary
of it and never a narrower or re-scoped behavior, or, for a row recorded for a
requirement-adding doc open question, the requirement the answer would add — and
every requirement row's ledger and matrix `Rank` is `core` or `detail`, with
every ledger requirement row carrying its rank reason, and every requirement
row's ledger `Evidence type`
cell is one of the six allowed evidence types `SKILL.md` "Requirements, evidence
and rank" defines — the set `reference/artifact-formats.md`'s requirement-table
section reproduces — or, for an unverifiable requirement, the evidence type of its
recorded proxy check as that section defines it, which is never closing evidence
and never exempts the row — never empty and never the marker `coverage` or `absence`,
and every requirement row's ledger and matrix `Evidence pointer` cell carries the
value its `State` defines — an `implemented` row's evidence path with its
evidence-index entry, a `parked` row's decision-item ID, a `pending` row's stated
`—` placeholder — and every requirement row's ledger and matrix `Rulings` cell
lists ruling IDs or carries the stated no-ruling placeholder `—`, every
requirement row's ledger and matrix `Unverifiable (proxy)` cell is empty unless
the requirement is unverifiable, where it carries the flag, the closest proxy and
the decision-item ID, whose claim P9 tests, and every ruling
row's `Requirements` cell present and naming requirement IDs or
`none (run-level)` for the LICENSE ruling (which also records the family
determination) or a run-level policy ruling; every coverage row's ledger and
matrix `Criterion` and `Rank` cell is `n/a (coverage row)`, its ledger
`Rank reason` cell is `n/a (coverage row)`, its ledger and matrix `Rulings`
cell is `n/a (coverage row)` or the shaping ruling IDs, its ledger
`Requirement (restated)` cell is present, non-empty and restates the frozen
spec's goal or non-goal at that row's `Source` — the statement itself, never a
summary of it — and its ledger and
matrix `Unverifiable (proxy)` cell is empty.

At an increment check the mirror comparison is scoped, and only there: each
mirror section is compared with the durable record it reproduces as that record
stood at the pass's freeze, and the matrix cells the pass itself wrote in its
Prove — the state and evidence pointer of a requirement it proved — are covered
by the named writer's outside-pass update, the requirement analyst's §4 update
before the next freeze, so a §4 the pass's own matrix write made stale is not a
C11 finding at that pass. Every other entry is compared in full, and the gate
pass keeps the total comparison with no carve-out; the durable record stays
authoritative.

#### C12 — process compliance — must reach

Delegation present — an absent delegation is the delegation stop, not a C12
exception — and all eight roles staffed across the run at the phases the role
table names, with fresh agents (a role whose phase has nothing to do records
that outcome; not all eight are re-staffed at each increment or pass; each
increment check's pass record names the roles not engaged on that increment
and why, and each gate pass's names the roles not engaged on the run and why
(the Build roles included in a run that staffed no Build increment); the
verifier's Phase 5 post-final-pass C10 re-confirmation is staffed
after the last audited pass and the orchestrator records it in report §17, so
no later pass audits that staffing); no agent holds two roles or carries one
across a phase, check or pass; intake staffed by the requirement analyst and
reuse/provenance auditor, not the orchestrator; the Phase 1 plan authored by a
fresh planner agent outside the eight roles and holding no other role; a
Plan-section amendment authored by a fresh on-demand planner outside any pass
and holding no other role; the C12 check performed by a fresh process checker
outside the eight roles; every independent role's delegation observed the context
isolation `reference/capabilities.md` defines, audited from the pass record's
**what each received** entries — or, for an independent role staffed in Build
(the independent test designer, and any other independent Build role), from the
row's **what each received** entry in the increment's Build delegation record,
the entry the row's `Scope` cell carries: each independent role received the
target, the change, the acceptance criteria and the frozen spec — plus, for the
requirement analyst, the references, the declaration and the record cells the
norm allows it, for the consistency reviewer, the consistency checklist's
`Dimension` and `Reference expectation` columns, and, for the fresh C12 process
checker, the ledger, report §15
and the pass records it audits — and no delegation gave any role the
implementer's notes, hunches, self-assessment, risk opinions or conversation
history, or prior pass results as context or as its own verification basis — the
only prior material a role handles being the durable record it audits and, for
the consistency reviewer alone, the `Dimension` and `Reference expectation`
columns of the consistency checklist in `reuse.md` (its assessment frame; not
evidence and never its own verification basis), and, for
the between-pass window comparison, the recorded path and SHA-256 of each
workspace and prior-run archive file, the observed hash and read-only state of
the closing record and the frozen revision the closing record names, observed as
the between-pass window rule requires — and
auditing or observing that material is not adopting it; a delegation record showing otherwise is a
process-compliance failure; the
independent security/privacy scanner scanned
every change (the implementer's per-task scan never counts); framework skills
invoked at the step that uses them when the framework capability is present —
when it is absent, the probe evidence and the recorded unavailability, never a
bare absence claim; a skip recorded as an explicit decision with its reason
**and carried as a process-compliance finding** — a recorded skip does not by
itself close this dimension (planning, execution, test-driven development,
code review); a pass-scoped invocation is recorded in that pass's own
`record.md` — its Prove's independent code review included — with the evidence
of the invocation, and a skip there is carried as a process-compliance finding
like any other; a framework skill whose step this run does not have is recorded
as `no step in this run` with the evidence that the step is
absent — neither a skip nor a process-compliance finding, and it never excuses
a step the run has; every `skills=` entry mapped to the step it serves and
invoked there the same way, or its skip recorded as an explicit decision with
its reason and carried as a process-compliance finding — a framework skill
whose step is absent is the no-step record above, not a skip, and a
non-framework `skills=` entry whose step is absent is that skip, never a no-step
record — so a named
entry is never ignored and never treated as invoked because it was named;
**the code-classification rule applied to the landed change-set** — every task
whose landed commit or change-set changes the artifact's executable source is
code-producing for the framework-skill mapping and for this dimension, whatever
the plan called it, so its recorded check is a failing-then-passing test the
independent test designer authored and the implementer made pass (the plan's
check path, the Task log's `Check command` and the pass's captured run), and its
increment took the mandatory runner — and a
`no step in this run` record for `test-driven-development` or code review is
valid only where no landed commit or change-set in the run changes executable
source, read from the Task log's task-commit lines and change-set records against
each task's recorded `Check command`, never from the plan's label alone;
every recorded `constraints=` limit carried into the Plan, marking the task or
check it bounds, if any, whether it bounds only the production
verification, or the run-level marking where it bounds neither, with every
production-bounding limit, at the gate pass, recorded
in the pass's own P8 record together with where it was applied (`SKILL.md` Phase
4), and every task-, check- and run-level limit marked in the Plan section from
which the orchestrator assembles §8 in Phase 5 (`reference/report-template.md`
§8 defines that assembly, a durable-record mirror and not a pass-time claim); with the goal capability
present, the goal armed **before any work started** — except where the primitive
holds a single goal still open for the prior run, in which case the prelude
arming refusal is recorded and the run arms its own goal at the new ledger's
open, immediately after the header has recorded the prior goal's close and
before the spec freeze and the rest of Phase 0, never before that recorded close
and never deferred to a later Phase 0 step — and, for a fresh run opened through
a prior run's recorded abandonment or supersession, the prior run's goal closed
`abandoned` / `superseded`, or in the primitive's nearest
non-success state with the limitation recorded and stated in the new ledger
header, and never left open — when it is absent, the
probe evidence and the report §1 record of the absence and fallback, never a
bare absence claim; durable tests authored or modified during the run by the
test designer — for a file target, the recorded embedded test region, as P10
defines — (a minimal runner that contains no assertion and no test case is
execution infrastructure, not a durable test); no increment descoped a doc
requirement; increments serial; the Build roles are staffed from fresh agents in
each increment and recorded in that increment's **Build delegation record**
(`reference/artifact-formats.md` defines it) — one row per Build role staffed (the
implementer, the independent test designer and any other Build role), with the
fields that record defines, with no agent holding two roles and none carrying a
role across an increment — so the implementer's and test designer's freshness is
audited from that record and each independent role staffed in Build has its
context isolation audited from its row's **what each received** entry; inside a
live streak, the closing clean pass's
`record.md` carries the window identity and the revision it froze and is
read-only from the moment it is frozen, with the read-only mechanism and the
state it applied recorded there; a pass that cannot enforce that read-only state
records the mechanism failure and the state it could apply as the named
mechanism constraint the between-pass window rule defines, is **not
clean**, and is never a counted clean pass — so inside a live streak the closing
clean pass always carries the enforced read-only state — and the run takes the
process-compliance stop the window rule names; the next pass's
freeze records the
matching window comparison, the matching same-revision comparison, the
observed hash of the closing record for audit and its observed state under that
route, which a counted window requires to be that recorded read-only state — a
window mismatch resetting the streak, and any revision mismatch during a live
streak taking the external-change stop instead of a second counted pass, except
the committed spec-document change the between-pass window rule classifies as the
mid-run spec-change stop (the
between-pass window rule and the streak rule below state both); every Prove
and Check command, and the intake test-runner probe, ran in a disposable copy
or with every output, cache, snapshot and temp path redirected outside the
artifact, so that the artifact tree is unchanged by the commands, with the
method recorded (a disposable copy made outside the artifact and the workspace
and discarded is not a pass write); no write during a pass beyond its declared
pass-scoped outputs as defined in the pass write scope above (the increment
check's state and evidence-pointer record included; the stop record written
after an abort, outside the pass, is not a pass write; a pre-ledger stop
record is written after the stop, outside any pass, and is not a pass write);
the findings file carries no unaccounted defect: an `open` entry is a defect
that survived every recorded closure attempt, with a closure attempt that meets
the canonical definition in `reference/artifact-formats.md` and satisfies that
definition's survived-every-attempt test, and a `closed` entry is a defect a
later fix increment closed, carrying that increment's recorded closing evidence;
each entry's `ID`, `Title`, `Reproduction` and `Recommendation` cells present and
non-empty, its `Current state` and `Severity`
from the defined value sets, and its `Requirements` cell naming requirement
IDs or `none (run-level)` — a defect fixed in-run before it was ever promoted is
not present, a promoted entry is never deleted and the file is never emptied of
one, a `closed` entry without its recorded closing evidence is not present, and
a parked requirement-level defect is carried by
its decision item, not by this file — and the ledger's task log carries only
the defined `Result` values, with only a `pass` line completing a task, and
every line's `At` cell is present and carries the timestamp the check ran, in
agreement with the evidence index entry for that check's captured output where
it is an indexed evidence item, the Task log's and the Increments table's
`Requirements` cells each name requirement IDs or `none (run-level)` and are
never blank, and
the Increments table carries only the defined `State` values, and the ledger
header's work-branch commit list records every task commit and, where the run
created skeleton files and landed no task commit, the run's one skeleton
commit: its task-commit entries agree with the Task log's task-commit
lines and the Increments table's `Revision` cells, and its one skeleton-commit
entry is the run-level skeleton commit — the C5 repo-ready and report §12
record — with no Task log line to agree with; a run that created no skeleton
file makes no skeleton commit, and its list records no run commit. At a pass the C12
checker audits that pass's own `record.md` delegation record, which is the
staffing record; report §15's rows for a pass are assembled from that pass's
record outside the pass — in Phase 5 for the two passes that complete the gate
and for any earlier gate pass's rows still missing, and at the first point its
streak is no longer live for any other gate pass's — so their absence from §15
at the pass itself is expected and is not a
C12 failure. The checker never requires
§15 to be written between the two counted passes. The fresh **requirement
analyst** staffed after each increment check, in the outside-pass step that brings
the ledger's requirement table in step with the matrix, is a run-level staffing
record kept in §15: the checker audits it there — the staffed check precedes the
record, so its absence at that check is expected and is not a C12 failure — and a
post-check ledger/matrix write that no §15 entry accounts for at the next pass is a
process-compliance failure, exactly as a Build role staffed without its Build
delegation record is; that staffing is neither a pass row nor assembled from a pass
record.

**What closes it.** The delegation and goal logs (including a fresh run's
recorded close of a prior run's goal where it was opened through that prior run's
abandonment or supersession), the ledger's increment records — each increment's
Build delegation record (`reference/artifact-formats.md` defines it), with a row
for every Build role staffed — the
ledger, the pass's own `record.md` delegation record (report §15 reproduces it;
§15's per-pass rows are assembled from the pass record outside the pass — the
two passes that complete the gate and any earlier gate pass's still-missing rows
in Phase 5, and any other gate pass's at the first point its streak is no longer
live — and their absence at the pass is not a
failure), its **what each received** entries — and, for an independent role
staffed in Build, its **what each received** entry in the increment's Build
delegation record — audited against the context
isolation above (a delegation record showing a withheld category, or a receipt
outside the set that condition allows, is a C12 process-compliance failure), the
pass records — including the recorded freeze comparisons (the
run-accounted frozen-revision comparison made at every freeze, the recorded
spec-document hash comparison, the
`HEAD`-equals-frozen-commit comparison, the work-branch identity comparison and
the clean-status check) and their pre-verdict repetition, which every pass takes,
the recorded window identity, revision and hash comparisons and the observed
state of the closing record (which a counted window requires to be the recorded
read-only state; a pass that could not apply it recorded the mechanism failure,
the state it could apply and the process-compliance stop the run took, and is
never a counted clean pass) and the between-pass account determination — the
resolved declaration's `skills=` entries with their invocation, recorded-skip or
`no step in this run` records, each pass's own recorded skills invocations (its
independent code review included) audited from that pass's `record.md`, the Plan
section's constraint markings and the
production-bounding limits' recorded application in the pass's own P8 record, the
findings file, the ledger header's work-branch commit list audited against the
Task log's task-commit lines and the Increments table's `Revision` cells (where
the run created skeleton files and landed no task commit, its one
skeleton-commit entry is the run-level skeleton commit C5 and §12 record, with
no task line; a run that created no skeleton file makes no skeleton commit, and
its list records no run commit), the
post-increment-check requirement analyst's run-level §15 staffing record, and the
security/privacy scanner's per-change scans, audited from
their report §7 run-level entries and the captures under
`evidence/<increment>-build/` — the implementer's per-task scan is never that
record; a human sign-off a requirement closes on is audited from its capture
under `evidence/<increment>-build/` and its report §7 non-pass entry, which the
orchestrator records outside any pass when the sign-off is captured.

Check rules:

- The increment check runs every dimension over the artifact as it stands and
  over the workspace and run state that dimension concerns as it stands at that
  point (C9, C10, C11 and C12 included). The gate pass runs them over the
  artifact **and** the complete run materials: ledger, matrix, reuse inventory,
  decision queue, findings, report.
- **Increment-check clean.** An increment check is `clean` only when every
  in-scope Prove row holds — over the increment's claimed requirements plus the
  accumulated proven set, and over the union the Prove rules state where one
  re-run serves a fix increment's check too (P8 is not in scope) — every C1–C12
  dimension is green
  under the increment-check route (C1's executable-route reduction and its
  absent-host deferral included), every in-scope requirement is terminal —
  implemented with evidence, or parked with its decision item — and the pass
  raised no decision item and no new finding. The gate pass keeps its own clean
  verdict under "Clean, then clean again".
- A pass's own declared evidence-index entries are part of the evidence index the
  pass is assessed against: they are its declared outputs, written during the
  pass, and they are assessed in the same pass, not treated as a pre-pass gap.
- C1 is checked over the supplied `refs=` paths, on the route the artifact's own
  kind takes — the executable route (a library's run is the load/import smoke) or
  the non-executable route — and neither route is omitted, recorded as "n/a" or
  exempted; the route, its captures, the increment-check reductions and the one
  absent-host deferral are **C1 — self-contained — what closes it** above, and are
  not restated here. The reference-path scan runs at every increment check and
  gate pass because it reads the artifact's own files and does not depend on the
  artifact's own run or entry point being built, and the executable route's
  increment-check reduction is specific to that entry point: the scan and the
  non-executable route's static validation are independent of it, so they are
  required at every increment check and are never deferred to the gate pass;
  where the host or harness is available, the non-executable route runs both of
  its parts at every increment check, and only a genuinely absent host defers the
  exercise. **P8 is not evaluated at an increment check.** A `refs=` path inside the artifact's recorded
  scope is the invalid declaration "Reference forms" in `SKILL.md` defines and
  never reaches a pass; C1 is never relaxed for it. A dependency installed from
  a library's
  published package is not a reference path; it is judged by the dependency
  rules, not by C1.
- C2's family is the one defined in `SKILL.md` "References versus dependencies":
  the supplied references that share the artifact's kind or lineage, or "no
  family". The consistency checklist records which references were treated as the
  family.
- The value sets `reference/artifact-formats.md` defines are closed and checked
  where the table is read: an empty or other target-conflict `Disposition`
  (`keep` / `remove (doc-required)` / `remove (approved)` / `replace
  (approved)`), or an `Approval / evidence` cell missing what its disposition
  requires, fails C5; an empty or other reuse-inventory `Kind` (`substance` /
  `form`) or reference-candidate `Disposition` (`copy` / `adapt` / `imitate` /
  `ignore`), or an existing-artifact disposition that is other than `reuse` /
  `adapt` / `replace` / `ignore` or disagrees with the target conflict inventory,
  fails C3 for the reference-candidate columns and C5 for the existing-artifact
  columns; an empty or other `Decision` fails C8; an empty or other `Result`, or
  an empty `At`, in
  the Task log, `Current state` (`open` / `closed`) or `Severity` in the findings
  file, an empty `ID`, `Title`, `Reproduction` or `Recommendation` cell in the
  findings file, an empty `Requirements` cell in the findings file, an `open`
  finding whose
  `Closed by` cell is not `n/a (open — no closing fix)`, a `closed` finding whose
  `Closed by` cell is empty or carries that open-entry value, or an empty or other
  `State` in
  the Increments table, fails C12; an empty `ID` cell in a ruling row or a
  decision-queue item, or an empty or other `Status` in the decision queue, fails
  C11; an empty or other `Rank` (`core` / `detail`) on a requirement
  row, or a requirement row's rank without its reason, fails C11; an empty or
  other `Evidence type` on a requirement row — not one of the six allowed
  evidence types `SKILL.md` "Requirements, evidence and rank" defines (for an
  unverifiable row, not the evidence type of its recorded proxy check,
  `reference/artifact-formats.md`), and never
  the markers `coverage` / `absence` — fails C11; a `pending` requirement row's
  `Evidence pointer` cell (ledger and matrix) other than the stated `—`
  placeholder, or a requirement row's `Rulings` cell (ledger and matrix) that is
  neither ruling IDs nor the stated no-ruling placeholder `—`, fails C11; a coverage
  row's `Criterion`, `Rank` or `Rank reason` other than `n/a (coverage row)`, or
  a coverage row's `Rulings` cell neither `n/a (coverage row)` nor ruling IDs, or
  a coverage row's `Unverifiable (proxy)` cell that is not empty,
  fails C11; and an empty or
  other evidence-type marker on a goal or non-goal row — the ledger's `Evidence
  type` cell, or the matrix's marker part compared with it — fails P7.
- **The freeze-comparison set.** The artifact-revision comparison set every
  freeze, every expiry
  check and every pass's
  pre-verdict repetition take, and the set the expiry, freeze-failure and
  repetition rules below use: in a version-controlled target, the checked-out
  `HEAD` against the frozen commit, the checked-out branch identity against the
  recorded work branch (with no detached `HEAD`), and the artifact scope's clean
  status, untracked files included; in a target without version control, every
  path in the Manifest map against the artifact tree and the recomputed manifest
  identifier. Each comparison's result is recorded in the attempt's own
  `record.md`, as the pass record `reference/artifact-formats.md` defines. The set
  never includes the ledger-header-recorded spec-document hash comparison; that
  comparison is separate, and the same freeze and pre-verdict repetition steps
  take it, as the freeze-failure and pre-verdict repetition rules below define.
- **Every change to the artifact tree — documentation included — ends the
  attempt**, and who wrote it decides the outcome: a change the run's own command
  or a leaked background process wrote expires the attempt (`expired — no
  verdict`), while a change the run did not make is the external-change stop
  (`aborted by stop — no verdict`, with its stop record) and the pass does not
  continue against a tree
  the frozen revision no longer describes. The
  change is detected by re-taking the freeze-comparison set above; those
  comparisons are part of the pass's evidence. An expired pass
  records `expired — no verdict` in its own `record.md` under its own identity —
  its run-global pass number at the gate pass, its `<increment>-<attempt>` at an
  increment check; it is never counted as a result, and its partial output is
  not a result and is never evidence for a claim. The
  comparison that detected the change — or, for a freeze failure, the failed
  freeze comparison — is recorded as the expiry record. At the
  gate the expired attempt resets the streak to 0, keeps its pass number, and is
  carried in the gate record; at an increment check there is no gate pass number
  and no counted window, so nothing is carried in the gate record and no streak
  is reset — the
  attempt is recorded as expired in its own record, the increment stays not
  closed, and the whole increment check re-runs with fresh agents under a new
  `<increment>-<attempt>`. An expired increment-check attempt never closes an
  increment. A change
  written by the
  run itself — a command that wrote into the tree, a leaked background process —
  is a run defect fixed in the fix loop before the gate reruns, with the affected
  evidence re-captured; a change the run did not make — whether or not the user
  authorized it — is outside the run's authority, is the external-change stop,
  and the pass does not continue against a tree the frozen revision no longer
  describes. A change to the
  frozen spec set is not a pass expiry: it is the mid-run spec-change stop — the
  run stops and asks, does not continue while a recorded spec document differs
  from its frozen SHA-256, and a
  resumed run with a new spec is a fresh run. **That is the controlling
  classification where the changed document also lies inside the artifact tree**:
  a supplied spec document inside `target=`'s scope is a read-only input
  (`SKILL.md` "Target declaration"), so a change to it is the spec-change stop C6
  governs, never the external-change stop above, and the route recorded is the
  spec-change stop's, not the external-change stop's.
- A freeze that cannot establish the pass's revision — any comparison in the
  freeze-comparison set above failing at the freeze's first act — is a **freeze
  failure**, not a change detected later in the pass, and takes the expiry
  outcome: the failed comparison is recorded in the attempt's own `record.md`
  under its own identity, with `none (freeze failure — no revision established)`
  in the record's revision or manifest identifier field, no Prove or Check runs,
  nothing from the attempt is a
  result or evidence, and the attempt is never counted. At the gate it keeps its
  pass number, resets the streak to 0, and the next attempt takes the next pass
  number; an increment check has no pass number
  and no streak, and the whole increment check re-runs under a new
  `<increment>-<attempt>`. The run re-establishes the recorded checkout and clean
  state outside any pass before the next attempt — the recorded work branch
  checked out, and a difference resolved as the run's own incomplete work in the
  fix loop — and a revision or tree change the run cannot account for is the
  external-change stop, never a silent reset. **One narrow exception to that
  outcome:** where the failing comparison is the clean-status check or the
  Manifest-map check and it fails for no other cause than supplied spec
  documents that lie inside the artifact scope — every implicated path is one of
  the ledger header's recorded spec-document paths, and each implicated
  document's state (its present content or its absence from the tree) no longer
  matches the header's recorded SHA-256 for its path — the change is the
  **mid-run spec-change stop** C6 governs, not a freeze failure and not an
  expiry: the failed comparison and the header-recorded paths and hashes are
  recorded in the stop record as the stop condition and its cause, the attempt
  is aborted by that stop under the pass write scope (`aborted by stop — no
  verdict`), it is never counted and takes no verdict, and the stop's record and
  route govern — the run stops and asks and does not continue while a recorded
  spec document differs from its frozen SHA-256, and a resumed run with a new
  spec is a fresh run. Any other
  freeze-comparison-set mismatch, or a failing clean-status or Manifest-map
  comparison with any
  additional cause, is the freeze failure above. **The freeze also recomputes
  every ledger-header-recorded spec document's SHA-256**, after it takes the
  revision and before any Prove or Check work. A recorded document that no longer
  matches its recorded hash — or is absent where the ledger header records it —
  is the **mid-run spec-change stop**, never a freeze failure and never an
  expiry, where the spec-document change is the only change the freeze detects:
  the header-recorded paths, their frozen hashes and the mismatch are recorded
  as the stop's cause, the attempt is aborted by that stop under the pass write
  scope (`aborted by stop — no verdict`), it is never counted and takes no
  verdict, and the stop's record and route govern. Where a freeze-comparison-set
  comparison also fails for a cause other than those documents, that comparison's
  freeze-failure outcome governs instead, and the spec-document mismatch is
  recorded as an additional cause. The comparison and its result
  are recorded in the attempt's own `record.md`; the comparison is separate from
  the freeze-comparison set above and is taken at every freeze, the first gate
  freeze and every increment check included. **The same spec-change
  classification governs the run-accounted determination and the between-pass
  revision comparison:** where the frozen commit is none of the commits the
  run-accounted determination accepts, or differs from the revision the prior
  counted clean pass recorded, and the difference between the frozen commit and
  the latest revision the run's own records account for consists only of paths
  that are the ledger header's recorded spec-document paths — with at least one of
  those documents' state at the frozen commit (its present content or its
  absence from the tree) no longer matching the header's
  recorded SHA-256 for its path — it is the **mid-run spec-change stop**, never
  the external-change stop: the pass is not counted and takes no verdict, and
  that difference, the header-recorded paths and hashes and the account
  determination are recorded as the stop's cause. A difference that names any
  other path is the external-change stop.
- **Every pass repeats the freeze comparisons and recomputes the recorded
  spec-document hashes before its verdict**, the gate pass
  and the increment check alike: it re-takes the freeze-comparison set above, so
  in a version-controlled target the checked-out `HEAD` still equals the frozen
  commit, the checked-out branch identity still equals the recorded work branch
  with no detached `HEAD`, and the artifact scope
  is still clean, untracked files included; in a target without version control
  the recomputed Manifest map and identifier still match. The repeated
  comparisons — the `HEAD`-equals-frozen-commit comparison, the work-branch
  identity comparison, the clean-status check and the recorded spec-document
  hash comparison — are recorded in the pass's own
  `record.md`; the freeze-comparison-set comparisons are the same method and take
  the same outcome as the gate pass's, and a mismatch in them **ends the attempt**
  with the writer-based outcome the
  expiry rule above states — a change the run's own command or a leaked background
  process wrote expires it (`expired — no verdict`: at the gate the attempt keeps
  its pass number and resets the streak; at an increment check the increment stays
  not closed and the whole increment check re-runs under a new
  `<increment>-<attempt>`), while a change the run did not make is the
  external-change stop (`aborted by stop — no verdict`, with its stop record),
  never an expiry. **The same narrow exception applies to that repetition:**
  where the failing comparison is the clean-status check or the Manifest-map
  check and it fails for no other cause than the one the freeze-failure rule's
  exception above describes, the change is the **mid-run spec-change stop**,
  never the external-change stop and never an expiry: the attempt is aborted by
  that stop, never counted and takes no verdict, and the stop's record and route
  govern. Any other freeze-comparison-set repeated mismatch keeps the
  writer-based outcome above. **The repetition also recomputes
  every ledger-header-recorded spec document's SHA-256**, separately from the
  freeze-comparison set, and records the comparison and its result in the pass's
  own `record.md`. A recorded document that no longer matches its recorded hash —
  or is absent where the ledger header records it — is the **mid-run
  spec-change stop**, never an expiry and never the external-change stop, where
  the spec-document change is the only change the repetition detects: the
  header-recorded paths, their frozen hashes and the mismatch are recorded as the
  stop's cause, the attempt is aborted by that stop (`aborted by stop — no
  verdict`), it is never counted and takes no verdict, and the stop's record and
  route govern. Where a freeze-comparison-set comparison also fails for a cause
  other than those documents, the writer-based outcome above governs instead, and
  the spec-document mismatch is recorded as an additional cause. A pass that ends
  without that repetition — this recomputation included — is not clean.
- **A freeze also establishes that its frozen revision is run-accounted from the
  run's own records**, not only a freeze that has a prior counted clean pass to
  compare with. In a version-controlled target the frozen commit is run-accounted
  only when it is the header's recorded starting revision with the header's
  work-branch commit list recording no run commit, the run's one skeleton commit
  where the run created skeleton files and landed no task commit, or the last
  commit the header's work-branch
  commit list records with the Task log line that landed it. A frozen commit that
  is none of these takes the **external-change stop**, not a freeze failure —
  **except** the committed spec-document change the freeze-failure rule's
  exception classifies as the mid-run spec-change stop, which takes that stop
  instead — and on that external-change route the pass
  is not counted and takes no verdict, no Prove or Check runs against it, and the
  run stops and asks before any further work, with the comparison, the frozen
  commit and the account determination recorded as the stop's cause. **The
  between-pass revision comparison governs, and the run-accounted acceptance never
  overrides it:** inside a live counted streak, a frozen
  revision that differs from the revision the prior counted clean pass recorded
  is a between-pass revision change and takes the external-change stop's
  between-pass limb `SKILL.md` "Stop conditions" defines, whichever writer
  produced the change — never the reset branch, even where the account
  determination above accepts the frozen commit. In a target
  without version control the Manifest-map recomputation at the freeze is that
  account check, and a mismatch is the freeze failure above — except the
  header-recorded spec-document mismatch the freeze-failure rule's exception
  classifies as the mid-run spec-change stop. The external-change stop's cause is
  resolved only by restoring the artifact to a run-accounted revision — the tree
  again describing a revision or manifest the run's own records account for — or
  by the explicit recorded abandonment or supersession of the stopped run
  followed by a fresh run; no route accepts the external revision in-run. The
  comparison and
  its result are recorded in the attempt's own `record.md`.
- A result names the revision or manifest identifier it saw — at an increment
  check, the frozen revision the check's first act took. A pass with no named
  revision covers nothing.
- A process-compliance failure is a finding like any other, and a not-clean
  verdict. It is repaired by re-performing the step with fresh agents where the
  fact it records can still be changed — re-scan, re-staff, re-author the test. A
  fact that can no longer be changed is not repaired by a fix increment: the
  process deviation is recorded, the pass is not green (not clean at the gate),
  the failure is neither
  passed nor parked, and the run stops and asks. A recorded framework-skill skip
  is such a failure: it stays a process-compliance finding until the skill is
  invoked at a re-performed step; where the step can no longer be re-performed,
  the deviation is recorded and the run stops and asks. That stop's route is the
  explicit recorded abandonment or the user's changed-spec supersession, each
  followed by a fresh run, as `SKILL.md` "Stop conditions" defines: the fact
  cannot become true, so no same-run resume exists — the stopped run is never
  resumed as the same run — and the stop record states that.
- A Check that depends on a ruling the run has not recorded — a family deviation
  C2 needs, for example — makes the pass not green (not clean at the gate): the
  requirement analyst records the ruling in the fix loop before the next freeze,
  and the pass reruns. At a gate pass the streak resets; at an increment check
  there is no streak yet, so the increment check alone reruns. The pass itself
  never writes a ruling.

## Clean, then clean again

The gate wants two consecutive clean passes over the same revision. The first
proves the work; the second proves the evidence is stable — same revision, fresh
traversal, no flakiness hidden behind a passing exit code, no stale output.

The **streak** counts consecutive clean gate passes over the same revision (or
manifest identifier): a clean pass makes it one more than before, a not-clean or
expired pass, a gate attempt aborted by a stop or by an interruption, or any
resetting write sets it to 0, and two consecutive clean gate
passes over the same revision — a streak of 2 — complete the gate. **The abort
void and a reset are different zeroing mechanisms, and a rule naming one never
decides the other.** The **abort void** is the pass write scope's rule above:
when a stop or an interruption aborts an attempt while its pass is open, no
partial output counts and the streak is 0; it applies to every stop taken while a
pass is open, the freeze-time external-change and mid-run spec-change stops
included. A
**reset** is a between-pass write's, a comparison's or a pass's own outcome: the
window write's
reset, the resume record's, a not-clean or expired pass's, and — as a subcase of
the window write's reset with no distinct trigger or effect of its own — the
**run-accounted reset branch**, which is the window write's reset where the
between-pass write is a run-accounted record. **Where a rule says a stop's
operative outcome is "never a reset",
it denies those reset branches and never the abort void** — such a stop still
leaves the streak 0, and its resume, where the stop has one, needs two new clean
passes. A clean pass
whose frozen revision differs from the one the prior clean pass in the streak
recorded is a between-pass revision change observed at the freeze, and **its
operative outcome is the external-change stop `SKILL.md` "Stop conditions"
defines — its between-pass limb — never a reset** (it stands
even where the identity comparison also mismatches) — **except** the committed
spec-document change the freeze-failure rule's exception classifies as the
mid-run spec-change stop, which takes that stop instead; either way the pass is
not counted, takes no verdict, and the run stops and asks before any further
work — and, because that stop aborts the attempt while its pass is open, the
abort void sets the streak to 0, so "never a reset" denies only the reset
branches above. **The run-accounted reset branch is the window write's reset as it applies to a
run-accounted record written between the passes: it has no trigger or effect
distinct from that reset, and it belongs to a recorded between-pass write, never
to the observed revision change.** The observed revision change is never
run-accounted as a counted baseline inside a live counted window — such a change
could only have arisen from a write between the passes, which the window rule
below prohibits — so it never takes the reset branch and that pass is never
counted. Inside a live counted window no run-accounted between-pass record can be
written, so the run-accounted reset never applies there either — it can never be
used to keep the current pass inside the live streak; if such a write is
recorded, it is the window rule's reset that applies, and that pass is at most the
first clean pass after the reset and never the second counted pass, and **the
run-accounted reset never licenses a write between passes**. The first clean pass after a reset makes the streak 1; it
is never 1 before that pass runs. The window rule below states the comparison and
its record.

**Between-pass window.** The counted window exists only inside a live streak. A
clean pass's declared outputs, evidence and its own verification result are
written and frozen as the final act of that pass; the orchestrator's gate verdict
is a separate run-level record written at run close, never between the passes;
the counted window begins when those outputs are frozen and ends
at the next pass's freeze, whose first act is that pass's output declaration, and
it contains no writes. A pass's own declared outputs and its declaration at the
freeze are part of that pass, not between passes. Any write outside that declared
set between the two counted passes to the ledger, the matrix, a claim or result, a
record, or an undeclared workspace file resets the streak. A between-pass change
to the artifact is not the window write's reset above; the comparison that detects
it, and the attempt's recorded result, follow the change's kind. **A change to the
frozen revision — in a version-controlled target, a committed change moving the
revision the artifact tree describes —** is detected by the between-pass revision
comparison this rule states below, at the next counted pass's freeze: its
operative outcome is the external-change stop's between-pass limb, never the
run-accounted reset branch and never an expiry; the attempt is not counted and
takes no verdict,
it keeps the pass number it used and is carried in the gate record as
`aborted by stop — no verdict`, and its stop
record — the stop condition and its cause, the between-pass comparison, both
revisions and the account determination — is written immediately after the abort,
outside the pass. **A between-pass change to the working tree alone — in a
version-controlled target, an uncommitted change with the revision unmoved —**
leaves the between-pass revision comparison matching there and fails the
freeze-comparison set's clean-status comparison — in a target without version
control, its Manifest-map comparison — at the next
freeze's first act: it is that freeze's **freeze failure**, and the attempt's
recorded result is the expiry record the freeze rule above states — `expired — no
verdict` under the attempt's own identity, `none (freeze failure — no revision
established)` in the record's revision or manifest identifier field, the failed
clean-status comparison recorded as the expiry record, the streak reset and the
pass number kept at the gate, and the whole check re-run under a new
`<increment>-<attempt>` at an increment check — never the external-change stop
directly and never the window write's reset. The run's re-establishment step then
resolves the difference as the run's own incomplete work in the fix loop, or, for
a tree change it cannot account for, takes the external-change stop with its stop
record, exactly as the freeze rule above states: an external writer's
between-pass working-tree edit is recorded as that expired attempt followed by
that stop, and a run writer's as that expired attempt followed by the fix loop.
The freeze rule's narrow exception is unchanged: where the clean-status or
Manifest-map mismatch's only cause is a ledger-header-recorded spec document's
state, the mid-run spec-change stop governs instead. Where a between-pass change
both moves the revision and leaves the tree dirty, the freeze-comparison set
fails at the freeze's first act and the freeze failure governs; the
re-establishment then resolves the difference as above. A change made during a
pass, not between the passes, takes the artifact-tree-change rule's writer-based
outcome above, not this rule's. A between-pass change to the frozen spec is no
resetting write either:
C6's recorded-hash comparison and the next freeze's clean-status or between-pass
revision comparison detect it, the freeze-failure rule's exception classifies it
as the mid-run spec-change stop, and it is never a pass expiry and never a
reset — that stop aborts the attempt while its pass is open, so the abort void
sets the streak to 0.
The window identity cannot enforce these outcomes for the artifact: the identity
covers the workspace's regular files, and the artifact lies outside the workspace
by design, so the clean-status and revision comparisons, not the identity, are
what detect an artifact change. **A supplied spec is a read-only input, and
nothing keeps it out of the workspace:** `spec=` places no placement rule on a
supplied document, so this rule does not assume the spec lies outside the
workspace; where one lies inside it the identity covers it, the umbrella above
unchanged, and a between-pass change to a ledger-header-recorded spec document is
still never a reset — the identity comparison records the mismatch, and where
that document's state is the mismatch's only cause it is no resetting write: the
mid-run spec-change stop governs, and, because that stop aborts the attempt
while its pass is open, the abort void sets the streak to 0 — exactly as the
revision comparison's committed
spec-document change takes that stop. A resume
that records the ledger marker or the §1 resume record between the two counted
passes is such a write: it resets the streak to 0, and the run needs two new clean
passes. A pre-ledger stop's resume is never in a counted window: no pass exists and
no streak is live; a started-pre-freeze resume is the same, since no spec was
frozen and no pass can have run. A not-clean or expired pass resets the streak to 0
regardless; a not-clean pass's fix increments are written before the next freeze,
are permitted and recorded, and lie outside any counted window. The second pass
re-runs everything rather than reusing the first pass's results.

The window is **checked, not attested**. The **closing clean pass** records,
inside its own `record.md` and as part of its frozen declared outputs, the
**window identity**:
the recorded path and SHA-256 of **every regular file in the workspace** — that umbrella
is controlling and the list that follows is illustrative, so no item in it
narrows the set: the six fixed files (`ledger.md`, `traceability.md`, `reuse.md`,
`decisions.md`, `findings.md`, `report.md`), every captured evidence file,
**every pass record other than the two bookend passes' own `record.md` files** —
an increment check's `record.md` and an aborted attempt's partial record are
regular workspace files and are included — and any stray file — and the
recorded path and SHA-256 of every file of the recorded prior-run archive, **wherever that
archive lies** — inside this workspace, or at the archive path the new ledger
header records when the prior run's workspace was the other
working-directory-keyed candidate. Two enumerations build the identity, in a
fixed order: the workspace tree first, then the recorded prior-run archive tree.
Each enumeration contributes exactly one row for each file it covers, so a file
reached by both enumerations contributes two rows — one taken from the workspace
tree, one taken from the archive tree — and both rows are recorded; an archived
file inside the workspace is therefore covered by the workspace enumeration as
well as by the archive enumeration, and a file in an archive outside the
workspace is covered by the archive enumeration. The identity also carries the
identifier computed from those rows the way the Manifest identifier is computed
(`reference/artifact-formats.md`), with each row's recorded path built as its
root tag, `/`, and its tree-root-relative path — the root tag `workspace` for
a row taken from the workspace tree, or `archive` for a row taken from the
recorded prior-run archive tree, so an identity row's recorded path reads
`workspace/` or `archive/` followed by the tree-root-relative path, as in
`workspace/ledger.md` or `archive/ledger.md`; the tree-root-relative path uses the
Manifest's form (`/` as the separator, no leading `./` and no `.` or `..`
segment) relative to the recorded root of the tree the row is taken from — the
workspace root, or the archive root the ledger header records. The Manifest
section's own artifact root and its path-only sort apply to the Manifest only.
The rows are sorted by the UTF-8 bytes of the recorded root-tagged path and then
by the lowercase hex SHA-256, a total order over the identity's rows, and the
identifier is computed over these recorded strings verbatim in that order, so two
fresh teams compute the same identifier from the same records. Within the pass's
final act the identity is computed after every other declared output of that pass
is written — its captured evidence, its report §7 evidence-index entries and the
rest of its record content, its own verification result included — and before its
own `record.md` is sealed; sealing remains the last step of the final act. The
exclusion is deliberate, minimal and
stated: only the two bookend passes' own `record.md` files are excluded — each
pass cannot carry its own record's hash in the identity it computes, and the two
identities must have identical membership, so both bookend records are omitted
from both enumerations; the closing record is excluded although the comparing
pass can hash it and observes it for the window check. The prior-run `archive/` and its
files are **never excluded**: they are regular files of the recorded archive, so
the identity covers them wherever the prior run's workspace lies, and a write to
an archived file between the passes is a
between-pass window write like any other; the archive is retained, not scratch,
and its retention never removes it from the window's coverage. **The closing
clean pass is the first of the two counted passes — the pass whose `record.md`
opens the counted window — never the comparing pass that reads that record.** The
closing record is therefore **read-only from the moment it is frozen**, and that state
is a recorded mechanism, not an assertion: the closing clean pass records in that
`record.md` the mechanism and the state it applies to the record — the write
permission bits to be cleared for owner, group and others and, where the platform
exposes an immutable attribute, that attribute to be set — and then, as the last
step of its final act and after its own verification result is written, sets the
record to that read-only state. The mechanism and the applied state are therefore in the record
before it is sealed. A write to the closing record between the passes is a
prohibited between-pass write, not a pass output, and it resets the streak like
any other.

Where the platform or filesystem cannot make that state hold, the pass records
the **mechanism failure** instead of a read-only state: the failed operation and
the evidence of the platform's state, in its own `record.md`, as a named
constraint on the window mechanism, together with the state it could actually
apply. It never records the read-only state as applied when it was not, and the
mechanism failure is never an exemption from the identity or the revision
comparison. **A pass that records the mechanism failure is not clean**: the
between-pass window it would open cannot be verified — the closing record's
read-only state was never applied, so any later observation of it proves nothing
about its content — and the pass records `not clean`, with the mechanism failure
as the
named mechanism constraint, and the run stops and asks under the
process-compliance stop `SKILL.md` "Stop conditions" defines, because an
unenforceable window mechanism is a fact no
fix increment can make enforceable, and the pass's `not clean` result is recorded
before the run stops — it is a verdict, not an aborted attempt. **The second counted clean pass therefore
always rests on a verified between-pass window**: there is no "clean with an
unverified window", and
the gate is never recorded as complete on one. A platform whose window mechanism
cannot be enforced can therefore never supply the counted pass. The comparing
pass records in its own `record.md` the observed hash of the closing record it
read — recorded for audit, not compared with an expected value, as the
identity's exclusion above states — and the strongest observation available of
that record: its observed state, which a counted window requires to be the
read-only state the closing clean pass recorded. An observed state that is not
that recorded read-only state is a
between-pass window write: the comparison is recorded as a window mismatch, the
streak resets to 0, and the pass is at most the first clean pass after the reset,
exactly as a changed, added or removed identity path is. The observed state is
the strongest state check the window has, never proof that nothing was written: a
write that edits the closing record and then restores the read-only state leaves
the observed state equal to the recorded one and is still a between-pass write
the observation does not catch — a C12 process-compliance failure, never a
licence for that write — and the recorded hash remains the audit trail, recorded
rather than compared. If no
observation of the closing record can be established — the record cannot be
read, or neither its state nor its hash can be taken — the comparing pass is
**not clean**: it records the failure and the run stops and asks under the
process-compliance stop, because the unobserved closing record is a fact no fix
increment can make observable; the gate is never
recorded as complete on an unverified window and an unverified read-only state
is never accepted. The named mechanism constraint is not the P8 production
constraint and raises no decision item; it is recorded in the
pass's own `record.md`, carried in report §13's window result, and audited by
C12. That
one file — the closing record — is the identity's stated limitation the
exclusion above defines, and the recorded hash is its audit trail rather than a
verified baseline; every other workspace file, the recorded archive files and
the revision comparison, stay covered, and the exclusion is never widened and
never used to drop the identity check. The closing clean pass
records in the same `record.md` the frozen revision it named — the frozen commit
in a version-controlled target, or the manifest identifier in a target without
version control. At the next counted
pass's freeze, before any Prove or Check work and inside its own `record.md`, the
fresh agents recompute the same set and compare it with the recorded identity,
make and record the closing record's observations the comparing-pass paragraph
above requires — its observed state and the hash read from it for audit — and record
the frozen revision of that freeze and compare it with the revision the closing
clean pass recorded. A
matching identity comparison, a closing record observed in that recorded
read-only state and a matching revision
comparison are the recorded
evidence that no between-pass change persisted — every identity path unchanged,
the closing record observed in its recorded read-only state and both passes
verified the same revision. These observations are evidence, not proof: a
write restored before this comparison leaves them equal and is still a
between-pass write — the closing-record paragraph above states the rule, and it
covers every observation here, not only that one file. A
changed, added or removed path in the identity
comparison is a between-pass window write — the streak resets to 0, that pass is
at most the first clean pass after the reset and never the second counted pass
whatever its own verdict, and the mismatch and the reset are recorded — **except
a path that is one of the ledger header's recorded spec-document paths whose
state is the mismatch's only cause:** that mismatch is not a between-pass window
write and takes no reset — the reset branches above belong to writes and
comparisons, not to this stop; it is the mid-run spec-change stop the
freeze-failure rule's exception classifies — `aborted by stop — no verdict`,
never counted — and, because that stop aborts the attempt while its pass is
open, the abort void sets the streak to 0: the comparing pass records the
mismatch, the recorded hash
and the stop's cause as that rule requires. A
revision comparison whose revisions differ is a between-pass revision change whose
operative outcome the streak rule in "Clean, then clean again" above states — the
external-change stop's between-pass limb, never a reset, and the abort void sets
the streak to 0 — and it stands even where
the identity comparison also mismatches, except the committed spec-document
change the freeze-failure rule's exception classifies as the mid-run spec-change
stop — and the comparing pass records the comparison, both revisions, the account
determination and, for the spec-change stop, the header-recorded spec-document
paths and their hashes as the stop's cause. The
comparing pass makes the account determination with the same method every freeze
uses — from the run's own records, the ledger's Task log and work-branch commit
list (in a version-controlled target, the frozen commit is the head the run's own
commit list records; without version control, a change-set recorded since the
closing clean pass yields the recomputed identifier) — and records it, but inside
a live counted window no such record can be written between the passes, so the
change the comparison observes cannot be run-accounted there. The **run-accounted
reset** is the window write's reset for a run-accounted record, and the streak
rule in "Clean, then clean again" above states it and its prohibition. That
account determination is not confined to this differing branch: every freeze
makes it under the freeze rule above, so a first gate freeze — or the first
after a reset — whose frozen revision is not run-accounted takes the
external-change stop even though it has no prior counted clean pass to compare
with — except the committed spec-document change the freeze rule's exception
classifies as the mid-run spec-change stop. C12
audits the recorded identity, the recorded revision, both comparisons, the
closing record's recorded read-only mechanism and its observed state at
every pass that follows a clean one, and, where a pass recorded the mechanism
failure, the named mechanism constraint, its `not clean` result and the stop it
took, and
Phase 5 records the window result in report §13 from those pass records.

**Clean verdict.** A gate pass is clean only when every Prove row P1–P10 holds,
every C1–C12 dimension is green, every requirement is terminal — implemented
with evidence, or parked with a decision item — and the pass raised no decision
item and no new finding, and, inside a live streak, its between-pass window
comparison is made and recorded as the window rule above defines: a window that
cannot be verified at all makes the pass not clean, and a verified mismatch
resets the streak. This is the gate pass's own definition: an increment
check's `clean` result is the increment-check clean rule under Check above, which
does not evaluate P8 and judges only its in-scope requirements. That clean
verdict is the pass's own verification
result; the orchestrator's gate verdict is the run-level decision recorded at
run close (report §13), never between the passes. A defect already recorded as
`open` residue in `findings.md`,
still the same defect, may be noted in the pass record without making the pass
not clean; any other finding the pass raises is a new finding, makes that pass
not clean, and enters the fix loop, where it is closed or — if it survives every
closure attempt, each attempt meeting the canonical definition in
`reference/artifact-formats.md` and the last showing the defect still stands —
promoted to the findings file with that attempt. A defect recorded as `closed`
in `findings.md` that recurs is such a new finding: a closed entry is never the
known residue that may be noted without cost. A known
residue a pass notes is not a finding it raises: it keeps its existing entry and
its recorded attempts, and it changes neither the verdict nor `findings.md`. For
P8 the **P8 — production (gate)** definition above governs: the acceptable
outcome is that definition's captured run or named, evidenced constraint, and
every failure that definition
names fails the row, so a pass is clean on P8 only when P8 holds. A decision item
raised at a gate pass makes that pass not clean: the pass writes
it to the decision queue in full, its `Blocked requirements` cell included, but
parks nothing, and the item, the parked states, the
streak reset and the gate rerun follow `SKILL.md` "Rulings and decision items"
outside the pass before the next freeze. A clean pass therefore carries only
decision items and known residues recorded before it. A
defect that fails a requirement's acceptance check is fixed in-run. It is parked
with a decision item only where the real-block test in `SKILL.md` "Rulings and
decision items" is met, and the item carries the defect and why closing it is a
real block. A defect
that fails a C1–C12 dimension is fixed in-run; it is never parked away. Neither
in-run rule covers a risk: a defect that is itself a high-severity risk — a
production disturbance, a data loss, a security exposure — takes the `SKILL.md`
"Stop conditions" high-severity-risk stop, which governs and is never converted
into a fix increment, while a High-severity defect that is not itself that risk
is the finding fixed in-run above. The
findings file is the residue record: only defects that could not be closed when
they were promoted enter it, each with its closure attempt, and a defect fixed
before promotion never enters it. A parked requirement-level defect is not a findings
entry: its decision item carries it, and the parked requirement's ledger and
matrix pointer names that item. It has no closure attempt and is not a residue;
`findings.md` receives only defects with a recorded closure attempt that meets the
canonical definition. A pass records each finding it raises in its own
`record.md`; only a defect that survives every closure attempt is promoted into
the findings file by the orchestrator outside any pass, before the next freeze
(for the final residue: before the freeze of the first pass that counts toward
completion), with its closure attempt, and it is promoted as `open`. **A
promoted entry that a later fix increment closes moves to `closed` only on that
increment's recorded closing evidence** — its fix increment, the revision it
closed at, the captured closing evidence of the check whose failure raised the
defect (its test where a test detects the defect, otherwise the capture of that
same check in the pass that proves the fix), and the green increment check or
gate pass that accepted it — recorded
by the orchestrator,
the file's outside-pass writer, outside any pass and before the next freeze, as
`reference/artifact-formats.md` defines. The entry is never deleted and the file
is never emptied of one: a bare delete, or a `closed` entry without its closing
evidence, fails C12, and a `closed` entry is never counted as an `open` defect.
Phase 5 finalizes and emits the file as
audited; it adds no entry. The pass record is a raise record: it names the finding with `closure
attempt: pending`, because no attempt exists when it is raised; each attempt is
made in the fix loop, where its fix increment and evidence are recorded in the
ledger's Task log and Increments table, and an entry promoted to the findings
file carries the attempts it survived. A defect fixed in-run before promotion is
evidenced by the captured closing evidence of the check whose failure raised it —
its test where a test detects the defect, otherwise the capture of that same
check in the pass that proves the fix — and never enters the
file; a different check's capture is never that evidence, and a written argument
never substitutes for the capture. A non-empty findings file does not by itself make a pass clean or not
clean; the verdict is determined by the Prove rows, the Check dimensions, the
terminal states, the rule that the pass raised no decision item and the rule that
it raised no new finding. C12 checks
the provenance of every entry: an `open` entry is a defect
that survived every recorded closure attempt and carries that attempt — each
record carrying the canonical content in `reference/artifact-formats.md` and the
entry meeting that definition's survived test — and a placeholder is not an
attempt; a `closed` entry carries its recorded closing evidence; a defect
fixed before promotion, one with no closure attempt, or one with only a placeholder
is not
present as an entry, and an entry deleted rather than closed is a failure. Emptiness is not the
test.

A nondeterministic check is quarantined with a stated reason. It never counts as
clean, and it never silently becomes a pass. A quarantined **requirement-level**
check carries a decision item, which carries the quarantine reason and what a
deterministic check would need, and parks its requirement with that item; the
item's recorded `Why a real block` carries the **authority limb** of the
canonical real-block test — the run may not waive the deterministic-check/clean
requirement, so accepting the quarantine as evidence or as the park is authority
the run does not hold — and P6's adequacy test reads that basis there, not as the
bare quarantine reason; the requirement is never implemented on a quarantined
check. A quarantined
**dimension-level** check is not parked and gets no decision item of its own, and
it parks no requirement of its own: it
is recorded in the pass record with its reason and what a deterministic check
would need, and it is made deterministic and re-run; a
dimension is never green on a quarantined check, and where it cannot be made
deterministic the same dimension fails twice for the same reason and the run
stops under that stop condition, whose stop record states this cause's
no-same-run route — the explicit recorded abandonment or the user's changed-spec
supersession followed by a fresh run — as `SKILL.md` "Stop conditions"
defines. A dimension-level quarantine carries a decision
item only where it blocks a specific requirement; that requirement is then parked
with the item, its parked state and decision-item pointer recorded by the analyst
outside the pass, and its ID is the item's blocked-requirements scope. That item
parks a requirement, so it is requirement-level: its recorded `Why a real block`
carries the same **authority limb** basis as the requirement-level case above,
and P6's adequacy test reads that basis there, not as the bare quarantine reason.
The item is pass-raised, so its cell is immutable: an inadequate basis makes that
pass not clean and recurs, and the second failure for that same reason is the
repeated-check stop whose pass-raised branch has no same-run resume, as `SKILL.md`
"Stop conditions" defines.

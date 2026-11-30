# Pirate Ship CONUS export + tracking import: implementation plan (p3, 2026-11-29)

Status: APPROVED p3. Gate 2 closed after 3 rounds; the verification and rollout reviewers are both
CLEAN. §8 records the folds.
- Spec: `docs/superpowers/specs/2026-11-29-pirateship-export-design.md` r3, approved 0c629c2, owner
  answers 12c26cb. Cited as S.
- Prior art: `docs/superpowers/research/2026-11-29-pirateship-export-prior-art.md`.

## 1. Deliverables

| ID | Artifact | Where | In git? |
|---|---|---|---|
| D1 | `ShipExport.gs` | develop in `gas-tests/wip/ShipExport.gs`; promote to the repo root after Gate 3 | no (`*.gs` ignored) |
| D2 | Harness extension, `fakes.test.mjs`, `ship*.test.mjs`, `ship-fixtures.mjs` | `gas-tests/` | no (`gas-tests/` ignored) |
| D3 | `ship-mutations.mjs`, runner support | `gas-tests/` | no |
| D4 | RUNBOOK section "Pirate Ship" (S §6, plus §5 here, with full URLs) | `gas-tests/RUNBOOK.md` | no |
| D5 | Plan and spec revision notes, plus a sanitized evidence summary | `docs/superpowers/` | yes |

D5 also holds a committed **manifest**:
- the sha256 of `ShipExport.gs` and of each new test file;
- the `SHIPX_BUILD` id;
- the sabotage result table.

None of it is PII. It is the reproducible record of D1 to D3, because those files are gitignored.

**Names.**
- **Public:** the five names from the spec, `shipExportPreview`, `shipExportRun`, `shipExportRunTest`,
  `shipImportTracking` and `shipImportTrackingTest`.
- **Everything else:** private helpers are named `shipx*_` and constants `SHIPX_*`.
- **Why the prefix:** `ShipPrefs.gs` already owns `ship*` (`ShipPrefs.gs:20-37, 43-371`, for example
  `shipClean_`, `shipFindOrder_`, `SHIP_COL`). Apps Script files share one global namespace, so a
  clash silently replaces a function.
- **Check:** a grep on 2026-11-29 found none of the planned names in any file. The load gate G3
  enforces it from then on.

## 2. Build sequence

Each step ends green before the next one starts. Tests run through `node gas-tests/run.mjs`, which
forces `TZ=UTC`.

**Step 0. Baseline.**
- Record the sha256 of `AddrConfirm.gs` and the commit hash in an evidence file.
- Run the full existing suite and record its pass count.

**Step 1. Harness and fakes.**

`harness.mjs`:
- `loadProject(opts)` loads `ShipExport.gs` after `AddrConfirm.gs`, ONLY when `opts.withShip` is
  true. The existing tests are therefore unchanged.
- The tripwire is armed during the load.
- The source comes from `opts.shipSrc`, else `SHIP_SRC_OVERRIDE`, else `gas-tests/wip/ShipExport.gs`,
  else the root file. If none exists, the `ship*` tests report CANNOT TEST via `t.skip`.

`fakes.mjs` additions. Each is marked `[RECALLED]` where it models Google behavior, and each new
Sheets method calls `tick()` and, for writes, `write()`:
- `Range.getDisplayValues()`, via `displayText`. A Date displays without its time, so a Date
  Created Date cell is CANNOT TEST locally (§3).
- `Sheet.setName(n)`, which throws if the name is taken.
- `Spreadsheet.deleteSheet(sh)` and `Spreadsheet.getSheets()`.
- `getRange('AF:AH')`, a multi-column whole-column range. It extends the regex at `fakes.mjs:135`
  and keeps the whole-column `@` behavior.
- **Formula coercion:** a non-`@` string starting with `=` becomes a formula marker object. Today
  `coerce` (`fakes.mjs:42-47`) models numbers and dates only, so a dropped `@` on `=Smith` would be
  invisible.
- **Lock stamp:** every `write()` entry records `held: env.lockHeld`. Today `write()`
  (`fakes.mjs:28`) records only the kind and detail.
- **Corruption hooks:** `env.corruptDisplay[tabName]` alters what `getDisplayValues` returns for a
  tab, and `env.corruptReadBack` makes the next read of a given cell return a number. Each hook
  records that it fired.

`fakes.test.mjs` gives every addition a direct test in both directions. For example:
- `@` keeps `02904` and `=Smith`, while General turns them into a number and a formula;
- `setName` onto a taken name throws;
- each new method ticks under the lock;
- each hook fires, and is inert when unset.

A broken fake must fail here, before any feature test depends on it.

`sabotage.mjs`:
- `runSuite(files)` takes the test-file list.
- The default (AddrConfirm target) runs every `*.test.mjs` EXCEPT `ship*`/`fakes.test.mjs`, so its
  file set is the one it runs today.
- `SAB_TARGET=ship` runs `ship*.test.mjs` plus `fakes.test.mjs`, and mutates a copy of
  `ShipExport.gs` passed via `SHIP_SRC_OVERRIDE`.
- A null `status` (timeout or signal) is CANNOT TEST, never "survived" or "caught".
- Each target keeps its own evidence filename prefix.
- Step 1 exit checks, both before any ship test exists:
  - the plain full suite (`run.mjs`) gives the same pass and skip counts as step 0;
  - the AddrConfirm sabotage run gives the same verdict list as its last recorded run.
  These matter because the fake changes (formula coercion, lock stamp, ticks) are shared with the
  existing 215 tests.

`build.mjs` and `stamp-build.mjs` take the constant name as a parameter. The default stays
`ADDR_BUILD`, so the existing `build.test.mjs` is unchanged.

**Step 2. Pure classification, `shipxClassify_`.**
- No writes.
- Implements S SE-R2 rules 1 to 10, plus the SE-R5 "marked" overrides.
- The CONUS set is derived lazily inside a function, never at top level. A top-level
  `ADDR_US_STATES` reference would throw in the isolated load (`harness.mjs:74-80`).

**Step 3. Export.** `shipxExport_(opts)` serves `shipExportPreview` (`write: false`),
`shipExportRun` and `shipExportRunTest`.
- **Preview.** With `write: false` it makes ZERO writes: no widening, no headers, no tabs. It
  reports what a run would change, including "would widen Orders to 34".
- **Columns.** With `write: true` it widens only by `insertColumnsAfter(getMaxColumns(), n)` (S
  SE-R6). It REFUSES when any AF:AH header is non-empty and not the expected one, because that would
  mean the owner already uses those columns.
- **Lock budget.** The lock is held for steps 1-5 (S SE-R5).
  - **Batching:** reads and writes are batched, so the number of Sheets calls under the lock does
    not grow with the number of orders. The only exception is the AF marks: one `setValue` per
    exported order, because their rows are not contiguous.
  - **Budget:** `B0 + 1 × (exported orders)`. B0 is fixed when the code is written and recorded in
    the plan revision notes.
  - **Test:** fixtures with 8 and with 80 orders must both meet the formula exactly.
  - **Measurement:** the preview logs the projected call count. The rehearsal logs milliseconds per
    Sheets call. The live hold is projected as (ms per call) × (projected count) BEFORE the first
    live run.
  - Reason: customers on still-open day-2/3 links use `tryLock(10000)` (`AddrConfirm.gs:541, 571`),
    so the hold must stay well under 10 s.

**Step 4. Import.** `shipxImport_(opts)` serves `shipImportTracking` and `shipImportTrackingTest`.
SI-R2 to SI-R6. There is no SI-R7 (Q1 = no).

**Step 5. Test-mode guard.**
- `shipxTestProblems_` CALLS `addrTestTabProblems_(tdata)`. Its signature takes a data array with a
  header row (`AddrConfirm.gs:825`).
- It adds one rule of its own: no TEST row's name, line 1 or ZIP equals any live Orders row. That
  keeps real customer addresses out of the rehearsal.
- **Known log path:** `addrTestTabProblems_` logs a refused row's email (`AddrConfirm.gs:844`). This
  is existing owner-only behavior, and G2 exempts that one line by its fixed prefix
  `test tab row `.

**Step 6. Gate 3 review.**
- `fake-ultrareview`, with sabotage-authorized reviewers run in sequence or in their own worktrees.
- Then sabotage (§4 G1) and completeness (G4).

**Step 7. Rehearsal in a COPY of the spreadsheet** (§5.2). The live project is untouched.

**Step 8. Paste into the live project** (§5.1). This happens only after the last address-send day
has finished.

**Step 9. First live batch,** after the day-1 deadline (2026-12-06 23:59 Central).

**Schedule.**
- Gate 3 starts no later than 2026-12-02.
- The rehearsal is done by 2026-12-04.
- **Fallback, stated now:** if the tool is not live-ready by 2026-12-06, the owner exports the day-1
  batch by hand. The deadlines are not moved for the tool.
- **Decision rule:** on 2026-12-05, if the rehearsal is not green or the last send day has not
  finished, day 1 goes by hand and the tool starts with batch 2. A defect the rehearsal finds gets
  the normal fold-and-confirm. It is never rushed into the live paste.

## 3. Verification design

**What the tests run.**
- Every test drives the REAL `ShipExport.gs` (or a sabotage copy) with the REAL `AddrConfirm.gs` and
  store files, through `harness.mjs` with `withShip: true`.
- No test reimplements classification or matching.
- Expected values are literals in the fixtures, written from the spec.

**Fixtures** (`ship-fixtures.mjs`).
- Every field has a distinct value, so a column swap shows.
- Each of S, T, U, D and the city carries a marker substring (`MKS1`, `MKT1`, ...) for the PII scans.
- `02904` ZIP. `=Smith`, stored as `'=Smith` per `shipClean_`. An all-digit code `23456789`.
- 22-digit tracking numbers, and one alphanumeric tracking number.
- Created Date as a string.
- Orders tabs are created with 31 columns, not the fake's default of 26 (`fakes.mjs:70`).

**Global checks** (a shared afterEach over every ship test). "Orders" means the sheet named exactly
`Orders`; the twin's `Orders_ShipTEST` is checked the same way under its own name.
- every write to `Orders` has `held === true`. Widening and header writes also happen under the
  lock;
- every write to `Orders` is at column 32 or beyond (AF+). For `insertColumnsAfter` the field
  checked is `after`, which must be ≥ 31;
- no `appendRow` from ShipExport;
- no marker string in any log line, except the G2 exemption;
- `env.lockHeld === false` at the end.

Each global check has a control test that breaks it on purpose and asserts the check flags it.

| Req | Observable | Branch set (complete criterion) | How it could read good while broken → guard |
|---|---|---|---|
| SE-R1 | Non-owner call: the exact message `Owner only (signed in as "...")`, and no service call before it (`env.calls` empty apart from the user lookup). Public set = the five names | Every public fn. The set comes from `topLevelBindings` (`harness.mjs:86-100`), compared both ways | A different early throw passes a loose match → assert the exact message and the empty-calls check |
| SE-R2 | Literal `outcome` + `reason` per fixture order, from the preview's per-order log lines, and the upload tab's Order ID column | Rules 1-10, each item sub-reason, `exported, now refunded`, `already` for `eligible` and for `packed`, AF on a NON-canonical row (not "exported"), AG-only set, Z unparseable, `deadlineMs-1`/`deadlineMs`, ZIP+4/4-digit/9-digit-no-dash, stamp 25/26 chars, qty-0 Mk2 row beside a qty-1 row, both Mk2 SKUs, qty 2 on one row vs two rows, unpaid OMNITAG with qty 0 (allowed), blank qty. Rule 7: a literal table of every `ADDR_US_STATES` code (54 entries: 50 states + DC + AA/AE/AP, counted by evaluating the source line on 2026-11-29) with its expected verdict, plus a non-US country carrying a valid state code | Wrong rule order passes single-fault fixtures → 9 adjacent two-fault pairs, listed literally in `ship-fixtures.mjs`: rules 1+2 (AF set on a `refunded` order: expect `exported, now refunded`, which is the pair that catches the "rule 1 after rule 2" mutation), 2+3, 3+4, 4+5, 5+6, 6+7, 7+8, 8+9, and rule 9 vs a clean order. Each expects the EARLIER rule |
| SE-R3 | Excluded-tab rows equal the listed orders (count > 0), with the listed columns; no marker string | Every listed reason | An empty tab is vacuously clean → the count assertion |
| SE-R4 | Literal header and cells; `typeof` string for every text cell; `02904`; `=Smith` as literal text (no apostrophe, not a formula) | Each column, Tag and no-Tag rows, the all-digit code | No coercion in the fake → the formula and number coercion controls in `fakes.test.mjs` |
| SE-R5 | (a) The write order in `env.writes`. (b) SEEDED crash states, each a fixture with a literal expected report line: build tab with no marks; build tab with marks; AF set + tab missing; AF set + tab present without the code; AF+AG set + tab missing (NO warning); AF set + AG empty + tab present WITH the code (NO warning, the control for both "marked" states); excluded tab missing. (c) Step-3 mismatch via `corruptDisplay`, asserting in the same test that the hook fired: build tab deleted, refusal, zero AF writes. (d) Name-taken refusal, with zero writes. (e) k-sweep k=1..N: after each fault, `env.fault.n >= k`, the lock is released, no order is in two final upload tabs, and a RECOVERY preview reports each exported-class order either in exactly one final tab with AF naming it, or under one of the spec's crash states. The expected state per k is a literal table keyed by `env.fault.names[k-1]` | The four spec states plus the AG-set exemption, plus every k | A catchable fault never builds the "leftover" states → those are seeded (b), not swept; the sweep checks invariants only |
| SE-R6 | A 31-col Orders widens to ≥ 34, via `insertColumnsAfter` at the max column only; AF:AH get `@`; expected headers get filled; an unexpected header refuses; the preview makes no writes | 31 cols, 34 cols, pre-filled expected headers, a foreign header | Widening skipped would pass on a wide fixture → 31 is the default; writing AF without widening throws (`fakes.mjs:79-80`) |
| SE-R7 | Log contains the build id, counts, warnings and `NEXT: PirateShip_<ts>`; the tab name is in Central (a fixture at 03:30 UTC gives the previous Central date) | — | A UTC name passes under `TZ=UTC` → the straddle fixture |
| SI-R2/R3 | Each refusal message; zero writes after any refusal | Missing tab, each of the 5 headers, no Order IDs, a numeric Tracking cell on a Purchased row AND on a non-Purchased row | — |
| SI-R4 | Per-row literal outcome; AG/AH on the specific row | Every outcome, including `write failed` via `corruptReadBack` (with a fired-control); ZIP `2904` vs `02904` = no mismatch; Order ID with spaces or lowercase. Precedence pairs: duplicate+never-exported, no-tracking+unknown, zip-mismatch+conflict, duplicates differing only by case/space, Purchased + non-Purchased with the same code (NOT duplicate), duplicates with identical tracking | A write to the wrong row → distinct values, asserted per row |
| SI-R5 | The "exported, no label yet" list | One labelled, one not | — |
| SI-R6 | Report tab and log contain no markers | — | Global check |
| SB-R1 | `held === true` on every Orders write (global check); re-read: `env.onLockAcquire` changes Orders at acquisition and the export classifies the CHANGED data; `env.lockBusy` → a refusal with no writes; the Sheets call count under the lock ≤ budget | Every test | A check that cannot fail → a control writes unlocked and must be flagged |
| SB-R2 | No `appendRow`; each AG/AH cell gets `@` before its value | Every test | A lax fake → the A12 conversion is modeled, and a control proves a format applied after the value is caught |
| SB-R3 | Twin guard refusals (non-TEST code, non-alias email, a name/address equal to a live row, missing `Orders_ShipTEST`); live run writes only to `Orders` + `PirateShip_*`; twin run writes zero cells on `Orders` and uses `TEST_` tabs; live and test tab names never collide | Each guard rule | A copied twin passes → behavioral write-target assertions, plus a source check that each public body is exactly one call to the shared function |

**CANNOT TEST locally (recorded):**
- Pirate Ship behavior, A-1 to A-8.
- Real Sheets `getDisplayValues` for Date cells.
- Real `setName`.
- Real lock timing.

These are covered by the step-7 rehearsal and the step-9 first batch. Each observation is saved to
`gas-tests/evidence/` when it is made.

## 4. Sabotage and gates

- **G1 Sabotage.** `SAB_TARGET=ship`, with the runner rules unchanged: refuse on a red baseline, an
  anchor present before and absent after, the copy must load, the red must land in the tagged test,
  one evidence file per run, and an M0-style neutral control.

  Rows: at least one per §3 row. Plus these:

  | Mutation | Must be caught by |
  |---|---|
  | `@` before AG dropped | SB-R2 |
  | mark before the read-back | SE-R5 |
  | the orphan check fires even when AG is set | SE-R5 |
  | `trim()` dropped from Order ID | SI-R4 |
  | ZIP pad dropped | SI-R4 |
  | `packed` dropped from the exemption | SE-R2 |
  | lock acquired after the re-read | SB-R1 |
  | the SI-R3.3 check dropped | SI-R3 |
  | widening skipped | SE-R6 |
  | the preview writes headers | SE-R6 |
  | the apostrophe kept | SE-R4 |
  | rule 1 moved after rule 2 | SE-R2 |

- **G2 PII scan.** The marker strings appear in no log line and no report or excluded tab, with one
  exception: the single `addrTestTabProblems_` line (step 5).
- **G3 Load and names.**
  - `ShipExport.gs` loads with the tripwire armed.
  - It also loads alone in an empty context without throwing.
  - Its top-level bindings (`topLevelBindings`) do not intersect the bindings of any of the other
    10 files, checked in both directions.
  - Its public set is exactly the five names.
  - A copy of the D7 public-surface gate is NOT used. This gate is the ShipExport equivalent, and
    the D7 allowlist note gets one line naming the five functions (D5).
- **G4 Completeness.** Every `SE-R*`, `SI-R*` and `SB-R*` ID extracted from THIS spec file appears
  in at least one test name and at least one sabotage row. SI-R7 is listed as deliberately absent.
- **G5 Untouched files.** This is a pre-merge and pre-paste script, not a per-run test, because the
  owner edits the local `Code.gs` mirror legitimately.
  - **Why not git:** every `.gs` file is gitignored, so `git status` and diffs cannot see them.
  - **What it checks:** the sha256 of all 10 existing `.gs` mirrors against a manifest taken at step
    0. A file the owner has legitimately changed is listed as "expected-changed", with its before and
    after hashes and a reason.
  - **Proof it can go red:** a sabotage row edits one byte of a scratch copy of `Code.gs` and must
    turn the script RED.
  - **Expected-changed entries need a reason.** An entry with no reason, or with hashes that don't
    match, turns the script RED. Its acceptance test covers both.
- **G7 Budget recorded.** Gate 3 does not close until B0 is written in §8 and the budget test asserts
  that exact literal.
- **G6 Build id.** `SHIPX_BUILD` is stamped and checked by the generalized `build.mjs`. Each public
  function logs it first.

## 5. Owner procedure

### 5.1 Paste into the live project (step 8)

Prerequisite: the last address-send day is finished (RUNBOOK step 6), and Gate 3 plus the
rehearsal have passed.

1. Wait for a timer run to finish on https://script.google.com/home/executions.
2. Add the file `ShipExport`. Paste the reviewed root `ShipExport.gs`. Save once.
3. Run `shipExportPreview`. The first log line must read `SHIPX_BUILD <id>`, and the id must equal
   the one in the D5 manifest.
4. Check that the next run of each of the 4 timers shows Completed.
5. Record the editor file list, now 11 files, in evidence. This mirrors the D7-R8 file-list rule.

There is no deployment step, because editor runs use HEAD.

### 5.2 Rehearsal in a copy (step 7)

1. Make a copy with File > Make a copy of the store spreadsheet. The bound script is copied with it,
   and its triggers are not, so nothing in the copy runs on a timer `[RECALLED]`. Confirm that on the
   copy's Triggers page before going on.
2. In the COPY's script, add `ShipExport.gs`.
3. Build `Orders_ShipTEST` from 6-8 rows with TEST codes, owner alias emails and SYNTHETIC
   addresses. Cover these cases: Tag, no-Tag, a 0xxxx ZIP, a `=` name, 2 badges, AK, a frozen row,
   and an unexpired deadline.
4. Set Z 8 days back on most rows. The deadline is Z + 7 days, 23:59 Central, so these rows are
   past their deadline.
5. Run the preview, then `shipExportRunTest`. Check the tabs against expectations. Save the logs as
   evidence.
6. **Pirate Ship (A-8):** upload the `TEST_` tab .xlsx and go through mapping and review, but do not
   buy. Check the stamp, the weights and the ZIP. If Pirate Ship cannot stop before purchase without
   charging, skip this step; A-1 to A-6 are then checked on the first live batch.
7. Import: build `PirateShip_Import` by hand in the copy, using the real export header (23 columns,
   PA §2) and TEST codes. Run `shipImportTrackingTest`. Check the report.
8. Re-run `shipExportRunTest` to see the "already exported" counts and no new tab.
9. Delete the copy spreadsheet, then empty it from the Drive trash: it holds every live order's
   personal data, and possibly copied Script Properties (secrets) `[RECALLED]`. Delete any Pirate
   Ship drafts if Pirate Ship allows it, so they do not appear as "unknown order" in the first real
   import.

Throughout §5.2, run ONLY the `ShipExport` functions in the copy. Never run an `AddrConfirm` or
`Code.gs` function there: with copied properties, a stray manual run could email real customers.

### 5.3 Rollback

- **Code:** delete the `ShipExport` file and Save. Then check the 4 timers.
- **AF:AH columns** stay in place. Nothing else reads them.
- **Orders already marked in AF:** they stay marked, so a later re-install sees them as "already
  exported" or "marked". Clear AF:AH on those rows if they should be exported again.
- **Tabs:** delete the `PirateShip_*` tabs, since they hold addresses.
- **Labels:** a rollback cannot un-buy labels already purchased.

## 6. Risks

- **R-1. The fakes diverge from Google.** Mitigation: `fakes.test.mjs`, plus the rehearsal in a
  copy.
- **R-2. The paste disturbs a live run.** Mitigation: the paste happens after the last send day and
  between timer runs, with a build-id check and the 4-timer check.
- **R-3. Lock contention with customers on open links and with the timers** (`Code.gs:794, 1186`
  waitLock). Mitigation: the batched, order-count-bounded call budget, plus the projected live hold
  (step 3). If the projection is over 5 s, stop and re-plan before the live run.
- **R-4. Fixture realism.** Fixtures come from the spec and the observed export header, never from
  `ShipExport.gs` output.
- **R-5. Schedule pressure on the deadline night.** Mitigation: the dated milestones and the manual
  fallback (§2).

## 7. Assumptions added by the plan `[UNVERIFIED]`

- **A-8.** Pirate Ship lets a spreadsheet be uploaded and reviewed without buying. Neither reviewer
  could confirm it. §5.2 step 6 skips cleanly if it is false.
- **A-9.** File > Make a copy copies the bound script but not its triggers. Checked by the owner at
  §5.2 step 1.

## 8. Revision notes

### Gate 3 implementation notes (2026-11-30)

**G7 lock budget.** B0 = **26**. The test asserts the literal: Sheets calls under the lock =
`26 + 2 × exported`, measured at both 8 and 80 orders.
- Each exported order costs 2 calls (`getRange` + `setValue` for its AF mark), not the 1 assumed
  in p3. The fake ticks `getRange` too.
- Pending and leftover tabs add 3 calls each (`getSheetByName`, `getLastRow`/`getRange`, read).
  The preview's projection includes those terms.

**Rule 8 (ZIP) cannot be sabotaged.** A US ZIP that fails it has already failed rule 6, because
`addrNormPostal_` applies the same regex (`AddrConfirm.gs:89`). It stays in the code as a second
check. The adjacent pairs 7+8 and 8+9 are therefore replaced by 7+9 and "6 shadows 8".

**AF:AH.** These are addressed numerically (`getRange(1, 32, maxRows, 3)`), as AddrConfirm does.
The fake therefore needs no multi-column A1 support.

### p3: Gate 2 round 2

The rollout reviewer accepted keeping the lock across steps 1-5. The verification reviewer agreed,
and retracted its earlier state count (54 is correct).

**Folded:**
- **G5 could not fail.** It used git, and every `.gs` file is gitignored. It is now a sha256 manifest
  of all 10 mirrors, with an expected-changed list and a sabotage row.
- **The k-sweep invariant was wrong.** It would have gone red on correct code, because a fault at
  steps 2-3 legitimately leaves the "build tab, no marks" state. The invariant is now checked by a
  recovery preview, against a literal per-k table.
- **Lock budget:** an order-count formula `B0 + 1 × exported`, tested at 8 and 80 orders, with a
  projected live hold time.
- **Smaller fixes:**
  - a seeded control state ("AF set, AG empty, tab present with the code" gives no warning);
  - each corruption hook's fired record is asserted in the test that uses it;
  - global checks name the sheet exactly and define the `insertColumnsAfter` rule;
  - the plain-suite count check at step 1;
  - the 9 adjacent pairs listed literally, naming the one that catches rule 1/2 reordering;
  - the 2026-12-05 decision rule;
  - deleting the copy and emptying the trash;
  - never running `AddrConfirm`/`Code.gs` functions in the copy.

### p2: Gate 2 round 1

The reviewers were a verification-design lens and a rollout/blast-radius lens. Both readings of the
code were checked: `fakes.mjs:28` (`write()` has no lock stamp), `fakes.mjs:135` (single-column A1
only), `AddrConfirm.gs:844` (logs the refused row's email), and the `ShipPrefs.gs` `ship*` names.

**Folded, verification:**
- The SB-R1 observable did not exist, so a lock stamp was added to writes, with a control. The
  re-read and busy-lock cases were added.
- SE-R5 crash states are now SEEDED rather than swept. The sweep checks invariants only, and the
  step-3 mismatch has a corruption hook.
- Formula coercion was added to the fake, because the `=Smith` control was vacuous.
- The sabotage runner takes a file list per target, so the existing AddrConfirm runs keep their file
  set. A timeout is CANNOT TEST.
- G5 is now a pre-merge script.
- The SE-R2 boundary and state table was added, with all 9 adjacent pairs.
- SI-R4 precedence pairs were added.
- `getRange('AF:AH')`, a 31-column fixture, and a Central-time tab-name test were added.
- SE-R1 now asserts the exact message and no prior calls.
- The CONUS set is derived lazily.
- The marker strings and the AF+-only write check were added.

**Folded, rollout:**
- Private names use the `shipx`/`SHIPX` prefix, and there is a name-collision gate against all 10
  files.
- The rehearsal moved to a spreadsheet COPY, with synthetic addresses and a guard against real ones.
- The live paste waits until after the last send day.
- A foreign AF:AH header refuses, and the preview never writes.
- There is a lock budget, plus measured hold time.
- The paste is verified by build id.
- Rollback was expanded.
- A committed manifest, dated milestones and a manual fallback were added.

**Not folded:**
- **Building the upload tab outside the lock** (rollout MED-6). The spec requires the lock across
  steps 1-5 so the marks match the data classified. The budget plus the measurement addresses the
  contention instead. Revisit if the measured hold time is over 5 s.

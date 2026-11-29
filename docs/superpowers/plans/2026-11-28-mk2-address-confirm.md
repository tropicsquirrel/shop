# Plan: Mk2 address-confirmation email

Status: **APPROVED p3** (ritual Gate 2 closed after 3 review rounds). Date: 2026-11-28.

**Review record.** Two lenses: V (verification design) and R (sequencing and rollout).

| Round | Result |
|---|---|
| 1 (p1) | V: 11 substantive, 4 HIGH. R: 12 substantive, 2 HIGH: Q6 needs a store redeploy; a wrong-deployment rollback |
| 2 (p2) | V: 4 open, incl. A3 HIGH (constant compared with itself). R: 2 open (stale rollback targets; any push of `main` leaked the spec, fixed in git by moving the docs to a branch) |
| 3 (p3) | Both: **no remaining substantive disagreement**. LOW items folded, including the P0-extraction check, which found R13a, R13b and R14 untagged in the spec |

Spec amended to r4 (§8 A1–A10) from this review; no approved requirement weakened. Overruled: none.

- **Where these docs live (R2-N2):** the prior-art note, spec and plan live only on the **local branch
  `mk2-addr-confirm`**. `main` = `origin/main` (622cc2c) carries none of them, so unrelated shop pushes
  can't leak them.
- **Pre-push check (A10):** the branch merges and pushes only after D7 is live on both deployments, and
  then only if this returns no hits in the files being pushed:
  `git diff origin/main --stat` plus a grep for **every** name in the spec's R1 "Pre-existing" list
  (`fulfillConfirm`, `fulfillLookup`, `sendShipLive`, `resetShipLive`, `recoverOrphanedPayments`,
  `emailExistingCodes`, `poEmailConfirmations`) and `google.script.run`. Any hit is reviewed. The grep is
  a backstop only; the real gate is that D7 is live.

- **Implements:** spec `docs/superpowers/specs/2026-11-28-mk2-address-confirm-design.md`: approved r3
  (aa12c8f) plus the r4 amendment §8 (A1–A10).
- **Review IDs:** round-1 plan findings are **V**-n (verification design) and **R**-x (sequencing and
  rollout).
- **Tags:** `[UNVERIFIED]` / `[RECALLED]` as in the spec.
- **Disclosure hold (A10):** this file and the spec are not pushed until the Q6 change is live on both
  deployments. The D7 reproduction recipe lives in the gitignored `gas-tests/D7-repro.md`, not here
  (R-M7).

## 1. Deliverables

| # | Artifact | Location | Tracked? |
|---|---|---|---|
| D0 | `.gitignore` adds `gas-tests/` and `Fulfil.html` (the owner's local copy has one L, so `.gitignore:2` misses it). Committed **first**, before any evidence exists (R-M6), **on `main`** (it discloses nothing, so it can push) | repo | Yes |
| D1 | `AddrConfirm.gs` (mirror of the editor file; carries `ADDR_BUILD`, A3) | repo root | No (`*.gs`, `.gitignore:5`) |
| D2 | `Code.gs` dispatch patch (~3 lines beside `Code.gs:309-310`) | the owner runbook | No |
| D3 | `address.html` | repo root (GitHub Pages) | **Yes**, public; pushed only after A10 clears |
| D4 | Harness `gas-tests/` (`run.mjs`, fakes, specs, sabotage runner, `evidence/`) | repo root | No (D0) |
| D5 | Owner runbook `gas-tests/RUNBOOK.md`: one numbered list, each step with an exact stop condition (the expected log line incl. `ADDR_BUILD`) (R owner-burden) | gitignored | No |
| D6 | `Fulfill.html` badge (R24, P2) | editor | **Deferred** unless everything else finishes clean |
| D7 | Q6 public-function guard (separate change, own review) | `*.gs` | No |

**Durability:** D1, D2, D4 and D5 live in the OneDrive-synced repo folder and in the editor, not in git.
- Each Gate 3 commit message records D1's sha256 and `ADDR_BUILD`.
- The editor↔local match is proven by `ADDR_BUILD` appearing in the owner's pasted logs (A3), not by the
  commit.

## 2. Sequencing

0. **Prerequisites.**
   - D0 commit.
   - Owner sends the 5 remaining editor files (emailtest, security, interest, orderAmounts, where). They
     are needed for the collision grep, for the harness load set, for D7's enumeration and for Q1 (R-M5).
   - Owner records both deployments' IDs and current version numbers in the runbook (R-H2).
1. **D7 first, live before anything else (R-H1, R-M7).** D7 is its own change with its own review and its
   own runbook steps:
   - reproduce;
   - guard;
   - New version on the store **and** the dedicated deployment, while HEAD contains no address-confirm
     code;
   - re-run the reproduction to see it closed, against both deployments.

   Only then does A10's disclosure hold lift. Steps 2–6 may be built locally in parallel, but nothing goes
   into the editor until D7 is live.
   - **After D7 (R2-N1):** record each deployment's **post-D7** version number. That is the §6 rollback
     target. The step-0 numbers are marked "pre-D7: restore only if D7 itself fails".
   - **Re-export (R2):** the owner re-sends every file D7 touched, so the harness and the D2 anchor
     (`Code.gs:309-310`) use the post-D7 bytes.
2. **Harness (D4), proven able to fail.** This is detailed in §3.1, including its red controls.
3. **Pure core of `AddrConfirm.gs`, test-first:**
   - `addrEligibility_` (R2 + A6), `addrCanonicalRow_` (R4), `addrNormPostal_` (R7b + A9);
   - `addrRegion_` / `addrValidate_` (R14 + OD6), `addrToken_` (R12), `addrDeadline_` (R10, R11);
   - `addrRequireOwner_` (R1 + A7), `addrGate_` (R13 + A1).
4. **Read-only probe → owner checkpoint.**
   - The owner pastes D1, containing only the step-3 helpers + `addrConfirmPreview` + `ADDR_BUILD`, with
     **no dispatch lines**, then Saves and Runs the preview.
   - The preview is the only thing run here. Running it evaluates every file's global scope, which is
     R0c's check. `syncReservedOrders` is **not** run here, because it writes (R-L2: correction from p1).
     The p2 "watch the next sync" step is dropped, as it had no stop condition (R2). Collisions, the other
     R0c failure mode, are silent at run time and are covered by the harness R0b gate over all 10 files.
   - The owner pastes back the log. It resolves Q1, Q4, R1 identity (A7), R7b reality and unknown statuses.
   - **Gate:** surprises are folded into the spec/plan before step 5.
5. **Endpoints** (R11, R13–R15) and **owner tools** (R18–R21, R23, A1–A5, A8).
6. **`address.html` (D3)** and the D2 snippet.
7. **Gate 3 review** (`fake-ultrareview`) + **sabotage proof** (§4).
8. **Owner paste #2:** the full D1 + D2.
   - Save.
   - `ADDR_BUILD` in the preview log must equal the reviewed local file (A3).
   - New version on the **dedicated deployment only**.
   - Post-check: `<store exec>?action=addr_get` → `Unknown action` (the store did not pick up the code), and
     `<dedicated exec>?action=addr_get&oc=x&t=x` → `invalid` (the action is deployed).
   - An `invalid` response carries no `ADDR_BUILD`. The deployed build is verified in step 9 through a valid
     test link.
   - Then commit and push D3.
9. **Live test-tab run** (§3.4) → owner sets `ADDR_TEST_OK` (A2).
10. **Live send** (owner, on the owner's go; ~75 a day, about 3 days). Not part of Gate 3.
    - **Stop condition before the first live send (R2):** the preview's count of **live** Orders rows with
      Z already set = 0. A hand-set Z typed into live Orders by mistake while seeding the test tab would
      make the sender silently skip that customer.

**Rule after step 9:** any D1 change requires a new dedicated version **and** a repeat of step 9's token
and gate checks (A3).

## 3. Verification design

### 3.1 Harness (D4)

**Load model (V-1).**
- The harness loads `Code.gs`, `helpers.gs`, `ShipPrefs.gs`, `preorder.gs` and the 5 other files into
  one `vm` context with **permissive** fakes. `Code.gs:5-10, 67` read properties at load, so a strict
  tripwire on those files would always fail.
- It then evaluates `AddrConfirm.gs` with the **tripwire armed**: an arm/disarm flag on the **same** fake
  objects makes every service method throw (R2-V: `SP` is captured at load, so services are never swapped).
- **Second, isolated load:** `AddrConfirm.gs` alone, in an empty context, must not throw. This catches a
  top-level reference to `CONFIG` or `SHIP_*` that the shared load would hide.
- **Bindings:** `SP` and `CONFIG` are lexical `const`s. Tests read them via
  `vm.runInContext('CONFIG', ctx)`, mutate the **one** fake property store captured at load, and never
  swap services.

**Fakes (V-7).** Each fake models the behavior below; behaviors marked `[RECALLED]` are only observed live
(§3.4).

| Fake | Fidelity requirement |
|---|---|
| Sheet `setValue(s)` | On a cell **not** formatted `@`, coerces numeric-looking strings to numbers and date-like strings to Dates `[RECALLED]`. These rules are a guess; the §3.4 live ZIP row is their only validation |
| Sheet `setNumberFormat` | **Does not convert values already stored** (spec R7). Otherwise the numeric-ZIP fixtures go vacuous after shaping |
| Sheet `getRange` | Throws beyond `getMaxColumns()` `[RECALLED]` |
| `Utilities.computeHmacSha256Signature` | Returns **signed** bytes (`ShipPrefs.gs:67`) |
| `Utilities.formatDate` | Implements only the pattern letters D1 uses. It throws on any other, including `YYYY` (week-year) |
| Clock | One fake replaces `Date` / `Date.now` inside the context. `Utilities.sleep` advances it |
| Process time zone | The harness runs with `TZ=UTC` and asserts it at start, so local-time bugs can't pass on a Central machine |
| Lock | Records held/not-held. `UrlFetchApp.fetch`, `MailApp`/`GmailApp` sends and `Utilities.sleep` **assert not held** (R0d, V-2) |
| Lock hook | Lets a test act at the instant the lock is acquired (TOCTOU, V-4) |
| `Session` | Separate settable `getActiveUser` and `getEffectiveUser` |
| Writes | A single write counter covers `setValue(s)`, `setNumberFormat`, `insertColumns*`, `insertSheet`, `appendRow`, property set/delete, sends and fetches (V-8) |

**Red controls, run and recorded before any feature test counts:**
- a fixture file with a top-level `SpreadsheetApp.getActiveSpreadsheet()` → the tripwire load fails;
- a fixture writing `'02134'` to an unformatted cell → reads back `2134`;
- a fixture formatting a date with `YYYY` → throws.

### 3.2 Requirement → observable table

**Criterion:** every P0 requirement in spec §3–§4 and A1–A10 has a row, or is listed under "live only".
Each row drives the **real** D1 through the harness. Tokens are minted by `addrToken_`. The only
independent oracle is one `node:crypto` known-answer vector.

| Req | Observable | Branch set | Would read good while broken if… → guard |
|---|---|---|---|
| R0a | Tripwire load + isolated load complete | D1 in both loads | Fakes don't throw → §3.1 control 1 |
| R0b | Top-level bindings of each of the 10 files, by a per-file isolated load + a parse covering `function`, `var/let/const` and arrows. Assert pairwise disjoint, **and** every D1 binding starts with `addr`/`ADDR_` | All 10 files | Files not loaded → assert count = 10. **Red control:** a fixture D1 that redefines `shipToken_` must fail (R2-V) |
| R0d | No "assert not held" failures | R20 loop, R20 preflight fetches, R15 tripwires, R14 Discord | Assert never wired → M13 (loop), M27 (preflight fetch under the lock) |
| R1 | **Public surface:** D1's set of top-level function-valued bindings without `_` (the §5 criterion) **equals** exactly `addrConfirmPreview`, `addrConfirmSendTest`, `addrConfirmSendLive`, `addrRevert`, `addrConfirmStatus` (R2-V-3). Each throws for a non-owner admin, `''`, and a mixed-case non-owner, and proceeds for the owner | Every wrapper | Gate only in the helper → M1, M14 |
| R1b/A2 | Refuse/proceed; the property is cleared after a run | Not armed, stale arm, armed but no `ADDR_TEST_OK`, both OK, second run refuses | Staleness unchecked → M15; `ADDR_TEST_OK` skipped → M24 |
| R2/A6 | Class | One fixture per class; a paid+reserved Mk2 pair; `fulfilled` on OMNITAG only; **all 5 adjacent precedence pairs of A6** (the complete criterion, R2-V-6); orphan SKU (R3); missing email/line1 (R5) | Default branch → M2; orphan omitted → M32; email check dropped → M29 |
| R3 | Orphan list in the preview | A paid row with SKU = a color name | → M32 |
| R4 | Row index | Address on row 1; on row 2 after OMNITAG; no ship name | Always rows[0] → M28 |
| R6/R7 | Columns/headers/format created; `'02134'` survives a write | maxColumns 26 / 29 / 31; existing headers kept | Format step dropped → M16; header/column step dropped → M30 |
| R7b/A9/A5 | Normalized value + class; an alert row with the old/new values is written **before** the Y write (asserted from the recorded call order) | Number of 5/4/3/2/1 digits; 4-digit **string**; ZIP+4 text; 9 digits without a dash; intl number; Date cell; PR `901` | Pad all lengths → M3; pad strings too → M26; Y written first → M25 |
| R11 | `invalid` after the hard expiry | now = deadline + 7 d + 1 s | → M31 |
| A3 | **Harness gate:** sha256 of D1 with the `ADDR_BUILD` line blanked (exact rule: the line matching `^var ADDR_BUILD = '[0-9a-f]{12}';$` is replaced by `var ADDR_BUILD = '';`), first 12 hex, **equals** the constant. Every wrapper logs it; `addr_get` returns it | Unedited; **red control:** one byte of D1 edited without updating the constant → fails | A constant compared with itself is always green, which is why the hash is recomputed (R2-V, HIGH) |
| A4 | Preflight abort | Page body has `const EXEC_URL = '<prop>'` (passes); URL only in a comment (aborts); different URL (aborts) | Substring match → the comment case |
| R8 | Email HTML | `<script>` in the name, color and line2 fields; request carries an email (ignored; col D used) | Missing escape → M17 |
| R9 | `addr_get`: write counter = 0, lock never taken | Valid request | Writes on GET → M18 |
| R10/R11 | Deadline ISO + display; `editable`; **confirm and update refused** after the deadline but before the hard expiry; `invalid` after expiry | Z at 23:59 Central (discriminating; 00:00 does not discriminate); `ADDR_TZ=America/Los_Angeles` | UTC date math → M19 |
| R12/A8 | Gate accept/reject; secret unchanged | Live/test token crosses; **same-length** token with one wrong character; secret missing; secret present → sender does not rewrite it | Regeneration → M20 |
| R12b | Link prefix = the github.io default | Default and override | — |
| R13/A1 | Byte-identical `invalid` | 8 conditions (7 + `ADDR_HALT`) × 3 endpoints; `test=1` + a code only in live Orders | Missing AD check → M10 |
| R14 | S–Y/AC/AB/AE/alerts + answers | Every validation branch (p1 list + VI + PR blank state); `tryLock` false; a throw inside → lock released; cap: 9 customer + 3 reverts allowed, 10 customer refused; recent owner revert ≠ cooldown; at 40 lines a customer edit is refused and a revert still appends, AC line 1 intact; honeypot; **TOCTOU: the lock hook injects a customer AC line / sets AD → wait / invalid** (V-4) | Pre-lock decision → M5 |
| R15 | Alert cells, sends, Discord body | p1 list + 11th change (cap → "email NOT sent"); key is `addr_email_meta_*`; `@everyone` and `https://` sanitized | Early return → M7 |
| R18 | Write counter = 0; log lines, including the **live Z-set count** | Full fixture; one fixture with 2 live rows that have Z set → the log line reads `2` | Preview shapes the sheet → M11 (preview calls the R7 shaping) |
| R19 | Refusals | Bad row placed **last**; codes not starting `TEST`; a code also in Orders | First row only → M21 |
| R20/R19/A1 | Sends, Z, stop reason; secret creation | p1 list + `ADDR_HALT` → **both** senders refuse; `ADDR_HALT` + secret missing → **no secret created** (R2-V A1) | Time measured after the preflight → M9; sender ignores halt → M23 |
| R21 | S–Y, AC, AB; AD/AE unchanged; properties deleted **even when the restore throws** | `original`; ISO; second run no-op; target == current; TEST↔live mismatch in both directions | Last-entry restore → M8 |
| R16, R17 | Page gate (§3.3) + live | — | — |

**Live only** (`CANNOT SABOTAGE` in the harness; observed in §3.4): R0c, the real coercion, quota, CORS,
`google.script.run` exposure, the real `getActiveUser`, the Gmail render.

### 3.3 Page gate (D3) (V-10)

The gate:
- strips comments first;
- syntax-checks each inline `<script>` with `new Function`;
- **origin allowlist:** every URL-ish token (`https?:`, protocol-relative `//`, `@import`, `<link href>`,
  `src=`) must be the dedicated `/exec` origin, or `script.google(usercontent).com` **inside the CSP
  meta** (as at `shipping.html:6`);
- asserts 0 occurrences of `innerHTML`, `outerHTML`, `insertAdjacentHTML` and `document.write`;
- asserts `textContent` assignments ≥ the number of dynamic fields (a positive count);
- asserts `replaceState` and `no-referrer` are present.

It must first go **red** on a fixture page that contains `innerHTML` and a Google Fonts `@import`.

### 3.4 Live runtime evidence (Gate 3 exit)

Each check records its **stimulus-landed** control and its **other-verdict** control in the **same
session**. Raw evidence goes to `gas-tests/evidence/2026-11-28-<check>.txt`, one file per check, never
overwritten.

| Check | Stimulus landed | Other verdict |
|---|---|---|
| Correct | New AC line, AB, alert row `yes/yes`, email at the plus-alias, Discord ping | Cross-region → refused **and** S–Y byte-identical; tampered token → `invalid` |
| Confirm | AA set | Opening the link alone → AA blank |
| Revert | `original` restored; `owner-revert` AC line; AB changed | Second Run → nothing changes |
| Freeze | AD set → `invalid` | The same link answers valid immediately **before** AD is set and **after** AD is cleared |
| Halt (A1, R2-V) | `ADDR_HALT` set → a valid link answers `invalid` **and** the test sender refuses | Cleared → the same link answers valid again |
| ZIP | The preview logs the seeded Y as `typeof number` (`2134`); afterwards the preview logs Y as `typeof string` `'02134'` (an **asserting read**, not a displayed value), and the email shows `02134` | A seeded `12` → `needs-manual`, not emailed |
| Page states | Read-only and expired states reached by seeding Z = now−8 d and now−15 d | Z = now → the editable state |
| Test/live split | A test link **without** `test=1` → `invalid` | The same link **with** `test=1` → valid |
| Third parties | Network panel: the page fetches nothing but the `/exec` origin | The `/exec` fetch is visible in the same capture, so the capture works |
| Build | `addr_get` returns `ADDR_BUILD` = the reviewed local value | Mismatch detection is proven by the harness A3 red control (the live side only reads the value) |

## 4. Sabotage plan

**Rules (V-9):**
- Every mutation is applied to a **copy** of D1, never to D1 itself.
- The runner asserts the copy **loads**.
- The mutation must have landed: the anchor is absent.
- The red must appear in the named requirement's tests, not elsewhere.
- The runner logs the copy's path and sha.
- The runner refuses to give a verdict unless the unmutated suite is green in the same run.

| ID | Mutation | Requirement |
|---|---|---|
| M1 | `addrRequireOwner_` uses `getEffectiveUser` | R1 |
| M2 | Drop the `partially_refunded` → check-stripe branch | R2 |
| M3 | Pad when `len < 5` | R7b |
| M4 | Drop the `live:`/`test:` token segment | R12 |
| M5 | Make the cooldown decision from pre-lock data | R14 (TOCTOU test) |
| M6 | Region rule compares the new country to itself | R14 |
| M7 | Tripwires return when the alert append throws | R15 |
| M8 | Revert target = the last AC entry | R21 |
| M9 | Time budget starts after the preflight | R20 |
| M10 | Gate omits the AD check | R13/R22 |
| M11 | Preview calls the R7 shaping step | R18 |
| M12 | Page: one `textContent` → `innerHTML` | R17 |
| M13 | Wrap the R20 send loop in the lock | R0d |
| M14 | Delete the guard line from `addrRevert` | R1 |
| M15 | Skip the `ADDR_SEND_ARMED` staleness check | R1b |
| M16 | Drop `setNumberFormat('@')` | R7 |
| M17 | Remove one `shipEscapeHtml_` in the email | R8 |
| M18 | `addr_get` acquires the lock and writes a timestamp | R9/R13a |
| M19 | Compute the deadline date in UTC | R10 |
| M20 | The sender rewrites an existing `ADDR_SECRET` | A8 |
| M21 | The R19 refusal checks only the first row | R19 |
| M22 | Ignore `ADDR_HALT` in the gate | A1 |
| M23 | The senders ignore `ADDR_HALT` | A1 |
| M24 | Skip the `ADDR_TEST_OK` check | A2 |
| M25 | Write Y before the zip-repair alert row | A5 |
| M26 | Pad domestic **strings** too | A9 |
| M27 | Do the R20 preflight fetch while holding the lock | R0d |
| M28 | Canonical row = rows[0] always | R4 |
| M29 | `needs-manual` check ignores a missing email | R5 |
| M30 | Skip `insertColumnsAfter`/headers | R6/R7 |
| M31 | Ignore the hard expiry | R11 |
| M32 | Preview omits the orphan list | R3 |
| M33 | `addr_confirm` sets AA without re-checking the gate under the lock (TOCTOU: the lock hook sets AD) | R13b |
| M34 | A4 preflight uses a bare substring match | A4 |
| M35 | Swap two adjacent entries in the A6 precedence list | A6 |

**Red controls that are these requirements' sabotage:** R0a (§3.1 control 1); R0b (two fixtures: D1
redefines `shipToken_`, and a second fixture where another file also defines an `addrX` name, so that
disjointness alone is shown able to go red; R3-V nit); A3 (one byte edited).

**A3 hashing detail (R3-V):**
- Normalize the file to LF before matching and hashing, because the local copy sits on Windows/OneDrive.
- Exactly **one** line must match the blanking pattern; zero or two matches = `CANNOT TEST`, never pass.

**`CANNOT SABOTAGE` / process-only (recorded as such):**
- R0c and the other §3.2 live-only behaviors;
- R12b (a constant; covered by the assert);
- R16 (a transport choice; covered by the page gate's origin rule + live);
- A7 (P1; no row, accepted);
- **A10** (process: the pre-push grep in the header).

**Criterion for completeness (R3-V):**
- The runner **extracts** the P0 IDs from the spec with the regex `\*\*(R[0-9]+[a-z]?|A[0-9]+) \(P0\)`;
  the list is not typed by hand.
- It asserts the extracted count is **40**, as measured on 2026-11-28. That run found R13a, R13b and R14
  untagged and got them tagged.
- Every ID must appear in the M table, the red-controls list or the CANNOT SABOTAGE list. The runner
  prints the set difference and fails if it is not empty.
- If the count is not 40, the result is `CANNOT TEST`: the spec changed, so re-measure.

## 5. D7 (Q6 guard), outline only

It is a separate change with its own `precommit-review` and threat-pass, and its own commit and runbook.
- **Reproduction:** recipe in `gas-tests/D7-repro.md` (gitignored, A10). It is run against **both**
  deployments.
- **Enumeration criterion:** every top-level function-valued binding in all 10 files: `function x(`,
  `var/let/const x = function`, and arrow functions. A name with a trailing `_` is already uncallable from
  `google.script.run`. Each hit is either guarded or renamed with `_`. Trigger targets need a guard that
  works with no active user `[RECALLED]`; that change designs it.
- **Deploy:** New version on both deployments while HEAD has no address-confirm code (§2 step 1).

## 6. Rollback / blast radius

| Failure | Rollback |
|---|---|
| The new file breaks triggers after Save (step 4) | Delete `AddrConfirm.gs`, Save. It has no dispatch and no version yet |
| Endpoints misbehave | Set the dedicated deployment back to its recorded **post-D7** version (R2-N1) |
| **Store deployment redeployed by mistake** (R-H2) | Set the store deployment back to its recorded **post-D7** version (never the pre-D7 one, which would reopen Q6). Post-check: `store?action=addr_get` → `Unknown action` |
| Incident / bad links already sent | Set `ADDR_HALT` (A1). Then optionally delete `ADDR_SECRET`. Sent emails cannot be recalled: contact those customers by hand |
| One order compromised | Freeze (AD) + `addrRevert` (O4) |
| A bad S–Y write | Restore from AC via `addrRevert` |
| A bad ZIP repair | The alert row holds the old value (A5); restore it by hand |
| Sheet shaping (columns/headers/format) | Additive; leave it in place (A5) |
| Accidental mass send | Arming + `ADDR_TEST_OK` + Z markers (R1b, A2) |

## 7. Open items

- **Q1, Q4, R1 identity, R7b reality:** answered by the step-4 probe.
- **Q2 time zone:** default Central.
- **Q3:** the deployment IDs are recorded at step 0; the rollback versions (post-D7) are recorded at step 1.
- **The 5 editor files:** owner, step 0.

## 8. Revision note (2026-11-28, after approval; facts learned, no design change to this feature)

- **Four deployments, not two.** The owner gave the pre-D7 versions. Repo usage:

| Deployment | Pre-D7 version | Used by |
|---|---|---|
| `AKfycbwwBg…` | v75 | Run-2 pre-order API (`index.html:2115`) |
| `AKfycbyRy9S7…` | v69 | "Public": `index.html:1190`, `where/` pages (`HANDOFF.md:107`) |
| `AKfycbzkA_…` | v67 | Run-1 ship-prefs (`shipping.html:195`). This feature's dedicated deployment |
| `AKfycbxTtD…` | v44 | "Admin" fulfillment UI (`HANDOFF.md:108`) |

  Every one runs the same `doGet`, so D7 must cover **all four**. Wherever this plan says "both
  deployments", read "all four". The post-check in step 8 applies to the three that are not this
  feature's dedicated deployment.
- **D7 enumeration run** (evidence `gas-tests/evidence/2026-11-28-d7-public-functions.txt`): 79 public
  functions across the 10 files. Anonymous HtmlService surfaces: `?action=fulfill` without a key
  (`Code.gs:327-332`) and `?action=unsubscribe` (`interest.gs:170`). If the exposure reproduces, the
  worst items are forged payment (`handlePaymentSuccess` / `handleStripeWebhook` with a caller-supplied
  session), caller-priced checkout (`poCreateStripeSession` / `poLogOrder`), and attacker-written mail
  from the verified alias (`sendRunTwoOutreach`). D7 therefore gets its own short spec and review.
- **Q1 resolved:** col X = Stripe `address.country` (`orderAmounts.gs:96`, `extractShipping_`
  `:78-99`), ISO-2 `[RECALLED: Stripe format]`; the step-4 preview confirms it on real data. **Q2:** Central.
- **R0b:** with all 10 files present the collision gate runs fully (40/40, 0 skipped).

## 9. Revision note (2026-11-29, Gate 3)

- **D7 is live** on all four deployments (store versions v76 wwBg, v77 RyS7, v78 zkA_ = this feature's dedicated
  deployment, v79 xTtD). These are the §6 post-D7 rollback targets. Re-export (R2) was not needed: the editor
  holds exactly the local post-D7 files the owner pasted on 2026-11-28.
- **Working copy.** Because the owner may paste the step-4 probe build at any time, root `AddrConfirm.gs` stays
  frozen at the probe build `3bb065d8c05d` (copy `gas-tests/probe/`), and steps 5-7 were built in
  `gas-tests/wip/AddrConfirm.gs` (tests: `ADDR_SRC_OVERRIDE`, sabotage: `ADDR_WIP`). After the probe passes,
  the WIP is promoted to the root file for paste #2. The probe gate (§2 step 4) still precedes step 5's paste.
- **D2 anchor** is `Code.gs:300-301` post-D7 (not `:309-310`). Snippet: `gas-tests/D2-dispatch.txt`.
- **§3.4 ZIP row:** the live asserting read is the `zip-repair read-back <code>: typeof ... ` log line written by
  the sender after each repair (spec §9 A11), not a preview line.
- **§4 completeness** is enforced by `gas-tests/completeness.test.mjs` (40 P0 IDs, extracted). Its first run was
  red on R13a and R22; rows M10b and M36 were added.
- **Gate 3 review** (`fake-ultrareview`) and its folds are recorded in spec §9 (A11).
- **§3.1 fake row superseded (2026-11-29, spec §10 A12):** `setNumberFormat('@')` DOES convert stored numbers and
  Dates to their display text in real Sheets (owner control experiment). The fake now converts, and the sender
  repairs all lost-zero ZIPs from a pre-shape snapshot at prepare time.
- **Step 9 complete (2026-11-29)** on D1 `ADDR_BUILD a39502ca87f5`, dedicated deployment v82 (v80 r1, v81 r2 superseded). The live
  test run found two real-Sheets behaviors the fakes had wrong (plain-text format converts stored numbers; appendRow
  converts digit-only text even in a plain-text column), both fixed and re-verified live (spec §10). Every §3.4 row passed
  except the server-side cross-region refusal, which the page's region-limited country list prevents from being sent
  (covered by the harness, M6). `ADDR_TEST_OK` is set; the test tabs are deleted. Next: step 10, the live send, on the owner's go.

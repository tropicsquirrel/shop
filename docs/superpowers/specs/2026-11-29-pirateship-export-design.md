# Pirate Ship CONUS export + tracking import: design (r3, 2026-11-29)

Status: APPROVED r3 (Gate 1 closed after 3 rounds; both reviewers CLEAN). Owner answered Q1 = no,
Q2 = yes (§7); SI-R7 is therefore not built. Two reviewers: data integrity, and owner operations. §9
records what changed and why. Prior art:
`docs/superpowers/research/2026-11-29-pirateship-export-prior-art.md` (cited as PA).

## 1. Problem

The Mk2 address-confirmation emails went out on day 1 (2026-11-29), and days 2-3 follow. Once an
order's address is final, the owner buys its USPS label on Pirate Ship. To do that by hand for about
171 orders is slow and error-prone. Each customer must also get the right contents (color, plus an
Omni-Tag or not) and a tracking number.

Today nothing in the repo produces a carrier upload or records a tracking number (PA §1, searches
listed there). Pirate Ship has no API (PA §2), so the only path is a spreadsheet upload out and a
Shipments export back.

## 2. Scope (owner decisions, chat 2026-11-29)

- **In scope:** orders shipping to the 48 contiguous states plus DC ("CONUS") that contain exactly
  one Clip-Boy Mk2 and, optionally, exactly one Omni-Tag.
- **Everything else is listed, not exported.** That covers 2+ badges, 2+ Omni-Tags, AK, HI, PR, GU,
  military (AA/AE/AP) and international. Those ship by hand.
- **Batches:** each run exports everything that is eligible, past its deadline and not yet exported.
  The owner chose one file per send day, so the owner runs it once after each send day's deadline. A
  late or skipped run simply picks up more than one day's group.
- **Label note:** the color as stored, plus ` + Tag` when the order has an Omni-Tag. The owner chose
  plain text over codes.
- **Package:** 6.25 × 4.25 × 3 in. Weight is 10.5 oz for a Clip-Boy alone and 11.5 oz with an
  Omni-Tag.
- **Code location:** a new file, `ShipExport.gs`. `AddrConfirm.gs` stays untouched while the live
  send runs (PA §1). `ShipExport.gs` calls its helpers read-only.
- **Tracking emails:** sent by Pirate Ship (the "Email recipients" tickbox), not by our code
  (§7 Q2).

## 3. Definitions

- **Order:** all Orders rows sharing an order code (column I), built by `addrScanOrders_` /
  `addrBuildOrder_` (`AddrConfirm.gs:191-255`). The code is trimmed (`AddrConfirm.gs:195`).
- **Deadline:** `addrDeadlineOf_(order)` (`AddrConfirm.gs:443-448`), which is Z + 7 days, 23:59:59
  Central (`AddrConfirm.gs:154-168`). It returns null for an unparseable Z, which this spec treats as
  "not emailed".
- **Final address:** the canonical row's address (`AddrConfirm.gs:65-71`) once `now >= deadlineMs`.
  Customer edits are refused from then on (`AddrConfirm.gs:496, 539-575`). A confirm does NOT make an
  address final, because a confirmed customer can still correct it before the deadline (PA §1). The
  owner's revert tool (`addrRevert_`) can still change it later; see §6 step 4.
- **Address values:**
  - Read through `addrCurrent_(o)` (`AddrConfirm.gs:376-382`) and then `addrCmpKey_`
    (`AddrConfirm.gs:392-401`).
  - Together these trim, upper-case state/postal/country, normalize the ZIP, strip control
    characters, and undo the formula-guard apostrophe that `shipClean_` adds to values starting with
    `= + - @` (`AddrConfirm.gs:397`). Without that last step a label would print `'=Smith`.
  - Name and email come from the canonical row (S, D).
- **CONUS states:** `ADDR_US_STATES` (`AddrConfirm.gs:25-26`) minus `AK HI AA AE AP`.
  - The authority is that list. It holds the 50 USPS state codes, DC and the 3 military codes, so the
    result is 48 + DC.
  - Checked by a reviewer, and listed in the source line.
- **Mk2 quantity:** column G parsed strictly. Only `^\d+$` (or an integer number) counts. A blank or
  non-integer quantity is an item problem (SE-R2.4).
  - This differs on purpose from the Stripe webhook, which defaults blank to 1 (`Code.gs:982`) and
    from `addrItems_`'s `||0` (`AddrConfirm.gs:455`). Ambiguity excludes the order.

## 4. Requirements

Each requirement is tagged P0 (must) or P1 (should).

### Export: `shipExportPreview` (read-only) and `shipExportRun` (writes)

- **SE-R1 (P0) Owner only.**
  - Every public function in `ShipExport.gs` starts with `addrRequireOwner_()`
    (`AddrConfirm.gs:173-179`).
  - Every other top-level function ends in `_`, per the D7 rule
    (`docs/superpowers/specs/2026-11-28-d7-public-function-guard.md:72-76`). A non-`_` function is
    callable via `google.script.run` from any HtmlService page.
- **SE-R2 (P0) Classification.** Each order with a Mk2 row gets exactly ONE outcome: the first rule
  below that applies.
  1. **Already exported.** AF or AG is set on the canonical row (the row `addrBuildOrder_` picks).
     - If the order's class (`addrEligibility_`, `AddrConfirm.gs:49-62`) is `eligible` or `packed`,
       it is counted as "already exported". `packed` is the normal state once the owner marks a
       shipped box with the Fulfill terminal (`AddrConfirm.gs:58`).
     - Any other class is LISTED as "exported, now <class>", for example `exported, now refunded`.
       This warns the owner not to buy, or to void, a label for an order that changed after export.
     - An order frozen (AD) after export, with no label yet, is LISTED as `exported, now frozen`
       (A1.2).
     - The SE-R5 "marked" states override the "already exported" count for that order.
  2. **Not eligible:** class is not `eligible`. The reason is the class: `unpaid`, `refunded`,
     `check-stripe`, `packed`, or `unknown-status`.
  3. **Not emailed or not final:** Z unset or unparseable gives "not emailed". `now < deadlineMs`
     gives "deadline not passed".
  4. **Items.** The order is excluded unless all of these hold:
     - exactly one Mk2 row has quantity 1, and every other Mk2 row has quantity 0;
     - every quantity parses strictly (§3);
     - every `OMNITAG` row with quantity > 0 is `paid`, and their total is 0 or 1;
     - no row has a SKU other than the two Mk2 SKUs and `OMNITAG`.
     The reason names which condition failed: `2+ badges`, `2+ tags`, `tag not paid`,
     `bad quantity`, `other items`.
  5. **Frozen:** AD is set.
  6. **Address problem:** `order.reasons` is not empty (`AddrConfirm.gs:242-252`).
  7. **Not CONUS:** country is not `US`, or the state is not a CONUS state. The reason carries the
     state or country code.
  8. **ZIP:** the normalized ZIP does not match `^\d{5}(-\d{4})?$`.
  9. **Stamp:** the color from the quantity-1 Mk2 row, stripped (`addrStrip_`,
     `AddrConfirm.gs:100-103`), is empty, or the stamp text (SE-R4) is over 25 characters.
  10. Otherwise the order is **exported**.
- **SE-R3 (P0) Excluded list.**
  - `shipExportRun` writes a tab `<upload tab name>_excluded`. It has one row per listed order: order
    code, canonical Orders row number, state or country code, reason, and an items summary
    (for example `Black ×2, Tag ×1`).
  - No street address, name or email is included. The row number lets the owner find the order
    for hand-shipping.
  - `shipExportPreview` logs the same lines and writes nothing.
- **SE-R4 (P0) Upload tab.** Columns, in this order:
  - `Order ID`: order code.
  - `Name`, `Address Line 1`, `Address Line 2`, `City`, `State`, `Zip`, `Country` (`US`): from §3.
  - `Email`: D.
  - `Rubber Stamp 1`: color, plus ` + Tag` when there is one Omni-Tag.
  - `Weight (oz)`: `10.5`, or `11.5` with a Tag.
  - `Length` `6.25`, `Width` `4.25`, `Height` `3`.

  One header row, no blank rows or columns (PA §2). Every non-numeric column is formatted `@` before
  writing, so ZIPs, codes and values starting with `=` stay literal text. The four numbers are
  constants defined in one place.
- **SE-R5 (P0) Build, verify, mark, publish.** This order prevents both double-exports and silent
  drops.
  The script lock is held from step 1 through step 5.

  1. Acquire the lock, re-read Orders and classify.
  2. Build the upload into a new tab `PirateShip_build_<yyyy-MM-dd_HHmmss>` (Central). If a tab with
     that name or the final name already exists, refuse before writing anything.
  3. Read the build tab back with `getDisplayValues()`. Assert that the row count equals the export
     count, and that the `Order ID` column equals the exported code list exactly, in order. On a
     mismatch, delete the build tab and refuse.
  4. Write AF = the final tab name `PirateShip_<yyyy-MM-dd_HHmmss>` on each exported order's
     canonical row. This is one `setValue` per row, because the rows are not contiguous.
  5. Rename the build tab to the final name, then write the excluded tab.

  A crash at any step leaves one of the states below. The next preview and run REPORT each one, per
  order. The two "marked" checks apply only to orders with AF set AND AG empty. Once AG holds a
  tracking number the tab has done its job, so deleting it after a successful import (§6 step 7)
  never raises a warning.
  - **A `PirateShip_build_*` tab:** a leftover, never to be uploaded. The warning names any orders
    in it that carry a mark. With no marks, those orders export again normally.
  - **The excluded tab failed:** it is a report only, regenerated by every run, so nothing is lost.
  - **AF set, but the tab it names is missing:** "marked, tab missing".
  - **AF set, and the tab exists, but its `Order ID` column lacks the code:** "marked, not in tab".

  The owner's remedy for both "marked" states is to clear AF on those rows (§6). Runbook rule: never
  rename or edit a `PirateShip_` tab, because a rename shows up as "tab missing".
- **SE-R6 (P0) Columns AF-AH.**
  - Before any write:
    - widen Orders to at least 34 columns. `addrEnsureCols_` guarantees only 31
      (`AddrConfirm.gs:31, 749-751`);
    - set `@` on the whole of AF:AH;
    - fill only empty headers with `Ship_Export_Tab`, `Tracking_Number`, `Label_Created`.
  - Nothing at or before column AE is written (Status only if Q1 = yes).
  - AF holds a tab name. That is why it is renamed from the "Ship_Exported_At" discussed in chat;
    the timestamp is part of the name.
- **SE-R7 (P0) Logged summary.** The owner runs from the editor, where return values are not shown.
  So each function `Logger.log`s:
  - its build id;
  - counts per outcome;
  - every "marked" and "exported, now <class>" warning;
  - a final `NEXT:` line naming the exact tab to download.
  
  No street addresses or emails go in the log. Order codes and reasons are allowed, because the log
  is owner-only.

### Import: `shipImportTracking` (writes)

- **SI-R1 (P0) Owner only,** as SE-R1.
- **SI-R2 (P0) Input.**
  - Tab `PirateShip_Import`, read with `getDisplayValues()`, plus `getValues()` for the type check in
    SI-R3.3.
  - Columns are found by exact header. It refuses, naming the missing columns, unless `Order ID`,
    `Tracking Number`, `Status`, `Created Date` and `Zipcode` are present.
- **SI-R3 (P0) Whole-import refusals.** Nothing is written when any of these holds:
  1. The tab is missing.
  2. No row has a non-empty `Order ID`. A "0 matched" result would be false.
  3. Any non-empty `Tracking Number` cell is a number, not text, because digits are already lost.
     The message gives the text-preserving import steps (§6).
- **SI-R4 (P0) Per-row outcomes.**
  - Order ID is matched as `trim().toUpperCase()` against order codes.
  - Rows whose `Status` is not exactly `Purchased` are counted per status value, and never written.
  - Each `Purchased` row gets exactly one outcome:
    - `no order id`: Order ID is empty.
    - `no tracking`: Tracking Number is empty.
    - `unknown order`: the code is not on Orders.
    - `duplicate label`: two or more `Purchased` rows share the code. All of them get this outcome.
    - `never exported`: AF is empty.
    - `zip mismatch`: the first 5 digits of `Zipcode` differ from the order's ZIP. A digit-only
      value under 5 characters is left-padded with zeros before comparing.
    - `conflict`: AG already holds a different number.
    - `no-op`: AG already holds the same number.
    - `written`: AG = Tracking Number, AH = Created Date (display text), and a read-back asserts both
      are strings equal to the input.
    - `write failed`: the read-back assertion failed. This is a loud warning, because AG may be
      half-written; the owner checks the row by hand.
  - A `written` or `no-op` order whose class is neither `eligible` nor `packed` also gets the warning
    `label for <class> order`.
- **SI-R5 (P0) Not-yet-labelled report.** Every order with AF set and AG empty after the import is
  listed as "exported, no label yet", so a forgotten or voided label shows up.
- **SI-R6 (P0) Report.**
  - A tab `PirateShip_ImportReport_<ts>` with order code, outcome and warning, plus the logged counts
    (SE-R7 rules).
  - No addresses.
- **SI-R7 (P1, only if Q1 = yes) Mark fulfilled.**
  - For each `written` OR `no-op` order, set every `paid` row of the code to `fulfilled`, the same
    write as `Code.gs:877-883`.
  - This is idempotent, so a re-import repairs a crash between the AG write and the status write.

### Both

- **SB-R1 (P0) Locking.** Every Orders write happens under `LockService.getScriptLock()`, with a
  re-read after the lock is acquired. There is no email or network call under the lock (AddrConfirm
  R0d).
- **SB-R2 (P0) Text stays text.**
  - The `@` format goes on before the value.
  - Writes use `setValue`/`setValues`, never `appendRow`.
  - Reason: `appendRow` turns digit-only text into numbers even in `@` columns, and setting `@` over
    a stored number converts it to its displayed text. Both were observed live on 2026-11-29 (spec
    A12, `docs/superpowers/specs/2026-11-28-mk2-address-confirm-design.md` §10).
- **SB-R3 (P0) Test mode.**
  - `shipExportRunTest` / `shipImportTrackingTest` work only on `Orders_ShipTEST` and `TEST_` tabs.
  - They refuse unless every row's code starts with `TEST` and every email is an owner alias, as
    `addrTestTabProblems_` does (`AddrConfirm.gs:825-850`).
  - Reason (kept at P0 despite the review): the two Sheets coercion facts in SB-R2 were found only by
    a live test-tab run, not by local fakes.
  - The preview needs no twin.
  - Each twin and its live function call ONE shared implementation, with the sheet name and tab
    prefix passed in. A copy would let the test pass while the live path differs.

## 5. Non-goals

- Shipping anything outside CONUS single-badge orders.
- Sending any email.
- Buying labels, or any call to Pirate Ship.
- Changing `AddrConfirm.gs`, `Code.gs` or any deployment. Editor runs use HEAD, so a paste plus Save
  is enough.
- Packing lists or insurance.
- An automatic cleanup function. Tabs are deleted by hand (§6 step 7).

## 6. Owner procedure (goes into gas-tests/RUNBOOK.md at Gate 3)

1. **Export.** Run `shipExportPreview`, then `shipExportRun`. Open the SEPARATE one-sheet spreadsheet
   linked on the `NEXT:` line and download THAT with File > Download > Microsoft Excel (.xlsx), not
   CSV: xlsx keeps text cells as text.
   - **Never download the store spreadsheet itself.** Its .xlsx contains every tab, Orders included
     (amendment A1).
   - After uploading, delete the separate file from Drive.
2. **Upload** at https://ship.pirateship.com. Before buying:
   - Map every column: Name, Address Line 1, Address Line 2, City, State, Zip and Country to their
     address fields; Email to Email (the tracking email needs it); Order ID to Order ID; Rubber
     Stamp 1 to Rubber Stamp 1; Weight (oz) to the **ounces** Override (not pounds); and
     Length/Width/Height to the Override fields. Whether Pirate Ship remembers this mapping for the
     next upload is not documented, so check it each time.
   - Choose the package type and service in the upload dialog (one per upload).
   - Tick **Email recipients**. Pirate Ship cannot add the email after purchase
     (https://support.pirateship.com/en/articles/1068458-does-pirate-ship-email-the-tracking-number-to-my-recipient).
   - On the first batch, open one shipment's details. Check that the weight shows 10.5 or 11.5 oz and
     that the stamp text is right.
3. **Import.** In the Shipments grid, show the columns Order ID, Tracking Number, Status, Created
   Date and Zipcode, then Export. In Sheets: File > Import > Upload the .xlsx > Insert new sheet(s).
   Rename the new tab to `PirateShip_Import` (delete any older one first). Run `shipImportTracking`.
   If the export ever comes as CSV instead, untick "Convert text to numbers, dates and formulas"
   in the import dialog; otherwise the import refuses (SI-R3.3).
4. **Re-label or re-export one order.** Void the label in Pirate Ship. Clear that order's AF, AG and AH.
   The next export includes it again.
   - The same applies after an owner revert (`addrRevert`) changes an exported address. The import
     ZIP check catches only ZIP changes.
5. **Warnings to act on:**
   - `exported, now <class>`: void or don't buy that label.
   - `marked, tab missing` and `marked, not in tab`: clear AF, delete any `PirateShip_build_*` tab,
     re-export.
   - `exported, no label yet`: buy the label, or hand-ship the order.
   - `duplicate label`: usually a voided label next to its replacement. Delete the voided row from
     `PirateShip_Import` by hand, then run the import again.
6. **Never** rename or edit `PirateShip_` tabs. Upload only the tab named on the `NEXT:` line, and
   never a `PirateShip_build_*` tab; delete build tabs.
7. **Cleanup.** After the import shows every exported order `written`, delete that batch's
   `PirateShip_*` and `PirateShip_Import` tabs. They hold names, addresses and emails. Sheets version
   history keeps a copy.

## 7. Owner answers (2026-11-29)

- **Q1: NO.** The import never changes Status, so SI-R7 is out of scope. The owner marks hand-offs
  with the Fulfill terminal.
- **Q2: YES.** Pirate Ship sends the tracking emails. The owner has made a tracking-email template
  named `Clip-Boy Mk2` and set it as the default. §6 step 2 still requires ticking Email recipients
  on each upload.

The questions as they were asked:

- **Q1. Mark `fulfilled` on import (SI-R7)?**
  - Recommendation now: **no** (changed after review).
  - A bought label is not a packed or handed-over box, and AG already records shipment.
  - The address link is already closed by then: the export waits for the deadline, after which edits
    are refused.
  - If wanted, mark at hand-off with the Fulfill terminal instead.
- **Q2. Tracking email from Pirate Ship?**
  - Recommendation: yes, and customize it at https://ship.pirateship.com/settings/tracking.
  - The fallback is a separate spec to email from Apps Script, which uses the Gmail quota
    (about 100/day `[RECALLED]`).

## 8. Assumptions to check on the first real batch `[UNVERIFIED]`

Each one either fails safe or is checked in §6.

- **A-1.** An uploaded Order ID comes back unchanged in the Shipments export. If not, SI-R3.2
  refuses the import.
- **A-2.** A bought label has `Status` = `Purchased`. The owner's screenshot shows "Purchased". Any
  other value is counted, never written, so a wrong guess leaves AG empty and SI-R5 lists those
  orders.
- **A-3.** Rubber Stamp 1 prints on the USPS label, and holds 25 characters. Checked at §6 step 2.
  The longest current stamp is `Space Badge + Tag` (17).
- **A-4.** File > Import of the export .xlsx keeps Tracking Number as text. If not, SI-R3.3 refuses.
- **A-5.** Pirate Ship keeps a leading-zero ZIP from an xlsx text cell. Checked at §6 step 2 on a 0xxxx
  order if the batch has one.
- **A-6.** "Weight (oz)" can be mapped to an ounces override. The support page allows ounces or
  pounds columns
  (https://support.pirateship.com/en/articles/2797613-how-do-i-upload-a-spreadsheet-with-different-weights-and-dimensions).
  Checked at §6 step 2.

- **A-7.** A voided label's `Status` is not `Purchased`. If it is, the replacement label gives
  `duplicate label`, which §6 step 5 resolves by hand. Checked at the first void.

## 9. Revision notes

### A1: Gate 3 review amendments (2026-11-30)

The Gate 3 review was a fake-ultrareview workflow with 4 lenses, a coherence pass, a threat pass,
verification, and a confirmation pass on the folds. These amendments record what the code does
after the folds.

- **A1.1 Separate upload file** (review PF-1/OPS-1, HIGH; the owner chose this option on
  2026-11-30).
  - The finding: Sheets' File > Download > .xlsx exports EVERY tab `[RECALLED, unverified locally;
    checked at the rehearsal]`. Downloading the store spreadsheet would therefore send all of Orders
    to Pirate Ship.
  - What the code now does: after the lock is released, `shipExportRun` also creates a NEW one-sheet
    spreadsheet named like the upload tab, holding only the upload rows (text columns `@`). It reads
    the file back and logs its link on the `NEXT:` line.
  - If creating the file fails, the tab and the marks stay, and the log says to copy the tab to a new
    spreadsheet by hand. If the file was created and a later step failed, the warning also gives the
    partial file's link, so the owner can delete it (it holds addresses).
  - A crash between the lock release and the file step leaves the tab and marks but no `NEXT:` line.
    The next run reports "already exported", and the owner copies the tab by hand.
  - The upload tab in the store spreadsheet stays as the record the SE-R5 checks read.
  - New assumption **A-10:** `SpreadsheetApp.create` needs no permission beyond the ones the project
    already has `[UNVERIFIED]`. If Google asks, the owner approves it once at the rehearsal.
- **A1.2 SE-R2 rule 1 sub-outcome** (TP-1). An exported order (AF set, AG empty, tab present with
  its code) whose AD freeze was set afterwards is LISTED as `exported, now frozen`, a warning,
  instead of being counted as already exported.
- **A1.3 SI-R6 report name** (TP-2). The import claims its report-tab name BEFORE any write, so a
  collision refuses with nothing changed.
- **A1.4 SE-R3 wording.** "Regenerated every run" means every run that exports at least one order.
  A run with nothing to export writes no tabs.
- **A1.6 Rehearsal 1 findings** (live, 2026-11-29, spreadsheet copy with synthetic rows).
  - (a) `setValues` turns a string starting with `=` into a FORMULA even in a `@` cell. The test name
    `=Rehearsal Four` showed `#ERROR!`. Every text upload value starting with `=`, `+` or `-` now gets
    one leading space (` =Rehearsal Four`), so it is always stored as text.
  - (b) SE-R5 step 3, and the separate file's check, now compare EVERY text cell of every row with what
    was meant. Before, they compared only the Order ID column, which is how the formula went unnoticed.
  - (c) The separate file formats only its data rows. Formatting all 1000 rows carried formatted blank
    rows into the .xlsx, and Pirate Ship rejects blank rows.
  - Also observed: the downloaded .xlsx had ONE sheet, ZIP `02904` arrived as text, and the weights
    arrived as numbers.
- **A1.5 Excluded tab growth** (PF-2). It grows past its 1000 default rows, as the build and report
  tabs already did.

### r3: Gate 1 round 2

Both reviewers confirmed every round-1 finding landed and accepted the two overrules. The ops
reviewer's acceptance of SB-R3 was conditional on one shared implementation, now stated.

**Folded:**
- **HIGH: cleanup collided with the orphan check.** Deleting tabs after a successful import made
  every shipped order read "marked, tab missing", and the remedy would have caused double labels.
  The "marked" checks now apply only when AG is empty.
- **MED: normally shipped orders flooded the warnings.** Once marked shipped with the Fulfill
  terminal, every order read "exported, now packed". `packed` is now counted, not listed, in both
  the export and the import warning.
- **Smaller fixes:**
  - the lock is held from step 1 through step 5;
  - the "marked" states override "already exported";
  - AF and AG are read from the canonical row;
  - a `write failed` outcome;
  - clear AH as well when re-labelling;
  - build-tab and excluded-tab crash notes;
  - the full Pirate Ship mapping list and the package/service choice;
  - the CSV import note;
  - actions for every warning;
  - A-7 (void status);
  - §2 batch wording.

### r2: Gate 1 round 1

The reviewers were a data-integrity lens and an owner-operations lens.

**Folded:**
- **Marks, crashes and tab names.**
  - The tab name had minute resolution, so two runs in one minute collided.
  - A crash could leave a half-written tab with every mark valid, which nothing detected.
  - A lost upload had no path back.
  - Fix: build, verify, mark, publish, with a per-order orphan check and a defined remedy (SE-R5,
    §6 step 4).
- **Order already exported, then changed.** The "already exported" test came last, so an exported
  order that was later refunded was reported only as `refunded`. The test now runs first and warns.
  The import warns too.
- **Address values** now go through `addrCurrent_` + `addrCmpKey_`. Raw columns would have printed
  the formula-guard apostrophe on labels.
- **Column width.** Orders may have exactly 31 columns, so the file widens it to 34 and sets `@` on
  AF:AH.
- **Item rules.** These are now strict: one qty-1 Mk2 row, a strict quantity parse, and a non-paid
  OMNITAG row excludes the order instead of quietly dropping the Tag.
- **Import reading:**
  - display values for Created Date and Zipcode;
  - a padded ZIP compare;
  - trim and upper-case on Order ID;
  - per-row outcomes for no tracking, no order id, duplicate, and non-Purchased statuses (counted);
  - the "exported, no label yet" report.
- **Excluded tab** now defined, with the Orders row number.
- **Logging.** Results go to the log with a `NEXT:` line, because an editor Run shows no return
  value.
- **Owner procedure** added: xlsx download, ounces mapping, Email recipients, import steps,
  re-label, cleanup.
- **AF header** renamed `Ship_Export_Tab`, and AH renamed `Label_Created`, because those are what
  they hold.
- **§2** reworded to match the deadline-based selection.

**Changed recommendation:** Q1 is now "no". The reviewer's point: a bought label is not a shipped
box, and the deadline gate already closes the link. If the owner still wants it, it applies to
`written` and `no-op` orders, so it is crash-repairable.

**Overruled:**
- **Demoting test mode (SB-R3) to P1.** Kept at P0, because the live test tab is what caught both
  real Sheets coercion bugs last time.
- **Overflowing long stamps into Rubber Stamp 2.** Kept as an exclusion: no current color comes
  close to 25 characters, and an exclusion is visible while an overflow is not.

**Noted, not changed:**
- **A late Stripe webhook replay** on a `fulfilled` row resets it to `paid` (`Code.gs:979` skips only
  `paid`). This is pre-existing with the Fulfill terminal. It matters only if Q1 = yes.

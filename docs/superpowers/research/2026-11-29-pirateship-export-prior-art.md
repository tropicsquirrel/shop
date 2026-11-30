# Prior art: Pirate Ship CONUS export + tracking import (Gate 0, 2026-11-29)

Goal: turn the Mk2 orders whose address is final into a Pirate Ship spreadsheet upload, then bring
the tracking numbers back onto Orders. This note records what was searched and what exists.

## 1. This repo (searched first)

Searches run (ripgrep over `*.gs` / `*.html` at the repo root, plus `git log --all -i --grep` for
track, pirate, label, fulfil, export):

- `(?i)tracking|pirate|label|csv` over `*.gs`: no shipping-label, tracking-number or CSV code. Hits
  are visit tracking (`Code.gs:226`), Stripe dropdown labels (`Code.gs:687-715`), time-zone labels
  (`AddrConfirm.gs:43,162`) and the address-revert label (`AddrConfirm.gs:1064-1113`).
- `(?i)export|download|spreadsheet|insertSheet` over `*.gs`: no export code. `insertSheet` is used to
  create helper tabs (`AddrConfirm.gs:739-744`, `ShipPrefs.gs:187-189`, `interest.gs:14-17`).
- git history: no commit about labels, tracking or Pirate Ship.

So nothing in the repo produces a carrier upload or records tracking numbers.

What exists and should be **reused, not rewritten**. `ShipExport.gs` would live in the same Apps
Script project, so these globals can be called directly:

- **Order scan.** `addrScanOrders_` (`AddrConfirm.gs:191-220`) groups Orders rows by order code.
  `addrBuildOrder_` (`AddrConfirm.gs:225-255`) applies to each order:
  - eligibility (`addrEligibility_`, `AddrConfirm.gs:49-62`, giving `eligible` / `packed` /
    `refunded` / `check-stripe` / ...);
  - the canonical address row (`AddrConfirm.gs:65-71`);
  - the region (`AddrConfirm.gs:93-98`);
  - postal normalization (`AddrConfirm.gs:77-90`);
  - the frozen flag from column AD (`AddrConfirm.gs:239`).
- **Items.** `addrItems_` (`AddrConfirm.gs:451-466`) gives color × qty across the Mk2 rows, plus the
  Omni-Tag count.
- **Deadline.** `addrDeadlineOf_` / `addrDeadline_` (`AddrConfirm.gs:154-168, 443-448`): Z + 7 days,
  23:59 Central.
- **Owner gate.** `addrRequireOwner_` (`AddrConfirm.gs:173-179`).
- **State list.** `ADDR_US_STATES` (`AddrConfirm.gs:25-26`) holds the 50 states, DC and the military
  codes. CONUS is that list minus AK, HI, AA, AE and AP.
- **Column map.** `ADDR_C` (`AddrConfirm.gs:28-30`). Orders currently ends at AE (`ADDR_MIN_COLS = 31`,
  `AddrConfirm.gs:31`).

Facts this design rests on:

- **When the address is final.** Customer edits are allowed only while `now < deadlineMs`
  (`AddrConfirm.gs:496`, `editable`, enforced at `:539, :544, :565, :575`). A customer who CONFIRMED
  can still correct the address until the deadline. So the address is final at the deadline, not at
  the confirm. The export must gate on the deadline alone.
- **What `fulfilled` does.** The Fulfill terminal's `fulfillConfirm` (`Code.gs:862-888`) sets every
  `paid` row of a code to `fulfilled`. AddrConfirm treats any `fulfilled` row as `packed`
  (`AddrConfirm.gs:58`), and `packed` fails the page gate (`eligible` is required, `AddrConfirm.gs:488,494`).
  So marking an order fulfilled also shuts its address link.
- **Other readers of `fulfilled`** treat it the same as `paid`: `helpers.gs:13`, `orderAmounts.gs:42`,
  `preorder.gs:136,477,504`, and the refund sync `Code.gs:1609,1692`.
- **Live sender.** `addrConfirmSendLive` runs from the editor, on HEAD. Days 2-3 are still to run, so
  `AddrConfirm.gs` must not change during the rollout. New code goes in a separate file.

## 2. Pirate Ship (the service we upload to)

Read 2026-11-29 by fetch agents. Pirate Ship has no API ("Pirate Ship doesn't offer an API.",
https://support.pirateship.com/en/articles/2309246-does-pirate-ship-have-an-api).

- **Upload.**
  - CSV, ODS, XLS or XLSX, with a header row and one column per field.
  - Columns are mapped by hand on the first upload.
  - Weight (oz or lb) and Length/Width/Height may vary per row. They are mapped to "Override".
  - Package type, extra services and customs are one per upload.
  - Blank rows or columns cause "Address Data is Incomplete".
  - Sources: https://support.pirateship.com/en/articles/1068428-how-do-i-upload-address-spreadsheets-into-pirate-ship
    and https://support.pirateship.com/en/articles/2797613-how-do-i-upload-a-spreadsheet-with-different-weights-and-dimensions
- **Rubber Stamps.**
  - A spreadsheet can map to "the three Rubber Stamp fields". They print near the recipient on USPS
    labels.
  - USPS allows up to 4 lines of 25 characters. Text is cut off on spreadsheet import.
  - Not on USPS international labels. Not on UPS Ground Saver.
  - Source: https://support.pirateship.com/en/articles/1804193-what-are-rubber-stamps-and-how-do-i-use-them
- **Tracking emails.**
  - Pirate Ship emails recipients the tracking number when the upload has an email column and "Email
    recipients" is ticked.
  - The template is customizable at Settings > Tracking Emails.
  - Sources: https://support.pirateship.com/en/articles/1068458-does-pirate-ship-email-the-tracking-number-to-my-recipient
    and https://support.pirateship.com/en/articles/2360929-can-i-customize-my-tracking-emails
- **Shipment export.** The Shipments grid has an Export button, and its columns are chosen in the
  grid (https://support.pirateship.com/en/articles/4143612-can-i-export-a-report-of-my-shipment-history).

**Observed:** the owner's real export, 21 shipments (`gas-tests/evidence/2026-11-29-pirateship-shipments-export.xlsx`,
gitignored PII; inspected only as redacted value shapes).

- **Header (23 columns, exact):**
  `Created Date, Recipient, Email, Tracking Number, Cost, Status, Batch, Label Size, Saved Package,
  Ship From, Tracking Status, Address Line 1, Address Line 2, City, State, Zipcode, Country, Carrier,
  Service, Order ID, Rubber Stamp 1, Rubber Stamp 2, Rubber Stamp 3`
- `Tracking Number`, `Zipcode` and `Order ID` are strings. `Created Date` is a string such as
  `MM/DD/YY h:mm AM`, not a date.
- `Order ID` is filled on 13 of 21 rows, all from spreadsheet batches. Its values are shaped like a
  SKU (`aa99-aaa`), so Run 1 seems to have mapped a product code there, not an order code
  `[INFERRED from shape]`.
- `Email` and the three Rubber Stamp columns are empty on all 21 rows.
- **Not yet observed:** whether a value uploaded into Order ID or a Rubber Stamp comes back unchanged
  in this export. That is the first real-batch check.

## 3. Conclusion

Nothing does this today. Build it, reusing the AddrConfirm order scan, deadline, owner gate and
item counting as listed above, in a new `ShipExport.gs`. Steal Pirate Ship's own tracking email
rather than sending one from Apps Script; this also avoids the Gmail quota. Avoid editing
`AddrConfirm.gs` while the live send is running.

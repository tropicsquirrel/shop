# D7 guard and Mk2 address-confirmation rollout: evidence summary (2026-11-28/29)

This is a sanitized summary of the raw evidence in `gas-tests/evidence/` (gitignored). The raw files stay off
this public repo because several contain customer names, addresses, emails or order codes. Each section names
the raw files it summarizes.

## D7: closing anonymous `google.script.run` access (2026-11-28)

Raw: `2026-11-28-d7-*.txt`, `2026-11-29-d7-*.txt`, `d7-sabotage-*.txt`.

- **Before the fix:** reproduced on all four deployments. A signed-out visitor on the fulfill "Access Denied"
  page could call server functions, and a lookup returned "Order not found.".
- **Local verification:** 64/64 tests; 18/18 sabotage mutations caught, plus a neutral control.
- **Rollout:** all 10 files pasted, then one Save. Deployments moved v75/v69/v67/v44 to v76/v77/v78/v79.
  - All four timers ran Completed with unchanged log lines after the Save.
  - The deny and unsubscribe pages are plain text now.
  - The pre-fix stale tab and a replay of a recorded request both got "Not authorized.".
  - The owner lookup and the key-link lookup both work, and the 16 status/JSON smoke checks passed.
  - The owner-only tool refuses non-owners.
- **Not tested:** archived deployments. The UI shows only library URLs for them, and the site never linked any.
- **Stripe:** live and test secret keys rolled after the fix. The owner reviewed the logs and attributed every
  sensitive entry.

## Mk2 address confirmation, Gate 3 (2026-11-29)

Raw: `2026-11-29-step5-*`, `step6-*`, `gate3-*`, `coercion*`, `r3-*`, `completeness-*`, `sabotage-*`,
`page-sabotage-*`.

- **Read-only probe on live data:**
  - Owner identity confirmed.
  - 171 eligible orders, 0 needs-manual, 5 lost-zero US ZIPs, country codes ISO-2, quota 100.
  - Before the send, the owner hand-fixed one Mexican postal code that had lost its leading zero.
- **Local verification (final build `a39502ca87f5`):**
  - 215/215 tests.
  - 85 server and 15 page/dispatch sabotage mutations caught, each runner with a neutral control.
  - A completeness gate over all 40 P0 requirement IDs. Its first run was red on 2 IDs, which were fixed.
- **Review:**
  - The fake-ultrareview found 1 reproduced MED: overlapping live sends could double-email. It is now fixed
    with a per-order re-read plus a run marker.
  - Confirmation passes ran after every fold, the last one CLEAN.
- **Live test-tab run** (owner aliases only; the test tabs are deleted). It found two real-Sheets behaviors the
  local fakes had wrong. Both are fixed and re-verified live (spec §10):
  - Setting plain-text format converts stored numbers to their displayed text. ZIP repair is now crash-safe
    and done for the whole tab before the bulk format.
  - `appendRow` turns digit-only text into numbers even in plain-text columns. Audit rows are now written into
    cells already formatted as text.
- **Section 3.4 checks:** every check passed except one. These passed: confirm, correct (sheet, audit row,
  email, Discord), undo, freeze, halt, ZIP repair and the too-short-ZIP refusal, the page states (editable,
  read-only, expired), the test/live split, the third-party network check, and the deployed build id.
  - **Not exercised live:** the server-side cross-region refusal. The page offers only countries in the
    customer's region; the refusal is covered by a harness mutation.

## Live send, day 1 (2026-11-29, 14:57-15:00 Central)

Raw: `2026-11-29-live-send-day1.txt`.

- **Result:** sent 66, failed 0, queued 105 (stopped at the quota floor), skipped 269 (74 unpaid, 4 refunded,
  191 non-Mk2). 66 + 105 = 171 eligible.
- **ZIP repair:** all 5 predicted lost-zero ZIPs were repaired before any send, and each read back as text.
- **Deadline** for day-1 recipients: Sunday, December 6, 11:59 PM Central. Days 2-3 follow on the owner's go.

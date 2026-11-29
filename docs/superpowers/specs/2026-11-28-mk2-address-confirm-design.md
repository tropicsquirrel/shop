# Spec: Mk2 address-confirmation email

Status: **APPROVED r3** (ritual Gate 1 closed after 3 review rounds). Date: 2026-11-28.

**Review record.** Two reviewers (T: threat/fraud/privacy; P: Apps Script platform and ops), with
mediated cross-relay between them:

| Round | Reviewed | Result |
|---|---|---|
| 1 | r1 | 23 substantive findings (T-F1..F12, P-S1..S11); four found independently by both |
| 2 | r2 | 13 defects introduced by the round-1 folds (T-D1..D7, P-N1..N6); two found by both: ZIP blocking, revert target |
| 3 | r3 | Both reported **no remaining substantive disagreement**. The LOW items from that round are folded |

Overruled findings: none.
Deferred by owner decision: the pre-existing public-function exposure, to a separate change (Q6).

**r4 amendment (2026-11-28, from the Gate 2 plan review; see §8).** These are additive spec requirements
the plan reviewers found missing. No approved requirement is weakened.

- **Prior art (Gate 0):** `docs/superpowers/research/2026-11-28-mk2-address-confirm-prior-art.md` (commit 5b98986).
- **Citations:** refer to the owner's editor copies dropped in the repo root on 2026-11-28 (gitignored).
- **Tags:** `[UNVERIFIED]` = not checked. `[RECALLED]` = from memory or docs, not read in this repo or run.
- **Round-1 reviewers:**
  - **T**: threat, fraud and privacy (findings F1–F12).
  - **P**: Apps Script platform and fulfillment ops (findings S1–S11).
  - Each change below cites the finding(s) it folds in.

## 1. Problem

Mk2 pre-orders close and ship around mid-December (`preorder.gs:89`). Addresses were captured at
Stripe checkout weeks to months ago (`Code.gs:955-959`). Before packing, the owner wants every Mk2
customer to see the address we will ship to. They can then:
- (a) do nothing, meaning the address is correct;
- (b) click Confirm;
- (c) correct it.

Run 1 shipped a close cousin of this (`ShipPrefs.gs`, prior-art §1). This spec is a **delta on that code**.

It differs from Run 1 in four ways, each decided by the owner:
- Corrections **overwrite Orders S–Y** and archive the prior value. Run 1 wrote only to a side sheet (`ShipPrefs.gs:13, 329`).
- The cohort includes international orders.
- There is an explicit Confirm action.
- Each order gets a 7-day window.

**Consequence of overwriting S–Y:** a stolen link can redirect a package. Detection, freeze and revert
(R13, R21, R22) are therefore core requirements, not extras.

## 2. Owner decisions (2026-11-28 interview)

| ID | Decision |
|---|---|
| OD1 | Cohort: all paid Mk2 orders, US and international. The owner said "pickup" too, but Run 2 has no pickup orders (`preorder.gs:205-206, 381`). |
| OD2 | A correction auto-writes the new address to Orders S–Y and keeps the old one. |
| OD3 | The email states a date. If we hear nothing by send date + 7 days, we ship to the shown address. |
| OD4 | One batch on the owner's go, after a test send to the owner. |
| OD5 | New file `AddrConfirm.gs` in the store's Apps Script project. New data goes in Orders col Z onward. The owner confirmed Y is the last used column. |
| OD6 | The country may change only within the same pricing region. Domestic = {US, PR, GU} (`preorder.gs:65`); intl = the allow-list (`preorder.gs:71-82`). US↔intl changes get "contact us". |
| OD7 | Served from the Run-1 dedicated deployment (`shipping.html:194-195`), not the store `/exec`. |

## 3. Isolation: what the dedicated deployment does and does NOT protect (P-S2, T)

**What the dedicated deployment isolates:** the HTTP surface. The store `/exec` keeps serving its
pinned version, which is the only version its `doPost` (Stripe webhook) ever runs.

**What it does not isolate:** saving the file in the editor puts `AddrConfirm.gs` into every
time-triggered and editor execution immediately (they run HEAD code, and every file's global scope is
evaluated on every execution) `[RECALLED]`. That covers `syncReservedOrders`, `syncRefunds`,
`cleanupStaleReservations` and `poEmailConfirmations` (`Code.gs:1128, 1462, 1533`; `preorder.gs:493`).
Script Properties, the Sheet and `LockService.getScriptLock()` are shared by everything.

Hence:
- **R0a (P0)** `AddrConfirm.gs` globals are **constants only**. No top-level Sheet access, property
  reads, secret creation, or code that can throw.
- **R0b (P0)** Every global name starts with `addr` (or `ADDR_`). Before Save, grep all project files for
  collisions.
- **R0c (P0)** Right after Save, the owner runs `syncReservedOrders` once by hand, so a global-scope
  break shows up immediately and not in the next payment sync.
- **R0d (P0)** The script lock is never held across a send loop or a network call. Webhook and sync
  code wait only 30 s for it (`Code.gs:859, 1464`), and `fulfillConfirm` waits 10 s (`:812`).

## 4. Requirements

Priority: **P0** must ship, **P1** should ship, **P2** nice to have.

### Owner-only entry points (T-F1, P)

- **R1 (P0)** The real implementations all end in `_`.
  - Reason: every top-level function without a trailing `_` can be called through `google.script.run`
    from any HtmlService page the project serves. The dedicated deployment serves one to anonymous
    visitors: the Access Denied page (`Code.gs:327-332`) `[RECALLED]`.
  - The editor's Run menu lists only names without `_`, so each one gets a zero-argument public
    wrapper.
  - Each wrapper's **first statement** is `addrRequireOwner_()`. It throws unless
    `Session.getActiveUser().getEmail()`, lowercased, equals `CONFIG.OWNER_EMAIL` (`Code.gs:59`) **only**.
    - Not `FULFILL_ADMINS` (`:66`): that list includes a second account, which should not get the mass send
      or the revert (T-D1, P-N3).
    - The same mechanism already backs `Code.gs:321-323`.
    - `[UNVERIFIED]` that the editor runs as `OWNER_EMAIL`. The preview (R18) logs the active-user email,
      so a mismatch shows up before any send.
  - It never uses `getEffectiveUser()`, which is always the owner `[RECALLED]`.
  - The wrappers return only a summary string, never emails or codes.
- **R1b (P0)** The live send additionally requires Script Property `ADDR_SEND_ARMED`, set by hand to an
  ISO time less than 15 minutes old. The sender clears it on start.
- **Pre-existing:** other public functions in the project are exposed in the same way: `fulfillConfirm`
  `Code.gs:807`, `sendShipLive`/`resetShipLive` `ShipPrefs.gs:568-570`, `recoverOrphanedPayments`
  `Code.gs:1173`, `emailExistingCodes` `:1685`, `poEmailConfirmations` `preorder.gs:493`, and
  `fulfillLookup` `Code.gs:774` (which leaks email and status by code).
  - **This spec does not fix them** (that would touch the store path). Per the owner's Q6 answer, a
    separate, separately reviewed change guards them **before the live send** (O3 step 0).
  - It matters here: an anonymous call to `fulfillConfirm` would mark an order fulfilled. That makes the
    order ineligible (R2) and freezes its corrections.

### Cohort and data

- **R2 (P0) Eligibility is evaluated by one function, `addrEligibility_(rows)`, used by the sender AND by
  every endpoint on every request.** An order (one code, col I = index 8) gets exactly one class:
  - `eligible`: at least one row has SKU ∈ {`CLIPBOY-MK2`, `CLIPBOY-MK2-KS`} (`Code.gs:27-28`), every
    Mk2 row's status is `paid`, and no row of the code is `fulfilled` or `partially_refunded` (P-S6,
    T-F8).
  - `check-stripe`: any row is `partially_refunded`. Not emailed, endpoints answer `invalid`, and the
    owner handles it by hand.
    - Reason: `syncRefunds` writes one status over every row of the PaymentIntent (`Code.gs:1629-1661`)
      and overwrites `fulfilled` (`:1551, 1661`). So the sheet cannot tell which line was refunded, or
      whether the order was already packed.
  - `packed`: any row is `fulfilled`.
  - `refunded`, `unpaid` (reserved/expired), and `unknown-status` are the remaining classes.
  - **Status set authority:** every value the code writes to col E. The search was
    `grep -n "getRange([^)]*, *5)\.setValue\|logOrder(\|newStatus" *.gs` over the five provided files:
    reserved (`Code.gs:570`, `preorder.gs:280`), paid (`:939`), fulfilled (`:825`), expired
    (`:1018, 1142`), refunded/partially_refunded (`:1627`, written at `:1661`).
    - Not searched: emailtest, security, interest, orderAmounts, where.
    - The sheet is hand-editable, so the dry run lists unknown statuses rather than dropping them.
- **R3 (P0) Orphans.** The dry run also lists every paid-like row whose SKU is not in `CONFIG.PRODUCTS`.
  - Reason: `recoverOrphanedPayments` records the pre-order cart `Color:qty` as `sku=Color`
    (`Code.gs:1228-1231` vs `preorder.gs:379`) and never writes S–Y (P-S9). Those orders would
    otherwise drop out silently.
- **R4 (P0) Canonical row.** The address lives on the order's first logged row (`Code.gs:952-959`). Badge
  rows are logged before OMNITAG (`preorder.gs:277-282`).
  - Choose it with the `shipFindOrder_` rule: the first row with ship > 0 or a non-empty ship name
    (`ShipPrefs.gs:162-169`).
  - Read and write S–Y (cols 19–25: name, line1, line2, city, state, country, postal; `Code.gs:958`) and
    all new columns on that row only.
- **R5 (P0) Unsendable.** An eligible order with no email (col D) or no line1/country is not emailed. It
  is listed as `needs-manual`.
- **R6 (P0) New columns** on the canonical row:

| Col | Name | Content |
|---|---|---|
| Z (26) | AddrConfirm_Emailed_At | ISO. Send marker AND window start. |
| AA (27) | AddrConfirmed_At | ISO of the latest confirm. |
| AB (28) | AddrUpdated_At | ISO of the latest correction or revert. |
| AC (29) | Addr_History | Append-only, one JSON object per line: `{"at":ISO,"by":"customer"\|"owner-revert","prev":{name,line1,line2,city,state,country,postal}}` (P/T nit: a `\|` delimiter was ambiguous). |
| AD (30) | Addr_Locked | Non-empty means frozen (T-F2). The owner types a reason. |
| AE (31) | Addr_Screen | Intl screening state after a correction: `pending` (set by R14 when the region is intl) or `cleared` (the owner types it). Blank for domestic orders (T-F10). |

- **R7 (P0) Sheet shape and text format** (P-S7, T-F7).
  - Before any write, the sender preflight ensures `getMaxColumns() >= 31` on the target tab
    (`insertColumnsAfter` if not), writes headers for Z–AE if row 1 is blank there, and creates the
    `Addr_Alerts` / `Addr_Alerts_TEST` sheets if missing (T-D4).
  - It applies `setNumberFormat('@')` to S:AE. **The format does not convert values already stored**;
    every read normalizes them (below), and every write passes `String(v)` (P-N1).
  - Reason: `setValues` parses strings the way typed input is parsed, so `'02134'` becomes a number and
    `'3/4'` a date `[RECALLED]`. `Code.gs:958` therefore stored most all-digit postal codes as numbers.
- **R7b (P0) Postal normalization**, used by the email, the page and the no-op guard (T-D3, P-N1; owner
  Q7 = "fix them"). On read:
  - **Domestic (US/PR/GU), number:**
    - Convert with `String()`.
    - If it has **3 or 4 digits**, left-pad with zeros to 5. That is a lost leading zero: PR is
      006xx–009xx, New England is 01xxx–06xxx. One or two digits cannot come from a real ZIP and goes to
      `needs-manual`, never padded (P round 3).
    - The send path writes the padded text back to Y and logs it as `zip-repaired`.
  - **Domestic, any value that is still not `^\d{5}(-\d{4})?$` after this:** `needs-manual` (not emailed).
  - **Intl, number:** convert with `String()`, never pad (the right length is unknown), and list it as
    `intl-numeric-postal` for the owner to look at. **Not blocked.**
  - **Any S–Y cell holding a Date:** `needs-manual`.
  - The preview lists every planned repair **before** the send performs it, so the owner sees each
    change first.

### Email

- **R8 (P0) One email per eligible order** to col D, from `CONFIG.FROM_EMAIL`/`FROM_NAME` (`Code.gs:62-63`),
  as HTML plus plain text.
  - Content: first name, order code, items (color × qty across Mk2 rows, plus Omni-Tag), the **full
    address**, the deadline (R10), and "If this is right, you don't need to do anything. We'll ship here."
  - **Every** sheet-derived field is HTML-escaped (`shipEscapeHtml_`, `ShipPrefs.gs:91-95`), not only the
    address (T-F6).
- **R9 (P0) Opening the link never writes.** The email may show "Confirm" and "Fix my address" buttons,
  but both open the page. State changes only on an in-page button press.
  - Reason: mail scanners and link previewers open links `[RECALLED]`.
  - A false confirm would be harmless anyway (the default is "ship as is"; T confirmed).
- **R10 (P0) Deadline** = 23:59:59 in timezone `ADDR_TZ` on the calendar date (Z in `ADDR_TZ`) + 7 days
  (P-S3).
  - The email and page show it as a date **with time and zone**: "Monday, December 8, 11:59 PM Central".
  - It is per order, because a batch can span two quota days (R18).
  - `ADDR_TZ` defaults to `America/Chicago` (Q2).
- **R11 (P0) Hard expiry** = deadline + 7 days. After it, every endpoint answers `invalid` (T-F6).

### Token

- **R12 (P0)**
  - **Link:** `<ADDR_PAGE_URL>?oc=<code>&t=<token>`. The param is `oc`, not `c` (ad-blockers strip `c`;
    `ShipPrefs.gs:239`).
  - **Token:** `token = hex(HMAC-SHA256(msg, ADDR_SECRET))[:32]`, with `msg = 'addr-v1:live:' + code` or
    `'addr-v1:test:' + code` (P-S1, T-F9: test links must never be valid live links).
  - `ADDR_SECRET` is distinct from `SHIP_SECRET`, so a leaked Run-1 link is useless here and this flow
    can be revoked on its own.
  - **Endpoints never create it.** If it is missing they answer `invalid`. **Both** owner-run senders
    (R19 test and R20 live) create it, under the lock, if it is absent (T-F12, P-F12, T-D6).
  - Reuses `shipHmacHex_` and `shipConstEq_` (`ShipPrefs.gs:66-83`).
- **R12b (P0)** `ADDR_PAGE_URL` defaults to `https://tropicsquirrel.github.io/shop/address.html`.
  - It is **not** `get.brycebadges.com`, which is a Squarespace forward that injects `utm_source`
    (P-S8). A token would sit in a third party's logs and history, and might get mangled.
  - Run-1 used that host (`ShipPrefs.gs:491`), so the query probably survived then, but that was never
    tested.

### Endpoints (doGet actions; dispatch lines added in `Code.gs` next to `:309-310`)

- **R13 (P0) Common gate, evaluated in full, then one generic `{ok:false, reason:'invalid'}`** for any
  failure (`ShipPrefs.gs:242-251`; T-F11). The conditions are:
  - the token is valid;
  - `ADDR_SECRET` exists;
  - the order exists;
  - R2 class = `eligible`;
  - Z is non-empty (never emailed means invalid);
  - now < hard expiry (R11);
  - AD is empty.
  - The deadline (R10) is **not** part of the gate. It only sets `editable`.
- **R13a (P0) `addr_get`** (read). Returns:
  - first name, code, items, the current S–Y, region, the country list the form may offer (OD6), the
    deadline ISO and display string, `confirmedAt`, `updatedAt`, and `editable` (now < deadline);
  - **never** AC, AD or AE.
- **R13b (P0) `addr_confirm`** (write; requires `editable`). Under the lock it:
  - re-checks the gate;
  - sets AA.
  - It is idempotent and sends no email.
- **R14 (P0) `addr_update`** (write; requires `editable`).
  - **Validation (before the lock):**
    - **Strip** `[\r\n\u0000-\u001f‪-‮⁦-⁩]` from every field (T-F3: newline and bidi
      spoofing in the Sheet, email and Discord). Apply length caps and `shipClean_`
      (`ShipPrefs.gs:86-90, 311-318`).
    - **Domestic** (country ∈ {US, PR, GU}):
      - ZIP must match `^\d{5}(-\d{4})?$`.
      - For US, the state must be in the **explicit domestic list**: the 50 states + DC + AA/AE/AP. This
        is NOT `SHIP_US_STATES`, which includes VI/AS/MP, places Stripe can't ship to
        (`ShipPrefs.gs:38-40` vs `preorder.gs:63-65`; T-F10).
      - For PR/GU the state is optional `[UNVERIFIED: how Stripe stored it; check col W]`.
    - **Intl:** line1 and city are required; postal and region are optional.
    - **Region rule (OD6):** the new country must be in the same region as the country on file.
      Otherwise the answer is "Please email coruscantproductions@gmail.com to change countries", and
      nothing is written.
    - Honeypot (`ShipPrefs.gs:278`).
  - **Under the lock** (`tryLock(10000)`), all decisions are made after the re-read (T-F4):
    1. re-read the code's rows and re-check the gate;
    2. if AD is set, answer invalid;
    3. **cooldown**: the latest **customer** AC entry's `at` is less than 20 s ago → "wait". An owner
       revert does not restart the customer's cooldown (T-D7);
    4. **cap**: AC has 10 or more `by:"customer"` lines → "contact us". Owner reverts don't count (T-D7,
       P-N2). The total AC length is bounded separately at 40 lines. **AC is never trimmed**: at 40
       lines customer edits are refused with "contact us", and owner reverts still append. Trimming
       would delete the first entry, which holds the Stripe original that R21 restores;
    5. **no-op**: the new value equals the current S–Y after R7b normalization → ok, nothing written;
    6. append the current S–Y to AC;
    7. write the new S–Y;
    8. set AB;
    9. if the region is intl, set AE = `pending`;
    10. append an `Addr_Alerts` row (test mode: `Addr_Alerts_TEST`; P-N5) with `email_sent` and
        `discord_sent` both set to `pending`. **This step runs in its own try/catch.** A failure is logged
        and never stops the tripwires (T-D4).
  - **After the lock:** tripwires (R15). They run whatever happened in step 10. Each one then updates its
    own cell in the alert row to `yes` / `no:<reason>`. A cell still reading `pending` therefore means the
    execution died part way.
    - The row is located by the row index captured **inside** the lock in step 10, never by a later
      `getLastRow()`, because a concurrent update may have appended its own row meanwhile.
    - If step 10 failed, there is no row and the cell updates are skipped; the Discord ping then says
      `ALERT ROW MISSING` (T round 3).
- **R15 (P0) Tripwires.** Detection must survive the loss of any single channel (P-S5, T-F3).
  1. **`Addr_Alerts` sheet row** (local, cannot fail silently once the write commits):
     ISO, code, changed fields, region, `email_sent`, `discord_sent`.
  2. **Confirmation email** to the **order's email on file** (col D, never from the request). It shows
     the new address and says "Wasn't you? Reply right away and we'll freeze it."
     - It is sent only if `MailApp.getRemainingDailyQuota() >= 5`.
     - It has a per-order lifetime cap of 10, in **its own** property key, `addr_email_meta_{live,test}`
       (not `ship_email_meta_*`, `ShipPrefs.gs:205`; P-S11, T-F4).
     - Failure or skip is recorded in the alert row and in the Discord ping.
  3. **Discord ping:** `ADDRESS CHANGED <code>: <fields changed: name/line1/line2/city/state/postal/country> -> <city, region, postal, country>`,
     plus `RE-SCREEN SDN` when the region is intl, plus `email NOT sent` when applicable. Sanitized with
     `shipStripDiscord_` (`ShipPrefs.gs:96-99`) after the R14 strip.
- **R16 (P0) Transport, decision D1.** The page calls the actions with `fetch` GET, as Run 1 did
  (`shipping.html:225, 260, 292`, proven cross-origin; P).
  - **Accepted exposure:** the corrected address and the token sit in the GET URL. TLS-inspecting
    proxies, browser extensions and Google's request logs for the deployment may record it, whereas they
    usually would not record a POST body.
  - The browser **does** send a Referer on fetch, trimmed by default to the page origin. (Correction:
    r1 said "no Referer"; T-F5.)
  - **Why GET anyway:**
    - The volume is small.
    - Google already holds the address in the Sheet.
    - It reuses a proven path.
    - A POST to the dedicated `/exec` would run that deployment's new `doPost`; the store's pinned
      version would be unaffected. (Correction: r2 said a POST branch "only goes live via a store redeploy",
      which was wrong; T-D5.) It would still mean editing the function that parses Stripe webhooks, for
      little privacy gain.
  - Both reviewers accept the GET conclusion.

### Page

- **R17 (P0)** A new static `address.html` on GitHub Pages, in the Pip-Boy style of `shipping.html`.
  - **States:** loading; invalid link; editable (address + Confirm + "Fix my address" form); confirmed;
    updated; read-only after the deadline ("we're packing; email us").
  - **Privacy:**
    - all sheet-derived text is rendered with `textContent`, never `innerHTML`;
    - `<meta name="referrer" content="no-referrer">`;
    - **no third-party resources** (no Google Fonts or analytics; a local font stack only);
    - once `oc`/`t` are read, `history.replaceState` removes them from the address bar, and they stay in
      memory only (T).
  - **Country control:** offers only the order's OD6 region list. The server enforces it anyway (R14).

### Sender and owner tools (all owner-gated per R1)

- **R18 (P0)** `addrConfirmPreview()` is a dry run that writes nothing. The R7 shaping is done by the
  R19/R20 preflight, never by the preview. It logs:
  - the counts per R2 class, plus orphans (R3) and `needs-manual` (R5);
  - unknown statuses;
  - flagged numeric/Date S–Y cells (R7);
  - the distinct col X values (resolves Q1);
  - `MailApp.getRemainingDailyQuota()`;
  - whether `ADDR_SECRET` and `DISCORD_WEBHOOK_URL` exist;
  - the active-user email, and whether it matches `CONFIG.OWNER_EMAIL` (R1);
  - the count of **live** Orders rows whose Z is already set (must be 0 before the first live send);
  - every planned R7b repair (`zip-repaired`), plus `intl-numeric-postal` and `needs-manual` entries.
- **R19 (P0)** `addrConfirmSendTest()`.
  - It reads the test tab `Orders_AddrTEST`. The owner seeds it with rows copied from real orders, then
    gives them **synthetic 8-character codes `TEST` + 4 characters** (still 8 long, matching
    `Code.gs:776`) and owner plus-alias emails.
  - **Refuses** if:
    - any recipient fails the plus-alias pattern (`ShipPrefs.gs:24, 474-483`);
    - **any code also exists in Orders**;
    - any code doesn't start with `TEST` (P-S1, T-F9).
  - It runs the same R7/R7b preflight and secret creation as R20, against the test tab.
  - It uses `addr-v1:test:` tokens, and its links carry `&test=1`. An endpoint receiving `test=1`
    reads and writes only the test tab and validates only test tokens.
  - The runbook ends with "delete the test tab" (it holds copied personal data; T-F9).
- **R20 (P0)** `addrConfirmSendLive()`. Preflight:
  - it requires `ADDR_SEND_ARMED` (R1b);
  - the **Discord webhook** must be set and a test ping must return 2xx (T, P-S5);
  - **deployment:** fetch `EXEC_URL?action=addr_get&oc=__preflight__&t=x`. Abort on `Unknown action`.
    On a non-JSON (inconclusive self-fetch, `ShipPrefs.gs:444-449`) result, require Script Property
    `ADDR_PREFLIGHT_OK` = today's date, set by the owner after opening that URL in a browser and seeing
    `invalid` (P-S10);
  - **page:** fetch `ADDR_PAGE_URL` and require HTTP 200 (Pages lag);
  - **R7 shape** check;
  - create `ADDR_SECRET` if absent (under the lock).

  The loop:
  - reads the sheet **once** and groups by code in memory (P-S4: no per-code `getDataRange`);
  - for each `eligible`, sendable, unflagged order with Z empty: send, then write Z immediately;
  - stops at **quota < 25** (leaving room for R15 emails; P-S5) or **4.5 min elapsed, measured from
    function entry, before any preflight fetch** (6-min cap; P-S4, P-N4) `[RECALLED]`, logging
    "re-run to continue";
  - each resume needs `ADDR_SEND_ARMED` set again (R1b clears it on every run; P-N4);
  - staggers 1.5 s between sends;
  - a failed send leaves Z empty;
  - logs sent / skipped / queued / failed;
  - does not hold the lock during the loop (R0d).

  **Known residual:** a kill between a send and its Z write duplicates one email. Accepted.
- **R21 (P0)** `addrRevert()`: a zero-argument, owner-gated function that restores a **named target**,
  never "the last entry" (T-D2, P-N2: undoing only the last entry restores an attacker's earlier edit,
  and a second run would undo the first). Inputs are Script Properties:
  - `ADDR_REVERT_CODE` is required.
  - `ADDR_REVERT_TO` is optional:
    - `original` (default) = the `prev` of the first AC entry, i.e. the address from Stripe checkout.
    - An ISO time = the address as it stood at that time: the `prev` of the earliest AC entry with
      `at >=` that time, or the current S–Y if there is none.
  - It **reads both properties and deletes them first**, so a crash or a second Run does nothing.
  - Under the lock it:
    - refuses when the target equals the current S–Y;
    - otherwise appends the current S–Y (`by:"owner-revert"`), writes the target, and sets AB;
    - writes an alert row and a Discord ping showing the restored value.
  - It never clears AD. Unfreezing is a separate, manual step (O4).
  - It leaves AE unchanged. An intl order that was `pending` stays `pending` until the owner types
    `cleared` (O2). This fails safe.
  - **Test path (P round 3):** a code starting with `TEST` operates on `Orders_AddrTEST` and
    `Addr_Alerts_TEST`. A `TEST` code is refused against live Orders, and a non-`TEST` code against the
    test tab. This lets O3 step 10 exercise revert safely.
- **R22 (P0)** Freeze = the owner types a reason in AD. Every endpoint answers `invalid`. No code needed
  beyond R13.
- **R23 (P1)** `addrConfirmStatus()` logs:
  - counts of no-response / confirmed / updated / frozen / AE-pending;
  - the list of updated codes;
  - **the latest per-order deadline** (the earliest safe label date for O1; P nit).

### Fulfillment visibility

- **R24 (P2)** `fulfillLookup` returns an `addr` state, and `Fulfill.html` shows it as one badge
  using `textContent`. It is visible only from a deployment that has the new version. The Z–AE columns
  already show the same data.

## 5. Non-goals

- No update of the Stripe PaymentIntent/Customer shipping address. Orders is the label source.
  - Risk: shipping somewhere other than the Stripe-collected address may weaken a "not received"
    dispute defense `[RECALLED]`.
  - Mitigation: R15 + AC + O1.
- No US↔intl change, no price adjustment, no phone capture, no address-verification API.
- No reminder or second email, and no Discord digest.
- No change to `doPost`, checkout or the payment handler. **This feature** never causes a store-deployment
  New version. The single sanctioned store redeploy belongs to the separate Q6 change, and it happens
  before any of this feature's code exists in HEAD (§8, "O3 step 0 restated").
- No fix to the pre-existing public-function exposure (R1 note; Q6), to `innerHTML` in
  `Fulfill.html:239-244, 291`, or to the inert Run-1 debug block (`Code.gs:292-300`).

## 6. Operational requirements

- **O1. Labels:** generate them from S–Y only **after the latest deadline** (R23 prints it). Before
  labeling, review every AB-set order against its AC history and `Addr_Alerts`. That review is the
  backstop that works even if email and Discord both failed (T).
  - Packing before a deadline re-opens the "edit after packed" race that R2 closes only through status.
- **O2. Intl:** no label for an order with AE = `pending` until the owner re-screens it and types
  `cleared`. The country allow-list does not catch sanctioned sub-regions (e.g. Crimea/DNR/LNR
  addresses in UA; T-F10).
- **O3. Deploy order** (P-N6):
  0. the separate Q6 public-function guard change is live;
  1. paste `AddrConfirm.gs` and the dispatch lines;
  2. run the collision grep (R0b);
  3. Save;
  4. run `syncReservedOrders` once (R0c);
  5. run `addrConfirmPreview` (writes nothing); read the planned ZIP repairs, the exclusions and the
     active-user email;
  6. New version on the **dedicated deployment only**;
  7. commit `address.html` and wait for Pages to serve it;
  8. set `EXEC_URL`, plus `ADDR_PAGE_URL` and `ADDR_TZ` if not using the defaults;
  9. open `EXEC_URL?action=addr_get&oc=x&t=x` in a browser; on `invalid`, set `ADDR_PREFLIGHT_OK` = today;
  10. seed `Orders_AddrTEST`, run the test send, and exercise confirm, correct, revert and freeze from the
      test emails; then delete the test tab and `Addr_Alerts_TEST`;
  11. set `ADDR_SEND_ARMED` and run the live send; re-arm and re-run on each following day until R23
      shows nothing left to send. Expect ~75 sends a day, so about 3 days for ~177 orders (P-N4).
- **O4. Incident response** (reply to "wasn't you?" or a suspicious alert): freeze the order (AD),
  revert it (R21), contact the customer from the on-file email, and clear AD when resolved.

## 7. Open questions

- **Q1.** Col X format: ISO-2 or a country name? `extractShipping_` (`Code.gs:957`) isn't in the provided
  files `[UNVERIFIED]`. R14 needs ISO-2. The R18 dry run shows it, and `orderAmounts.gs` was requested.
- **Q2.** Deadline timezone: Central (default) or Pacific?
- **Q3.** Does the dedicated deployment still exist with "Anyone" access `[UNVERIFIED]`?
- **Q4.** Mk2 order count vs the ~100/day consumer quota `[RECALLED]`. With the stop at < 25, about 75 sends
  a day go out, so the batch takes about ceil(orders / 75) days. That is up to 3 days for 177 orders
  (orders ≤ badge units). Deadlines are per order (R10), so customers in different batches see different
  dates. The O1 label date is the **latest** deadline (R23).
- **Q5.** RESOLVED by R12b (the github.io default).
- **Q6.** RESOLVED (owner, 2026-11-28): yes. A separate change guards the existing public functions
  before the live send (O3 step 0). It goes through its own review. The exposure itself is still
  `[RECALLED]`, not reproduced; that change starts by reproducing it.
- **Q7.** RESOLVED (owner, 2026-11-28): "fix them". Domestic ZIPs that lost leading zeros are padded
  automatically by the send path, after the preview has listed every repair (R7b).

## 8. r4 amendment (Gate 2 plan-review findings that change the spec)

Plan-review lenses: **V** (verification design) and **R** (sequencing and rollout).

- **A1 (P0) Halt switch** (R-M3). Deleting `ADDR_SECRET` alone does not stop the flow: the R19/R20
  senders recreate the secret when it is missing (R12). Add Script Property `ADDR_HALT`. When it is
  non-empty:
  - every endpoint answers `invalid`;
  - every sender refuses;
  - **no** code path creates `ADDR_SECRET`.
  - The incident kill is therefore: set `ADDR_HALT`, then optionally delete `ADDR_SECRET`.
  - Emails already sent, and the "we'll ship here by <date>" promise they carry, cannot be recalled.
    The owner contacts those customers by hand.
- **A2 (P0) Test-passed interlock** (R-L3). `addrConfirmSendLive` additionally requires Script Property
  `ADDR_TEST_OK`, which the owner sets at the end of O3 step 10, after the test-tab run passes.
- **A3 (P0) Build fingerprint** (R-M2). `AddrConfirm.gs` carries the constant `ADDR_BUILD = '<first 12
  hex of the sha256 of the file with this line blanked>'`.
  - Every wrapper logs it, and `addr_get` returns it.
  - It lets the owner and the agent prove that the editor HEAD, the dedicated deployment version and the
    reviewed local file are the same bytes.
  - Owner tools run HEAD while endpoints run the deployment version. Any `AddrConfirm.gs` change after the
    test run therefore requires a new dedicated version **and** a repeat of the O3 step 9–10 token and gate
    checks.
- **A4 (P0) Page/backend agreement** (R-M1). The R20 preflight fetches the `ADDR_PAGE_URL` body and asserts
  it contains the Script Property `EXEC_URL` string. A page pointed at another deployment would strand
  every emailed link.
- **A5 (P0) ZIP-repair audit** (R-M4). Each R7b write-back appends an `Addr_Alerts` row
  `type=zip-repair, code, old, new` **before** writing Y.
  - Repairs never go into AC, so R21 `original` (the first AC entry's `prev`) still means the post-repair
    checkout address.
  - The other live-sheet shaping steps (R7: column insert, headers, `@` format) are additive and have no
    rollback beyond "leave them". That is accepted.
- **A6 (P0) R2 class precedence** (V-6). When an order matches several classes, it takes the first in
  this list:
  1. `unknown-status`
  2. `check-stripe`
  3. `packed`
  4. `refunded`
  5. `unpaid`
  6. `eligible`
  - "Every Mk2 row is `paid`" means the Mk2 rows; a non-Mk2 row (OMNITAG) that is `fulfilled` still makes
    the order `packed` (R2, which says "any row").
- **A7 (P1) Identity in the refusal** (R-L1). `addrRequireOwner_`'s exception message includes the
  observed active-user email. Without it, a mismatch would throw before the R18 preview could log the
  identity. Only the caller sees the message, and an anonymous caller sees `''`.
- **A8 (P0) Never regenerate an existing secret** (V-6). If `ADDR_SECRET` exists, no code path writes it.
  Regenerating it would silently invalidate every link already sent.
- **A9 (P0) R7b clarification** (V-6). A domestic postal value that is a **string** of fewer than 5 digits
  is `needs-manual`, never padded. Padding applies only to numbers (the coerced case).
- **A10 (P0) No disclosure before the fix** (R-M7). This spec and the plan name exposed functions. Neither
  is pushed to the public repo until the Q6 change (O3 step 0) is live on **both** deployments.
- **O3 step 0 restated** (R-H1). The Q6 guard only takes effect through a New version of each deployment
  that serves HtmlService pages: the store and the dedicated one. That is the **one** sanctioned store
  redeploy in this whole effort, and it must happen **before** `AddrConfirm.gs` is pasted, so the store
  snapshot contains no address-confirmation code. The owner records both deployments' IDs and current
  version numbers first, as the rollback target. After every later deploy, `store/exec?action=addr_get`
  must still answer `Unknown action`.

## 9. A11 revision note (2026-11-29, Gate 3 review folds; owner not yet consulted on the open items)

Source: Gate 3 fake-ultrareview `gas-tests/evidence/2026-11-29-gate3-review-wf_1a2de544-a41.md` (gitignored
evidence) and its fold (`gas-tests/evidence/2026-11-29-gate3-fold-*.txt`). D1 build after the fold:
`ADDR_BUILD b1ca9ffbc9c9` (after a second fold from the confirmation pass,
`gas-tests/evidence/2026-11-29-gate3-confirmation-pass.md`). Requirement IDs below keep their existing priority; nothing here weakens one.

- **R20 / R19 loop re-checks (review OPS-1, SEC-1/OPS-2; MED, reproduced).** Two overlapping live runs
  emailed every remaining customer twice, because the loop trusted the snapshot taken before it started.
  Before each send the loop now re-reads that order's Z cell, its AD cell and `ADDR_HALT`, and skips on any
  of them. In test mode the R19 refusals are also re-run on the loop's own read. Each send logs one line
  (code + result, no address data). The per-order re-read alone left a window (a second run reading Z between
  the first run's send and its Z write; reproduced by the confirmation pass), so a **run marker** closes it:
  under the prepare lock the sender refuses while `ADDR_SEND_RUNNING_LIVE` (or `_TEST`) holds a marker younger
  than 6 minutes, otherwise sets its own; a finally clears it only if it still holds this run's id. A crashed
  run's marker expires after 6 minutes (the Apps Script execution cap); a marker dated in the future or
  unreadable counts as stale. The refusal names the marker's age. Not re-checked per order (residual): the live preflight, `ADDR_TEST_OK`,
  and status/address changes made by hand during the at most 4.5-minute run; the link re-gates on those.
- **R14 strip class (OPS-4, SEC-2).** The class is written with `\u` escapes, never literal invisible
  characters, and now also strips C1/NEL, ALM, ZWSP (U+200B), LRM/RLM, LS/PS and BOM. ZWNJ/ZWJ (U+200C/U+200D) are
  deliberately KEPT: Persian names, Devanagari conjuncts and ZWJ emoji need them. A source test fails on
  any literal bidi/zero-width/format character in D1. (The R14 text above shows the class with literal
  characters; read it as the escaped form.)
- **R14 validation (UX-8).** The recipient name is required.
- **R14 no-op guard (UX-2).** Both sides of the "nothing changed" comparison go through one normalizer
  (strip, case rule, formula-guard apostrophe), so an unchanged lowercase intl postal or a field starting
  with `- + = @` is a no-op, not a change.
- **R15 tripwires (SEC-3).** Each step (quota probe, alert row, email, Discord) is isolated; a throw in one
  records `no:error` and the others still run; the response stays JSON.
- **Logs.** Every logged or returned exception text passes through a redactor that replaces email
  addresses with `<email>` (a Gmail error can quote the recipient).
- **R23 status (UX-1).** Adds a needs-manual count and one log line per needs-manual code.
- **A5 / R7b ZIP repair (F1).** After writing Y, the code reads the cell back, logs
  `zip-repair read-back <code>: typeof <type> <value>`, and refuses (no send for that order) on a mismatch.
  That log line is the live "asserting read" plan §3.4's ZIP row needs.
- **Stale cites after D7 (F3, F2-spec).** The D2 dispatch anchor is now `Code.gs:300-301` (was `:309-310`);
  the snippet is `gas-tests/D2-dispatch.txt`. The fulfill Access Denied page is ContentService text now, not
  HtmlService (§3). The ship-prefs debug block cited in §5 was removed by D7. Where R0c or O3 say to run
  `syncReservedOrders` at the probe step, the plan governs: do not run it there (it writes).

Open, for the owner (not folded): per-order link revocation vs "never clear AD before the deadline"
(review TP-3); store each order's deadline/zone at send time vs freezing `ADDR_TZ` after the first live send
(TP-1); a separate `ADDR_EXEC_URL` property, since `EXEC_URL` is also read by `interest.gs:35` (OPS-5); a
sixth test-tab preview wrapper, which would amend R1 (F1 option). Follow-ups: UX-3..UX-7, OPS-3, TP-2, and
making `backfillOrderAmounts` (`orderAmounts.gs:48-67`) skip rows whose AC or AB is set (TP-4).

**Owner answers (2026-11-29 interview):** TP-3 "Rule only": never clear AD before the order's deadline (no
per-order revocation). TP-1 "Central, never change": `ADDR_TZ` is not set or changed after the first live
send. OPS-5 "Keep shared + note": `EXEC_URL` stays shared with `interest.gs`. F1 "No, keep five": R1
unchanged. Publishing `address.html` (merge to main + push) waits for the clean probe and paste #2. The old
`poEmailConfirmations` trigger is deleted after a J-empty check (D7 spec R-5, closed as obsolete).

## 10. A12 correction (2026-11-29, live test run): the plain-text format DOES convert stored values

R7 above says "The format does not convert values already stored". **That is false** for real Google Sheets.
Owner control experiment (2026-11-29): A1 = 2904, `=ISNUMBER(A1)` is TRUE; after Format, Plain text, it is FALSE.
Setting `@` turns each stored number or Date into its displayed text (2904 to "2904"; under a `00000` custom
format, "02904"; a Date to its display string). The test-tab run showed it twice: a copied lost-zero ZIP was
skipped as 4-digit text, and a `00000`-formatted one was sent as "02904" with no repair. Evidence:
`gas-tests/evidence/2026-11-29-step9-live-format-coercion.txt` (gitignored).

Consequence and fix (D1 `ADDR_BUILD 50767bddbf56`): the sender takes its classification snapshot of the tab
BEFORE shaping, under the same lock as the shaping, and immediately after shaping repairs EVERY eligible,
not-yet-emailed, not-frozen lost-zero ZIP from that snapshot (A5 alert row first, then the padded text, then
a read-back; a mismatch refuses that order). Repair is therefore done once for the whole tab on the first run,
not per send, so orders queued by the quota keep their repaired ZIP. Needs-manual decisions (including Date
cells) use the pre-shape snapshot. Every skipped order now logs a reason (no address data). The harness fake
now models the conversion (plan §3.1's "does not convert" fake row is superseded).

Residual: a Date typed into S-Y is detectable only on the run that first shapes the tab; after that it is
display text. The live probe found 0 needs-manual orders among 171 eligible, so no such cell exists today.

**§10 final design (2026-11-29, D1 `ADDR_BUILD 4238d27af6f7`, after two more confirmation rounds).** Three
consecutive reviews each found another crash point between "format the tab" and "repair the ZIPs", so the
sequence was made crash-safe by construction instead. Under the prepare lock: every refusal first; then the
alerts sheet and the Z-AE columns/headers (no existing S-Y cell touched); then, per lost-zero ZIP of any
not-emailed, not-frozen Mk2 order: A5 alert row, `00000` format on that one cell (still a number, displayed
padded), `@` on that cell (gives the text "0xxxx", per the live run-2 observation), write, read back; a repair
throw aborts before the next step; the bulk `@` on S:AE is the LAST write. Invariant: at every crash point each
lost-zero ZIP is either still a number (the next run repairs it) or already the padded text. Tested by injecting
a failure at each of the 59 Sheets calls of a prepare and re-running. Residuals: a crash after an A5 row can add
a duplicate A5 row; a read-back mismatch is refused once and then needs a hand fix.

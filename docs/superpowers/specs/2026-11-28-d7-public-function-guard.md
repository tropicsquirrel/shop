# D7 — close anonymous `google.script.run` access (spec, r3)

Status: r3 (round 1 folded: threat T1-T12, platform P1-P20; round 2: both lenses "r2 holds", folded
threat S1 sheet-side callers + S2 gate from harness context + ticket minors, platform S1 single save +
S2 meta-tag injection). Round 3 confirmation pass: 2 substantive (gate (i) file set/injected keys;
V1b replay criterion) + 5 minor, all folded. APPROVED for planning/coding.
Gate 3 (code) review 2026-11-29, fake-ultrareview (4 lenses + coherence + threat-pass + verify, 9 agents):
1 HIGH pre-existing (R-4 Stripe key exposure, verified), 2 MED introduced (R4 untested; trigger rollback
missing; both verified, folded), test gaps folded (S13-S17), stale refs folded, R-5 tracked.
Post-fold confirmation pass: 1 substantive (R-5 vs R-1 contradiction) + 6 minor, all folded; S18 added.
Parent: Mk2 address-confirm spec §8 Q6 (owner: "6: yes").
DISCLOSURE HOLD: this file lives only on local branch `mk2-addr-confirm` until D7 is live on all four
deployments.

## 1. Problem (reproduced)

An anonymous visitor (Chrome Incognito, signed out) who opens `<exec>?action=fulfill` with no key gets
the Access Denied page. That page is `HtmlService.createHtmlOutput` (`Code.gs:327-332`). From the page's
`userHtmlFrame` console, `google.script.run.fulfillLookup('ZZZZZZZZ')` returned `{"error":"Order not
found."}` (the object built at `Code.gs:798`, serialized by the console's `JSON.stringify`). The control
`fulfillLookupX` was "not a function". Reproduced on all four deployments: v44, v67, v69, v75
(`gas-tests/evidence/2026-11-28-d7-repro-v*.txt`). v44 attempt 1 was inconclusive (wrong frame) and is
kept as `…-v44-attempt1.txt`.

Platform rule (docs: developers.google.com/apps-script/guides/html/communication): "Server functions
whose names end with an underscore are considered private. These functions cannot be called by
`google.script` and their names are never sent to the client." That every other top-level function is
callable by ANY visitor holding an HtmlService page is supported by the repro, not by the docs.

78 public functions exist in the 10 local editor mirrors (`gas-tests/evidence/2026-11-28-d7-callers-r2.txt`;
tool `gas-tests/d7-callers.mjs`; criterion `^function\s+[A-Za-z0-9]+\s*\(` not ending in `_`; a grep for
top-level `var x = function`, arrow definitions, mid-name `_`/`$` names, `this[`, `globalThis`, `eval`
found none — threat review T6, platform P1). r1 of the callers file (`…-d7-callers.txt`) is WRONG (its
comment stripper failed on CRLF) and is superseded by r2. Only the read-only `fulfillLookup` was
exercised. High-impact examples by code reading: `handlePaymentSuccess` (`Code.gs:877`, trusts a
caller-supplied session), `sendRunTwoOutreach` (`interest.gs:179-199`, mails caller text to the interest
list), `logOrder`, `poLogOrder`, `poCreateStripeSession`, `increment/decrementReserved`,
`increment/decrementKsBackerPurchased`, `ksAuthClearFailures`, `notifyDiscord`, `fulfillConfirm`.

### 1.1 Entry points (enumeration)

Criterion: every `HtmlService.create` call in the 10 mirrors (grep 2026-11-28). Exactly three:
1. `Code.gs:328` — fulfill Access Denied (anonymous). **Open door (reproduced).**
2. `interest.gs:170` — unsubscribe result page (anonymous). **Open door** [not separately reproduced].
3. `Code.gs:335` — the Fulfill page, served when `key === FULFILL_TOKEN` (`Code.gs:315`) or the active
   user is in `FULFILL_ADMINS` (`Code.gs:321-323`). `Code.gs:337` is a 4th `HtmlService.` token
   (`XFrameOptionsMode`), not a page.
No templates, `include()`, `createTemplate`, `evaluate` exist (T2). Every other `doGet` branch
(`Code.gs:213-341`) returns ContentService, via `jsonResponse`, ShipPrefs' own `shipJson_`
(`ShipPrefs.gs:43-45`), or directly (`ship_ver`, `Code.gs:292-300`). `preorder.gs:18-23` is a comment.
The Mk2 address page is static GitHub Pages (Mk2 spec R17).

### 1.2 Why closing the pages is NOT sufficient (T1, P13)

Removing the anonymous pages stops NEW visitors from obtaining the client. It does not obviously stop
(a) a tab opened before the redeploy, (b) a replayed callback request, or (c) a key holder's Fulfill
page. Whether the RPC endpoint is bound to the served page or only to the deployment is [UNVERIFIED].
So D7 fixes the ROOT: after D7 only functions that are meant to be called are public, and the two
functions the Fulfill page calls require a server-minted ticket. Then (a)-(c) can reach nothing
dangerous regardless of how the platform binds RPCs.

### 1.3 Deployments (enumeration)

Owner's Manage-deployments screenshot (2026-11-28): Active = 4 (v75 preorder, v69 public-where,
`shipping-live-6` v67, `admin-new-secrets` v44); several Archived. The disabled Stripe destination
`…cOcCSIdfXntpgwPU7AN5y` matches none of the active IDs. Whether archived deployments stop serving is
[UNVERIFIED] (docs silent, P4); a serving archived deployment cannot be patched (its version is fixed),
so V5 checks every archived ID. The front-end files reference exactly the 4 active IDs (T5).

## 2. Requirements

- **D7-R1 (P0)** Public surface = an explicit ALLOWLIST; every other top-level function ends in `_`.
  Allowlist (26): web entry `doGet`, `doPost`; trigger targets (owner's Triggers page, all HEAD,
  time-based) `poEmailConfirmations, syncReservedOrders, cleanupStaleReservations, syncRefunds`; Fulfill
  RPCs `fulfillLookup, fulfillConfirm`; editor-only tools (R3) ×18. The other 52 are renamed `name_`
  and every reference updated. (Plus `addrConfirmPreview` later, already guarded.)
  Gate (source test on the real files): (i) the set of public names, computed from the HARNESS's own
  loaded context: own keys of the vm global that are functions and do not end in `_`, after loading
  the 9 real `.gs` files (`harness.mjs` OTHER_FILES; `Fulfil.html` is not executable) WITHOUT
  `AddrConfirm.gs`, minus the keys present after an EMPTY load (the harness injects services and
  `Date`, `harness.mjs:21`) — not a second regex, which misses indented or `async` declarations
  (r2 T-S2) — equals the allowlist exactly, in both directions (r3 confirmation C-1); (ii) for each
  renamed name, a RAW whole-word grep over the 9 `.gs` files plus `Fulfil.html` (comments and strings
  included; comments and log strings get the new name too) finds zero occurrences of the old name;
  (iii) every referenced `name_` is defined; (iv) the harness loads the 9 files with no error and no
  duplicate top-level names.
- **D7-R2 (P0)** `fulfillLookup(code, ticket)` and `fulfillConfirm(code, ticket)` return
  `{error:'Not authorized.'}` unless `ticket` is valid. Ticket = `<expiryMs>.<hex HMAC-SHA256(
  'fulfill-v1:' + expiryMs, FULFILL_TICKET_SECRET)>`, expiry = mint time + 12 h, constant-time compare,
  hex via the existing signed-byte idiom (`interest.gs:27-30`). Secret `FULFILL_TICKET_SECRET`: created
  ONLY on the mint path, under `LockService` with a re-read after acquiring the lock (two first loads
  must not write two secrets); the verify path never creates one and rejects when none exists. Minted in
  `doGet` only on the authorized branch:
  `t = HtmlService.createTemplateFromFile('Fulfill'); t.ticket = mint; return t.evaluate().setTitle(…)
  .setXFrameOptionsMode(…)` (setters exist only on the evaluated HtmlOutput). Injection point is
  plain-HTML context, not a `<script>` literal (how `<?= ?>` renders inside `<script>` is not documented,
  r2 P-S2): `<meta id="fticket" content="<?= ticket ?>">`, read with
  `document.getElementById('fticket').content`; ticket chars are `[0-9.a-f]`, so escaping cannot alter
  it. `Fulfil.html` passes it on both calls (base `Fulfil.html:220`, `:278`; after D7 `:227`, `:285`); on `Not authorized.` the page
  shows "Session expired - reload the page". `Fulfil.html` has no `<?` today (grep), so templating it
  cannot mis-parse.
- **D7-R3 (P1)** Shared `requireOwner_()` guard (throws unless `Session.getActiveUser().getEmail()`
  equals `CONFIG.OWNER_EMAIL` (`Code.gs:59`) case-insensitively, message names the signed-in identity,
  as `AddrConfirm.gs:163-170`) is the first statement of each editor-only tool:
  `testDiscord, verifySheetVsStripe, emailExistingCodes, buildKsCreditsList, poColorCounts,
  shipSendStatus, sendShippingPrefEmails, previewShippingPrefRecipients, resetShipSent, sendShipTest,
  sendShipLive, resetShipTest, resetShipLive, recomputeInventoryFromOrders, recoverOrphanedPayments,
  testFromAlias, sendRunTwoOutreach, backfillOrderAmounts` (18). Criterion: public, no in-code caller
  outside this set (callers-r2; log strings at `preorder.gs:284`, `helpers.gs:33`, `ShipPrefs.gs:537`
  are not calls) — both reviewers confirmed none is reachable from doGet/doPost/Fulfill. Docs: the
  owner running from the editor gets their email; an anonymous or other-consumer visitor of an
  execute-as-owner web app gets blank (developers.google.com/apps-script/reference/base/session).
- **D7-R4 (P0)** Trigger targets keep their names and get NO guard: `getActiveUser` inside a
  time-driven trigger is [UNVERIFIED] (P3) and a wrong guard would silently stop payment sync. They
  take no arguments (`Code.gs:1128`, `:1462`, `:1533`, `preorder.gs:493`).
- **D7-R5 (P0)** `?action=fulfill` when not authorized, and `?action=unsubscribe` (both outcomes),
  return ContentService plain text with the same words. Unsubscribe's token check and sheet write
  (`interest.gs:149-165`) are unchanged. After D7 exactly one `HtmlService.create*` call remains, on
  the authorized Fulfill branch after the `if (!authorized) return` (gate keys on `HtmlService.create`,
  not `HtmlService.`, so `XFrameOptionsMode` does not count).
- **D7-R6 (P0)** Fail-closed key: `authorized = !!CONFIG.FULFILL_TOKEN && token === CONFIG.FULFILL_TOKEN`
  (as `where.gs:9`). Today an empty property would admit everyone (`Code.gs:315`, T8b).
- **D7-R7 (P1)** Delete the `ship_ver` debug branch (`Code.gs:292-300`): it mints a valid ship token for
  any caller-chosen code (T4). Inert today; removing it is free in the same paste.
- **D7-R8 (P0)** Mirror = editor before coding: the owner confirms the editor's file list is exactly the
  10 `.gs`/`Fulfill.html` mirrors plus `appsscript.json` (no extra file, no AddrConfirm.gs), and
  re-copies any file edited in the editor since the 2026-11-28 export. Owner also pastes
  `appsscript.json` (P11: an explicit `oauthScopes` list could force re-authorization).
  Name-based callers OUTSIDE the code, which gate L1 cannot see (r2 T-S1, P): the project is bound to
  the spreadsheet (`getActiveSpreadsheet`, e.g. `Code.gs:144`), so the owner confirms (a) no Sheet
  cell formula calls any of the 52 renamed names (Find in all sheets, "search within formulas", for
  each name — I supply the list), (b) no drawing/image has an assigned script, (c) the pasted
  `appsscript.json` has no `sheets.macros`, (d) no other Apps Script project uses this one as a
  library, (e) whether anyone else (Bryce) is an editor — the Triggers page shows only the current
  user's triggers, so another editor's trigger on a renamed name would be invisible [RECALLED].
  Code has no `onOpen`/`onEdit`/`createMenu`/`newTrigger`/`getHandlerFunction` (grep, both reviewers).
- **D7-R9 (P0)** HEAD contains no AddrConfirm.gs when the new versions are made.

## 3. Non-goals

- Dropping key access to Fulfill (owner + Bryce's backup; Bryce in practice relies on it, see R-2).
- Webhook changes: the Stripe destination is disabled; payments sync by trigger (`Code.gs:1462-1500`);
  `doPost` re-verifies with Stripe (`Code.gs:851`).
- Pre-existing JSON-action issues (T11): unsubscribe-by-GET link scanners; doPost replay (re-verified).

## 4. Residual risk

- **R-1** After D7 a key holder (or stale tab/replay) can call only the 26 allowlisted functions. The 18
  editor tools refuse a non-owner; fulfill RPCs need a ticket (stale tab: ticket still valid up to 12 h
  for a page that was AUTHORIZED; anonymous pages never had one). The 4 triggers can be run early.
- **R-2** Bryce's `FULFILL_ADMINS` entry probably never authorizes: for an execute-as-owner web app,
  `getActiveUser` is blank for another consumer account (docs, P3). He uses the key URL. Key leak
  channels: browser history/sync, screenshots, copy/paste (not logs: `Code.gs:316` logs the
  key's match result, never the key; `:322` logs the email on the fallback path). Rotate `FULFILL_TOKEN` after D7 if the URL ever went beyond the two of them, AND delete
  `FULFILL_TICKET_SECRET` at the same time (rotating the key alone leaves minted tickets valid up to
  12 h; a new secret is auto-created on the next authorized load).
- **R-4 (Gate 3 review, HIGH, pre-existing, LIVE before D7)** D7 closes the door but cannot revoke what
  already left. Pre-D7 `poStripeKey(useTest)` was public (`gas-tests/d7-base/preorder.gs:97-99`) and
  returns `CONFIG.STRIPE_SECRET_KEY` (live) or `STRIPE_TEST_SECRET_KEY`; with the reproduced anonymous
  channel, any visitor could read the live Stripe secret key. Other pre-D7 public readers exposed PII
  — bulk: `buildKsCreditsList` (every paid KS order's code, email, backer name), `previewShippingPrefRecipients`
  (code + email of every shipping customer); per-row: `findKsBackerRow`, `findKsBackerRowByEmail`,
  `verifyStripeSession`, `fulfillLookup`, `sendShippingPrefEmails` (an email in an error result) — which
  cannot be recalled. Secret sweep (confirmation pass, criterion: every pre-D7 public function whose body
  reads a credential Script Property or CONFIG, all returns read): `poStripeKey` is the ONLY one returning
  a credential. REQUIRED after D7 is live on all 4 (not before: a new key would be exposed the same way):
  roll the live Stripe secret key (and the test key) in the Stripe Dashboard and update the Script
  Properties `STRIPE_SECRET_KEY` / `STRIPE_TEST_SECRET_KEY`; then review Stripe Developers → Logs for API
  requests that did not come from this script. Whether the key was ever taken is unknown.
- **R-5 (pre-existing, LATENT, tracked)** `poEmailConfirmations` (trigger target, unguarded by R4) takes
  no lock, so two concurrent runs can double-send a confirmation (reproduced in a fake by the review).
  After D7 a stranger can no longer OPEN a page to start it; a stale tab (until V1b settles §1.2), a key
  holder, or a manual run colliding with its scheduled run still can (interval not recorded in the
  repo). Not changed here (no trigger-code edits in D7); follow-up.
- **R-3** Every rolled-back deployment re-opens the hole; rollback is for a broken store only, with a
  same-day re-fix. A web rollback AFTER the R-4 key roll serves public `poStripeKey` again and exposes
  the NEW key: roll the Stripe keys again after the re-fix.

## 5. Verification

Local (harness loads the REAL files, `gas-tests/harness.mjs`; every requirement R1-R7 has at least one
sabotage row in `gas-tests/d7-sabotage.mjs` (18 rows + neutral control M0, temp copies); recorded run
`gas-tests/evidence/d7-sabotage-2026-11-29T01-26-52-695Z.txt`: ALL CAUGHT + control OK. Tests with no
row of their own: the count precondition, L1(iv), "owner (any case) passes", "refusal names identity". Gate 3 review
added tests for whole-HMAC compare, the lock re-read, both expired-message paths, R4 (triggers unguarded)
and look-alike owner identities, each with its own sabotage row S13-S17):
- **L1** R1 gate (i)-(iv). Sabotage: leave one helper un-renamed → (i) red; rename a definition but not
  one call → (ii)/(iii) red.
- **L2** R2: valid ticket → lookup runs; missing / wrong-HMAC / expired / other-prefix ticket → error,
  sheet untouched; verify with no secret → rejects AND creates no property. Authorized doGet: the fake
  `createTemplateFromFile` records `t.ticket`, the result validates, and the real `Fulfil.html` contains
  exactly one `content="<?= ticket ?>"` and reads `fticket` in both calls. Sabotage: skip the expiry
  check → red; drop `t.ticket =` → red.
- **L3** R3: each of the 18 throws for a blank and for a non-owner active user, runs for owner.
  Sabotage: delete one guard line → red.
- **L4** R5/R6: doGet fulfill (no key; empty FULFILL_TOKEN + empty key) → ContentService text, never
  HtmlService; unsubscribe both outcomes → ContentService; `HtmlService.create` count = 1.
  Sabotage: revert R6 to `token === CONFIG.FULFILL_TOKEN` → empty+empty case red; restore the
  Access Denied `createHtmlOutput` → red.

Live, BEFORE the redeploy (controls):
- **C1** Keep one Incognito Access-Denied tab open on v75 with `typeof google === 'object'` confirmed;
  in it, DevTools Network → right-click the `fulfillLookup` callback request → Copy as fetch; save it.
- **C2** Repeat the repro on `?action=unsubscribe&e=x@example.invalid&t=0` on the `EXEC_URL`
  deployment (owner reads `EXEC_URL` from Script Properties, P12): record `typeof google`.
- **C3** Executions log: record one run's log line for each of the 4 triggers (e.g. "Sync: checking N"
  or "Sync: no reserved orders to check").

Live, AFTER New version on all 4:
- **V1** Per deployment, fresh Incognito `?action=fulfill`: the criterion that can fail is: plain
  text and NO `userHtmlFrame` in the DevTools frame list (before D7 it was present: v44/67/69/75
  evidence). `typeof google` in the top frame is recorded but is not a criterion (it was 'undefined'
  there even before D7).
- **V1b** In the C1 stale tab: `google.script.run...fulfillLookup('ZZZZZZZZ')` → must NOT return
  "Order not found." (expect not-a-function or `Not authorized.`); call `handlePaymentSuccess` stub →
  must fail. Replay the C1 fetch → must NOT return "Order not found." (which it returned before D7); expect
  `Not authorized.` or an error. Records which way the platform
  binds RPCs (answers §1.2).
- **V2** `EXEC_URL` deployment `?action=unsubscribe&e=x@example.invalid&t=0` → plain "Invalid link";
  control C2. Plus a valid-token run on a test Interest row the owner adds (owner's `+test` alias):
  success text AND Status = `unsubscribed`.
- **V3** Owner signed in, and key URL in signed-out Incognito: Fulfill loads; lookup of a real code
  works (ticket path). Per-deployment smoke on all 4: `?action=status`, `po_status`, `where`,
  `ship_prefs&oc=x&t=x` → expected JSON (P8/P15: older deployments jump to HEAD code).
- **V4** Editor: run `testDiscord` as owner → runs. Live control: from the key-URL Fulfill page in
  Incognito, `google.script.run.withFailureHandler(...).testDiscord()` → fails with the identity
  message (the real context R3 defends).
- **V5** Every archived deployment ID on Manage deployments, Incognito `?action=fulfill` → Google
  error page, not Access Denied. Any that still serves → STOP; escalate (cannot be patched).
- **V6** Executions log after the next scheduled runs: each of the 4 triggers shows its C3-style log
  line (a silent no-op would show "Completed" with no line → red).

## 6. Rollout / rollback

1. R8 confirm/re-copy; Gate 3 code + review + sabotage locally.
2. Run C1-C3.
3. Owner diffs each editor file against the local BASE copy (catch editor-only drift, P9), then pastes
   the edited files (Code.gs, preorder.gs, ShipPrefs.gs, helpers.gs, emailtest.gs, security.gs,
   interest.gs, orderAmounts.gs, where.gs, Fulfill.html) — ALL of them first, saving NOTHING in between
   and pressing no Run (most renamed helpers cross files, so a partially saved HEAD throws
   ReferenceError in any trigger that fires, incl. `syncReservedOrders`; r2 P-S1) — then one Save,
   right after a trigger run, and checks V6 on the very next run of each trigger (if red: the TRIGGERS
   rollback in step 5, immediately). Rollback source `gas-tests/d7-base/` is gitignored (backend code
   stays out of the public repo); it lives in the synced OneDrive folder, sha256-pinned, and the owner
   keeps their own pre-paste copy. From Save until step 4 the
   deployments still run their OLD versions (web) while triggers run HEAD [docs: head syncs with saved
   code; trigger→HEAD binding RECALLED]; the renamed helpers are internal to HEAD so triggers are
   consistent.
4. Deploy → Manage deployments → each of the 4 → Edit → Version: New version, description "D7" →
   Deploy. URL unchanged (docs, P5). Record new version numbers.
5. V1-V6. Rollback, web = re-select v75/v69/v67/v44 (R-3). Rollback, TRIGGERS (Gate 3 review, MED):
   triggers run HEAD, which re-selecting old versions does not touch. If a trigger breaks after the
   Save (V6 red), paste the 10 BASE files (`gas-tests/d7-base/`, sha256 in
   `gas-tests/evidence/2026-11-28-d7-base-sha256.txt`) back into the editor, all before one Save, the
   same way as step 3. Until then `syncReservedOrders` is not flipping paid orders and
   `cleanupStaleReservations` may expire them, so act within one trigger interval.
6. Only after V1-V6 pass on all 4: R-4 key roll + Stripe log review.
7. Mk2 docs written before D7 cite pre-rename names and pre-D7 Code.gs line numbers (Mk2 spec
   §"status set authority" grep recipe, `logOrder(` is now `logOrder_(`). Re-derive those before Mk2
   step 5; Mk2 code must call the `name_` helpers (`jsonResponse_`, `sanitizeForSheet_`, ...).

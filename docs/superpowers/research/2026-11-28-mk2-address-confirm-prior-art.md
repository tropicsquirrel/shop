# Prior art: Mk2 address-confirmation email (Gate 0)

Date: 2026-11-28. Ritual: spec-plan-code-ritual, Gate 0. No PII, no secrets, no deployment IDs
beyond those already public in `shipping.html`.

Sources read in full or in the cited ranges (owner-provided copies of the Apps Script editor,
dropped in the repo root 2026-11-28, gitignored): `Code.gs`, `preorder.gs`, `ShipPrefs.gs`,
`helpers.gs`, `Fulfil.html` (editor name `Fulfill.html`); plus tracked `shipping.html`.

## 1. What already exists in THIS repo (the dominant finding)

**The Run-1 ship-prefs flow is ~80% of this feature.** `ShipPrefs.gs` (same Apps Script project as
the store, not a separate project; my earlier claim that it lived in a separate project was wrong)
already implements:

| Capability | Where | Reuse verdict |
|---|---|---|
| Magic-link token: HMAC-SHA256(orderCode, SHIP_SECRET), hex, first 32 chars | `ShipPrefs.gs:66-76` (`shipHmacHex_`, `shipToken_`) | Reuse the primitive; derive a DISTINCT key/message so a Run-1 link can't act on this flow (see §4) |
| Constant-time compare | `ShipPrefs.gs:77-83` (`shipConstEq_`) | Reuse |
| Secret auto-created in Script Properties on first use | `ShipPrefs.gs:49-57` | Reuse pattern |
| "Evaluate all conditions, single `invalid` answer" (no oracle) | `ShipPrefs.gs:242-251` | Reuse pattern |
| Canonical-row lookup for multi-row orders (row with ship>0 or a ship name) | `ShipPrefs.gs:153-181` (`shipFindOrder_`) | Reuse, but it returns only name/state/zip; needs full S–Y |
| US address validation (state list incl. PR/GU/AA/AE/AP, ZIP regex), length caps, sheet sanitizing | `ShipPrefs.gs:38-40, 302-320`; `shipClean_` `:86-90` → `sanitizeForSheet` `Code.gs:79-85` | Reuse for US; intl needs new rules |
| HTML escaping | `ShipPrefs.gs:91-95` | Reuse |
| Honeypot, per-code submit cooldown (20 s), no-op resubmit guard | `ShipPrefs.gs:278, 292-296, 322-327` | Reuse |
| Fraud tripwire: confirmation email to the ON-FILE address + mandatory Discord ping on address change | `ShipPrefs.gs:344-364`, hardened Discord `:108-124` | Reuse (load-bearing security control) |
| Confirmation-email lifetime cap (anti mail-bomb) | `ShipPrefs.gs:204-231` | Reuse |
| Manual sender: preflight that the action is deployed, test-mode interlock (owner plus-aliases only), resumable "sent" map, 1.5 s stagger | `ShipPrefs.gs:425-540` | Reuse pattern |
| Dry-run recipient preview | `ShipPrefs.gs:543-557` | Reuse pattern |
| Static customer page on GitHub Pages calling a DEDICATED Apps Script deployment over `fetch` GET | `shipping.html:194-195, 225, 260, 292` | Reuse pattern (keeps the store deployment untouched) |

Other relevant existing code:
- **Order-code-grouped email senders** with sent-at column + Gmail quota awareness:
  `emailExistingCodes` `Code.gs:1685-1750`, `poEmailConfirmations` `preorder.gs:493-545`
  (`MailApp.getRemainingDailyQuota() < 5` → leave queued, `:516`).
- **Mk2 cohort definition already used twice:** SKU ∈ {`CLIPBOY-MK2`, `CLIPBOY-MK2-KS`}, status ∈
  {paid, fulfilled, partially_refunded} — `preorder.gs:133-136`, `:474-476`.
- **Where the Mk2 address is written:** `handlePaymentSuccess` writes S–Y = name, line1, line2, city,
  state, country, postal on the order's first row, only when `money.ship > 0` — `Code.gs:955-959`.
  Run-2 reuses this path (`preorder.gs:8-10`). Run-2 always charges shipping (`preorder.gs:60, 105-109`,
  min 1500¢), so every paid Mk2 order should carry an address.
- **Refund statuses:** full → `refunded`, partial → `partially_refunded` — `Code.gs:1526-1527, 1627`.
- **Fulfillment page:** code lookup + mark fulfilled; shows code/email/status/items, no address —
  `Fulfil.html:172-260`, backend `fulfillLookup` `Code.gs:774-801`.
- **doPost is the Stripe webhook path only** (JSON body, `checkout.session*`) — `Code.gs:343-354`.

## 2. Facts that change the approved design

1. **Run 2 has no pickup orders.** Delivery is only `us` or `intl` (`preorder.gs:205-206`) and every
   session is tagged `metadata[delivery]='ship'` (`:381`). The approved cohort "incl. intl / pickup"
   therefore means "all paid Mk2, US and intl"; the pickup email variant is dropped.
2. **Run-1 submitted the corrected address via GET query (`fetch`), not POST** (`shipping.html:260`).
   I told the owner corrections would go via `doPost` "so the address never rides in a URL". A `fetch`
   GET is not a navigation (no history, no Referer). The URL the customer *navigates* (the email link)
   carries only code+token either way. Adding a branch to `doPost` means touching the Stripe webhook
   dispatcher (`Code.gs:343-354`). That trade-off is now an explicit spec decision, not a settled claim.
3. **Domestic includes PR and GU as countries** (`preorder.gs:65`); intl is an allow-list with
   OFAC/heightened-risk countries removed (`:71-82`), and intl orders are flagged "screen against SDN
   before shipping" (`Code.gs:968-970`). An address correction can therefore change a sanctions-
   screening outcome or a shipping-price tier if it changes the country.
4. **Gmail send quota.** The sender is a consumer Gmail account (`Code.gs:59-62`). The per-day
   recipient quota for consumer accounts is ~100 `[RECALLED — verify with MailApp.getRemainingDailyQuota()]`.
   The Mk2 order count is unknown here (177 = badge UNITS, `preorder.gs:122-142`; orders ≤ 177).
   "One batch" may span two days.
5. **Apps Script exposes every top-level function without a trailing `_` to `google.script.run`**
   from any HtmlService page in the project, and to the editor's Run menu `[RECALLED — Apps Script
   docs, "private functions"]`. New helpers must end in `_`.
6. **`extractShipping_` (called `Code.gs:957`) is not in any file provided.** Probably `orderAmounts.gs`.
   The country format in col X (ISO-2 vs name) is therefore `[UNVERIFIED]`.

## 3. What genuinely does not exist (searches that came back empty)

- Any write to Orders cols Z+ : `grep -n "getRange([^)]*, 2[6-9]" *.gs` → none; owner confirms Y is
  the last occupied column.
- Any address-EDIT path that writes Orders S–Y after payment: `grep -n "19, 1, 7" *.gs` → only
  `Code.gs:958` (the payment handler). Run-1 deliberately wrote corrections to a separate
  `Ship_Prefs` sheet and **never touched Orders** (`ShipPrefs.gs:13, 329`).
- International address validation: `grep -n "intl\|INTL" ShipPrefs.gs` → none (Run 1 was US-only).
- A "confirm, no change" action: Run 1's option A ("keep") is the nearest analogue (`ShipPrefs.gs:361-362`).

## 4. Reuse / steal / avoid

- **Reuse** the token, constant-time compare, no-oracle validation, tripwire email + Discord,
  email lifetime cap, cooldown, honeypot, sender preflight + test interlock + resumable map, dry-run.
- **Steal** the dedicated-deployment pattern so the store `/exec` (the Stripe webhook + checkout) is
  never redeployed for this feature.
- **Avoid** reusing `SHIP_SECRET` with the same message: a leaked Run-1 link (`oc`+`t`) would then be
  a valid Mk2 address-edit link for the same code. Use a separate secret or a domain-separated message.
- **Avoid** `innerHTML` with sheet data in any new page (the existing `Fulfil.html:239-244` does this;
  pre-existing, not in scope to fix, but the new badge must use `textContent`).
- **Change from Run 1, by owner decision:** corrections overwrite Orders S–Y (Run 1 never did) and
  archive the prior address. That makes Orders the single label source, but a bad write now edits the
  shipping record directly, so the tripwires are mandatory, not optional.

## 5. Wider world

Not surveyed beyond general knowledge `[RECALLED]`: "confirm your shipping address before we ship"
emails are routine for pre-order merchants; the usual shape matches the approved design (default ships
as-is, one-click confirm, edit link, cutoff date). No external tool fits a Sheets + Apps Script +
GitHub Pages stack better than extending the existing Run-1 code. The internal prior art dominates.

## Conclusion

Extend, don't build. The spec should be a delta on `ShipPrefs.gs` (a new `AddrConfirm.gs` reusing its
primitives), not a new design.

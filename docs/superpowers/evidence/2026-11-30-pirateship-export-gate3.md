# Pirate Ship export: Gate 3 evidence summary and D5 manifest (2026-11-30)

This is a sanitized summary. The raw records live in `gas-tests/evidence/` (gitignored; some files there
hold customer data). The code and tests are gitignored too, so this manifest is the reproducible record.

## Manifest

| Artifact | sha256 |
|---|---|
| `ShipExport.gs` (root = `gas-tests/wip/ShipExport.gs`), `SHIPX_BUILD 098588ab561f` (after rehearsal 1) | `733f1393085a5e665da1c215250d90ac5e5f26c50bdcfdee1aab2dece86707a4` |
| `AddrConfirm.gs` (unchanged; equals the step-0 record) | `ee8ebe910fd4d488f023a4adf5e564ebd3994b59693bc77db1f07f562d403141` |
| `gas-tests/fakes.mjs` | `7761b0cca33b3fe7bdde2559b00865cecf3ab07d8b18b9406e0ea4e6ada27955` |
| `gas-tests/harness.mjs` | `b582695e76d7c4aeb5447d40297a2d12c22b79dc67adcf14b345e3f524231a5d` |
| `gas-tests/build.mjs` | `279033ac5e7770802df47551ec7565a99913117cfe69a3c13a4cd705a016ecc4` |
| `gas-tests/stamp-build.mjs` | `e01aace03b0f8c124640c235d62bbf181e9c8247ab66f9c3d5c0479fbec68fc9` |
| `gas-tests/sabotage.mjs` | `fedb117cd61a38305e4589961c33079cc9036009aa38b475374ce6aa046c7a64` |
| `gas-tests/fakes.test.mjs` | `159aa2fd6aba215690195b8e0693b71464c15302e96ec58ad193f99e53b46d73` |
| `gas-tests/ship-export.test.mjs` | `08eab4cecf320dac70263b8d4532f0617be6e32c83ffe9a02d2e2522b9e105b8` |
| `gas-tests/ship-import.test.mjs` | `f347dda170e975aea465239fa0d1837c7814cfde6fbf06c82f755ed0787d0564` |
| `gas-tests/ship-completeness.test.mjs` | `762d48f9a6ee44351fbd14bfb1b51ce50d7d1a6895373bd0009f8072c3173b20` |
| `gas-tests/ship-g5.test.mjs` | `a0ae41a1e2181ebe3410f23d790a6f7ef08ce521fb5f6c4b9974a105b28871cc` |
| `gas-tests/ship-fixtures.mjs` | `538b56801c3ad09e1ec6d96fa7f4c86d88638da33715a4c5b40d23cde75392c1` |
| `gas-tests/ship-mutations.mjs` | `95cd38ff206797ff0792068016144d3b8eb6744f71285ed210d68abb5e3b70b3` |
| `gas-tests/fake-sabotage.mjs` | `da34871fd0099b927fb03e63b70234e3188aac555a6e46356f88f0b125619a77` |
| `gas-tests/g5-manifest.mjs` | `2488e85331fd99af7eaa40c0021f73c2a4a03411099e2449ab3bf2c450d9dd8c` |

## Results (all local, `node gas-tests/run.mjs`, TZ=UTC)

- **Step 0 baseline:** 215/215; sha256 of all 10 `.gs` mirrors recorded.
- **Step 1 exit checks:**
  - With the fakes changed, the existing suite stayed 215/215.
  - The AddrConfirm sabotage runner, after the per-target split, gave verdicts identical to its previous
    recorded run (86 rows).
- **Final suite:** 303/303, 0 skipped. That is 215 AddrConfirm tests, 9 fakes tests and 79 ShipExport tests,
  including the root-equals-WIP promotion check.
- **ShipExport sabotage:** 53 mutation rows, all RED in their tagged test, and the S0 neutral control
  survived.
  - **CANNOT SABOTAGE:** SE-R2 rule 8 (ZIP), which no US input can reach.
- **Fake sabotage:** 6 mutations of `fakes.mjs`, all RED, and the neutral control survived.
- **G4 completeness:** every SE/SI/SB requirement ID in the spec has a test and a sabotage row, except SI-R7,
  which is deliberately absent (owner Q1 = no). The gate strips comments first.
- **G5:** all 10 `.gs` mirrors match the step-0 manifest.
- **G7:** B0 = 26. Sheets calls under the lock = 26 + 2 × exported, asserted at 8 and at 80 orders.

## Review

The Gate 3 review was a fake-ultrareview workflow with 13 agents: 4 lenses, a coherence pass, a threat
pass, 6 verifiers and a synthesis.

**HIGH: PF-1 / OPS-1.**
- Sheets' File > Download > .xlsx exports every tab, so the planned download would have sent the
  Orders tab (customer data) to Pirate Ship `[RECALLED; checked at the rehearsal]`.
- The owner chose a separate one-sheet upload file (spec A1.1).

**Folded:**
- **PF-2:** excluded-tab row growth.
- **TP-1:** the "exported, now frozen" warning.
- **TP-2:** the import claims its report name before any write.
- **Test gaps T1-T7 and C-03:** fixed, each with a sabotage row.
- **G6:** a build-id gate.
- **G4:** comment stripping.
- **Export tests ran twice:** the shared check was imported from a test file. It moved to the fixtures
  file.

**Confirmation passes:** two, on the folds and on the separate-file fold. Both are CLEAN after one more
fold: a partial upload file is now named in the warning so it can be deleted.

**Accepted LOW items** (documented, not changed):
- a blank City or Name exports as-is; Pirate Ship flags it at upload;
- a Mk2 row with a blank code is dropped by the shared scan;
- the AddrConfirm test-tab guard logs the refused row's email (existing helper, owner-only log);
- the import's lock hold grows with the import size (4N + 20 calls) and is not budgeted.

## Not verified locally

These are checked by the rehearsal (RUNBOOK §R) and the first batch:
- Pirate Ship behavior, A-1 to A-8;
- that a spreadsheet copy carries no triggers (A-9);
- that `SpreadsheetApp.create` needs no new permission (A-10);
- real Sheets display of Date cells, and real lock timing.

## Rehearsal 1 (live, spreadsheet copy, synthetic rows, 2026-11-29 ~21:33 Central, build ba9ba8de3942)

- **Classification:** 4 exported and 4 listed, all as expected.
- **Upload file:** the downloaded .xlsx had ONE sheet. ZIP `02904` stayed text, and the weights were
  numbers.
- **DEFECT:** `=Rehearsal Four` became a formula even in a `@` cell. Fixed by spec A1.6:
  - text starting with `=`, `+` or `-` gets one leading space;
  - the read-back compares every text cell;
  - the file formats only its data rows.
- **Fake corrected:** the fake now models this live behavior.
- **New sabotage rows S53-S55** are RED. S40, S49 and S51 were re-anchored and are RED; S46 is
  superseded by S54.
- **Suite:** 306/306.
- **Independent confirmation:** no HIGH. Its MED (an apostrophe-guarded `'=` value) was refuted by the
  existing SE-R4 tests, which read values through `addrCmpKey_`, and that strips the apostrophe.

Earlier hashes for the test files in the table above are superseded by this fold. The raw records are
in `gas-tests/evidence/`.

## Rehearsal 2 (live, spreadsheet copy, synthetic rows, 2026-11-29 ~22:10 Central, build 098588ab561f)

- **Upload .xlsx:** ONE sheet with 5 rows (header + 4), no blank rows. ` =Rehearsal Four` is text,
  `02904` is text, and the weights are numbers.
- **Pirate Ship** (stopped before buying):
  - it accepted and rated all 4 rows;
  - box 6.25×4.25×3 with the per-row overrides;
  - "Weight: Between 10.5 oz and 11.5 oz", so the ounces mapping is correct;
  - Rubber Stamp 1 mapped;
  - Email recipients ticked, with the owner's template.
- **New operational rule:** Pirate Ship pre-selected UPS Ground Saver as "BEST". Ground Saver does not
  print Rubber Stamps (Pirate Ship support article 1804193), so the runbook now requires a USPS service.
- **Import:** written 3, `Voided` ignored 1, "exported, no label yet" 1. A re-run exported nothing new.
- **Open:** the owner reported that downloading the copy spreadsheet itself as .xlsx gave one tab. That
  contradicts review PF-1, and which file was downloaded has not been confirmed. The separate-file design
  is kept, since it is verified working and safe either way.

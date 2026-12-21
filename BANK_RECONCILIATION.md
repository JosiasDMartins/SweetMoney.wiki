# Bank Reconciliation

Compare the family's bank-reported balances with SweetMoney's calculated
balances, per period, in general (family aggregate) or detailed
(per-member) mode. The page also exposes the **discrepancy percentage**
introduced in v1.8.1 (issue #47).

## Concepts

- **Calculated balance**: income − expenses recorded in SweetMoney for the
  viewed period (family aggregate in general mode, per member in detailed
  mode).
- **Bank balance**: what the bank actually reports for the period
  (`BankBalance` entries, one optional row per period/member).
- **Discrepancy**: `bank − calculated` (positive = bank holds more).
- **Tolerance**: family-level setting
  (`FamilyConfiguration.bank_reconciliation_tolerance`, %). Editable in
  Settings; surfaced to the page as `data-discrepancy-percentage-tolerance`.

## Discrepancy percentage (v1.8.1)

Computed by
`compute_discrepancy_percentage(discrepancy, calculated_balance, tolerance)`
in `finances/utils/reconciliation_utils.py`, where callers pass
`discrepancy = bank − calculated`:

```
percentage = discrepancy / calculated_balance × 100,   calculated ≠ 0
```

- **Signed**: a negative discrepancy yields a negative percentage
  (old client-side logic compared absolute values only, so overdrawn
  situations never warned).
- **Quantized** to 2 decimal places with `ROUND_DOWN`.
- **Warning rule**: `has_warning` when `|raw percentage| > tolerance`.
  A difference sitting exactly at the tolerance is NOT a warning
  (documented boundary: `>` not `>=`).
- **Zero calculated balance, zero discrepancy**: `(0.00, False)`.
- **Zero calculated balance, non-zero discrepancy**: `(None, True)` —
  the percentage is undefined (division by zero) but the discrepancy
  itself still warns; the UI shows `—`.

Surfaces (v1.8.1 wires the helper into all of them; before, the page and
AJAX had no percentage and the JS compared absolute values only):

- the rendered page (`bank_reconciliation.html`, general mode box and
  detailed-mode member rows — `{% trans 'Discrepancy Percentage' %}` /
  `{% trans 'Discrepancy Exceeds' %}`),
- `GET /api/reconciliation-summary/?period=YYYY-MM-DD[&mode=…]`
  (`get_bank_reconciliation_summary_ajax`, since v1.5.1, now returning
  `discrepancy_percentage` and `has_warning` alongside `calculated_balance`,
  `total_bank_balance`, `discrepancy`), and
- the header `data-*` attributes consumed by `bank_reconciliation.js`
  (`Version: 20261120-001`), which re-computes the percentage client-side
  with the same formula for live-updates and null-safe rendering (`—` when
  no data).

## Currency silos

Period-scoped reconciliation respects the active currency silo
(v1.8.0/v1.8.1). Views resolve the silo through `resolve_view_currency`,
so reconciliation of a **removed-currency past period** stays reachable via
`?period=…` (see [MULTI_CURRENCY.md](MULTI_CURRENCY.md), "Removing a
secondary currency").

## Tests

`extras/Test Scripts/test_bank_reconciliation.py`: 12 browser tests
(access per role, balances CRUD, general/detailed modes, tolerance) plus
v1.8.1 classes — `ReconciliationPercentageTests` (unit branches of the
formula, including the at-tolerance boundary) and
`ReconciliationPercentageE2E` (rendered % and AJAX summary equality on a
seeded past period, negative discrepancy warning). See
[TEST_SCRIPTS.md](TEST_SCRIPTS.md).

---

*Discrepancy percentage added in v1.8.1 (issue #47).*

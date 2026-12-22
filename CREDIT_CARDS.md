# Credit Cards (v1.7.2)

The Dashboard has a **Credit Cards** box (placed above the Recent Income box)
where each family keeps its credit cards. A card is a FlowGroup container:
its bill shows the expenses of the current billing month, fed both by
transactions added directly to the card and by transactions added to
FlowGroups linked to the card.

---

## Concepts

| Concept | Definition |
|---------|------------|
| **Card** (container) | FlowGroup with `is_credit_card=True` and `linked_card=NULL` (`FlowGroup.is_card` property). Created by the Credit Cards box; carries `due_day` (1-31). |
| **Linked group** | FlowGroup with `is_credit_card=True` and `linked_card=<card>`. Created in the FlowGroups session; its expenses feed the card's bill. |
| **Due day** | Day of the month (1-31) the card bill closes. Months without the day use the month's last day (due_day=31 in April closes on the 30th). |
| **Bill** | Sum of the expenses of the current billing month (backend-computed). Cards are always recurring (`is_recurring=True`) and are re-created every new period with `closed=False` until deleted manually. |

Cards migrated from legacy credit-card FlowGroups start with `due_day=NULL`;
every transaction counts in the current bill (no split) and the UI shows a
**"Set closing date"** warning badge until the user defines the day.

---

## Billing-cycle rule

Implemented in `finances/utils/credit_card_utils.py`
(`get_billing_period` / `transaction_in_card_bill` / `get_card_bill_total`):

- `transaction_date.day <= effective_due_day` → expense belongs to the
  **current month's bill**;
- `transaction_date.day > effective_due_day` → expense belongs to the
  **next month's bill** (appears when the next period is opened);
- `effective_due_day = min(due_day, last day of the month)`;
- Cards without `due_day` put every expense in the current bill.

Example (Manager's card "Scotia - Josias", due day 15):
an expense dated on the 12th belongs to this month's bill; an expense dated
on the 17th belongs to next month's bill.

```mermaid
graph TD
    A[Expense added to card or linked group] --> B{due_day defined?}
    B -- No --> C[Counts in current bill]
    B -- Yes --> D{date.day > effective due day?}
    D -- No --> E[Current month's bill]
    D -- Yes --> F[Next month's bill]
```

The aggregation is computed in the backend (dashboard context and
`list_credit_cards_ajax`) — the JS only renders what it receives.

---

## Creating a card

1. In the Dashboard Credit Cards box, click **Add Credit Card**
   (Parents/Admins only).
2. The GenericModal shows a **simplified form**: Name, Shared (checkbox),
   Due Date (day 1-31) and an optional budgeted amount. The Credit Card and
   Recurring flags are forced server-side and hidden.
3. The card is created for the current period with `is_credit_card=True`,
   `is_recurring=True`, `closed=False`, `group_type=EXPENSE_SECONDARY`.

Adding expenses inside a card reuses the regular FlowGroup expense flow with
the card pre-selected as the group.

## Linking FlowGroups to a card

In the FlowGroups session, marking the **Credit Card** checkbox reveals a
**Credit card** dropdown with the cards of the current period
(fed by `list_credit_cards_ajax`). Saving persists `linked_card`; the linked
group keeps appearing in FlowGroups while its expenses also feed the card.
Each linked group shows an indicator of its card (e.g. "→ Scotia - Josias").

## Dashboard box and card view

**Dashboard rows.** Each row shows the card name, the `Closes on day X`
label, the current bill total and the action buttons. Rows have **no
Add-expense button** — expenses are added inside the card view or through
linked groups. The row itself is **clickable** (name/info cell) and opens the
**card view** for that card.

**Status pills** (inline, next to `Closes on day X`):

- Red **"Bill past due"** pill — the closing day has already passed and the
  bill is still open (the bill should have been reviewed and closed);
- Orange **"Bill closed"** badge — the bill is closed;
- Yellow **"⚠ Over budget"** warning — the bill total exceeds the budgeted
  amount.

Bills **never close automatically**: the user reviews the bill and clicks the
Close Bill toggle. All three flags (`bill_overdue`, `closed`, `over_budget`)
are computed server-side (`build_credit_cards_context`,
`list_credit_cards_ajax` with `?include_totals=1`) and kept live in the row
attributes (`data-card-overdue` / `data-card-closed` /
`data-card-over-budget`) via WebSocket and `refreshTotals`.

**Current Bill / Next Bill split** (v1.8.0, comment 230; refined in comment
322). Every card row shows the total split in two: **"Current bill:"**
(expenses dated up to the current bill's closing day — this is the amount
the user must pay) and a **"Next bill"** line (expenses dated after the
closing day, already in the next bill's window). Both are computed
server-side (`get_card_bill_total` returning current + next totals), and
rendered in both the desktop row and the mobile card. In the card view the
Next bill legend sits in the same label column as **Current bill** /
**Realized** (aligned rows, value-only columns on desktop).

**Live updates.** Every FlowGroup broadcast carries `next_bill_total` in
the canonical payload (`_flowgroup_payload` in `websocket_utils.py`):
card containers carry the card-level split, linked groups carry the
group-scoped projection. `FlowGroup_realtime.updateCardBillNext` syncs the
card-view rows and `dashboard_realtime` keeps the dashboard expense table
in sync — open credit-card groups show a **"Next bill: X"** line under the
pending amount, updated in real time as values change (no reload needed).
The dashboard row value is also exposed as `data-card-next-total`.

**Card view.** The card view is the regular FlowGroup page
(`/flow-group/<id>/edit/`) rendered with `is_card_view=True`:

- the Kids, Investments and Credit Card checkboxes and the linked-card
  dropdown are hidden (they do not apply to a card);
- a **Bill closing day** field (due day 1-31) is shown instead — editable
  for card containers;
- everything else (expenses, budget, realized amounts, bill-close toggle)
  behaves exactly like a normal FlowGroup.

## Editing, closing and deleting

- **Edit**: click the row (card view) or the edit button — name, due day and
  shared flag (`update_credit_card_ajax`).
- **Close bill**: the existing bill-close toggle
  (`toggle_credit_card_closed_ajax`); manual only.
- **Delete**: the regular FlowGroup delete; linked groups fall back to
  `linked_card=NULL` (they stop feeding the card but keep their expenses).

## Recurrence

Cards and linked groups are copied at every new period by the recurring
machinery (`finances/recurring_utils.py`, `finances/utils/flowgroup_utils.py`):
- `due_day` and the card link are carried over; linked groups are re-pointed
  to the card copy of the new period (matched by name; otherwise `NULL`);
- card copies start with `closed=False` (new open bill).

---

## API endpoints

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/credit-cards/create/` | POST | Create a card (name, due_day 1-31, is_shared, budgeted_amount) |
| `/api/credit-cards/update/` | POST | Edit name/due_day/is_shared |
| `/api/credit-cards/list/` | GET | List the period's cards (dropdown + sync), optional `include_totals` |
| `/api/credit-card/toggle-closed/` | POST | Close/reopen a card bill (pre-existing) |
| `/api/flow-group/<id>/delete/` | POST | Delete a card or group (pre-existing) |

Server-side validations: PARENT/ADMIN permission, non-empty name unique per
(family, name, period), `due_day` integer between 1 and 31, card must belong
to the same family/period.

## Real-time sync

Events broadcast over WebSocket (family group) on `transaction.on_commit`:
`flowgroup_created`, `credit_card_updated`, `credit_card_deleted`, plus the
regular `transaction_*` events carrying the flow-group payload
(`is_credit_card` / `linked_card_id` / `due_day`) so every client — including
the one that triggered the action — updates the Credit Cards box and the
FlowGroups card dropdown live. Front-end logic lives in
`finances/static/finances/js/credit_cards.js` (versioned `?v=` in the
template, CSP-safe, no inline handlers, i18n via `window.CREDIT_CARDS_I18N`).

## OTA migration of legacy data

`update_scripts/v1.7.2_credit_cards.py` runs during the update: every
FlowGroup with `is_credit_card=True` (all periods) becomes a recurring card
container (`is_recurring=True`, `linked_card=NULL`, `due_day` left NULL).
The script is idempotent and does NOT write the system version (the
post-update screen finalizes it).

## Tests

Covered by the **Credit Cards** suite (`test_credit_cards.py`, 20 tests
a–t, including row click/card view, past-due pill, over-budget warning and
the Current/Next Bill split) plus extensions in the FlowGroups and Dashboard
suites — see [TEST_SCRIPTS.md](TEST_SCRIPTS.md).

## Period-aware totals refresh (v1.8.1)

`refreshTotals()` (`credit_cards.js`) previously fetched
`?include_totals=1` WITHOUT `period`, so every WebSocket event
(transaction created/edited/deleted, card updated) overwrote the widget
with CURRENT-period totals — on a dashboard viewed in a past period the
widget diverged from the card page.

The fix:

- `#dashboard-config` (dashboard.html) exposes
  `data-selected-period` and `data-active-currency`; FlowGroup.html's
  `#flowgroup-config` exposes `data-active-currency` as well
  (`selected_period` was already there).
- `refreshTotals()` builds the query with `URLSearchParams`:
  `include_totals=1` plus `period` and `currency` from the config dataset,
  each appended only when non-empty. The server
  (`list_credit_cards_ajax`) already accepted both, so widget and card
  page always agree for the viewed period (same
  `get_card_bill_total(card, start_date)`).

## v1.8.0 bug fixes

- **Closed-bill due_day lock**: the due day of a closed card bill can only be
  changed through the Dashboard's global bill edit. The FlowGroup edit page
  clamps the value server-side and disables the input client-side
  (`FlowGroup.js`); the update-credit-card AJAX rejects direct changes with a
  400 unless `source=bill_edit` (sent by `credit_cards.js`).
- **Bill advance no longer duplicates recurring expenses**: when advancing a
  bill, fixed transactions owned by the recurring engine are skipped (the
  engine copies them into every period itself); only one-off post-closing
  expenses are pulled from the lineage (previous-period copies) of the card.

---

## v1.8.1 Overhaul (Cycle Boundary, Bill Payments, Next Bill & No Budget)

Starting in **v1.8.1**, periods before `FamilyConfiguration.card_cycle_start` preserve **legacy** (`v1.7.X`) card behavior inside Expense Flow Groups (`CLOSED` toggle + budget), while periods from `card_cycle_start` onward operate in **cycle mode**:

- **Legacy boundary (`card_cycle_start`)**: Configured once via the `credit_card_cycle_boundary` step on `/post-update/` (`apply_credit_card_cycle_boundary` + `update_scripts/v1.8.1_credit_card_cycle_migration.py`). Configuration-only: sets `card_cycle_start` and `card_cycle_migrated` without altering, moving, or deleting any existing credit card groups, transactions, or recurrence flags.
- **Pay / Paid toggle (`CreditCardBillPayment`)**: Each card exposes a toggle button (`Pay` transparent outline -> `Paid` green solid) that settles one or multiple payable bills in the chosen period, accounts them in `paid_in_period`, and supports full reversal. Paid bill links (clickable to jump directly to the paid statement period) live inside the card detail page (`FlowGroup.html`).
- **Closed / Paid bill lock & Edit Bill**: Cycle bills lock strictly by closing date (`today > closing_date`) or payment (`bill_paid`), showing `.row-bill-locked` indicators and `#closed-bill-locked-banner`. Only locked bills display the **Edit Bill / Lock Bill** toggle for corrections; open bills are directly editable.
- **Next Bill rollover (single DB row)**: Transactions dated after the closing date (`date > closing_date`) are excluded from the current bill, highlighted in **gold** (`.next-bill-expense-row`) in the card table, remain directly editable, and transfer in place (`UPDATE flow_group_id`) to the next period's card copy via `move_post_closing_card_transactions()` when the next period opens — disappearing from the previous period.
- **Dashboard Credit Cards box**: Each card displays three stacked indicators in the value column: **Paid bill** (red), **Open bill / Closed bill** (orange), and **Next bill** (blue, hidden once the next period opens).
- **No Budget on cycle cards**: `budgeted_amount`, over-budget warnings, `#budget-warning-container`, and `OVERBUDGET` notifications are removed from cycle-mode card containers (`linked_card_id is None`). Legacy cards and linked expense groups retain their budget behavior untouched.

---

## v1.8.2 Dashboard Estimated Expenses Fix

Starting in **v1.8.2**, `get_card_expense_totals(family, period_start_date, currency=None, period_end_date=None)` includes open cycle-mode credit card bills in Dashboard **Estimated Expenses** according to two rules:

1. **Paid bill(s) already exist in the period (`CreditCardBillPayment.paid_in_period == period_start_date`)**: both **Estimated** and **Realized** expenses for that card use the sum of the bill(s) paid in that period (the open bill is not added on top).
2. **No bill paid in the period and the card closes inside the period (`period_start_date <= closing_date <= period_end_date`, or `due_day` unset)**: **Estimated** expenses use the unpaid previous cycle bill if positive, or otherwise the current period's open bill total (`get_card_bill_total`, summing realized and unrealized items on the card and its linked groups, excluding Next Bill). **Realized** remains unaffected until paid.

When card items or cards change via AJAX/WebSocket, `credit_cards.js` also triggers `window.updateBalanceSheet()` so the Dashboard Balance Sheet stays synced in real time.

### Closed-bill editing (`Edit Bill` / `Editar Fatura`)

Activating **Edit Bill** on a closed or paid credit card bill (cycle or legacy mode) unlocks full correction capabilities on desktop, tablet (`lg:hidden` responsive action bar), and mobile:

- **Add New Item**: Remains visible and enabled whenever **Edit Bill** is active, including on historical closed bills where the next period already exists.
- **Default closed-bill date**: Adding an expense while **Edit Bill** is active defaults the date to the current cycle (`card_edit_default_date`: today if within the cycle, otherwise `closing_date`) so new entries land directly in the bill being edited instead of rolling over to **Next bill**.
- **Full item operations**: Adding, editing (description, amount, date, member), deleting, toggling **Realized**/**Fixed**, and reordering items all work cleanly while unlocked; `#new-item-template` and `#totals-row` stay anchored at the bottom of the table on remote reorders.
- **Cross-bill routing & sync**: Changing an item's date to another cycle bill moves it to that bill copy (`moved_direction`: `previous` or `next`) and keeps `CreditCardBillPayment.amount` (for paid cycle bills) and `budgeted_amount` (for legacy closed cards) synchronized.
- **Backend lock validation**: `save_flow_item_ajax`, `delete_flow_item_ajax`, and `toggle_transaction_fixed_ajax` forbid `CHILD` users from modifying locked non-next-bill items (`403`) and reject explicit `allow_closed_edit: false` requests on locked items (`400`), while allowing authorized Parent/Admin edits when unlocked.

---

*Added in v1.7.2 (issue #41); v1.8.0 fixes (issue #44); v1.8.1 cycle overhaul & period-aware totals refresh (issue #47); v1.8.2 dashboard estimated expenses & closed-bill editing fixes.*

---

## v1.9.0 Additions (Card Identifiers, Finite Recurrences & Amazon Queue)

- **Card Identifiers (`card_brand`, `card_last4`):** Optional brand (`VISA`, `MASTERCARD`, `AMEX`, `DISCOVER`, `ELO`, `OTHER`) and 4-digit suffix on card containers (`is_card=True`), validated backend-first and propagated across current/future period copies. Displayed as a subtle badge next to the card name on the Dashboard.
- **Finite Recurrences / Installments (`recurrence_total`, `recurrence_current`):** Transactions marked `is_fixed=True` support `recurrence_total=0` (indefinite) or `N > 0` (stops automatically after `N/N`). Post-closing Next Bill items move in-place preserving `1/N`. Shown as a clickable `1/10` pill next to the recurring button.
- **Amazon Pending Queue:** When experimental Amazon integration is enabled, items falling in the last closed bill or having conflicts (duplicates, currency mismatch, partial/locked refunds) appear in the **Amazon Pending Queue** inside the card view, with a pending pill (`Amazon: X`) on the Dashboard row. See [AMAZON_INTEGRATION.md](AMAZON_INTEGRATION.md).

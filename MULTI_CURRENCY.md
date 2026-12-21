# Multi-Currency (v1.8.0)

Each family currency behaves as an **independent instance** of SweetMoney for
the isolated modules: **Dashboard, Credit Cards, Bank Reconciliation and
Balances**. There is **no FX conversion and no exchange rates**: silos are
fully independent. **Investments** and **Shop Lists** are the exception —
they are GLOBAL screens (cross-currency) with the currency defined **per
record** (see `INVESTMENTS.md` and `SHOP_LISTS.md`).

Maximum of **3 currencies per family**: 1 default + 2 secondary.

---

## Concepts

| Concept | Definition |
|---------|------------|
| **Default currency** | Always derived from `FamilyConfiguration.base_currency`. It is NOT a `FamilyCurrency` row (single source of truth). |
| **Secondary currency** | `FamilyCurrency` row (`family`, `code`, `is_default=False`). Adding/removing only changes the chip menu; the data is never deleted. |
| **Active currency** | Resolved per request: `?currency=CODE` in the URL wins, then `request.session['currency']`; invalid/missing falls back to the default. |
| **Silo** | The set of FlowGroups (and their transactions/cards/balances) sharing one `currency` value. |
| **Legacy data** | Rows with `currency=''` belong to the default silo (kept visible so pre-1.8.0 data survives even before the OTA backfill runs). |

---

## Model changes (`finances/models.py`)

- **`FamilyCurrency`** (`unique_together = family, code`): secondary
  currencies enabled by the family.
- **`FlowGroup.currency`** (`CharField(3)`, default `''`): the silo stamp.
  `Period` deliberately does NOT gain a currency dimension —
  `starting_day`/`period_type` remain global per family
  (`unique_together = family, start_date` unchanged).
- **`Investment.currency`** / **`ShopList.currency`**: per-record currency
  for the two global screens.

The migration was generated with `makemigrations finances` (never
hand-written). `update_scripts/v1.8.0_multi_currency.py` backfills
`FlowGroup.currency`, `Investment.currency` (+ `plugin_code='cash'`) and
`ShopList.currency` with the family base currency. Idempotent.

---

## Helpers (`finances/utils/currency_utils.py`)

- `get_family_currencies(family)` → enabled codes, default first
  (union of `FamilyConfiguration.base_currency` + `FamilyCurrency` rows).
- `get_active_currency(request, family)` → the request's valid silo code
  (GET param > session > default).
- `set_session_currency(request, code)` → persists the chip choice.
- `flowgroup_currency_q(family, code, prefix='')` → the `Q` filter used by
  every isolated-module query (`prefix='flow_group__'` for Transaction
  queries through the group).
- `can_add_currency(family, code)` → `(error_key, allowed)` for duplicates
  and the 3-currency limit.
- The context processor `currency_menu` (in `context_processors.py`)
  resolves and persists the active currency server-side on every page
  render, exposing `active_currency` / `default_currency` to templates.

---

## Sidebar menu (`base.html` + `currency_menu.js`)

Interaction model (v1.8.0 rework, comments 230/322/**324**): the menu is
**click-only on every device** — hover never opens or closes it (the hover
machinery was removed in comment 324 after desktop hover proved unreliable;
the behavior is now identical to mobile). **Clicking the multi-currency
toggle inside the Dashboard pill** opens the submenu (clicking the pill's
Dashboard link itself only navigates — it never opens the menu). The
submenu **stays open** until a currency chip is picked (collapses before
navigating), **any other element of the page is clicked**, or `Escape` is
pressed. Currency-menu elements carry `data-action`, but the global
delegated click handler (`event_delegation.js`) **skips them** — the
handler used to call `preventDefault()` on every `[data-action]`, which
silently killed the chip anchors (menu closed without switching, desktop
and touch). Chips are plain anchors and navigate natively.

- The Dashboard button row carries the **currency toggle**: a compact
  exchange icon (`currency_exchange`) when the default currency is selected,
  or the **selected currency's code** in a non-default silo (the icon is
  replaced by the code text — the toggle carries the selected currency's
  identity).
- Toggle color reflects the state: **gray** (`bg-gray-200`, dark variants)
  when no secondary currency exists, **green** (`bg-green-100
  border-green-600 text-green-700`) once extras exist. `data-has-extras`
  drives both the color and the JS behavior.
- Clicking the toggle slides the **currency submenu** (`#currency-submenu`,
  `currency-submenu-open`) open/closed; `aria-expanded` is kept in sync.
  Hover has no effect anywhere (comment 324).
- The submenu shows the currency chips (server-rendered links keeping the
  current `?period=` and setting `?currency=`; active chip highlighted
  `bg-green-500 text-white`) and, when the member may add currencies, a
  **compact square Add button** (icon-only `+`, `aria-label="Add
  Currency"`, 24×24 on desktop; **+25% larger on touch screens** so the tap
  target is comfortable on mobile, `md:` restores the compact desktop size).
Selecting a chip **collapses the submenu immediately** (before navigation)
so the menu never stays open on the target page. When the family has more
than one currency, the toggle **always displays the active currency's code**
(the Dashboard silo currently open), updating on every switch.
- **Add Currency** opens the Generic Modal with a dropdown mirroring
  `CURRENCY_CHOICES` (already-added codes excluded). Server-side validation:
  member must be Parent/Admin, code must exist, not duplicated, max 3 —
  errors render inline in the modal.
- Removing a secondary currency (trash icon inside the same modal, with a
  `confirm()` override) hides the chip; **data is preserved** and re-adding
  restores visibility.

---

## Isolation rules (what every silo filter covers)

- **Dashboard** (`views_pages.py`): groups, income group, balance summary,
  YTD metrics, periods history and credit-cards box are filtered by
  `flowgroup_currency_q`.
- **Credit cards** (`views_ajax.py`): card creation stamps the active
  currency; `list_credit_cards_ajax` filters cards by silo.
- **Bank reconciliation / balances** (`views_ajax.py`,
  `views_utils.py`): bank balances are saved with the active currency and
  summaries/reconciliation filter by it.
- **Transactions** (`views_ajax.py` `save_flow_item_ajax`): the item
  follows its FlowGroup's silo (legacy empty groups fall back to the
  period currency).
- **Recurring engine** (`recurring_utils.py`): replicas copy the source
  group's `currency` so the period rollover recreates every silo's
  recurring structure; currencies are never crossed.
- **Realtime** (`websocket_utils.py`): payloads carry the silo currency
  (`group_currency` / `flow_group.currency` / `currency`). Clients ignore
  broadcasts from other silos so a foreign-currency save never mutates the
  active dashboard (`broadcastMatchesActiveCurrency` in `base.js` and
  `credit_cards.js`).

---

## Group and card names across silos (comment 333)

FlowGroup names are unique **per currency silo**: `unique_together =
('family', 'name', 'period_start_date', 'currency')` (migration
`0044_alter_flowgroup_unique_together`). The same name may exist in
different currencies of the same period (independent instances), but never
twice inside one silo.

Enforced at every entry point:

- `FlowGroupForm.clean_name` — scopes the check to the edited group's silo
  (legacy empty-currency rows resolve to their period's currency).
- Create/edit FlowGroup views (`views_pages.py`) — duplicate check filters
  by the active silo; the duplicate error and the CHILD budget error
  re-render `FlowGroup.html` with the full form context (previously they
  rendered a non-existent template and crashed with 500).
- `create_credit_card_ajax` / `update_credit_card_ajax` (`views_ajax.py`) —
  scoped to the requester's active silo / the card's own silo.

---

## Removing a secondary currency (v1.8.1)

`remove_family_currency_ajax` (`views_ajax.py`), inside one atomic request:

- **Default currency cannot be removed** (backend 400). The sidebar menu
  also never renders a remove button for the default chip
  (`currency_menu.js`), and the remove handler refuses the default code.
- **CURRENT period data is deleted**: every FlowGroup of the removed
  currency whose `period_start_date` equals the family's current period
  start (cards and normal groups included) is deleted together with its
  transactions (FK cascade).
- **Recreation is suppressed** before deletion: `suppress_group_recreation`
  (`recurring_utils.py`) unmarks the group's `is_recurring`, its
  transactions' `is_fixed`, and the most recent same-`(name, currency)`
  recurring group in a PREVIOUS period (with its fixed transactions), so
  `ensure_recurring_data_for_period` cannot recreate the currency's
  structure in future periods. `delete_flow_group_view` uses the same
  helper (single implementation, no duplicated logic).
- **Period rows**: a `Period` row stamped with the removed currency for the
  CURRENT date is deleted (so the removed currency's period disappears from
  period listings). Past Period rows are untouched.
- **Preserved**: past-period groups/transactions of the removed currency,
  BankBalances, and Investments (global records).
- The session falls back to the default currency if the removed code was
  active, and a `family_currency_changed` broadcast notifies every client.

### Historical access to removed-currency periods

`resolve_view_currency` (`finances/utils/currency_utils.py`) resolves the
silo for any period-scoped view (dashboard, bank reconciliation, cards
list, balance/YTD summaries and their AJAX endpoints):

1. If a `Period` row for the viewed start date carries a currency that is
   no longer active for the family, THAT currency is returned (view-only;
   the session is never written).
2. Otherwise, if the period contains data of exactly one removed currency
   (chip-added secondaries are never stamped into Period rows), that
   currency is returned so its history stays reachable.
3. Fallback: `get_active_currency` (chip navigation wins via `?currency=`).

The currency chip keeps listing only ACTIVE currencies; when a
removed-currency past period is displayed this way the dashboard renders
in that currency's silo/symbols, and periods history receives the resolved
currency. Visiting such a period never resurrects data in the current
period (suppression above).

---

## Login behavior

Login always opens the **default** currency. Opening any page with an
unknown `?currency=` value falls back to the default
(`test_multi_currency.py` covers both).

---

## Tests

`extras/Test Scripts/test_multi_currency.py` (runner target
`multi_currency`): menu/modal flow, 4th-currency rejection,
silo isolation for group/card/transaction, invalid `?currency=` fallback,
the v1.8.1 removal semantics (current-period deletion, past-period
preservation and reachability, broadcast, default-currency protection,
CHILD 403), the CHILD investments block, and the comment-333
name-reuse rules (same group/card name allowed across silos; true
duplicates rejected gracefully on both browser and AJAX paths).
Backend classes (`MultiCurrencyBackendTests`,
`CurrencyRemovalBackendTests`) cover the period machinery and the removal
view against a scratch DB (skipped without `DJANGO_SETTINGS_MODULE`).

---

## Related pages

- `INVESTMENTS.md` — global investments screen with per-record currency.
- `SHOP_LISTS.md` — global lists with per-list currency.
- `CREDIT_CARDS.md` — closed-bill `due_day` lock (v1.8.0 bugfix).

# SweetMoney Shopping Lists

## Overview

Shopping Lists are a collaborative feature that lets family members create reusable checklists of items with target prices and optional purchase links. Lists can be private (owner-only), shared with selected members, or visible to all parents/admins. Introduced in **v1.7.0** via migration `0037_shoplist_shoplistitem`.

Lists are **separate from the budget/period system** — they do not affect balances, categories, or realized totals. They are a lightweight planning aid (e.g. grocery lists, wish lists, recurring shopping runs).

---

## Data Model

### `ShopList`

Defined in [finances/models.py](../../../finances/models.py).

| Field | Type | Notes |
|-------|------|-------|
| `name` | `CharField(100)` | Display name |
| `family` | `ForeignKey(Family)` | Owning family (cascade delete) |
| `owner` | `ForeignKey(CustomUser, null=True)` | Creator; `SET_NULL` on user deletion |
| `is_shared` | `BooleanField(default=False)` | Whether member assignment is active |
| `currency` | `CharField(3, default='')` | **v1.8.0**: per-list currency; `''` = family base currency |
| `assigned_members` | `ManyToManyField(FamilyMember, blank=True)` | Members the list is shared with |
| `order` | `PositiveIntegerField(default=0)` | Manual sort order |
| `created_at` | `DateTimeField(auto_now_add=True)` | Creation timestamp |

**Ordering:** `['order', 'name']`

**Per-list currency (v1.8.0)**: each list can use its own currency, chosen
from the family's enabled silos (`FamilyConfiguration.base_currency` + up to
2 `FamilyCurrency` rows). The currency select appears next to the List Name
in both the create and edit forms; the dashboard card and the list rows show
the resolved symbol (per-list, falling back to the family base currency).
Cloning a list preserves its currency. Migration: `0042_shoplist_currency`.

### `ShopListItem`

| Field | Type | Notes |
|-------|------|-------|
| `description` | `CharField(255)` | Required |
| `amount` | `MoneyField` | `Money(max_digits=14, decimal_places=2, default_currency='USD')` |
| `link` | `URLField(500, blank=True)` | Optional purchase link |
| `realized` | `BooleanField(default=False)` | "Checked off" / purchased flag |
| `shop_list` | `ForeignKey(ShopList)` | Parent list (cascade delete) |
| `order` | `PositiveIntegerField(default=0)` | Drag-and-drop order |
| `created_at` | `DateTimeField(auto_now_add=True)` | Creation timestamp |

**Ordering:** `['order', 'description']`

The `amount` field uses [django-money](https://github.com/py-money/money). The currency is taken from the family's `Configuration.base_currency` at save time (not stored per-item beyond the `MoneyField` currency code).

---

## Access Control

Access is enforced in [finances/views/views_utils.py](../../../finances/views/views_utils.py) via two helpers.

### `can_access_shop_list(shop_list, family_member)`

| Role | Access |
|------|--------|
| **Owner** | Always (matched on `owner_id == family_member.user_id`) |
| **ADMIN** | All family lists |
| **PARENT** | All family lists (shopping lists are shared by nature) |
| **CHILD** | **Only** lists where `assigned_members` includes them |

### `get_visible_shop_lists(family, family_member)`

Returns the queryset for the dashboard:
- **ADMIN / PARENT** → all `ShopList` rows for the family
- **CHILD** → only rows where `assigned_members` contains the member

**Delete permission:** Only the **owner** or an **ADMIN** can delete a list. This is enforced in `delete_shop_list_ajax`.

---

## URLs & Views

Defined in [finances/urls.py](../../../finances/urls.py).

| URL Pattern | View | Method | Purpose |
|-------------|------|--------|---------|
| `/lists/` | `shop_lists_dashboard_view` | GET | Dashboard grid (desktop cards / mobile rows) |
| `/list/new/` | `create_shop_list_view` | GET/POST | Create form + handle submit |
| `/list/<id>/edit/` | `edit_shop_list_view` | GET/POST | Edit form, items table, totals |
| `/list/<id>/delete/` | `delete_shop_list_ajax` | POST (AJAX) | Delete list + items |
| `/list/<id>/clone/` | `clone_shop_list_ajax` | POST (AJAX) | Clone list + items |
| `/api/shop-list/item/save/` | `save_shop_list_item_ajax` | POST (AJAX) | Create/update item |
| `/api/shop-list/item/delete/` | `delete_shop_list_item_ajax` | POST (AJAX) | Delete item |
| `/api/shop-list/item/reorder/` | `reorder_shop_list_items_ajax` | POST (AJAX) | Reorder items |

All views require `@login_required`. AJAX views additionally require the `X-Requested-With: XMLHttpRequest` header and use `@require_POST`.

---

## Frontend Architecture

### Templates

| Template | Purpose |
|----------|---------|
| [ShopListDashboard.html](../../../finances/templates/finances/ShopListDashboard.html) | Dashboard: responsive grid of cards (desktop) + swipeable rows (mobile) |
| [ShopLists.html](../../../finances/templates/finances/ShopLists.html) | Edit/create a single list: name, share toggle, members, items table |

### JavaScript

| File | Purpose |
|------|---------|
| [ShopListDashboard.js](../../../finances/static/finances/js/ShopListDashboard.js) | Dashboard clone/delete, GenericModal confirmations, mobile swipe |
| [ShopLists.js](../../../finances/static/finances/js/ShopLists.js) | Edit page: item CRUD, drag-and-drop reorder, realized toggle, mobile swipe, Back button dirty-check, amount-field money mask + cursor positioning + calculator |

### CSP Configuration

All i18n strings, URLs, and CSRF token are passed to JS via a hidden `<div>` config block (`#shoplists-config` on the dashboard, `#shoplist-config` on the edit page) with `data-*` attributes. **No inline event handlers** — all clicks go through `data-action` delegation (see [finances/static/finances/js/event_delegation.js](../../../finances/static/finances/js/event_delegation.js)).

### GenericModal Integration

All user confirmations and error alerts use [generic_modal.js](../../../finances/static/finances/js/generic_modal.js):

- `window.GenericModal.confirm(message, title)` → `Promise<boolean>` (Continue = `true`, Cancel = `false`)
- `window.GenericModal.alert(message, title)` → `Promise<boolean>`

Native `confirm()` / `alert()` are **forbidden** (they block the UI thread and break mobile touch chains).

---

## Key Behaviors

### Item Persistence

Items are saved **immediately** to the DB via AJAX on each add/edit/toggle/delete (unlike the budget system, which batches saves). The list **metadata** (name, `is_shared`, `assigned_members`) is saved only when the user clicks **Save** (form POST).

### Clone (Draft Mode)

When a user clicks **Clone** on the dashboard:

1. `clone_shop_list_ajax` creates a new `ShopList` + copies all items into the DB.
2. The new list id is stored in `request.session['pending_clone_id']`.
3. The user is redirected to the new list's edit page with `is_just_cloned = True` in the context.

The clone is a **draft** until the user clicks **Save**:
- **Save** → `edit_shop_list_view` POST clears `pending_clone_id` from the session. The clone is now permanent.
- **Back** (without saving) → the edit page detects `is_just_cloned` and shows an "unsaved changes" modal. Confirming calls `delete_shop_list_ajax` to remove the draft, then navigates to the dashboard.

This guarantees a clone is never left orphaned in the DB if the user navigates away.

### Back Button (Unsaved Changes Detection)

The edit page captures the initial form state on load. When **Back** is clicked:

1. `checkFormDirty()` compares current form field values against the snapshot (using unique keys — `id`, or `name|value` for checkboxes).
2. If dirty **or** the list is a fresh clone, a GenericModal asks "You have unsaved changes. Leave?".
3. **Cancel** keeps the user on the page; **Continue** proceeds to navigate (deleting a draft clone if applicable).

Item-row inputs (description/link/amount) are excluded from dirty tracking because they are persisted via AJAX independently of the form.

### Mobile Interactions

- **Dashboard rows:** swipe left to reveal Edit / Clone / Delete action buttons. The swipe only starts on a deliberate horizontal gesture (with vertical-scroll suppression), so tapping a row to open it no longer triggers an involuntary shift. The hidden action buttons are clipped by the rows container so their edge does not peek past the page padding.
- **Edit page items:** swipe left to reveal Edit / Delete. Tapping **Edit** snaps the row back to center and switches it to inline edit mode (same as the Flow Group behavior); the mobile action buttons and the global dispatcher do not double-handle the click.
- **Cancel an edit:** while a row is in inline edit mode, swipe **right** cancels the edit and returns the row to display mode (the new-item template row is discarded via cancel-new-row). Vertical scrolling is ignored so it does not trigger accidental cancels.
- **Toggle realized:** in display mode, a quick **tap** on an item row toggles its realized (checked-off) state — same as the Flow Group. (The dedicated realized toggle is in a desktop-only column, so on mobile tapping the row is how you check an item off.) Taps on buttons/inputs are passed through to those controls.
- **Delete confirmation:** always via GenericModal (native `confirm()` blocks touch events on mobile).

### Desktop Interactions

- **Dashboard cards:** hover (with a 0.4s delay) reveals Clone / Delete buttons in the bottom-right corner. Clicking the card itself navigates to edit (no separate Edit button needed).
- **Edit page items:** click Edit to inline-edit, drag the handle to reorder, click the realized toggle to check off.

### Amount Field Behavior

The item amount inputs (`input[data-field="amount"]`) share the same money-input behavior as the Flow Group / budget system, via the shared utilities in `utils.js` (no per-page duplication):

- **Locale money mask** — typed values are reformatted on every keystroke with the family's thousand/decimal separators (`FinancesUtils.initializeMoneyInputs` → `applyMoneyMask`), and the cursor is restored to the correct position.
- **Cursor positioning** — on the **first** focus of a field the caret jumps to the end; subsequent clicks allow free caret movement. State is captured on `keydown`/`touchstart`/`mousedown` for accurate caret restoration while typing/deleting.
- **Load-time formatting** — server-rendered values (`floatformat:2`, standard `"1234.56"`) are reformatted to the family locale on page load via `formatAmountForInput` (parseFloat-based, so comma-decimal families do not misparse the dot-rendered value).
- **Calculator modal** — typing an operator (`+`, `-`, `*`, `/`, `(`, `)`) with a value present opens the money calculator (`FinancesCalculator`).

Submitted amounts are sent locale-formatted and parsed server-side by `normalize_decimal_input` (see [save_shop_list_item_ajax](../../../finances/views/views_ajax.py)), which accepts both standard and locale formats.

---

## Form

[ShopListForm](../../../finances/forms.py) (`forms.ModelForm`):

| Field | Type |
|-------|------|
| `name` | `TextInput` |
| `is_shared` | `CheckboxInput` |
| `assigned_members` | `ModelMultipleChoiceField` (CheckboxSelectMultiple) |

The `assigned_members` queryset is scoped to the family in `__init__`.

---

## Total Calculation

`total_amount` (all items) and `total_realized` (sum of items where `realized=True`) are computed in the view from `money_to_decimal(item.amount)`. Both are passed to the template and rendered in the items table totals row — **Total** and **Realized** — mirroring the Flow Group layout (desktop: stacked values in the Amount column; mobile: label + value rows). They are re-calculated client-side in `updateTotals()` after every item change; each row's `data-amount` and `data-realized` attributes drive the JS totals (`#total-expenses-desktop/mobile` and `#total-realized-desktop/mobile`).

---

## Currency

The display currency is the family `Configuration.base_currency` (default `USD`). The currency symbol is resolved via `get_currency_symbol(currency)` and passed to both templates. Amounts are rendered with locale-aware separators (`decimal_separator`, `thousand_separator`) read from the family config.

---

## Security Considerations

1. **Family isolation** — every query filters on `family=family`; a user can never see another family's lists.
2. **AJAX header required** — all mutating endpoints reject requests without `X-Requested-With: XMLHttpRequest`.
3. **CSRF** — all POST endpoints require a valid CSRF token (sent via `X-CSRFToken` header).
4. **Role enforcement** — CHILD users cannot access lists they are not assigned to (403).
5. **Delete restriction** — only owner or ADMIN can delete.
6. **CSP compliant** — no inline scripts/handlers; all config via `data-*` attributes.

---

## Version History

| Version | Changes |
|---------|---------|
| 1.7.0 | Initial Shopping Lists feature (models, views, templates, clone draft mode, GenericModal integration) |

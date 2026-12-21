# Realtime Broadcasts (WebSocket Sync)

Every mutating endpoint MUST notify connected family members in real time
(Manager requirement, issue #47 comment 467). This page is the canonical
catalog of broadcast message types, their emitters and their client handlers,
plus the per-screen audit result delivered for v1.8.1 (T17–T23).

## Architecture rules

- **Server**: `WebSocketBroadcaster.broadcast_to_family(family_id, message_type,
  data, actor_user)` (`finances/websocket_utils.py`) fans out to the family
  group `family_<id>` (Redis channel layer; InMemory fallback in dev).
  Typed wrappers (`broadcast_transaction_created`, `broadcast_shoplist_created`,
  …) build the canonical payload — ONE builder per message type feeding BOTH
  the WebSocket frame and (where applicable) the AJAX response. Never invent a
  second payload shape.
- **Broadcast after commit**: endpoints running inside
  `db_transaction.atomic()` must broadcast via `db_transaction.on_commit(...)`;
  non-atomic endpoints broadcast inline after the save. A broadcast for data
  that is not yet committed makes the receiving client re-fetch stale state.
- **Actor**: the broadcast reaches every family member INCLUDING the actor.
  The payload carries `actor: {id, ...}`; client handlers either apply
  idempotently (re-fetch/upsert keyed by row id) or skip their own action by
  comparing `actor.id` with `#base-config[data-user-id]`.
- **Hard rule**: the actor's own UI NEVER depends on receiving its own
  broadcast — every save flow renders the actor's row from the AJAX response
  first. A dead or slow WebSocket must not hide the actor's own save
  (regression-tested in `test_sync.py`).
- **Client wiring**: `base.js` registers global handlers on `wsManager`,
  applies the currency-silo guard (`broadcastMatchesActiveCurrency`) and
  dispatches DOM events (`realtime:<topic>:<verb>`) consumed by page modules
  (`dashboard_realtime.js`, `FlowGroup_realtime.js`, `bank_reconciliation.js`,
  `investments.js`, `ShopLists.js`, `ShopListDashboard.js`, …).
- **CSP**: WebSocket connects same-origin only (`ws(s)://<same host>`);
  cross-origin sockets are blocked by `connect-src 'self'`.

## Message-type catalog (v1.8.1)

| Message type | Emitter endpoint(s) | Client handler(s) | Effect on other clients |
|---|---|---|---|
| `transaction_created` | `save_flow_item_ajax` | base.js → `realtime:transaction:created`; dashboard, FlowGroup, bank_reconciliation | Row appears; recon summary re-fetches (T22) |
| `transaction_updated` | `save_flow_item_ajax`, `toggle_transaction_fixed`, `toggle_kids_group_realized` | base.js → dashboard / FlowGroup / bank_reconciliation | Row updated in place; recon summary re-fetches (T22) |
| `transaction_deleted` | `delete_flow_item_ajax` | base.js → dashboard / FlowGroup / bank_reconciliation | Row removed; recon summary re-fetches (T22) |
| `flowgroup_created` | flowgroup create page, `create_credit_card_ajax` | base.js → dashboard | Group card appears |
| `flowgroup_updated` | `edit_flow_group_view`, `toggle_flowgroup_recurring`, `toggle_kids_group_realized` | base.js → dashboard / FlowGroup | Group card/rows updated |
| `flowgroup_deleted` | `delete_flow_group_view` | base.js → dashboard | Group card removed |
| `flowgroup_reordered` | `reorder_flow_groups_ajax` (**T17**) | base.js → `realtime:flowgroup:reordered` → `DashboardRealtime.reorderFlowGroups` | Dashboard group rows re-sort (no reload) |
| `flowgroup_items_reordered` | `reorder_flow_items_ajax` (**T18**) | base.js → `realtime:flowgroup:items:reordered` → `FlowGroup_realtime.js` | FlowGroup item rows re-sort (no reload) |
| `income_items_reordered` | `reorder_income_items_ajax` (**T18**) | base.js → `realtime:income:items:reordered` → dashboard income widget | Income widget rows re-sort (no reload) |
| `period_created` | `create_period_ajax` (**T19**) | base.js | Period dropdown refreshed via `get_periods_ajax` |
| `period_data_imported` | `copy_previous_period_ajax` (**T20**) | base.js | Viewers of the imported period reload once |
| `period_deleted` | `delete_period_ajax` | base.js | Period dropdown refreshed |
| `bank_balance_updated` | `save_bank_balance_ajax` | base.js → bank_reconciliation | Balance rows/summary refresh |
| `bank_balance_deleted` | `delete_bank_balance_ajax` | base.js → bank_reconciliation | Balance row removed |
| `reconciliation_mode_changed` | `toggle_reconciliation_mode_ajax` | base.js → bank_reconciliation | Mode toggle syncs |
| `investment_updated` | `add_investment_ajax`, `edit_investment_ajax`, `deposit_investment_ajax` (**T21**), `withdraw_investment_ajax` (**T21**) | investments.js | Investment cards/totals refresh live |
| `investment_balance_updated` | `edit_available_balance_ajax`, `deposit_investment_ajax` (**T21**) | investments.js | Available-balance card refreshes live |
| `shoplist_created` | `create_shop_list_view` (POST), `clone_shop_list_ajax` (**T23**) | ShopListDashboard.js | List card appears (reload once; card markup is server-rendered) |
| `shoplist_updated` | `edit_shop_list_view` (POST) (**T23**) | ShopListDashboard.js, ShopLists.js | List name/symbol updated in place |
| `shoplist_item_saved` | `save_shop_list_item_ajax` (**T23**) | ShopLists.js (row upsert), ShopListDashboard.js (count/total) | Item row appears/updates; list aggregates refresh |
| `shoplist_item_deleted` | `delete_shop_list_item_ajax` (**T23**) | ShopLists.js, ShopListDashboard.js | Item row removed; list aggregates refresh |
| `shoplist_items_reordered` | `reorder_shop_list_items_ajax` (**T23**) | ShopLists.js | Item rows re-sort (no reload) |
| `shoplist_deleted` | `delete_shop_list_ajax` (**T23**) | ShopListDashboard.js | List card removed |
| `family_currency_changed` | currency add/remove | base.js → full refresh | Silo change syncs |
| `credit_card_created`/`_updated`/`_deleted` | credit-card AJAX endpoints, `toggle_credit_card_closed` (updated) | credit_cards.js / base.js | Card widget rows sync |
| `balance_updated` | generic balance helper | base.js | Generic balance refresh |
| `configuration_updated` | family configuration save | base.js | Config-dependent UI refreshes |
| `member_added` / `member_updated` / `member_removed` | family member management | base.js | Member lists sync |
| `notification_created` / `notification_removed` | notifications subsystem | websocket_manager.js → `realtime:notification` | Notification badge updates |

Out of scope (read-only): every `list_*`/`get_*` AJAX endpoint.

## Per-screen audit result (v1.8.1, comments 467/469)

| Screen | Field/item | Endpoint | Message type | Before → After |
|---|---|---|---|---|
| Dashboard | Group order (drag) | `reorder_flow_groups_ajax` | `flowgroup_reordered` | broadcast dropped (no JS handler) → **handled** (T17) |
| Dashboard | Income item order | `reorder_income_items_ajax` | `income_items_reordered` | no broadcast → **broadcast + handled** (T18) |
| Dashboard | New period | `create_period_ajax` | `period_created` | no broadcast → **broadcast + dropdown refresh** (T19) |
| Dashboard | Copy previous period | `copy_previous_period_ajax` | `period_data_imported` | no broadcast → **broadcast + targeted reload** (T20) |
| Dashboard | Transactions, balances, mode toggle, period delete, currency add/remove | (pre-existing) | see catalog | already broadcasting (verified, not rewritten) |
| FlowGroups | Item order | `reorder_flow_items_ajax` | `flowgroup_items_reordered` | no broadcast → **broadcast + handled** (T18) |
| FlowGroups | Create/edit/delete group, transactions, recurring/fixed toggles | (pre-existing) | see catalog | already broadcasting |
| Investments | Deposit | `deposit_investment_ajax` | `investment_updated` + `investment_balance_updated` | no broadcast → **both broadcast** (T21) |
| Investments | Withdraw | `withdraw_investment_ajax` | `investment_updated` | no broadcast → **broadcast** (T21) |
| Investments | Add/edit, available-balance edit | (pre-existing v1.8.1 T13/T14) | `investment_updated` / `investment_balance_updated` | already broadcasting |
| Bank Reconciliation | Income/expenses/calculated/%/discrepancy summary | (reaction to transaction events) | `transaction_created/_updated/_deleted` | stale until reload → **summary re-fetches live** (T22) |
| Bank Reconciliation | Balances, mode toggle | (pre-existing) | `bank_balance_*`, `reconciliation_mode_changed` | already broadcasting |
| Shop Lists | List create / clone / rename / delete; item save / delete / reorder | all 7 endpoints (**T23**) | `shoplist_*` | no broadcast → **all broadcast + handled** (flagged scope, comment 469) |

Duplicate-prevention note: `copy_previous_period_ajax` refuses a non-empty
target period server-side (400) — the import broadcast + the server guard
together prevent the second-user double-copy scenario.

## Testing

`extras/Test Scripts/test_realtime_broadcast.py` (suite target
`run_tests.sh --run realtime`) asserts for every mutating endpoint:

1. **Emission**: the actor's page captures the expected message type through
   an in-page `wsManager.registerHandler` hook while the endpoint is driven
   through the same session (`window.__broadcasts`).
2. **Delivery**: two-client flows (short-lived second browser, different
   user, always `quit()` in `finally`) verify the second client applies the
   change WITHOUT a manual reload — group/income reorders, new period in the
   dropdown, deposit on the investments screen, transaction events refreshing
   the reconciliation summary, shop list item save/delete.

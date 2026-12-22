# Amazon Integration (Experimental) — v1.9.0

SweetMoney v1.9.0 introduces an **experimental** Amazon integration supporting **Canada (`amazon.ca` — CAD)**, **United States (`amazon.com` — USD)**, and **Brazil (`amazon.com.br` — BRL)**.

> **Important:** Because Amazon does not offer an official consumer order API, this integration uses [`alexdlaird/amazon-orders`](https://github.com/alexdlaird/amazon-orders) (MIT license) to parse consumer account pages. Treat it as **experimental** and keep `amazon-orders==6.0.*` updated when rebuilding the Docker container.

---

## Key Concepts

| Concept | Purpose |
|---------|---------|
| **Experimental Toggle** | `FamilyConfiguration.experimental_amazon_enabled` (default `False`). Enable in **Settings → Amazon**. |
| **AmazonConnection** | Per-family Amazon account (`amazon.ca`, `amazon.com`, `amazon.com.br`) with Fernet-encrypted cookies/credentials. |
| **Card Identifiers** | Optional `FlowGroup.card_brand` and `FlowGroup.card_last4` on credit card containers (`is_card=True`), propagated across periods. |
| **AmazonPaymentMethodMapping** | Explicit mapping from an Amazon payment label (e.g. `Visa ending in 4321`, `Interac Debit`) to a Credit Card, Amazon Debit FlowGroup, or Ignore. |
| **AmazonSyncItem** | Deduplication, audit, and queue record (unique per `(connection, external_key)`). |
| **Amazon FlowGroup** | Expense FlowGroup with `is_amazon=True` (max 1 per `(family, period_start_date, currency)`). Tracks **debit** purchases in balance and shows **credit card** Amazon purchases below as conference-only. |

---

## Authentication & Security

1. **Cookie Import (Recommended / Passwordless):**
   - Log in to Amazon in your own browser, export session cookies as JSON (e.g. Cookie-Editor / EditThisCookie), and paste them in **Settings → Amazon → Import Cookies**.
   - Avoids storing your Amazon password and bypasses interactive 2FA/CAPTCHA hurdles safely.
2. **Credentials + TOTP / Interactive OTP (`amazon-orders[browser]`):**
   - Uses Playwright headless Chromium inside the Docker container (`INSTALL_AMAZON_BROWSER=true`) to handle AWS WAF JavaScript challenges.
   - Supports optional TOTP secret key for automated relogin, or pauses (`OTP_REQUIRED`) and prompts for the 6-digit OTP code in the UI.
   - **Visual CAPTCHA policy:** Visual CAPTCHAs are **never** bypassed or solved automatically. When Amazon demands one, status becomes `CAPTCHA_REQUIRED` and the user is asked to use Cookie Import.
3. **Encryption & Backups:**
   - All secrets (`encrypted_cookies`, `encrypted_email`, `encrypted_password`, `encrypted_otp_secret`) are **Fernet-encrypted** at rest using `SWEETMONEY_ENCRYPTION_KEY` (or a deterministic key derived from `SECRET_KEY`).
   - **JSON backups strip all 4 secret fields** before writing the backup file — credentials and cookies are never exported.

---

## Routing & Queue Rules

### Credit Card Purchases
- **Open bill (current or Next Bill):** Automatically imported (`realized=True`) into the matching card. If an installment plan (`Nx`) is detected (e.g., `amazon.com.br` `10x de R$ 50,00`), the transaction is created as `is_fixed=True`, `recurrence_total=N`, `recurrence_current=1`, with the installment amount.
- **Last closed bill:** Staged in **Amazon Pending Queue** inside that credit card's detail page (`FlowGroup.html`) with status `PENDING_LAST_CLOSED`. Approving imports it and keeps `CreditCardBillPayment.amount` synced.
- **Conflicts:** Manual duplicates (`±3 days`, same amount), currency mismatches, and partial/locked refunds are queued inside the card with dedicated resolution buttons (`Approve & Import`, `Link Existing`, `Remove Original`, `Deduct Refund`, `Ignore`).
- **Older closed bills:** Automatically ignored.

### Debit Purchases & Amazon FlowGroup
- Debit payment methods (Interac, Checking, Pix, Boleto, or explicitly mapped `DEBIT`) route to the family's `is_amazon=True` FlowGroup for the period and currency.
- **Top table (Debit):** Summed normally into the FlowGroup total and Dashboard balance.
- **Bottom table (Credit Card Conference):** Shows all Amazon credit card purchases (including replicated installments `2/N .. N/N`) split into:
  1. **Paid in This Period** (`CreditCardBillPayment.paid_in_period == period_start_date`)
  2. **Current Bill (Open / Awaiting Payment)**
  3. **Next Period (Next Bill)**
- The conference table **never** affects the balance a second time.

### Refunds & Chargebacks
- **Full refund on open bill (or Next Bill / debit FlowGroup):** Automatically deletes the original transaction, disables `is_fixed` on any replicated installment copies for the same order, and marks both records `REFUNDED`.
- **Partial refund or locked/paid bill refund:** Queued as `CONFLICT_REFUND` in the card's Amazon Pending Queue for user confirmation.

---

## Celery Background Tasks
- `finances.tasks.sync_amazon_connection_task(connection_id, triggered_by_user_id=None)`: concurrency-locked via cache/Redis; creates internal notifications for Admins/Parents on `AUTH_EXPIRED` or `CAPTCHA_REQUIRED`.
- `finances.tasks.sync_all_amazon_connections_task()`: scheduled daily at `03:30` via `CELERY_BEAT_SCHEDULE` for active auto-sync connections.

---

## Docker Rebuild
`need_container_update.txt` is bumped to `v1.9.0` because `requirements.txt` adds `amazon-orders[browser]==6.0.*` and `cryptography>=42.0.0`, and `Dockerfile` installs Playwright Chromium (`ARG INSTALL_AMAZON_BROWSER=true`).

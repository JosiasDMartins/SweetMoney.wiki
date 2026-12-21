# SweetMoney Post-Update Screen

## Overview

Starting with v1.7.2, SweetMoney has a **standard post-update screen** that runs on the first startup after any update. While the database version (`SystemVersion`) differs from the code version (`VERSION` in `finances/context_processors.py`), the whole system is **locked**: every request is redirected to `/post-update/`, where migrations and pending update scripts run automatically, corrective steps are executed, and the version is finalized.

This screen is the single place where the DB version is written after an update. It covers all update paths:

- **OTA local update** (new files already in the container/checkout)
- **OTA GitHub update** (zip downloaded and extracted, server reloaded)
- **Backup restore** of a database taken on an older version

```mermaid
graph TD
    BOOT([Server startup / request]) --> MW{SystemVersion DB != VERSION code?}
    MW -->|No| NORMAL([Normal system flow])
    MW -->|Yes| LOCK[PostUpdateRequiredMiddleware locks system - redirects to /post-update/]
    LOCK --> SCREEN[GET /post-update/]
    SCREEN --> PHASE[Run migrations + pending update scripts]
    PHASE --> PHASEOK{Phase OK?}
    PHASEOK -->|No| RETRY[Error screen + Try Again]
    RETRY --> PHASE
    PHASEOK -->|Yes| STEPS{Pending corrective steps?}
    STEPS -->|Yes| ID1[Stage 1 - select an admin + password]
    ID1 --> ID2[Stage 2 - choose general admin + set password - others demoted]
    ID2 --> FIX[Stage 3 - assign a unique email to every user]
    FIX --> STEPS
    STEPS -->|No| OKBOX['Update completed' + OK button]
    OKBOX --> FINALIZE[POST /post-update/finalize/ - writes SystemVersion = VERSION]
    FINALIZE --> UNLOCK([System unlocked - redirect to dashboard/login])
```

---

## Trigger Condition

`SystemVersion` (DB) `!=` `VERSION` (code) means **"update applied, waiting for finalization"**.

Why this is safe for the version display: the `VERSION` constant comes from the new code files (already on disk after the update), while `db_version` is read from the database on every request. Once the screen's **OK** writes `SystemVersion = VERSION`, every page immediately shows the new version — no extra restart is needed (the context processor reads the DB per request).

---

## Middleware

`finances/middleware.py` — `PostUpdateRequiredMiddleware` (registered right after `SetupRequiredMiddleware`).

Redirects **every** request to `/post-update/` except:

- `/static/` and `/post-update/` (prefixes)
- `/api/health-check/` (used by the updater to probe the server)
- PWA files (`/manifest.json`, `/serviceworker.js`, `/offline/`)
- `/setup/` and `/restore-backup/` (first install / restore flows)
- Logout routes (`/auth/logout/`, `/auth/logged-out/`, `/logout/`)

Database errors inside the check let the request through (SetupRequiredMiddleware / setup flow handle broken databases).

---

## Screen Flow (`/post-update/`)

### 1. Automatic phase (server-side, once)

On the first `GET`, the screen runs:

1. `run_migrations()` (`makemigrations` + `migrate`)
2. Every pending update script (`get_available_update_scripts()` + `execute_update_script()`)

Results are kept in the session. On failure the screen shows the output with a **Try Again** button; the version is not written and the system stays locked.

**Persistent once-per-version marker (v1.8.0, comment 230).** The
"automatic phase runs once" guarantee is enforced by the `UpdatePhaseState`
model (`finances.migrations.0043`), not by the session: the phase writes one
`UpdatePhaseState` row per target code version **after migrations and update
scripts succeed**, and subsequent requests skip the phase when the row
exists. Before v1.8.0 the guard was session-scoped, so every fresh browser
session — and every server reboot — re-executed the update scripts while the
DB version lagged behind (idempotency broke). The **Try Again** endpoint
clears the persistent marker for the running version along with the session
results, so a deliberate retry always re-runs the phase.

### 2. Corrective steps

Steps are registered in `finances/post_update_steps.py` — an **extensible registry** for future corrective actions. Each step declares an `id` and a `check()` that returns `None` when nothing is pending.

#### Step `assign_emails` (v1.7.2)

Login is strictly by email, so every non-ADMIN user must have one. Users without email **cannot log in**, which is why the screen works **without login**. It runs in three stages:

**Stage 1 — Identify** (`POST /post-update/identify/`, rate-limited to 5 attempts per session): a dropdown lists **every ADMIN user** of the account (`username (family)`). The user selects one, enters that admin's password and clicks **Next**.

**Stage 2 — Choose the general admin** (`POST /post-update/choose-admin/`): the dropdown lists all existing admins plus the option **"Create a new admin for my family"** (which creates a new technical admin with the standard `admin_<family>_NN` naming). A warning states that the selected user will be **BLOCKED for login** (admin accounts are only reachable through permission elevation). Selecting an option reveals the **password + confirmation** fields (the password is set on the chosen admin; for a new admin it is its initial password). On confirm, every other admin is automatically demoted to **PARENT** (and will then need an email like any other user).

**Stage 3 — Assign emails**: lists **every non-admin user** of the account with an email box each. A banner at the top reminds that emails must be unique (not even shared across families). The **OK** button stays disabled until every box is filled; on save, format and global uniqueness are validated (`POST /post-update/save-emails/`) and duplicated emails are reported per user. The loop repeats until every non-admin user of **every family** has a unique email.

#### Step `credit_card_cycle_boundary` (v1.8.1)

When upgrading families with credit-card groups, `check_credit_card_cycle_migration()` ensures the user explicitly confirms the **last legacy (`v1.7.X`) period** (`FamilyConfiguration.card_cycle_start`, `card_cycle_migrated`):

- Pre-selects a smart recommendation (`last_legacy_period` before the current month for `v1.8.0` families, or `v1.7.X` boundary).
- `POST /post-update/save-card-cycle/` executes `apply_credit_card_cycle_boundary()`, preserving legacy `CLOSED` behavior on periods `<= last_legacy_period` and setting `card_cycle_start` to the following period without altering any existing credit card data or transactions.
- Prepared during the automatic update phase by `update_scripts/v1.8.1_credit_card_cycle_migration.py`.

### 3. Finalization

With no pending steps, the screen shows **"Update to vX.Y.Z completed successfully!"** with an **OK** button → `POST /post-update/finalize/` writes `SystemVersion = VERSION` and unlocks the system.

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/post-update/` | GET | Renders the screen; runs the automatic phase once per session |
| `/post-update/retry/` | POST | Clears the recorded phase result **and the persistent `UpdatePhaseState` marker for the running version**, then retries migrations/scripts |
| `/post-update/identify/` | POST | Stage 1: authenticates with an admin from the dropdown; rate-limited |
| `/post-update/choose-admin/` | POST | Stage 2: chooses/creates the general admin, sets its password, demotes the others |
| `/post-update/step-data/` | GET | Payload of the current stage + pending steps |
| `/post-update/save-emails/` | POST | Saves emails (format + uniqueness validation), re-checks pendings |
| `/post-update/finalize/` | POST | Writes the version and unlocks; blocked while steps are pending |

---

## Who Writes the Version Now

| Writer | Before v1.7.2 | Since v1.7.2 |
|--------|---------------|--------------|
| `apply_local_updates()` | ✅ (before reboot) | ❌ — post-update screen finalizes |
| `download_github_update()` | ✅ (before reboot) | ❌ — post-update screen finalizes |
| `apply_updates_programmatically()` (backup restore) | ✅ | ❌ — post-update screen finalizes |
| `initial_setup_view()` | ✅ | ✅ (fresh installs never see the screen) |
| Post-update screen | — | ✅ (only writer) |

Update scripts (in `update_scripts/`) must **not** write `SystemVersion` — see `OTA Update System.md` for the current script template.

---

## Key Files

| File | Role |
|------|------|
| `finances/middleware.py` | `PostUpdateRequiredMiddleware` — system lock |
| `finances/models.py` | `UpdatePhaseState` — persistent once-per-version marker (v1.8.0) |
| `finances/views/views_post_update.py` | Screen + endpoints |
| `finances/post_update_steps.py` | Extensible registry of corrective steps |
| `finances/utils_user.py` | `get_users_missing_email()` and email/username validators |
| `finances/templates/finances/post_update.html` | Standalone screen (same base as login/setup) |
| `finances/static/finances/js/post_update.js` | Identify / choose-admin / save-emails handlers (CSP-compliant, no inline JS) |
| `finances/templates/finances/post_update.html` + `profile.html` | Translations served as `<script type="application/json">` data blocks parsed by the JS (comment 322) — no executable inline scripts under `script-src 'self'` |
| `wimm_project/settings.py` | Middleware registration |

---

## Adding a New Corrective Step (future updates)

1. Add a `check()` function that returns `None` when nothing is pending.
2. Append `{'id': 'my_step', 'check': my_check}` to `STEPS` in `finances/post_update_steps.py`.
3. Render the step's UI in `post_update.html` (guarded by `step.id == 'my_step'`) and handle it in `post_update.js` / `views_post_update.py`.

The system stays locked until every registered step reports no pending work — a failing `check()` is treated as pending (fail-safe).

---

## Version History

| Version | Changes |
|---------|---------|
| 1.8.1 | Added the `credit_card_cycle_boundary` corrective step (`POST /post-update/apply-card-boundary/`) and `update_scripts/v1.8.1_credit_card_cycle_migration.py` to select the legacy vs. per-cycle credit card boundary safely. |
| 1.8.0 | Automatic phase is now **once per target version across sessions and reboots**: persistent `UpdatePhaseState` marker (migration 0043) replaces the session-only guard; target-version comparison normalizes comma/decimal separators; **Try Again** also clears the persistent marker. |
| 1.7.2 | Introduced the standard post-update screen: system lock on version mismatch, automatic migrations/scripts phase, extensible corrective steps (`assign_emails`), and version finalization via OK button. |

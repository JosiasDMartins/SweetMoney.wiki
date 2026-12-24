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
    PHASEOK -->|Yes| AUTH{Admin identified?}
    AUTH -->|No| GATE[Authorization gate - select an admin + its password]
    GATE --> AUTH
    AUTH -->|Yes| STEPS{Pending corrective steps?}
    STEPS -->|Yes| ID2[assign_emails - choose general admin + set password - others demoted]
    ID2 --> FIX[assign_emails - assign a unique email to every user of the family]
    FIX --> HANDOVER{Own family done and another family pending?}
    HANDOVER -->|Yes| GATE
    HANDOVER -->|No| STEPS
    STEPS -->|No| OKBOX['Update completed' + OK button]
    OKBOX --> FINALIZE[POST /post-update/finalize/ - writes SystemVersion = VERSION]
    FINALIZE --> UNLOCK([System unlocked - redirect to dashboard/login])
```

---

## Authorization (v1.9.2)

Updating and restoring are **admin duties**. Every action on this screen — retry, the credit-card boundary, the assign-emails stages and the final OK — requires one of:

- **Admin identification** on this screen: `POST /post-update/identify/` with an admin user from the dropdown and that admin's password (rate-limited server-side: 5 attempts per 15 minutes per IP and admin). It grants a session flag (`post_update_authed`) bound to the identified admin's **family**.
- **An authenticated `ADMIN`/`PARENT` session** that survived the update. Its family is the scope. The assign-emails step resets the family admin password, so even an authenticated adult must identify while that step is pending.

Anonymous visitors and `CHILD` users only see the **authorization gate**: no pending steps, script output, admin usernames or family names are disclosed, and `retry` / `save-card-cycle` / `finalize` answer `403 Authorization required.`

**Family scope.** An identified admin only sees and acts on the pending work of their own family (choose-admin, emails and the credit-card boundary). When that family has nothing left while another family still has, the identification is released and the screen returns to the gate listing only the admins of families with pending work. The last identification is kept so the final OK stays authorized. When no family has pending work, any admin may identify to review the applied steps and finalize.

> A family with pending work and no `ADMIN` member can only be completed through an authenticated `ADMIN`/`PARENT` session of that family. Every family created by the system has an admin (the setup wizard creates the technical account).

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

Results are kept in the session. On failure the screen shows the output with a **Try Again** button; the version is not written and the system stays locked. The phase itself needs no authorization (it takes no input and runs server-side), but its results, the **Try Again** button and the `retry` endpoint are only available after the admin identification.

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

Login is strictly by email, so every non-ADMIN user must have one. Users without email **cannot log in**, which is why the screen has its own admin identification (see **Authorization**) instead of relying on login. It runs in two stages after the identification:

**Stage 1 — Choose the general admin** (`POST /post-update/choose-admin/`): the dropdown lists the existing admins of the identified family plus the option **"Create a new admin for my family"** (which creates a new technical admin with the standard `admin_<family>_NN` naming). A warning states that the selected user will be **BLOCKED for login** (admin accounts are only reachable through permission elevation). Selecting an option reveals the **password + confirmation** fields (the password is set on the chosen admin; for a new admin it is its initial password). On confirm, every other admin of that family is automatically demoted to **PARENT** (and will then need an email like any other user).

**Stage 2 — Assign emails**: lists **every non-admin user of the family** with an email box each. A banner at the top reminds that emails must be unique (not even shared across families). The **OK** button stays disabled until every box is filled; on save, format and global uniqueness are validated (`POST /post-update/save-emails/`) and duplicated emails are reported per user. The step repeats until every non-admin user of **every family** has a unique email: once the identified family is done, the screen returns to the gate so an admin of the next family continues.

#### Step `credit_card_cycle_boundary` (v1.8.1)

When upgrading families with credit-card groups, `check_credit_card_cycle_migration()` ensures the user explicitly confirms the **last legacy (`v1.7.X`) period** (`FamilyConfiguration.card_cycle_start`, `card_cycle_migrated`):

- Pre-selects a smart recommendation (`last_legacy_period` before the current month for `v1.8.0` families, or `v1.7.X` boundary).
- `POST /post-update/save-card-cycle/` executes `apply_credit_card_cycle_boundary()`, preserving legacy `CLOSED` behavior on periods `<= last_legacy_period` and setting `card_cycle_start` to the following period without altering any existing credit card data or transactions.
- Prepared during the automatic update phase by `update_scripts/v1.8.1_credit_card_cycle_migration.py`.

### 3. Finalization

With no pending steps, the identified admin gets **"Update to vX.Y.Z completed successfully!"** with an **OK** button → `POST /post-update/finalize/` writes `SystemVersion = VERSION`, clears the identification from the session and unlocks the system.

---

## API Endpoints

Every endpoint below answers `403 No update in progress.` once the DB version matches the code version.

| Endpoint | Method | Description | Authorization |
|----------|--------|-------------|---------------|
| `/post-update/` | GET | Renders the screen; runs the automatic phase once per version. Unauthorized visitors get the authorization gate only | None (gate only) |
| `/post-update/identify/` | POST | Authorization gate: authenticates an admin from the dropdown with its password; rate-limited. Refused for an admin of a family without pending work while another family still has | Admin password |
| `/post-update/retry/` | POST | Clears the recorded phase result **and the persistent `UpdatePhaseState` marker for the running version**, then retries migrations/scripts | Admin identification / adult session |
| `/post-update/choose-admin/` | POST | assign_emails stage 1: chooses/creates the general admin of the family, sets its password, demotes the others | Admin identification |
| `/post-update/step-data/` | GET | Payload of the current assign-emails stage + pending step ids | None (empty payload without identification) |
| `/post-update/save-emails/` | POST | Saves emails of the identified family (format + uniqueness validation), re-checks pendings | Admin identification |
| `/post-update/save-card-cycle/` | POST | Applies the credit-card boundary of the authorized family | Admin identification / adult session |
| `/post-update/finalize/` | POST | Writes the version and unlocks; blocked while steps are pending | Admin identification / adult session |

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
| `finances/static/finances/js/post_update.js` | Identify / choose-admin / save-emails / card-boundary handlers (CSP-compliant, no inline JS) |
| `finances/utils_user.py` | `get_users_missing_email(family_id=None)` — assign-emails pendings, optionally per family |
| `finances/tests.py` (`PostUpdateAuthorizationTest`) | Django regression tests: authorization gate, family scope, hand-over between families |
| `extras/Test Scripts/test_post_update.py` | E2E (Selenium) suite of this screen, including the gate flow |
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
| 1.9.2 | **Admin authorization** on every action (`retry`, `save-card-cycle`, `finalize`): anonymous visitors and `CHILD` users only get the authorization gate (no step/script/admin disclosure). Mutations scoped to the identified admin's family, with hand-over to the next family's admin; the card-boundary step lists only the authorized family. Fixed the `Authorization required.` lock-out introduced with the first v1.9.2 pass, which required an identification the screen never offered. |
| 1.8.1 | Added the `credit_card_cycle_boundary` corrective step (`POST /post-update/apply-card-boundary/`) and `update_scripts/v1.8.1_credit_card_cycle_migration.py` to select the legacy vs. per-cycle credit card boundary safely. |
| 1.8.0 | Automatic phase is now **once per target version across sessions and reboots**: persistent `UpdatePhaseState` marker (migration 0043) replaces the session-only guard; target-version comparison normalizes comma/decimal separators; **Try Again** also clears the persistent marker. |
| 1.7.2 | Introduced the standard post-update screen: system lock on version mismatch, automatic migrations/scripts phase, extensible corrective steps (`assign_emails`), and version finalization via OK button. |

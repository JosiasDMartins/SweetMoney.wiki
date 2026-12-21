# SweetMoney Admin Elevation System

## Overview

Starting with v1.7.2, SweetMoney uses a **permission elevation** model for admin access instead of direct admin login. Admin users can no longer log in through the standard login form. Instead, `PARENT` users can elevate their session to admin by entering the admin password via the **Admin Mode** button on their profile page.

Additionally, since v1.7.2 part 2:

- **Login is strictly by email** — usernames may repeat across families and cannot uniquely identify an account.
- Each family's admin is a **technical account** with username `admin_<family_slug>_<NN>` (e.g. `admin_martins_01`, `admin_familia_silva_02`), **no email**, generated automatically.
- The ADMIN role is always **displayed as "admin"** — the technical username is never shown to users.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND                                        │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  profile.html + profile.js                                             ││
│  │  - "Admin Mode" button (red, top-right of profile)                     ││
│  │  - Opens GenericModal with password input                              ││
│  │  - POSTs to /elevate-to-admin/                                         ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              BACKEND                                         │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  finances/backends.py — NonAdminModelBackend                           ││
│  │  - Authenticates strictly by email (email__iexact)                     ││
│  │  - authenticate() blocks ADMIN users (no direct login)                 ││
│  │  - get_user() accepts ADMIN users (session validation for elevation)   ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  finances/views/views_auth.py — elevate_to_admin_view                  ││
│  │  - @login_required + @require_POST                                     ││
│  │  - Verifies caller is PARENT                                           ││
│  │  - Validates the family admin password (check_password)               ││
│  │  - Logs out current user, logs in as the family's admin               ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  finances/utils_user.py                                                ││
│  │  - build_admin_username(family_name) → admin_<slug>_<NN>              ││
│  │  - display_name(user) → 'admin' for ADMIN members                     ││
│  │  - email/username uniqueness validators                                ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DATABASE / MODELS                                    │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  CustomUser                                                             ││
│  │  - username: unique=False (usernames may repeat across families)        ││
│  │  - email: not unique at DB level (admins carry no email);              ││
│  │    uniqueness among non-admin users enforced by the application         ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │  FamilyMember                                                           ││
│  │  - role: ADMIN / PARENT / CHILD                                         ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Elevation Flow

```mermaid
graph TD
    PARENT([Parent user browses profile]) --> BTN[Click 'Admin Mode' button]
    BTN --> MODAL[GenericModal opens with password input]
    MODAL --> SUBMIT{Submit password}
    SUBMIT -->|empty| MODAL
    SUBMIT -->|filled| POST[POST /elevate-to-admin/]
    POST --> CHECK_ROLE{Is user PARENT?}
    CHECK_ROLE -->|No| ERR403[403: Only Parent users can elevate]
    CHECK_ROLE -->|Yes| FIND_ADMIN[Find family ADMIN FamilyMember]
    FIND_ADMIN --> VERIFY_PW{Admin password correct?}
    VERIFY_PW -->|No| ERR400[400: Incorrect admin password]
    VERIFY_PW -->|Yes| LOGOUT[Logout current user]
    LOGOUT --> LOGIN[Login as family admin - single configured backend]
    LOGIN --> REDIRECT[Redirect to dashboard as admin - displayed as 'admin']
```

---

## Authentication Backend

### `NonAdminModelBackend` (`finances/backends.py`)

| Method | Behavior |
|--------|----------|
| `authenticate(request, username, password)` | Matches candidates by **email** (`email__iexact`); email is not unique at the DB level (admins carry none), so candidates are iterated. ADMIN users are rejected by `user_can_authenticate`. |
| `user_can_authenticate(user)` | Returns `False` for ADMIN members — blocks interactive login. |
| `get_user(user_id)` | Session validation. Accepts ADMIN users (only `is_active` is checked) so elevated admin sessions stay valid; interactive login remains blocked in `authenticate()`. |

### Registration (`settings.py`)

```python
AUTHENTICATION_BACKENDS = [
    'finances.backends.NonAdminModelBackend',
]
SILENCED_SYSTEM_CHECKS = ['auth.W004']  # username is intentionally non-unique
```

The elevation view calls `login()` **without** setting a custom backend, so the session stores the single configured backend (`finances.backends.NonAdminModelBackend`). Django's `get_user()` only accepts session backends listed in `AUTHENTICATION_BACKENDS` — storing Django's `ModelBackend` would silently invalidate every admin session (bug fixed during v1.7.2 testing).

---

## Strict Email Login

- The login form (`EmailAuthenticationForm`) identifies the account by **email + password**. There is **no fallback to username**.
- Usernames may repeat across families; per-family uniqueness (among non-admin members) is enforced by `username_taken_in_family()`.
- Email uniqueness among **non-admin** users is enforced by `email_taken_by_non_admin()` in setup, member creation, profile editing and member editing.
- Password reset already used email and is unaffected.
- Users found without email after an update (legacy data) assign it through the post-update screen — see `POST_UPDATE_SCREEN.md`.

---

## Admin Username Pattern

`build_admin_username(family_name)` (in `finances/utils_user.py`):

1. Family name → slug: lowercase, accents stripped (NFKD), non-alphanumeric runs collapsed to `_` (`"Família Silva"` → `familia_silva`).
2. Increment `NN` per slug in registration order: `admin_martins_01`, `admin_martins_02`, ...

Used by the setup wizard and by the `v1.7.2_admin_elevation.py` update script (which renames existing admins — idempotently — covering legacy names from ≤1.7.1 and the fixed `admin` from early v1.7.2 builds).

### Display

The ADMIN role is always displayed as **"admin"** (never the technical username) in the sidebar (`base.html`), profile page and member list (`configurations.html`).

---

## Initial Setup

The setup wizard creates **one PARENT user** (username + **mandatory email** + password) and generates the technical admin automatically:

- Admin username: `build_admin_username(family_name)` → `admin_<slug>_01`
- Admin password: **the same password** informed in the form
- Admin has no email and cannot log in
- The first login is the PARENT user (by email); other members are created in Settings → Members

---

## API Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/elevate-to-admin/` | POST | `@login_required` | Elevate PARENT to ADMIN. Body: `{"password": "..."}`. Returns `{"success": true, "redirect_url": "/"}` or error. |
| `/verify-admin-password/` | POST | `@login_required` | Verify admin password (used by OTA update flow). Body: `{"password": "..."}`. Returns `{"success": true}` or error. |

---

## Security Considerations

1. **No direct admin login**: ADMIN users cannot log in via `/login/` — rejected by `authenticate()` regardless of the credential used (admins carry no email).
2. **Strict email login**: usernames cannot be used to authenticate, eliminating cross-family username ambiguity.
3. **PARENT-only elevation**: only users with `role='PARENT'` can initiate elevation.
4. **Family-scoped admin**: the elevation view always looks up the admin within the caller's own family, preventing cross-family access.
5. **Password verification**: uses Django's `check_password()` — passwords are never compared in plain text.
6. **CSRF protection**: all POST endpoints require a valid CSRF token.
7. **Session invalidation**: the previous user's session is fully logged out before the admin session begins; the session backend stored is the only configured backend, so validation cannot be bypassed by forged backend paths.

---

## Key Files

| File | Role |
|------|------|
| `finances/backends.py` | `NonAdminModelBackend` — email login + admin session rules |
| `finances/utils_user.py` | Admin username builder, display name, uniqueness validators |
| `finances/views/views_auth.py` | `elevate_to_admin_view`, setup, profile validation |
| `finances/views/views_updater.py` | `verify_admin_password` — used by OTA flow |
| `finances/forms.py` | `EmailAuthenticationForm`, `InitialSetupForm` (mandatory email) |
| `finances/models.py` | `CustomUser` with non-unique `username` |
| `finances/templates/finances/setup.html` | Setup wizard (parent user + auto admin) |
| `finances/templates/finances/profile.html` | "Admin Mode" button (PARENT only) |
| `finances/static/finances/js/profile.js` | Modal handler for elevation |
| `finances/urls.py`, `wimm_project/urls.py` | Route registration (email login form) |
| `wimm_project/settings.py` | `AUTHENTICATION_BACKENDS` config |

---

## Version History

| Version | Changes |
|---------|---------|
| 1.7.2 | Introduced admin elevation; blocked direct admin login; strict email login; generated admin usernames `admin_<family_slug>_<NN>` (no email); ADMIN always displayed as "admin"; setup creates one PARENT user with mandatory email. |

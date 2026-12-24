# Timezone Support

SweetMoney supports per-user timezone preferences so dates display correctly regardless of where each family member lives.

---

## Overview

The server always runs in **UTC**. Dates are stored in the database as UTC `DateField` values (date only, no time component). Timezone conversion happens exclusively at **display time** — both in Django templates (server-side) and JavaScript (client-side).

### Why This Matters

When a user in GMT-6 views a transaction dated March 24 at 10 PM local time, JavaScript's `new Date('2026-03-24')` interprets the string as midnight UTC. The browser then converts UTC midnight to local time, potentially showing March 23 instead of March 24. This is the classic "off-by-one" date bug.

The timezone support eliminates this by ensuring all date rendering uses the user's configured timezone.

#### The Assignment-Side Bug (fixed in v1.7.0)

A second, mirror-image bug affected **date assignment** (not just display). When creating a new transaction on the FlowGroup page, the default date was computed with `new Date().toISOString()`, which is **UTC**. For a user in Saskatoon (UTC-6) entering a value at 9 PM, UTC is already the next day (3 AM), so the transaction was saved with tomorrow's date.

The fix is the `getTodayInUserTimezone()` helper (see below), which computes "today" in the user's configured timezone. The backend (`save_flow_item_ajax`) trusts the client-supplied date, so it was essential to fix this on the client. The Dashboard income form was already correct because it uses the server-side `today_date` (computed with `timezone.localdate()` under the activated timezone).

---

## Architecture

```
┌──────────────────────┐
│  User sets timezone   │  Profile page → CustomUser.timezone
│  in Profile           │
└──────────┬───────────┘
           │
     ┌─────▼─────┐
     │ Middleware │  UserTimezoneMiddleware activates timezone per request
     └─────┬─────┘
           │
     ┌─────▼──────────┐
     │ Context Proc.  │  user_timezone_processor exposes timezone to templates
     └─────┬──────────┘
           │
    ┌──────▼──────┬──────────────┐
    │             │              │
    ▼             ▼              ▼
 Django        base.html     JavaScript
 Templates    data-user-     getUserTimezone()
 |date:"d/m"|  timezone      + Intl.DateTimeFormat
```

---

## Backend Components

### 1. CustomUser.timezone Field

**File:** `finances/models.py`

```python
class CustomUser(AbstractUser):
    timezone = models.CharField(
        max_length=50,
        default='UTC',
        help_text=_("User's preferred timezone for displaying dates")
    )
```

- Default is `'UTC'` — safe for all existing users
- Stores IANA timezone identifiers (e.g., `America/Sao_Paulo`, `Europe/London`)
- Validated server-side against `zoneinfo.available_timezones()` before saving

### 2. UserTimezoneMiddleware

**File:** `finances/middleware.py`

Activated on every request for authenticated users. Calls `django.utils.timezone.activate()` with the user's stored timezone, which makes Django's template date filters (`|date:"d/m"`) render in the correct timezone.

```python
class UserTimezoneMiddleware:
    def __call__(self, request):
        try:
            if request.user.is_authenticated and hasattr(request.user, 'timezone'):
                user_timezone = request.user.timezone
                if user_timezone:
                    try:
                        django_timezone.activate(user_timezone)
                    except Exception:
                        django_timezone.activate('UTC')
                else:
                    django_timezone.deactivate()
            else:
                django_timezone.deactivate()
        except (OperationalError, DatabaseError) as e:
            logger.debug(f"Database error in UserTimezoneMiddleware: {e}")
            django_timezone.deactivate()

        try:
            return self.get_response(request)
        finally:
            django_timezone.deactivate()
```

### 2b. Per-User Midnight Celery Scheduling & Date-Only Helpers (v1.9.2)

- **Celery Beat (`wimm_project/settings.py`, `finances/tasks.py`):** `send_daily_notification_emails` runs hourly (`crontab(minute=0)`) with `only_local_midnight=True`, evaluating each family member only when it is `00:xx` in their own `user.timezone` inside `with timezone.override(zone):`.
- **Frontend helpers (`finances/static/finances/js/base.js`):**
  - `formatDateOnly(dateStr, options)` parses calendar `YYYY-MM-DD` strings as UTC midnight and formats in `UTC` to prevent off-by-one shifts across timezones.
  - `formatDateOnlyShort(dateStr)` formats `YYYY-MM-DD` directly as `DD/MM`.
  - `formatTimestampInUserTimezone(isoStr, options)` formats real UTC ISO timestamps (`last_synced_at`, `published_at`) in `getUserTimezone()`.
- **Backend UTC safety:** `get_notifications_ajax` uses `timezone.localtime(notif.created_at)`, `amazon/client.py` uses `timezone.localdate()`, `websocket_utils.py` uses `timezone.now().isoformat()`, and `tzdata` is listed explicitly in `requirements.txt`.

### 3. user_timezone_processor

**File:** `finances/context_processors.py`

Exposes `user_timezone` to all templates, allowing `base.html` to pass the value to JavaScript via a data attribute.

```python
def user_timezone_processor(request):
    return {'user_timezone': getattr(request.user, 'timezone', 'UTC') or 'UTC'}
```

### 4. Profile View Handler

**File:** `finances/views/views_auth.py`

Validates and saves the timezone selection from the profile form:

```python
elif action == 'update_timezone':
    import zoneinfo
    user_tz = request.POST.get('timezone', '').strip()
    if user_tz and user_tz in zoneinfo.available_timezones():
        request.user.timezone = user_tz
        request.user.save()
        messages.success(request, _('Timezone preference updated successfully.'))
    else:
        messages.error(request, _('Invalid timezone selection.'))
```

---

## Frontend Components

### Data Flow

1. `user_timezone_processor` sets `{{ user_timezone }}` in template context
2. `base.html` exposes it as `data-user-timezone` on the `#base-config` div
3. `base.js` provides `getUserTimezone()` helper function
4. All JS files use `getUserTimezone()` with `Intl.DateTimeFormat`

### getUserTimezone() Helper

**File:** `finances/static/finances/js/base.js`

```javascript
function getUserTimezone() {
    return document.getElementById('base-config')?.dataset?.userTimezone || 'UTC';
}
```

Loaded on every page since `base.js` is part of the base template.

### getTodayInUserTimezone() Helper

**File:** `finances/static/finances/js/base.js`

Returns today's date (`YYYY-MM-DD`) in the user's configured timezone. Uses the `en-CA` locale, which reliably formats as `YYYY-MM-DD` regardless of the browser language.

```javascript
function getTodayInUserTimezone() {
    try {
        return new Intl.DateTimeFormat('en-CA', {
            year: 'numeric',
            month: '2-digit',
            day: '2-digit',
            timeZone: getUserTimezone()
        }).format(new Date());
    } catch (e) {
        console.error('[getTodayInUserTimezone] Falling back to UTC date:', e);
        return new Date().toISOString().split('T')[0];
    }
}
```

**Use this instead of `new Date().toISOString().split('T')[0]`** whenever a default
"today" value is needed for a date input. The UTC variant produces the next day
for users behind UTC (e.g. 9 PM in Saskatoon / UTC-6).

### Round-Trip Rule for Stored Dates

Transaction dates are stored as `DateField` (date only, `YYYY-MM-DD`). When
rendering a row dynamically (realtime/broadcast), the **stored date must be used
verbatim** for the hidden `<input type="date">` and the `.date-full` element;
only the visible short label (`dd/mm`) should be localized via `Intl.DateTimeFormat`.
Mixing `getFullYear()` with timezone-converted day/month produces inconsistent
dates that corrupt the value on edit/save.

### Date Formatting Pattern

All date rendering in JavaScript follows this pattern:

```javascript
new Intl.DateTimeFormat(undefined, {
    day: '2-digit',
    month: '2-digit',
    timeZone: getUserTimezone()
}).format(new Date(dateString + 'T00:00:00'));
```

Key points:
- `undefined` locale uses the browser's language setting
- `timeZone: getUserTimezone()` ensures the user's configured timezone is used
- `'T00:00:00'` appended to date-only strings prevents the browser from interpreting them as UTC midnight (which causes the off-by-one bug)

### Files Using Timezone-Aware Date Formatting

| File | Locations | Context |
|------|-----------|---------|
| `realtime_ui.js` | `formatDate()` | Real-time toast notifications |
| `dashboard.js` | 1 location | Dashboard row refresh |
| `dashboard_realtime.js` | 2 locations | WebSocket updates + new row creation |
| `FlowGroup_realtime.js` | 2 locations | WebSocket updates + new row creation (stored date kept verbatim for `.date-full`/input) |
| `FlowGroup.js` | new-row default date via `getTodayInUserTimezone()` | Prevents UTC off-by-one when adding a transaction late in the day |
| `bank_reconciliation.js` | 2 locations | Row update + new row creation |

### Files NOT Modified

- `update_manager.js` — formats GitHub release dates (not user data)
- Django template `|date:` filters — automatically use the activated timezone from middleware

---

## User Interface

### Profile Page

Users select their timezone from a dropdown in **Profile > Timezone Preference**. The dropdown is organized by **country** (for Canada, USA and Brazil) and by region for the rest of the world, so users can quickly find their own zone:

- UTC / Universal
- **Canada** — St. John's, Halifax, Toronto, Winnipeg, **Regina / Saskatoon** (Saskatchewan, no DST), Edmonton, Vancouver
- **United States** — New York, Chicago, Denver, Phoenix (no DST), Los Angeles, Anchorage, Honolulu (no DST), Puerto Rico
- **Brazil** — Sao Paulo / Brasilia, Manaus, Cuiaba, Rio Branco, Fernando de Noronha
- Other Americas — Mexico City, Buenos Aires, Lima, Santiago
- Europe — London, Paris, Berlin, Madrid, Rome, Amsterdam, Moscow
- Asia — Dubai, Tehran, Kolkata, Bangkok, Singapore, Hong Kong, Shanghai, Tokyo, Seoul
- Oceania — Sydney, Melbourne, Auckland

Each option value is a valid IANA timezone identifier and is validated server-side against `zoneinfo.available_timezones()` before saving. Saskatchewan is covered by `America/Regina` (CST, no DST) — this is the correct zone for Saskatoon.

### Translations

All timezone UI strings are translated. Portuguese (pt-BR) translations are in `locale/pt_BR/LC_MESSAGES/django.po`.

---

## Security Considerations

1. **Server-side validation** — Timezone validated against `zoneinfo.available_timezones()` before saving
2. **CSRF protection** — Profile form includes `{% csrf_token %}`
3. **CSP compliant** — No inline scripts; all JS in external files
4. **Safe default** — New and existing users default to `'UTC'`
5. **No data exposure** — Timezone is not sensitive data, only affects display

---

## Database

### Migration

After modifying `CustomUser.timezone` in `models.py`, run:

```bash
python manage.py makemigrations finances --name add_user_timezone
python manage.py migrate
```

This adds a `timezone` column (VARCHAR 50, default `'UTC'`) to the `finances_customuser` table. No data migration needed — all existing users get `'UTC'` automatically.

### Rollback

If issues arise:
1. Remove `UserTimezoneMiddleware` from `MIDDLEWARE` in `settings.py`
2. Remove `user_timezone_processor` from `TEMPLATES` context processors
3. Revert profile template changes
4. The `timezone` column can stay in the database (no harm)

---

## Troubleshooting

### Dates still showing wrong

- Check the user's timezone in Profile is correct
- Verify `data-user-timezone` is set in browser DevTools on `#base-config`
- Check browser console for `[formatDate] Error` messages

### Timezone not activating in templates

- Ensure `UserTimezoneMiddleware` is in `MIDDLEWARE` after `AuthenticationMiddleware`
- Check middleware order in `settings.py`

### New user sees UTC dates

- This is expected — new users default to UTC
- User should set their timezone in Profile

---

## Related Files

| File | Role |
|------|------|
| `finances/models.py` | `CustomUser.timezone` field definition |
| `finances/middleware.py` | `UserTimezoneMiddleware` |
| `finances/context_processors.py` | `user_timezone_processor` |
| `finances/views/views_auth.py` | `update_timezone` handler |
| `finances/templates/finances/base.html` | `data-user-timezone` attribute |
| `finances/templates/finances/profile.html` | Timezone selection form |
| `finances/static/finances/js/base.js` | `getUserTimezone()` helper |
| `wimm_project/settings.py` | Middleware + context processor registration |
| `locale/pt_BR/LC_MESSAGES/django.po` | Portuguese translations |

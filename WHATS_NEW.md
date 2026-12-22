# What's New Screen — v1.9.0

SweetMoney includes a **mobile-first What's New tutorial** so every family member understands new features in simple language after an update.

---

## How It Works
- **Per-user tracking:** `CustomUser.last_seen_whats_new_version` stores the last release tutorial dismissed by each user. Dismissing it never hides the guide for other family members.
- **Fresh installs:** `initial_setup_view` sets `last_seen_whats_new_version = VERSION` so new installations start clean while keeping `/whats-new/` available anytime.
- **Role filtering:** Each slide specifies `roles` (`ADMIN`, `PARENT`, `CHILD`) so child accounts only see features relevant to them.
- **Auto modal on Dashboard:** When `has_unseen_whats_new` is `True`, a swipeable carousel modal opens on the Dashboard (`#whats-new-modal`) with:
  - Sticky header (title + step counter + close button),
  - Scrollable slide content supporting horizontal touch swipe (`>= 40px`),
  - Sticky footer with mobile-friendly `>= 44px` buttons (**Previous**, **Next**, **Got it!**).
- **Permanent page:** `/whats-new/` lets any user browse the tutorial history by version pill (`?version=1.9.0`). Accessible from the sidebar footer on both desktop and mobile (`#mobile-sidebar`).

---

## Adding a New Release Entry (Mandatory Rule)
Every time `VERSION` in `finances/context_processors.py` is bumped for a new release:
1. Prepend a new release dictionary to `WHATS_NEW_RELEASES` in `finances/whats_new_content.py`.
2. Write short, jargon-free `title`, `summary`, `steps`, and `tip` strings wrapped in `gettext_lazy as _`.
3. Add Portuguese (Brazil) translations to `locale/pt_BR/LC_MESSAGES/django.po` and recompile `.mo`.
4. Verify the modal and `/whats-new/` page on both desktop and mobile (`375x812`).

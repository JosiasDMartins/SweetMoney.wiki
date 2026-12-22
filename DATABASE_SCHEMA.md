# SweetMoney Database Schema Documentation

## Overview

The SweetMoney database follows a **family-centric multi-tenant architecture** where all data is isolated and organized by `Family`. Every piece of financial data (transactions, flow groups, periods, investments, bank balances) ultimately belongs to a single family.

### Core Design Principles

1. **Family is the Umbrella**: All financial data belongs to a `Family`
2. **Users belong to Families**: Users access family data through `FamilyMember` relationships
3. **Role-Based Access**: Each user has a specific role (ADMIN, PARENT, CHILD) per family
4. **Period-Scoped FlowGroups**: FlowGroups are now period-specific (via `period_start_date`)
5. **Transactions belong to FlowGroups**: Every transaction is part of a FlowGroup

---

## Entity Relationship Diagram (Textual)

```
CustomUser (AbstractUser)
    ↓ 1:N
FamilyMember ────────┐
    ↓ N:1             ↓
    Family ←──────────┘
    ↓ 1:1              ↓ 1:N
FamilyConfiguration   FlowGroup ────────┐
    ↓                  ↓ 1:N            ↓ N:M
    ↓              Transaction ←────── FamilyMember (member)
    ↓                  ↓                ↓
    ↓              FlowGroupAccess ←────┘
    ↓                  ↓
    ↓ 1:N             ↓ 1:M
    Period        FamilyMember (assigned_members, assigned_children)
    ↓              ↓
    ↓              ↓ N:1
BankBalance ←──── FamilyMember
    ↓
Investment
    ↓
Notification
```

---

## Complete Table Structure

### 1. CustomUser (extends AbstractUser)

**Purpose**: User authentication and profile data

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `username` | CharField | UNIQUE, max_length=150 | Login username |
| `password` | CharField | max_length=128 | Hashed password |
| `email` | EmailField | optional | User email |
| `language` | CharField | max_length=10, default='en' | 'en' or 'pt-br' |
| `email_notifications_enabled` | BooleanField | default=False | Enable all email notifications |
| `email_notify_overdue` | BooleanField | default=False | Notify overdue transactions |
| `email_notify_overbudget` | BooleanField | default=False | Notify over budget alerts |
| `email_notify_new_transaction` | BooleanField | default=False | Notify new transactions |
| `last_seen_whats_new_version` | CharField | max_length=50, default='' | Last What's New version dismissed by this user (v1.9.0) |

**Relationships (via related_name)**:
- `memberships` → FamilyMember (one user can be in multiple families)

**Important Notes**:
- Inherits from Django's `AbstractUser`
- A user can belong to **multiple families** (multi-tenant)
- User authentication is global, but data access is family-scoped

---

### 2. Family

**Purpose**: Top-level container for all family financial data

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `name` | CharField | max_length=100 | Family display name |

> **v1.9.0 Schema Additions:**
> - `FamilyConfiguration.experimental_amazon_enabled` (`BooleanField`, default `False`)
> - `FlowGroup.card_last4` (`CharField(4)`), `FlowGroup.card_brand` (`CharField(20)`), `FlowGroup.is_amazon` (`BooleanField`)
> - `Transaction.recurrence_total` (`PositiveSmallIntegerField`, `0` = indefinite), `Transaction.recurrence_current` (`PositiveSmallIntegerField`)
> - New models: `AmazonConnection` (secrets Fernet-encrypted & stripped from JSON backups), `AmazonPaymentMethodMapping`, `AmazonSyncItem` (unique `(connection, external_key)`, queue index `(family, target_card_name, target_card_currency, status)`).
> - Migration: `finances/migrations/0050_customuser_last_seen_whats_new_version_and_more.py`.

**Relationships (via related_name)**:
- `members` → FamilyMember (all users in this family)
- `configuration` → FamilyConfiguration (OneToOne, family settings)
- `periods` → Period (all periods for this family)
- `flow_groups` → FlowGroup (all flow groups for this family)
- `investments` → Investment (family investments)
- `bank_balances` → BankBalance (bank reconciliation data)
- `notifications` → Notification (family notifications)

**Cascade Behavior**:
- **Deleting a Family CASCADE deletes ALL related data**:
  - All FamilyMember records (links between users and family)
  - All FamilyConfiguration
  - All Period
  - All FlowGroup
  - All Transaction
  - All BankBalance
  - All Investment
  - All Notification
  - All FlowGroupAccess
  - All FamilyMemberRoleHistory

**Important**: CustomUser records are **NOT deleted** when Family is deleted (users can belong to other families)

---

### 3. FamilyMember (Junction Table)

**Purpose**: Links a User to a Family with a specific role

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `user` | ForeignKey | CustomUser, CASCADE | The user |
| `family` | ForeignKey | Family, CASCADE | The family |
| `role` | CharField | max_length=10 | 'ADMIN', 'PARENT', or 'CHILD' |

**Constraints**:
- `unique_together = ('user', 'family')` - A user can only have one role per family

**Relationships (via related_name)**:
- `transactions` → Transaction (transactions created by this member)
- `bank_balances` → BankBalance (bank balances entered by this member)
- `notifications` → Notification (notifications for this member)
- `role_history` → FamilyMemberRoleHistory (historical roles across periods)
- `shared_flow_groups` → FlowGroup (shared groups this member has access to)
- `kids_flow_groups` → FlowGroup (kids groups assigned to this member)
- `flow_access` → FlowGroupAccess (explicit group access)

**Cascade Behavior**:
- If User is deleted → CASCADE deletes all FamilyMember records
- If Family is deleted → CASCADE deletes all FamilyMember records

**Roles Explained**:
- **ADMIN**: Full access, can manage users and settings
- **PARENT**: Can manage financial data, but not users/settings
- **CHILD**: Limited access, can only manage assigned groups/transactions

---

### 4. FamilyConfiguration

**Purpose**: Stores family-level financial cycle settings

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `family` | ForeignKey | Family, CASCADE, OneToOne | The family |
| `starting_day` | PositiveSmallIntegerField | default=5, min=1 | Day of month for cycle start (1-31) |
| `period_type` | CharField | max_length=1 | 'M' (Monthly), 'B' (Bi-weekly), 'W' (Weekly) |
| `base_date` | DateField | default=today | Base date for calculating periods |
| `base_currency` | CharField | max_length=3, default='USD' | Family's base currency |
| `bank_reconciliation_tolerance` | DecimalField | max_digits=5, decimal_places=2, default=5.00 | Tolerance % for reconciliation |
| `bank_reconciliation_mode` | CharField | max_length=10, default='general' | 'general' or 'detailed' display mode |

**Cascade Behavior**:
- If Family is deleted → CASCADE deletes FamilyConfiguration

**Important Notes**:
- One-to-one relationship with Family
- Controls how periods are calculated
- `base_currency` is used when Period doesn't have income entries
- `base_currency` is ALSO the family's **default currency silo** (v1.8.0): it
  is never a `FamilyCurrency` row (single source of truth)

---

### 4b. FamilyCurrency (v1.8.0)

**Purpose**: Secondary currency silos enabled by the family (max 2; 3 total with the default)

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `family` | ForeignKey | Family, CASCADE, related_name='currencies' | The family |
| `code` | CharField | max_length=3 | ISO code (e.g. 'CAD'), mirrors `CURRENCY_CHOICES` |
| `is_default` | BooleanField | default=False | Always False — the default is derived from `FamilyConfiguration.base_currency` |

**Constraints**:
- `unique_together = ('family', 'code')`

**Cascade Behavior**:
- If Family is deleted → CASCADE deletes all FamilyCurrency rows

**Important Notes**:
- Removing a row only hides the chip; the data of that silo is never deleted
- See `MULTI_CURRENCY.md` for the isolation rules

---

### 5. Period

**Purpose**: Maintains historical period boundaries and currency

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `family` | ForeignKey | Family, CASCADE | The family |
| `start_date` | DateField | | Period start date |
| `end_date` | DateField | | Period end date |
| `period_type` | CharField | max_length=1 | 'M', 'B', or 'W' |
| `currency` | CharField | max_length=3, default='USD' | Currency for this period |
| `created_at` | DateTimeField | auto_now_add=True | When period was created |
| `updated_at` | DateTimeField | auto_now=True | When period was last updated |

**Constraints**:
- `unique_together = ('family', 'start_date')` - One period per start date per family

**Cascade Behavior**:
- If Family is deleted → CASCADE deletes all Period records

**Important Notes**:
- Ordered by `-start_date` (newest first)
- Each period with transactions should have a Period record
- Currency is stored per period (allows multi-currency history)

---

### 6. FlowGroup

**Purpose**: Groups transactions (Income or Expense) with budget tracking

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `name` | CharField | max_length=100 | Group name (e.g., "Groceries") |
| `family` | ForeignKey | Family, CASCADE | The family |
| `owner` | ForeignKey | CustomUser, SET_NULL, null=True | User who created the group |
| `group_type` | CharField | max_length=20 | 'INCOME', 'EXPENSE_MAIN', 'EXPENSE_SECONDARY' |
| `budgeted_amount` | MoneyField | max_digits=14, decimal_places=2, default=0.00 | Budget with currency |
| `period_start_date` | DateField | default=today | Start date of period this group belongs to |
| `is_shared` | BooleanField | default=False | Is group shared with admins/parents? |
| `is_kids_group` | BooleanField | default=False | Is this a kids group? |
| `realized` | BooleanField | default=False | For kids groups: budget given to child? |
| `is_investment` | BooleanField | default=False | Are realized amounts investments? |
| `is_credit_card` | BooleanField | default=False | Is this a credit card group/card? |
| `closed` | BooleanField | default=False | For credit cards: bill closed/paid? |
| `is_recurring` | BooleanField | default=False | Auto-copy to new periods? |
| `order` | PositiveIntegerField | default=0, db_index=True | Display order |
| `due_day` | PositiveSmallIntegerField | null=True, blank=True, validators 1-31 | v1.7.2: day of the month the credit card bill closes (cards only) |
| `currency` | CharField | max_length=3, default='' | v1.8.0: currency silo of this group ('' = family default) — never edited directly; see `MULTI_CURRENCY.md` |
| `linked_card` | ForeignKey | self, SET_NULL, null=True, related_name='linked_groups' | v1.7.2: card this credit-card expense group feeds (a card itself never has it set) |

**Many-to-Many Relationships**:
- `assigned_members` → FamilyMember (Parents/Admins with access to shared groups)
- `assigned_children` → FamilyMember (Children with access to kids groups)

**Constraints**:
- `unique_together = ('family', 'name', 'period_start_date', 'currency')` - Unique name per family per period per currency silo (v1.8.0 comment 333: the same name may exist in different currency silos of the same period)

**Cascade Behavior**:
- If Family is deleted → CASCADE deletes all FlowGroup records
- If owner User is deleted → SET_NULL (owner becomes NULL)
- If FlowGroup is deleted → CASCADE deletes all Transaction records

**FlowGroup Types Explained**:
- **INCOME**: Salary, bonuses, etc.
- **EXPENSE_MAIN**: Essential expenses (rent, utilities, groceries)
- **EXPENSE_SECONDARY**: Non-essential expenses (entertainment, dining out)

**Special Flags**:
- `is_kids_group`: Budget becomes income for assigned children
- `is_investment`: Realized amounts go to investment balance
- `is_credit_card`: Special handling for billing cycles (v1.7.2: see `is_card` below and CREDIT_CARDS.md)
- `is_recurring`: Auto-copy to new periods with transactions

**Credit Card Roles (v1.7.2)**:
- A FlowGroup is a **card** (container) when `is_credit_card=True` and `linked_card` is NULL — exposed as the `FlowGroup.is_card` model property. Cards carry `due_day` (NULL until the user defines it — the UI shows a "set closing date" badge meanwhile).
- A FlowGroup is a **linked group** when `is_credit_card=True` and `linked_card` is set: its expenses feed the linked card's bill (billing-cycle rule in `finances/utils/credit_card_utils.py`).
- Deleting a card leaves linked groups with `linked_card=NULL` (SET_NULL); no cascade beyond the existing group/transaction rules.

**Period-Specific Groups**:
- Each period can have its own set of FlowGroups
- `period_start_date` links the group to a specific period
- Allows budgets to change over time

---

### 7. Transaction

**Purpose**: Individual financial entry (income or expense)

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `description` | CharField | max_length=255 | Transaction description |
| `amount` | MoneyField | max_digits=14, decimal_places=2 | Amount with currency |
| `date` | DateField | default=today | Transaction date |
| `realized` | BooleanField | default=False | Is transaction completed? |
| `is_child_manual_income` | BooleanField | default=False | Manual income by child (not from budget) |
| `is_child_expense` | BooleanField | default=False | Expense added by child |
| `is_fixed` | BooleanField | default=False | Auto-copy to new periods? |
| `member` | ForeignKey | FamilyMember, SET_NULL, null=True | Who created the transaction |
| `flow_group` | ForeignKey | FlowGroup, CASCADE | Which group this belongs to |
| `order` | PositiveIntegerField | default=0, db_index=True | Display order within group |

**Constraints**:
- Ordered by `['order', '-date']` (user order first, then newest date)

**Cascade Behavior**:
- If FamilyMember is deleted → SET_NULL (member becomes NULL)
- If FlowGroup is deleted → CASCADE deletes all Transaction records

**Important Notes**:
- **Every transaction MUST belong to a FlowGroup**
- **Every transaction belongs to exactly one period** (via flow_group.period_start_date)
- **Transaction's own date does NOT determine its period** - the FlowGroup's period does
- This allows credit card transactions from previous days to count in current period

---

### 8. BankBalance

**Purpose**: Stores bank balance entries for reconciliation

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `family` | ForeignKey | Family, CASCADE | The family |
| `member` | ForeignKey | FamilyMember, SET_NULL, null=True | Who entered the balance |
| `description` | CharField | max_length=255 | Account description |
| `amount` | MoneyField | max_digits=14, decimal_places=2 | Current balance |
| `date` | DateField | default=today | Date of balance check |
| `period_start_date` | DateField | | Period this balance belongs to |
| `created_at` | DateTimeField | auto_now_add=True | When entry was created |

**Cascade Behavior**:
- If Family is deleted → CASCADE deletes all BankBalance records
- If FamilyMember is deleted → SET_NULL (member becomes NULL)

**Important Notes**:
- Ordered by `['-date', 'member']` (newest first)
- Each balance is tied to a specific period

---

### 9. Notification

**Purpose**: Internal notification system for alerts

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `family` | ForeignKey | Family, CASCADE | The family |
| `member` | ForeignKey | FamilyMember, CASCADE | Who receives the notification |
| `notification_type` | CharField | max_length=20 | 'OVERDUE', 'OVERBUDGET', 'NEW_TRANSACTION' |
| `transaction` | ForeignKey | Transaction, CASCADE, optional | Related transaction |
| `flow_group` | ForeignKey | FlowGroup, CASCADE, optional | Related flow group |
| `message` | TextField | | Notification message |
| `target_url` | CharField | max_length=500 | URL for notification action |
| `is_acknowledged` | BooleanField | default=False | Has user acknowledged? |
| `acknowledged_at` | DateTimeField | optional | When acknowledged |
| `last_email_sent_at` | DateTimeField | optional | Last email sent |
| `created_at` | DateTimeField | auto_now_add=True | When created |

**Cascade Behavior**:
- If Family is deleted → CASCADE deletes all Notification records
- If FamilyMember is deleted → CASCADE deletes their notifications
- If Transaction is deleted → CASCADE deletes related notifications
- If FlowGroup is deleted → CASCADE deletes related notifications

---

### 10. Investment

**Purpose**: Family investment record bound to an add-in plugin (v1.8.0)

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `name` | CharField | max_length=150 | Investment name |
| `plugin_code` | CharField | max_length=30, default='cash' | Add-in plugin code (see `INVESTMENTS.md`) |
| `currency` | CharField | max_length=3, default='' | Per-record currency silo |
| `annual_rate` | DecimalField | max_digits=7, decimal_places=4, null=True | Manual fixed annual rate in % |
| `balance` | MoneyField | max_digits=15, decimal_places=2, default=0.00 | Total invested (renamed from `amount` in v1.8.0) |
| `maturity_date` | DateField | null=True | Optional maturity (GIC) |
| `ir_rate` | DecimalField | max_digits=5, decimal_places=2, default=0 | Simplified IR % (RDB) |
| `created_at` | DateTimeField | auto_now_add=True | Creation timestamp |
| `family` | ForeignKey | Family, CASCADE, related_name='investments' | The family |

**Properties**: `plugin` → `investments.registry.get_plugin(self.plugin_code)`.

**Cascade Behavior**:
- If Family is deleted → CASCADE deletes all Investment records
- Deleting an Investment CASCADEs its `InvestmentEvent` history

---

### 10b. InvestmentEvent (v1.8.0)

**Purpose**: Immutable history of every investment balance change

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `investment` | ForeignKey | Investment, CASCADE, related_name='events' | The investment |
| `event_type` | CharField | max_length=30, choices | `DEPOSIT`, `WITHDRAWAL`, `INTEREST`, `ADJUSTMENT`, `DEDUCTED_FROM_AVAILABLE` |
| `amount` | DecimalField | max_digits=15, decimal_places=2 | Amount of the change |
| `balance_after` | DecimalField | max_digits=15, decimal_places=2 | Balance after the change |
| `note` | CharField | max_length=255, blank | Free note (e.g. adjustment delta, `period:` tag) |
| `created_by` | ForeignKey | CustomUser, SET_NULL, null=True | Author |
| `created_at` | DateTimeField | auto_now_add=True | Timestamp (ordering key) |

---

### 11. FamilyMemberRoleHistory

**Purpose**: Tracks role changes across periods

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `member` | ForeignKey | FamilyMember, CASCADE | The member |
| `period_start_date` | DateField | | Period this role applies to |
| `role` | CharField | max_length=10 | 'ADMIN', 'PARENT', or 'CHILD' |
| `changed_at` | DateTimeField | auto_now_add=True | When role was changed |

**Constraints**:
- `unique_together = ('member', 'period_start_date')` - One role per period per member

**Cascade Behavior**:
- If FamilyMember is deleted → CASCADE deletes all role history

**Important Notes**:
- Ensures dashboard displays correctly based on historical roles
- Allows a user to be a CHILD in one period and PARENT in another

---

### 12. FlowGroupAccess

**Purpose**: Explicit detailed access to FlowGroups (legacy/complement to M2M)

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `member` | ForeignKey | FamilyMember, CASCADE | The member |
| `flow_group` | ForeignKey | FlowGroup, CASCADE | The flow group |

**Constraints**:
- `unique_together = ('member', 'flow_group')` - One access record per member per group

**Cascade Behavior**:
- If FamilyMember is deleted → CASCADE deletes their access records
- If FlowGroup is deleted → CASCADE deletes all access records

---

### 13. SystemVersion (Utility)

**Purpose**: Stores current system version in database

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Always 1 |
| `version` | CharField | max_length=50 | e.g., "1.0.0", "2.0.0-alpha1" |
| `updated_at` | DateTimeField | auto_now=True | Last update time |

---

### 14. SkippedUpdate (Utility)

**Purpose**: Tracks GitHub updates user chose to skip

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `version` | CharField | max_length=50, UNIQUE | Version that was skipped |
| `skipped_at` | DateTimeField | auto_now_add=True | When skipped |

---

### 15. PasswordResetCode (Utility)

**Purpose**: Stores password reset verification codes

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `user` | ForeignKey | CustomUser, CASCADE | User requesting reset |
| `code` | CharField | max_length=10 | 5-digit verification code |
| `created_at` | DateTimeField | auto_now_add=True | When created |
| `expires_at` | DateTimeField | | Expiration time |
| `is_used` | BooleanField | default=False | Has been used? |
| `used_at` | DateTimeField | optional | When used |
| `ip_address` | GenericIPAddressField | optional | IP of request |

**Constraints**:
- Index on `['user', 'code', 'is_used']`
- Index on `['expires_at']`

---

### 16. UpdatePhaseState (v1.8.0, Utility)

**Purpose**: Persistent marker that the post-update automatic phase
(migrations + update scripts) already ran successfully for a target code
version. Replaces the v1.7.2 session-only guard so the phase runs **once per
target version across browser sessions and server reboots** (issue #44,
comment 230).

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | Integer | PK, Auto | Primary key |
| `target_version` | CharField | max_length=50, **unique** | Code version whose automatic phase was applied |
| `applied_at` | DateTimeField | auto_now=True | Last time the phase succeeded for this version |

**Constraints**:
- Unique on `target_version` (one row per version)
- Written only after migrations + update scripts succeed; `/post-update/retry/`
  deletes the row for the running version

---

## Cascade Deletion Summary

### What Gets Deleted When...

**When a Family is deleted** (CASCADING DELETE - MAJOR):
- ✅ All FamilyMember records (user links to this family)
- ✅ All FamilyConfiguration
- ✅ All Period
- ✅ All FlowGroup
- ✅ All Transaction
- ✅ All BankBalance
- ✅ All Investment
- ✅ All Notification
- ✅ All FlowGroupAccess
- ✅ All FamilyMemberRoleHistory
- ❌ **NOT deleted**: CustomUser records (users can exist in other families)

**When a CustomUser is deleted**:
- ✅ All FamilyMember records (all family memberships)
- ❌ **NOT deleted**: Family, Period, FlowGroup, Transaction, etc. (data belongs to family, not user)
- Transactions linked to deleted FamilyMember will have `member` set to NULL (SET_NULL)

**When a FlowGroup is deleted**:
- ✅ All Transaction records in this group
- ✅ All FlowGroupAccess records
- ✅ All Notification records linked to this group

**When a FamilyMember is deleted**:
- ✅ All FamilyMemberRoleHistory records
- ✅ All FlowGroupAccess records
- ✅ All Notification records
- ❌ **NOT deleted**: Transaction records (member set to NULL)
- ❌ **NOT deleted**: BankBalance records (member set to NULL)

---

## Data Access Patterns

### Getting All Data for a Family

```python
family = Family.objects.get(id=1)

# All members
members = family.members.all()  # FamilyMember QuerySet

# All users in family
users = [member.user for member in members]

# All periods
periods = family.periods.all()

# All flow groups
flow_groups = family.flow_groups.all()

# All transactions (via flow groups)
from finances.models import Transaction
transactions = Transaction.objects.filter(flow_group__family=family)

# All investments
investments = family.investments.all()

# All bank balances
bank_balances = family.bank_balances.all()
```

### Getting Transactions by Period (CORRECT WAY)

```python
from finances.models import Transaction
from datetime import date

period_start = date(2026, 1, 5)

# CORRECT: Filter by FlowGroup's period
transactions = Transaction.objects.filter(
    flow_group__family=family,
    flow_group__period_start_date=period_start
)

# WRONG: Do NOT filter by transaction date
# transactions = Transaction.objects.filter(date__range=(start, end))  # WRONG
```

### Getting User's Data in a Family

```python
from finances.models import FamilyMember, Transaction

member = FamilyMember.objects.get(user=user, family=family)

# User's transactions
transactions = member.transactions.all()

# User's bank balances
balances = member.bank_balances.all()

# User's notifications
notifications = member.notifications.all()
```

---

## Multi-Currency Support

The database supports multiple currencies:

1. **Family-level**: `FamilyConfiguration.base_currency` - default for periods without income (also the v1.8.0 default currency silo)
2. **FamilyCurrency rows (v1.8.0)** - up to 2 secondary currency silos per family
3. **Period-level**: `Period.currency` - currency for that period's transactions
4. **Transaction-level**: `Transaction.amount` - MoneyField with currency
5. **FlowGroup-level**: `FlowGroup.budgeted_amount` - MoneyField with currency (each group also carries a v1.8.0 `currency` silo marker)
6. **BankBalance-level**: `BankBalance.amount` - MoneyField with currency
7. **Investment-level (v1.8.0)**: `Investment.currency` + `Investment.balance` — per-record silo
8. **ShopList-level (v1.8.0)**: `ShopList.currency` — per-list silo ('' = family default)

**Note**: Currency is determined by the **Period** a transaction belongs to (via FlowGroup.period_start_date), not by the transaction's own date. In v1.8.0 the active currency is additionally scoped per family currency silo (default + up to 2 `FamilyCurrency` rows) — see `MULTI_CURRENCY.md`.

---

## Period-Based Aggregation (CRITICAL)

### The Golden Rule

**A transaction belongs to the period of its FlowGroup, NOT the period of its own date.**

This is critical for:
- Credit card transactions (purchase date may differ from billing period)
- Recurring transactions (may be entered ahead of time)
- Historical data entry (entering past transactions)

### Correct Query Pattern

```python
# Get all transactions for a specific period
period_start = date(2026, 1, 5)

transactions = Transaction.objects.filter(
    flow_group__period_start_date=period_start,
    flow_group__family=family
)
```

### Why This Matters

If you query by `date__range`, you will miss:
- Credit card purchases from previous days that belong to current period
- Future-dated transactions for current period
- Back-dated transactions for current period

---

## Indexes and Performance

### Database Indexes

The following fields have database indexes for performance:

- `FlowGroup.order` (db_index=True)
- `Transaction.order` (db_index=True)
- `FamilyMemberRoleHistory`: `['member', 'period_start_date']`
- `Notification`: `['member', 'is_acknowledged', '-created_at']`
- `PasswordResetCode`: `['user', 'code', 'is_used']` and `['expires_at']`

### Unique Constraints

- `FamilyMember`: `('user', 'family')` - One role per user per family
- `FlowGroup`: `('family', 'name', 'period_start_date', 'currency')` - Unique name per family per period per currency silo (v1.8.0)
- `Period`: `('family', 'start_date')` - One period per start date per family
- `FlowGroupAccess`: `('member', 'flow_group')`
- `FamilyMemberRoleHistory`: `('member', 'period_start_date')`
- `SkippedUpdate`: `('version')`

---

## Backup and Restore Implications

### Family-Isolated Backup

When creating a family-isolated backup (family_id=X):

1. **Include all data where family=X**:
   - Family record
   - All FamilyMember records for this family
   - FamilyConfiguration
   - All Period for this family
   - All FlowGroup for this family
   - All Transaction (via flow_group__family=X)
   - All BankBalance for this family
   - All Investment for this family
   - All Notification for this family
   - All FamilyMemberRoleHistory (via member__family=X)
   - All FlowGroupAccess (via member__family=X or flow_group__family=X)

2. **Include CustomUser records** that are FamilyMember of this family (but don't delete if they exist)

3. **Exclude global data**:
   - SystemVersion (shared across all families)
   - SkippedUpdate (shared across all families)
   - PasswordResetCode (temporary, can be excluded)

### Restore Strategy

1. Delete existing family (CASCADE deletes all family data)
2. Import CustomUser (update if exists, create if not)
3. Import Family (new ID or same ID)
4. Import FamilyMember (links users to family)
5. Import all other data in FK order

---

## Common Queries

### Get Current Period for Family

```python
from finances.utils.period_utils import get_current_period_dates

start_date, end_date, period_type = get_current_period_dates(family)

period = Period.objects.get(
    family=family,
    start_date=start_date
)
```

### Get All FlowGroups for Current Period

```python
from finances.utils.period_utils import get_current_period_dates

start_date, _, _ = get_current_period_dates(family)

flow_groups = FlowGroup.objects.filter(
    family=family,
    period_start_date=start_date
)
```

### Get User's Role in a Period (Historical)

```python
from finances.models import FamilyMemberRoleHistory

member = FamilyMember.objects.get(user=request.user, family=family)

role_history = FamilyMemberRoleHistory.objects.filter(
    member=member,
    period_start_date=period_start
).first()

role = role_history.role if role_history else member.role
```

---

## Schema Evolution Notes

### Recent Major Changes

1. **Period-Specific FlowGroups** (v1.6.0+):
   - Added `period_start_date` to FlowGroup
   - Changed `unique_together` to include `period_start_date`
   - Allows each period to have its own FlowGroups

2. **Multi-Currency Support** (v1.5.0+):
   - Changed `amount` fields to MoneyField (with currency)
   - Added `currency` field to Period
   - Added `base_currency` to FamilyConfiguration

3. **Role History Tracking** (v1.5.0+):
   - Added FamilyMemberRoleHistory model
   - Tracks role changes across periods
   - Ensures dashboard displays correctly

### Migration Considerations

When migrating from older versions:

1. **Old backups without `period_start_date`**:
   - Need to set `period_start_date` based on transaction dates
   - Or use a default period start date

2. **Old backups without `currency`**:
   - Use `FamilyConfiguration.base_currency` as default

3. **Old backups without role history**:
   - Create FamilyMemberRoleHistory records based on current roles

---

## Security and Isolation

### Data Isolation

All data is properly isolated by `family`:

- Every query MUST include `family=X` filter
- No user can access another family's data
- Views verify user is member of the family

### Access Control

Three roles determine access:

- **ADMIN**: Full access to all family data
- **PARENT**: Can manage financial data, but not users/settings
- **CHILD**: Can only access assigned groups and own transactions

### View-Layer Security

```python
# Example: Verify user is member of family
def view_expenses(request, family_id):
    family = get_object_or_404(Family, id=family_id)

    # Verify user is member
    if not family.members.filter(user=request.user).exists():
        raise PermissionDenied("You are not a member of this family")

    # Now safe to query
    expenses = Transaction.objects.filter(
        flow_group__family=family,
        flow_group__group_type__in=FLOW_TYPE_EXPENSE
    )
```

---

## Troubleshooting

### Common Issues

1. **"0 users imported" during restore**:
   - Cause: `create_user()` fails if users already exist (unique constraint on username)
   - Fix: Update existing users instead of trying to create

2. **Transactions appearing in wrong period**:
   - Cause: Querying by `date__range` instead of `flow_group__period_start_date`
   - Fix: Always filter by `flow_group__period_start_date`

3. **Orphaned users after family deletion**:
   - Cause: CASCADE on FamilyMember deletes link but not CustomUser
   - This is **by design** - users can belong to multiple families

4. **Foreign key violations during restore**:
   - Cause: Importing in wrong order
   - Fix: Import in FK order: Family → Users → FamilyMember → Configuration → Period → FlowGroup → Transaction

---

## Conclusion

The SweetMoney database is a well-structured, family-centric multi-tenant system where:

- **Everything belongs to a Family** (directly or indirectly)
- **Users access families through FamilyMember** (with role-based permissions)
- **Periods are defined by FlowGroup, not Transaction date**
- **All deletions cascade properly** (except CustomUser when Family is deleted)
- **Multi-currency is supported at multiple levels**
- **Role history is tracked for accurate period-based displays**

This architecture ensures proper data isolation, security, and flexibility for future enhancements.

---

## Shopping List Tables (v1.7.0)

### ShopList

**Purpose**: Shopping lists for family members, independent from the financial system

| Column | Type | Description |
|--------|------|-------------|
| id | int (PK) | Auto-generated primary key |
| name | varchar(100) | List name |
| family_id | int (FK) | Reference to Family (CASCADE) |
| owner_id | int (FK) | Reference to CustomUser (SET_NULL) |
| is_shared | boolean | Whether the list is shared with other members |
| currency | varchar(3), default='' | v1.8.0: per-list currency ('' = family base currency) |
| order | int | Display order |
| created_at | datetime | Creation timestamp |

**Relationships:**
- `assigned_members` (M2M → FamilyMember): Members who can view/edit the list
- `items` (1:N → ShopListItem): Items in the list

### ShopListItem

**Purpose**: Individual items within a shopping list

| Column | Type | Description |
|--------|------|-------------|
| id | int (PK) | Auto-generated primary key |
| description | varchar(255) | Item description |
| amount | money (14,2) | Item price |
| link | varchar(500) | Optional URL link to store |
| shop_list_id | int (FK) | Reference to ShopList (CASCADE) |
| order | int | Display order |
| created_at | datetime | Creation timestamp |

**Permission Model:**
- Parent/Admin lists: only visible to members in `assigned_members`
- Child lists: visible to ALL Parents/Admins automatically; other children only if in `assigned_members`
- ADMIN role has unrestricted access to all lists
- Lists are NOT period-bound and do NOT affect financial dashboards

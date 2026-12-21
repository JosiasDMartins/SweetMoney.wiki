# SweetMoney Notification System - Complete Documentation

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Backend Components](#backend-components)
4. [Frontend Components](#frontend-components)
5. [Notification Types](#notification-types)
6. [Complete Data Flow](#complete-data-flow)
7. [WebSocket Real-time Updates](#websocket-real-time-updates)
8. [Security](#security)
9. [Configuration and Settings](#configuration-and-settings)
10. [Scheduled Email System (Celery)](#scheduled-email-system-celery)
11. [Email Templates](#email-templates)
12. [Monitoring Celery](#monitoring-celery)
13. [API Endpoints](#api-endpoints)
14. [Usage Examples](#usage-examples)
15. [Troubleshooting](#troubleshooting)

---

## Overview

The SweetMoney notification system is a comprehensive real-time alert system that notifies users about important events in their family financial management. The system integrates multiple communication channels:

- **In-app notifications** (dropdown with badge counter)
- **Email notifications** (optional, user-controlled)
- **Real-time WebSocket updates** (instant delivery)
- **Acknowledgment system** (mark as read)

### Key Features

| Feature | Description |
|----------|-------------|
| **Overdue Alerts** | Warns about unrealized transactions past their due date |
| **Upcoming Due Date Warnings** | Optional warnings X days before due date (configurable) |
| **Over-budget Alerts** | Notifies when expenses exceed the budgeted amount |
| **New Transaction Alerts** | Informs when family members add/edit transactions |
| **Badge Counter** | Shows unread notification count (capped at 99+) |
| **Individual Acknowledgment** | Click to mark single notification as read |
| **Bulk Acknowledgment** | "Mark all as read" button for convenience |
| **Optional Email** | Per-notification-type email preferences per user |
| **Email Unsubscribe** | Per-notification unsubscribe links with HMAC tokens |
| **Scheduled Emails** | Daily email digest via Celery (runs at midnight server time) |
| **Automatic Retry** | Failed email deliveries are automatically retried (up to 3 times) |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     NOTIFICATION SYSTEM                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐      ┌──────────────────┐                      │
│  │   EVENT         │      │  WEBSOCKET      │                      │
│  │   (Trigger)     │─────▶│  CHANNEL LAYER   │                      │
│  │                 │      │  (Redis/Memory)  │                      │
│  └──────────────────┘      └────────┬─────────┘                      │
│                                    │                                │
│                                    ▼                                │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │           FAMILY BROADCAST                              │    │
│  │     WebSocketBroadcaster.broadcast_to_family()                  │    │
│  └──────────────────────────────────────────────────────────────────┘    │
│                                    │                                │
│                    ┌───────────────┴───────────────┐               │
│                    ▼                               ▼               │
│  ┌───────────────────────┐           ┌───────────────────────┐      │
│  │   NOTIFICATION DB     │           │   EMAIL (optional)   │      │
│  │   Notification.objects │           │   send_mail()        │      │
│  │   .create()         │           │                      │      │
│  └───────────────────────┘           └───────────────────────┘      │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │                     BROWSER CLIENTS                          │    │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐         │    │
│  │  │notifications│  │websocket_  │  │realtime_   │         │    │
│  │  │    .js      │  │manager.js  │  │   ui.js    │         │    │
│  │  └────────────┘  └────────────┘  └────────────┘         │    │
│  └──────────────────────────────────────────────────────────────────┘    │
│                                                                    │
└────────────────────────────────────────────────────────────────────────────┘
```

### System Flow

**Real-time Flow:**
1. **Event Trigger** → Transaction created/updated, budget exceeded, etc.
2. **Notification Creation** → `notification_utils.py` functions create Notification records
3. **Email Send** (optional) → If user has enabled email notifications
4. **WebSocket Broadcast** → Real-time update to all connected family members
5. **Client Receipt** → Browser receives WebSocket message
6. **UI Update** → Badge counter updates, dropdown refreshes
7. **User Action** → Click notification → acknowledge → redirect to target

**Scheduled Email Flow (Celery):**
1. **Celery Beat** → Triggers at midnight (server time) per `CELERY_BEAT_SCHEDULE`
2. **Celery Worker** → Executes `send_daily_notification_emails()` task
3. **Notification Creation** → Creates overdue and overbudget notifications
4. **Email Batch** → Sends emails for all pending notifications
5. **Retry Logic** → Failed emails are automatically retried (max 3 times)

---

### Architecture Diagram (Mermaid)

```mermaid
flowchart TB
    subgraph Triggers["Event Triggers"]
        Event["Transaction Created/Updated<br/>Budget Exceeded<br/>User Actions"]
    end

    subgraph WebSocket["WebSocket Channel Layer"]
        WSChan[(Redis Channel Layer)]
    end

    subgraph Broadcast["Family Broadcast"]
        Broadcaster["WebSocketBroadcaster.<br/>broadcast_to_family()"]
    end

    subgraph Storage["Storage & Delivery"]
        DB[(Notification Database)]
        Email["Email Service<br/>(optional, Celery)"]
    end

    subgraph Celery["Celery (Scheduled Tasks)"]
        CWorker["Celery Worker"]
        CBeat["Celery Beat<br/>(Midnight Scheduler)"]
    end

    subgraph Clients["Browser Clients"]
        WS1["notifications.js"]
        WS2["websocket_manager.js"]
        WS3["realtime_ui.js"]
    end

    Event --> WSChan
    WSChan --> Broadcaster
    Broadcaster --> DB
    Broadcaster --> Email

    CBeat -->|Triggers at midnight| CWorker
    CWorker --> DB
    CWorker --> Email

    DB --> WS1
    DB --> WS2
    DB --> WS3

    style Event fill:#e1f5ff
    style Broadcaster fill:#fff9c4
    style Email fill:#e8f5e9
    style CBeat fill:#fff4e6
    style CWorker fill:#ffe0b2
    style DB fill:#f3e5f5
```

---

## Backend Components

### 1. Data Models

#### File: `finances/models.py`

```python
class Notification(models.Model):
    """
    Internal notification system.
    Notifies about overdue transactions, overbudget alerts, and new releases.
    """
    NOTIFICATION_TYPES = [
        ('OVERDUE', _('Overdue Transaction')),
        ('OVERBUDGET', _('Over Budget')),
        ('NEW_TRANSACTION', _('New Transaction')),
    ]

    # Relationships
    family = models.ForeignKey(Family, on_delete=models.CASCADE, related_name='notifications')
    member = models.ForeignKey(FamilyMember, on_delete=models.CASCADE, related_name='notifications')
    notification_type = models.CharField(max_length=20, choices=NOTIFICATION_TYPES)

    # Optional references to related objects
    transaction = models.ForeignKey('Transaction', on_delete=models.CASCADE, null=True, blank=True,
                              related_name='notifications')
    flow_group = models.ForeignKey('FlowGroup', on_delete=models.CASCADE, null=True, blank=True,
                              related_name='notifications')

    # Notification content
    message = models.TextField()
    target_url = models.CharField(max_length=500, blank=True)

    # Status tracking
    is_acknowledged = models.BooleanField(default=False)
    acknowledged_at = models.DateTimeField(null=True, blank=True)

    # Email tracking (prevents duplicate sends)
    last_email_sent_at = models.DateTimeField(null=True, blank=True)

    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['member', 'is_acknowledged', '-created_at']),
        ]

    def __str__(self):
        return f"{self.get_notification_type_display()} - {self.member.user.username} - {'Ack' if self.is_acknowledged else 'New'}"

    def acknowledge(self):
        """Mark notification as acknowledged."""
        self.is_acknowledged = True
        self.acknowledged_at = timezone.now()
        self.save()
```

**Field Descriptions:**

| Field | Type | Description |
|--------|------|-------------|
| `family` | ForeignKey | Family that will receive the notification |
| `member` | ForeignKey | Specific family member (each person gets their own notification record) |
| `notification_type` | CharField(20) | Type: OVERDUE, OVERBUDGET, or NEW_TRANSACTION |
| `transaction` | ForeignKey | Related transaction (optional, null if not applicable) |
| `flow_group` | ForeignKey | Related FlowGroup (optional, null if not applicable) |
| `message` | TextField | Notification message (supports Django translation via `_()`) |
| `target_url` | CharField(500) | URL where user is redirected when clicking |
| `is_acknowledged` | BooleanField | Whether user has marked this as read |
| `acknowledged_at` | DateTimeField | Timestamp when marked as read (null until acknowledged) |
| `last_email_sent_at` | DateTimeField | Last time email was sent for this notification (prevents spam) |
| `created_at` | DateTimeField | When notification was created |

**Database Indexes:**

The composite index on `(member, is_acknowledged, -created_at)` optimizes the most common query pattern:
- Fast filtering by member
- Fast filtering by acknowledged status
- Efficient sorting by creation date (newest first)

### 2. Notification Creation Utilities

#### File: `finances/notification_utils.py`

This module contains the core notification creation and email sending logic.

---

#### `create_overdue_notifications(family, member)`

Creates notifications for overdue transactions (unrealized and past due date).
Removes notifications when transactions are no longer overdue (paid or date updated).

**Algorithm:**

```python
def create_overdue_notifications(family, member):
    """
    Creates notifications for overdue transactions (realized=False and past date).
    Removes notifications when transactions are no longer overdue.
    Uses get_or_create to prevent race conditions and duplicates.

    IMPORTANT: Creates notifications for ALL overdue transactions in the family,
    regardless of who created them or who has access to the FlowGroup.
    This ensures users see notifications even for transactions they added themselves.
    """
    from ..models import Transaction, Notification, FlowGroup

    today = timezone.localdate()

    # Find incomplete and overdue transactions for ENTIRE family
    # NOT filtered by member access - all members should see all overdue notifications
    overdue_transactions = Transaction.objects.filter(
        flow_group__family=family,
        realized=False,
        date__lt=today
    ).select_related('flow_group', 'member')

    notifications_created = 0

    for transaction in overdue_transactions:
        # Calculate days overdue FIRST (before get_or_create)
        days_overdue = (today - transaction.date).days

        if days_overdue == 1:
            message = _("Transaction '%(description)s' is %(days)d day overdue") % {
                'description': transaction.description,
                'days': days_overdue
            }
        else:
            message = _("Transaction '%(description)s' is %(days)d days overdue") % {
                'description': transaction.description,
                'days': days_overdue
            }

        # URL for the FlowGroup
        target_url = reverse('edit_flow_group', kwargs={'group_id': transaction.flow_group.id}) + \
                    f"?period={transaction.flow_group.period_start_date.strftime('%Y-%m-%d')}"

        # Use get_or_create to prevent race conditions - ensures only ONE notification per transaction
        notif, created = Notification.objects.get_or_create(
            family=family,
            member=member,
            notification_type='OVERDUE',
            transaction=transaction,
            defaults={
                'flow_group': transaction.flow_group,
                'message': message,
                'target_url': target_url
            }
        )

        # Only send email and broadcast if this is a new notification
        if created:
            # Send email notification
            send_notification_email(member, notif)

            # Broadcast notification via WebSocket
            from finances.websocket_utils import WebSocketBroadcaster
            WebSocketBroadcaster.broadcast_to_family(
                family_id=family.id,
                message_type='notification_created',
                data={
                    'notification_id': notif.id,
                    'type': notif.notification_type,
                    'message': notif.message,
                    'target_url': notif.target_url,
                    'created_at': notif.created_at.isoformat()
                }
            )
            notifications_created += 1

    # Remove notifications for transactions that are NO LONGER overdue
    # This includes: realized transactions, future dates, or transactions that no longer exist
    all_overdue_notifs = Notification.objects.filter(
        member=member,
        notification_type='OVERDUE'
    ).select_related('transaction')

    for notif in all_overdue_notifs:
        # Check if the transaction still exists and is actually overdue
        transaction = notif.transaction
        if not transaction:
            # Transaction was deleted - remove notification
            notif_id = notif.id
            notif.delete()
            from finances.websocket_utils import WebSocketBroadcaster
            WebSocketBroadcaster.broadcast_to_family(
                family_id=family.id,
                message_type='notification_removed',
                data={
                    'notification_id': notif_id,
                    'type': 'OVERDUE',
                    'transaction_id': None
                }
            )
            continue

        # Transaction exists - check if it's still overdue
        if transaction.realized or transaction.date >= today:
            # Transaction is no longer overdue - remove ALL notifications (acknowledged or not)
            notif_id = notif.id
            notif.delete()
            from finances.websocket_utils import WebSocketBroadcaster
            WebSocketBroadcaster.broadcast_to_family(
                family_id=family.id,
                message_type='notification_removed',
                data={
                    'notification_id': notif_id,
                    'type': 'OVERDUE',
                    'transaction_id': transaction.id
                }
            )

    return notifications_created
```

**Key Behaviors:**

| Aspect | Behavior |
|---------|----------|
| **Scope** | ALL overdue transactions in family (not access-filtered) |
| **Duplicate Prevention** | Uses `get_or_create()` for atomic database-level duplicate prevention |
| **Auto-Removal** | Removes ALL notifications (acknowledged or not) when transaction is no longer overdue |
| **Message Format** | Singular (1 day) or plural (N days) |
| **Target URL** | Edit FlowGroup page with period parameter |
| **Re-creation** | If transaction becomes overdue again (after being resolved), a NEW notification is created |

---

#### `create_overbudget_notifications(family, member, flow_group_to_check=None)`

Creates notifications for FlowGroups that have exceeded their budget.
Removes ALL overbudget notifications (acknowledged or not) when budget returns to normal.

**Algorithm:**

```python
def create_overbudget_notifications(family, member, flow_group_to_check=None):
    """
    Creates notifications for FlowGroups that exceeded budget.
    Removes ALL overbudget notifications when budget returns to normal.
    Uses get_or_create to prevent race conditions and duplicates.

    IMPORTANT: Creates ONLY ONE notification per FlowGroup, regardless of
    how many items/transactions the FlowGroup has.

    Args:
        family: Family object
        member: FamilyMember object
        flow_group_to_check: Optional - if provided, checks only this FlowGroup
    """
    from ..models import FlowGroup, Notification
    from django.db.models import Sum, Q
    import logging
    logger = logging.getLogger(__name__)

    debug_enabled = getattr(settings, 'DEBUG', False)

    # Filter only expense FlowGroups (EXPENSE_MAIN and EXPENSE_SECONDARY)
    # NOT filtered by member access - all members should see all overbudget notifications
    expense_groups = FlowGroup.objects.filter(
        family=family
    ).filter(
        Q(group_type='EXPENSE_MAIN') | Q(group_type='EXPENSE_SECONDARY')
    )

    notifications_created = 0

    for flow_group in expense_groups:
        # Calculate total realized amount
        realized_total = flow_group.transactions.filter(realized=True).aggregate(
            total=Sum('amount')
        )['total'] or Decimal('0')

        budgeted = flow_group.budgeted_amount.amount if hasattr(flow_group.budgeted_amount, 'amount') \
                   else flow_group.budgeted_amount

        # Check if over budget
        if realized_total > budgeted:
            over_amount = (realized_total - budgeted).quantize(Decimal('0.01'))
            message = _("'%(name)s' is over budget by %(amount)s") % {
                'name': flow_group.name,
                'amount': over_amount
            }

            target_url = reverse('edit_flow_group', kwargs={'group_id': flow_group.id}) + \
                        f"?period={flow_group.period_start_date.strftime('%Y-%m-%d')}"

            # Use get_or_create to prevent race conditions - ensures only ONE notification per FlowGroup
            notif, created = Notification.objects.get_or_create(
                family=family,
                member=member,
                notification_type='OVERBUDGET',
                flow_group=flow_group,
                defaults={
                    'message': message,
                    'target_url': target_url
                }
            )

            # Only send email and broadcast if this is a new notification
            if created:
                logger.info(f"[OVERBUDGET] Created notification for {member.user.username}: {flow_group.name} over by {over_amount}")

                # Send email notification
                send_notification_email(member, notif)

                # Broadcast notification via WebSocket
                from finances.websocket_utils import WebSocketBroadcaster
                WebSocketBroadcaster.broadcast_to_family(
                    family_id=family.id,
                    message_type='notification_created',
                    data={
                        'notification_id': notif.id,
                        'type': notif.notification_type,
                        'message': notif.message,
                        'target_url': notif.target_url,
                        'created_at': notif.created_at.isoformat(),
                        'flow_group_id': flow_group.id
                    }
                )
                notifications_created += 1
            else:
                logger.debug(f"[OVERBUDGET] Notification already existed (race condition avoided): {flow_group.name}")

        else:
            # Budget is back to normal - remove ALL overbudget notifications (acknowledged or not)
            # This ensures new notifications can be created if overbudget occurs again
            deleted_notifications = Notification.objects.filter(
                member=member,
                flow_group=flow_group,
                notification_type='OVERBUDGET'
            )

            if deleted_notifications.exists():
                # Get notification IDs before deleting
                notification_ids = list(deleted_notifications.values_list('id', flat=True))
                deleted_notifications.delete()

                # Broadcast removal for each deleted notification
                from finances.websocket_utils import WebSocketBroadcaster
                for notif_id in notification_ids:
                    WebSocketBroadcaster.broadcast_to_family(
                        family_id=family.id,
                        message_type='notification_removed',
                        data={
                            'notification_id': notif_id,
                            'type': 'OVERBUDGET',
                            'flow_group_id': flow_group.id
                        }
                    )

    return notifications_created
```

**Key Behaviors:**

| Aspect | Behavior |
|---------|----------|
| **Auto-Removal** | Deletes ALL notifications (acknowledged or not) when budget returns to normal |
| **Scope** | ALL expense FlowGroups (not access-filtered) |
| **Calculation** | Compares `realized_total` vs `budgeted_amount` |
| **Duplicate Prevention** | Uses `get_or_create()` for atomic database-level duplicate prevention |
| **Re-creation** | If FlowGroup becomes overbudget again (after being resolved), a NEW notification is created |

---

#### `create_new_transaction_notification(transaction, exclude_member=None, is_edit=False)`

Creates notifications for new or edited transactions.

**Algorithm:**

```python
def create_new_transaction_notification(transaction, exclude_member=None):
    """
    Creates notifications for a new or edited transaction.
    Removes old notifications from the same transaction before creating a new one.

    Args:
        transaction: Transaction instance
        exclude_member: FamilyMember who should not receive notifications (who created/edited)
    """
    from .models import FamilyMember, Notification

    family = transaction.flow_group.family
    flow_group = transaction.flow_group

    # IMPORTANT: Remove old notifications for this transaction to avoid duplicates
    deleted_count = Notification.objects.filter(
        transaction=transaction,
        notification_type='NEW_TRANSACTION',
        is_acknowledged=False
    ).delete()[0]

    # Determine who should receive the notification
    members_to_notify = []
    all_members = family.members.all()

    for member in all_members:
        # Don't notify the creator/editor
        if exclude_member and member.id == exclude_member.id:
            continue

        # Check if member has access to the FlowGroup
        has_access = check_member_access_to_flow_group(member, flow_group, transaction)

        if has_access:
            members_to_notify.append(member)

    # Create notifications
    notifications_created = 0
    for member in members_to_notify:
        creator_name = exclude_member.user.username if exclude_member else _("Someone")

        message = _("%(creator)s added '%(description)s' in '%(group)s'") % {
            'creator': creator_name,
            'description': transaction.description,
            'group': flow_group.name
        }

        target_url = reverse('edit_flow_group', kwargs={'group_id': flow_group.id}) + \
                    f"?period={flow_group.period_start_date.strftime('%Y-%m-%d')}"

        notif = Notification.objects.create(
            family=family,
            member=member,
            notification_type='NEW_TRANSACTION',
            transaction=transaction,
            flow_group=flow_group,
            message=message,
            target_url=target_url
        )

        send_notification_email(member, notif)

        WebSocketBroadcaster.broadcast_to_family(...)

        notifications_created += 1

    return notifications_created
```

**Key Behaviors:**

| Aspect | Behavior |
|---------|----------|
| **Duplicate Handling** | Deletes old unacknowledged notifications before creating new ones |
| **Access Control** | Uses `check_member_access_to_flow_group()` to determine visibility |
| **Exclusion** | Creator/editor does not receive their own notification |
| **Message Format** | Includes creator username, transaction description, and FlowGroup name |
| **Edit Detection** | `is_edit` parameter differentiates between "added" vs "edited" messages |
| **Added Message** | `"{creator} added '{description}' in '{group}'"` (is_edit=False) |
| **Edited Message** | `"{creator} edited '{description}' in '{group}'"` (is_edit=True) |

---

#### `check_member_access_to_flow_group(member, flow_group, transaction=None)`

Checks if a member has access to a FlowGroup, considering child transactions.

**Decision Logic:**

```python
def check_member_access_to_flow_group(member, flow_group, transaction=None):
    """
    Checks if a member has access to a FlowGroup.
    Considers child transactions.

    Args:
        member: FamilyMember instance
        flow_group: FlowGroup instance
        transaction: Transaction instance (optional, for special cases)

    Returns:
        bool: True if the member has access
    """
    from .models import FlowGroupAccess

    # ADMIN always has access
    if member.role == 'ADMIN':
        return True

    # PARENT checks multiple criteria
    if member.role == 'PARENT':
        # Owner of the FlowGroup
        if flow_group.owner == member.user:
            return True

        # Shared FlowGroup
        if flow_group.is_shared:
            return True

        # Kids group (PARENT always sees)
        if flow_group.is_kids_group:
            return True

        # Explicitly assigned member
        if flow_group.assigned_members.filter(id=member.id).exists():
            return True

        # Child transaction (PARENT always sees)
        if transaction and (transaction.is_child_expense or transaction.is_child_manual_income):
            return True

    # CHILD checks specific criteria
    if member.role == 'CHILD':
        # Kids group where they were assigned
        if flow_group.is_kids_group and flow_group.assigned_children.filter(id=member.id).exists():
            return True

        # Explicit access via FlowGroupAccess
        if FlowGroupAccess.objects.filter(member=member, flow_group=flow_group).exists():
            return True

    return False
```

**Access Matrix:**

| Member Role | Owner | Shared | Kids Group | Assigned Member | Child Transaction | Has Explicit Access |
|-------------|--------|---------|-------------|------------------|-------------------|---------------------|
| **ADMIN** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **PARENT** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **CHILD** | ❌ | ❌ | ✅ (if assigned) | ❌ | ❌ | ✅ |

---

#### `send_notification_email(member, notification)`

Sends an email notification if the user has enabled notifications for that type.

**Prerequisites Check:**

```python
def send_notification_email(member, notification):
    """
    Sends an email notification to a member if they have email notifications enabled
    for the given notification type.
    """
    user = member.user

    # Check if email system is configured
    if not (hasattr(settings, 'EMAIL_HOST') and settings.EMAIL_HOST):
        return False

    # Check if user has email
    if not user.email:
        return False

    # Check if user has email notifications enabled
    if not user.email_notifications_enabled:
        return False

    # Check if user has this specific notification type enabled
    email_field = NOTIFICATION_TYPE_TO_EMAIL_FIELD.get(notification.notification_type)
    if not email_field or not getattr(user, email_field, False):
        return False
```

**Type-to-Field Mapping:**

```python
NOTIFICATION_TYPE_TO_EMAIL_FIELD = {
    'OVERDUE': 'email_notify_overdue',
    'OVERBUDGET': 'email_notify_overbudget',
    'NEW_TRANSACTION': 'email_notify_new_transaction',
}

NOTIFICATION_TYPE_LABELS = {
    'OVERDUE': 'Overdue Transaction',
    'OVERBUDGET': 'Over Budget',
    'NEW_TRANSACTION': 'New Transaction',
}
```

**Email Format:**

```
Subject: SweetMoney - Overdue Transaction

Transaction 'Rent' is 5 days overdue

View details: https://example.com/edit/flow-group/123?period=2025-01-01

--
SweetMoney
```

**Tracking:**

```python
notification.last_email_sent_at = timezone.now()
notification.save(update_fields=['last_email_sent_at'])
```

This prevents sending the same email multiple times for the same notification.

---

### 3. Context Processor

#### File: `finances/context_processors.py`

The context processor injects notification data into **all templates** globally.

```python
def notifications_processor(request):
    """
    Context processor that provides unread notifications to all templates.
    This is called on every request, ensuring the count is always up-to-date.
    """
    if not request.user.is_authenticated:
        logger.debug("notifications_processor: User not authenticated")
        return {
            'unread_notifications_count': 0,
            'unread_notifications': []
        }

    # Find the current user's FamilyMember
    from .models import FamilyMember

    member = FamilyMember.objects.filter(user=request.user).first()
    if not member:
        logger.debug(f"notifications_processor: Member not found for user {request.user.username}")
        return {
            'unread_notifications_count': 0,
            'unread_notifications': []
        }

    logger.debug(f"notifications_processor: Loading notifications for {member.user.username} (ID: {member.id})")

    # Find unacknowledged notifications
    unread = Notification.objects.filter(
        member=member,
        is_acknowledged=False
    ).select_related('transaction', 'flow_group').order_by('-created_at')[:99]

    count = unread.count()
    logger.debug(f"notifications_processor: User {request.user.username} has {count} unread notifications")

    return {
        'unread_notifications_count': min(count, 99),
        'unread_notifications': list(unread)
    }
```

**Available Template Variables:**

| Variable | Type | Description |
|-----------|------|-------------|
| `unread_notifications_count` | int | Number of unread notifications (capped at 99) |
| `unread_notifications` | list | List of Notification objects (pre-fetched with `select_related`) |

---

### 4. API Views

#### File: `finances/views/views_notifications.py`

Contains AJAX endpoints for the notification system.

---

#### `GET /api/notifications/`

Returns the current user's unread notifications.

**Implementation:**

```python
@login_required
@require_http_methods(["GET"])
def get_notifications_ajax(request):
    """
    Returns unacknowledged user notifications in JSON format.
    """
    debug_enabled = getattr(settings, 'DEBUG', False)

    try:
        member = FamilyMember.objects.filter(user=request.user).first()
        if not member:
            return JsonResponse({'success': False, 'error': _('Member not found')}, status=404)

        # NOTE: Notification creation is commented out - periodic checks instead
        # new_notifs = check_and_create_notifications(member.family, member)

        # Find unacknowledged notifications - NO TYPE FILTER
        notifications = Notification.objects.filter(
            member=member,
            is_acknowledged=False
        ).select_related('transaction', 'flow_group').order_by('-created_at')[:99]

        notifications_data = []
        for notif in notifications:
            notifications_data.append({
                'id': notif.id,
                'type': notif.notification_type,
                'message': notif.message,
                'target_url': notif.target_url,
                'created_at': notif.created_at.strftime('%Y-%m-%d %H:%M'),
            })

        return JsonResponse({
            'success': True,
            'count': len(notifications_data),
            'notifications': notifications_data
        })

    except Exception as e:
        if debug_enabled:
            print(f"[ERROR NOTIF API] Exception: {e}")
            import traceback
            traceback.print_exc()
        return JsonResponse({'success': False, 'error': str(e)}, status=500)
```

**Response Format:**

```json
{
    "success": true,
    "count": 3,
    "notifications": [
        {
            "id": 123,
            "type": "OVERDUE",
            "message": "Transaction 'Rent' is 5 days overdue",
            "target_url": "/edit/flow-group/45?period=2025-01-01",
            "created_at": "2025-01-15 14:30"
        },
        {
            "id": 124,
            "type": "OVERBUDGET",
            "message": "'Groceries' is over budget by 50.00",
            "target_url": "/edit/flow-group/12?period=2025-01-01",
            "created_at": "2025-01-15 12:00"
        },
        {
            "id": 125,
            "type": "NEW_TRANSACTION",
            "message": "john added 'Lunch' in 'Daily Expenses'",
            "target_url": "/edit/flow-group/78?period=2025-01-01",
            "created_at": "2025-01-15 10:15"
        }
    ]
}
```

---

#### `POST /api/notifications/acknowledge/`

Marks a specific notification as acknowledged.

**Implementation:**

```python
@login_required
@require_http_methods(["POST"])
def acknowledge_notification_ajax(request):
    """
    Mark a notification as acknowledged.
    """
    debug_enabled = getattr(settings, 'DEBUG', False)

    if debug_enabled:
        print(f"[DEBUG NOTIF ACK] acknowledge_notification_ajax called")

    try:
        notification_id = request.POST.get('notification_id')

        if not notification_id:
            return JsonResponse({'success': False, 'error': _('Notification ID required')}, status=400)

        member = FamilyMember.objects.filter(user=request.user).first()
        if not member:
            return JsonResponse({'success': False, 'error': _('Member not found')}, status=404)

        notification = Notification.objects.filter(
            id=notification_id,
            member=member
        ).first()

        if not notification:
            return JsonResponse({'success': False, 'error': _('Notification not found')}, status=404)

        notification.acknowledge()

        # Return updated count
        remaining_count = Notification.objects.filter(
            member=member,
            is_acknowledged=False
        ).count()

        return JsonResponse({
            'success': True,
            'remaining_count': min(remaining_count, 99)
        })

    except Exception as e:
        # Error handling with traceback logging
        return JsonResponse({'success': False, 'error': str(e)}, status=500)
```

**Request:**

```
POST /api/notifications/acknowledge/
Content-Type: application/x-www-form-urlencoded
X-CSRFToken: <csrftoken>

notification_id=123
```

**Response:**

```json
{
    "success": true,
    "remaining_count": 2
}
```

---

#### `POST /api/notifications/acknowledge-all/`

Marks all user notifications as acknowledged.

**Implementation:**

```python
@login_required
@require_http_methods(["POST"])
def acknowledge_all_notifications_ajax(request):
    """
    Marks all user notifications as acknowledged.
    """
    member = FamilyMember.objects.filter(user=request.user).first()
    if not member:
        return JsonResponse({'success': False, 'error': _('Member not found')}, status=404)

    # Update all unacknowledged notifications
    updated_count = Notification.objects.filter(
        member=member,
        is_acknowledged=False
    ).update(
        is_acknowledged=True,
        acknowledged_at=timezone.now()
    )

    return JsonResponse({
        'success': True,
        'acknowledged_count': updated_count,
        'remaining_count': 0
    })
```

**Response:**

```json
{
    "success": true,
    "acknowledged_count": 5,
    "remaining_count": 0
}
```

---

## Frontend Components

### 1. User Interface

#### Template: `finances/templates/finances/base.html`

**HTML Structure:**

```html
<!-- Notification Bell Button -->
<button id="notification-bell"
        class="relative text-gray-600 dark:text-gray-400 hover:text-primary transition-colors">
    <span class="material-symbols-outlined">notifications</span>

    <!-- Badge Counter -->
    {% if unread_notifications_count > 0 %}
    <span id="notification-badge"
          class="absolute -top-1 -right-1 bg-yellow-500 text-white text-xs font-bold rounded-full h-5 w-5 flex items-center justify-center">
        {{ unread_notifications_count }}
    </span>
    {% else %}
    <span id="notification-badge"
          class="hidden absolute -top-1 -right-1 bg-yellow-500 text-white text-xs font-bold rounded-full h-5 w-5 flex items-center justify-center">
        0
    </span>
    {% endif %}
</button>

<!-- Notification Dropdown -->
<div id="notification-dropdown"
     class="hidden absolute right-0 mt-2 w-96 bg-white dark:bg-gray-800 rounded-lg shadow-xl border border-gray-200 dark:border-gray-600 max-h-96 overflow-hidden z-50">
    <!-- Header with "Mark all as read" button -->
    <div class="p-4 border-b border-gray-200 dark:border-gray-700 flex items-center justify-between">
        <h3 class="font-semibold text-gray-900 dark:text-white">{% trans "Notifications" %}</h3>
        <button id="acknowledge-all-btn"
                class="text-xs text-primary hover:text-primary/80 font-medium">
            {% trans "Mark all as read" %}
        </button>
    </div>

    <!-- Notification List (populated via AJAX) -->
    <div id="notification-list" class="overflow-y-auto max-h-80">
    </div>
</div>
```

**Icons and Colors by Type:**

| Type | Material Symbol | Color Class | Hex Color |
|------|------------------|---------------|-------------|
| OVERDUE | `schedule` | `text-red-500` | #ef4444 |
| OVERBUDGET | `warning` | `text-orange-500` | #f97316 |
| NEW_TRANSACTION | `receipt` | `text-blue-500` | #3b82f6 |

**Current Item Structure (JavaScript Generated):**

The notification items are dynamically generated by [notifications.js](finances/static/finances/js/notifications.js) with this structure:

```html
<div class="notification-item relative" data-notification-id="..." data-target-url="...">
    <div class="notification-wrapper relative">
        <!-- Notification Content (clickable on mobile) -->
        <div class="notification-content block px-4 py-3 cursor-pointer">
            <span class="material-symbols-outlined {colorClass}">{icon}</span>
            <div class="flex-1 min-w-0">
                <p class="text-sm">{message}</p>
                <p class="text-xs">{created_at}</p>
            </div>
        </div>

        <!-- Desktop Actions Overlay (hidden until hover) -->
        <div class="notification-actions hidden absolute inset-0 backdrop-blur-sm">
            <button class="notification-acknowledge-pointer">Acknowledge</button>
            <button class="notification-view-pointer">View Item</button>
        </div>
    </div>
</div>
```

**Key Classes:**

| Class | Purpose |
|--------|---------|
| `.notification-item` | Container for each notification |
| `.notification-wrapper` | Relative wrapper for positioning |
| `.notification-content` | Visible content (icon, message, date) |
| `.notification-actions` | Hidden overlay with action buttons |
| `.notification-acknowledge-pointer` | Marks as read only |
| `.notification-view-pointer` | Marks as read and navigates |

---

### 2. Notification JavaScript

#### File: `staticfiles/finances/js/notifications.js`

**Desktop Interactions:**

| Interaction | Behavior |
|-------------|----------|
| **Hover over notification** | Translucent overlay appears (`bg-white/60 dark:bg-gray-800/60 backdrop-blur-sm`) with two action buttons |
| **"Acknowledge" button** | Marks notification as read, removes from list with fade-out animation |
| **"View Item" button** | Marks as read and navigates to target URL |
| **Badge click** | Opens dropdown with all notifications |

**Mobile Interactions:**

| Interaction | Behavior |
|-------------|----------|
| **Tap on content** | Marks as read and navigates to target URL (NOT swipe-away like old version) |
| **Swipe left/right** | Marks as read with swipe animation (still functional) |
| **"Mark all as read" button** | Acknowledges all notifications at once |

**Key Functions:**

```javascript
// Render notifications with desktop/mobile support
renderNotifications(notifications)
// Creates HTML structure with:
// - .notification-item (container)
// - .notification-content (message, icon, date)
// - .notification-actions (hidden overlay with buttons)

// Desktop hover handlers
handleNotificationHover(event)  // Show action buttons
handleNotificationLeave(event)  // Hide action buttons

// Mobile swipe handlers
setupSwipeHandlers(item)  // Touch event listeners for swipe gesture

// Action handlers
handleAcknowledgeClick(event)  // Desktop acknowledge button
handleViewClick(event)  // Desktop view button
handleContentClick(event)  // Mobile tap to navigate

// Acknowledge without navigation
acknowledgeNotificationOnly(notificationId)  // Remove from UI, update badge

// Acknowledge and navigate
acknowledgeAndNavigate(notificationId, targetUrl)  // Full flow
```

**Mobile Swipe Detection:**

```javascript
// Swipe detection algorithm
touchstart: Record startX, startY, startTime
touchmove: Calculate deltaX, deltaY (prevent vertical scroll if horizontal swipe)
touchend: Validate swipe (min 50px, max 500ms, max 50px vertical)

// Valid swipe → acknowledge with animation
item.style.transform = 'translateX(100%)';  // Swipe away effect
item.style.opacity = '0';
```

**Responsiveness:**

| Screen Size | Behavior |
|-------------|----------|
| Desktop (> 768px) | Hover shows buttons, swipe disabled |
| Mobile (≤ 768px) | Swipe enabled, tap to navigate |

---

#### `loadNotifications()`

Fetches notifications from the API.

```javascript
function loadNotifications() {
    fetch('/api/notifications/')
        .then(response => {
            if (!response.ok) {
                throw new Error(`HTTP error! status: ${response.status}`);
            }
            return response.json();
        })
        .then(data => {
            if (data.success) {
                renderNotifications(data.notifications);
                updateBadge(data.count);
            } else {
                console.error('[NOTIF JS] API returned success=false:', data.error);
                notificationList.innerHTML = '<div class="px-4 py-3 text-sm text-red-600 dark:text-red-400">Error: ' + data.error + '</div>';
            }
        })
        .catch(error => {
            console.error('[NOTIF JS] Error loading notifications:', error);
            notificationList.innerHTML = '<div class="px-4 py-3 text-sm text-red-600 dark:text-red-400">Error loading notifications: ' + error.message + '</div>';
        });
}
```

---

#### `renderNotifications(notifications)`

Renders the notification list in the dropdown.

```javascript
function renderNotifications(notifications) {
    if (notifications.length === 0) {
        notificationList.innerHTML = '<div class="px-4 py-3 text-sm text-gray-500 dark:text-gray-400 text-center">No notifications</div>';
        return;
    }

    let html = '';
    notifications.forEach(notif => {
        const iconClass = getNotificationIcon(notif.type);
        const colorClass = getNotificationColor(notif.type);

        html += `
            <div class="notification-item border-b border-gray-100 dark:border-gray-700" data-notification-id="${notif.id}" data-target-url="${escapeHtml(notif.target_url)}">
                <a href="${escapeHtml(notif.target_url)}"
                   class="notification-link block px-4 py-3 hover:bg-gray-50 dark:hover:bg-gray-700 transition-colors">
                    <div class="flex items-start">
                        <span class="material-symbols-outlined ${colorClass} mr-3 mt-0.5 flex-shrink-0">${iconClass}</span>
                        <div class="flex-1 min-w-0">
                            <p class="text-sm text-gray-800 dark:text-gray-200">${escapeHtml(notif.message)}</p>
                            <p class="text-xs text-gray-500 dark:text-gray-400 mt-1">${notif.created_at}</p>
                        </div>
                    </div>
                </a>
            </div>
        `;
    });

    notificationList.innerHTML = html;

    // Add event delegation for notification clicks
    attachNotificationClickHandlers();
}
```

**Security Note:** Uses `escapeHtml()` and `textContent` instead of `innerHTML` to prevent XSS.

---

#### `acknowledgeAndNavigate(notificationId, targetUrl)`

Marks notification as read and navigates to target URL.

```javascript
function acknowledgeAndNavigate(notificationId, targetUrl) {
    const formData = new FormData();
    formData.append('notification_id', notificationId);

    fetch('/api/notifications/acknowledge/', {
        method: 'POST',
        headers: {
            'X-CSRFToken': csrftoken
        },
        body: formData
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            // Remove notification from list
            const notifElement = document.querySelector(`.notification-item[data-notification-id="${notificationId}"]`);
            if (notifElement) {
                notifElement.remove();
            }

            // Update badge
            updateBadge(data.remaining_count);

            // Check if list is now empty
            const remainingItems = document.querySelectorAll('.notification-item');
            if (remainingItems.length === 0) {
                notificationList.innerHTML = '<div class="px-4 py-3 text-sm text-gray-500 dark:text-gray-400 text-center">No notifications</div>';
            }

            // Navigate to target URL
            window.location.href = targetUrl;
        }
    })
    .catch(error => {
        console.error('[NOTIF JS] Error acknowledging notification:', error);
        // Navigate anyway on error
        window.location.href = targetUrl;
    });
}
```

---

#### `updateBadge(count)`

Updates the notification badge counter.

```javascript
function updateBadge(count) {
    if (count > 0) {
        notificationBadge.textContent = count > 99 ? '99+' : count;
        notificationBadge.classList.remove('hidden');
    } else {
        notificationBadge.classList.add('hidden');
    }
}
```

---

#### `handleWebSocketNotification(event)`

Handles WebSocket notification messages with badge update and dropdown reload.

**Implementation (v20260216-002+):**

```javascript
function handleWebSocketNotification(event) {
    console.log('[NOTIF JS] ========================================');
    console.log('[NOTIF JS] handleWebSocketNotification called!', event);
    console.log('[NOTIF JS] Event detail:', event?.detail);
    console.log('[NOTIF JS] ========================================');

    // Extract notification type from WebSocket event
    // Event structure: { detail: { type: 'created'|'removed', data: {...} } }
    const eventType = event?.detail?.type;

    if (eventType === 'created') {
        // New notification - increment badge
        const currentCount = parseInt(notificationBadge.textContent) || 0;
        console.log('[NOTIF JS] Incrementing badge from', currentCount, 'to', currentCount + 1);
        updateBadge(currentCount + 1);
    } else if (eventType === 'removed') {
        // Notification removed - decrement badge
        const currentCount = parseInt(notificationBadge.textContent) || 0;
        console.log('[NOTIF JS] Decrementing badge from', currentCount, 'to', Math.max(0, currentCount - 1));
        updateBadge(Math.max(0, currentCount - 1));
    }

    // If dropdown is open, reload notifications list to show changes
    // Uses a flag to prevent multiple concurrent requests
    if (isDropdownOpen && !window.isLoadingNotifications) {
        console.log('[NOTIF JS] Dropdown is open, reloading notifications list...');
        window.isLoadingNotifications = true;
        loadNotifications().finally(() => {
            window.isLoadingNotifications = false;
            console.log('[NOTIF JS] Notifications list reloaded');
        });
    }
}
```

**Key Changes in v20260216-002:**

| Feature | Before | After |
|---------|--------|-------|
| **Event Listener Registration** | Inside `init()` after DOMContentLoaded | Registered IMMEDIATELY when script loads |
| **Parameter** | `data` (assumed structure) | `event` (proper CustomEvent) |
| **Debugging** | Minimal | Comprehensive logging with separators |
| **Concurrency Protection** | None | `window.isLoadingNotifications` flag |
| **Badge Update** | Indirect via `updateBadgeOnly()` | Direct increment/decrement |

**Event Listener Registration (Critical Fix):**

```javascript
// CRITICAL: Register event listener IMMEDIATELY (before DOMContentLoaded)
// This ensures we catch ALL WebSocket events, including those that arrive
// before the page is fully loaded or before init() runs
console.log('[NOTIF JS] Registering realtime:notification event listener IMMEDIATELY');
document.addEventListener('realtime:notification', handleWebSocketNotification, { passive: true });
console.log('[NOTIF JS] Event listener registered successfully');
```

**Why This Matters:**

The event listener MUST be registered before the WebSocket connects and starts receiving events. If registered inside `init()` (after DOMContentLoaded), any WebSocket events that arrive during page load will be lost, causing:
- Badge count not updating
- Notifications not appearing in dropdown
- Infinite `/api/notifications/` polling loop

**Debug Logs:**

When working correctly, you should see:

```javascript
[NOTIF JS] Registering realtime:notification event listener IMMEDIATELY
[NOTIF JS] Event listener registered successfully
...
[WebSocket] Notification created: {...}
[NOTIF JS] ========================================
[NOTIF JS] handleWebSocketNotification called! [CustomEvent]
[NOTIF JS] Event detail: {type: 'created', data: {...}}
[NOTIF JS] ========================================
[NOTIF JS] Event type: created
[NOTIF JS] Incrementing badge from 1 to 2
[NOTIF JS] ========================================
```

---

### 3. WebSocket Manager

#### File: `staticfiles/finances/js/websocket_manager.js`

**Class Structure:**

```javascript
class WebSocketManager {
    constructor() {
        this.socket = null;
        this.reconnectAttempts = 0;
        this.maxReconnectAttempts = 10;
        this.reconnectDelay = 1000; // Start with 1 second
        this.maxReconnectDelay = 30000; // Max 30 seconds
        this.messageHandlers = {};
        this.connectionStatusCallbacks = [];
        this.isIntentionallyClosed = false;
        this.pingInterval = null;
    }
}
```

**Connection URLs:**

```javascript
// Always same origin (host + port the page was served from).
// Daphne serves HTTP and WebSocket on a single port in dev and prod;
// a different origin would violate CSP connect-src 'self'.
ws://<page-host>:<page-port>/ws/updates/   (dev, e.g. ws://localhost:10000/ws/updates/)
wss://example.com/ws/updates/              (prod)
```

**Reconnection Strategy (Exponential Backoff):**

```javascript
scheduleReconnect() {
    if (this.reconnectAttempts >= this.maxReconnectAttempts) {
        console.error('[WebSocket] Max reconnection attempts reached');
        this.notifyConnectionStatus('failed');
        return;
    }

    this.reconnectAttempts++;
    const delay = Math.min(
        this.reconnectDelay * Math.pow(2, this.reconnectAttempts - 1),
        this.maxReconnectDelay
    );

    console.log(`[WebSocket] Reconnecting in ${delay}ms (attempt ${this.reconnectAttempts}/${this.maxReconnectAttempts})`);

    setTimeout(() => {
        this.connect();
    }, delay);
}
```

**Delays:**

| Attempt | Delay |
|---------|-------|
| 1 | 1s |
| 2 | 2s |
| 3 | 4s |
| 4 | 8s |
| 5 | 16s |
| 6+ | 30s (capped) |

---

### 4. Real-time UI Handlers

#### File: `staticfiles/finances/js/realtime_ui.js`

**Notification Handler:**

```javascript
window.RealtimeUI.handleNotification = function(data) {
    console.log('[RealtimeUI] Notification received:', data);

    // Trigger custom event for notification system to handle
    triggerCustomEvent('realtime:notification', data);
};
```

**Event Flow:**

```
WebSocket Message
    │
    ▼
websocket_manager.routeMessage()
    │
    ▼
handlers['notification_created'](data)
    │
    ▼
RealtimeUI.handleNotification(data)
    │
    ▼
triggerCustomEvent('realtime:notification', data)
    │
    ▼
notifications.js event listener
    │
    ▼
handleWebSocketNotification(data)
    │
    ├─▶ updateBadgeOnly()
    └─▶ if (dropdownOpen) loadNotifications()
```

---

## Notification Types

### 1. OVERDUE (Overdue Transaction)

**Trigger Condition:**
```python
transaction.realized == False AND transaction.date < today
```

**Recipients:** ALL family members (not access-filtered)

**Message Examples:**

```
Transaction 'Rent' is 1 day overdue
Transaction 'Salary' is 5 days overdue
```

**Target URL:**
```
/edit/flow-group/{group_id}?period={period_start_date}
```

**Auto-Removal Condition:**
```python
transaction.realized == True OR transaction.date >= today OR transaction.deleted
```

**Behavior:**
- Uses `get_or_create()` to prevent duplicate notifications for the same transaction
- Removes ALL notifications (acknowledged or not) when transaction is no longer overdue
- If transaction becomes overdue again (e.g., date updated), a NEW notification is created
- Each overdue cycle creates a new notification with a new ID

**Example Scenario:**
1. Transaction becomes overdue → Notification created (ID: 123)
2. User acknowledges notification → Marked as read
3. Transaction is paid (`realized=True`) → Notification deleted
4. Date is changed, transaction becomes overdue again → NEW notification created (ID: 456)

---

### 2. OVERDUE_WARNING (Upcoming Due Date)

**Trigger Condition:**
```python
member.email_notify_overdue_days_before > 0
AND
transaction.realized == False
AND
transaction.date == today + member.email_notify_overdue_days_before
```

**Recipients:** ALL family members (not access-filtered)

**Message Examples:**

```
Transaction 'Rent' is due in 3 days
Transaction 'Credit Card' is due in 1 day
```

**Target URL:**
```
/edit/flow-group/{group_id}?period={period_start_date}
```

**Auto-Removal Condition:**
```python
transaction.realized == True OR transaction.date >= today OR transaction.deleted
```

**Behavior:**
- Uses `get_or_create()` to prevent duplicate notifications for same transaction
- Only created if user has configured `email_notify_overdue_days_before` preference (> 0)
- Default value is 0 (disabled), maintaining backward compatibility
- Each family member can have different "days before" preferences
- When the transaction becomes truly overdue, OVERDUE_WARNING is replaced by OVERDUE notification
- Each warning cycle creates a new notification with a new ID

**Example Scenario:**
1. User sets preference to 3 days before due date
2. Transaction is due in 3 days → OVERDUE_WARNING notification created (ID: 123)
3. User acknowledges notification → Marked as read
4. Transaction is paid (`realized=True`) → Notification deleted
5. Date is changed, transaction is again 3 days away → NEW notification created (ID: 456)

**Configuration:**
- Per-family preference in `FamilyMember.email_notify_overdue_days_before`
- Default: 0 (no warning, only overdue notifications)
- Recommended: 3-7 days before due date

---

### 3. OVERBUDGET (Budget Exceeded)

**Trigger Condition:**
```python
flow_group.group_type IN ['EXPENSE_MAIN', 'EXPENSE_SECONDARY']
AND
realized_total > budgeted_amount
```

**Recipients:** ALL family members (not access-filtered)

**Message Example:**
```
'Groceries' is over budget by 50.00
```

**Target URL:**
```
/edit/flow-group/{group_id}?period={period_start_date}
```

**Auto-Removal Condition:**
```python
realized_total <= budgeted_amount
```

**Behavior:**
- Uses `get_or_create()` to prevent duplicate notifications for the same FlowGroup
- Creates only ONE notification per FlowGroup (regardless of how many items are over budget)
- Removes ALL notifications (acknowledged or not) when budget returns to normal
- If FlowGroup becomes overbudget again, a NEW notification is created

**Example Scenario:**
1. FlowGroup exceeds budget → Notification created (ID: 789)
2. User acknowledges notification → Marked as read
3. Budget is resolved (expenses removed/realized) → Notification deleted
4. Days later, new expense makes FlowGroup overbudget again → NEW notification created (ID: 999)

---

### 4. NEW_TRANSACTION (New/Edited Transaction)

**Trigger Condition:**
- Transaction created
- Transaction edited

**Recipients:** Members with access to FlowGroup (excluding creator/editor)

**Message Example:**
```
john added 'Lunch' in 'Daily Expenses'
```

**Duplicate Prevention:**
- Removes old `NEW_TRANSACTION` notifications for same transaction before creating new one
- Prevents spam when transaction is edited multiple times

---

## Notification Creation Triggers

### When Are Notifications Created?

The SweetMoney notification system creates notifications at two key moments:

#### 1. Immediate Creation (Real-time)

Notifications are created immediately when a user performs an action that changes the state:

| Action | Trigger Location | Notifications Created |
|--------|------------------|---------------------|
| **Create new transaction** | `views_ajax.py:save_flow_item_ajax()` | NEW_TRANSACTION, OVERDUE, OVERBUDGET |
| **Edit transaction (date/amount)** | `views_ajax.py:save_flow_item_ajax()` | NEW_TRANSACTION, OVERDUE, OVERBUDGET |
| **Mark as realized/unrealized** | `views_ajax.py:toggle_transaction_fixed_ajax()` | OVERDUE |
| **Delete transaction** | `views_ajax.py:delete_flow_item_ajax()` | OVERDUE (removed), OVERBUDGET (rechecked) |

**Code Example:**

```python
# From views_ajax.py - save_flow_item_ajax (lines 220-241)
# NEW_TRANSACTION notification
create_new_transaction_notification(
    transaction=transaction,
    exclude_member=current_member
)

# OVERDUE notification - check if this transaction is now overdue
from ..utils.notifications_utils import create_overdue_notifications
create_overdue_notifications(
    family=transaction.flow_group.family,
    member=current_member
)

# OVERBUDGET notification - check if this pushed the FlowGroup over budget
from ..utils.notifications_utils import create_overbudget_notifications
create_overbudget_notifications(
    family=transaction.flow_group.family,
    member=current_member
)
```

#### 2. Scheduled Creation (Daily)

A background scheduler runs daily at midnight to ensure notifications exist even if no user has accessed the system recently:

| Scheduler | Trigger | Purpose |
|-----------|---------|---------|
| **notification_scheduler.py** | Daily at 00:00 | Creates overdue and overbudget notifications for all family members, re-sends email reminders |

**Code Example:**

```python
# From notification_scheduler.py (lines 67-86)
# Part 2: CREATE NEW overdue and overbudget notifications for ALL family members
# This runs daily to ensure notifications are created even if users don't access the system
all_families = Family.objects.all()

for family in all_families:
    all_members = family.members.all()
    for member in all_members:
        # Create overdue notifications for ALL members
        create_overdue_notifications(family, member)

        # Create overbudget notifications for ALL members
        create_overbudget_notifications(family, member)
```

### Removed: AJAX Endpoint Notification Creation

**Prior to v1.6.1**, notifications were also created when the user opened the notifications dropdown (via AJAX endpoint). This was removed for better UX:

```python
# BEFORE v1.6.1 - This was in get_notifications_ajax()
# Line 28-29: check_and_create_notifications(member.family, member)

# AFTER v1.6.1 - Now commented out
# Notifications are created immediately when actions occur, not on-demand
```

**Why the change?**
- **Better UX**: Users see notifications immediately after making changes, not after page refresh
- **More responsive**: WebSocket broadcasts ensure all connected family members see updates instantly
- **Reduced overhead**: No need to check all notifications every time dropdown opens

### Notification Flow Diagram

```
User Action
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│ views_ajax.py (Immediate Creation)                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ save_flow_item_ajax()                                │  │
│ │   ├─ create_new_transaction_notification()           │  │
│ │   ├─ create_overdue_notifications()                  │  │
│ │   └─ create_overbudget_notifications()               │  │
│ └────────────────────────────────────────────────────────┘  │
│                                                             │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ toggle_transaction_fixed_ajax()                      │  │
│ │   └─ create_overdue_notifications()                  │  │
│ └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
    │
    ├─────────────┬──────────────┐
    ▼             ▼              ▼
Database      WebSocket      Email (optional)
Records       Broadcast       Send
                │
                ▼
         All Connected
         Family Members
         See Update
         Instantly


Midnight (Daily)
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│ notification_scheduler.py                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ For each family:                                     │  │
│ │   For each member:                                   │  │
│ │     ├─ create_overdue_notifications()                  │  │
│ │     ├─ create_overbudget_notifications()               │  │
│ │     └─ resend_email_for_pending_overdue()             │  │
│ └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## Complete Data Flow

### Step-by-Step: Notification Creation to Display

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. EVENT TRIGGER                                                      │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│ Example: User creates new transaction                                    │
│                                                                        │
│  create_transaction_view()                                              │
│  │                                                                    │
│  └─▶ Transaction.objects.create(...)                                     │
│                                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. NOTIFICATION CREATION                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  create_new_transaction_notification(transaction, exclude_member=creator)    │
│  │                                                                    │
│  ├─▶ Remove old notifications for same transaction                      │
│  ├─▶ Determine recipients (check_member_access_to_flow_group)             │
│  └─▶ For each member:                                               │
│      │                                                                │
│      ├─▶ Notification.objects.create(...)                                │
│      ├─▶ send_notification_email(member, notif)  # if enabled       │
│      └─▶ WebSocketBroadcaster.broadcast_to_family(...)                    │
│                                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. WEBSOCKET BROADCAST                                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  WebSocketBroadcaster.broadcast_to_family(                                │
│      family_id=family.id,                                               │
│      message_type='notification_created',                                  │
│      data={                                                             │
│          'notification_id': notif.id,                                    │
│          'type': notif.notification_type,                                  │
│          'message': notif.message,                                       │
│          'target_url': notif.target_url,                                   │
│          'created_at': notif.created_at.isoformat()                       │
│      },                                                                 │
│      actor_user=request.user                                              │
│  )                                                                    │
│                                                                        │
│  │                                                                    │
│  └─▶ Channel Layer (Redis/Memory)                                     │
│      │                                                                │
│      └─▶ Group 'family_{id}'                                         │
│                                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. BROWSER CLIENTS RECEIVE                                             │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  For each connected client:                                            │
│  │                                                                    │
│  └─▶ UpdateConsumer.send_update(event)                                 │
│      │                                                                │
│      └─▶ ws.send(JSON.stringify(message))  # To browser              │
│                                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 5. UI UPDATE                                                         │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  websocket_manager.js                                                   │
│  │                                                                    │
│  └─▶ onmessage(event)                                                │
│      │                                                                │
│      └─▶ routeMessage(data)                                           │
│          │                                                            │
│          └─▶ handlers['notification_created'](data)                      │
│              │                                                        │
│              └─▶ RealtimeUI.handleNotification(data)                       │
│                  │                                                    │
│                  └─▶ triggerCustomEvent('realtime:notification', data)     │
│                      │                                                │
│                      └─▶ notifications.js event listener                  │
│                          │                                            │
│                          └─▶ handleWebSocketNotification(data)           │
│                              │                                        │
│                              ├─▶ updateBadgeOnly()  # Fetch /api/        │
│                              └─▶ if (dropdownOpen) loadNotifications()      │
│                                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 6. USER ACTION                                                        │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  User clicks notification:                                             │
│  │                                                                    │
│  └─▶ acknowledgeAndNavigate(notificationId, targetUrl)                   │
│      │                                                                │
│      ├─▶ POST /api/notifications/acknowledge/                         │
│      │    { notification_id: 123 }                                      │
│      │                                                                │
│      ├─▶ notif.acknowledge()  # Backend                               │
│      │    is_acknowledged = True                                        │
│      │    acknowledged_at = timezone.now()                                │
│      │                                                                │
│      ├─▶ notifElement.remove()  # Remove from UI                         │
│      ├─▶ updateBadge(remaining_count)                                   │
│      └─▶ window.location.href = targetUrl  # Navigate                        │
│                                                                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## WebSocket Real-time Updates

### WebSocket Routing

#### File: `finances/routing.py`

```python
from django.urls import re_path
from . import consumers

websocket_urlpatterns = [
    re_path(r'ws/updates/$', consumers.UpdateConsumer.as_asgi()),
]
```

---

### WebSocket Consumer

#### File: `finances/consumers.py`

**Complete Implementation:**

```python
class UpdateConsumer(AsyncWebsocketConsumer):
    """
    Async WebSocket consumer for real-time family updates.

    Features:
    - Async for high concurrency support
    - Family-based channel groups for isolation
    - Authentication required
    - Automatic reconnection support
    - Rate limiting
    """

    async def connect(self):
        """Handle new WebSocket connection"""
        # Check for restore lock file before doing anything
        from pathlib import Path

        restore_lock_file = Path(settings.BASE_DIR) / '.restore_lock'
        if restore_lock_file.exists():
            await self.close()
            return

        self.user = self.scope["user"]

        # Reject unauthenticated users
        if not self.user.is_authenticated:
            await self.close()
            return

        # Rate limiting check
        allowed, retry_after = WebSocketRateLimiter.check_connection_rate(self.user.id)
        if not allowed:
            await self.close(code=4029)
            return

        # Get family ID using async wrapper
        try:
            family_id = await self.get_family_id_for_user()
        except Exception as e:
            await self.close()
            return

        if not family_id:
            await self.close()
            return

        self.family_id = family_id
        self.family_group_name = f'family_{family_id}'

        # Add to family-specific group
        await self.channel_layer.group_add(
            self.family_group_name,
            self.channel_name
        )

        # Accept connection
        await self.accept()

        # Register connection for monitoring
        WebSocketConnectionMonitor.register_connection(self.user.id, self.channel_name)

    async def disconnect(self, close_code):
        """Handle WebSocket disconnection"""
        if hasattr(self, 'family_group_name'):
            await self.channel_layer.group_discard(
                self.family_group_name,
                self.channel_name
            )

            WebSocketConnectionMonitor.unregister_connection(self.user.id, self.channel_name)

    async def receive(self, text_data):
        """Handle messages from WebSocket (client -> server)"""
        try:
            data = json.loads(text_data)
            message_type = data.get('type')

            if message_type == 'ping':
                WebSocketConnectionMonitor.update_heartbeat(self.user.id, self.channel_name)

                # Respond to pong for connection health check
                await self.send(text_data=json.dumps({
                    'type': 'pong',
                    'timestamp': data.get('timestamp')
                }))
        except json.JSONDecodeError:
            pass  # Ignore malformed messages

    async def send_update(self, event):
        """Handler called when group receives a message"""
        message = event['message']
        await self.send(text_data=json.dumps(message))

    @database_sync_to_async
    def get_family_id_for_user(self):
        """Get family ID for current user (async wrapper)"""
        from .models import FamilyMember

        family_member = FamilyMember.objects.select_related('family').filter(
            user=self.user
        ).first()

        if family_member:
            return family_member.family.id
        return None
```

**Connection Events:**

| Event | Description |
|--------|-------------|
| `connect` | New connection established (authenticated users only) |
| `disconnect` | Connection closed (removes from group) |
| `receive` | Message received from client (ping/pong) |
| `send_update` | Broadcast received from channel layer |

**Security Features:**

The UpdateConsumer includes several security features not present in basic WebSocket implementations:

| Feature | Description | Implementation |
|----------|-------------|----------------|
| **Restore Lock Check** | Rejects connections during database restore operations | `Path(settings.BASE_DIR) / '.restore_lock'` |
| **Authentication Required** | Rejects unauthenticated users immediately | `if not self.user.is_authenticated: await self.close()` |
| **Rate Limiting** | Prevents connection spam abuse | `WebSocketRateLimiter.check_connection_rate(user_id)` |
| **Security Logging** | Logs all connection attempts, rejections, disconnections | `SecurityLogger.log_connection_attempt()`, `log_connection_rejected()`, `log_disconnection()` |
| **Ping/Pong Heartbeat** | Client sends ping every 30s, server responds with pong | Message type `'ping'` → `'pong'` response |
| **Connection Monitoring** | Tracks all active connections for health monitoring | `WebSocketConnectionMonitor.register_connection()`, `unregister_connection()` |
| **Client IP Tracking** | Records IP address for security audit | `self.scope['client'][0]` |

**Rate Limiting Details:**

When rate limit is exceeded:
- Connection is closed with custom code `4029`
- Event is logged as `'rate_limit_exceeded'`
- Client must wait `retry_after` seconds before reconnecting

**Ping/Pong Flow:**

```javascript
// Client sends every 30 seconds
{ type: 'ping', timestamp: Date.now() }

// Server responds immediately
{ type: 'pong', timestamp: <original-timestamp> }
```

This ensures:
- Detection of stale connections
- Connection health monitoring
- Automatic reconnection trigger on timeout

**Family Groups:**

```
family_1  → All connected users from family ID 1
family_2  → All connected users from family ID 2
family_42 → All connected users from family ID 42
```

---

### WebSocket Broadcasting

#### File: `finances/websocket_utils.py`

**Main Broadcaster Class:**

```python
class WebSocketBroadcaster:
    """Helper class for broadcasting messages to WebSocket clients"""

    @staticmethod
    def broadcast_to_family(family_id, message_type, data, actor_user=None):
        """
        Broadcast a message to all members of a family.

        Args:
            family_id: ID of family to broadcast to
            message_type: Type of message (e.g., 'transaction_created')
            data: Dictionary with message data
            actor_user: User who triggered action (optional)
        """
        channel_layer = get_channel_layer()

        if not channel_layer:
            # Channel layer not configured (dev mode without Redis)
            return

        group_name = f'family_{family_id}'

        message = {
            'type': message_type,
            'timestamp': datetime.now().isoformat(),
            'data': data
        }

        if actor_user:
            message['actor'] = {
                'id': actor_user.id,
                'username': actor_user.username
            }

        # Convert Decimal to float for JSON serialization
        message = json.loads(
            json.dumps(message, default=str)
        )

        # SECURITY: Sanitize all user-generated content to prevent XSS
        message = sanitize_broadcast_data(message)

        try:
            async_to_sync(channel_layer.group_send)(
                group_name,
                {
                    'type': 'send_update',  # Calls send_update() in consumer
                    'message': message
                }
            )
        except Exception as e:
            # Log error but don't crash request
            logger.error(f"[WebSocket] Broadcast error: {e}")
```

**Message Types:**

| Type | Data Payload |
|------|---------------|
| `notification_created` | `{notification_id, type, message, target_url, created_at}` |
| `notification_removed` | `{notification_id, type, flow_group_id}` |
| `notification` | `{title, message, level}` - Generic notification broadcast |
| `transaction_created` | Transaction object with id, description, amount, date, flow_group, member |
| `transaction_updated` | Transaction object with updated fields |
| `transaction_deleted` | `{id, is_income, is_investment}` |
| `flowgroup_updated` | FlowGroup object with id, name, budgeted_amount, totals |
| `bank_balance_updated` | BankBalance object |
| `configuration_updated` | `{base_currency, period_type, starting_day, base_date, bank_reconciliation_tolerance}` |
| `member_added` | New family member |
| `member_updated` | Updated family member |
| `member_removed` | Removed family member |

**Broadcast Methods:**

| Method | Purpose |
|---------|---------|
| `broadcast_to_family()` | Main broadcast method for all family messages |
| `broadcast_notification()` | Generic notification with title, message, level |
| `broadcast_transaction_created()` | Transaction creation event |
| `broadcast_transaction_updated()` | Transaction update event |
| `broadcast_transaction_deleted()` | Transaction deletion event |
| `broadcast_flowgroup_updated()` | FlowGroup update event |
| `broadcast_bank_balance_updated()` | Bank balance update event |
| `broadcast_configuration_updated()` | Family configuration change event |
| `broadcast_member_added()` | New member event |
| `broadcast_member_updated()` | Member update event |
| `broadcast_member_removed()` | Member removal event |

---

## Security

### 1. Data Sanitization (XSS Prevention)

#### File: `finances/websocket_sanitizer.py`

**Complete Implementation:**

```python
"""
WebSocket Data Sanitization Module

Provides sanitization utilities for WebSocket broadcast data to prevent XSS attacks.
All user-generated content should be sanitized before broadcasting.
"""

import bleach
import logging

class WebSocketSanitizer:
    """
    Sanitizer for WebSocket broadcast data.

    Uses bleach library to strip ALL HTML tags from user-provided content.
    """

    # Allowed tags (NONE - we strip all HTML for maximum security)
    ALLOWED_TAGS = []

    # Allowed attributes (NONE)
    ALLOWED_ATTRIBUTES = {}

    # Allowed CSS properties (NONE)
    ALLOWED_STYLES = []

    @staticmethod
    def sanitize_string(value: str) -> str:
        """Sanitize a single string value."""
        if not isinstance(value, str):
            return value

        # Strip all HTML tags
        cleaned = bleach.clean(
            value,
            tags=WebSocketSanitizer.ALLOWED_TAGS,
            attributes=WebSocketSanitizer.ALLOWED_ATTRIBUTES,
            strip=True  # Remove tags completely instead of escaping
        )

        # Additional safety: ensure no script tags survived
        if '<script' in cleaned.lower() or 'javascript:' in cleaned.lower():
            logger.warning(f"[WS_SANITIZER] Potential XSS detected: {value[:100]}")
            SecurityLogger.log_xss_attempt(value, 'websocket_broadcast')
            cleaned = "[BLOCKED: Potential XSS]"

        return cleaned

    @staticmethod
    def sanitize_dict(data: dict) -> dict:
        """Recursively sanitize all string values in a dictionary."""
        sanitized = {}

        for key, value in data.items():
            if isinstance(value, str):
                sanitized[key] = WebSocketSanitizer.sanitize_string(value)
            elif isinstance(value, dict):
                sanitized[key] = WebSocketSanitizer.sanitize_dict(value)
            elif isinstance(value, list):
                sanitized[key] = WebSocketSanitizer.sanitize_list(value)
            else:
                # Numbers, booleans, None - pass through unchanged
                sanitized[key] = value

        return sanitized

    @staticmethod
    def sanitize_for_broadcast(data):
        """
        Main sanitization function for WebSocket broadcasts.
        Sanitizes any data structure recursively.
        """
        if isinstance(data, dict):
            return WebSocketSanitizer.sanitize_dict(data)
        elif isinstance(data, list):
            return WebSocketSanitizer.sanitize_list(data)
        elif isinstance(data, str):
            return WebSocketSanitizer.sanitize_string(data)
        else:
            # Primitive types (int, float, bool, None) - pass through
            return data


def sanitize_broadcast_data(data):
    """Convenience function for sanitizing WebSocket broadcast data."""
    return WebSocketSanitizer.sanitize_for_broadcast(data)
```

**Sanitization Example:**

```python
# Input (dangerous)
{
    'message': 'Lunch at <script>alert("XSS")</script> cafe',
    'amount': 25.50
}

# Output (safe)
{
    'message': 'Lunch at  cafe',  # Script tag removed
    'amount': 25.50
}
```

---

### 2. Frontend Security

**XSS Prevention:**

```javascript
// notifications.js uses textContent, NEVER innerHTML
toast.querySelector('p').textContent = message;  // SAFE
```

**HTML Escaping:**

```javascript
function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}
```

---

### 3. WebSocket Authentication

```python
# consumers.py
async def connect(self):
    self.user = self.scope["user"]

    if not self.user.is_authenticated:
        SecurityLogger.log_connection_rejected('unauthenticated')
        await self.close()
        return
```

---

### 4. Rate Limiting

```python
# websocket_security.py
allowed, retry_after = WebSocketRateLimiter.check_connection_rate(self.user.id)

if not allowed:
    await self.close(code=4029)  # Custom close code
    SecurityLogger.log_connection_rejected('rate_limit_exceeded', self.user.id)
```

---

### 5. Email Unsubscribe Tokens

**Purpose:** Allow users to unsubscribe from individual notification emails without authentication.

**Security Model:**
- Uses HMAC (Hash-based Message Authentication Code) with SHA-256
- Tokens are generated server-side using Django's `SECRET_KEY`
- Tokens are unique per notification and impossible to forge without `SECRET_KEY`

**Token Generation:**

```python
# Notification model method
def get_unsubscribe_token(self):
    """Generate HMAC-based unsubscribe token."""
    import hmac, hashlib
    from django.conf import settings

    secret = settings.SECRET_KEY.encode()
    msg = f"{self.id}:{self.member.id}:{self.member.user_id}".encode()
    return hmac.new(secret, msg, hashlib.sha256).hexdigest()
```

**Token Verification:**

```python
# Notification model method
def verify_unsubscribe_token(self, token):
    """Verify unsubscribe token using constant-time comparison."""
    import hmac
    from django.conf import settings

    expected = self.get_unsubscribe_token()
    return hmac.compare_digest(expected, token)
```

**Security Features:**

| Feature | Implementation | Protection |
|---------|----------------|-------------|
| **HMAC Signing** | Uses `SECRET_KEY` for cryptographic signing | Tokens cannot be forged without server secret |
| **Constant-Time Comparison** | Uses `hmac.compare_digest()` | Prevents timing attacks |
| **Unique Tokens** | Includes notification ID, member ID, user ID in signature | Each notification has unique token |
| **Per-Notification Unsubscribe** | Tokens are stored in database, verified per request | Compromised token only affects one notification |
| **Login Not Required** | Tokens are self-contained and verifiable | Users can unsubscribe without logging in |

**Unsubscribe Flow:**

```python
# views_notifications.py
@login_required
def unsubscribe_notification_email(request, notification_id, token):
    notification = get_object_or_404(Notification, id=notification_id)

    # Verify token before taking any action
    if not notification.verify_unsubscribe_token(token):
        return render(request, 'notifications/unsubscribe_failed.html')

    # Mark as opted out
    notification.email_opted_out = True
    notification.email_opted_out_at = timezone.now()
    notification.save(update_fields=['email_opted_out', 'email_opted_out_at'])

    return render(request, 'notifications/unsubscribe_success.html')
```

**Database Fields:**

```python
# Notification model
email_opted_out = models.BooleanField(
    default=False,
    help_text="User clicked 'stop receiving emails' for this notification"
)
email_opted_out_at = models.DateTimeField(
    null=True,
    blank=True,
    help_text="When user opted out of emails for this notification"
)
unsubscribe_token = models.CharField(
    max_length=64,
    unique=True,
    blank=True,
    null=True,
    help_text="Token for email unsubscribe link"
)
```

**Behavior:**
- Tokens are generated automatically when notification is first saved
- Opted-out notifications are skipped by scheduler when resending daily emails
- Notification remains visible in-app (only email sending is suppressed)
- Unsubscribe timestamp is tracked for audit purposes

**Security Considerations:**
- Token is valid indefinitely (no expiration) - safe because it's per-notification
- Even if token is leaked, attacker can only stop emails for that specific notification
- Notification ID is public (appears in URL), but token cannot be forged
- Changing `SECRET_KEY` invalidates all existing tokens (requires regeneration)

---

### 6. FlowGroup Access Control

**Purpose:** Ensure users only receive notifications for FlowGroups they have access to.

**Security Model:**
- Notifications are filtered at creation time based on FlowGroup access permissions
- Each notification type checks member access before creating Notification records
- This prevents information leakage by hiding notifications for restricted FlowGroups

**Access Control Function:**

```python
# notifications_utils.py
def check_member_access_to_flow_group(member, flow_group, transaction=None):
    """
    Checks if a member has access to a FlowGroup.
    Returns True if the member has access, False otherwise.
    """
    # ADMIN always has access
    if member.role == 'ADMIN':
        return True

    # PARENT access checks
    if member.role == 'PARENT':
        # Owner of the FlowGroup
        if flow_group.owner == member.user:
            return True
        # Shared FlowGroup
        if flow_group.is_shared:
            return True
        # Kids group (PARENT always sees)
        if flow_group.is_kids_group:
            return True
        # Explicitly assigned member
        if flow_group.assigned_members.filter(id=member.id).exists():
            return True
        # Child transaction (PARENT always sees)
        if transaction and (transaction.is_child_expense or transaction.is_child_manual_income):
            return True

    # CHILD access checks
    if member.role == 'CHILD':
        # Kids group where assigned
        if flow_group.is_kids_group and flow_group.assigned_children.filter(id=member.id).exists():
            return True
        # Explicit access via FlowGroupAccess
        if FlowGroupAccess.objects.filter(member=member, flow_group=flow_group).exists():
            return True

    return False
```

**Notification Type Access Control:**

| Notification Type | Access Control | Implementation |
|-------------------|----------------|----------------|
| **NEW_TRANSACTION** | ✅ Enforced | `create_new_transaction_notification()` calls `check_member_access_to_flow_group()` |
| **OVERDUE** | ✅ Enforced | `create_overdue_notifications()` calls `check_member_access_to_flow_group()` |
| **OVERDUE_WARNING** | ✅ Enforced | `create_overdue_notifications()` calls `check_member_access_to_flow_group()` |
| **OVERBUDGET** | ✅ Enforced | `create_overbudget_notifications()` calls `check_member_access_to_flow_group()` |

**Example Scenario:**

```
Scenario: Admin user creates a transaction in a private FlowGroup
FlowGroup: "Personal Expenses" (owner=Admin, is_shared=False, assigned_members=[])

Members:
- Admin (role=ADMIN) ✓ Will receive notification
- Josias (role=PARENT) ✗ Will NOT receive notification (no access)
- Child (role=CHILD) ✗ Will NOT receive notification (no access)
```

**Implementation Details:**

```python
# create_overdue_notifications() - Access control example
for transaction in transactions_to_check:
    # CRITICAL: Check access before creating notification
    has_access = check_member_access_to_flow_group(member, transaction.flow_group, transaction)

    if not has_access:
        continue  # Skip this transaction - member doesn't have access

    # Create notification...
```

**Security Benefits:**
- Prevents notification spamming from restricted FlowGroups
- Protects privacy by hiding notifications for private groups
- Reduces notification noise by only showing relevant alerts
- Aligns notification permissions with UI visibility

**Debug Logging:**

When `DEBUG=True`, access control checks are logged:

```
[DEBUG OVERDUE] Transaction 123 (Groceries): Member josias has access: False
[DEBUG OVERDUE] Transaction 123 (Groceries): Member admin has access: True
[DEBUG OVERBUDGET] Member josias has access: False
[DEBUG OVERBUDGET] Member admin has access: True
```

---

## Configuration and Settings

### User Preferences

#### Model: `CustomUser`

```python
class CustomUser(AbstractUser):
    # Master switch
    email_notifications_enabled = models.BooleanField(default=False)

    # Per-type preferences
    email_notify_overdue = models.BooleanField(default=False)
    email_notify_overbudget = models.BooleanField(default=False)
    email_notify_new_transaction = models.BooleanField(default=False)
```

#### Model: `FamilyMember`

```python
class FamilyMember(models.Model):
    # Days before due date to send warning notification
    email_notify_overdue_days_before = models.IntegerField(
        default=0,
        help_text="Send overdue warning X days before due date (0 = only when already overdue)"
    )
```

**Preference Details:**

| Preference | Type | Default | Description |
|------------|------|----------|-------------|
| `email_notify_overdue_days_before` | Integer | 0 | Days before due date to send warning (0 = disabled) |
| `email_notify_overdue` | Boolean | False | Send emails for overdue/overdue_warning notifications |
| `email_notify_overbudget` | Boolean | False | Send emails for overbudget notifications |
| `email_notify_new_transaction` | Boolean | False | Send emails for new transaction notifications |

**Setting the "Days Before" Preference:**

Users can configure how many days before the due date they want to receive warning notifications:
- `0` (default): Only receive notifications when transactions are already overdue
- `3`: Receive warning 3 days before due date
- `7`: Receive warning 7 days before due date
- `30`: Maximum recommended value (one month in advance)

**Behavior:**
- Each family member can have a different preference
- OVERDUE_WARNING notifications are only created when this preference is > 0
- When due date arrives, OVERDUE_WARNING is replaced by OVERDUE notification
- Preference applies to ALL overdue transactions in the family

### System Settings

#### Email Configuration

```python
# settings.py
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
DEFAULT_FROM_EMAIL = 'noreply@sweetmoney.local'
SITE_URL = 'https://sweetmoney.example.com'
```

#### WebSocket Configuration

```python
# settings.py
CHANNEL_LAYERS = {
    'default': {
        'BACKEND': 'channels_redis.core.RedisChannelLayer',
        'CONFIG': {
            'hosts': [('127.0.0.1', 6379)],
        },
    },
}
```

---

## Scheduled Email System (Celery)

### Overview

SweetMoney uses **Celery** for background task processing and **Celery Beat** for scheduled periodic email notifications. This ensures that notification emails are sent daily at midnight, even if no users access the system.

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CELERY EMAIL SCHEDULING SYSTEM                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐             │
│   │   Celery     │      │    Redis     │      │   Celery     │             │
│   │    Beat      │─────▶│   (Broker)   │─────▶│   Worker     │             │
│   │  (Scheduler) │      │              │      │ (Executes)   │             │
│   └──────────────┘      └──────────────┘      └──────┬───────┘             │
│          ▲                                            │                    │
│          │ Runs at midnight                           │                    │
│          │ (crontab: hour=0, minute=0)                ▼                    │
│          │                                     ┌──────────────┐            │
│          │                                     │ send_daily_  │            │
│          │                                     │ notification│            │
│          │                                     │   _emails   │            │
│          │                                     └──────┬───────┘            │
│          │                                            │                    │
│          │         ┌──────────────────────────────────┴─────────┐         │
│          │         ▼                                            ▼         │
│          │   ┌──────────────┐                          ┌──────────────┐       │
│          │   │  Create      │                          │   Send       │       │
│          └───│  Overdue/    │                          │   Emails     │       │
│              │  Overbudget  │                          │   (SMTP)     │       │
│              │  Notifs      │                          └──────────────┘       │
│              └──────────────┘                                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Celery Architecture (Mermaid)

```mermaid
flowchart LR
    Beat["Celery Beat<br/>(Scheduler)"] -->|"Midnight<br/>(00:00)"| Trigger["Trigger<br/>send_daily_notification_emails"]
    Trigger --> Worker["Celery Worker<br/>(via Supervisord)"]

    Worker --> Check1{"Overdue<br/>Transactions?"}
    Check1 -->|Yes| Create1["Create OVERDUE<br/>Notifications"]
    Check1 -->|No| Check2{"Overbudget<br/>FlowGroups?"}
    Create1 --> Check2
    Check2 -->|Yes| Create2["Create OVERBUDGET<br/>Notifications"]
    Check2 -->|No| Send["Send Emails<br/>via SMTP"]

    Create2 --> Send

    Send --> Retry{"Failed?"}
    Retry -->|Yes| Wait["Wait 60s"]
    Wait --> Retry
    Retry -->|No| Complete["Complete"]

    style Beat fill:#fff4e6
    style Worker fill:#ffe0b2
    style Send fill:#e8f5e9
    style Retry fill:#ffebee
    style Complete fill:#e8f5e9
```

### Celery Configuration

#### File: `wimm_project/celery.py`

Celery app configuration that connects to Redis:

```python
from celery import Celery

app = Celery('sweetmoney')
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()
```

#### File: `wimm_project/settings.py`

Celery beat schedule for daily tasks:

```python
from celery.schedules import crontab

CELERY_BEAT_SCHEDULE = {
    'send-daily-notification-emails': {
        'task': 'finances.tasks.send_daily_notification_emails',
        'schedule': crontab(hour=0, minute=0),  # Runs at midnight (server time)
    },
}
```

**To change the schedule time**, modify the `hour` and `minute` values:
- `hour=2, minute=0` → Runs at 2:00 AM
- `hour=12, minute=30` → Runs at 12:30 PM
- `hour=8, minute=0` → Runs at 8:00 AM

### Celery Tasks

#### File: `finances/tasks.py`

Contains all background tasks for notifications:

```python
from celery import shared_task

@shared_task(
    bind=True,
    autoretry_for=(Exception,),
    retry_kwargs={'max_retries': 3, 'countdown': 60},
)
def send_daily_notification_emails(self):
    """Main daily task - sends all pending notification emails."""
    # Creates overdue and overbudget notifications
    # Sends emails for new/updated notifications
    # Runs every day at midnight
```

**Available Tasks:**

| Task Name | Description | Schedule |
|-----------|-------------|----------|
| `send_daily_notification_emails` | Creates notifications and sends emails for pending items | Daily at midnight |
| `create_overdue_notifications_task` | Creates overdue notifications for a specific member | Manual/On-demand |
| `create_overbudget_notifications_task` | Creates overbudget notifications for a specific member | Manual/On-demand |
| `debug_celery_task` | Test task for connectivity checking | Manual |

---

## Email Templates

### Email Format

SweetMoney sends **plain text emails** (not HTML). The email template is defined directly in the code.

#### File: `finances/utils/notifications_utils.py` (lines 82-90)

**Current Email Template:**

```python
message = f'''{notification.message}

{_("View details")}: {full_url}

{_("Stop receiving these emails")}: {unsubscribe_url}

--
SweetMoney
        '''
```

**Example Email Received:**

```
Subject: SweetMoney - Overdue Transaction

Transaction 'Electric Bill' is 3 days overdue

View details: https://sweetmoney.example.com/flow-groups/123?period=2026-02

Stop receiving these emails: https://sweetmoney.example.com/notifications/456/unsubscribe/abc123...

--
SweetMoney
```

### Customizing the Email Template

To customize the email format, edit the `send_notification_email()` function in:

**File:** `finances/utils/notifications_utils.py`

**Location:** Lines 28-115

**Example - Adding a greeting:**

```python
# Before (original):
message = f'''{notification.message}

{_("View details")}: {full_url}
...

# After (with greeting):
message = f'''Hi {user.first_name or user.username},

{notification.message}

{_("View details")}: {full_url}
...
```

**Example - Adding a footer message:**

```python
message = f'''{notification.message}

{_("View details")}: {full_url}

{_("Stop receiving these emails")}: {unsubscribe_url}

---
{_("Manage your family finances at SweetMoney")}

--
SweetMoney - https://sweetmoney.example.com
        '''
```

**Example - Custom unsubscribe message:**

```python
# You can customize the unsubscribe text
message = f'''{notification.message}

{_("View details")}: {full_url}

---
{_("You received this email because you have enabled email notifications")}
{_("for this notification type in your SweetMoney account.")}

{_("To unsubscribe, visit")}: {unsubscribe_url}

--
SweetMoney
        '''
```

### Email Subject Lines

The subject line is defined at line 73-74:

```python
type_label = NOTIFICATION_TYPE_LABELS.get(notification.notification_type, notification.notification_type)
subject = f'SweetMoney - {type_label}'
```

**Notification Type Labels (line 20-25):**

```python
NOTIFICATION_TYPE_LABELS = {
    'OVERDUE': 'Overdue Transaction',
    'OVERBUDGET': 'Over Budget',
    'NEW_TRANSACTION': 'New Transaction',
    'OVERDUE_WARNING': 'Upcoming Due Date',
}
```

**To customize subject lines**, modify the `NOTIFICATION_TYPE_LABELS` dictionary:

```python
# Example - More descriptive subjects
NOTIFICATION_TYPE_LABELS = {
    'OVERDUE': '⚠️ Payment Overdue',
    'OVERBUDGET': '💰 Budget Alert',
    'NEW_TRANSACTION': '📝 New Transaction Added',
    'OVERDUE_WARNING': '📅 Upcoming Payment Reminder',
}
```

### Testing Email Templates

To test email changes without waiting for midnight:

```bash
# Trigger the daily task manually
docker exec sweetmoney python -c "
from finances.tasks import send_daily_notification_emails
result = send_daily_notification_emails.delay()
print(f'Task ID: {result.id}')
"

# Check the logs
docker logs sweetmoney | grep celery-worker
```

---

## Monitoring Celery

### Check Celery Status

```bash
# Check all supervisord processes
docker exec sweetmoney supervisorctl status
```

Expected output:
```
daphne           RUNNING   pid 123, uptime 1:23:45
update_monitor   RUNNING   pid 124, uptime 1:23:45
celery-worker    RUNNING   pid 125, uptime 1:23:44
celery-beat      RUNNING   pid 126, uptime 1:23:44
```

### View Celery Logs

```bash
# All logs
docker logs sweetmoney | grep celery

# Worker only
docker logs sweetmoney | grep celery-worker

# Beat (scheduler) only
docker logs sweetmoney | grep celery-beat
```

### Check Scheduled Tasks

```bash
# View scheduled tasks
docker exec sweetmoney celery -A wimm_project inspect scheduled

# View registered tasks
docker exec sweetmoney celery -A wimm_project inspect registered
```

### Check Current Schedule

```bash
# View the current beat schedule
docker exec sweetmoney python -c "
from wimm_project import settings
import pprint
pprint.pprint(settings.CELERY_BEAT_SCHEDULE)
"
```

---

## Troubleshooting Celery Emails

### Emails Not Being Sent

**1. Check Celery is running:**
```bash
docker exec sweetmoney supervisorctl status
```

**2. Check email configuration:**
```python
# In Django shell
from django.conf import settings
print(settings.EMAIL_HOST)  # Should be set (e.g., 'smtp.gmail.com')
print(settings.EMAIL_PORT)  # Should be set (e.g., 587)
```

**3. Check user preferences:**
```python
# In Django shell
from django.contrib.auth import get_user_model
User = get_user_model()
user = User.objects.get(username='testuser')
print(user.email_notifications_enabled)  # Must be True
print(user.email_notify_overdue)  # Must be True for overdue emails
```

**4. Check logs for errors:**
```bash
docker logs sweetmoney | grep -i "error\|exception" | tail -50
```

### Celery Worker Not Starting

**1. Check Redis connection:**
```bash
docker exec sweetmoney ping -c 1 redis
```

**2. Restart Celery services:**
```bash
docker exec sweetmoney supervisorctl restart celery-worker celery-beat
```

**3. Check full supervisord status:**
```bash
docker exec sweetmoney supervisorctl status
```

---

## API Endpoints

### GET /api/notifications/

**Description:** Returns current user's unread notifications

**Authentication:** Required

**Success Response (200 OK):**

```json
{
    "success": true,
    "count": 3,
    "notifications": [...]
}
```

**Error Responses:**

| Status | Description |
|---------|-------------|
| 404 | Member not found |
| 500 | Internal server error |

---

### POST /api/notifications/acknowledge/

**Description:** Marks a specific notification as acknowledged

**Authentication:** Required

**Request:**

```
POST /api/notifications/acknowledge/
Content-Type: application/x-www-form-urlencoded
X-CSRFToken: <csrftoken>

notification_id=123
```

**Success Response (200 OK):**

```json
{
    "success": true,
    "remaining_count": 2
}
```

**Error Responses:**

| Status | Description |
|---------|-------------|
| 400 | Notification ID required |
| 404 | Notification not found |
| 500 | Internal server error |

---

### POST /api/notifications/acknowledge-all/

**Description:** Marks all user notifications as acknowledged

**Authentication:** Required

**Request:**

```
POST /api/notifications/acknowledge-all/
Content-Type: application/x-www-form-urlencoded
X-CSRFToken: <csrftoken>
```

**Success Response (200 OK):**

```json
{
    "success": true,
    "acknowledged_count": 5,
    "remaining_count": 0
}
```

**Error Response (404):**

```json
{
    "success": false,
    "error": "Member not found"
}
```

---

### GET /notifications/{notification_id}/unsubscribe/{token}/

**Description:** Unsubscribe from emails for a specific notification using HMAC token

**Authentication:** NOT required (token-based authentication)

**URL Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `notification_id` | Integer | ID of the notification to unsubscribe from |
| `token` | String | HMAC-based unsubscribe token (64-character hex string) |

**Success Response (200 OK):**

Renders HTML success page: `notifications/unsubscribe_success.html`

**Error Response (200 OK - failed page):**

Renders HTML failure page: `notifications/unsubscribe_failed.html`
(also returned if token verification fails)

**Example Flow:**

```
# User receives email with unsubscribe link
https://example.com/notifications/123/unsubscribe/a1b2c3d4e5f6...

# When user clicks link:
# 1. Server retrieves notification with ID 123
# 2. Server verifies token using HMAC comparison
# 3. If valid: Marks notification.email_opted_out = True
# 4. Shows success page
# 5. Future scheduler runs skip this notification for email resending
```

**Security Notes:**
- Token cannot be forged without `SECRET_KEY`
- Constant-time comparison prevents timing attacks
- Unsubscribe is per-notification (doesn't affect other notifications)
- Notification remains visible in-app (only emails are stopped)
- Unsubscribe timestamp is tracked for audit purposes

---

## Usage Examples

### Example 1: Create Custom Notification

```python
from finances.notification_utils import create_new_transaction_notification
from finances.models import Transaction

# Assuming you have a transaction
transaction = Transaction.objects.get(id=123)

# Creates notifications for all members with access (except creator)
count = create_new_transaction_notification(
    transaction=transaction,
    exclude_member=transaction.member
)

print(f"Notifications created: {count}")
```

### Example 2: Check Unread Notifications

```python
from finances.models import Notification, FamilyMember

member = FamilyMember.objects.get(user=request.user)

unread_count = Notification.objects.filter(
    member=member,
    is_acknowledged=False
).count()

print(f"You have {unread_count} unread notifications")
```

### Example 3: Mark Notification as Read

```python
from finances.models import Notification

notification = Notification.objects.get(id=123)
notification.acknowledge()
# This sets:
# - is_acknowledged = True
# - acknowledged_at = timezone.now()
```

### Example 4: Send Custom WebSocket Broadcast

```python
from finances.websocket_utils import WebSocketBroadcaster

WebSocketBroadcaster.broadcast_to_family(
    family_id=1,
    message_type='custom_alert',
    data={
        'title': 'Backup Complete',
        'message': 'Database backup finished successfully'
    }
)

# On frontend, listen with:
document.addEventListener('realtime:notification', function(event) {
    console.log('Notification:', event.detail.data);
});
```

---

## Troubleshooting

### Notifications Not Appearing

**Checks:**

1. **Context processor loaded?**

   ```python
   # settings.py
   TEMPLATES = [
       {
           'OPTIONS': {
               'context_processors': [
                   'finances.context_processors.notifications_processor',
               ]
           }
       }
   ]
   ```

2. **WebSocket connected?**

   ```javascript
   // Browser console
   console.log('[WebSocket] Connected:', window.wsManager.socket.readyState === WebSocket.OPEN);
   ```

3. **Notifications exist in database?**

   ```python
   from finances.models import Notification

   notifications = Notification.objects.filter(
       member__user=request.user,
       is_acknowledged=False
   )
   print(f"Count: {notifications.count()}")
   ```

---

### Email Not Being Sent

**Checks:**

1. **Email configured?**

   ```python
   # settings.py
   EMAIL_HOST = 'smtp.gmail.com'  # Must be set
   EMAIL_PORT = 587
   EMAIL_USE_TLS = True
   ```

2. **User has email?**

   ```python
   user.email  # Should have a valid email
   ```

3. **Preferences enabled?**

   ```python
   user.email_notifications_enabled  # Must be True
   user.email_notify_overdue  # For OVERDUE notifications
   ```

4. **Check logs:**

   ```python
   # Enable DEBUG
   DEBUG = True

   # Logs will appear in console
   [DEBUG NOTIF EMAIL] Sending email to user@example.com
   ```

---

### WebSocket Not Connecting

**Symptoms:**
- Badge not updating in real-time
- Console shows connection errors

**Solutions:**

1. **Check Redis:**

   ```bash
   redis-cli ping
   # Response should be: PONG
   ```

2. **Check ASGI config:**

   ```python
   # asgi.py
   application = ProtocolTypeRouter({
       'websocket': AuthMiddlewareStack(
           URLRouter(finances.routing.websocket_urlpatterns)
       ),
   })
   ```

3. **Check WebSocket URL:**

   ```javascript
   // Browser console
   console.log('[WebSocket] URL:', wsUrl);
   # Should be same origin, e.g.: ws://localhost:10000/ws/updates/ (dev, any port)
   # Or: wss://example.com/ws/updates/ (prod)
   ```

4. **Check reverse proxy (nginx):**

   ```nginx
   location /ws/ {
       proxy_pass http://backend;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
   }
   ```

---

### Duplicate Notifications

**Cause:** Race conditions when multiple requests check for existence simultaneously

**Solution:** The system uses `get_or_create()` for atomic database-level duplicate prevention:

```python
# Already implemented in notification functions
notif, created = Notification.objects.get_or_create(
    family=family,
    member=member,
    notification_type='OVERDUE',
    transaction=transaction,
    defaults={
        'flow_group': transaction.flow_group,
        'message': message,
        'target_url': target_url
    }
)

# Only send email/broadcast if truly new
if created:
    send_notification_email(member, notif)
    WebSocketBroadcaster.broadcast_to_family(...)
```

**Re-creation Policy:**

| Notification Type | When Re-created |
|-------------------|-----------------|
| **OVERDUE** | When transaction becomes overdue again AFTER being resolved |
| **OVERDUE_WARNING** | When due date is X days away (based on `email_notify_overdue_days_before` preference) |
| **OVERBUDGET** | When FlowGroup exceeds budget again AFTER being resolved |
| **NEW_TRANSACTION** | Old notification removed before creating new one for edits |

**Key Behavior:**
- Acknowledgment doesn't prevent re-creation
- Only resolution of the underlying condition (no longer overdue/overbudget) removes the notification
- Once resolved and removed, a NEW notification will be created if condition occurs again

---

### Badge Shows Incorrect Number

**Cause:** Context processor not called or cache issue

**Solution:**

```javascript
// Force reload
window.forceNotificationLoad();

// Or manually reload badge
fetch('/api/notifications/')
    .then(r => r.json())
    .then(data => updateBadge(data.count));
```

---

### Overdue Warning Not Being Sent

**Symptoms:**
- User configured `email_notify_overdue_days_before` preference
- No warning notification is created before due date

**Checks:**

1. **Preference configured?**

   ```python
   from finances.models import FamilyMember

   member = FamilyMember.objects.filter(user=request.user).first()
   print(member.email_notify_overdue_days_before)  # Must be > 0
   ```

2. **Email notifications enabled?**

   ```python
   user.email_notifications_enabled  # Must be True
   user.email_notify_overdue  # Must be True
   ```

3. **Check scheduler is running:**

   ```bash
   # Check heartbeat file
   cat /tmp/scheduler_heartbeat

   # Should show recent timestamp (within last hour)
   # If file is old or missing, scheduler is not running
   ```

4. **Check notification was created:**

   ```python
   from finances.models import Notification

   warnings = Notification.objects.filter(
       member=member,
       notification_type='OVERDUE_WARNING'
   )
   print(f"Warning notifications: {warnings.count()}")
   ```

5. **Verify date calculation:**

   ```python
   from django.utils import timezone
   from datetime import timedelta

   today = timezone.localdate()
   warning_date = today + timedelta(days=member.email_notify_overdue_days_before)

   transaction = Transaction.objects.get(id=123)
   print(f"Today: {today}")
   print(f"Warning date: {warning_date}")
   print(f"Transaction date: {transaction.date}")
   # Transaction date should equal warning date for notification to be created
   ```

**Common Issues:**

| Issue | Solution |
|--------|-----------|
| Preference is 0 (default) | Set `email_notify_overdue_days_before` to 3-7 days in settings |
| Scheduler not running | Restart Docker container, check supervisord logs |
| Notification created but no email | Check user has email and email preferences enabled |
| Wrong date calculation | Verify timezone is correct in settings |

---

### Service Worker Cache Issues (JavaScript Not Updating)

**Symptoms:**
- Bug fixes or new features in JavaScript files not appearing after browser refresh
- Old JavaScript code continues running despite server having new version
- Notifications loop or other weird behavior that persists after code updates

**Root Cause:**

The PWA Service Worker caches JavaScript files for offline support. When code is updated on the server, the Service Worker continues serving the cached version to the browser, preventing bug fixes from taking effect.

This was notably an issue in **v1.6.0** where a notification loop bug persisted because the Service Worker was serving `notifications.js?v=20260216-001` (bugged version) instead of `v=20260216-002` (fixed version).

**Version History:**

| Version | Date | Changes |
|---------|------|---------|
| v20260216-001 | 2026-02-16 | Initial attempt at fixing notification loop (event listener timing issue) |
| v20260216-002 | 2026-02-16 | **FIXED**: Event listener registered immediately + Service Worker cache bypass for versioned JS |

**Solutions:**

1. **Clear Service Worker Cache (Recommended for Users):**

   ```bash
   # Option 1: Via Chrome DevTools
   1. Open DevTools (F12)
   2. Go to "Application" tab
   3. Click "Service Workers" in left sidebar
   4. Click "Unregister" to remove the Service Worker
   5. Hard refresh: Ctrl + Shift + R (Windows/Linux) or Cmd + Shift + R (Mac)
   ```

   ```javascript
   // Option 2: Via Browser Console
   navigator.serviceWorker.getRegistrations().then(function(registrations) {
       registrations.forEach(function(registration) {
           registration.unregister();
       });
       location.reload(true);
   });
   ```

   ```bash
   # Option 3: Clear All Site Data
   Chrome DevTools → Application → Clear storage → Clear site data
   ```

2. **Automatic Prevention (Implemented in v20260216-002):**

   The Service Worker now **automatically bypasses cache** for JavaScript files with version parameters:

   ```javascript
   // From serviceworker.js (v20260216-002)
   function isStaticAsset(url) {
       const pathname = url.pathname;
       const search = url.search;

       // Check if this is a JavaScript file with a version parameter
       if (pathname.endsWith('.js') && search && search.includes('v=')) {
           // This is a versioned JavaScript file - NEVER cache it!
           // This ensures updates are immediately available after deployment
           return false;
       }

       // For other static assets (CSS, images, fonts), cache normally
       const staticExtensions = ['.css', '.png', '.jpg', '.jpeg', '.gif', '.svg', '.woff', '.woff2', '.ttf', '.eot'];
       return staticExtensions.some(ext => pathname.endsWith(ext)) || pathname.startsWith('/static/');
   }
   ```

   **How It Works:**
   - Files like `notifications.js?v=20260216-002` are **never cached**
   - Browser always fetches these files from the network
   - Updates are immediately available after deployment
   - Users don't need to manually clear cache

3. **For Developers - Updating JavaScript:**

   When updating JavaScript files, always increment the version parameter:

   ```html
   <!-- In base.html or page templates -->
   <script src="{% static 'finances/js/notifications.js' %}?v=20260216-002" defer></script>
   ```

   ```python
   # Version format: YYYYMMDD-NNN
   # - YYYYMMDD: Date of change
   # - NNN: Sequential number (001, 002, 003, ...)
   ```

   **Version History Table (Example):**

   | Version | Date | Description |
   |---------|------|-------------|
   20260216-001 | 2026-02-16 | Initial notification loop fix attempt |
   | 20260216-002 | 2026-02-16 | **FIXED**: Event listener timing + Service Worker cache bypass |
   | 20260217-001 | 2026-02-17 | Next fix or feature |

**Verification:**

After clearing cache or with v20260216-002+, check browser console for:

```javascript
[ServiceWorker] ⚡ Versioned JS - Network only: /static/finances/js/notifications.js?v=20260216-002
[NOTIF JS] Registering realtime:notification event listener IMMEDIATELY
[NOTIF JS] Event listener registered successfully
```

**Prevention (Best Practices):**

1. **Always use version parameters** on JavaScript files in production
2. **Increment version** on every JavaScript change
3. **Test in Incognito mode** to rule out cache issues
4. **Monitor Service Worker logs** for cache-related messages

**Common Issues:**

| Issue | Solution |
|--------|-----------|
| Bug fixes not appearing | Clear Service Worker cache or use version parameters |
| Old JavaScript running | Service Worker serving cached version - unregister it |
| Loop persists after update | Clear cache - old JavaScript is still active |
| Console shows old logs | Hard refresh to bypass browser cache |

---

### Unsubscribe Link Not Working

**Symptoms:**
- User clicks unsubscribe link in email
- Gets "unsubscribe failed" page

**Checks:**

1. **Verify token format:**

   ```bash
   # URL should be:
   # /notifications/123/unsubscribe/a1b2c3d4e5f6...
   # Token must be 64-character hex string
   ```

2. **Check notification exists:**

   ```python
   from finances.models import Notification

   notification = Notification.objects.filter(id=123).first()
   if not notification:
       print("Notification not found (may have been deleted)")
   ```

3. **Verify token generation:**

   ```python
   notification = Notification.objects.get(id=123)

   # Token should exist
   if not notification.unsubscribe_token:
       print("Token not generated - save notification first")

   # Regenerate if needed
   notification.save()  # This will call save() override and generate token

   # Verify token matches
   expected_token = notification.get_unsubscribe_token()
   print(f"Stored: {notification.unsubscribe_token}")
   print(f"Expected: {expected_token}")
   print(f"Match: {notification.unsubscribe_token == expected_token}")
   ```

4. **Check SECRET_KEY hasn't changed:**

   ```python
   from django.conf import settings

   # If SECRET_KEY changed, all existing tokens are invalid
   # Need to regenerate all tokens
   print(settings.SECRET_KEY)
   ```

   **Regenerate all tokens:**

   ```python
   from finances.models import Notification

   # This will call save() override for each notification
   for notif in Notification.objects.all():
       notif.unsubscribe_token = None  # Clear old token
       notif.save()  # Generate new token
   ```

**Common Issues:**

| Issue | Solution |
|--------|-----------|
| Token mismatch | SECRET_KEY may have changed, regenerate tokens |
| Notification deleted | Unsubscribe link is no longer valid |
| Wrong notification ID | Verify URL parameters are correct |

---

### Celery Not Sending Daily Emails

**Symptoms:**
- Overdue notifications exist
- Daily emails are not being sent at midnight

**Checks:**

1. **Check Celery is running:**

   ```bash
   # Check supervisord status
   docker exec sweetmoney supervisorctl status
   # Should show: celery-worker RUNNING, celery-beat RUNNING
   ```

2. **Check Celery logs:**

   ```bash
   # Check beat scheduler logs
   docker logs sweetmoney | grep celery-beat

   # Check worker logs
   docker logs sweetmoney | grep celery-worker
   ```

   **Expected output:**
   ```
   [INFO] Scheduler: Sending task send-daily-notification-emails
   [INFO] MainProcess: Task finances.tasks.send_daily_notification_emails received
   ```

3. **Verify email settings:**

   ```python
   from django.conf import settings

   # Email must be configured
   print(hasattr(settings, 'EMAIL_HOST'))  # Should be True
   print(settings.EMAIL_HOST)  # Should be set (e.g., 'smtp.gmail.com')
   ```

4. **Check opted-out notifications:**

   ```python
   from finances.models import Notification

   # Opted-out notifications are skipped
   opted_out = Notification.objects.filter(
       notification_type='OVERDUE',
       is_acknowledged=False,
       email_opted_out=True  # These are skipped
   )
   print(f"Opted-out notifications: {opted_out.count()}")
   ```

5. **Check last email sent timestamp:**

   ```python
   from django.utils import timezone
   from datetime import timedelta

   threshold = timezone.now() - timedelta(hours=24)

   # Find notifications that should be re-sent
   pending = Notification.objects.filter(
       notification_type='OVERDUE',
       is_acknowledged=False,
       email_opted_out=False
   ).filter(
       last_email_sent_at__isnull=True |
       last_email_sent_at__lt=threshold
   )
   print(f"Notifications to re-send: {pending.count()}")
   ```

**Common Issues:**

| Issue | Solution |
|--------|-----------|
| Celery not running | Check supervisord: `docker exec sweetmoney supervisorctl restart celery-worker celery-beat` |
| No emails to send | All notifications are either acknowledged, opted-out, or sent in last 24h |
| Email not configured | Set `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS` in settings |
| Wrong timezone | Scheduler runs at midnight server time, check `TIME_ZONE` in settings |
| Redis not available | Check: `docker exec sweetmoney ping -c 1 redis` |

---

## Performance Optimizations

### Database Indexes

```python
class Notification(models.Model):
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['member', 'is_acknowledged', '-created_at']),
        ]
```

**Query Optimization:**

```python
# Uses select_related to avoid N+1 queries
notifications = Notification.objects.filter(
    member=member,
    is_acknowledged=False
).select_related('transaction', 'flow_group').order_by('-created_at')[:99]
```

### Notification Limit

```python
# Limits to 99 to avoid overwhelming UI
count = min(count, 99)
unread = Notification.objects.filter(...)[:99]
```

### Efficient Sanitization

```python
# Only sanitizes strings, doesn't touch numbers/bools
if isinstance(value, str):
    sanitized[key] = WebSocketSanitizer.sanitize_string(value)
else:
    sanitized[key] = value  # Pass-through
```

---

## File Summary

| File | Purpose |
|-------|-----------|
| `finances/models.py` | `Notification` model with fields and methods |
| `finances/utils/notifications_utils.py` | Functions to create/remove notifications and send emails |
| `finances/tasks.py` | Celery background tasks for scheduled email notifications |
| `wimm_project/celery.py` | Celery app configuration |
| `wimm_project/settings.py` | Celery beat schedule (`CELERY_BEAT_SCHEDULE`) |
| `finances/context_processors.py` | Injects notifications into all templates |
| `finances/views/views_notifications.py` | Notification API AJAX endpoints |
| `finances/consumers.py` | WebSocket consumer for real-time updates |
| `finances/websocket_utils.py` | WebSocket broadcast utilities |
| `finances/websocket_sanitizer.py` | XSS sanitization for WebSocket data |
| `finances/routing.py` | WebSocket URL routing |
| `finances/templates/finances/serviceworker.js` | PWA Service Worker (v2.5+ handles JS cache bypass) |
| `staticfiles/finances/js/notifications.js` | Frontend: Notification UI (v20260216-002+ fixes loop) |
| `staticfiles/finances/js/websocket_manager.js` | Frontend: WebSocket connection manager |
| `staticfiles/finances/js/realtime_ui.js` | Frontend: Real-time update handlers |
| `finances/templates/finances/base.html` | Template: Notification dropdown HTML |

---

## Best Practices for Development

### Adding a New Notification Type

1. **Add to model:**

   ```python
   NOTIFICATION_TYPES = [
       ('OVERDUE', _('Overdue')),
       ('NEW_TYPE', _('My New Type')),  # ← Add here
   ]
   ```

2. **Create creation function:**

   ```python
   def create_new_type_notifications(family, member):
       # Your logic here
       pass
   ```

3. **Update sanitization (if needed):**

   ```python
   # WebSocket sanitization is already generic
   # But add specific validations if necessary
   ```

4. **Add icon and color in frontend:**

   ```javascript
   function getNotificationIcon(type) {
       switch(type) {
           case 'OVERDUE':
               return 'schedule';
           case 'OVERDUE_WARNING':  // Added for upcoming due dates
               return 'event';  // or 'warning', 'schedule_alert'
           case 'OVERBUDGET':
               return 'trending_up';
           case 'NEW_TRANSACTION':
               return 'add_circle';
           case 'NEW_TYPE':
               return 'new_icon';
           // ...
       }
   }

   function getNotificationColor(type) {
       switch(type) {
           case 'OVERDUE':
               return 'text-red-600';
           case 'OVERDUE_WARNING':  // Added for upcoming due dates
               return 'text-yellow-600';  // or 'text-orange-500'
           case 'OVERBUDGET':
               return 'text-red-600';
           case 'NEW_TRANSACTION':
               return 'text-blue-600';
           case 'NEW_TYPE':
               return 'text-purple-500';
           // ...
       }
   }
   ```

5. **Update email preferences (if applicable):**

   ```python
   class CustomUser(AbstractUser):
       email_notify_new_type = models.BooleanField(default=False)
   ```

6. **Update type mappings (if email notifications are needed):**

   ```python
   # In notifications_utils.py
   NOTIFICATION_TYPE_TO_EMAIL_FIELD = {
       'OVERDUE': 'email_notify_overdue',
       'OVERDUE_WARNING': 'email_notify_overdue',  # Same as OVERDUE
       'OVERBUDGET': 'email_notify_overbudget',
       'NEW_TRANSACTION': 'email_notify_new_transaction',
       'NEW_TYPE': 'email_notify_new_type',  # ← Add here
   }

   NOTIFICATION_TYPE_LABELS = {
       'OVERDUE': 'Overdue Transaction',
       'OVERDUE_WARNING': 'Upcoming Due Date',  # Already added
       'OVERBUDGET': 'Over Budget',
       'NEW_TRANSACTION': 'New Transaction',
       'NEW_TYPE': 'My New Type',  # ← Add here
   }
   ```

---

## References

- [Django Channels Documentation](https://channels.readthedocs.io/)
- [Django Signals](https://docs.djangoproject.com/en/stable/topics/signals/)
- [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
- [Bleach (XSS Prevention)](https://bleach.readthedocs.io/)
- [Celery Documentation](https://docs.celeryproject.org/) - Background task queue
- [CELERY.md](CELERY.md) - Complete Celery documentation for SweetMoney

---

**Documentation Version:** 2.7
**Date:** 2026-02-20
**Changes:**
- Added Celery scheduled email system documentation
- Added email template customization guide
- Added Celery monitoring and troubleshooting sections
**Compatible with:** SweetMoney v1.6.0+

**Changelog:**
- **v2.7** (2026-02-20): Celery Scheduled Email System
  - **NEW: Celery-based scheduled email notifications**
    - Replaced old notification_scheduler.py daemon with Celery + Celery Beat
    - Daily email task now runs at midnight (server time) via supervisord
    - Automatic retry on email delivery failure (max 3 retries, 60s countdown)
  - **NEW: Email template documentation**
    - Documented email format (plain text) and template location
    - Added customization examples for email content and subject lines
    - Included template location: `finances/utils/notifications_utils.py` (lines 82-90)
  - **NEW: Celery configuration guide**
    - Added `CELERY_BEAT_SCHEDULE` configuration in `settings.py`
    - Documented how to change schedule time (modify `crontab(hour=0, minute=0)`)
    - Added Celery task reference in `finances/tasks.py`
  - **NEW: Monitoring and troubleshooting**
    - Added supervisord status check commands
    - Added Celery log filtering commands
    - Updated "Scheduler Not Sending" section for Celery
  - **Rationale:** Industry-standard solution for scheduled tasks with better monitoring, retry logic, and deployment simplicity (runs via supervisord)
- **v2.6** (2026-02-16): FlowGroup Access Control for Notifications
  - **ADDED: Access control checks for all notification types**
    - Users now only receive notifications for FlowGroups they have access to
    - Prevents notification spamming from restricted/private FlowGroups
    - Protects privacy by hiding notifications for groups the user cannot see
  - **Updated `create_overdue_notifications()`**
    - Now calls `check_member_access_to_flow_group()` before creating notifications
    - Skips transactions in FlowGroups the member cannot access
    - Updated docstring to reflect access control behavior
  - **Updated `create_overbudget_notifications()`**
    - Now calls `check_member_access_to_flow_group()` before creating notifications
    - Skips FlowGroups the member cannot access
    - Updated docstring to reflect access control behavior
  - **NEW: Security section documentation**
    - Added "### 6. FlowGroup Access Control" subsection
    - Documented access control logic for all user roles (ADMIN, PARENT, CHILD)
    - Added example scenario and security benefits
    - Included debug logging reference
  - **Rationale:** Aligns notification visibility with UI permissions - users only see notifications for things they can actually access in the interface
- **v2.5** (2026-02-16): Critical Notification System Fixes
  - **FIXED: Service Worker cache issue causing old JavaScript to run**
    - Service Worker now bypasses cache for JavaScript files with version parameters (`?v=YYYYMMDD-NNN`)
    - Ensures bug fixes and updates are immediately available to all users
    - Users no longer need to manually clear cache after each deployment
  - **FIXED: Notification loop caused by event listener timing issue**
    - Event listener for `realtime:notification` now registered immediately (not waiting for DOMContentLoaded)
    - Prevents race conditions where WebSocket events arrive before listener is ready
    - Added comprehensive debugging logs for event flow tracking
  - **JavaScript Version Tracking:** `notifications.js` now properly versioned
    - v20260216-001: Initial attempt at fixing notification loop
    - v20260216-002: **FIXED** - Event listener timing + Service Worker cache bypass
  - **Troubleshooting:** Added "Service Worker Cache Issues" section with:
    - Root cause explanation (PWA caching serving old JavaScript)
    - Step-by-step cache clearing instructions
    - Automatic prevention mechanism documentation
    - Verification steps and best practices
- **v2.3** (2026-02-12): Documentation updates - System alignment with current code
  - **Updated `create_overbudget_notifications()`** documentation
    - Added `flow_group_to_check` parameter (optional single FlowGroup checking)
  - **Updated `create_new_transaction_notification()`** documentation
    - Added `is_edit` parameter to distinguish "added" vs "edited" messages
    - Documented different message formats for edit vs creation
  - **Updated Frontend UI documentation**
    - Current HTML structure with `.notification-wrapper`, `.notification-content`, `.notification-actions`
    - Desktop hover with translucent overlay and action buttons
    - Mobile tap behavior (navigates) vs swipe (marks as read)
  - **Updated `UpdateConsumer` (consumers.py) documentation**
    - Added restore lock check functionality
    - Added rate limiting details
    - Added security logging features
    - Added ping/pong heartbeat mechanism
    - Added connection monitoring
    - Added client IP tracking
  - **Updated `websocket_utils.py` documentation**
    - Added `broadcast_notification()` generic method
    - Added `broadcast_configuration_updated()` method
    - Added `broadcast_member_added()`, `broadcast_member_updated()`, `broadcast_member_removed()` methods
    - Updated message types table with all 11 broadcast types
- **v2.2** (2026-02-12): v1.6.1 Notification System Optimizations
  - **Removed periodic notification creation from AJAX endpoint**
    - `get_notifications_ajax()` no longer calls `check_and_create_notifications()`
    - Notifications are now created immediately when transactions change (more responsive)
  - **Added immediate notifications in views_ajax.py**
    - `save_flow_item_ajax()` now creates OVERDUE and OVERBUDGET notifications immediately after transaction creation
    - `toggle_transaction_fixed_ajax()` now checks for OVERDUE notifications immediately when marking transactions as realized
  - **Benefits**: Users receive notifications instantly when actions occur, instead of waiting for next page load
- **v2.1** (2026-02-11): Updated OVERDUE and OVERBUDGET notification lifecycle
  - Both types now use `get_or_create()` for atomic duplicate prevention
  - Auto-removal when condition is resolved (paid transaction, budget normalized)
  - Re-creation supported when condition occurs again after resolution
  - Deletion of ALL notifications (acknowledged or not) on resolution
- **v2.0** (2025-01-15): Initial comprehensive documentation

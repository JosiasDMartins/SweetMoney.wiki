# Celery Background Tasks - SweetMoney Documentation

## Overview

SweetMoney uses **Celery** for background task processing and **Celery Beat** for scheduled periodic tasks. Celery is an industry-standard distributed task queue that integrates seamlessly with Django.

## Architecture

```mermaid
flowchart LR
    subgraph Django["Django Application"]
        Web["Django Web<br/>(Daphne/ASGI)"]
    end

    subgraph Redis["Redis<br/>(Message Broker)"]
        Broker[(Redis Queue)]
    end

    subgraph Celery["Celery (via Supervisord)"]
        Worker["Celery Worker<br/>(Background Tasks)"]
        Beat["Celery Beat<br/>(Scheduler)"]
    end

    subgraph Output["Task Outputs"]
        Email["Email Tasks<br/>(SMTP)"]
        DB["Database Tasks<br/>(PostgreSQL/SQLite)"]
    end

    Web -->|1. Trigger Task| Broker
    Beat -->|2. Schedule| Broker
    Broker -->|3. Process| Worker
    Worker --> Email
    Worker --> DB

    style Web fill:#e1f5ff
    style Worker fill:#fff4e6
    style Beat fill:#fff4e6
    style Email fill:#e8f5e9
    style DB fill:#f3e5f5
```

### How It Works

1. **Django** triggers a task or **Celery Beat** schedules a periodic task
2. Tasks are queued in **Redis** (message broker)
3. **Celery Worker** processes tasks from the queue
4. Tasks execute actions (send emails, update database, etc.)
5. Results are stored back in Redis (optional)

### Container Architecture

Starting in **v1.9.1**, Celery Worker and Celery Beat run unified in a single process (saving ~45–50 MB RAM) alongside Nginx and multi-worker Daphne inside the `sweetmoney` container via supervisord:

```
sweetmoney container
├── Nginx (:8000 reverse proxy & direct /static/)
├── Daphne Workers (daphne_01..daphne_0N on 127.0.0.1:8001..800N, default 2)
├── Update Monitor
└── Celery (worker --beat --pool=solo --concurrency=1 --loglevel=warning)
```

## Components

### 1. Unified Celery (Worker + Beat)
- Executes background tasks asynchronously and triggers scheduled periodic tasks in a single process (`--beat --pool=solo --concurrency=1 --loglevel=warning --schedule=/tmp/celerybeat-schedule`)
- Processes tasks from the Redis queue (`redis://redis:6379/1`)
- Runs inside the `sweetmoney` container via supervisord
- Logs: `docker-compose logs sweetmoney | grep celery`

### Supervisord Status
All processes are managed by supervisord:
```bash
docker-compose exec sweetmoney supervisorctl status
```

Expected output (with default `DAPHNE_WORKERS=2`):
```
celery             RUNNING   pid 126, uptime 1:23:44
daphne:daphne_01   RUNNING   pid 122, uptime 1:23:45
daphne:daphne_02   RUNNING   pid 123, uptime 1:23:45
nginx              RUNNING   pid 124, uptime 1:23:45
update_monitor     RUNNING   pid 125, uptime 1:23:45
```

### 2. Redis (Broker, Channels & Cache)
- Message broker between Django and Celery
- Same Redis instance used for Django Channels/WebSockets (DB `0`) and application cache/sessions (DB `2`)
- Database `1` is used for Celery (separate from Channels and Cache)

## Scheduled Tasks

### Daily Notification Emails Flow

```mermaid
flowchart TD
    Beat["Celery Beat<br/>(Scheduler)"] -->|"Midnight<br/>(server time)"| Trigger["Trigger<br/>send_daily_notification_emails"]
    Trigger --> Worker["Celery Worker"]
    Worker --> Check1{"Overdue<br/>Transactions?"}
    Check1 -->|Yes| Create1["Create OVERDUE<br/>Notifications"]
    Check1 -->|No| Check2{"Overbudget<br/>FlowGroups?"}
    Create1 --> Check2
    Check2 -->|Yes| Create2["Create OVERBUDGET<br/>Notifications"]
    Check2 -->|No| SendEmail["Send Emails for<br/>Pending Notifications"]
    Create2 --> SendEmail
    SendEmail --> Retry{"Failed?"}
    Retry -->|Yes| Wait["Wait 60s"]
    Wait --> Retry
    Retry -->|No| Done["Done"]

    style Beat fill:#fff4e6
    style Worker fill:#ffe6cc
    style SendEmail fill:#e8f5e9
    style Retry fill:#ffebee
    style Done fill:#e8f5e9
```

### Daily Notification Emails
- **Task**: `send_daily_notification_emails`
- **Schedule**: Every day at midnight (server time)
- **Purpose**:
  - Re-send overdue notification emails
  - Create new overdue and overbudget notifications
  - Ensure notifications are sent even if no user accesses the system

### Other Available Tasks
- `send_notification_email_task` - Asynchronous SMTP delivery for transaction notification emails (offloaded from HTTP requests via `on_commit`)
- `sync_all_amazon_connections_task` - Scheduled daily sync for enabled experimental Amazon connections (03:30 server time)
- `sync_amazon_connection_task` - On-demand async Amazon sync queued from the UI (`202` + status polling)
- `send_overdue_email_resend` - Manual resend of overdue emails
- `create_overdue_notifications_task` - Create overdue notifications for a member
- `create_overbudget_notifications_task` - Create overbudget notifications for a member
- `debug_celery_task` - Test task for connectivity

## File Structure

```
wimm_project/
├── celery.py              # Celery app configuration
├── settings.py            # CELERY_* settings and beat schedule
└── __init__.py            # Imports celery app

finances/
├── tasks.py               # All Celery tasks (@shared_task)
└── utils/
    └── notifications_utils.py  # Email sending functions
```

## Configuration

### Celery Settings (in `wimm_project/settings.py`)

```python
# Redis broker (shared with Django Channels)
CELERY_BROKER_URL = 'redis://redis:6379/1'

# Result backend
CELERY_RESULT_BACKEND = 'redis://redis:6379/1'

# Periodic task schedule
CELERY_BEAT_SCHEDULE = {
    'send-daily-notification-emails': {
        'task': 'finances.tasks.send_daily_notification_emails',
        'schedule': crontab(hour=0, minute=0),
    },
}
```

### Docker Services (in `docker-compose.yml`)

Celery runs inside the sweetmoney container via supervisord:

```yaml
services:
  sweetmoney:
    image: josiasdmartins/sweetmoney:latest
    # ... other config ...
    # Celery worker and beat run inside via supervisord
```

No separate containers needed!

## Monitoring

### Check Logs

All logs are in the sweetmoney container:

```bash
# All logs
docker-compose logs -f sweetmoney

# Filter for unified Celery (worker + beat) logs
docker-compose logs sweetmoney | grep celery
```

### Check Supervisord Status

```bash
docker-compose exec sweetmoney supervisorctl status
```

### Inspect Celery

```bash
# Check active tasks
docker-compose exec sweetmoney celery -A wimm_project inspect active

# Check scheduled tasks
docker-compose exec sweetmoney celery -A wimm_project inspect scheduled

# Check registered tasks
docker-compose exec sweetmoney celery -A wimm_project inspect registered
```

## Development

### Creating a New Celery Task

```python
# In finances/tasks.py
from celery import shared_task

@shared_task(
    bind=True,
    autoretry_for=(Exception,),
    retry_kwargs={'max_retries': 3, 'countdown': 60},
)
def my_new_task(self, arg1, arg2):
    """Task description."""
    # Your task logic here
    return result
```

### Creating a New Periodic Task

1. Add the task to `finances/tasks.py`
2. Add schedule to `wimm_project/settings.py`:

```python
from celery.schedules import crontab

CELERY_BEAT_SCHEDULE = {
    # ... existing tasks ...
    'my-new-periodic-task': {
        'task': 'finances.tasks.my_new_task',
        'schedule': crontab(hour=9, minute=0),  # 9 AM daily
    },
}
```

3. Restart sweetmoney container

### Running Tasks Manually

```python
# In Django shell or code
from finances.tasks import my_new_task

# Execute asynchronously
result = my_new_task.delay(arg1, arg2)

# Execute synchronously (for debugging)
result = my_new_task.apply(args=[arg1, arg2])
```

## Troubleshooting

### Tasks Not Executing

1. **Check supervisord status**:
   ```bash
   docker-compose exec sweetmoney supervisorctl status
   ```

2. **Check worker logs**:
   ```bash
   docker-compose logs sweetmoney | grep celery-worker
   ```

3. **Check beat logs**:
   ```bash
   docker-compose logs sweetmoney | grep celery-beat
   ```

4. **Verify Redis connection**:
   ```bash
   docker-compose exec sweetmoney ping -c 1 redis
   docker-compose logs redis
   ```

### Tasks Failing with Retry

1. Check logs for stack trace: `docker-compose logs sweetmoney`
2. Verify task has proper error handling
3. Check email configuration in `config/local_settings.py`

### High Memory Usage

1. Reduce worker concurrency in `supervisord.conf`: `--concurrency=1`
2. Set `worker_max_tasks_per_child` in `celery.py`
3. Monitor with: `docker stats`

## Best Practices

1. **Always use `@shared_task`** - Allows tasks to work with any Celery app
2. **Use `bind=True`** for tasks that need access to `self.request`
3. **Set `autoretry_for`** for tasks that may fail temporarily
4. **Keep tasks idempotent** - Tasks should be safe to run multiple times
5. **Use `select_related()`** in database queries to reduce N+1 queries
6. **Log task execution** - Use `logger.info()` for debugging

## Migration from Old Scheduler

The old `notification_scheduler.py` daemon has been replaced by Celery:
- **Old**: Custom Python daemon with manual scheduling
- **New**: Celery + Celery Beat with Redis broker (via supervisord)

Benefits:
- Automatic retry on failure
- Better logging and monitoring
- Industry-standard solution
- Runs in same container (simpler deployment)

The old file is kept as reference but marked as **DEPRECATED**.

## Security Considerations

1. **Redis Password**: Use Redis password in production environments
2. **Task Secrets**: Never log sensitive data in tasks
3. **GDPR Compliant**: All task processing happens server-side

## References

- [Celery Documentation](https://docs.celeryproject.org/)
- [Django + Celery Tutorial](https://docs.celeryproject.org/en/stable/django/first-steps-with-django.html)

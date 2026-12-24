# SweetMoney Installation Guide

This guide will help you install and configure SweetMoney using Docker.

**🚀 Quick Start**: Follow sections 1-5 for a complete production installation (~15 minutes)

---

## Prerequisites

### Required
- **Docker** and **Docker Compose** installed ([Installation Guide](https://docs.docker.com/engine/install/))
- At least **1GB RAM** and **2GB disk space**
- **Domain name** (for HTTPS with Cloudflare Tunnel)

### Recommended for Production
- **Cloudflare account** (free) for HTTPS tunnel
- **Backup strategy** for database files

---

## 1. Directory Structure Setup

Create a dedicated directory for SweetMoney:

```bash
mkdir -p ~/sweetmoney/{config,logs,postgres-data,redis-data}
cd ~/sweetmoney
```

**Directory Layout:**
```
~/sweetmoney/
├── config/                # Configuration files
│   └── local_settings.py  # Django settings (create in step 3)
├── logs/                  # Application logs
├── postgres-data/         # PostgreSQL data (or use db/ for SQLite)
├── redis-data/            # Redis persistence
└── docker-compose.yml     # Docker configuration (create in step 2)
```

---

## 2. Environment Variables Configuration

Create `.env` file with your configuration:

```bash
nano .env
```

**Copy and paste this configuration:**

```env
# ============================================================================
# SweetMoney - Environment Variables
# ============================================================================

# ----------------------------------------------------------------------------
# DATABASE (PostgreSQL)
# ----------------------------------------------------------------------------
POSTGRES_DB=sweetmoney
POSTGRES_USER=sweetmoney
POSTGRES_PASSWORD=change-this-secure-password
POSTGRES_HOST=postgres
POSTGRES_PORT=5432

# ----------------------------------------------------------------------------
# REDIS (Channel Layer for WebSocket)
# ----------------------------------------------------------------------------
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=change-this-redis-password

# ----------------------------------------------------------------------------
# STARTUP AUTOMATION & SCALING
# ----------------------------------------------------------------------------
AUTO_MIGRATE=true
AUTO_COLLECTSTATIC=true
# Number of Daphne worker processes behind Nginx (1-8, default: 2)
DAPHNE_WORKERS=2
```

**⚠️ IMPORTANT - Change these values:**
1. **POSTGRES_PASSWORD**: Strong database password
2. **REDIS_PASSWORD**: Strong Redis password

**Note:** Django settings (SECRET_KEY, DEBUG, ALLOWED_HOSTS, etc.) are configured in `local_settings.py` (next step)

---

## 3. Docker Compose Configuration

Create `docker-compose.yml`:

```bash
nano docker-compose.yml
```

### Production Configuration (PostgreSQL + Redis)

**Copy and paste this optimized configuration:**

```yaml
services:
  # PostgreSQL Database (recommended for production)
  postgres:
    container_name: sweetmoney-postgres
    image: postgres:16-alpine
    restart: unless-stopped

    env_file:
      - .env

    volumes:
      - ./postgres-data:/var/lib/postgresql/data

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sweetmoney"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis (Channel Layer, Cache/Sessions & Celery broker)
  redis:
    container_name: sweetmoney-redis
    image: redis:7-alpine
    restart: unless-stopped

    command: >
      sh -c 'if [ -n "$$REDIS_PASSWORD" ]; then
        exec redis-server --save "" --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru --requirepass "$$REDIS_PASSWORD";
      else
        exec redis-server --save "" --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru;
      fi'

    healthcheck:
      test: ["CMD-SHELL", 'if [ -n "$$REDIS_PASSWORD" ]; then REDISCLI_AUTH="$$REDIS_PASSWORD" redis-cli ping; else redis-cli ping; fi']
      interval: 15s
      timeout: 3s
      retries: 5

  # SweetMoney Application
  sweetmoney:
    container_name: sweetmoney
    image: josiasdmartins/sweetmoney:latest  # multi-arch (amd64 + arm64)
    pull_policy: always
    restart: unless-stopped

    ports:
      - "8000:8000"  # HTTP + WebSocket (Nginx -> multi-worker Daphne)

    env_file:
      - .env

    volumes:
      - ./config:/app/config
      - ./logs:/app/logs

    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

    healthcheck:
      test: ["CMD-SHELL", "nc -z 127.0.0.1 8000"]
      interval: 60s
      timeout: 5s
      start_period: 60s
      retries: 3
```

**For ARM devices (Raspberry Pi, Apple Silicon):**
- Change `latest-amd64` to `latest-arm64`

**Note:** All sensitive configuration is now in the `.env` file

---

### Alternative: SQLite Configuration (Development/Small Deployments)

If you prefer SQLite instead of PostgreSQL:

**1. Update your `.env` file** - Remove PostgreSQL variables, keep only:

```env
# ============================================================================
# SweetMoney - Environment Variables (SQLite)
# ============================================================================

# ----------------------------------------------------------------------------
# REDIS (Channel Layer for WebSocket)
# ----------------------------------------------------------------------------
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=change-this-redis-password

# ----------------------------------------------------------------------------
# STARTUP AUTOMATION & SCALING
# ----------------------------------------------------------------------------
AUTO_MIGRATE=true
AUTO_COLLECTSTATIC=true
# Number of Daphne worker processes behind Nginx (1-8, default: 2)
DAPHNE_WORKERS=2
```

**2. Use this simplified `docker-compose.yml`:**

```yaml
services:
  # Redis (still recommended even with SQLite)
  redis:
    container_name: sweetmoney-redis
    image: redis:7-alpine
    restart: unless-stopped

    command: >
      sh -c 'if [ -n "$$REDIS_PASSWORD" ]; then
        exec redis-server --save "" --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru --requirepass "$$REDIS_PASSWORD";
      else
        exec redis-server --save "" --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru;
      fi'

    healthcheck:
      test: ["CMD-SHELL", 'if [ -n "$$REDIS_PASSWORD" ]; then REDISCLI_AUTH="$$REDIS_PASSWORD" redis-cli ping; else redis-cli ping; fi']
      interval: 15s
      timeout: 3s
      retries: 5

  # SweetMoney Application
  sweetmoney:
    container_name: sweetmoney
    image: josiasdmartins/sweetmoney:latest  # multi-arch (amd64 + arm64)
    pull_policy: always
    restart: unless-stopped

    ports:
      - "8000:8000"  # HTTP + WebSocket (Nginx -> multi-worker Daphne)

    env_file:
      - .env

    volumes:
      - ./db:/app/db           # SQLite database
      - ./config:/app/config
      - ./logs:/app/logs

    depends_on:
      redis:
        condition: service_healthy

    healthcheck:
      test: ["CMD-SHELL", "nc -z 127.0.0.1 8000"]
      interval: 60s
      timeout: 5s
      start_period: 60s
      retries: 3
```

**When to use SQLite vs PostgreSQL:**
- **SQLite**: Development, small family (3 users), <1000 transactions/month
- **PostgreSQL**: Production, multiple users, >1000 transactions/month, better performance

**📖 For more configuration options**, see `example_files/docker-compose.yml.example`

---

## 4. Local Settings Configuration

### 4.1. Create Local Settings File (Required)

Create `config/local_settings.py`:

```bash
nano config/local_settings.py
```

**For PostgreSQL (Production):**

```python
import os

# SECURITY: Generate a new secret key
# Run: python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
SECRET_KEY = 'your-random-secret-key-here-50-characters-minimum'

DEBUG = False

# Add your domain and IP addresses
ALLOWED_HOSTS = [
    'your-domain.com',
    'localhost',
    '127.0.0.1',
]

# For HTTPS (Cloudflare Tunnel or reverse proxy)
CSRF_TRUSTED_ORIGINS = [
    'https://your-domain.com',
]
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

# PostgreSQL Database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('POSTGRES_DB', 'sweetmoney'),
        'USER': os.environ.get('POSTGRES_USER', 'sweetmoney'),
        'PASSWORD': os.environ.get('POSTGRES_PASSWORD', ''),
        'HOST': os.environ.get('POSTGRES_HOST', 'postgres'),
        'PORT': os.environ.get('POSTGRES_PORT', '5432'),
        'CONN_MAX_AGE': 60,
    }
}

# Email (optional - for password reset)
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-gmail-app-password'
DEFAULT_FROM_EMAIL = 'SweetMoney <your-email@gmail.com>'

# Security Logging Level (optional)
# 0 = Disabled (default), 1 = Basic, 2 = Standard, 3 = Detailed
# SECURITY_LOG_LEVEL = 1
```

**For SQLite (Development):**

```python
import os

SECRET_KEY = 'your-random-secret-key-here-50-characters-minimum'
DEBUG = False

ALLOWED_HOSTS = [
    'your-domain.com',
    'localhost',
    '127.0.0.1',
]

CSRF_TRUSTED_ORIGINS = [
    'https://your-domain.com',
]

# SQLite Database (default - no need to configure)
# Automatically uses /app/db/db.sqlite3

# Email (optional - for password reset)
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-gmail-app-password'
DEFAULT_FROM_EMAIL = 'SweetMoney <your-email@gmail.com>'

# Security Logging Level (optional)
# 0 = Disabled (default), 1 = Basic, 2 = Standard, 3 = Detailed
# SECURITY_LOG_LEVEL = 1
```

**⚠️ Important Notes:**
- **Always change `SECRET_KEY`** to a random value (use the command above)
- **Never use `DEBUG = True`** in production
- **For Gmail**: Use [App Password](https://myaccount.google.com/apppasswords), not regular password
- **Email is optional** - only needed for password reset functionality
- **Security Logging** is optional and disabled by default (set `SECURITY_LOG_LEVEL = 1` to enable)
- **CSP Settings** are managed in `settings.py` and should NOT be modified in `local_settings.py`

**📖 For all configuration options**, see `example_files/local_settings.py.example`

---

## 5. Start SweetMoney

### 5.1. Launch the Application

```bash
docker compose up -d
```

**What happens:**
1. PostgreSQL and Redis containers start
2. Health checks verify services are ready
3. SweetMoney pulls latest image
4. Database migrations run automatically
5. Static files collected
6. Supervisord starts all processes:
   - Daphne (HTTP + WebSocket on port 8000)
   - Update Monitor
   - Celery Worker (background tasks)
   - Celery Beat (scheduled tasks)

### 5.2. Verify Installation

Wait 1-2 minutes, then:

**1. Check containers:**
```bash
docker ps
```
You should see 3 containers running:
- `sweetmoney` (contains Daphne + Celery via supervisord)
- `sweetmoney-postgres` (or 2 containers if using SQLite: `sweetmoney` + `redis`)
- `sweetmoney-redis`

**Note:** Celery runs inside the sweetmoney container - no separate containers needed!

**2. Check logs:**
```bash
docker logs sweetmoney
```
Look for:
```
[Django Channels] Using Redis channel layer at redis:6379
Daphne server started on port 8000
celery-worker: Connected to redis://redis:6379
celery-beat: Scheduler: Sending task send-daily-notification-emails
```

**3. Access the application:**
- Open browser: `http://localhost:8000`
- You should see the SweetMoney setup page

### 5.3. Initial Setup

Follow on-screen instructions:
1. Create your user account (**username + mandatory email** — the email is what you will use to log in)
2. A technical family admin (`admin_<family_name>_<NN>`) is generated automatically with the same password — it cannot log in directly and is only used for Admin Mode elevation and OTA authorizations
3. Create your family and configure the first budget period

**Since v1.7.2 login is strictly by email.** The technical admin has no email and is displayed simply as "admin".

**🎉 Installation Complete!**

---

## 6. Maintenance & Updates

### 6.1. Update to Latest Version

```bash
docker compose down
docker compose pull
docker compose up -d
```

**Note:** Data is safe in volumes (`postgres-data/`, `redis-data/`, or `db/`)

### 6.2. Backup Your Data

**PostgreSQL backup:**
```bash
# Backup
docker exec sweetmoney-postgres pg_dump -U sweetmoney sweetmoney | gzip > backup_$(date +%Y%m%d).sql.gz

# Restore
gunzip -c backup_20250123.sql.gz | docker exec -i sweetmoney-postgres psql -U sweetmoney sweetmoney
```

**SQLite backup:**
```bash
# Backup
cp -r db db_backup_$(date +%Y%m%d)

# Restore
cp -r db_backup_20250123/* db/
```

**Always backup before updates!**

### 6.3. View Logs

```bash
# Application logs
docker logs -f sweetmoney

# PostgreSQL logs
docker logs postgres

# Redis logs
docker logs redis
```

---

## Troubleshooting

### Port Already in Use

**Error:** `port is already allocated`

**Solution:** Change port in `docker-compose.yml`:
```yaml
ports:
  - "8080:8000"  # Change 8000 to 8080 (or any available port)
```

### PostgreSQL Connection Failed

**Error:** `could not connect to server`

**Solution:** Check credentials match in `docker-compose.yml` and `local_settings.py`

### Redis Connection Failed

**Error:** `Connection refused (Redis)`

**Solution:**
1. Check Redis container is running: `docker ps`
2. Verify password matches in both services
3. Check Redis logs: `docker logs sweetmoney-redis`

### WebSocket Not Working

**Error:** Real-time updates not appearing

**Solution:**
1. Verify Redis is running: `docker logs sweetmoney-redis`
2. Check Redis connection in logs: `docker logs sweetmoney | grep -i redis`
3. Ensure Daphne started correctly: `docker logs sweetmoney | grep -i daphne`
4. Check browser console for WebSocket errors (F12 → Console tab)

---

## Monitoring Celery (Background Tasks)

SweetMoney uses Celery for scheduled notifications (daily emails, budget alerts, etc.). Celery runs inside the sweetmoney container via supervisord.

### Check Celery Status

```bash
# Check all supervisord processes (including Celery)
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
# All logs (includes Celery)
docker logs sweetmoney | grep -i celery

# Filter for worker only
docker logs sweetmoney | grep celery-worker

# Filter for beat (scheduler) only
docker logs sweetmoney | grep celery-beat
```

### Inspect Celery Tasks

```bash
# Check active tasks
docker exec sweetmoney celery -A wimm_project inspect active

# Check scheduled tasks
docker exec sweetmoney celery -A wimm_project inspect scheduled

# Check registered tasks
docker exec sweetmoney celery -A wimm_project inspect registered
```

**Note:** For complete Celery documentation, see [CELERY.md](CELERY.md)

---

## Quick Reference Commands

```bash
# Start application
docker compose up -d

# Stop application
docker compose down

# Restart application
docker restart sweetmoney

# View logs (real-time)
docker logs -f sweetmoney

# Update to latest version
docker compose down && docker compose pull && docker compose up -d

# Backup database (PostgreSQL)
docker exec sweetmoney-postgres pg_dump -U sweetmoney sweetmoney > backup.sql

# Backup database (SQLite)
cp -r db db_backup_$(date +%Y%m%d)

# Access Django shell (for debugging)
docker exec -it sweetmoney python manage.py shell

# Run migrations manually (usually automatic)
docker exec sweetmoney python manage.py migrate

# Check Celery status (background tasks)
docker exec sweetmoney supervisorctl status

# View Celery logs
docker logs sweetmoney | grep celery
```

**Note**: SweetMoney uses a family-based permission system. Users must be created through the web interface at `/setup/` (first user) or via the user management page (additional users). The Django `createsuperuser` command is not compatible with this system.

---

## Architecture Overview (Optimal)

```
┌─────────────────────────────────────────────────┐
│           Client Browser (HTTPS/WSS)            │
└──────────────────────┬──────────────────────────┘
                       │
        ┌──────────────▼───────────────────────┐
        │   Cloudflare Tunnel / Reverse Proxy  │
        │   - SSL/TLS termination              │
        │   - DDoS protection                  │
        └─────────────────┬────────────────────┘
                          │
                ┌─────────▼────────┐
                │      Daphne      │
                │      :8000       │
                │    ASGI Server   │
                │ HTTP + WebSocket │
                └────────┬─────────┘
                         │
          ┌──────────────▼──────────────┐
          │   Django Application        │
          │   - Models & Business Logic │
          │   - WebSocket Consumers     │
          │   - Django Channels (ASGI)  │
          └──────────────┬──────────────┘
                         │
           ┌─────────────┴──────────────┐
           │                            │
      ┌────▼────────┐          ┌────────▼────────┐
      │ PostgreSQL  │          │     Redis       │
      │ (Database)  │          │(Channel Layer)  │
      │             │          │  & Celery Broker│
      │ OR SQLite   │          │                 │
      │ for dev     │          │ Recommended for │
      └─────────────┘          │ production      │
                              └────────┬─────────┘
                                       │
                              ┌────────▼────────┐
                              │   Celery Worker │
                              │ (Background     │
                              │  Tasks/Emails)  │
                              └─────────────────┘
                                       │
                              ┌────────▼────────┐
                              │  Celery Beat    │
                              │ (Scheduler -    │
                              │  runs nightly)  │
                              └─────────────────┘
```

**Components:**
- **Cloudflare Tunnel**: HTTPS termination and DDoS protection
- **Daphne** (port 8000): ASGI server handling both HTTP and WebSocket on single port
- **Django Channels**: ASGI framework for async communication and WebSocket support
- **PostgreSQL**: Production database (or SQLite for development)
- **Redis**: Channel layer for WebSocket + Celery broker for background tasks
- **Celery Worker**: Processes background tasks (sending emails, creating notifications)
- **Celery Beat**: Scheduler that triggers daily tasks (midnight notification emails)

---

## Support & Resources

### Documentation
- **Configuration Reference:** `example_files/local_settings.py.example`
- **Docker Compose Examples:** `example_files/docker-compose.yml.example`
- **Security Documentation:** `DOC/security/` directory
- **Celery Background Tasks:** [CELERY.md](CELERY.md) - Scheduled notifications

### Getting Help
- **GitHub Issues:** Report bugs and request features
- **Logs:** Always check `docker logs sweetmoney` for errors

### Version Information
- **Image Tags:**
  - `latest-amd64` - Intel/AMD processors (x86_64)
  - `latest-arm64` - ARM processors (Raspberry Pi, Apple Silicon)

---

**🎉 Enjoy SweetMoney!**

If you find this project useful, please ⭐ star the repository on GitHub!

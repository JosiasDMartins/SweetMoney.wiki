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
# DJANGO SETTINGS
# ----------------------------------------------------------------------------
# SECURITY: Generate a new secret key
# Run: python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
SECRET_KEY=change-this-to-a-random-secret-key-in-production

# Debug mode (NEVER true in production!)
DEBUG=false

# Allowed hosts (comma-separated)
ALLOWED_HOSTS=localhost,127.0.0.1,your-domain.com

# CSRF trusted origins (comma-separated, with protocol)
CSRF_TRUSTED_ORIGINS=https://your-domain.com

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
# STARTUP AUTOMATION
# ----------------------------------------------------------------------------
AUTO_MIGRATE=true
AUTO_COLLECTSTATIC=true

# ----------------------------------------------------------------------------
# EMAIL SETTINGS (optional - for password reset)
# ----------------------------------------------------------------------------
EMAIL_BACKEND=smtp
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=true
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-gmail-app-password
DEFAULT_FROM_EMAIL=SweetMoney <your-email@gmail.com>
```

**⚠️ IMPORTANT - Change these values:**
1. **SECRET_KEY**: Generate a new random key
2. **POSTGRES_PASSWORD**: Strong database password
3. **REDIS_PASSWORD**: Strong Redis password
4. **ALLOWED_HOSTS**: Add your domain name
5. **CSRF_TRUSTED_ORIGINS**: Add your HTTPS domain
6. **Email settings**: Only if you need password reset functionality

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

  # Redis (required for production WebSocket scaling)
  redis:
    container_name: sweetmoney-redis
    image: redis:7-alpine
    restart: unless-stopped

    volumes:
      - ./redis-data:/data

    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}

    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  # SweetMoney Application
  sweetmoney:
    container_name: sweetmoney
    image: josiasdmartins/sweetmoney:latest-amd64  # or latest-arm64 for Raspberry Pi
    pull_policy: always
    restart: unless-stopped

    ports:
      - "8000:8000"  # HTTP + WebSocket (Daphne handles both)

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
      test: ["CMD", "python", "/app/healthcheck.py"]
      interval: 30s
      timeout: 10s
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
# DJANGO SETTINGS
SECRET_KEY=change-this-to-a-random-secret-key-in-production
DEBUG=false
ALLOWED_HOSTS=localhost,127.0.0.1,your-domain.com
CSRF_TRUSTED_ORIGINS=https://your-domain.com

# REDIS (Channel Layer)
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=change-this-redis-password

# STARTUP AUTOMATION
AUTO_MIGRATE=true
AUTO_COLLECTSTATIC=true
```

**2. Use this simplified `docker-compose.yml`:**

```yaml
services:
  # Redis (still recommended even with SQLite)
  redis:
    container_name: sweetmoney-redis
    image: redis:7-alpine
    restart: unless-stopped

    volumes:
      - ./redis-data:/data

    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}

    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  # SweetMoney Application
  sweetmoney:
    container_name: sweetmoney
    image: josiasdmartins/sweetmoney:latest-amd64
    pull_policy: always
    restart: unless-stopped

    ports:
      - "8000:8000"  # HTTP + WebSocket

    env_file:
      - .env

    volumes:
      - ./db:/app/db           # SQLite database
      - ./config:/app/config
      - ./logs:/app/logs

    depends_on:
      redis:
        condition: service_healthy
```

**When to use SQLite vs PostgreSQL:**
- **SQLite**: Development, single user, <1000 transactions/month
- **PostgreSQL**: Production, multiple users, >1000 transactions/month, better performance

**📖 For more configuration options**, see `example_files/docker-compose.yml.example`

---

## 4. Local Settings Configuration

### 4.1. Create Local Settings File (Optional)

The `local_settings.py` file is **optional** for basic deployments. Most configuration is now in the `.env` file.

**Create `config/local_settings.py` only if you need:**
- Advanced Django settings
- Content Security Policy (CSP) configuration
- Custom database connection pooling
- Email backend customization

**Minimal configuration (if needed):**

```bash
nano config/local_settings.py
```

```python
import os

# For HTTPS (when using Cloudflare Tunnel or reverse proxy)
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

# PostgreSQL Connection Pooling (optional)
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
```

**Note:** All sensitive settings (SECRET_KEY, passwords, etc.) should be in `.env`, not in `local_settings.py`.

**📖 For advanced configuration**, see `example_files/local_settings.py.example`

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
6. Daphne starts (HTTP + WebSocket on port 8000)

### 5.2. Verify Installation

Wait 1-2 minutes, then:

**1. Check containers:**
```bash
docker ps
```
You should see 3 containers running:
- `sweetmoney` (or 2 if using SQLite: `sweetmoney` + `redis`)
- `sweetmoney-postgres`
- `sweetmoney-redis`

**2. Check logs:**
```bash
docker logs sweetmoney
```
Look for:
```
[Django Channels] Using Redis channel layer at redis:6379
Daphne server started on port 8000
```

**3. Access the application:**
- Open browser: `http://localhost:8000`
- You should see the SweetMoney setup page

### 5.3. Initial Setup

Follow on-screen instructions:
1. Create your family account
2. Set up admin user
3. Configure first budget period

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

# Access Django shell
docker exec -it sweetmoney python manage.py shell

# Run migrations manually
docker exec sweetmoney python manage.py migrate

# Create superuser
docker exec -it sweetmoney python manage.py createsuperuser
```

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
      │             │          │                 │
      │ OR SQLite   │          │ Recommended for │
      │ for dev     │          │ production      │
      └─────────────┘          └─────────────────┘
```

**Components:**
- **Cloudflare Tunnel**: HTTPS termination and DDoS protection
- **Daphne** (port 8000): ASGI server handling both HTTP and WebSocket on single port
- **Django Channels**: ASGI framework for async communication and WebSocket support
- **PostgreSQL**: Production database (or SQLite for development)
- **Redis**: Channel layer for WebSocket message passing (recommended for production)

---

## Support & Resources

### Documentation
- **Configuration Reference:** `example_files/local_settings.py.example`
- **Docker Compose Examples:** `example_files/docker-compose.yml.example`
- **Security Documentation:** `DOC/security/` directory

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

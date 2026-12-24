# SweetMoney

**Personal Finance Management System for Families**

SweetMoney is a self-hosted web application designed to help families manage their finances collaboratively. Built with Django and modern web technologies, it provides real-time synchronization, comprehensive budgeting tools, and detailed financial insights.

---

## Overview

SweetMoney enables families to:
- **Track Income & Expenses**: Categorize and monitor all financial transactions
- **Budget Management**: Create and follow monthly budgets with real-time tracking
- **Collaborative**: Multiple family members can access and update finances simultaneously
- **Real-time Updates**: WebSocket-powered live synchronization across all devices
- **Goal Tracking**: Set and monitor financial goals
- **Reports & Analytics**: Visualize spending patterns and financial health

---

## Key Features

### 💰 Financial Management
- Multi-currency support
- Income and expense tracking
- Recurring transactions
- Category-based organization
- Payment method tracking
- **Credit Cards** — dashboard cards with due-day billing cycles (v1.7.2, see [CREDIT_CARDS.md](CREDIT_CARDS.md))

### 📊 Budgeting & Planning
- Monthly budget periods
- Budget vs. actual comparison
- Category-level budget allocation
- Overspending alerts
- Historical budget analysis

### 👥 Family Collaboration
- Multi-user support
- Role-based permissions
- Real-time synchronization
- **Smart notifications** for overdue payments and budget alerts
- Shared financial visibility

### 📈 Reports & Insights
- Spending by category
- Income vs. expenses
- Monthly trends
- Budget performance
- Custom date ranges

### 🔒 Security & Privacy
- Self-hosted deployment
- Encrypted passwords
- Content Security Policy (CSP)
- Rate limiting protection
- Audit logging

### 🔔 Smart Notifications
- **Overdue payment alerts** - Automatic notifications for unpaid expenses
- **Budget warnings** - Get notified when spending exceeds budget limits
- **Daily email summaries** - Optional daily digest of pending notifications
- **Real-time alerts** - Instant in-app notifications when actions are needed
- **Configurable per user** - Each family member can set their preferences

**How Notifications Work:**

SweetMoney uses an intelligent notification system that runs automatically in the background:

1. **Real-time Notifications**: Appear instantly in the app when someone creates an expense or you exceed a budget
2. **Daily Email Digest**: At midnight, the system sends an email summary of all pending notifications
3. **Smart Retry**: Failed email deliveries are automatically retried
4. **Per-User Preferences**: Each family member can choose which notifications they receive

**Notification Types:**
| Type | Description | When Sent |
|------|-------------|-----------|
| Overdue Expense | Payment is past due | Daily at midnight + when overdue |
| Over Budget | Category spending exceeded | Daily at midnight + when exceeded |
| Low Budget | Budget running low (80%) | Daily at midnight |
| New Expense | Someone added an expense | Instant (real-time) |
| System Updates | Important system changes | Instant |

---

**Advanced Configuration:**
For detailed notification settings and Celery documentation, see [CELERY.md](CELERY.md).

---

## Technology Stack

**Backend:**
- Django 6.x (Python web framework)
- Django Channels (WebSocket support)
- Celery Worker + Beat (unified background task queue & scheduler)
- PostgreSQL or SQLite (database)
- Redis (channel layer, cache/sessions & Celery broker)

**Frontend:**
- JavaScript (vanilla)
- TailwindCSS (UI framework)
- Chart.js (data visualization)
- WebSocket (real-time updates)

**Infrastructure:**
- Docker & Docker Compose
- Nginx (reverse proxy, load balancer & direct static file serving)
- Multi-worker Daphne (ASGI server, `DAPHNE_WORKERS`, default `2`)
- Supervisord (process manager)
- Unified Celery (Worker + Beat)
- Cloudflare Tunnel support

---

## Quick Start

1. **Prerequisites**: Docker and Docker Compose installed
2. **Setup**: Follow the [Installation Guide](Installation-guide)
3. **Deploy**: ~15 minutes to production-ready installation
4. **Access**: Web interface at `http://localhost:8000`

---

## Documentation

- **[Installation Guide](Installation-guide)** - Complete setup instructions
- **[Configuration](../example_files/)** - Configuration examples and templates
- **[Security](../security/)** - Security documentation and best practices
- **[Timezone Support](TIMEZONE.md)** - Per-user timezone configuration and date handling
- **[Shopping Lists](SHOP_LISTS.md)** - Collaborative shopping lists, clone draft mode, and role-based access
- **[Multi-Currency](MULTI_CURRENCY.md)** - Currency silos (default + up to 2 secondary), family isolation, and update script
- **[Investments](INVESTMENTS.md)** - Investment add-in architecture (plugins), events history, and dashboard
- **[Realtime Broadcasts](REALTIME_BROADCASTS.md)** - WebSocket message-type catalog, emitters, client handlers, and the v1.8.1 per-screen audit
- **[PWA](PWA.md)** - Progressive Web App: dynamic manifest, service worker, caching, versioning, and installed-app auto-update

---

## Architecture

```
┌──────────────────┐
│   Web Browser    │ ← Users access via HTTPS
└────────┬─────────┘
         │
    ┌────▼────┐
    │  Nginx  │ ← Reverse proxy (:8000, direct /static/ + gzip_static)
    └────┬────┘
         │ least_conn (HTTP + WebSocket)
  ┌──────┴──────────────┐
  │ Daphne Workers      │ ← ASGI pool (127.0.0.1:8001..800N, default 2)
  │ (Django / Channels) │
  └──────┬──────┬───────┘
         │      │
┌────────▼──┐ ┌─▼──────────────────────────────┐
│ Postgres/ │ │ Redis                          │ ← Channel Layer, Cache/Sessions & Celery broker
│  SQLite   │ └──────────────┬─────────────────┘
└───────────┘                │
                   ┌─────────▼─────────┐
                   │  Celery (unified) │ ← Worker + Beat (--pool=solo --concurrency=1)
                   │  emails / sync    │    (daily emails, Amazon sync, async tasks)
                   └───────────────────┘
```

---

## System Requirements

**Minimum:**
- 1 CPU core
- 1GB RAM
- 2GB disk space
- Docker 20.10+

**Recommended (Production):**
- 2+ CPU cores
- 2GB RAM
- 10GB disk space
- PostgreSQL database
- Redis for WebSocket and Celery (background tasks)

---

## Deployment Options

### Database
- **SQLite**: Development, single user
- **PostgreSQL**: Production, multiple users (recommended)

### Reverse Proxy
- **Cloudflare Tunnel**: Zero-config HTTPS (recommended)
- **Traefik**: Self-hosted reverse proxy with automatic SSL
- **Caddy**: Simple reverse proxy with automatic HTTPS

### Platform
- **x86_64**: Intel/AMD processors (`latest-amd64`)
- **ARM64**: Raspberry Pi, Apple Silicon (`latest-arm64`)

---

## License

This project is open-source software. Check the repository for license details.

---

## Support

- **Issues**: Report bugs via GitHub Issues
- **Logs**: Check `docker logs sweetmoney` for troubleshooting
- **Documentation**:
  - [Installation Guide](Installation-guide) - Complete setup instructions
  - [CELERY.md](CELERY.md) - Background tasks and notifications
  - [Configuration](../example_files/) - Configuration examples and templates

---

## Getting Started

Ready to take control of your family finances?

👉 **[Start with the Installation Guide](Installation-guide)**

---

**Built with ❤️ for families who want financial transparency and control**

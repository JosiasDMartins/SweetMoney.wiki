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
- Activity notifications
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

---

## Technology Stack

**Backend:**
- Django 5.x (Python web framework)
- Django Channels (WebSocket support)
- PostgreSQL or SQLite (database)
- Redis (channel layer)

**Frontend:**
- JavaScript (vanilla)
- Bootstrap 5 (UI framework)
- Chart.js (data visualization)
- WebSocket (real-time updates)

**Infrastructure:**
- Docker & Docker Compose
- Daphne (ASGI server)
- Cloudflare Tunnel support

---

## Quick Start

1. **Prerequisites**: Docker and Docker Compose installed
2. **Setup**: Follow the [Installation Guide](Installation%20Guide.md)
3. **Deploy**: ~15 minutes to production-ready installation
4. **Access**: Web interface at `http://localhost:8000`

---

## Documentation

- **[Installation Guide](Installation%20Guide.md)** - Complete setup instructions
- **[Configuration](../example_files/)** - Configuration examples and templates
- **[Security](../security/)** - Security documentation and best practices

---

## Architecture

```
┌─────────────────┐
│  Web Browser    │ ← Users access via HTTPS
└────────┬────────┘
         │
    ┌────▼────┐
    │ Daphne  │ ← ASGI server (HTTP + WebSocket)
    │  :8000  │
    └────┬────┘
         │
┌────────▼────────┐
│ Django App      │ ← Business logic & models
│ (Channels)      │
└────┬─────┬──────┘
     │     │
┌────▼────┐┌▼─────┐
│ Postgres││ Redis│ ← Database & Channel Layer
└─────────┘└──────┘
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
- Redis for WebSocket

---

## Deployment Options

### Database
- **SQLite**: Development, Small family
- **PostgreSQL**: Production, multiple users (recommended)

### Reverse Proxy
- **Cloudflare Tunnel**: Zero-config HTTPS (recommended)
- **Traefik**: Self-hosted reverse proxy with automatic SSL (check for Pangolin)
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
- **Documentation**: See [Installation Guide](Installation%20Guide.md) and example files

---

## Getting Started

Ready to take control of your family finances?

👉 **[Start with the Installation Guide](Installation%20Guide.md)**

---

**Built with ❤️ for families who want financial transparency and control**

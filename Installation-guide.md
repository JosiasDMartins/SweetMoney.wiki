This is a Django app, and the best and easiest way to have it working (for now) is by using Docker.
I'll keep the latest image always updated at Docker Hub, so you can just compose your app directly from there.


If you don't have Docker, proceed with the installation steps by clicking [here](https://docs.docker.com/engine/install/).


**THIS IS AN ALPHA RELEASE - BUGS MAY HAPPEN**

### 1. Backup and Settings


Always keep a backup of your DB file (SQLite file) and settings.
The settings file will need to be exposed on your host, from `vol\config` and `\vol\db`.


For more details, see section 2 - YML example file


### 2.  YML example file


The Docker image will solve all dependencies to run SweetMoney, and will start a Web Server on your host.
As a good practice, always map de settings and db folders to your host, so you can back them up and keep them safe.


docker_compose.yml example file

```
services:
  sweetmoney:
    container_name: sweetmoney
    
    # Docker image - change it to latest-arm64 if you are using a Raspberry Pi or similar
    image: josiasdmartins/sweetmoney:latest-amd64

    # Always pull latest image on `docker compose up`
    pull_policy: always

    # Expose port 8000 (change if needed)
    ports:
      - "8000:8000"

    # Environment variables (optional customization)
    environment:
      # Database path (default: /app/db/db.sqlite3)
      DB_PATH: /app/db/db.sqlite3

      # Gunicorn workers (recommended: (CPU cores × 2) + 1)
      GUNICORN_WORKERS: 4

      # Request timeout in seconds
      GUNICORN_TIMEOUT: 30

      # Run migrations on startup (default: true)
      AUTO_MIGRATE: "true"

      # Collect static files on startup (default: true)
      AUTO_COLLECTSTATIC: "true"

    # Persistent volumes
    volumes:
      # Database storage (CRITICAL - backup regularly!)
      - ./db:/app/db

      # Configuration files (local_settings.py)
      - ./config:/app/config

      # Application logs (optional but recommended)
      - ./logs:/app/logs

    # Restart policy
    restart: unless-stopped

    # Health check (optional, already configured in image)
    healthcheck:
      test: ["CMD", "python", "/app/healthcheck.py"]
      interval: 30s
      timeout: 10s
      start_period: 40s
      retries: 3

```


#### Volume configuration
It is organized by local_on_your_host:local_inside_sweetmoney

So, change the first field (before ":") to a safe place on your host.




### 3. Settings file


You'll need to manually create the settings file inside the config folder.

In my example, the settings file will be at ` /opt/docker/sweetmoney/config` on my computer.


Create a file named `local_settings.py` and paste de content below:

```python
import os

DEBUG = False
# ALLOWED_HOSTS = ['*'] #For any hosts or IPs
ALLOWED_HOSTS = [
    'your-domain.com',
    'www.your-domain.com',
    '192.168.1.100',  # Your server IP
    'localhost',
    '127.0.0.1',
]

# CSRF protection - Add your domain with https:// --- Comment it if you don't have a domain
CSRF_TRUSTED_ORIGINS = [
    'https://your-domain.com',
    'https://www.your-domain.com',
]

EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-gmail-app-password'  # password / app-password (Google and O365 need an app-password)
DEFAULT_FROM_EMAIL = 'SweetMoney <your-email@gmail.com>'
```






If you are planning to access it directly by IP or localhost, just comment CSRF_TRUSTED_ORIGINS: `#CSRF_TRUSTED_ORIGINS = ['your_domain.com']`


### 4. Docker compose


Now, run:
`docker compose -f docker_compose.yml up -d`


Wait for about 1-2 minutes, open your brownser and try to access the application `127.0.0.1:8000` (change the port according to your compose file)


Now, it's just a matter of follow the setup instructions.


### 5. Update

`docker stop sweetmoney && docker rm sweetmoney && docker compose -f docker_compose.yml up -d --pull always`

Enjoy SweetMoney
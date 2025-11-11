This is a Django app, and the best and easiest way to have it working (for now) is by using Docker.
I'll keep the latest image always updated at Docker Hub, so you can just compose your app directly from there.


If you don't have Docker, proceed with the installation steps by clicking [here](https://docs.docker.com/engine/install/).


**THIS IS AN ALPHA RELEASE - BUGS MAY HAPPEN**

1. Backup and Settings


Always keep a backup of your DB file (SQLite file) and settings.
The settings file will need to be exposed on your host, from `vol\config` and `\vol\db`.


For more details, see section 2 - YML example file


2.  YML example file


The Docker image will solve all dependencies to run SweetMoney, and will start a Web Server on your host.
As a good practice, always map de settings and db folders to your host, so you can back them up and keep them safe.


docker_compose.yml example file

```
services:
  sweetmoney:
    container_name: sweetmoney


    # Docker image - change it to latest-arm64 if you are using a Raspberry Pi or similar
    image: josiasdmartins/sweetmoney:latest-amd64


    #Port mapping - 8000 (left one) is the exposed port on your host. Change it as necessary.
    ports:
      - "8000:8000"


    # Database - don't change it
    environment:
      DB_PATH: /vol/db/db.sqlite3


    # Volumes - change it as needed
    volumes:
      - ./db/:/vol/db
      - ./config:/vol/config


    # Restart in case of failure
    restart: always
```


* Volume configuration
> *It is organized by local_on_your_host:local_inside_sweetmoney
> So, change the first field (before ":") to a safe place on your host.




3. Settings file


You'll need to manually create the settings file inside the config folder.
In my example, the settings file will be at ` /opt/docker/sweetmoney/config` on my computer.


Create a file named `local_settings.py` and paste de content below:

```python
import os

DEBUG = False

CSRF_TRUSTED_ORIGINS = ['your_domain.com']

ALLOWED_HOSTS = os.environ.get('ALLOWED_HOSTS', '*').split(',')
```






If you are planning to access it directly by IP or localhost, just comment CSRF_TRUSTED_ORIGINS: `#CSRF_TRUSTED_ORIGINS = ['your_domain.com']`


4. Docker compose


Now, run:
`docker compose -f docker_compose.yml up -d`


Wait for about 1-2 minutes, open your brownser and try to access the application `127.0.0.1:8000` (change the port according to your compose file)


Now, it's just a matter of follow the setup instructions.


5. Update

`docker stop sweetmoney && docker rm sweetmoney && docker compose -f docker_compose.yml up -d --pull always`

Enjoy SweetMoney
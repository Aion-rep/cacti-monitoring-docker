# Cacti Monitoring with Docker 

## Project Overview

This project demonstrates a **complete deployment of Cacti (network monitoring tool)** using Docker, including:

* Containerized Cacti (Web + Database)
* SNMP-based monitoring (Linux host)
* Poller automation (cron)
* Graph visualization
---

## Tech Stack

* Docker & Docker Compose
* Apache + PHP (Cacti Web)
* MariaDB (Database)
* SNMP (Monitoring Protocol)
* Linux (Ubuntu)

---

## Architecture

```text
                ┌───────────────┐
                │   Web Browser │
                └──────┬────────┘
                       │ HTTP (8080)
                       ▼
            ┌──────────────────────┐
            │   Cacti Web (Docker) │
            │ Apache + PHP         │
            └────────┬─────────────┘
                     │
                     ▼
            ┌──────────────────────┐
            │   MariaDB (Docker)   │
            └────────┬─────────────┘
                     │
                     ▼
            ┌──────────────────────┐
            │   Linux Host (SNMP)  │
            └──────────────────────┘
```

## Prerequisites

* Ubuntu / Linux system
* Root or sudo access
* Internet connection
* Open ports:

  * `8080` → Web UI
  * `161/udp` → SNMP

---

# STEP 1 — Install Docker

```bash
sudo apt update
sudo apt install docker.io docker-compose-plugin -y
sudo systemctl enable docker
sudo systemctl start docker
```

### Fix permissions:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Verify

```bash
docker ps
```

### Common Issue

```text
permission denied while connecting to docker.sock
```

### Fix

```bash
newgrp docker
```

# STEP 2 — Create Project Directory

```bash
mkdir -p ~/cacti-docker
cd ~/cacti-docker
```

# STEP 3 — Create docker-compose.yml

```bash
nano docker-compose.yml
```

```yaml
version: '3.8'

services:
  db:
    image: mariadb:10.6
    container_name: cacti_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: cacti
      MYSQL_USER: cacti
      MYSQL_PASSWORD: cacti123
    volumes:
      - db_data:/var/lib/mysql

  web:
    image: php:8.1-apache
    container_name: cacti_web
    restart: always
    ports:
      - "8080:80"
    depends_on:
      - db
    volumes:
      - ./cacti:/var/www/html

volumes:
  db_data:
```

### Common Issue

```text
docker-compose: command not found
```

### Fix

```bash
sudo apt install docker-compose-plugin
```

# STEP 4 — Start Containers

```bash
docker compose up -d
```

### Verify

```bash
docker ps
```

# STEP 5 — Download Cacti

```bash
wget https://www.cacti.net/downloads/cacti-latest.tar.gz
tar -xvzf cacti-latest.tar.gz
mv cacti-* cacti
```

# STEP 6 — Import Database

```bash
docker exec -i cacti_db mysql -u root -prootpass cacti < ~/cacti-docker/cacti/cacti.sql
```

### Common Issue

```text
No such file or directory
```

### Fix

Use correct path:

```bash
/home/USER/cacti-docker/cacti/cacti.sql
```

# STEP 7 — Configure Database Connection

```bash
docker exec -it cacti_web bash
nano /var/www/html/include/config.php
```

```php
$database_type     = 'mysql';
$database_default  = 'cacti';
$database_hostname = 'db';
$database_username = 'cacti';
$database_password = 'cacti123';
```

### Common Issue

```text
FATAL: Database connection failed
```

### Fix

* Use hostname `db` (NOT localhost)
* Match credentials

---

# STEP 8 — Access Web Interface

```text
http://YOUR-IP:8080/
```

### Common Issue

```text
404 Not Found
```

### Fix

Use:

```text
http://IP:8080/
```

NOT:

```text
/cacti
```

# STEP 9 — Login

```text
Username: admin
Password: admin
```

# STEP 10 — Fix PHP (CRITICAL)

```bash
docker exec -it cacti_web bash
nano /usr/local/etc/php/php.ini
```

```ini
date.timezone = Asia/Dhaka
session.save_path = "/tmp"
memory_limit = 512M
max_execution_time = 120
```

```bash
docker restart cacti_web
```

### Common Issue

```text
Installer stuck / page not loading
```

### Fix

```ini
session.save_path = "/tmp"
```

# STEP 11 — Fix MySQL Timezone

```bash
docker exec -i cacti_db mysql_tzinfo_to_sql /usr/share/zoneinfo | \
docker exec -i cacti_db mysql -u root -prootpass mysql
```

# STEP 12 — Fix MariaDB Crash

```bash
docker exec -it cacti_db bash
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

```ini
innodb_buffer_pool_size = 256M
```

```bash
docker restart cacti_db
```

### Common Issue

```text
Container restarting continuously
```

### Cause:

```text
Too high memory value (e.g., 8G)
```

# STEP 13 — Install SNMP

```bash
sudo apt install snmp snmpd -y
```

# STEP 14 — Configure SNMP

```bash
sudo nano /etc/snmp/snmpd.conf
```

```conf
agentAddress udp:0.0.0.0:161
rocommunity public 0.0.0.0/0

sysLocation "Lab"
sysContact "Admin"

load 12 10 5
disk /
includeAllDisks 10%
proc sshd

---

# STEP 15 — Fix SNMP Service

```bash
sudo mkdir -p /etc/systemd/system/snmpd.service.d
sudo nano /etc/systemd/system/snmpd.service.d/override.conf
```

```ini
[Service]
ExecStart=
ExecStart=/usr/sbin/snmpd -f -Lo udp:0.0.0.0:161
User=root
Group=root
```

```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl restart snmpd
```

---

### Common Issue

Wrong file:

```text
/etc/snmp/snmp.conf 
```

Correct:

```text
/etc/snmp/snmpd.conf 
```

---

# STEP 16 — Test SNMP

```bash
snmpwalk -v2c -c public localhost
```

---

# STEP 17 — Add Device in Cacti

* Console → Devices → Add
* Template: Linux Machine
* SNMP v2c

---

# STEP 18 — Create Graphs

Select:

* CPU
* Memory
* Disk
* Interface

---

# STEP 19 — Configure Poller

```bash
crontab -e
```

```bash
*/5 * * * * docker exec -i cacti_web php /var/www/html/poller.php > /dev/null 2>&1
```

---

### Common Issue

```text
cron not found inside container
```

### Fix

Use **host cron (best practice)**

---

# STEP 20 — View Graphs

```text
Graphs → Default Tree
```

Wait 5–10 minutes

---

# Verification Checklist

* [ ] Web UI accessible
* [ ] Database connected
* [ ] SNMP working
* [ ] Poller running
* [ ] Graphs showing

---

# Cleanup

```bash
docker compose down -v
```

# Useful Commands

```bash
docker ps
docker logs cacti_web
docker logs cacti_db
docker exec -it cacti_web bash
docker exec -it cacti_db mysql -u root -prootpass
```

# Best Practices

* Use `.env` for credentials
* Restrict SNMP access (avoid `0.0.0.0/0`)
* Monitor container logs
* Use persistent volumes
* Backup database regularly

---
## Author

Md. Qudrat-E-Alahi Majumder
Linux | Networking | Docker





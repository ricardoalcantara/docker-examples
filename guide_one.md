# Docker Setup Guide: Landing Page + Nginx Proxy Manager

## Overview
This guide covers setting up a landing page with Nginx Proxy Manager for reverse proxy and SSL management.

## Prerequisites
- Docker installed
- Docker Compose installed
- WSL2 (if on Windows)

## Directory Structure

```
~/docker/
├── landing-page/
│   └── docker-compose.yaml
└── nginx-proxy-maneger/
    ├── docker-compose.yaml
    ├── data/
    └── letsencrypt/
```

## Configuration Files

### landing-page/docker-compose.yaml

```yaml
version: '3.8'

services:
  site-frontend:
    image: nginx:alpine
    container_name: landing-page
    restart: always
    ports:
      - '18080:80'
    networks:
      - proxy-network

networks:
  proxy-network:
    external: true
```

### nginx-proxy-maneger/docker-compose.yaml

```yaml
version: '3.8'

volumes:
  data:
  letsencrypt:

services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81'
      - '443:443'
    volumes:
      - data:/data
      - letsencrypt:/etc/letsencrypt
    networks:
      - proxy-network

networks:
  proxy-network:
    external: true
```

## Step-by-Step Setup

### 1. Navigate to Docker Directory

```bash
cd ~/docker/landing-page
```

### 2. Create External Network

Both services require a shared network called `proxy-network`. Create it first:

```bash
docker network create proxy-network
```

**Output:**
```
2852fea02baec7708a036e87aac1a1fdb6d2548edb48c30b762400dffdee7549
```

Verify the network was created:

```bash
docker network list
```

**Output:**
```
NETWORK ID     NAME            DRIVER    SCOPE
c724ad10ec5a   bridge          bridge    local
2852fea02bae   proxy-network   bridge    local
...
```

### 3. Deploy Landing Page

```bash
docker compose up -d
```

**Output:**
```
[+] Running 1/1
 ✔ Container landing-page Created
```

Verify the container is running:

```bash
docker compose ps
```

**Output:**
```
NAME           IMAGE          STATUS         PORTS
landing-page   nginx:alpine   Up X seconds   0.0.0.0:18080->80/tcp
```

### 4. Deploy Nginx Proxy Manager

Navigate to the nginx-proxy-manager directory:

```bash
cd ../nginx-proxy-maneger
```

Pull the latest image:

```bash
docker compose pull
```

**Output:**
```
[+] Pulling...
 ✔ Image jc21/nginx-proxy-manager:latest Pulled
```

Start the service:

```bash
docker compose up -d
```

**Output:**
```
[+] Running 1/1
 ✔ Container nginx-proxy-maneger-app-1 Created
```

### 5. Verify Nginx Proxy Manager Startup

Check the logs to ensure successful initialization:

```bash
docker compose logs -f
```

**Key output indicators (press Ctrl+C to exit):**
```
app-1  | ❯ Starting nginx ...
app-1  | ❯ Starting backend ...
app-1  | [Migrate] › info Current database version: none
app-1  | [Migrate] › info [initial-schema] Migrating Up...
...
app-1  | [Setup] › info Default settings added
app-1  | [Global] › info Backend PID 183 listening on port 3000 ...
```

## Accessing Your Services

### Landing Page
- **URL:** http://localhost:18080
- Direct access to nginx container

### Nginx Proxy Manager
- **Admin Interface:** http://localhost:81
- **HTTP:** Port 80
- **HTTPS:** Port 443

**Default Login (first time):**
- Email: `admin@example.com`
- Password: `changeme`

**⚠️ Important:** Change these credentials immediately after first login.

## Setting Up Reverse Proxy

After logging into Nginx Proxy Manager:

1. Go to "Hosts" → "Proxy Hosts"
2. Click "Add Proxy Host"
3. Configure:
   - **Domain Names:** landing-page.localhost
   - **Scheme:** http
   - **Forward Hostname/IP:** landing-page
   - **Forward Port:** 80
   - Enable "Block Common Exploits"
4. Save

Now you can access your landing page via: http://landing-page.localhost

## Troubleshooting

### Error: "network proxy-network declared as external, but could not be found"
**Solution:** Create the network first with `docker network create proxy-network`

### Error: "ERROR: /etc/letsencrypt is not mounted!"
**Solution:** Ensure the `letsencrypt` volume is defined in docker-compose.yaml (already included in the config above)

### Container keeps restarting
**Solution:** Check logs with `docker compose logs -f` to identify the issue

## Useful Commands

```bash
# Check running containers
docker ps

# View container logs
docker compose logs -f

# Stop services
docker compose down

# Restart services
docker compose restart

# Remove everything (including volumes)
docker compose down -v
```

## Notes

- The landing page volume mapping to `/root/site` is commented out in the config. Uncomment and create the directory if you want to serve custom HTML files.
- Nginx Proxy Manager data persists in named Docker volumes
- The `proxy-network` allows containers to communicate using their service/container names

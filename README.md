# Docker Services Setup

This repository contains Docker Compose configurations for running a landing page with Nginx Proxy Manager.

## Services

- **Landing Page** - Nginx Alpine container serving on port 18080
- **Nginx Proxy Manager** - Web-based reverse proxy management with SSL support

## Quick Start

See the complete setup guide: [Guide One - Step-by-Step Setup](./guide_one.md)

## Structure

```
.
├── landing-page/
│   └── docker-compose.yaml
├── nginx-proxy-maneger/
│   └── docker-compose.yaml
├── guide_one.md           # Detailed setup instructions
└── README.md              # This file
```

## Prerequisites

- Docker
- Docker Compose

## Access Points

- Landing Page: http://localhost:18080
- Nginx Proxy Manager: http://localhost:81
- Proxied Landing Page: http://landing-page.localhost (after configuration)

For detailed setup instructions, troubleshooting, and configuration steps, refer to [guide_one.md](./guide_one.md).

# OmniRoute — Podman Deployment

A self-hosted OmniRoute deployment managed with Podman Compose.

This repository contains the deployment configuration for running OmniRoute locally, with persistent application data and straightforward image updates.

## Overview

| Component | Configuration |
|---|---|
| Container runtime | Podman |
| Orchestration | podman-compose |
| Image | `diegosouzapw/omniroute:latest` |
| Container name | `omniroute` |
| Application port | `20128` |
| Network binding | `127.0.0.1` |
| Persistent storage | `./data:/app/data` |
| Restart policy | `unless-stopped` |

## Project Structure

```text
omniroute/
├── compose.yaml       # Container orchestration
├── .env               # Deployment environment variables
├── .gitignore         # Excluded files and secrets
├── README.md
└── data/              # Persistent application data (not tracked)
```

## Prerequisites

- Fedora Linux
- Podman
- podman-compose
- Git

Check your installation:

```bash
podman --version
podman compose version
git --version
```

## Configuration

Create the `.env` file in the project root:

```dotenv
# Container image
OMNIROUTE_IMAGE=docker.io/diegosouzapw/omniroute:latest

# Network
OMNIROUTE_PORT=20128
OMNIROUTE_BIND=127.0.0.1

# Runtime
OMNIROUTE_MEMORY_MB=1024
NODE_OPTIONS=--max-old-space-size=1024
NODE_ENV=production

# Security
REQUIRE_API_KEY=true
```

Restrict access to the environment file:

```bash
chmod 600 .env
```

The application data and provider credentials are managed separately in the persistent `data/` directory.

## Deployment

Start OmniRoute:

```bash
podman compose up -d
```

Check container status:

```bash
podman compose ps
```

View application logs:

```bash
podman compose logs -f
```

Access the local instance:

```text
http://localhost:20128
```

## Updating

Pull the latest image and recreate the container:

```bash
podman compose pull
podman compose up -d
```

Check the running version and logs:

```bash
podman inspect omniroute --format '{{.Config.Image}}'
podman compose logs --tail 100
```

## Maintenance

**Restart**

```bash
podman compose restart
```

**Stop**

```bash
podman compose down
```

**Start again**

```bash
podman compose up -d
```

**Follow logs**

```bash
podman compose logs -f omniroute
```

## Backup and Restore

Application data is persisted in `./data`, independently of the container lifecycle.

Create a backup:

```bash
tar -czf "omniroute-backup-$(date +%F-%H%M).tar.gz" data/
```

Restore from a backup:

```bash
podman compose down

tar -xzf omniroute-backup.tar.gz

podman compose up -d
```

Keep backups outside the Git repository.

## Security

- API key enforcement is enabled through `REQUIRE_API_KEY=true`.
- The application is bound to localhost and is not directly exposed to the network.
- `.env` must never be committed.
- Application data and provider credentials must never be committed.
- SSH authentication is recommended for GitHub operations.

## Git

Clone the repository:

```bash
git clone git@github.com:hamza-hadj-aissa/omniroute.git
cd omniroute
```

Update the repository:

```bash
git pull origin main
```

Commit deployment changes:

```bash
git add compose.yaml README.md .gitignore
git commit -m "Update deployment configuration"
git push origin main
```

## Notes

This repository manages the container deployment, not OmniRoute's application source code.

Persistent configuration, routing settings, provider credentials and application state remain in the local `data/` directory.

Image updates should be accompanied by a backup before major upgrades, especially when database migrations are involved.

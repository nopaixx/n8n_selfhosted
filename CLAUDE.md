# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Self-hosted n8n (workflow automation) deployment using Docker Compose with PostgreSQL backend. Local access only (no reverse proxy).

## Architecture

- **n8n**: Main application container (`n8nio/n8n:latest`) on port 5678
- **PostgreSQL 16**: Database backend, with healthcheck-based dependency
- **Volumes**: `n8n_data` (workflows/credentials), `postgres_data` (database)
- **Workflows**: JSON exports stored in `workflows/` for version control

## Commands

```bash
# Start services
DOCKER_API_VERSION=1.43 docker compose up -d

# Stop services
DOCKER_API_VERSION=1.43 docker compose down

# View logs
DOCKER_API_VERSION=1.43 docker compose logs -f n8n

# Restart n8n (needed after importing workflows via API)
DOCKER_API_VERSION=1.43 docker compose restart n8n

# Update n8n to latest version
DOCKER_API_VERSION=1.43 docker compose pull && DOCKER_API_VERSION=1.43 docker compose up -d

# Backup database
DOCKER_API_VERSION=1.43 docker compose exec postgres pg_dump -U n8n n8n > backup.sql
```

## n8n API

- Base URL: `http://localhost:5678/api/v1`
- Auth header: `X-N8N-API-KEY: <key>` (generate at http://localhost:5678/settings/api)
- Webhooks created via API require a toggle off/on from the UI or a container restart to register

## Configuration

- `.env` contains database credentials and `DOCKER_API_VERSION=1.43` (not committed to git)
- `.env.example` is the template for new setups
- `N8N_SECURE_COOKIE=false` is set because we use HTTP locally (no SSL)
- `DOCKER_API_VERSION=1.43` is required because Docker Compose v5 is newer than Docker Engine 24

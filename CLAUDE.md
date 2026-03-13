# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Self-hosted n8n (workflow automation) deployment using Docker Compose with PostgreSQL backend. Local access only (no reverse proxy).

## Architecture

- **n8n**: Main application container (`n8nio/n8n:latest`) on port 5678
- **PostgreSQL 16**: Database backend, with healthcheck-based dependency
- **Volumes**: `n8n_data` (workflows/credentials), `postgres_data` (database)

## Commands

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# View logs
docker compose logs -f n8n

# Update n8n to latest version
docker compose pull && docker compose up -d

# Backup database
docker compose exec postgres pg_dump -U n8n n8n > backup.sql
```

## Configuration

- `.env` contains database credentials (not committed to git)
- `.env.example` is the template for new setups
- `N8N_SECURE_COOKIE=false` is set because we use HTTP locally (no SSL)

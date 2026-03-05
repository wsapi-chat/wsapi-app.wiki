# WSAPI

A Go REST API for WhatsApp built on [whatsmeow](https://github.com/tulir/whatsmeow). Run multiple WhatsApp sessions behind a single HTTP API with webhook or Redis event delivery.

## Features

- **Multi-instance** — run multiple WhatsApp sessions in one process, each with its own credentials, webhook, and event filters
- **Full REST API** — 74 endpoints covering messages, groups, communities, contacts, chats, newsletters, status updates, calls, and more
- **Event delivery** — receive real-time events via webhook (HTTP POST with optional HMAC-SHA256 signing) or Redis Streams
- **Dual storage** — SQLite (zero-config) or PostgreSQL for both app state and device sessions
- **Docker ready** — single-container deployment, available on Docker Hub
- **OpenAPI documented** — complete API and event specs in `openapi/`

## Documentation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started.md) | Installation, quick-start walkthrough |
| [Instance Modes](Instance-Modes.md) | Single vs multi mode |
| [Configuration](Configuration.md) | Config file, environment variables |
| [Authentication](Authentication.md) | API key auth for admin and instance endpoints |
| [API Overview](API-Overview.md) | All 74 endpoints grouped by domain |
| [Event Delivery](Event-Delivery.md) | Webhooks, Redis Streams, event types, filtering |
| [Docker Deployment](Docker-Deployment.md) | Docker run, Compose, volumes, production tips |
| [Database Setup](Database-Setup.md) | SQLite vs PostgreSQL, two-database architecture |
| [History Sync](History-Sync.md) | Pairing history sync, on-demand retrieval |

## Quick Links

- [OpenAPI spec — REST API](../openapi/wsapi-api.yml)
- [OpenAPI spec — Events](../openapi/wsapi-events.yml)
- [Example config](../config.example.yaml)
- [Contributing guide](../CONTRIBUTING.md)
- [License (MIT)](../LICENSE)


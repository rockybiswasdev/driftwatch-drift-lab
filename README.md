# DriftWatch Drift Lab

A minimal Docker Compose project for testing DriftWatch.

## Services

| Service | Image | Port |
|---|---|---|
| Web | nginx:alpine | 8088 |
| Redis | redis:7-alpine | 6388 |

## Start

```bash
docker compose up -d
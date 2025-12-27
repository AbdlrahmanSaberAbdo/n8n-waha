# n8n + WAHA Local Development Setup

Local Docker Compose setup for running **n8n** (workflow automation) with **WAHA** (WhatsApp HTTP API).

## Quick Start

```bash
# 1. Copy the env template
cp .env.example .env

# 2. Edit .env with your preferred settings
nano .env  # or use your editor

# 3. Start the services
docker compose up -d

# 4. Check that everything is running
docker compose ps
```

## Access Points

| Service   | URL                     | Purpose                    |
|-----------|-------------------------|----------------------------|
| n8n       | http://localhost:5678   | Workflow editor            |
| WAHA      | http://localhost:3000   | WhatsApp API               |
| WAHA Docs | http://localhost:3000/  | Swagger API documentation  |

## Smoke Test Checklist

### 1. Verify containers are healthy

```bash
# Check all containers are running
docker compose ps

# Expected output: all services should show "Up" or "healthy"
```

### 2. Check n8n

```bash
# Test n8n is responding
curl -I http://localhost:5678

# Should return HTTP 200 or 302 (redirect to login)
```

### 3. Check WAHA

```bash
# Test WAHA server status
curl http://localhost:3000/api/server/status

# Should return JSON with server status
```

### 4. Test n8n → WAHA connection

In n8n, create an **HTTP Request** node with:

| Field     | Value                                      |
|-----------|--------------------------------------------|
| Method    | GET                                        |
| URL       | `http://waha:3000/api/server/status`       |
| Auth      | Header Auth (if WAHA_API_KEY is set)       |
| Header    | `X-Api-Key` = `your_waha_api_key_here`     |

> **Important**: Use `waha` (Docker service name) not `localhost` for n8n → WAHA communication within Docker network.

## Common Commands

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# View logs (all services)
docker compose logs -f

# View logs for specific service
docker compose logs -f n8n
docker compose logs -f waha

# Restart a specific service
docker compose restart waha

# Check container health
docker compose ps

# Remove everything (including volumes - DATA LOSS!)
docker compose down -v
```

## Connecting WhatsApp

1. Open WAHA dashboard: http://localhost:3000/
2. Go to Swagger docs or use the API
3. Create a session:

```bash
curl -X POST "http://localhost:3000/api/sessions" \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: your_waha_api_key_here" \
  -d '{"name": "default"}'
```

4. Start the session:

```bash
curl -X POST "http://localhost:3000/api/sessions/default/start" \
  -H "X-Api-Key: your_waha_api_key_here"
```

5. Get QR code:

```bash
curl "http://localhost:3000/api/screenshot?session=default" \
  -H "X-Api-Key: your_waha_api_key_here" \
  --output qr.png
```

6. Scan the QR code with WhatsApp on your phone

## n8n Workflow Example: Receive WhatsApp Messages

1. Create a new workflow in n8n
2. Add a **Webhook** node:
   - HTTP Method: POST
   - Path: `waha` (or any name)
   - Copy the webhook URL (e.g., `http://localhost:5678/webhook/waha`)

3. Update `.env` with the webhook URL:
   ```
   WAHA_WEBHOOK_URL=http://n8n:5678/webhook/waha
   ```

4. Restart WAHA:
   ```bash
   docker compose restart waha
   ```

5. Incoming WhatsApp messages will now trigger the n8n workflow!

## Gotchas & Tips

### Service Names for Internal Communication

Inside Docker network, use **service names** not `localhost`:
- n8n → WAHA: `http://waha:3000`
- WAHA → n8n: `http://n8n:5678`

From your host machine, use `localhost`:
- Browser → n8n: `http://localhost:5678`
- Browser → WAHA: `http://localhost:3000`

### Webhook URL Configuration

The `WEBHOOK_URL` in n8n should use your **host-accessible** URL:
- For local dev: `http://localhost:5678/`
- For production: `https://your-domain.com/`

The `WAHA_WEBHOOK_URL` should use the **Docker service name**:
- `http://n8n:5678/webhook/your-path`

### Data Persistence

All data is persisted in Docker volumes:
- `postgres_data`: n8n database
- `n8n_data`: n8n workflows and credentials
- `waha_sessions`: WhatsApp sessions
- `waha_media`: Downloaded media files

### WAHA Free vs Plus

This setup uses `devlikeapro/waha` (free core version). For WAHA Plus features:
1. Get a license from [WAHA](https://waha.devlike.pro/)
2. Change the image in `docker-compose.yml`:
   ```yaml
   waha:
     image: devlikeapro/waha-plus
   ```
3. Login and pull:
   ```bash
   docker login -u devlikeapro -p {YOUR_KEY}
   docker compose pull
   docker logout
   ```

## Troubleshooting

### n8n can't connect to WAHA

1. Check both containers are running: `docker compose ps`
2. Verify network: `docker network inspect n8n-waha_n8n-waha-network`
3. Test from n8n container:
   ```bash
   docker compose exec n8n wget -qO- http://waha:3000/api/server/status
   ```

### WAHA session not persisting

Check volume mounts:
```bash
docker compose exec waha ls -la /app/.sessions
```

### Port already in use

Change the port in `.env`:
```
N8N_PORT=5679
WAHA_PORT=3001
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Docker Network                           │
│                  (n8n-waha-network)                         │
│                                                             │
│  ┌───────────┐      ┌───────────┐      ┌───────────────┐   │
│  │           │      │           │      │               │   │
│  │  n8n      │◄────►│  WAHA     │      │  PostgreSQL   │   │
│  │  :5678    │      │  :3000    │      │  :5432        │   │
│  │           │      │           │      │               │   │
│  └─────┬─────┘      └─────┬─────┘      └───────┬───────┘   │
│        │                  │                    │            │
└────────┼──────────────────┼────────────────────┼────────────┘
         │                  │                    │
    localhost:5678     localhost:3000        (internal)
         │                  │
         ▼                  ▼
    ┌─────────────────────────────────────┐
    │           Your Browser              │
    └─────────────────────────────────────┘
```

## References

- [n8n Documentation](https://docs.n8n.io/)
- [WAHA Documentation](https://waha.devlike.pro/)
- [WAHA GitHub](https://github.com/devlikeapro/waha)


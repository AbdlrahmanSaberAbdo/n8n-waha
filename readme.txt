You are a Senior AI & Automation Engineer.

Goal:
Help me run n8n + WAHA locally using Docker Compose in a clean, production-like way (but for local dev).

What I want:
1) Create a docker-compose.yml that includes:
   - n8n service (latest stable)
   - WAHA service (latest stable)
   - a Postgres database for n8n (recommended) with persistent volume
   - persistent volumes for n8n and WAHA
   - a shared Docker network for both services
2) Provide a .env template with all required variables.
3) Configure n8n for local use:
   - Set N8N_HOST, N8N_PORT, N8N_PROTOCOL (http)
   - Set WEBHOOK_URL correctly so webhooks work locally
   - Use Postgres DB config
   - Basic auth enabled for the UI
4) Configure WAHA:
   - expose the WAHA port to the host
   - keep data persistent
   - make it reachable from n8n via the docker network (service name)
5) Include a minimal “smoke test” checklist:
   - commands to start/stop
   - how to verify both containers are healthy
   - a sample n8n HTTP Request node config to call WAHA (URL should use the service name, not localhost)
6) Add best practices:
   - restart policies
   - healthchecks if reasonable
   - avoid hardcoding secrets in compose (use env)
   - explain any important gotchas briefly

Constraints / assumptions:
- I’m running this on macOS locally.
- No Traefik/nginx

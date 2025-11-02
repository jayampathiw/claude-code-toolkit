# Fly.io Configuration Complete

Complete Fly.io deployment configuration for frontend and backend.

---

## Frontend fly.toml

```toml
# apps/frontend/fly.toml
app = "compileforge-frontend"
primary_region = "sjc"

[build]
  dockerfile = "apps/frontend/Dockerfile"

[env]
  PORT = "80"
  API_URL = "https://api.compileforge.com"

[[services]]
  internal_port = 80
  protocol = "tcp"
  auto_stop_machines = true
  auto_start_machines = true
  min_machines_running = 1

  [[services.ports]]
    handlers = ["http"]
    port = 80
    force_https = true

  [[services.ports]]
    handlers = ["tls", "http"]
    port = 443

  [services.concurrency]
    type = "connections"
    hard_limit = 50
    soft_limit = 40

  [[services.http_checks]]
    interval = "10s"
    timeout = "2s"
    grace_period = "5s"
    method = "get"
    path = "/health"

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory_mb = 256
```

---

## Backend fly.toml

```toml
# apps/backend/fly.toml
app = "compileforge-backend"
primary_region = "sjc"

[build]
  dockerfile = "apps/backend/Dockerfile"

[env]
  NODE_ENV = "production"
  PORT = "3000"

[[services]]
  internal_port = 3000
  protocol = "tcp"
  auto_stop_machines = true
  auto_start_machines = true
  min_machines_running = 1

  [[services.ports]]
    handlers = ["http"]
    port = 80

  [[services.ports]]
    handlers = ["tls", "http"]
    port = 443

  [[services.http_checks]]
    interval = "10s"
    timeout = "2s"
    method = "get"
    path = "/health"

  [services.concurrency]
    type = "requests"
    hard_limit = 100
    soft_limit = 80

[deploy]
  strategy = "rolling"
  max_unavailable = 0

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory_mb = 256
```

---

## Deployment Commands

```bash
# First-time setup
flyctl apps create compileforge-frontend
flyctl apps create compileforge-backend

# Set secrets (backend only)
flyctl secrets set \
  DATABASE_URL="postgresql://..." \
  SUPABASE_URL="https://..." \
  SUPABASE_SERVICE_ROLE_KEY="..." \
  --app compileforge-backend

# Deploy
flyctl deploy --config apps/frontend/fly.toml
flyctl deploy --config apps/backend/fly.toml

# View logs
flyctl logs --app compileforge-frontend
flyctl logs --app compileforge-backend

# Scale
flyctl scale count 2 --app compileforge-backend
flyctl scale memory 512 --app compileforge-backend

# SSH into machine
flyctl ssh console --app compileforge-backend
```

---

## Cost Optimization

```toml
# Enable auto-stop for cost savings
auto_stop_machines = true
auto_start_machines = true
min_machines_running = 0  # Stop when idle

# Scale to zero during off-hours
min_machines_running = 0
```

---

## Key Features

- ✅ Auto-scaling: Starts machines on demand
- ✅ Zero-downtime: Rolling deployments
- ✅ Health checks: Automatic restarts
- ✅ HTTPS: Automatic SSL certificates
- ✅ Cost-effective: Auto-stop when idle

# Complete Deployment Example

End-to-end deployment workflow for CompileForge.

---

## Step 1: Prepare Applications

```bash
# Test locally
pnpm nx test frontend
pnpm nx test backend

# Build production bundles
pnpm nx build frontend --configuration=production
pnpm nx build backend --configuration=production
```

---

## Step 2: Test Docker Builds Locally

```bash
# Build images
docker build -t compileforge-frontend -f apps/frontend/Dockerfile .
docker build -t compileforge-backend -f apps/backend/Dockerfile .

# Run frontend
docker run -p 8080:80 compileforge-frontend

# Run backend
docker run -p 3000:3000 \
  -e DATABASE_URL="postgresql://..." \
  -e SUPABASE_URL="https://..." \
  compileforge-backend

# Test
curl http://localhost:8080
curl http://localhost:3000/health
```

---

## Step 3: Deploy to Fly.io

```bash
# Install Fly CLI
curl -L https://fly.io/install.sh | sh

# Login
flyctl auth login

# Create apps (first time only)
flyctl apps create compileforge-frontend --region sjc
flyctl apps create compileforge-backend --region sjc

# Set backend secrets
flyctl secrets set \
  DATABASE_URL="postgresql://user:pass@host:5432/db" \
  SUPABASE_URL="https://xxx.supabase.co" \
  SUPABASE_ANON_KEY="eyJ..." \
  SUPABASE_SERVICE_ROLE_KEY="eyJ..." \
  JWT_SECRET="xxx" \
  --app compileforge-backend

# Deploy
flyctl deploy --config apps/frontend/fly.toml --remote-only
flyctl deploy --config apps/backend/fly.toml --remote-only
```

---

## Step 4: Verify Deployment

```bash
# Check app status
flyctl status --app compileforge-frontend
flyctl status --app compileforge-backend

# View logs
flyctl logs --app compileforge-frontend
flyctl logs --app compileforge-backend

# Test endpoints
curl https://compileforge.com
curl https://api.compileforge.com/health

# Monitor
flyctl dashboard --app compileforge-backend
```

---

## Step 5: Set Up Custom Domains

```bash
# Add custom domain
flyctl certs create compileforge.com --app compileforge-frontend
flyctl certs create api.compileforge.com --app compileforge-backend

# Check certificate status
flyctl certs show compileforge.com --app compileforge-frontend

# Add DNS records (at your DNS provider)
# A record: @ -> <fly-ip>
# CNAME: api -> <backend-app>.fly.dev
```

---

## Continuous Deployment

```yaml
# .github/workflows/deploy.yml
on:
  push:
    branches: [main]

jobs:
  deploy:
    steps:
      - uses: superfly/flyctl-actions/setup-flyctl@master

      - name: Deploy Frontend
        run: flyctl deploy --config apps/frontend/fly.toml --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}

      - name: Deploy Backend
        run: flyctl deploy --config apps/backend/fly.toml --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

---

## Rollback

```bash
# View releases
flyctl releases --app compileforge-backend

# Rollback to previous version
flyctl releases rollback <version> --app compileforge-backend
```

---

## Monitoring

```bash
# View metrics
flyctl metrics --app compileforge-backend

# View machine status
flyctl machines list --app compileforge-backend

# SSH into machine
flyctl ssh console --app compileforge-backend
```

---

## Key Points

✅ Always test locally before deploying
✅ Use --remote-only for faster builds
✅ Set secrets via flyctl secrets
✅ Monitor logs after deployment
✅ Set up health checks
✅ Configure custom domains
✅ Enable auto-scaling

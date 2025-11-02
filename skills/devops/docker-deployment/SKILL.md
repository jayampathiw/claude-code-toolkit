---
name: docker-deployment
description: |
  Production Docker deployment for CompileForge: multi-stage builds for frontend
  (nginx) and backend (Node.js), Fly.io configuration, image optimization (<50MB
  frontend, <200MB backend), CI/CD deployment automation, health checks, and security
  best practices. Includes zero-downtime rolling deployments. Triggers on: "Docker",
  "deploy", "Fly.io", "containerize", "production deployment".
---

# Docker Deployment Skill

## Purpose

Configure production-ready Docker containers for CompileForge with optimized multi-stage builds, Fly.io deployment, automated CI/CD pipelines, and security best practices. Ensures minimal image sizes (<50MB frontend, <200MB backend) and fast deployments (<3 minutes).

## When to Use

This Skill activates when:
- Creating Docker containers
- Deploying to production
- User mentions: "Docker", "deploy", "Fly.io", "containerize"
- Optimizing Docker images
- Setting up CI/CD deployment
- Configuring health checks
- Troubleshooting deployment issues

## Prerequisites

- Docker installed locally
- Fly.io CLI installed
- Fly.io account with API token
- Understanding of Docker concepts
- Access to CompileForge repository

---

## Quick Reference

### Docker Images

| App | Base Image | Final Size | Build Time | Strategy |
|-----|-----------|------------|------------|----------|
| **Frontend** | nginx:alpine | <50MB | ~2-3 min | Multi-stage |
| **Backend** | node:20-alpine | <200MB | ~3-4 min | Multi-stage |

**Full Dockerfiles**: [docker/frontend-dockerfile.md](docker/frontend-dockerfile.md)

### Fly.io Deployment

| Resource | Frontend | Backend |
|----------|----------|---------|
| **CPU** | Shared, 1 core | Shared, 1 core |
| **Memory** | 256MB | 256MB |
| **Region** | sjc (San Jose) | sjc (San Jose) |
| **Deploy** | Zero-downtime | Rolling strategy |

**Full Configuration**: [flyio/configuration.md](flyio/configuration.md)

### Deployment Commands

```bash
# Build images locally
docker build -t compileforge-frontend -f apps/frontend/Dockerfile .
docker build -t compileforge-backend -f apps/backend/Dockerfile .

# Deploy to Fly.io
flyctl deploy --config apps/frontend/fly.toml
flyctl deploy --config apps/backend/fly.toml
```

---

## Core Patterns

### Pattern 1: Frontend Dockerfile (Multi-Stage)

**When**: Building frontend for production

**Dockerfile**:
```dockerfile
# apps/frontend/Dockerfile

# Stage 1: Build
FROM node:20-alpine AS build

WORKDIR /app

# Copy package files
COPY package*.json pnpm-lock.yaml ./

# Install pnpm and dependencies
RUN npm install -g pnpm@8 && \
    pnpm install --frozen-lockfile

# Copy source code
COPY . .

# Build Angular app
RUN pnpm nx build frontend --configuration=production

# Stage 2: Production (nginx)
FROM nginx:alpine

# Copy built app from build stage
COPY --from=build /app/dist/apps/frontend /usr/share/nginx/html

# Copy nginx configuration
COPY apps/frontend/nginx.conf /etc/nginx/nginx.conf

# Expose port
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

**Key Optimizations**:
- ✅ Multi-stage build (only nginx + built files in final image)
- ✅ Alpine base image (minimal size)
- ✅ Frozen lockfile (reproducible builds)
- ✅ Health check included
- ✅ Final image: <50MB

**Full Template**: [docker/frontend-dockerfile.md](docker/frontend-dockerfile.md)

---

### Pattern 2: Nginx Configuration

**When**: Configuring nginx for Angular SPA

**Nginx Config**:
```nginx
# apps/frontend/nginx.conf
events {
  worker_connections 1024;
}

http {
  include /etc/nginx/mime.types;
  default_type application/octet-stream;

  # Gzip compression
  gzip on;
  gzip_vary on;
  gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
  gzip_min_length 1000;
  gzip_comp_level 6;

  server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Cache static assets (JS, CSS, fonts, images)
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
      expires 1y;
      add_header Cache-Control "public, immutable";
    }

    # Don't cache index.html
    location = /index.html {
      add_header Cache-Control "no-cache, no-store, must-revalidate";
      expires 0;
    }

    # SPA routing - always serve index.html
    location / {
      try_files $uri $uri/ /index.html;
    }

    # Health check endpoint
    location /health {
      access_log off;
      return 200 "OK";
      add_header Content-Type text/plain;
    }
  }
}
```

**Key Features**:
- ✅ Gzip compression enabled
- ✅ Security headers
- ✅ Static asset caching (1 year)
- ✅ SPA routing support
- ✅ Health check endpoint

---

### Pattern 3: Backend Dockerfile (Multi-Stage)

**When**: Building NestJS backend for production

**Dockerfile**:
```dockerfile
# apps/backend/Dockerfile

# Stage 1: Build
FROM node:20-alpine AS build

WORKDIR /app

# Copy package files
COPY package*.json pnpm-lock.yaml ./

# Install dependencies
RUN npm install -g pnpm@8 && \
    pnpm install --frozen-lockfile

# Copy source
COPY . .

# Build NestJS app
RUN pnpm nx build backend --configuration=production

# Stage 2: Production
FROM node:20-alpine

WORKDIR /app

# Install production dependencies only
COPY package*.json pnpm-lock.yaml ./
RUN npm install -g pnpm@8 && \
    pnpm install --frozen-lockfile --prod

# Copy built app from build stage
COPY --from=build /app/dist/apps/backend ./dist

# Environment variables
ENV NODE_ENV=production
ENV PORT=3000

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nestjs -u 1001
USER nestjs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

CMD ["node", "dist/main.js"]
```

**Key Optimizations**:
- ✅ Multi-stage build
- ✅ Production dependencies only in final image
- ✅ Non-root user for security
- ✅ Health check with startup grace period
- ✅ Final image: <200MB

**Full Template**: [docker/backend-dockerfile.md](docker/backend-dockerfile.md)

---

### Pattern 4: Fly.io Configuration

**When**: Deploying to Fly.io

**Frontend fly.toml**:
```toml
# apps/frontend/fly.toml
app = "compileforge-frontend"
primary_region = "sjc"  # San Jose

[build]
  dockerfile = "apps/frontend/Dockerfile"

[env]
  PORT = "80"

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

**Backend fly.toml**:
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
  max_unavailable = 0  # Zero-downtime

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory_mb = 256
```

**Key Features**:
- ✅ Auto-scaling enabled
- ✅ Health checks configured
- ✅ Zero-downtime rolling deploys
- ✅ HTTPS forced
- ✅ Auto-start/stop for cost savings

**Full Configuration**: [flyio/configuration.md](flyio/configuration.md)

---

### Pattern 5: CI/CD Deployment Pipeline

**When**: Automating deployments

**GitHub Actions Workflow**:
```yaml
# .github/workflows/deploy.yml
name: Deploy to Fly.io

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - name: Install and test
        run: |
          pnpm install --frozen-lockfile
          pnpm nx run-many --target=test --all --parallel=3
          pnpm nx run-many --target=build --all --configuration=production

  deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    environment:
      name: production-frontend
      url: https://compileforge.com
    steps:
      - uses: actions/checkout@v4

      - uses: superfly/flyctl-actions/setup-flyctl@master

      - name: Deploy Frontend
        run: flyctl deploy --config apps/frontend/fly.toml --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}

  deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    environment:
      name: production-backend
      url: https://api.compileforge.com
    steps:
      - uses: actions/checkout@v4

      - uses: superfly/flyctl-actions/setup-flyctl@master

      - name: Deploy Backend
        run: flyctl deploy --config apps/backend/fly.toml --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}

      - name: Run database migrations
        run: flyctl ssh console -C "pnpm prisma migrate deploy"
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

**Key Features**:
- ✅ Tests run before deployment
- ✅ Parallel frontend + backend deployment
- ✅ Environment protection
- ✅ Automated database migrations
- ✅ Remote-only builds (faster)

---

### Pattern 6: Local Development with Docker Compose

**When**: Running full stack locally

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  frontend:
    build:
      context: .
      dockerfile: apps/frontend/Dockerfile
    ports:
      - "4200:80"
    environment:
      - API_URL=http://localhost:3000
    depends_on:
      - backend

  backend:
    build:
      context: .
      dockerfile: apps/backend/Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:password@db:5432/compileforge
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_ANON_KEY=${SUPABASE_ANON_KEY}
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=compileforge
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**Usage**:
```bash
# Start all services
docker-compose up

# Rebuild and start
docker-compose up --build

# Stop services
docker-compose down

# View logs
docker-compose logs -f backend
```

---

## Decision Trees

### Which Deployment Strategy?

```
Deploying to?
├─ Fly.io → Use fly.toml + flyctl
├─ AWS → Use ECS/Fargate
├─ GCP → Use Cloud Run
├─ Azure → Use Container Apps
└─ Self-hosted → Use Docker Compose + nginx
```

### Image Size Optimization?

```
Image too large?
├─ Use multi-stage builds → ✅
├─ Use Alpine base images → ✅
├─ Remove dev dependencies → ✅
├─ Use .dockerignore → ✅
└─ Minimize layers → ✅
```

---

## Validation Checklist

After Docker setup:

### Images
- [ ] Frontend image <50MB
- [ ] Backend image <200MB
- [ ] Multi-stage builds used
- [ ] Alpine base images
- [ ] Health checks configured

### Security
- [ ] No secrets in images
- [ ] Non-root user for backend
- [ ] Security headers in nginx
- [ ] Latest base images
- [ ] Vulnerability scan passing

### Performance
- [ ] Gzip compression enabled
- [ ] Static asset caching (1 year)
- [ ] Build time <5 minutes
- [ ] Deploy time <3 minutes

---

## Common Issues & Solutions

### Issue 1: "Frontend routing not working in production"

**Problem**: Angular routes return 404

**Solution**:
```nginx
# nginx.conf - Add this
location / {
  try_files $uri $uri/ /index.html;
}
```

---

### Issue 2: "Backend container exits immediately"

**Problem**: CMD not finding main.js

**Solution**:
```dockerfile
# Verify build output location
COPY --from=build /app/dist/apps/backend ./dist

# Correct CMD
CMD ["node", "dist/main.js"]
```

---

### Issue 3: "Image size too large"

**Problem**: Final image >500MB

**Solution**:
```dockerfile
# Use multi-stage build
FROM node:20-alpine AS build
# ... build steps ...

FROM node:20-alpine  # Fresh stage
# Copy only production dependencies and built code
COPY --from=build /app/dist ./dist
```

---

## Integration with Other Skills

### With github-workflow-integration (Skill 12)
- CI/CD deploys to Fly.io automatically
- Tests run before deployment
- Zero-downtime deployments

### With security-validation (Skill 4)
- Security headers in nginx
- Non-root user in containers
- No secrets in images
- Vulnerability scanning

### With performance-optimization (Skill 14)
- Gzip compression
- Static asset caching
- Optimized image sizes

---

## Tips & Best Practices

### Dockerfile
✅ Use multi-stage builds
✅ Use Alpine base images
✅ Copy package files first (layer caching)
✅ Run as non-root user
✅ Include health checks
❌ Don't copy node_modules
❌ Don't use latest tag
❌ Don't store secrets in images

### Fly.io
✅ Configure health checks
✅ Use rolling deployment strategy
✅ Enable auto-scaling
✅ Set appropriate resource limits
❌ Don't deploy without testing
❌ Don't skip health checks

### CI/CD
✅ Test before deploy
✅ Use remote builds (faster)
✅ Deploy frontend + backend in parallel
✅ Run migrations after backend deploy
❌ Don't deploy on every commit (use main only)
❌ Don't skip environment protection

---

## Additional Resources

### Docker
- [Frontend Dockerfile](docker/frontend-dockerfile.md) - Complete frontend container
- [Backend Dockerfile](docker/backend-dockerfile.md) - Complete backend container

### Fly.io
- [Configuration Guide](flyio/configuration.md) - Complete Fly.io setup

### Examples
- [Complete Deployment](examples/complete-deployment.md) - Full deployment example

### External Resources
- [Docker Documentation](https://docs.docker.com/)
- [Fly.io Documentation](https://fly.io/docs/)
- [Nginx Documentation](https://nginx.org/en/docs/)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: github-workflow-integration, security-validation, performance-optimization

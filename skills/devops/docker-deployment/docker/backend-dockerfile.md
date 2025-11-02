# Backend Dockerfile Complete

Multi-stage Docker build for NestJS backend.

---

## Complete Dockerfile

```dockerfile
# apps/backend/Dockerfile

# Stage 1: Build
FROM node:20-alpine AS build

WORKDIR /app

# Install pnpm
RUN npm install -g pnpm@8

# Copy dependency files
COPY package.json pnpm-lock.yaml ./
COPY nx.json tsconfig.base.json ./
COPY apps/backend/package.json apps/backend/

# Install all dependencies (including devDependencies for build)
RUN pnpm install --frozen-lockfile

# Copy source code
COPY apps/backend apps/backend
COPY libs libs

# Build NestJS app
RUN pnpm nx build backend --configuration=production --skip-nx-cache

# Stage 2: Production
FROM node:20-alpine

WORKDIR /app

# Install pnpm
RUN npm install -g pnpm@8

# Copy dependency files
COPY package.json pnpm-lock.yaml ./

# Install production dependencies only
RUN pnpm install --frozen-lockfile --prod

# Copy built app from build stage
COPY --from=build /app/dist/apps/backend ./dist

# Environment
ENV NODE_ENV=production
ENV PORT=3000

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nestjs -u 1001 && \
    chown -R nestjs:nodejs /app

USER nestjs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

CMD ["node", "dist/main.js"]
```

---

## Health Check Endpoint

```typescript
// apps/backend/src/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';

@Controller()
export class HealthController {
  @Get('health')
  health() {
    return {
      status: 'ok',
      timestamp: new Date().toISOString(),
      uptime: process.uptime()
    };
  }
}
```

---

## Build Commands

```bash
# Build image
docker build -t compileforge-backend -f apps/backend/Dockerfile .

# Run locally
docker run -p 3000:3000 \
  -e DATABASE_URL=postgresql://... \
  -e SUPABASE_URL=https://... \
  compileforge-backend

# Check health
curl http://localhost:3000/health
```

---

## Size Optimization

- ✅ Multi-stage build
- ✅ Production dependencies only in final image
- ✅ Alpine base image
- ✅ No build tools in final image

**Expected Size**: 150-200MB

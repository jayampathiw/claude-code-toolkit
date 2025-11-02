# Frontend Dockerfile Complete

Multi-stage Docker build for Angular frontend with nginx.

---

## Complete Dockerfile

```dockerfile
# apps/frontend/Dockerfile

# Stage 1: Build Angular app
FROM node:20-alpine AS build

WORKDIR /app

# Install pnpm
RUN npm install -g pnpm@8

# Copy dependency files
COPY package.json pnpm-lock.yaml ./
COPY nx.json tsconfig.base.json ./
COPY apps/frontend/package.json apps/frontend/

# Install dependencies
RUN pnpm install --frozen-lockfile

# Copy source code
COPY apps/frontend apps/frontend
COPY libs libs

# Build for production
RUN pnpm nx build frontend --configuration=production --skip-nx-cache

# Stage 2: Serve with nginx
FROM nginx:alpine

# Copy built files from build stage
COPY --from=build /app/dist/apps/frontend /usr/share/nginx/html

# Copy nginx configuration
COPY apps/frontend/nginx.conf /etc/nginx/nginx.conf

# Add non-root user
RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown -R nginx:nginx /var/log/nginx && \
    chmod -R 755 /usr/share/nginx/html

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

# Expose port
EXPOSE 80

# Run as non-root
USER nginx

CMD ["nginx", "-g", "daemon off;"]
```

---

## .dockerignore

```
# apps/frontend/.dockerignore
node_modules
dist
.angular
.nx
*.md
.git
.gitignore
.eslintrc.json
*.spec.ts
cypress
e2e
```

---

## Build Commands

```bash
# Build image
docker build -t compileforge-frontend -f apps/frontend/Dockerfile .

# Run locally
docker run -p 8080:80 compileforge-frontend

# Test health check
docker ps  # Check HEALTH status
```

---

## Size Optimization

- ✅ Multi-stage build: Only nginx + built files in final image
- ✅ Alpine base: ~5MB base image
- ✅ No node_modules in final image
- ✅ .dockerignore excludes unnecessary files

**Expected Size**: 30-50MB

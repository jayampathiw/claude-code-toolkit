# DevOps Skills

Deployment, infrastructure, CI/CD, and operational patterns.

## Available Skills

### 10-docker-deployment
Docker containerization including Dockerfiles, multi-stage builds, docker-compose, container orchestration, and production deployment.

**When to use:** Containerizing applications for deployment

**Key patterns:**
- Multi-stage builds
- Docker Compose orchestration
- Environment management
- Production optimization

---

### 11-github-workflow-integration
GitHub Actions CI/CD pipelines including automated testing, linting, building, deployment, and release automation.

**When to use:** Setting up CI/CD with GitHub Actions

**Key patterns:**
- Automated testing
- Build pipelines
- Deployment workflows
- Release automation

---

## Skill Categories

### Containerization
- Docker fundamentals
- Container optimization
- Multi-container apps
- Registry management

### CI/CD
- Pipeline design
- Automated testing
- Deployment strategies
- Release management

### Infrastructure
- Infrastructure as Code
- Cloud platforms
- Kubernetes
- Service orchestration

### Monitoring & Logging
- Application monitoring
- Log aggregation
- Performance tracking
- Error reporting

## Prerequisites

Common requirements:
- **Docker**: 24+ with Docker Compose
- **Git**: 2.30+
- **Cloud Platform**: AWS, GCP, Azure, or DigitalOcean
- **CI/CD Platform**: GitHub Actions, GitLab CI, or CircleCI

## Getting Started

1. **Choose a skill** for your deployment needs
2. **Copy to your project:**
   ```bash
   cp -r ~/projects/claude-code-toolkit/skills/devops/[skill-name] \
         ~/your-project/.claude/skills/
   ```
3. **Customize** for your infrastructure
4. **Use with Claude Code** to implement patterns

## Related Skills

### Application
- `angular-modern-features` - Frontend optimization
- `nestjs-patterns` - Backend architecture
- `supabase-integration` - Backend services

### Quality
- `performance-optimization` - App performance
- `security-validation` - Security practices
- `testing-generation` - Automated testing

## Common Workflows

### Development to Production

```
Development
├── Local Docker Compose
├── Feature Branch
└── Pull Request
    ├── CI: Linting
    ├── CI: Testing
    ├── CI: Build
    └── Review

Merge to Main
├── CI: Full Test Suite
├── CI: Build Production Images
├── CD: Deploy to Staging
├── Verification
└── CD: Deploy to Production
```

### Typical CI/CD Pipeline

```yaml
# .github/workflows/main.yml
on: [push]

jobs:
  test:
    - Checkout code
    - Setup environment
    - Install dependencies
    - Run linters
    - Run tests
    - Upload coverage

  build:
    - Build Docker image
    - Tag with version
    - Push to registry

  deploy:
    - Pull latest image
    - Update services
    - Run migrations
    - Verify deployment
```

## Docker Best Practices

### Multi-Stage Build
```dockerfile
# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/main.js"]
```

### Docker Compose Structure
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - database

  database:
    image: postgres:15
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=${DB_PASSWORD}

volumes:
  postgres_data:
```

## Security Considerations

- ✅ Use minimal base images (Alpine)
- ✅ Run as non-root user
- ✅ Scan images for vulnerabilities
- ✅ Keep secrets in environment variables
- ✅ Use multi-stage builds to reduce attack surface
- ❌ Don't include source code in production images
- ❌ Don't commit secrets to version control
- ❌ Don't use `latest` tags in production

## Monitoring & Observability

Essential monitoring:
- **Application Metrics**: Response times, error rates
- **Infrastructure Metrics**: CPU, memory, disk usage
- **Logs**: Centralized logging with structured format
- **Alerts**: Critical issues notification

Tools:
- Prometheus + Grafana
- ELK Stack (Elasticsearch, Logstash, Kibana)
- Cloud provider monitoring (CloudWatch, Stackdriver)
- Application Performance Monitoring (APM)

## Contributing

To add DevOps skills:
1. Use the skill template: `skills/templates/skill-template/`
2. Focus on production-ready patterns
3. Include security considerations
4. Show monitoring and debugging approaches
5. See [CONTRIBUTING.md](../../CONTRIBUTING.md)

## Resources

- [Docker Documentation](https://docs.docker.com)
- [GitHub Actions Documentation](https://docs.github.com/actions)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [The Twelve-Factor App](https://12factor.net)
- [DevOps Roadmap](https://roadmap.sh/devops)

---

**Category Maintainer:** Open for contributions

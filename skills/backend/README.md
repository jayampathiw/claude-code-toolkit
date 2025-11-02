# Backend Skills

Backend development patterns for APIs, databases, and server-side logic.

## Available Skills

### 03-nestjs-patterns
NestJS architectural patterns including controllers, services, modules, dependency injection, decorators, guards, interceptors, and exception handling.

**When to use:** Building APIs with NestJS framework

**Key patterns:**
- Clean architecture
- Dependency injection
- Guards and interceptors
- Exception handling

---

### 08-nestjs-testing
Comprehensive NestJS testing including unit tests, integration tests, E2E tests, mocking strategies, and test-driven development.

**When to use:** Testing NestJS applications

**Key patterns:**
- Test isolation
- Mock strategies
- Integration testing
- E2E testing

---

### 09-supabase-integration
Supabase Backend-as-a-Service integration including authentication, PostgreSQL database, real-time subscriptions, Row-Level Security, and storage.

**When to use:** Using Supabase as your backend

**Key patterns:**
- Authentication flows
- Database queries
- Real-time subscriptions
- RLS policies

---

## Skill Categories

### API Development
- RESTful API design
- GraphQL APIs
- WebSocket/real-time
- API documentation

### Database
- ORM patterns
- Query optimization
- Migrations
- Schema design

### Authentication & Authorization
- Auth strategies
- JWT handling
- Role-based access
- OAuth integration

### Architecture
- Clean architecture
- Domain-driven design
- Microservices
- Monolithic patterns

## Prerequisites

Common requirements:
- **Node.js**: 20+ LTS
- **TypeScript**: 5.0+
- **Database**: PostgreSQL 14+
- **Package Manager**: npm, yarn, or pnpm

Framework-specific:
- **NestJS**: 10+
- **Supabase**: Latest CLI and client libraries

## Getting Started

1. **Choose a skill** for your backend stack
2. **Copy to your project:**
   ```bash
   cp -r ~/projects/claude-code-toolkit/skills/backend/[skill-name] \
         ~/your-project/.claude/skills/
   ```
3. **Customize** for your architecture
4. **Use with Claude Code** to implement patterns

## Related Skills

### Frontend Integration
- `angular-modern-features` - Frontend framework patterns
- `react-patterns` - React integration (if available)

### DevOps
- `docker-deployment` - Containerization
- `github-workflow-integration` - CI/CD

### Quality
- `testing-generation` - Testing strategies
- `error-handling` - Error management
- `security-validation` - Security best practices

## Architecture Patterns

### Layered Architecture
```
presentation/ (controllers)
├── application/ (services)
├── domain/ (business logic)
└── infrastructure/ (database, external APIs)
```

### Typical Structure
```
src/
├── modules/
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── users.module.ts
│   │   └── dto/
│   └── auth/
├── common/
│   ├── guards/
│   ├── interceptors/
│   └── filters/
└── config/
```

## Contributing

To add backend skills:
1. Use the skill template: `skills/templates/skill-template/`
2. Focus on framework-agnostic patterns when possible
3. Include API examples and database schemas
4. Show security best practices
5. See [CONTRIBUTING.md](../../CONTRIBUTING.md)

## Resources

- [NestJS Documentation](https://docs.nestjs.com)
- [Supabase Documentation](https://supabase.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

---

**Category Maintainer:** Open for contributions

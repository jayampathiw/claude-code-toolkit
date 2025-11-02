# General Skills

Language-agnostic patterns, best practices, and development workflows.

## Available Skills

### 01-prp-creation
Product Requirements & Planning document creation for systematic feature development, including requirements gathering, technical specifications, and implementation planning.

**When to use:** Planning new features or major changes

**Key patterns:**
- Requirements documentation
- Technical specifications
- Implementation planning
- Success criteria

---

### 02-nx-monorepo-compliance
Nx monorepo structure, workspace management, library organization, dependency management, and build orchestration.

**When to use:** Working with Nx monorepos

**Key patterns:**
- Workspace organization
- Library management
- Build optimization
- Dependency graph

---

### 04-security-validation
Security best practices including authentication, authorization, input validation, SQL injection prevention, XSS protection, and CSRF protection.

**When to use:** Implementing security measures

**Key patterns:**
- Authentication flows
- Authorization checks
- Input sanitization
- Security headers

---

### 05-auto-fix-engine
Automated code fixing for common issues including linting errors, formatting, import organization, and pattern enforcement.

**When to use:** Maintaining code quality automatically

**Key patterns:**
- Automated fixes
- Pattern enforcement
- Code formatting
- Import organization

---

### 12-performance-optimization
Performance optimization techniques for web applications including code splitting, lazy loading, caching strategies, and bundle optimization.

**When to use:** Improving application performance

**Key patterns:**
- Code splitting
- Lazy loading
- Caching strategies
- Asset optimization

---

### 13-migration-scripts
Database and code migration patterns including schema migrations, data migrations, version management, and rollback strategies.

**When to use:** Managing database or code migrations

**Key patterns:**
- Schema migrations
- Data transformations
- Version control
- Rollback strategies

---

### 14-error-handling
Comprehensive error handling including try-catch patterns, error boundaries, logging, monitoring, and user-friendly error messages.

**When to use:** Implementing robust error handling

**Key patterns:**
- Error boundaries
- Logging strategies
- User feedback
- Recovery mechanisms

---

### 15-testing-generation
Test generation and testing patterns including unit tests, integration tests, E2E tests, mocking, and test-driven development.

**When to use:** Writing comprehensive tests

**Key patterns:**
- Test structure
- Mocking strategies
- Coverage goals
- TDD workflow

---

### 16-documentation-generation
Documentation patterns including API docs, code comments, README files, architecture documentation, and user guides.

**When to use:** Creating project documentation

**Key patterns:**
- API documentation
- Architecture diagrams
- User guides
- Code comments

---

### 17-code-review
Code review guidelines including review checklists, best practices, common issues, and constructive feedback patterns.

**When to use:** Conducting or preparing for code reviews

**Key patterns:**
- Review checklists
- Feedback patterns
- Quality standards
- Security checks

---

## Skill Categories

### Planning & Documentation
- Requirements planning (PRP)
- Documentation generation
- Architecture documentation

### Code Quality
- Code review
- Testing generation
- Auto-fix engine
- Error handling

### Performance & Optimization
- Performance optimization
- Bundle analysis
- Caching strategies

### Security
- Security validation
- Input sanitization
- Authentication patterns

### Project Structure
- Nx monorepo compliance
- Migration scripts
- Dependency management

## Prerequisites

General requirements vary by skill, but commonly include:
- **Git**: 2.30+
- **Node.js**: 20+ (for JavaScript/TypeScript projects)
- **Code Editor**: VS Code, WebStorm, or similar
- **Basic Programming**: Understanding of your project's language

## Getting Started

1. **Choose a skill** for your needs
2. **Copy to your project:**
   ```bash
   cp -r ~/projects/claude-code-toolkit/skills/general/[skill-name] \
         ~/your-project/.claude/skills/
   ```
3. **Customize** for your workflow
4. **Use with Claude Code** to implement patterns

## Related Skills

These general skills complement technology-specific skills:

### With Angular
- testing-generation + angular-modern-features
- performance-optimization + angular-material-styling
- error-handling + angular patterns

### With Backend
- security-validation + nestjs-patterns
- testing-generation + nestjs-testing
- documentation-generation + API development

### With DevOps
- migration-scripts + docker-deployment
- performance-optimization + production deployment

## Common Workflows

### Feature Development Workflow

```
1. Planning
   └─ prp-creation
      └─ Define requirements

2. Development
   ├─ code-review (before starting)
   ├─ testing-generation (TDD)
   └─ error-handling (as you build)

3. Quality Assurance
   ├─ auto-fix-engine
   ├─ security-validation
   └─ performance-optimization

4. Documentation
   ├─ documentation-generation
   └─ code-review (final review)

5. Deployment
   └─ migration-scripts (if needed)
```

### Code Quality Pipeline

```
Before Commit
├─ auto-fix-engine
├─ testing-generation
└─ error-handling validation

Code Review
├─ code-review checklist
├─ security-validation
└─ performance-optimization check

After Merge
└─ documentation-generation
```

## Best Practices by Category

### Planning
✅ Use PRPs for features with >3 day effort
✅ Define success criteria upfront
✅ Document technical decisions
❌ Don't skip planning for complex features

### Testing
✅ Write tests before or with code (TDD)
✅ Aim for >80% coverage
✅ Test edge cases and errors
❌ Don't skip integration tests

### Documentation
✅ Keep docs close to code
✅ Update docs with code changes
✅ Use examples liberally
❌ Don't duplicate information

### Code Quality
✅ Use automated tools (linters, formatters)
✅ Review all code before merge
✅ Fix issues immediately
❌ Don't accumulate technical debt

### Security
✅ Validate all inputs
✅ Use prepared statements for SQL
✅ Implement proper authentication
❌ Don't trust client-side validation alone

### Performance
✅ Measure before optimizing
✅ Lazy load when appropriate
✅ Cache strategically
❌ Don't premature optimize

## Contributing

To add general skills:
1. Use the skill template: `skills/templates/skill-template/`
2. Make patterns language/framework agnostic when possible
3. Show examples in multiple languages if applicable
4. Focus on principles over specific tools
5. See [CONTRIBUTING.md](../../CONTRIBUTING.md)

## Resources

- [Clean Code Principles](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [Design Patterns](https://refactoring.guru/design-patterns)
- [Refactoring Catalog](https://refactoring.com/catalog/)
- [OWASP Security Practices](https://owasp.org)
- [Test-Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html)

---

**Category Maintainer:** Open for contributions

# Claude Code Toolkit

A centralized repository of reusable Claude Code skills, agents, and commands for streamlined AI-assisted development across multiple projects.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude-Code-purple)](https://claude.ai/claude-code)

## 🎯 Overview

This toolkit provides production-ready Claude Code skills that can be easily integrated into any project. Each skill includes:
- ✅ Detailed documentation and usage examples
- ✅ Generic templates adaptable to any project
- ✅ Real-world examples from production projects
- ✅ Progressive disclosure (quick ref + detailed guides)
- ✅ Copy-paste-ready code patterns

## 📦 What's Included

### Skills (17 Production-Ready)

#### **Angular Skills**
- `angular-modern-features` - Angular 18+ signals, standalone components, @if/@for control flow
- `angular-material-styling` - Material Design 3 theming and customization
- `compileforge-design-system` - Complete design system with Academic Purple branding

#### **Backend Skills**
- `nestjs-patterns` - NestJS best practices, guards, pipes, interceptors
- `supabase-integration` - Complete Supabase setup (auth, RLS, real-time)
- `error-handling` - Comprehensive error handling (Angular + NestJS)

#### **DevOps Skills**
- `docker-deployment` - Multi-stage builds, Fly.io deployment, nginx config
- `performance-optimization` - Bundle, runtime, database optimization (<2s load, >90 Lighthouse)
- `migration-scripts` - Schema, data, RLS migrations with rollback strategies

#### **General Skills**
- `code-review` - ESLint, Prettier, Husky hooks, CI/CD quality gates
- `testing-generation` - Jest unit tests, Cypress E2E, >90% coverage
- `documentation-generation` - TSDoc, TypeDoc, Compodoc, README templates
- `github-workflow-integration` - CI/CD workflows, PR templates, release automation
- `prp-creation` - Product Requirement Proposal (PRP) system
- `nx-monorepo-compliance` - Nx workspace structure and conventions
- `security-validation` - Code security checks, secret detection, OWASP compliance
- `auto-fix-engine` - Automated code fixes with learning protocols

### Agents (Coming Soon)
- Custom Claude Code agents for specialized workflows

### Commands (Coming Soon)
- Reusable slash commands for common development tasks

## 🚀 Quick Start

### Using Skills in Your Project

1. **Browse available skills** in the `skills/` directory
2. **Copy desired skill** to your project's `.claude/skills/` directory
3. **Customize** for your project's specific needs
4. **Invoke** using Claude Code's `/skill` command

```bash
# Example: Copy Angular modern features skill
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./my-project/.claude/skills/06-angular-modern-features

# Customize SKILL.md for your project
# Use in Claude Code
```

### Example Integration

```bash
# Your project structure
my-project/
├── .claude/
│   ├── skills/
│   │   ├── 06-angular-modern-features/    # Copied from toolkit
│   │   ├── 09-supabase-integration/       # Copied from toolkit
│   │   └── 14-performance-optimization/   # Copied from toolkit
│   └── config.json
```

## 📚 Documentation

- **[Getting Started](docs/getting-started.md)** - Setup and basic usage
- **[Using Skills](docs/using-skills-in-projects.md)** - Integration guide
- **[Creating Custom Skills](docs/creating-custom-skills.md)** - Skill development guide
- **[Best Practices](docs/best-practices.md)** - Recommendations and patterns

## 🎨 Skill Categories

### By Technology Stack

| Category | Skills | Use Case |
|----------|--------|----------|
| **Angular** | 3 skills | Modern Angular development with signals |
| **Backend** | 3 skills | NestJS, Supabase, error handling |
| **DevOps** | 3 skills | Docker, performance, migrations |
| **General** | 8 skills | Code quality, testing, documentation |

### By Development Phase

| Phase | Skills |
|-------|--------|
| **Planning** | PRP Creation |
| **Setup** | Nx Monorepo, Design System |
| **Development** | Angular Modern, Supabase, Code Generation |
| **Quality** | Testing, Security, Code Review |
| **Deployment** | Docker, Performance, Migrations |
| **Maintenance** | Documentation, Error Handling, Auto-Fix |

## 🔧 Customization

### Generic vs. Project-Specific

Each skill comes in two versions:

1. **Generic Template** (`skills/templates/`) - Adaptable to any project
2. **Project Example** (`examples/`) - Real implementation (e.g., CompileForge)

### Adapting Skills

```markdown
# In SKILL.md, customize:
- Project name and branding
- Specific file paths and structure
- Technology versions
- Team conventions
- Custom patterns
```

## 📋 Skill Structure

Each skill follows a consistent structure:

```
skill-name/
├── SKILL.md                    # Main documentation (400-500 lines)
├── category-1/
│   ├── pattern-a.md           # Detailed examples
│   └── pattern-b.md
├── category-2/
│   └── implementation.md
└── examples/
    └── complete-example.md    # End-to-end example
```

### SKILL.md Template

```markdown
---
name: skill-name
description: Brief description with key features and trigger words
---

# Skill Name

## Purpose
What this skill helps you achieve

## When to Use
Situations where this skill applies

## Prerequisites
Required setup, knowledge, or dependencies

## Quick Reference
Tables, commands, key patterns

## Core Patterns
Main implementation patterns (5-7)

## Decision Trees
When to use which approach

## Validation Checklist
How to verify correct implementation

## Common Issues & Solutions
Troubleshooting guide

## Integration with Other Skills
How skills work together

## Tips & Best Practices
Do's and don'ts

## Additional Resources
Links to reference files
```

## 🌟 Featured Examples

### CompileForge LMS
Complete Learning Management System implementation using:
- Angular 18 with signals and standalone components
- NestJS backend with Fastify
- Supabase (PostgreSQL + Auth + RLS)
- Academic Purple design system
- Docker + Fly.io deployment
- >90% test coverage

See `examples/compileforge/` for full implementation.

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Adding a New Skill

1. Use the skill template in `skills/templates/skill-template/`
2. Follow the [Creating Custom Skills](docs/creating-custom-skills.md) guide
3. Include both generic and example versions
4. Test with real projects
5. Submit a pull request

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 🔗 Related Resources

- [Claude Code Documentation](https://docs.claude.com/claude-code)
- [Claude AI](https://claude.ai)
- [Skills Guide](https://docs.claude.com/claude-code/skills)

## 💬 Support

- **Issues**: [GitHub Issues](https://github.com/jayampathiw/claude-code-toolkit/issues)
- **Discussions**: [GitHub Discussions](https://github.com/jayampathiw/claude-code-toolkit/discussions)
- **Email**: [your-email@example.com]

---

**Made with [Claude Code](https://claude.ai/claude-code)** ✨

Last Updated: 2025-11-02

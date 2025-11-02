---
name: github-workflow-integration
description: |
  GitHub workflow integration for CompileForge: CI/CD pipelines (test, lint, build,
  deploy), PR templates with checklists, conventional commits, automated releases,
  security scanning, and documentation deployment. Ensures code quality gates and
  automated deployments. Triggers on: "GitHub Actions", "CI/CD", "PR template",
  "workflow", "deploy", "release".
---

# GitHub Workflow Integration Skill

## Purpose

Configure and maintain GitHub workflows for CompileForge, including CI/CD pipelines, PR templates, commit conventions, automated releases, security scanning, and documentation deployment. Ensures all code passes quality gates before merging.

## When to Use

This Skill activates when:
- Setting up CI/CD pipelines
- Creating PR templates
- Configuring automated releases
- User mentions: "GitHub Actions", "CI/CD", "workflow", "deploy"
- Adding security scanning
- Automating documentation deployment
- Troubleshooting workflow failures

## Prerequisites

- GitHub repository with Actions enabled
- Understanding of GitHub Actions syntax
- Access to repository secrets
- Nx monorepo configured

---

## Quick Reference

### GitHub Workflows

| Workflow | Trigger | Purpose | Duration |
|----------|---------|---------|----------|
| **CI** | PR, Push | Test, lint, build | ~5-10 min |
| **Deploy** | main push | Deploy to production | ~10-15 min |
| **Release** | Tag push | Create release | ~5 min |
| **Docs** | main push | Deploy docs | ~3-5 min |
| **Security** | Schedule | Security scan | ~5 min |

**Full Workflows**: [workflows/ci-cd.md](workflows/ci-cd.md)

### Commit Convention

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat: add course enrollment` |
| `fix` | Bug fix | `fix: resolve login error` |
| `docs` | Documentation | `docs: update API docs` |
| `test` | Tests | `test: add enrollment tests` |
| `refactor` | Code refactor | `refactor: simplify auth logic` |

**Full Convention**: [commit-conventions/conventional-commits.md](commit-conventions/conventional-commits.md)

### PR Template Checklist

- [ ] Tests passing
- [ ] Linting passing
- [ ] Documentation updated
- [ ] No security vulnerabilities
- [ ] Code reviewed

**Full Template**: [pr-templates/pr-template.md](pr-templates/pr-template.md)

---

## Core Patterns

### Pattern 1: CI/CD Workflow

**When**: Testing and building on every PR

**CI Workflow**:
```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

env:
  NX_CLOUD_ACCESS_TOKEN: ${{ secrets.NX_CLOUD_ACCESS_TOKEN }}

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20]

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run affected lint
        run: pnpm nx affected --target=lint --parallel=3

      - name: Run affected test
        run: pnpm nx affected --target=test --parallel=3 --coverage

      - name: Run affected build
        run: pnpm nx affected --target=build --parallel=3

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/**/lcov.info

      - name: Run E2E tests
        run: pnpm nx affected --target=e2e --parallel=1

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run security audit
        run: pnpm audit --audit-level=moderate

      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

**Full Workflow**: [workflows/ci-cd.md](workflows/ci-cd.md)

---

### Pattern 2: PR Template with Checklist

**When**: Creating pull requests

**PR Template**:
```markdown
<!-- .github/pull_request_template.md -->
## Description

Brief description of changes in this PR.

Fixes #(issue)

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactor (no functional changes)

## Changes Made

- Change 1
- Change 2
- Change 3

## Testing

Describe the tests you ran and how to reproduce:

```bash
pnpm nx test frontend
pnpm nx e2e frontend-e2e --spec=feature.cy.ts
```

## Checklist

### Code Quality
- [ ] Code follows style guidelines
- [ ] Self-review performed
- [ ] Comments added for complex code
- [ ] No console.log or debug code

### Testing
- [ ] Unit tests added/updated
- [ ] E2E tests added/updated
- [ ] All tests passing locally
- [ ] Coverage maintained/improved

### Documentation
- [ ] TSDoc comments added
- [ ] README updated (if needed)
- [ ] Changelog updated
- [ ] API docs updated

### Security
- [ ] No secrets in code
- [ ] No security vulnerabilities
- [ ] RLS policies reviewed
- [ ] Input validation added

### Integration
- [ ] Works with existing features
- [ ] No breaking changes (or documented)
- [ ] Migrations included (if needed)
- [ ] Environment variables documented

## Screenshots (if applicable)

Add screenshots to help explain your changes.

## Additional Notes

Any additional information or context.

---

**Generated with CompileForge PR Template v1.0**
```

**Full Template**: [pr-templates/pr-template.md](pr-templates/pr-template.md)

---

### Pattern 3: Conventional Commits

**When**: Writing commit messages

**Commit Format**:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Examples**:
```bash
# Feature
feat(courses): add course enrollment with waitlist support

Implement enrollment system with waitlist functionality.
Students can enroll in full courses and be added to waitlist.

Closes #123

# Bug fix
fix(auth): resolve token refresh issue

Fix bug where refresh token was not being sent correctly,
causing users to be logged out prematurely.

Fixes #456

# Documentation
docs(api): update enrollment API documentation

Add comprehensive TSDoc comments and examples for
EnrollmentService public methods.

# Breaking change
feat(api)!: change enrollment endpoint response format

BREAKING CHANGE: Enrollment endpoint now returns full
enrollment object instead of just ID.

Migration guide: Update client code to use enrollment.id
instead of response directly.
```

**Commit Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code refactor
- `test`: Tests
- `chore`: Maintenance

**Scopes**: `courses`, `auth`, `grading`, `api`, `frontend`, `backend`

**Full Convention**: [commit-conventions/conventional-commits.md](commit-conventions/conventional-commits.md)

---

### Pattern 4: Automated Releases

**When**: Creating releases automatically

**Release Workflow**:
```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Build
        run: pnpm nx run-many --target=build --all --parallel=3

      - name: Generate changelog
        id: changelog
        uses: TriPSs/conventional-changelog-action@v5
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          output-file: "false"

      - name: Create Release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          body: ${{ steps.changelog.outputs.changelog }}
          draft: false
          prerelease: false

      - name: Deploy to production
        run: |
          pnpm nx deploy frontend --configuration=production
          pnpm nx deploy backend --configuration=production
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

**Full Automation**: [automation/release-automation.md](automation/release-automation.md)

---

### Pattern 5: Security Scanning

**When**: Running security checks

**Security Workflow**:
```yaml
# .github/workflows/security.yml
name: Security Scan

on:
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday
  pull_request:
    branches: [main]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run npm audit
        run: pnpm audit --audit-level=high

      - name: Run Snyk scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

      - name: Run CodeQL analysis
        uses: github/codeql-action/init@v2
        with:
          languages: typescript

      - name: Analyze
        uses: github/codeql-action/analyze@v2

      - name: Check for secrets
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.event.repository.default_branch }}
```

---

### Pattern 6: Documentation Deployment

**When**: Deploying docs automatically

**Docs Workflow**:
```yaml
# .github/workflows/docs.yml
name: Deploy Documentation

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Generate TypeDoc
        run: pnpm nx run shared-types:docs

      - name: Generate Compodoc
        run: pnpm nx run frontend:compodoc

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs
          cname: docs.compileforge.com
```

---

## Decision Trees

### Which Workflow to Use?

```
What needs automation?
├─ Testing + Building → CI workflow
├─ Deploying to production → Deploy workflow
├─ Creating releases → Release workflow
├─ Security checks → Security workflow
└─ Documentation → Docs workflow
```

### When to Run Workflows?

```
Trigger?
├─ Every PR → CI (test, lint, build)
├─ Push to main → Deploy + Docs
├─ New tag → Release
├─ Schedule → Security scan
└─ Manual → Workflow dispatch
```

---

## Validation Checklist

After setting up workflows:

### CI/CD
- [ ] Tests run on every PR
- [ ] Linting checks passing
- [ ] Build succeeds
- [ ] Coverage uploaded
- [ ] E2E tests passing

### PR Template
- [ ] Template appears on new PRs
- [ ] Checklist comprehensive
- [ ] Links to guidelines included
- [ ] Enforced by workflows

### Releases
- [ ] Changelog generated automatically
- [ ] Semantic versioning followed
- [ ] Release notes accurate
- [ ] Deployment automated

---

## Common Issues & Solutions

### Issue 1: "Workflow failing on pnpm install"

**Problem**: Cache issue or lockfile mismatch

**Solution**:
```yaml
- uses: pnpm/action-setup@v2
  with:
    version: 8

- uses: actions/setup-node@v4
  with:
    cache: 'pnpm'

- name: Install
  run: pnpm install --frozen-lockfile
```

---

### Issue 2: "Nx affected not detecting changes"

**Problem**: Missing fetch-depth

**Solution**:
```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0  # Required for Nx affected
```

---

### Issue 3: "Deploy failing with permission error"

**Problem**: Missing secrets or permissions

**Solution**:
```yaml
jobs:
  deploy:
    permissions:
      contents: read
      deployments: write
    steps:
      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

---

## Integration with Other Skills

### With testing-generation (Skill 10)
- CI runs tests automatically
- Coverage reports uploaded
- E2E tests in workflow

### With security-validation (Skill 4)
- Security scan in CI
- Secret detection automated
- Vulnerability checks

### With documentation-generation (Skill 11)
- Docs generated automatically
- Deployed to GitHub Pages
- Coverage validated

---

## Tips & Best Practices

### Workflows
✅ Use Nx affected for speed
✅ Cache dependencies
✅ Run jobs in parallel
✅ Use matrix for multiple Node versions
❌ Don't run all tests on every PR
❌ Don't skip security checks

### PR Template
✅ Keep checklist comprehensive
✅ Require all items checked
✅ Link to contributing guide
❌ Don't make it too long
❌ Don't skip critical items

### Commits
✅ Follow conventional commits
✅ Use descriptive messages
✅ Reference issues
✅ Keep commits atomic
❌ Don't use generic messages
❌ Don't commit directly to main

---

## Additional Resources

### Workflow Examples
- [CI/CD Workflows](workflows/ci-cd.md) - Complete workflow examples
- [Release Automation](automation/release-automation.md) - Automated releases

### Templates
- [PR Template](pr-templates/pr-template.md) - Pull request template
- [Commit Convention](commit-conventions/conventional-commits.md) - Commit guidelines

### External Resources
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Nx CI Guide](https://nx.dev/recipes/ci)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: testing-generation, security-validation, documentation-generation

---
name: code-review
description: |
  Automated code review for CompileForge: ESLint configuration with TypeScript strict rules,
  Prettier formatting, Husky pre-commit hooks, lint-staged, GitHub Actions CI/CD quality
  gates, test coverage enforcement (>90%), complexity checks, accessibility linting, and
  automated PR checks. Ensures code quality before merge.
  Triggers on: "lint", "code review", "ESLint", "Prettier", "quality gates", "pre-commit".
---

# Code Review Skill

## Purpose

Automate code quality enforcement through ESLint, Prettier, pre-commit hooks, and CI/CD pipelines. Catch bugs, enforce style consistency, ensure accessibility, and maintain >90% test coverage automatically before code reaches review.

## When to Use

This Skill activates when:
- Setting up code quality tools
- User mentions: "lint", "code review", "ESLint", "Prettier", "quality", "CI/CD"
- Configuring pre-commit hooks
- Setting up GitHub Actions
- Enforcing code standards
- Adding quality gates
- Improving code quality

## Prerequisites

- Nx monorepo configured
- Angular 18+ with TypeScript
- NestJS backend
- Git repository
- GitHub (for Actions)
- Node.js 20+

---

## Quick Reference

### Tools Overview

| Tool | Purpose | When It Runs | What It Checks |
|------|---------|--------------|----------------|
| **ESLint** | Code quality | Pre-commit, CI | TypeScript errors, best practices |
| **Prettier** | Code formatting | Pre-commit, CI | Consistent formatting |
| **Husky** | Git hooks | Pre-commit | Runs linting before commit |
| **lint-staged** | Staged files only | Pre-commit | Only checks changed files |
| **GitHub Actions** | CI/CD | On PR | All checks + tests + build |
| **Jest** | Unit tests | Pre-commit, CI | >90% coverage required |
| **Cypress** | E2E tests | CI only | Critical user flows |

### Quality Gates

| Check | Threshold | Action if Failed |
|-------|-----------|------------------|
| **ESLint** | 0 errors | Prevent commit/merge |
| **Prettier** | All formatted | Auto-fix on commit |
| **TypeScript** | 0 errors | Prevent build |
| **Unit Tests** | >90% coverage | Block PR |
| **E2E Tests** | All pass | Block merge to main |
| **Build** | Success | Block PR |
| **Bundle Size** | <500KB initial | Warn on PR |

**Full Guide**: [cicd/quality-gates.md](cicd/quality-gates.md)

---

## Core Patterns

### Pattern 1: ESLint Configuration

**When**: Setting up code quality rules

**Install Dependencies**:
```bash
# Already installed in Nx workspace
pnpm add -D @nx/eslint-plugin @angular-eslint/eslint-plugin @typescript-eslint/eslint-plugin
```

**Root ESLint Config**:
```json
// .eslintrc.json
{
  "root": true,
  "ignorePatterns": ["**/*"],
  "plugins": ["@nx"],
  "overrides": [
    {
      "files": ["*.ts"],
      "extends": [
        "plugin:@nx/typescript",
        "plugin:@nx/angular",
        "plugin:@angular-eslint/recommended",
        "plugin:@angular-eslint/template/process-inline-templates",
        "plugin:@typescript-eslint/recommended"
      ],
      "rules": {
        // TypeScript strict rules
        "@typescript-eslint/no-explicit-any": "error",
        "@typescript-eslint/explicit-function-return-type": "warn",
        "@typescript-eslint/no-unused-vars": ["error", {
          "argsIgnorePattern": "^_",
          "varsIgnorePattern": "^_"
        }],
        "@typescript-eslint/no-non-null-assertion": "error",
        "@typescript-eslint/prefer-nullish-coalescing": "error",
        "@typescript-eslint/prefer-optional-chain": "error",

        // Angular-specific rules
        "@angular-eslint/component-class-suffix": "error",
        "@angular-eslint/directive-class-suffix": "error",
        "@angular-eslint/no-lifecycle-call": "error",
        "@angular-eslint/prefer-on-push-component-change-detection": "warn",
        "@angular-eslint/use-lifecycle-interface": "error",

        // General JavaScript/TypeScript
        "no-console": ["error", { "allow": ["warn", "error"] }],
        "prefer-const": "error",
        "eqeqeq": ["error", "always"],
        "curly": ["error", "all"],
        "no-debugger": "error",
        "no-duplicate-imports": "error",

        // Nx-specific
        "@nx/enforce-module-boundaries": ["error", {
          "allow": [],
          "depConstraints": [
            {
              "sourceTag": "*",
              "onlyDependOnLibsWithTags": ["*"]
            }
          ]
        }]
      }
    },
    {
      "files": ["*.html"],
      "extends": [
        "plugin:@angular-eslint/template/recommended",
        "plugin:@angular-eslint/template/accessibility"
      ],
      "rules": {
        // Accessibility
        "@angular-eslint/template/accessibility-label-for": "error",
        "@angular-eslint/template/accessibility-table-scope": "error",
        "@angular-eslint/template/accessibility-valid-aria": "error",
        "@angular-eslint/template/click-events-have-key-events": "error",
        "@angular-eslint/template/mouse-events-have-key-events": "error",

        // Template best practices
        "@angular-eslint/template/no-negated-async": "error",
        "@angular-eslint/template/use-track-by-function": "warn",
        "@angular-eslint/template/prefer-self-closing-tags": "warn"
      }
    }
  ]
}
```

**Run ESLint**:
```bash
# Lint all projects
pnpm nx run-many --target=lint --all

# Lint specific project
pnpm nx lint frontend

# Lint and auto-fix
pnpm nx lint frontend --fix

# Lint affected projects only
pnpm nx affected --target=lint
```

**Key Benefits**:
- ✅ Catches TypeScript errors
- ✅ Enforces Angular best practices
- ✅ Ensures accessibility
- ✅ Prevents common bugs
- ✅ Consistent code style

**Full Guide**: [eslint/eslint-configuration.md](eslint/eslint-configuration.md)

---

### Pattern 2: Prettier Configuration

**When**: Setting up code formatting

**Install Prettier**:
```bash
pnpm add -D prettier prettier-plugin-organize-imports
```

**Prettier Config**:
```json
// .prettierrc
{
  "singleQuote": true,
  "trailingComma": "es5",
  "printWidth": 100,
  "tabWidth": 2,
  "semi": true,
  "arrowParens": "avoid",
  "endOfLine": "lf",
  "plugins": ["prettier-plugin-organize-imports"]
}
```

**Prettier Ignore**:
```
# .prettierignore
dist
node_modules
.nx
coverage
.angular
*.min.js
*.min.css
package-lock.json
pnpm-lock.yaml
```

**Run Prettier**:
```bash
# Check formatting
npx prettier --check .

# Fix formatting
npx prettier --write .

# Check specific files
npx prettier --check "apps/**/*.ts"

# Fix specific files
npx prettier --write "apps/**/*.ts"
```

**Integrate with ESLint**:
```bash
# Install integration
pnpm add -D eslint-config-prettier

# Update .eslintrc.json - add to extends
{
  "extends": [
    "plugin:@typescript-eslint/recommended",
    "prettier" // Must be last to override
  ]
}
```

**Key Benefits**:
- ✅ Consistent formatting
- ✅ No style debates
- ✅ Auto-fix on save
- ✅ Works with ESLint
- ✅ Organizes imports

**Full Guide**: [prettier/prettier-configuration.md](prettier/prettier-configuration.md)

---

### Pattern 3: Pre-commit Hooks

**When**: Preventing bad code from being committed

**Install Husky and lint-staged**:
```bash
pnpm add -D husky lint-staged

# Initialize Husky
npx husky install

# Add to package.json scripts
npm pkg set scripts.prepare="husky install"
```

**Configure lint-staged**:
```json
// package.json
{
  "lint-staged": {
    "*.ts": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.html": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,scss,css}": [
      "prettier --write"
    ]
  }
}
```

**Create Pre-commit Hook**:
```bash
# Create pre-commit hook
npx husky add .husky/pre-commit "npx lint-staged"
```

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

echo "🔍 Running pre-commit checks..."

# Run lint-staged
npx lint-staged

# Run affected tests
echo "🧪 Running affected tests..."
pnpm nx affected --target=test --parallel=3

echo "✅ Pre-commit checks passed!"
```

**Create Commit Message Hook**:
```bash
# Create commit-msg hook
npx husky add .husky/commit-msg 'npx --no -- commitlint --edit ${1}'
```

**Configure Commitlint**:
```bash
# Install commitlint
pnpm add -D @commitlint/cli @commitlint/config-conventional
```

```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'feat',     // New feature
        'fix',      // Bug fix
        'docs',     // Documentation
        'style',    // Formatting
        'refactor', // Code refactoring
        'test',     // Tests
        'chore',    // Maintenance
        'perf',     // Performance
        'ci',       // CI/CD
        'build',    // Build system
        'revert'    // Revert commit
      ]
    ],
    'subject-case': [2, 'always', 'sentence-case']
  }
};
```

**Key Benefits**:
- ✅ Catches issues before commit
- ✅ Auto-fixes formatting
- ✅ Enforces commit message format
- ✅ Runs only on changed files
- ✅ Fast feedback loop

**Full Guide**: [hooks/pre-commit-hooks.md](hooks/pre-commit-hooks.md)

---

### Pattern 4: GitHub Actions CI/CD

**When**: Automating quality checks on PR

**CI Workflow**:
```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run ESLint
        run: pnpm nx affected --target=lint --parallel=3

      - name: Check formatting
        run: npx prettier --check .

  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run tests
        run: pnpm nx affected --target=test --parallel=3 --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/**/lcov.info
          fail_ci_if_error: true

      - name: Check coverage threshold
        run: |
          COVERAGE=$(cat coverage/lcov.info | grep -o 'SF:' | wc -l)
          if [ "$COVERAGE" -lt "90" ]; then
            echo "❌ Coverage below 90%"
            exit 1
          fi

  build:
    name: Build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Build affected projects
        run: pnpm nx affected --target=build --parallel=3 --configuration=production

      - name: Check bundle size
        run: |
          SIZE=$(du -sb dist/apps/frontend | cut -f1)
          MAX_SIZE=524288  # 500KB
          if [ "$SIZE" -gt "$MAX_SIZE" ]; then
            echo "❌ Bundle size too large: $SIZE bytes (max: $MAX_SIZE)"
            exit 1
          fi

  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run E2E tests
        run: pnpm nx affected --target=e2e --parallel=1

      - uses: actions/upload-artifact@v3
        if: failure()
        with:
          name: cypress-screenshots
          path: cypress/screenshots
```

**PR Status Check**:
```yaml
# .github/workflows/pr-check.yml
name: PR Check

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  pr-check:
    runs-on: ubuntu-latest
    steps:
      - name: Check PR title
        run: |
          TITLE="${{ github.event.pull_request.title }}"
          if ! echo "$TITLE" | grep -qE "^(feat|fix|docs|style|refactor|test|chore|perf|ci|build|revert):"; then
            echo "❌ PR title must follow conventional commits format"
            exit 1
          fi

      - name: Check PR description
        run: |
          BODY="${{ github.event.pull_request.body }}"
          if [ -z "$BODY" ]; then
            echo "❌ PR must have a description"
            exit 1
          fi
```

**Key Benefits**:
- ✅ Automated quality gates
- ✅ Prevents bad code from merging
- ✅ Fast feedback on PR
- ✅ Parallel execution
- ✅ Coverage enforcement

**Full Guide**: [cicd/quality-gates.md](cicd/quality-gates.md)

---

### Pattern 5: Code Quality Dashboard

**When**: Monitoring code quality metrics

**SonarQube Integration**:
```yaml
# .github/workflows/sonarqube.yml
name: SonarQube Analysis

on:
  push:
    branches: [main, develop]
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}

      - name: SonarQube Quality Gate
        uses: sonarsource/sonarqube-quality-gate-action@master
        timeout-minutes: 5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

**sonar-project.properties**:
```properties
sonar.projectKey=compileforge
sonar.organization=compileforge
sonar.sources=apps,libs
sonar.tests=apps,libs
sonar.test.inclusions=**/*.spec.ts
sonar.exclusions=**/node_modules/**,**/dist/**,**/*.spec.ts
sonar.javascript.lcov.reportPaths=coverage/**/lcov.info
sonar.typescript.lcov.reportPaths=coverage/**/lcov.info
```

---

## Decision Trees

### Which Tool to Use?

```
What to check?
├─ Code quality → ESLint
├─ Code formatting → Prettier
├─ Git commits → Husky + commitlint
├─ Before commit → lint-staged
├─ On PR → GitHub Actions
└─ Code metrics → SonarQube
```

---

## Validation Checklist

After setup:

### Tools Configured
- [ ] ESLint installed and configured
- [ ] Prettier installed and configured
- [ ] Husky pre-commit hooks working
- [ ] lint-staged configured
- [ ] Commitlint enforcing format
- [ ] GitHub Actions CI/CD working

### Quality Gates
- [ ] ESLint errors block commit
- [ ] Prettier auto-fixes on commit
- [ ] Tests run on commit
- [ ] CI runs on all PRs
- [ ] Coverage >90% enforced
- [ ] Build succeeds before merge

### Team Adoption
- [ ] Team trained on tools
- [ ] VSCode extensions recommended
- [ ] Contributing guide updated
- [ ] Pre-commit hooks enabled for all

---

## Common Issues & Solutions

### Issue 1: "Pre-commit hook too slow"

**Problem**: Hooks run on all files, taking minutes

**Solution**:
```json
// Only run on staged files
{
  "lint-staged": {
    "*.ts": ["eslint --fix --max-warnings=0"]
  }
}

// Or run only affected
{
  "scripts": {
    "pre-commit": "nx affected:lint"
  }
}
```

---

### Issue 2: "ESLint and Prettier conflicts"

**Problem**: ESLint wants one thing, Prettier wants another

**Solution**:
```bash
# Install eslint-config-prettier (disables conflicting rules)
pnpm add -D eslint-config-prettier

# Add to .eslintrc.json extends (must be last)
{
  "extends": [
    "plugin:@typescript-eslint/recommended",
    "prettier"  // Disables ESLint formatting rules
  ]
}
```

---

## Integration with Other Skills

### With testing-generation (Skill 10)
- Enforces test coverage thresholds
- Runs tests in pre-commit hooks
- CI/CD runs full test suite

### With nx-monorepo-compliance (Skill 2)
- Nx affected commands
- Module boundary enforcement
- Project tags and constraints

---

## Tips & Best Practices

### ESLint
✅ Start with recommended rules
✅ Add strict rules incrementally
✅ Use auto-fix for formatting
✅ Enforce in CI/CD
❌ Don't disable rules globally
❌ Don't use `any` type

### Prettier
✅ Use single config for whole team
✅ Auto-format on save
✅ Run in pre-commit hook
✅ Integrate with ESLint
❌ Don't argue about style
❌ Don't commit unformatted code

### Pre-commit Hooks
✅ Keep hooks fast (<30s)
✅ Only check staged files
✅ Provide clear error messages
✅ Allow bypass with --no-verify (emergencies)
❌ Don't run full test suite
❌ Don't make hooks too strict initially

---

## Additional Resources

### ESLint
- [ESLint Configuration](eslint/eslint-configuration.md) - Complete ESLint setup

### Prettier
- [Prettier Configuration](prettier/prettier-configuration.md) - Formatting rules

### Hooks
- [Pre-commit Hooks](hooks/pre-commit-hooks.md) - Husky and lint-staged

### CI/CD
- [Quality Gates](cicd/quality-gates.md) - GitHub Actions workflows

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: testing-generation, nx-monorepo-compliance, error-handling

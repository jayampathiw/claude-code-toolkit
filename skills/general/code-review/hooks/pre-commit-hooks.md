# Pre-commit Hooks Complete

Complete guide to Husky and lint-staged for pre-commit quality checks.

---

## Setup Husky

### Install

```bash
pnpm add -D husky

# Initialize Husky
npx husky install

# Add prepare script (runs on npm install)
npm pkg set scripts.prepare="husky install"
```

### Create Pre-commit Hook

```bash
# Create pre-commit hook file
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
pnpm nx affected --target=test --parallel=3 --silent

echo "✅ Pre-commit checks passed!"
```

---

## Setup lint-staged

### Install

```bash
pnpm add -D lint-staged
```

### Configuration

```json
// package.json
{
  "lint-staged": {
    "*.ts": [
      "eslint --fix --max-warnings=0",
      "prettier --write"
    ],
    "*.html": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.scss": [
      "prettier --write"
    ],
    "*.{json,md}": [
      "prettier --write"
    ]
  }
}
```

### Alternative: .lintstagedrc.js

```javascript
module.exports = {
  '*.ts': [
    'eslint --fix --max-warnings=0',
    'prettier --write',
    // Run type check on TypeScript files
    () => 'tsc --noEmit'
  ],
  '*.html': [
    'eslint --fix',
    'prettier --write'
  ],
  '*.{scss,css}': [
    'prettier --write'
  ],
  '*.{json,md}': [
    'prettier --write'
  ]
};
```

---

## Additional Hooks

### Commit Message Hook

```bash
# Create commit-msg hook
npx husky add .husky/commit-msg 'npx --no -- commitlint --edit ${1}'
```

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

# Validate commit message format
npx --no -- commitlint --edit $1
```

### Pre-push Hook

```bash
# Create pre-push hook
npx husky add .husky/pre-push "pnpm run test:affected"
```

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

echo "🧪 Running tests before push..."

# Run affected tests
pnpm nx affected --target=test --parallel=3

# Run affected builds
pnpm nx affected --target=build --parallel=3

echo "✅ Pre-push checks passed!"
```

---

## Commitlint Configuration

### Install

```bash
pnpm add -D @commitlint/cli @commitlint/config-conventional
```

### Configuration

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
        'style',    // Formatting (no code change)
        'refactor', // Code refactoring
        'perf',     // Performance improvement
        'test',     // Tests
        'build',    // Build system
        'ci',       // CI/CD
        'chore',    // Maintenance
        'revert'    // Revert commit
      ]
    ],
    'type-case': [2, 'always', 'lower-case'],
    'type-empty': [2, 'never'],
    'scope-case': [2, 'always', 'lower-case'],
    'subject-case': [2, 'always', 'sentence-case'],
    'subject-empty': [2, 'never'],
    'subject-full-stop': [2, 'never', '.'],
    'header-max-length': [2, 'always', 100],
    'body-leading-blank': [2, 'always'],
    'footer-leading-blank': [2, 'always']
  }
};
```

### Valid Commit Messages

```bash
✅ feat: add user authentication
✅ fix: resolve login redirect issue
✅ docs: update API documentation
✅ style: format code with prettier
✅ refactor: extract common utility functions
✅ perf: optimize database queries
✅ test: add unit tests for auth service
✅ build: update dependencies
✅ ci: add coverage reporting
✅ chore: update .gitignore

❌ Add user authentication (no type)
❌ FEAT: add authentication (wrong case)
❌ feat add authentication (missing colon)
❌ feat: Add authentication (wrong subject case)
```

---

## Optimizing Hook Performance

### Only Check Staged Files

```json
// lint-staged only runs on staged files by default
{
  "lint-staged": {
    "*.ts": ["eslint --fix"]  // Only staged *.ts files
  }
}
```

### Skip Tests in Pre-commit (Move to Pre-push)

```bash
# .husky/pre-commit - Fast checks only
npx lint-staged

# .husky/pre-push - Slower checks
pnpm nx affected --target=test
```

### Use Nx Affected

```bash
# Only test affected projects
pnpm nx affected --target=test --parallel=3

# Instead of all projects
pnpm nx run-many --target=test --all
```

---

## Bypassing Hooks

### Emergency Bypass

```bash
# Skip all hooks (use sparingly!)
git commit --no-verify -m "fix: emergency hotfix"

# Skip specific hook
HUSKY=0 git commit -m "fix: bypass husky"
```

### Disable Hooks Temporarily

```bash
# Disable Husky
export HUSKY=0

# Run git commands
git commit -m "test"

# Re-enable Husky
unset HUSKY
```

---

## Troubleshooting

### Issue: Hooks Not Running

**Problem**: Pre-commit hook not executing

**Solution**:
```bash
# Check if hooks are executable
ls -la .husky/

# Make executable
chmod +x .husky/pre-commit

# Reinstall hooks
rm -rf .husky
npx husky install
npx husky add .husky/pre-commit "npx lint-staged"
```

### Issue: Lint-staged Too Slow

**Problem**: Takes >30 seconds to commit

**Solution**:
```json
// Reduce checks in pre-commit
{
  "lint-staged": {
    "*.ts": ["eslint --fix"]  // Remove prettier, tests
  }
}

// Move tests to pre-push instead
```

### Issue: Commitlint Rejecting Valid Messages

**Problem**: Commit message format unclear

**Solution**:
```bash
# Use commitizen for guided commits
pnpm add -D commitizen cz-conventional-changelog

# Add to package.json
{
  "scripts": {
    "commit": "cz"
  },
  "config": {
    "commitizen": {
      "path": "cz-conventional-changelog"
    }
  }
}

# Use instead of git commit
pnpm commit
```

---

## Complete Hook Setup Script

```bash
#!/bin/bash
# setup-hooks.sh

echo "🔧 Setting up Git hooks..."

# Install dependencies
pnpm add -D husky lint-staged @commitlint/cli @commitlint/config-conventional

# Initialize Husky
npx husky install

# Add prepare script
npm pkg set scripts.prepare="husky install"

# Create pre-commit hook
cat > .husky/pre-commit << 'EOF'
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

echo "🔍 Running pre-commit checks..."
npx lint-staged
echo "✅ Pre-commit checks passed!"
EOF

# Create commit-msg hook
cat > .husky/commit-msg << 'EOF'
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx --no -- commitlint --edit ${1}
EOF

# Create pre-push hook
cat > .husky/pre-push << 'EOF'
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

echo "🧪 Running tests..."
pnpm nx affected --target=test --parallel=3
echo "✅ Tests passed!"
EOF

# Make hooks executable
chmod +x .husky/pre-commit
chmod +x .husky/commit-msg
chmod +x .husky/pre-push

# Create commitlint config
cat > commitlint.config.js << 'EOF'
module.exports = {
  extends: ['@commitlint/config-conventional']
};
EOF

# Add lint-staged config to package.json
npm pkg set 'lint-staged.*.ts[0]'='eslint --fix --max-warnings=0'
npm pkg set 'lint-staged.*.ts[1]'='prettier --write'
npm pkg set 'lint-staged.*.html[0]'='eslint --fix'
npm pkg set 'lint-staged.*.html[1]'='prettier --write'

echo "✅ Git hooks setup complete!"
```

---

## Team Adoption

### Documentation

```markdown
# Git Hooks Setup

## First Time Setup

```bash
# Install dependencies
pnpm install

# Hooks are automatically enabled
```

## Bypassing Hooks (Emergency Only)

```bash
# Skip hooks (use sparingly!)
git commit --no-verify
```

## Commit Message Format

Follow conventional commits:

```
type(scope): subject

body

footer
```

**Types**: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert

**Examples**:
- `feat: add user login`
- `fix: resolve database connection issue`
- `docs: update README`
```

---

## Key Takeaways

✅ Install Husky for Git hooks
✅ Use lint-staged for fast checks
✅ Enforce commit message format
✅ Run only affected tests
✅ Keep hooks fast (<30s)
✅ Provide bypass option for emergencies
✅ Document for team

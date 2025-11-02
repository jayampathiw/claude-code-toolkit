# Prettier Configuration Complete

Complete Prettier setup for consistent code formatting.

---

## Configuration

### Install

```bash
pnpm add -D prettier prettier-plugin-organize-imports
```

### .prettierrc

```json
{
  "singleQuote": true,
  "trailingComma": "es5",
  "printWidth": 100,
  "tabWidth": 2,
  "semi": true,
  "arrowParens": "avoid",
  "endOfLine": "lf",
  "bracketSpacing": true,
  "bracketSameLine": false,
  "proseWrap": "preserve",
  "plugins": ["prettier-plugin-organize-imports"],
  "overrides": [
    {
      "files": "*.html",
      "options": {
        "parser": "angular"
      }
    },
    {
      "files": "*.component.html",
      "options": {
        "parser": "angular"
      }
    }
  ]
}
```

---

## .prettierignore

```
# Build outputs
dist
build
.nx
.angular

# Dependencies
node_modules

# Coverage
coverage

# Generated files
*.generated.ts
*.d.ts

# Lockfiles
package-lock.json
pnpm-lock.yaml
yarn.lock

# Minified files
*.min.js
*.min.css

# Logs
*.log

# IDE
.vscode
.idea
```

---

## Running Prettier

### Command Line

```bash
# Check all files
npx prettier --check .

# Fix all files
npx prettier --write .

# Check specific files
npx prettier --check "apps/**/*.ts"

# Fix specific files
npx prettier --write "apps/**/*.{ts,html,scss}"

# Check only staged files
npx pretty-quick --staged
```

### Package Scripts

```json
// package.json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "format:staged": "pretty-quick --staged"
  }
}
```

---

## VSCode Integration

### Settings

```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[scss]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

### Extensions

```json
// .vscode/extensions.json
{
  "recommendations": [
    "esbenp.prettier-vscode"
  ]
}
```

---

## Integration with ESLint

### Install

```bash
pnpm add -D eslint-config-prettier eslint-plugin-prettier
```

### Configure

```json
// .eslintrc.json
{
  "extends": [
    "plugin:@typescript-eslint/recommended",
    "prettier"  // Disables ESLint formatting rules that conflict with Prettier
  ],
  "plugins": ["prettier"],
  "rules": {
    "prettier/prettier": "error"  // Run Prettier as an ESLint rule
  }
}
```

---

## Organize Imports Plugin

### Configuration

```json
// .prettierrc
{
  "plugins": ["prettier-plugin-organize-imports"]
}
```

### Before

```typescript
import { Component } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { map } from 'rxjs/operators';
import { Router } from '@angular/router';
import { Observable } from 'rxjs';
```

### After

```typescript
import { HttpClient } from '@angular/common/http';
import { Component } from '@angular/core';
import { Router } from '@angular/router';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';
```

---

## Pre-commit Hook

### Using lint-staged

```json
// package.json
{
  "lint-staged": {
    "*.{ts,html,scss,json,md}": [
      "prettier --write"
    ]
  }
}
```

### Husky Hook

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx lint-staged
```

---

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/format-check.yml
name: Format Check

on:
  pull_request:
    branches: [main, develop]

jobs:
  format:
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

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Check formatting
        run: npx prettier --check .

      - name: Show diff if failed
        if: failure()
        run: |
          echo "Files not formatted:"
          npx prettier --check . --list-different
```

---

## Language-Specific Formatting

### TypeScript

```json
{
  "parser": "typescript",
  "singleQuote": true,
  "semi": true
}
```

### HTML/Angular Templates

```json
{
  "parser": "angular",
  "printWidth": 100,
  "bracketSameLine": false
}
```

### SCSS

```json
{
  "parser": "scss",
  "singleQuote": true
}
```

### JSON

```json
{
  "parser": "json",
  "trailingComma": "none"
}
```

---

## Advanced Configuration

### Per-Language Overrides

```json
{
  "singleQuote": true,
  "trailingComma": "es5",
  "overrides": [
    {
      "files": "*.ts",
      "options": {
        "parser": "typescript",
        "printWidth": 100
      }
    },
    {
      "files": "*.html",
      "options": {
        "parser": "angular",
        "printWidth": 120
      }
    },
    {
      "files": "*.json",
      "options": {
        "parser": "json",
        "trailingComma": "none"
      }
    },
    {
      "files": "*.md",
      "options": {
        "parser": "markdown",
        "proseWrap": "always"
      }
    }
  ]
}
```

---

## Troubleshooting

### Issue: Prettier and ESLint Conflicts

**Problem**: ESLint wants one format, Prettier wants another

**Solution**:
```bash
# Install eslint-config-prettier (MUST be last in extends)
pnpm add -D eslint-config-prettier

# Update .eslintrc.json
{
  "extends": [
    "plugin:@typescript-eslint/recommended",
    "prettier"  // Turns off conflicting rules
  ]
}
```

### Issue: Imports Not Being Organized

**Problem**: organize-imports plugin not working

**Solution**:
```bash
# Ensure plugin is installed
pnpm add -D prettier-plugin-organize-imports

# Verify in .prettierrc
{
  "plugins": ["prettier-plugin-organize-imports"]
}
```

---

## Team Adoption

### Onboarding

1. Install VSCode extension
2. Enable format-on-save
3. Run `npx prettier --write .` once
4. Commit formatted code
5. Enable pre-commit hook

### Documentation

```markdown
# Code Formatting

We use Prettier for consistent code formatting.

## Setup

1. Install VSCode extension: `esbenp.prettier-vscode`
2. Enable "Format on Save" in VSCode settings
3. Run `pnpm format` before committing

## Commands

- `pnpm format` - Format all files
- `pnpm format:check` - Check formatting
```

---

## Key Takeaways

✅ Single configuration for whole team
✅ Auto-format on save in VSCode
✅ Run in pre-commit hook
✅ Integrate with ESLint (no conflicts)
✅ Organize imports automatically
✅ Check formatting in CI/CD
✅ Use .prettierignore to exclude files

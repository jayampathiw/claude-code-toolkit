# Safe Auto-Fixes

These fixes are automatically applied with minimal risk.

## 1. Console Statement Removal

```bash
# Remove all console.log/warn/error/debug
find apps libs -type f \( -name "*.ts" -o -name "*.js" \) \
  -not -path "*/node_modules/*" \
  -not -path "*/dist/*" \
  -not -path "*.spec.ts" \
  -exec sed -i '/console\.\(log\|warn\|error\|debug\|info\|trace\)/d' {} \;
```

**Exclusions**: Keep in test files, error handlers, dev mode code

## 2. ESLint Auto-Fix

```bash
# Fix all fixable ESLint issues
pnpm nx run-many --target=lint --all --fix

# Fixes: unused imports, semicolons, quotes, spacing, prefer const
```

## 3. Prettier Formatting

```bash
# Format all code
npx prettier --write "**/*.{ts,js,tsx,jsx,json,md,html,css,scss}"

# Fixes: line length, indentation, quotes, trailing commas
```

## 4. Import Organization

```bash
# Sort and organize imports
pnpm nx run-many --target=lint --all --fix

# Fixes: duplicate imports, unused imports, sort order
```

## 5. Trailing Whitespace

```bash
# Remove trailing whitespace
find apps libs -name "*.ts" -exec sed -i 's/[[:space:]]*$//' {} \;
```

## 6. File Permissions

```bash
# Fix file permissions (644 for code, 755 for scripts)
find apps libs -name "*.ts" -exec chmod 644 {} \;
find scripts -name "*.sh" -exec chmod 755 {} \;
```

---

**Risk**: LOW - All reversible with git
**Time**: 1-10 seconds total

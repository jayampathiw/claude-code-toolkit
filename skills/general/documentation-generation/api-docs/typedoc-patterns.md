# TypeDoc Configuration Patterns

TypeDoc setup and configuration for generating API documentation from TypeScript code.

---

## Basic Configuration

```json
// typedoc.json
{
  "$schema": "https://typedoc.org/schema.json",
  "entryPoints": ["libs/shared/types/src/index.ts"],
  "entryPointStrategy": "expand",
  "out": "docs/api",
  "exclude": [
    "**/*+(index|.spec|.e2e).ts",
    "node_modules/**",
    "dist/**"
  ],
  "excludePrivate": true,
  "excludeProtected": false,
  "excludeInternal": true,
  "validation": {
    "notExported": true,
    "invalidLink": true,
    "notDocumented": true
  },
  "treatWarningsAsErrors": true,
  "requiredToBeDocumented": [
    "Class",
    "Enum",
    "Interface",
    "Method",
    "Property",
    "TypeAlias"
  ]
}
```

---

## Package.json Scripts

```json
{
  "scripts": {
    "docs": "typedoc",
    "docs:watch": "typedoc --watch",
    "docs:serve": "npx http-server docs/api -p 8080",
    "docs:validate": "typedoc --validation"
  }
}
```

---

## Multi-Library Configuration

```json
// typedoc.json
{
  "entryPoints": [
    "libs/shared/types/src/index.ts",
    "libs/shared/utils/src/index.ts",
    "libs/shared/validators/src/index.ts"
  ],
  "entryPointStrategy": "packages",
  "out": "docs/api",
  "categorizeByGroup": true,
  "categoryOrder": [
    "Types",
    "Utilities",
    "Validators",
    "*"
  ],
  "groupOrder": [
    "Classes",
    "Interfaces",
    "Type Aliases",
    "Functions",
    "Variables",
    "*"
  ]
}
```

---

## Theme Customization

```json
{
  "theme": "default",
  "customCss": "docs/custom.css",
  "customFooterHtml": "© 2025 CompileForge. All rights reserved.",
  "hideGenerator": false,
  "includeVersion": true,
  "sort": ["source-order"],
  "visibilityFilters": {
    "protected": true,
    "private": false,
    "inherited": true,
    "external": false
  }
}
```

---

## Coverage Reporting

```json
{
  "validation": {
    "notDocumented": true
  },
  "treatWarningsAsErrors": true,
  "coverageOptions": {
    "minimumCoverage": 80,
    "outputFile": "docs/coverage.json"
  }
}
```

---

## CI/CD Integration

```yaml
# .github/workflows/docs.yml
- name: Generate TypeDoc
  run: pnpm typedoc

- name: Check documentation coverage
  run: |
    pnpm typedoc --validation
    if [ $? -ne 0 ]; then
      echo "Documentation coverage below 80%"
      exit 1
    fi
```

---

## Key Settings

| Setting | Purpose | Recommended Value |
|---------|---------|-------------------|
| `excludePrivate` | Hide private members | `true` |
| `excludeInternal` | Hide @internal members | `true` |
| `validation.notDocumented` | Warn about missing docs | `true` |
| `treatWarningsAsErrors` | Fail on warnings | `true` in CI |
| `categorizeByGroup` | Group by type | `true` |

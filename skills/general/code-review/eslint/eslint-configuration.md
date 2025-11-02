# ESLint Configuration Complete

Complete ESLint setup for CompileForge Nx monorepo.

---

## Root Configuration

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
        "plugin:@typescript-eslint/recommended",
        "plugin:@typescript-eslint/recommended-requiring-type-checking"
      ],
      "parserOptions": {
        "project": "./tsconfig.base.json"
      },
      "rules": {
        // TypeScript strict rules
        "@typescript-eslint/no-explicit-any": "error",
        "@typescript-eslint/explicit-function-return-type": ["warn", {
          "allowExpressions": true,
          "allowTypedFunctionExpressions": true
        }],
        "@typescript-eslint/explicit-module-boundary-types": "warn",
        "@typescript-eslint/no-unused-vars": ["error", {
          "argsIgnorePattern": "^_",
          "varsIgnorePattern": "^_"
        }],
        "@typescript-eslint/no-non-null-assertion": "error",
        "@typescript-eslint/prefer-nullish-coalescing": "error",
        "@typescript-eslint/prefer-optional-chain": "error",
        "@typescript-eslint/strict-boolean-expressions": ["error", {
          "allowString": false,
          "allowNumber": false,
          "allowNullableObject": false
        }],

        // Angular-specific rules
        "@angular-eslint/component-class-suffix": "error",
        "@angular-eslint/directive-class-suffix": "error",
        "@angular-eslint/no-lifecycle-call": "error",
        "@angular-eslint/prefer-on-push-component-change-detection": "warn",
        "@angular-eslint/use-lifecycle-interface": "error",
        "@angular-eslint/no-empty-lifecycle-method": "warn",
        "@angular-eslint/no-host-metadata-property": "error",
        "@angular-eslint/no-inputs-metadata-property": "error",
        "@angular-eslint/no-outputs-metadata-property": "error",
        "@angular-eslint/use-pipe-transform-interface": "error",

        // General JavaScript/TypeScript
        "no-console": ["error", { "allow": ["warn", "error"] }],
        "prefer-const": "error",
        "eqeqeq": ["error", "always"],
        "curly": ["error", "all"],
        "no-debugger": "error",
        "no-duplicate-imports": "error",
        "no-var": "error",
        "prefer-arrow-callback": "error",
        "prefer-template": "error",
        "require-await": "error",

        // Nx-specific
        "@nx/enforce-module-boundaries": ["error", {
          "allow": [],
          "depConstraints": [
            {
              "sourceTag": "type:app",
              "onlyDependOnLibsWithTags": ["type:feature", "type:ui", "type:util"]
            },
            {
              "sourceTag": "type:feature",
              "onlyDependOnLibsWithTags": ["type:ui", "type:util", "type:data-access"]
            },
            {
              "sourceTag": "type:ui",
              "onlyDependOnLibsWithTags": ["type:util"]
            },
            {
              "sourceTag": "scope:shared",
              "onlyDependOnLibsWithTags": ["scope:shared"]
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
        // Accessibility rules
        "@angular-eslint/template/accessibility-alt-text": "error",
        "@angular-eslint/template/accessibility-elements-content": "error",
        "@angular-eslint/template/accessibility-label-for": "error",
        "@angular-eslint/template/accessibility-table-scope": "error",
        "@angular-eslint/template/accessibility-valid-aria": "error",
        "@angular-eslint/template/click-events-have-key-events": "error",
        "@angular-eslint/template/mouse-events-have-key-events": "error",
        "@angular-eslint/template/no-autofocus": "error",
        "@angular-eslint/template/no-positive-tabindex": "error",

        // Template best practices
        "@angular-eslint/template/no-negated-async": "error",
        "@angular-eslint/template/use-track-by-function": "warn",
        "@angular-eslint/template/prefer-self-closing-tags": "warn",
        "@angular-eslint/template/conditional-complexity": ["warn", {
          "maxComplexity": 3
        }],
        "@angular-eslint/template/cyclomatic-complexity": ["warn", {
          "maxComplexity": 5
        }]
      }
    },
    {
      "files": ["*.spec.ts"],
      "rules": {
        "@typescript-eslint/no-explicit-any": "off",
        "@typescript-eslint/explicit-function-return-type": "off"
      }
    }
  ]
}
```

---

## Project-Specific Overrides

### Frontend App

```json
// apps/frontend/.eslintrc.json
{
  "extends": ["../../.eslintrc.json"],
  "ignorePatterns": ["!**/*"],
  "overrides": [
    {
      "files": ["*.ts"],
      "rules": {
        // Frontend-specific rules
        "@angular-eslint/directive-selector": ["error", {
          "type": "attribute",
          "prefix": "app",
          "style": "camelCase"
        }],
        "@angular-eslint/component-selector": ["error", {
          "type": "element",
          "prefix": "app",
          "style": "kebab-case"
        }]
      },
      "parserOptions": {
        "project": ["apps/frontend/tsconfig.*?.json"]
      }
    },
    {
      "files": ["*.html"],
      "rules": {}
    }
  ]
}
```

### Backend App

```json
// apps/backend/.eslintrc.json
{
  "extends": ["../../.eslintrc.json"],
  "ignorePatterns": ["!**/*"],
  "overrides": [
    {
      "files": ["*.ts"],
      "rules": {
        // NestJS-specific rules
        "@typescript-eslint/interface-name-prefix": "off",
        "@typescript-eslint/explicit-function-return-type": "error",
        "@typescript-eslint/no-explicit-any": "error"
      },
      "parserOptions": {
        "project": ["apps/backend/tsconfig.*?.json"]
      }
    }
  ]
}
```

---

## Custom Rules

### Enforce Signal Usage

```javascript
// tools/eslint-rules/prefer-signals.js
module.exports = {
  meta: {
    type: 'suggestion',
    docs: {
      description: 'Prefer signals over traditional state management',
      category: 'Best Practices'
    }
  },
  create(context) {
    return {
      PropertyDefinition(node) {
        // Check for BehaviorSubject usage
        if (node.value?.callee?.name === 'BehaviorSubject') {
          context.report({
            node,
            message: 'Prefer using signals over BehaviorSubject'
          });
        }
      }
    };
  }
};
```

---

## Running ESLint

### Command Line

```bash
# Lint all projects
pnpm nx run-many --target=lint --all

# Lint specific project
pnpm nx lint frontend
pnpm nx lint backend

# Lint with auto-fix
pnpm nx lint frontend --fix

# Lint only affected projects
pnpm nx affected --target=lint

# Lint with max warnings
pnpm nx lint frontend --max-warnings=0
```

### VSCode Integration

```json
// .vscode/settings.json
{
  "eslint.enable": true,
  "eslint.validate": [
    "javascript",
    "typescript",
    "html"
  ],
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "eslint.workingDirectories": [
    "./apps/frontend",
    "./apps/backend"
  ]
}
```

### VSCode Extensions

```json
// .vscode/extensions.json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "angular.ng-template"
  ]
}
```

---

## Ignoring Files

```
# .eslintignore
dist
node_modules
.nx
coverage
.angular
*.min.js
*.min.css
*.generated.ts
```

---

## Performance Optimization

### Cache ESLint Results

```json
// nx.json
{
  "tasksRunnerOptions": {
    "default": {
      "options": {
        "cacheableOperations": ["lint", "test", "build"]
      }
    }
  }
}
```

### Parallel Execution

```bash
# Run lint on multiple projects in parallel
pnpm nx run-many --target=lint --all --parallel=3
```

---

## Migration Guide

### Gradual Adoption

```json
// Start with warnings, not errors
{
  "rules": {
    "@typescript-eslint/no-explicit-any": "warn",  // Will become "error"
    "@angular-eslint/prefer-on-push-component-change-detection": "warn"
  }
}

// After team adapts, make them errors
{
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@angular-eslint/prefer-on-push-component-change-detection": "error"
  }
}
```

---

## Troubleshooting

### Issue: "Parsing error: Cannot read file"

```bash
# Ensure tsconfig paths are correct
{
  "parserOptions": {
    "project": "./tsconfig.base.json"  // Check this path
  }
}
```

### Issue: "Rule X not found"

```bash
# Install missing plugin
pnpm add -D @typescript-eslint/eslint-plugin
```

---

## Key Takeaways

✅ Extend recommended configs
✅ Add strict TypeScript rules
✅ Enforce Angular best practices
✅ Check accessibility in templates
✅ Use Nx module boundary enforcement
✅ Cache results for performance
✅ Integrate with VSCode

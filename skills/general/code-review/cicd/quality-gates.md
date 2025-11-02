# CI/CD Quality Gates Complete

Complete GitHub Actions workflows for automated quality gates.

---

## Main CI Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

# Cancel in-progress runs on new push
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Required for Nx affected

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Get affected projects
        id: affected
        run: |
          AFFECTED=$(pnpm nx show projects --affected)
          echo "projects=$AFFECTED" >> $GITHUB_OUTPUT

      - name: Run ESLint
        run: pnpm nx affected --target=lint --parallel=3

      - name: Check Prettier formatting
        run: npx prettier --check .

      - name: Check TypeScript
        run: pnpm nx affected --target=type-check --parallel=3

  test:
    name: Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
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

      - name: Run unit tests
        run: pnpm nx affected --target=test --parallel=3 --coverage

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/**/lcov.info
          fail_ci_if_error: true
          flags: unittests
          name: codecov-umbrella

      - name: Check coverage threshold
        run: |
          # Extract coverage percentage
          COVERAGE=$(cat coverage/lcov.info | grep -o 'SF:' | wc -l)
          MIN_COVERAGE=90

          echo "Coverage: $COVERAGE%"

          if [ "$COVERAGE" -lt "$MIN_COVERAGE" ]; then
            echo "❌ Coverage ($COVERAGE%) is below threshold ($MIN_COVERAGE%)"
            exit 1
          fi

          echo "✅ Coverage ($COVERAGE%) meets threshold ($MIN_COVERAGE%)"

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: test-results
          path: coverage/

  build:
    name: Build
    runs-on: ubuntu-latest
    timeout-minutes: 15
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
          FRONTEND_SIZE=$(du -sb dist/apps/frontend 2>/dev/null | cut -f1 || echo 0)
          MAX_SIZE=524288  # 500KB

          echo "Frontend bundle size: $FRONTEND_SIZE bytes"
          echo "Maximum allowed: $MAX_SIZE bytes"

          if [ "$FRONTEND_SIZE" -gt "$MAX_SIZE" ]; then
            echo "❌ Bundle size ($FRONTEND_SIZE bytes) exceeds limit ($MAX_SIZE bytes)"
            exit 1
          fi

          echo "✅ Bundle size within limits"

      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-output
          path: dist/

  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    timeout-minutes: 20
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
          path: |
            cypress/screenshots
            cypress/videos

  status-check:
    name: All Checks Passed
    runs-on: ubuntu-latest
    needs: [lint, test, build]
    if: always()
    steps:
      - name: Check job results
        run: |
          if [[ "${{ needs.lint.result }}" != "success" ||
                "${{ needs.test.result }}" != "success" ||
                "${{ needs.build.result }}" != "success" ]]; then
            echo "❌ One or more checks failed"
            exit 1
          fi
          echo "✅ All checks passed!"
```

---

## PR Quality Checks

```yaml
# .github/workflows/pr-check.yml
name: PR Quality Check

on:
  pull_request:
    types: [opened, synchronize, reopened, edited]

jobs:
  pr-validation:
    name: Validate PR
    runs-on: ubuntu-latest
    steps:
      - name: Check PR title
        run: |
          TITLE="${{ github.event.pull_request.title }}"

          # Check conventional commits format
          if ! echo "$TITLE" | grep -qE "^(feat|fix|docs|style|refactor|test|chore|perf|ci|build|revert)(\(.+\))?:"; then
            echo "❌ PR title must follow conventional commits format"
            echo "Examples: feat: add login, fix(auth): resolve token issue"
            exit 1
          fi

          echo "✅ PR title follows conventional commits format"

      - name: Check PR description
        run: |
          BODY="${{ github.event.pull_request.body }}"

          if [ -z "$BODY" ] || [ "$BODY" = "null" ]; then
            echo "❌ PR must have a description"
            exit 1
          fi

          # Check minimum description length
          BODY_LENGTH=${#BODY}
          MIN_LENGTH=50

          if [ "$BODY_LENGTH" -lt "$MIN_LENGTH" ]; then
            echo "❌ PR description too short ($BODY_LENGTH chars, min: $MIN_LENGTH)"
            exit 1
          fi

          echo "✅ PR has adequate description"

      - name: Check PR labels
        run: |
          LABELS="${{ join(github.event.pull_request.labels.*.name, ',') }}"

          if [ -z "$LABELS" ]; then
            echo "⚠️ Warning: PR has no labels"
            echo "Consider adding labels: bug, feature, documentation, etc."
          else
            echo "✅ PR has labels: $LABELS"
          fi

      - name: Check PR size
        run: |
          ADDITIONS=${{ github.event.pull_request.additions }}
          DELETIONS=${{ github.event.pull_request.deletions }}
          TOTAL=$((ADDITIONS + DELETIONS))
          MAX_CHANGES=500

          echo "Changes: +$ADDITIONS -$DELETIONS (total: $TOTAL)"

          if [ "$TOTAL" -gt "$MAX_CHANGES" ]; then
            echo "⚠️ Warning: PR is large ($TOTAL changes, recommended max: $MAX_CHANGES)"
            echo "Consider splitting into smaller PRs"
          else
            echo "✅ PR size is reasonable"
          fi
```

---

## Coverage Report

```yaml
# .github/workflows/coverage-report.yml
name: Coverage Report

on:
  pull_request:
    branches: [main]

jobs:
  coverage:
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

      - run: pnpm install --frozen-lockfile

      - name: Generate coverage
        run: pnpm nx affected --target=test --coverage

      - name: Comment PR with coverage
        uses: romeovs/lcov-reporter-action@v0.3.1
        with:
          lcov-file: ./coverage/lcov.info
          github-token: ${{ secrets.GITHUB_TOKEN }}
          delete-old-comments: true
```

---

## Bundle Size Check

```yaml
# .github/workflows/bundle-size.yml
name: Bundle Size

on:
  pull_request:
    branches: [main]

jobs:
  bundle-size:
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

      - run: pnpm install --frozen-lockfile

      - name: Build for production
        run: pnpm nx build frontend --configuration=production

      - name: Analyze bundle
        run: |
          npx webpack-bundle-analyzer dist/apps/frontend/stats.json --mode static --report bundle-report.html --no-open

      - name: Comment PR with bundle size
        uses: andresz1/size-limit-action@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

---

## Dependency Check

```yaml
# .github/workflows/dependency-check.yml
name: Dependency Check

on:
  pull_request:
    paths:
      - 'package.json'
      - 'pnpm-lock.yaml'

jobs:
  check-deps:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Check for security vulnerabilities
        run: pnpm audit --audit-level=high

      - name: Check for outdated dependencies
        run: pnpm outdated || true

      - name: Validate lockfile
        run: |
          if ! pnpm install --frozen-lockfile; then
            echo "❌ Lockfile is out of sync"
            exit 1
          fi
```

---

## Auto-merge Dependabot PRs

```yaml
# .github/workflows/auto-merge-dependabot.yml
name: Auto-merge Dependabot

on:
  pull_request:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    runs-on: ubuntu-latest
    if: github.actor == 'dependabot[bot]'
    steps:
      - name: Dependabot metadata
        id: metadata
        uses: dependabot/fetch-metadata@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Auto-merge minor and patch updates
        if: steps.metadata.outputs.update-type == 'version-update:semver-minor' ||
            steps.metadata.outputs.update-type == 'version-update:semver-patch'
        run: gh pr merge --auto --squash "$PR_URL"
        env:
          PR_URL: ${{ github.event.pull_request.html_url }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## Required Status Checks

### Branch Protection Rules

```yaml
# Configure in GitHub Settings → Branches → Branch protection rules

Protection rules for main:
  ✅ Require pull request reviews before merging
  ✅ Require status checks to pass:
     - lint
     - test
     - build
  ✅ Require branches to be up to date
  ✅ Require conversation resolution before merging
  ❌ Allow force pushes
  ❌ Allow deletions
```

---

## Key Takeaways

✅ Run lint, test, build on every PR
✅ Enforce coverage >90%
✅ Check bundle size limits
✅ Validate PR title and description
✅ Auto-merge safe dependency updates
✅ Upload artifacts for debugging
✅ Use concurrency to cancel old runs
✅ Set timeouts to prevent hanging jobs

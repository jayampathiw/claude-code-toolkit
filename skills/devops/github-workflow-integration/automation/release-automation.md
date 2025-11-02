# Release Automation

Automated release workflow using conventional commits and semantic versioning.

---

## Release Workflow

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      release-type:
        description: 'Release type'
        required: true
        type: choice
        options:
          - patch
          - minor
          - major

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      issues: write
      pull-requests: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ secrets.GH_TOKEN }}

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
        run: pnpm nx run-many --target=test --all --parallel=3

      - name: Build
        run: pnpm nx run-many --target=build --all --configuration=production --parallel=3

      - name: Determine version bump
        id: version
        run: |
          if [[ "${{ github.event_name }}" == "workflow_dispatch" ]]; then
            echo "type=${{ inputs.release-type }}" >> $GITHUB_OUTPUT
          else
            # Auto-detect from commits
            if git log --format=%B -n 1 | grep -q "BREAKING CHANGE"; then
              echo "type=major" >> $GITHUB_OUTPUT
            elif git log --format=%B -n 20 | grep -q "^feat"; then
              echo "type=minor" >> $GITHUB_OUTPUT
            else
              echo "type=patch" >> $GITHUB_OUTPUT
            fi
          fi

      - name: Bump version
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"

          npm version ${{ steps.version.outputs.type }} -m "chore(release): %s"

          echo "NEW_VERSION=$(node -p "require('./package.json').version")" >> $GITHUB_ENV

      - name: Generate changelog
        id: changelog
        uses: TriPSs/conventional-changelog-action@v5
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          output-file: "CHANGELOG.md"
          skip-version-file: true

      - name: Create Release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: v${{ env.NEW_VERSION }}
          release_name: Release v${{ env.NEW_VERSION }}
          body: ${{ steps.changelog.outputs.clean_changelog }}
          draft: false
          prerelease: false

      - name: Push changes
        run: |
          git push origin main --tags

      - name: Deploy
        run: |
          pnpm nx deploy frontend --configuration=production
          pnpm nx deploy backend --configuration=production
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

---

## Semantic Versioning

### Version Bump Rules

| Commit Type | Version Bump | Example |
|-------------|--------------|---------|
| `feat` | Minor (0.x.0) | 1.2.0 → 1.3.0 |
| `fix` | Patch (0.0.x) | 1.2.0 → 1.2.1 |
| `BREAKING CHANGE` | Major (x.0.0) | 1.2.0 → 2.0.0 |
| `docs`, `chore`, etc. | No bump | - |

### Version Format

```
MAJOR.MINOR.PATCH

1.2.3
│ │ └─ Patch: Bug fixes
│ └───── Minor: New features (backwards compatible)
└─────── Major: Breaking changes
```

---

## Changelog Generation

Automatically generated from conventional commits:

```markdown
# Changelog

## [1.3.0] - 2025-11-02

### Features
- **courses**: add course enrollment with waitlist (#123)
- **grading**: implement real-time grade updates (#124)

### Bug Fixes
- **auth**: resolve token refresh issue (#456)
- **api**: fix pagination edge case (#457)

### Documentation
- **api**: add enrollment API documentation (#789)

### BREAKING CHANGES
- **api**: enrollment endpoint now returns full object instead of ID (#789)
  - Migration: Update client code to use response.id
```

---

## Release Notes Template

```markdown
## What's Changed

### ✨ New Features
- Feature 1 by @username in #123
- Feature 2 by @username in #124

### 🐛 Bug Fixes
- Fix 1 by @username in #456
- Fix 2 by @username in #457

### 📚 Documentation
- Docs update by @username in #789

### 🏗️ Infrastructure
- CI improvement by @username in #890

## 💥 Breaking Changes
- Breaking change 1 (#789)
  - **Migration Guide**: Steps to migrate

## New Contributors
- @newuser made their first contribution in #123

**Full Changelog**: https://github.com/org/repo/compare/v1.2.0...v1.3.0
```

---

## Manual Release

```bash
# Create a release tag
git tag -a v1.3.0 -m "Release version 1.3.0"

# Push tag
git push origin v1.3.0

# GitHub Actions will automatically:
# 1. Run tests and build
# 2. Generate changelog
# 3. Create GitHub release
# 4. Deploy to production
```

---

## Key Features

- ✅ Automatic version bumping
- ✅ Changelog generation from commits
- ✅ Semantic versioning
- ✅ GitHub release creation
- ✅ Automatic deployment
- ✅ Manual override option

# Safety Protocols

## Backup Before Fix

```bash
# Create backup
git stash push -m "auto-fix-backup-$(date +%s)"

# Get stash ID
STASH_ID=$(git stash list | head -1 | cut -d: -f1)
```

## Apply Fixes

```bash
# 1. Console removal
find apps libs -name "*.ts" -exec sed -i '/console\.log/d' {} \;

# 2. ESLint fix
pnpm nx run-many --target=lint --all --fix

# 3. Prettier format
pnpm nx format:write --all
```

## Validate Results

```bash
# Re-run validation
./scripts/secure-commit.sh

# Check exit code
if [ $? -ne 0 ]; then
  echo "Validation failed, rolling back..."
  git reset --hard HEAD
  git stash pop $STASH_ID
fi
```

## Rollback on Failure

```bash
# If critical error detected:
git reset --hard HEAD
git stash pop $STASH_ID
echo "Rolled back all changes"
```

---

**Safety**: Always backup before fixing
**Rollback**: Instant with git stash

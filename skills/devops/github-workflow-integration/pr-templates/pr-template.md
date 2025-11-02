# Pull Request Template

```markdown
<!-- .github/pull_request_template.md -->
## 📝 Description

Brief description of changes in this PR.

Fixes #(issue)

## 🔄 Type of Change

- [ ] 🐛 Bug fix (non-breaking change which fixes an issue)
- [ ] ✨ New feature (non-breaking change which adds functionality)
- [ ] 💥 Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] 📚 Documentation update
- [ ] ♻️ Refactor (no functional changes, no API changes)
- [ ] 🎨 Style (formatting, missing semi colons, etc; no code change)
- [ ] 🧪 Test (adding missing tests, refactoring tests; no production code change)
- [ ] 🔧 Chore (updating grunt tasks etc; no production code change)

## 🚀 Changes Made

- Change 1
- Change 2
- Change 3

## 🧪 Testing

Describe the tests you ran:

```bash
pnpm nx test frontend
pnpm nx e2e frontend-e2e --spec=feature.cy.ts
```

**Test Coverage:**
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] E2E tests added/updated
- [ ] Manual testing performed

## ✅ Checklist

### Code Quality
- [ ] Code follows project style guidelines
- [ ] Self-review of code performed
- [ ] Comments added for complex/unclear code
- [ ] No debug code (console.log, debugger, etc.)
- [ ] No commented-out code
- [ ] Meaningful variable and function names

### Testing
- [ ] All new and existing tests pass
- [ ] Code coverage maintained or improved
- [ ] Edge cases tested
- [ ] Error handling tested

### Documentation
- [ ] TSDoc/JSDoc comments added for public APIs
- [ ] README updated (if needed)
- [ ] CHANGELOG.md updated
- [ ] Architecture diagrams updated (if needed)
- [ ] API documentation updated (if API changes)

### Security
- [ ] No secrets or credentials in code
- [ ] No SQL injection vulnerabilities
- [ ] No XSS vulnerabilities
- [ ] Input validation added where needed
- [ ] RLS policies reviewed (if database changes)
- [ ] Authentication/authorization checked

### Performance
- [ ] No performance regressions
- [ ] Database queries optimized
- [ ] Large lists paginated
- [ ] Images optimized

### Accessibility
- [ ] Keyboard navigation works
- [ ] ARIA labels added where needed
- [ ] Color contrast meets WCAG AA
- [ ] Screen reader compatible

### Integration
- [ ] Works with existing features
- [ ] No breaking changes (or documented and versioned)
- [ ] Database migrations included (if schema changes)
- [ ] Environment variables documented
- [ ] Backwards compatible (or deprecation notice added)

### Build & Deploy
- [ ] Build succeeds
- [ ] Linting passes
- [ ] TypeScript compiles without errors
- [ ] No new warnings
- [ ] Ready for deployment

## 📸 Screenshots (if applicable)

Add screenshots to help reviewers understand visual changes.

## 🔗 Related Issues/PRs

- Related to #(issue)
- Depends on #(pr)
- Blocks #(issue)

## 📋 Deployment Notes

Any special deployment considerations:

- [ ] Requires database migration
- [ ] Requires environment variable updates
- [ ] Requires cache clearing
- [ ] Requires service restart

## 🤔 Questions for Reviewers

- Question 1?
- Question 2?

## 📌 Additional Context

Any additional information or context about the PR.

---

**Generated with CompileForge PR Template v1.0**

<!--
Reviewer Checklist:
- [ ] Code is clear and maintainable
- [ ] Tests are comprehensive
- [ ] Documentation is adequate
- [ ] No security issues
- [ ] Performance is acceptable
- [ ] UI/UX is good (if applicable)
-->
```

---

## Usage

1. Copy template to `.github/pull_request_template.md`
2. Customize for your project
3. Template appears automatically on new PRs
4. All checkboxes should be checked before merging

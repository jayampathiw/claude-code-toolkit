# Best Practices

Recommendations for using and maintaining Claude Code skills effectively.

## 🎯 Using Skills in Projects

### Start Small

**Do:**
```bash
# Copy 2-3 most relevant skills
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./my-project/.claude/skills/06-angular-modern-features

cp -r ~/projects/claude-code-toolkit/skills/backend/supabase-integration \
      ./my-project/.claude/skills/09-supabase-integration
```

**Don't:**
```bash
# Copy everything blindly
cp -r ~/projects/claude-code-toolkit/skills/* \
      ./my-project/.claude/skills/
```

**Why:** Start with what you need. You can always add more skills later.

### Customize for Your Project

**Do:**
```bash
# After copying, customize immediately
cd ./my-project/.claude/skills/06-angular-modern-features
find . -type f -name "*.md" -exec sed -i 's/YOUR-PROJECT-NAME/MyApp/g' {} +

# Add project-specific examples
vim SKILL.md  # Add your own examples
```

**Don't:**
```bash
# Use generic skills without customization
# Skills remain generic and less useful
```

**Why:** Customized skills are more relevant and effective for your specific project.

### Document Your Skills

**Do:**
```markdown
<!-- .claude/SKILLS.md -->
# Active Skills

| Skill | Source | Customized | Notes |
|-------|--------|------------|-------|
| angular-modern-features | claude-code-toolkit v1.0 | Yes | Added dashboard examples |
| supabase-integration | claude-code-toolkit v1.0 | Minor | Updated for our schema |
```

**Don't:**
```
# No documentation of which skills are being used
```

**Why:** Track what you're using and what customizations you've made for easier maintenance.

## 📋 Skill Organization

### Naming Convention

**Do:**
```
.claude/skills/
├── 01-prp-creation/              # 01-10: Planning & setup
├── 02-nx-monorepo-compliance/
├── 06-angular-modern-features/   # 11-20: Development
├── 14-performance-optimization/  # 21-30: Quality & DevOps
└── 17-code-review/
```

**Don't:**
```
.claude/skills/
├── angular-stuff/
├── my-skill/
├── skill1/
└── whatever/
```

**Why:** Numbered prefixes control execution order and make skills easier to find.

### Category Structure

**Do:**
- Group by technology or purpose
- Keep categories focused
- Use clear, descriptive names

**Don't:**
- Mix unrelated skills
- Create too many categories
- Use vague names

## 🔄 Updating Skills

### Regular Review

**Schedule:**
```bash
# Monthly check for updates
cd ~/projects/claude-code-toolkit
git pull origin main

# Review changes
git log --since="1 month ago" --oneline

# Update specific skills if needed
```

**Don't:**
- Never update skills
- Update without reviewing changes
- Break working implementations

### Merging Updates

**Do:**
```bash
# Check what changed
diff -u ./my-project/.claude/skills/06-angular-modern-features/SKILL.md \
        ~/projects/claude-code-toolkit/skills/angular/modern-features/SKILL.md

# Manually merge relevant changes
# Keep your customizations
```

**Don't:**
```bash
# Blindly overwrite
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./my-project/.claude/skills/06-angular-modern-features  # Loses customizations!
```

**Why:** Preserve your project-specific customizations while getting improvements.

## 💻 Writing Skills

### Code Examples

**Do:**
```typescript
// ✅ Complete, working example
import { Component, signal, computed } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-counter',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div class="counter">
      <p>Count: {{ count() }}</p>
      <button (click)="increment()">+1</button>
    </div>
  `
})
export class CounterComponent {
  count = signal(0);

  increment(): void {
    this.count.update(v => v + 1);
  }
}
```

**Don't:**
```typescript
// ❌ Incomplete snippet
export class CounterComponent {
  count = signal(0);
  // ... rest of implementation
}
```

**Why:** Complete examples can be copied and used immediately.

### Documentation

**Do:**
```markdown
### Pattern: Signal-Based State

**Purpose:** Manage component state reactively without RxJS

**When to use:**
- Component-local state
- Simple derived values
- No complex async operations

**Example:**
[Complete code]

**Trade-offs:**
- ✅ Simpler than RxJS
- ✅ Better performance
- ❌ Not suitable for complex streams
```

**Don't:**
```markdown
### Signals

Signals are good. Use them.

```typescript
count = signal(0);
```
```

**Why:** Context helps developers make informed decisions.

### Progressive Disclosure

**Do:**
```markdown
## Quick Reference
[Table of common patterns]

## Core Patterns
[Detailed examples with explanations]

## Advanced Patterns
[Edge cases and complex scenarios]
```

**Don't:**
```markdown
## Everything All At Once
[Dump all information without structure]
```

**Why:** Developers can quickly find what they need, then dive deeper if necessary.

## 🧪 Testing Skills

### Before Publishing

**Checklist:**
- [ ] All code examples tested in a real project
- [ ] All imports and dependencies verified
- [ ] All links work correctly
- [ ] Markdown renders properly
- [ ] No sensitive information included
- [ ] Prerequisites clearly stated

### Test in Real Scenarios

**Do:**
```bash
# Create test project
mkdir test-skill-project
cd test-skill-project

# Copy skill
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./.claude/skills/06-test

# Actually use it with Claude Code
# Verify all examples work
# Test edge cases
```

**Don't:**
- Publish without testing
- Test only in isolation
- Skip edge cases

**Why:** Real-world testing catches issues that theoretical review misses.

## 🤝 Contributing

### Good Commit Messages

**Do:**
```bash
git commit -m "feat: add performance optimization skill for Angular"
git commit -m "fix: correct TypeScript example in modern-features skill"
git commit -m "docs: improve supabase integration examples"
```

**Don't:**
```bash
git commit -m "update"
git commit -m "fixed stuff"
git commit -m "changes"
```

**Why:** Clear commit messages help track changes and understand history.

### Pull Requests

**Do:**
- Follow PR template
- Include testing evidence
- Explain why the change is needed
- Keep PRs focused
- Respond to feedback

**Don't:**
- Submit without testing
- Mix unrelated changes
- Ignore review comments
- Rush submissions

**Why:** Quality PRs are easier to review and merge.

## 📊 Maintenance

### Keep Skills Current

**Do:**
- Update when technologies change
- Deprecate outdated patterns
- Add new patterns as they emerge
- Keep examples working

**Don't:**
- Let skills become stale
- Ignore breaking changes
- Keep deprecated practices

**Why:** Outdated skills can lead developers astray.

### Version Management

**Do:**
```markdown
<!-- Track versions in your project -->
## Skills Changelog

### 2025-11-15
- Updated angular-modern-features to v1.1
  - Added signal inputs pattern
  - Updated to Angular 19

### 2025-11-01
- Initial skill adoption
  - angular-modern-features v1.0
  - supabase-integration v1.0
```

**Don't:**
- No version tracking
- No changelog
- No update history

**Why:** Know when and why skills were updated.

## 🎨 Multi-Project Management

### Shared Skills Across Projects

**Do:**
```bash
# Maintain in toolkit
~/projects/claude-code-toolkit/skills/your-org/custom-skill/

# Copy to each project
cp -r ~/projects/claude-code-toolkit/skills/your-org/custom-skill \
      ~/project-a/.claude/skills/20-custom-skill

cp -r ~/projects/claude-code-toolkit/skills/your-org/custom-skill \
      ~/project-b/.claude/skills/20-custom-skill
```

**Don't:**
```bash
# Duplicate in each project with no central source
~/project-a/.claude/skills/custom-skill/  # Different version
~/project-b/.claude/skills/custom-skill/  # Different version
```

**Why:** Central source of truth makes updates easier.

### Project-Specific Customizations

**Do:**
```markdown
<!-- Document in each project -->
## Customizations from Base Skill

### angular-modern-features
- Changed project name to "Project A"
- Added e-commerce specific examples
- Updated color scheme to brand blue

### supabase-integration
- Adjusted for our multi-tenant schema
- Added row-level security examples
```

**Don't:**
- Customize without documentation
- Lose track of what changed

**Why:** Know what's different when updating from toolkit.

## 🔐 Security

### Sensitive Information

**Do:**
```markdown
## Setup

Set environment variables:
\`\`\`bash
export API_KEY=your_actual_key
export DATABASE_URL=your_actual_url
\`\`\`
```

**Don't:**
```markdown
## Setup

\`\`\`bash
export API_KEY=sk_live_abc123xyz  # ❌ Real key!
export DATABASE_URL=postgresql://user:password@host/db  # ❌ Real credentials!
\`\`\`
```

**Why:** Never commit real credentials to skills.

### Example Data

**Do:**
```typescript
// Example user for testing
const testUser = {
  id: 'user_123',
  email: 'test@example.com',
  name: 'Test User'
};
```

**Don't:**
```typescript
// ❌ Real user data
const user = {
  id: 'user_abc123',
  email: 'john.doe@realcompany.com',
  name: 'John Doe'
};
```

**Why:** Protect privacy and avoid exposing real data.

## 📚 Skill Quality

### Characteristics of Great Skills

✅ **Focused**
- Solves specific problem
- Clear scope
- Not trying to do everything

✅ **Complete**
- All examples work
- All dependencies listed
- All prerequisites stated

✅ **Practical**
- Based on real challenges
- Includes edge cases
- Shows trade-offs

✅ **Maintainable**
- Uses stable patterns
- Links to official docs
- Easy to update

✅ **Clear**
- Well organized
- Progressive disclosure
- Good formatting

### Characteristics of Poor Skills

❌ **Too Generic**
- "Write good code"
- No specific patterns
- Just links to docs

❌ **Incomplete**
- Missing imports
- Broken examples
- Unclear setup

❌ **Outdated**
- Deprecated patterns
- Old versions
- No longer relevant

❌ **Overwhelming**
- Too much at once
- No structure
- Hard to navigate

❌ **Untested**
- Examples don't work
- Theory only
- No validation

## 💡 Tips by Role

### For Individual Developers

- Start with 2-3 skills
- Customize thoroughly
- Test before relying on
- Keep updated

### For Team Leads

- Standardize skills across team
- Create team-specific examples
- Document team conventions
- Review skill effectiveness

### For Organizations

- Maintain internal toolkit
- Contribute improvements back
- Establish update schedule
- Share learnings

## 🎓 Learning Resources

- [Getting Started](getting-started.md) - First steps
- [Using Skills in Projects](using-skills-in-projects.md) - Integration guide
- [Creating Custom Skills](creating-custom-skills.md) - Building your own
- [Contributing](../CONTRIBUTING.md) - Share with community

## 🔄 Continuous Improvement

Skills should evolve:

1. **Use** → Discover pain points
2. **Refine** → Improve based on experience
3. **Share** → Contribute improvements
4. **Repeat** → Keep learning

---

**Remember:** Skills are living documents. Keep them current, relevant, and useful! 🚀

# Using Skills in Projects

Detailed guide on integrating Claude Code Toolkit skills into your projects.

## 🎯 Integration Strategies

### 1. Copy-Paste (Recommended)

**Best for**: Most projects, full control

```bash
# Copy individual skill
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./my-project/.claude/skills/06-angular-modern-features

# Copy multiple skills
for skill in modern-features supabase-integration performance-optimization; do
  cp -r ~/projects/claude-code-toolkit/skills/*/$skill \
        ./my-project/.claude/skills/
done
```

**Pros**:
- ✅ Full control over content
- ✅ Customize freely
- ✅ No dependency on external repo
- ✅ Fast, no sync issues

**Cons**:
- ❌ Manual updates needed
- ❌ Changes not shared back

### 2. Symlink (Advanced)

**Best for**: Active development on skills

```bash
# Create symlink
ln -s ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./my-project/.claude/skills/06-angular-modern-features

# Verify
ls -la ./my-project/.claude/skills/
```

**Pros**:
- ✅ Always up to date
- ✅ Changes reflected immediately
- ✅ Easy to test skill improvements

**Cons**:
- ❌ Can't customize per-project
- ❌ Toolkit changes affect all projects
- ❌ Breaks if toolkit moved

### 3. Git Submodule (Not Recommended)

Complexity outweighs benefits for this use case.

## 📦 Skill Selection Guide

### Starter Pack (3-5 skills)

Choose based on your stack:

**Angular + Supabase Project**
```bash
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./.claude/skills/06-angular-modern-features
cp -r ~/projects/claude-code-toolkit/skills/backend/supabase-integration \
      ./.claude/skills/09-supabase-integration
cp -r ~/projects/claude-code-toolkit/skills/general/code-review \
      ./.claude/skills/17-code-review
```

**NestJS API Project**
```bash
cp -r ~/projects/claude-code-toolkit/skills/backend/nestjs-patterns \
      ./.claude/skills/03-nestjs-patterns
cp -r ~/projects/claude-code-toolkit/skills/general/error-handling \
      ./.claude/skills/15-error-handling
cp -r ~/projects/claude-code-toolkit/skills/general/testing-generation \
      ./.claude/skills/10-testing-generation
```

**Full-Stack Monorepo**
```bash
# Copy essential skills
for skill in nx-monorepo angular-modern supabase-integration \
             docker-deployment performance-optimization code-review; do
  # Find and copy (adjust paths as needed)
  find ~/projects/claude-code-toolkit/skills -name "*$skill*" -type d \
    -exec cp -r {} ./.claude/skills/ \;
done
```

### Gradual Adoption

Don't copy all skills at once. Start small:

**Week 1**: Core development skills (2-3)
- Angular/React framework skills
- Backend patterns
- Testing basics

**Week 2**: Quality & tooling (2-3)
- Code review setup
- Error handling
- Documentation

**Week 3**: DevOps & optimization (1-2)
- Docker deployment
- Performance optimization

## 🔧 Customization Workflow

### 1. Initial Copy

```bash
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./.claude/skills/06-angular-modern-features
```

### 2. Find Project-Specific Sections

Look for placeholders in `SKILL.md`:

```markdown
# Search for these patterns
YOUR-PROJECT-NAME
YOUR-BRAND-COLOR
apps/frontend/...  (file paths)
example.com        (URLs)
```

### 3. Replace with Your Values

```bash
# Automated replacement
cd ./.claude/skills/06-angular-modern-features

# Replace project name
find . -type f -name "*.md" -exec sed -i 's/YOUR-PROJECT-NAME/MyApp/g' {} +

# Replace color
find . -type f -name "*.md" -exec sed -i 's/Academic Purple/#007bff/g' {} +

# Review changes
git diff
```

### 4. Add Project Examples

Add your own examples to make it more relevant:

```markdown
## Project Examples

### User Dashboard Component

\`\`\`typescript
// apps/myapp/src/app/dashboard/dashboard.component.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-dashboard',
  standalone: true,
  template: \`
    <div class="dashboard">
      <h1>{{ title() }}</h1>
      @if (loading()) {
        <app-spinner></app-spinner>
      } @else {
        <app-user-stats [data]="stats()"></app-user-stats>
      }
    </div>
  \`
})
export class DashboardComponent {
  title = signal('My Dashboard');
  loading = signal(true);
  stats = signal<Stats | null>(null);

  async ngOnInit() {
    this.stats.set(await this.loadStats());
    this.loading.set(false);
  }
}
\`\`\`
\`\`\`

## 📝 Documentation Synchronization

### Track Which Skills You're Using

Create a skills manifest in your project:

```markdown
<!-- .claude/SKILLS.md -->
# Active Skills

Skills from [claude-code-toolkit](https://github.com/jayampathiw/claude-code-toolkit):

| Skill | Version | Last Updated | Customized |
|-------|---------|--------------|------------|
| angular-modern-features | v1.0 | 2025-11-02 | Yes |
| supabase-integration | v1.0 | 2025-11-02 | Minor |
| code-review | v1.0 | 2025-11-02 | No |

## Customizations

### angular-modern-features
- Changed project name to MyApp
- Added custom dashboard example
- Updated color scheme to brand blue

### supabase-integration
- Adjusted for our schema naming convention
```

### Updating Skills

When toolkit is updated:

```bash
# 1. Check toolkit updates
cd ~/projects/claude-code-toolkit
git pull origin main
git log --since="2025-11-01" --oneline

# 2. Review changes to specific skill
git log --since="2025-11-01" -- skills/angular/modern-features/

# 3. Decide: merge or replace
# Option A: Replace (if no customizations)
rm -rf ./my-project/.claude/skills/06-angular-modern-features
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ./my-project/.claude/skills/06-angular-modern-features

# Option B: Manual merge (if customized)
diff -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
        ./my-project/.claude/skills/06-angular-modern-features
# Manually merge relevant changes
```

## 🎨 Multi-Project Scenarios

### Using Same Skill Across Projects

**Project A** (E-commerce):
```markdown
# angular-modern-features customized for:
- Product listing components
- Shopping cart state management
- Checkout flow
```

**Project B** (Blog):
```markdown
# Same skill customized for:
- Article list components
- Comment system state
- User preferences
```

Both use the same core skill but with project-specific examples.

### Sharing Custom Skills Between Your Projects

If you create a skill specific to your organization:

```bash
# 1. Create in toolkit
~/projects/claude-code-toolkit/skills/general/your-custom-skill/

# 2. Use in multiple projects
cp -r ~/projects/claude-code-toolkit/skills/general/your-custom-skill \
      ./project-a/.claude/skills/20-your-custom-skill

cp -r ~/projects/claude-code-toolkit/skills/general/your-custom-skill \
      ./project-b/.claude/skills/20-your-custom-skill
```

## 💡 Tips & Best Practices

### Do's
✅ **Start small** - Begin with 3-5 most relevant skills
✅ **Customize** - Make skills fit your project
✅ **Document** - Track which skills and customizations
✅ **Review regularly** - Check for toolkit updates monthly
✅ **Share learnings** - Contribute improvements back

### Don'ts
❌ **Don't copy all** - Only what you need
❌ **Don't blindly update** - Review changes first
❌ **Don't ignore examples** - They show best practices
❌ **Don't skip testing** - Verify examples work
❌ **Don't forget to customize** - Generic skills less useful

## 🔍 Troubleshooting

### Skill Not Showing in Claude Code

1. Check `.claude/skills/` directory exists
2. Verify skill has `SKILL.md` file
3. Ensure frontmatter is correct
4. Restart Claude Code

### Examples Don't Work

1. Check prerequisites in `SKILL.md`
2. Verify technology versions match
3. Adjust file paths for your structure
4. Review customization needed

### Conflicting Skills

If skills overlap:
1. Check which skill is more comprehensive
2. Merge useful parts from both
3. Remove redundant skill

## 📚 Next Steps

- **[Creating Custom Skills](creating-custom-skills.md)** - Build your own
- **[Best Practices](best-practices.md)** - Recommendations
- **[Contributing](../CONTRIBUTING.md)** - Share back to community

---

**Happy coding with Claude!** 🚀

# Getting Started with Claude Code Toolkit

Quick guide to using the Claude Code Toolkit in your projects.

## 📦 What You'll Need

- **Claude Code** installed and configured
- **A project** with `.claude/` directory
- **Git** (optional, for version control)

## 🚀 Quick Start (5 minutes)

### Step 1: Browse Available Skills

```bash
cd ~/projects/claude-code-toolkit/skills
ls -la
```

You'll see skills organized by category:
- `angular/` - Angular-specific skills
- `backend/` - Backend development skills
- `devops/` - Deployment and infrastructure
- `general/` - Language-agnostic patterns

### Step 2: Copy a Skill to Your Project

```bash
# Example: Add Angular modern features skill to your project
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ~/your-project/.claude/skills/06-angular-modern-features
```

**Naming Convention**: Use `XX-skill-name` format where XX is a number for ordering.

### Step 3: Customize for Your Project

Edit the `SKILL.md` file:

```markdown
---
name: angular-modern-features
description: |
  Angular 18+ patterns for YOUR-PROJECT-NAME: signals, standalone components,
  @if/@for control flow, inject(), OnPush change detection...
---

# Angular Modern Features

## Purpose
Implement modern Angular 18+ patterns in YOUR-PROJECT-NAME...
```

Replace:
- Project name and branding
- File paths specific to your structure
- Technology versions
- Examples with your domain

### Step 4: Use in Claude Code

In Claude Code, reference the skill:
```
Can you use the angular-modern-features skill to create a user dashboard component?
```

Or invoke directly (if supported):
```
/skill angular-modern-features
```

## 📁 Project Structure

Your project after adding skills:

```
your-project/
├── .claude/
│   ├── config.json
│   └── skills/
│       ├── 01-your-custom-skill/
│       ├── 06-angular-modern-features/     # From toolkit
│       ├── 09-supabase-integration/        # From toolkit
│       └── 14-performance-optimization/    # From toolkit
├── src/
└── ...
```

## 🎯 Choosing Skills for Your Project

### By Technology Stack

| Stack | Recommended Skills |
|-------|-------------------|
| **Angular + Supabase** | angular-modern-features, supabase-integration, angular-material-styling |
| **NestJS API** | nestjs-patterns, error-handling, testing-generation |
| **Full-Stack** | All of the above + docker-deployment, performance-optimization |
| **Any Project** | code-review, documentation-generation, github-workflow-integration |

### By Project Phase

**1. Planning**
- prp-creation (if using PRP system)

**2. Setup**
- nx-monorepo-compliance (if using Nx)
- design-system (establish UI patterns)

**3. Development**
- Frontend: angular-modern-features, angular-material-styling
- Backend: nestjs-patterns, supabase-integration
- Quality: testing-generation, security-validation

**4. Pre-Production**
- docker-deployment
- performance-optimization
- error-handling

**5. Maintenance**
- code-review
- documentation-generation
- migration-scripts

## 🔧 Customization Tips

### Generic → Project-Specific

1. **Find/Replace Project Name**
```bash
# In all skill files
find .claude/skills -type f -name "*.md" -exec sed -i 's/YOUR-PROJECT/MyProject/g' {} +
```

2. **Update File Paths**
```markdown
# Before
apps/frontend/src/app/...

# After (if your structure differs)
src/app/...
```

3. **Adjust Technology Versions**
```markdown
# Before
Angular 18+

# After (if you're on older version)
Angular 17+
```

4. **Add Your Conventions**
```markdown
## Team Conventions

- Use `app-` prefix for components
- Services go in `core/services/`
- Keep components under 200 lines
```

## 💡 Best Practices

### Do's
✅ Copy only skills you need
✅ Customize for your project
✅ Keep skills up to date with toolkit
✅ Add project-specific examples
✅ Document customizations

### Don'ts
❌ Copy all skills blindly
❌ Use without reading first
❌ Forget to update project-specific info
❌ Skip testing examples
❌ Ignore prerequisites

## 🔄 Updating Skills

When toolkit skills are updated:

```bash
# 1. Check what changed
cd ~/projects/claude-code-toolkit
git pull origin main

# 2. Review changes
git log --oneline -10

# 3. Selectively update your project's copy
cp -r ~/projects/claude-code-toolkit/skills/angular/modern-features \
      ~/your-project/.claude/skills/06-angular-modern-features

# 4. Merge your customizations
# (manual merge needed if you customized)
```

## 📚 Next Steps

- **[Using Skills in Projects](using-skills-in-projects.md)** - Detailed integration guide
- **[Creating Custom Skills](creating-custom-skills.md)** - Build your own skills
- **[Best Practices](best-practices.md)** - Recommendations and patterns

## 💬 Need Help?

- Check the skill's `SKILL.md` for specific guidance
- Review examples in `examples/` directory
- Open an [issue](https://github.com/jayampathiw/claude-code-toolkit/issues)
- Start a [discussion](https://github.com/jayampathiw/claude-code-toolkit/discussions)

---

**You're ready to go!** Start with 2-3 skills most relevant to your current work.

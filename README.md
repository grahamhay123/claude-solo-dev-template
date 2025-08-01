# Claude Solo Developer Template

A GitHub template repository for solo developers using Claude for automated code reviews, fixes, and streamlined development workflow.

## 🚀 Quick Start

1. **Use this template** → Create new repository
2. **Follow [TEMPLATE_SETUP.md](TEMPLATE_SETUP.md)** → Configure secrets and branch protection
3. **Push your project** → Start developing with Claude reviews
4. **Create PRs** → Get automated reviews and fixes

## 🎯 What This Template Provides

- ✅ **Claude code review workflow** (automatic on PRs)
- ✅ **Automated fix capabilities** (when you request them)
- ✅ **Solo developer branch protection** (no human approval required)
- ✅ **Vercel deployment integration** (preview + production)
- ✅ **Comprehensive setup guide** (handles all edge cases)

## 🔄 Your Development Workflow

```mermaid
graph LR
    A[Claude creates project locally] --> B[Test & connect Vercel]
    B --> C[Create repo from template]
    C --> D[Push project to GitHub]
    D --> E[Create PR]
    E --> F[Claude reviews automatically]
    F --> G{Review passes?}
    G -->|Yes| H[Merge → Deploy]
    G -->|No| I[Request Claude fixes]
    I --> J[Claude commits fixes]
    J --> G
```

## 📋 Perfect For

- Solo developers who want code review
- Projects requiring security best practices
- Automated quality control
- Streamlined deployment pipeline
- Learning from AI feedback

## 🛠 Setup Required

- GitHub Personal Access Token
- Anthropic API Key
- 5 minutes following the setup guide

See **[TEMPLATE_SETUP.md](TEMPLATE_SETUP.md)** for complete instructions.

---

**Start building better code with Claude! 🤖**
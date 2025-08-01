# Claude Solo Developer Template Setup

This template provides a complete workflow for solo developers using Claude for automated code reviews, fixes, and Vercel deployments.

## Initial Setup (One-time per repository)

### 1. Add GitHub Secrets

Go to your repository → **Settings** → **Secrets and variables** → **Actions**

Add these two secrets:

#### `CLAUDE_GITHUB_TOKEN`
- Generate a new Personal Access Token: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
- Required scopes: `repo`, `workflow`, `write:packages`
- Copy the token and add as secret value

#### `ANTHROPIC_API_KEY`
- Get your API key from: https://console.anthropic.com/
- Add the key (starts with `sk-ant-...`) as secret value
- **This key can be reused across all your projects**

### 2. Configure Branch Protection

Go to your repository → **Settings** → **Branches** → **Add rule**

**Rule settings:**
- ✅ Branch name pattern: `main`
- ✅ Require a pull request before merging
- ✅ Require status checks to pass before merging
- ✅ Require branches to be up to date before merging
- ✅ Add status check: `Claude Code Review`
- ❌ **Uncheck** "Require approvals" (for solo development)

### 3. Verify Vercel Connection

If your project was already connected to Vercel:
- Vercel should automatically detect the new GitHub repository
- Check Vercel dashboard to confirm deployment webhook is active
- If not connected, link your Vercel project to this GitHub repository

## Development Workflow

### Creating Pull Requests

1. **Create feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   git push -u origin feature/your-feature-name
   ```

2. **Create PR**:
   ```bash
   gh pr create --title "Your feature description" --body "Description of changes"
   ```

### Claude Review Process

**Automatic Review**: Claude will automatically review your PR and provide feedback

**Request Fixes**: Add a comment to your PR:
```
@claude please fix the issues you identified
```

**Request Specific Changes**: 
```
@claude please fix the security vulnerability you mentioned
@claude please optimize the performance issue in the database query
```

## Workflow Scenarios

### ✅ Scenario 1: Review Pass
1. Create PR → Claude reviews → All good
2. Merge PR → Deploy to production

### ✅ Scenario 2: Review Fail → Fix → Pass
1. Create PR → Claude finds issues
2. Comment: `@claude please fix these issues`
3. Claude commits fixes → All checks pass
4. Merge PR → Deploy to production

### ✅ Scenario 3: Review Fail → Fix → Still Fail
1. Create PR → Claude finds issues
2. Comment: `@claude please fix these issues`
3. Claude commits fixes → Some checks still fail
4. **Options**:
   - Ask Claude to fix remaining issues: `@claude please fix the remaining test failures`
   - Fix issues manually in your local branch
   - Close PR if changes aren't worth pursuing

### Status Check Protection
- **Failing builds/tests block merging** (your safety net)
- **Cannot merge broken code** even if review passes
- **Vercel preview deployments** help test changes

## Troubleshooting

### Claude Review Not Running
- Check that both secrets (`CLAUDE_GITHUB_TOKEN`, `ANTHROPIC_API_KEY`) are added
- Verify the workflow file is in `.github/workflows/claude-code-review.yml`
- Check the Actions tab for error details

### Cannot Merge PR (No Approval)
- Verify branch protection is configured with "Require approvals" **unchecked**
- For solo development, you don't need human approvals

### Vercel Not Deploying
- Check that Vercel is connected to your GitHub repository
- Verify webhook exists: `gh api repos/OWNER/REPO/hooks`
- Re-connect Vercel to GitHub if needed

### Claude Cannot Fix Issues
- Claude will indicate when it cannot resolve problems
- You can fix issues manually and push to the same PR branch
- Status checks will re-run automatically

## Benefits of This Setup

- ✅ **Automated code reviews** on every PR
- ✅ **Automated fixes** when requested  
- ✅ **Preview deployments** for testing
- ✅ **Production deployments** only after review
- ✅ **Safety nets** prevent deploying broken code
- ✅ **Solo developer friendly** (no human approval required)
- ✅ **Handles all edge cases** (review failures, fix failures, etc.)

## Project Structure

This template provides the infrastructure. Add your project files:

```
your-project/
├── .github/
│   └── workflows/
│       └── claude-code-review.yml    # ✅ Provided
├── src/                              # Your project files
├── package.json                      # Your project files  
├── README.md                         # Your project files
└── TEMPLATE_SETUP.md                 # ✅ This file (can delete after setup)
```

---

**Happy coding with Claude! 🤖**
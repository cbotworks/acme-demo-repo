# Git Flow Workflow Guide

This document describes the Git Flow branching model used in the Acme Product Platform project.

---

## Table of Contents

- [Overview](#overview)
- [Branch Types](#branch-types)
- [Workflow](#workflow)
- [Examples](#examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

We use **Git Flow**, a branching model that provides a robust framework for managing releases, hotfixes, and feature development.

### Key Benefits

- ✅ Clear separation between development and production code
- ✅ Support for parallel development
- ✅ Easy release management
- ✅ Quick hotfix deployment
- ✅ Clean history and traceability

### Branch Hierarchy

```
main (production)
  ├── release/v2.1.0 (pre-production)
  │   └── hotfix/critical-bug
  └── develop (integration)
      ├── feature/user-authentication
      ├── feature/product-search
      ├── feature/order-tracking
      └── bugfix/payment-validation
```

---

## Branch Types

### 1. Main Branch (`main`)

**Purpose**: Production-ready code

**Characteristics**:
- Always stable and deployable
- Protected branch (no direct commits)
- Tagged with version numbers
- Triggers production deployments

**Lifetime**: Permanent

**Naming**: `main`

```bash
# View main branch
git checkout main
git pull origin main
```

---

### 2. Develop Branch (`develop`)

**Purpose**: Integration branch for features

**Characteristics**:
- Latest development changes
- Should be stable but not production-ready
- Protected branch (no direct commits)
- Triggers staging deployments

**Lifetime**: Permanent

**Naming**: `develop`

```bash
# View develop branch
git checkout develop
git pull origin develop
```

---

### 3. Feature Branches (`feature/*`)

**Purpose**: New feature development

**Characteristics**:
- Branch from `develop`
- Merge back to `develop`
- Can have multiple feature branches simultaneously
- Deleted after merge

**Lifetime**: Temporary (until feature complete)

**Naming**: `feature/<issue-number>-<short-description>`

**Examples**:
- `feature/123-user-authentication`
- `feature/456-product-search`
- `feature/789-payment-integration`

```bash
# Create feature branch
git checkout develop
git pull origin develop
git checkout -b feature/123-user-authentication

# Work on feature
git add .
git commit -m "feat(auth): add OAuth 2.0 support"
git push origin feature/123-user-authentication

# Create Pull Request to develop
# After approval and merge, delete branch
git branch -d feature/123-user-authentication
git push origin --delete feature/123-user-authentication
```

---

### 4. Release Branches (`release/*`)

**Purpose**: Prepare for production release

**Characteristics**:
- Branch from `develop`
- Merge to both `main` and `develop`
- Only bug fixes, documentation, and release prep
- No new features allowed

**Lifetime**: Temporary (until release)

**Naming**: `release/vX.Y.Z`

**Examples**:
- `release/v2.1.0`
- `release/v2.2.0`
- `release/v3.0.0`

```bash
# Create release branch
git checkout develop
git pull origin develop
git checkout -b release/v2.1.0

# Update version number
npm version 2.1.0
git add package.json package-lock.json
git commit -m "chore(release): bump version to 2.1.0"

# Make release-related fixes
git commit -m "fix(docs): update changelog for v2.1.0"

# Push release branch
git push origin release/v2.1.0

# After QA approval, merge to main
git checkout main
git merge --no-ff release/v2.1.0
git tag -a v2.1.0 -m "Release version 2.1.0"
git push origin main --tags

# Merge back to develop
git checkout develop
git merge --no-ff release/v2.1.0
git push origin develop

# Delete release branch
git branch -d release/v2.1.0
git push origin --delete release/v2.1.0
```

---

### 5. Hotfix Branches (`hotfix/*`)

**Purpose**: Emergency production fixes

**Characteristics**:
- Branch from `main`
- Merge to both `main` and `develop`
- For critical bugs in production only
- Creates new patch version

**Lifetime**: Temporary (until fix deployed)

**Naming**: `hotfix/vX.Y.Z-<description>` or `hotfix/<issue-number>-<description>`

**Examples**:
- `hotfix/v2.1.1-payment-bug`
- `hotfix/999-security-patch`
- `hotfix/v2.1.2-critical-fix`

```bash
# Create hotfix branch
git checkout main
git pull origin main
git checkout -b hotfix/v2.1.1-payment-bug

# Fix the bug
git commit -m "fix(payment): resolve payment processing timeout"

# Update version
npm version patch  # 2.1.0 -> 2.1.1
git add package.json package-lock.json
git commit -m "chore(release): bump version to 2.1.1"

# Push hotfix branch
git push origin hotfix/v2.1.1-payment-bug

# Merge to main
git checkout main
git merge --no-ff hotfix/v2.1.1-payment-bug
git tag -a v2.1.1 -m "Hotfix version 2.1.1"
git push origin main --tags

# Merge back to develop
git checkout develop
git merge --no-ff hotfix/v2.1.1-payment-bug
git push origin develop

# Delete hotfix branch
git branch -d hotfix/v2.1.1-payment-bug
git push origin --delete hotfix/v2.1.1-payment-bug
```

---

### 6. Bugfix Branches (`bugfix/*`)

**Purpose**: Non-critical bug fixes

**Characteristics**:
- Branch from `develop`
- Merge back to `develop`
- For bugs found in development/staging
- Not for production issues (use hotfix)

**Lifetime**: Temporary

**Naming**: `bugfix/<issue-number>-<description>`

**Examples**:
- `bugfix/234-form-validation`
- `bugfix/567-ui-alignment`

```bash
# Create bugfix branch
git checkout develop
git pull origin develop
git checkout -b bugfix/234-form-validation

# Fix the bug
git commit -m "fix(forms): add email validation"

# Push and create PR to develop
git push origin bugfix/234-form-validation
```

---

## Workflow

### Feature Development Flow

```mermaid
graph LR
    A[develop] -->|create| B[feature/xyz]
    B -->|develop| B
    B -->|PR| A
    A -->|approved| A
```

**Steps**:
1. Create feature branch from `develop`
2. Develop feature with commits
3. Push to remote and create Pull Request
4. Code review and approval
5. Merge to `develop`
6. Delete feature branch

---

### Release Flow

```mermaid
graph LR
    A[develop] -->|create| B[release/vX.Y.Z]
    B -->|fixes only| B
    B -->|merge| C[main]
    B -->|merge back| A
    C -->|tag| D[vX.Y.Z]
```

**Steps**:
1. Create release branch from `develop`
2. Update version number
3. Perform QA testing
4. Fix bugs (no new features)
5. Merge to `main` and tag
6. Merge back to `develop`
7. Delete release branch

---

### Hotfix Flow

```mermaid
graph LR
    A[main] -->|create| B[hotfix/vX.Y.Z]
    B -->|critical fix| B
    B -->|merge| A
    B -->|merge back| C[develop]
    A -->|tag| D[vX.Y.Z]
```

**Steps**:
1. Create hotfix branch from `main`
2. Fix critical bug
3. Update version (patch)
4. Merge to `main` and tag
5. Merge back to `develop`
6. Delete hotfix branch

---

## Examples

### Example 1: Developing a New Feature

```bash
# 1. Start from develop
git checkout develop
git pull origin develop

# 2. Create feature branch
git checkout -b feature/101-add-dark-mode

# 3. Make changes
# ... develop the feature ...
git add src/components/ThemeProvider.tsx
git commit -m "feat(ui): add dark mode support"

git add src/hooks/useTheme.ts
git commit -m "feat(ui): add theme hook"

# 4. Push to remote
git push origin feature/101-add-dark-mode

# 5. Create Pull Request on GitHub
# ... wait for review and approval ...

# 6. After merge, cleanup
git checkout develop
git pull origin develop
git branch -d feature/101-add-dark-mode
```

---

### Example 2: Preparing a Release

```bash
# 1. Create release branch from develop
git checkout develop
git pull origin develop
git checkout -b release/v2.2.0

# 2. Update version
npm version 2.2.0 --no-git-tag-version
git add package.json package-lock.json
git commit -m "chore(release): bump version to 2.2.0"

# 3. Update CHANGELOG
# ... edit CHANGELOG.md ...
git add CHANGELOG.md
git commit -m "docs(changelog): update for v2.2.0"

# 4. Push release branch
git push origin release/v2.2.0

# 5. QA testing
# ... fix bugs if found ...
git commit -m "fix(ui): resolve button alignment in release"

# 6. Merge to main
git checkout main
git pull origin main
git merge --no-ff release/v2.2.0
git tag -a v2.2.0 -m "Release version 2.2.0"
git push origin main --tags

# 7. Merge back to develop
git checkout develop
git pull origin develop
git merge --no-ff release/v2.2.0
git push origin develop

# 8. Cleanup
git branch -d release/v2.2.0
git push origin --delete release/v2.2.0
```

---

### Example 3: Emergency Hotfix

```bash
# 1. Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix/v2.1.3-payment-critical

# 2. Fix the critical bug
# ... make the fix ...
git add src/services/payment.service.ts
git commit -m "fix(payment): resolve critical timeout issue"

# 3. Update version
npm version patch --no-git-tag-version
git add package.json package-lock.json
git commit -m "chore(release): bump version to 2.1.3"

# 4. Merge to main immediately
git checkout main
git merge --no-ff hotfix/v2.1.3-payment-critical
git tag -a v2.1.3 -m "Hotfix version 2.1.3 - Critical payment fix"
git push origin main --tags

# 5. Merge to develop
git checkout develop
git merge --no-ff hotfix/v2.1.3-payment-critical
git push origin develop

# 6. Cleanup
git branch -d hotfix/v2.1.3-payment-critical
git push origin --delete hotfix/v2.1.3-payment-critical
```

---

## Best Practices

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style
- `refactor`: Refactoring
- `test`: Tests
- `chore`: Maintenance

**Examples**:
```
feat(auth): add OAuth 2.0 support
fix(payment): resolve timeout in payment processing
docs(readme): update installation instructions
refactor(api): simplify error handling
test(orders): add integration tests for order flow
chore(deps): update dependencies
```

---

### Pull Requests

**Before creating PR**:
- [ ] Branch is up to date with target branch
- [ ] All tests passing
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] CHANGELOG.md updated

**PR Guidelines**:
- Small, focused changes (< 400 lines preferred)
- Clear description of changes
- Link to related issue
- Screenshots for UI changes
- Test coverage maintained

---

### Version Numbering

We follow [Semantic Versioning](https://semver.org/):

```
MAJOR.MINOR.PATCH

2.1.3
```

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

**Examples**:
- `2.0.0` → `2.1.0`: New feature added
- `2.1.0` → `2.1.1`: Bug fix
- `2.1.0` → `3.0.0`: Breaking change

---

### Branch Protection Rules

**`main` branch**:
- Require pull request reviews (2 approvals)
- Require status checks to pass
- Require branches to be up to date
- Enforce code owners review
- No force push
- No deletion

**`develop` branch**:
- Require pull request reviews (1 approval)
- Require status checks to pass
- No force push
- No deletion

---

## Troubleshooting

### Merge Conflicts

```bash
# Update your branch with latest changes
git checkout feature/my-feature
git fetch origin
git merge origin/develop

# Resolve conflicts manually
# ... edit conflicted files ...

git add <resolved-files>
git commit -m "chore: resolve merge conflicts"
git push origin feature/my-feature
```

---

### Accidentally Committed to Wrong Branch

```bash
# If not pushed yet
git reset HEAD~1  # Undo last commit, keep changes
git stash         # Stash changes
git checkout correct-branch
git stash pop     # Apply changes to correct branch
git add .
git commit -m "..."
```

---

### Undo Last Commit

```bash
# Undo commit but keep changes
git reset --soft HEAD~1

# Undo commit and discard changes
git reset --hard HEAD~1
```

---

### Sync Forked Repository

```bash
# Add upstream remote
git remote add upstream https://github.com/acme/product-platform.git

# Fetch upstream
git fetch upstream

# Merge upstream/main to your main
git checkout main
git merge upstream/main
git push origin main
```

---

## Quick Reference

```bash
# Feature development
git checkout -b feature/issue-123-description
# ... work ...
git push origin feature/issue-123-description
# ... create PR to develop ...

# Release preparation
git checkout -b release/v2.2.0
# ... prepare release ...
git merge --no-ff to main
git merge --no-ff to develop

# Emergency hotfix
git checkout -b hotfix/v2.1.1-description
# ... fix ...
git merge --no-ff to main
git merge --no-ff to develop

# View all branches
git branch -a

# Delete local branch
git branch -d branch-name

# Delete remote branch
git push origin --delete branch-name
```

---

## Resources

- [Git Flow Cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/)
- [Atlassian Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)

---

**Last Updated**: February 2026

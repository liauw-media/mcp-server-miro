# Rule: Git Workflow

**Priority:** HIGH - Enforced for all commits.

## Purpose

Maintain clean, traceable git history. Every change should be trackable to an issue.

---

## Rules

### 1. Issue-First Development

**NEVER start code without an issue.**

```bash
# WRONG - Starting work without issue
git checkout -b add-feature
# ... code ...

# RIGHT - Create issue first
gh issue create --title "Add user export feature"
# Issue #123 created
git checkout -b feature/123-user-export
```

### 2. Branch Naming Convention

```
<type>/<issue-id>-<short-description>

Types:
- feature/  - New functionality
- fix/      - Bug fixes
- hotfix/   - Urgent production fixes
- refactor/ - Code improvements
- docs/     - Documentation
- test/     - Test additions
- chore/    - Maintenance tasks
```

Examples:
```bash
feature/123-user-export
fix/456-login-timeout
hotfix/789-payment-crash
refactor/101-cleanup-auth
```

### 3. Commit Message Format

```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `refactor:` - Code change that neither fixes nor adds
- `docs:` - Documentation only
- `test:` - Adding/updating tests
- `chore:` - Maintenance, dependencies
- `perf:` - Performance improvement
- `style:` - Formatting, missing semicolons

**Examples:**
```bash
# Good
feat: add user export to CSV
fix: resolve login timeout on slow connections
refactor: simplify auth middleware
docs: update API documentation for v2
test: add integration tests for payment flow

# Bad
Fixed stuff
WIP
asdf
Update file.ts
```

### 4. Commit Size

Keep commits small and focused:

| Guideline | Target |
|-----------|--------|
| Lines changed | < 400 |
| Files changed | < 10 |
| Scope | Single logical change |

```bash
# BAD - Giant commit
git commit -m "Add feature, fix bugs, refactor code"

# GOOD - Atomic commits
git commit -m "feat: add user model"
git commit -m "feat: add user repository"
git commit -m "feat: add user controller"
git commit -m "test: add user endpoint tests"
```

### 5. Branch Protection

**Protected branches:** `main`, `master`, `staging`, `develop`

Rules:
- No direct pushes
- Require pull request
- Require approving review
- Require passing CI

```bash
# NEVER do this
git push origin main --force  # BLOCKED

# Always use PR
git push origin feature/123-my-feature
gh pr create
```

### 6. Pull Request Standards

PR must include:
- Descriptive title (same format as commits)
- Reference to issue: `Fixes #123` or `Closes #123`
- Description of changes
- Test plan or verification steps

```markdown
## Summary
Add user export functionality to download user data as CSV.

Fixes #123

## Changes
- Add export endpoint at GET /users/export
- Add CSV generation service
- Add rate limiting (max 10 exports/hour)

## Test Plan
- [ ] Run `npm test`
- [ ] Manual test: export 100 users
- [ ] Verify rate limiting works
```

### 7. Merge Strategy

| Branch | Merge To | Strategy |
|--------|----------|----------|
| feature/* | develop | Squash merge |
| fix/* | develop | Squash merge |
| develop | staging | Merge commit |
| staging | main | Merge commit |
| hotfix/* | main | Merge commit, then backport |

### 8. No Merge Commits in Feature Branches

Keep feature branches linear:

```bash
# If behind, rebase instead of merge
git fetch origin
git rebase origin/develop

# NOT
git merge origin/develop  # Creates merge commit
```

---

## Enforcement

| Violation | Action |
|-----------|--------|
| Direct push to protected branch | BLOCKED |
| Missing issue reference | WARNING on PR |
| Bad commit message format | WARNING, squash on merge |
| PR without description | BLOCK merge |
| Force push to shared branch | BLOCKED |

---

## Exceptions

- Initial repository setup
- CI/CD configuration changes (may need direct push)
- Emergency hotfixes (document afterward)

All exceptions require post-hoc documentation.

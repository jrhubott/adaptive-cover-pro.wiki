# Developer Workflow


### Branch Strategy

We use two long-lived branches:

```
main     ← last shipped stable release (hands-off between releases)
develop  ← active integration; all daily work lands here
  ├── feature/my-new-feature   (branched from develop)
  ├── fix/some-bug             (branched from develop)
  └── docs/update-something    (branched from develop)
```

| Branch | Role | Updated by |
|---|---|---|
| `main` | Last shipped stable release. Nothing else lands here. | Merge from `develop` at stable-release time; hotfix PRs |
| `develop` | Active integration. Features, fixes, and beta releases. | PRs from `feature/*` / `fix/*` branches off `develop` |

**Rules:**
- **All daily work goes to `develop`.** Branch off `develop`, and open your PR against `develop`.
- **`main` is hands-off** between releases — byte-identical to the last shipped tag. It only moves when a stable release is cut (`develop` → `main`), or when a hotfix lands *together with* the patch release it ships in.
- Beta releases are cut from `develop`; stable releases are cut from `main`.

> ⚠️ **Open your PR against `develop`, not `main`.** `main` is GitHub's default branch (it's what the repo shows first), so the "Compare & pull request" prompt will pre-select `main` — change the base to `develop`. A CI safety net auto-retargets any contributor PR opened against `main` over to `develop` and leaves a comment, but please set the base correctly up front. The only PRs that legitimately target `main` are maintainer hotfixes and the `develop` → `main` release merge.

### Creating a Feature Branch

```bash
# Start from up-to-date develop
git checkout develop
git pull origin develop

# Create your branch off develop
git checkout -b feature/my-new-feature   # or fix/... , docs/...

# Make changes, commit, push
git add .
git commit -m "feat: Add new feature"
git push origin feature/my-new-feature

# Open the PR with develop as the base branch:
gh pr create --base develop
```

**Branch naming:**

| Type | Prefix | Example |
|------|--------|---------|
| New feature | `feature/` | `feature/add-shade-control` |
| Bug fix | `fix/` | `fix/climate-mode-bug` |
| Docs | `docs/` | `docs/update-readme` |
| Issue (bug) | `fix/issue-NNN-` | `fix/issue-123-sensor-unavailable` |
| Issue (feature) | `feature/issue-NNN-` | `feature/issue-67-entity-picture` |

> **Hotfixes** are the maintainer-only exception, and they still start on `develop`: the fix lands there first as a normal `fix/` PR, then gets cherry-picked onto a `hotfix/` branch cut from `main` and shipped as an in-month patch. See [Developer Release Process](Developer-Release-Process#hotfix-releases).

### Commit Message Conventions

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation only changes
- `style:` - Code style changes (formatting, missing semicolons, etc.)
- `refactor:` - Code refactoring without changing functionality
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks (dependencies, tooling, etc.)

**Examples:**

```bash
# Feature
git commit -m "feat: Add lux threshold configuration option"

# Bug fix
git commit -m "fix: Correct manual override detection for open/close-only covers"

# Documentation
git commit -m "docs: Update README with new diagnostic sensors"

# Chore
git commit -m "chore: Bump version to v2026.7.0-beta.1"
```

### Pre-commit Hooks

Pre-commit hooks run automatically when you commit:

- **Ruff linting** - Code quality checks
- **Ruff formatting** - Code formatting
- **Prettier** - YAML/JSON formatting
- **Trailing whitespace** - Remove trailing whitespace
- **End-of-file fixer** - Ensure files end with newline

If a hook fails:
1. Review the changes made by auto-fix
2. Stage the fixed files: `git add .`
3. Commit again: `git commit -m "your message"`

To skip hooks (not recommended):
```bash
git commit --no-verify -m "your message"
```


# Developer Release Process


The release process is fully automated with the `./scripts/release` tool.

## Versioning & Cadence

The project uses **CalVer** — `Year.Month.Patch`, the same scheme as Home Assistant itself (e.g. `2026.7.0`, `2026.10.0`; the month is **not** zero-padded). The first CalVer release is `2026.7.0`, a clean break from the old SemVer line (`2.30.2`).

- **Monthly stable** `YYYY.M.0` ships on the **first Tuesday of each month**, cut from `develop` (merged into `main`).
- **In-month patches** `YYYY.M.1`, `.2`, … ship as needed during the month — **bug fixes only**.
- **Enhancements** are held for the **next month's** `YYYY.M.0`.
- **Betas** `YYYY.M.0-beta.N` are cut from `develop` ahead of the monthly drop.

**Stable releases are driven by an explicit version** — `./scripts/release 2026.7.0`. The SemVer bump words (`patch` / `minor` / `major`) are rejected for CalVer projects (they don't map to a calendar scheme); `beta` is kept as a convenience that auto-increments the `-beta.N` suffix. The script detects CalVer automatically (first version segment is a 4-digit year ≥ 2000). HACS update detection handles CalVer natively — it compares versions numerically, so existing `2.x` installs are correctly offered the `2026.x` update.

### Quick Start

```bash
# Create beta release (interactive, opens editor for notes)
./scripts/release beta --editor

# Create the monthly stable release from main (explicit Year.Month.Patch)
git checkout main
./scripts/release 2026.7.0 --editor
```

### Release Script Overview

The release script automates:
1. ✅ Version management in `manifest.json`
2. ✅ Git commit and annotated tag creation
3. ✅ Pushing to GitHub (triggers automated workflow)
4. ✅ Editing GitHub release with notes and prerelease flag
5. ✅ Verifying ZIP asset creation

### Command Syntax

```bash
./scripts/release [VERSION_SPEC] [OPTIONS]
```

**VERSION_SPEC** (CalVer — `Year.Month.Patch`):
- `YYYY.M.PATCH` - Explicit stable version (monthly drop `YYYY.M.0`; in-month fix `YYYY.M.N`)
- `YYYY.M.PATCH-beta.N` - Explicit beta version
- `beta` - Auto-increment the `-beta.N` suffix of the current version
- `patch` / `minor` / `major` - **rejected** for CalVer projects; the script prints the explicit-version command to use instead
- *(omit for interactive mode)*

**OPTIONS:**
- `--dry-run` - Preview operations without executing
- `--yes, -y` - Skip confirmation prompts
- `--editor, -e` - Open editor for release notes
- `--notes FILE` - Read release notes from file
- `--auto-notes` - Use auto-generated notes only
- `--force-branch` - Skip branch validation
- `--help, -h` - Show help text

### Release Types

#### Beta Releases

**When to use:** Testing new features ahead of the monthly drop (cut from `develop`)

**Characteristics:**
- Cut from `develop` (preferred; allowed from any branch with a warning)
- Version format: `YYYY.M.PATCH-beta.N`
- Marked as "prerelease" on GitHub
- Includes testing instructions
- Not recommended for production use

**Example workflow:**

```bash
# On develop
git checkout develop
git pull

# Create beta release (auto-increment the -beta.N suffix)
./scripts/release beta --editor

# Or with an explicit version (e.g. the first beta of the upcoming monthly)
./scripts/release 2026.7.0-beta.1 --editor
```

**Release notes template:**
```markdown
# Beta Release vX.Y.Z-beta.N

**⚠️ BETA RELEASE** - This is a beta version for testing purposes.

## Changes
- Feature: [description]
- Bug fix: [description]

## Testing Instructions
1. Install vX.Y.Z-beta.N
2. Test: [specific test cases]
3. Report issues at: https://github.com/jrhubott/adaptive-cover/issues

## Installation
Download `adaptive_cover_pro.zip` from assets below.
```

#### Production Releases

**When to use:** Stable releases from main branch

**Characteristics:**
- Created from `main` branch only (after merging `develop` in)
- Version format: `YYYY.M.PATCH` (explicit)
- Not marked as prerelease
- Production-ready
- Full release notes

**Example workflow:**

```bash
# Merge develop to main
git checkout main
git pull
git merge develop --no-ff
git push origin main

# Create the production release (explicit Year.Month.Patch)
./scripts/release 2026.7.0 --editor   # monthly drop
# or an in-month bug-fix patch:
./scripts/release 2026.7.1 --editor

# Forward-merge so develop carries the version bump
git checkout develop
git pull --ff-only
git merge main -m "Forward-merge main into develop after v2026.7.0 release"
git push
```

> ⚠️ **The forward-merge is part of the release, not a follow-up chore.** The release
> script creates the version-bump commit on `main` and stops there. Skip the merge and the
> next stable cut hits a phantom version-bump conflict.
> `.github/workflows/forward-merge-check.yml` fails when `main` holds commits that never
> reached `develop`, so a lapse surfaces within a day.

**Release notes template:**
```markdown
# Adaptive Cover Pro vX.Y.Z

## What's New
- [Feature highlights]

## Bug Fixes
- [Bug fixes]

## Breaking Changes
None

## Installation
### HACS: Update through HACS
### Manual: Download adaptive_cover_pro.zip
```

#### Hotfix Releases

**When to use:** a bug in the *currently shipped* stable can't wait for the next monthly drop.

Patches ship every few days, so "wait for the next patch" is usually right. Two questions decide it:

1. **Is the bug reachable from the shipped stable tag?** If the code the fix touches doesn't exist
   on `main` yet — a beta-only cover type, an unreleased refactor — no stable install can hit it.
   Not hotfixable; it ships when the feature does. Check it mechanically:
   ```bash
   git fetch origin main
   for f in $(gh pr view <develop-PR> --json files --jq '.files[].path'); do
     git cat-file -e "origin/main:$f" 2> /dev/null || echo "not on main: $f"
   done
   ```
2. **Is waiting for the next in-month patch actually unacceptable?** Data loss, covers stuck or
   unresponsive, and regressions from the current stable clear that bar. Cosmetic issues — and
   anything bundling a behaviour change or a config migration — do not.

**Write the fix on `develop` first, then cherry-pick it onto `main`.** Never the reverse: fixing on
`main` first means the fix can go missing from ongoing work if the forward-merge is skipped or
conflicts. Cherry-picking guarantees `develop` already has it.

The branch prefix **must** be `hotfix/` — the release tooling finds pending hotfix work by matching
branches and PR head refs that start with `hotfix/`, so `fix/<slug>-hotfix` is invisible to it.

```bash
# 1. The fix is already merged to develop as a normal fix/<slug> PR.

# 2. Cherry-pick the squash commit onto a branch cut from main
git checkout main && git pull --ff-only
git checkout -b hotfix/<slug>
git cherry-pick <develop-squash-sha>

# 3. Test on main's tree -- it may differ enough to need reconciling.
#    Never push a red hotfix branch.
./scripts/test

# 4. PR against main, labelled `hotfix`, body using `Refs #<issue>`
#    (never `Closes` -- the release-notify workflow closes it when the patch ships)
git push -u origin hotfix/<slug>
gh pr create --base main --title "fix: <summary> (hotfix)"

# 5. Land, release, and forward-merge as ONE step
gh pr merge <hotfix-PR> --squash --delete-branch
git checkout main && git pull --ff-only
./scripts/release 2026.7.1 --editor
git checkout develop && git pull --ff-only
git merge main -m "Forward-merge main into develop after v2026.7.1 release"
git push
```

> ⚠️ **Between releases `main` must be byte-identical to the last shipped tag.** That is why
> step 5 is one ceremony rather than three errands — landing a hotfix and releasing it later
> leaves `main` claiming to be a release it isn't. If a fix isn't ready to ship, leave it on
> the branch.

If the forward-merge conflicts with work already in `develop`, resolve it *in the merge* — never
duplicate the fix as a fresh commit on `develop`, which conflicts again at the next release.

#### Develop Builds (Automated)

**When to use:** never by hand — `.github/workflows/develop-build.yml` runs on every push to `develop`. There is no `./scripts/release dev` mode.

**Characteristics:**
- Built from the new tip of `develop` on every push (also runnable via `workflow_dispatch`). A `concurrency` group cancels an in-progress build when a newer push lands, so only the latest tip gets published.
- Version format: `YYYY.M.PATCH-alpha.<UTCtimestamp>` (SemVer pre-release). If the manifest carries a `-beta.N` suffix, the core is the in-progress release (suffix stripped); on a clean stable the core is the next in-month patch above the current version (e.g. `2026.7.0` → `2026.7.1-alpha.…`). The `-alpha.<timestamp>` suffix sorts **below** the current beta and the eventual stable, so a develop build never appears as the newest version to stable/beta users — they must select the exact `-alpha.` tag by hand
- Marked as "prerelease" on GitHub
- Only the newest 7 develop builds are kept; older ones are deleted automatically (tag and release), including stragglers from the two earlier grammars (`.dev<timestamp>`, `-nightly.N`)

**Why `-alpha.` and not something else** — the suffix has to sort below beta under *two independent* sorters, and only a SemVer pre-release identifier does:

| Sorter | Used by | `-alpha.<ts>` | `.dev<ts>` (old) | `-nightly.N` (older) |
|---|---|---|---|---|
| AwesomeVersion | HACS version dropdown | ✅ below beta | ✅ below beta | ❌ not a known modifier, sorts high |
| Generic version sort | GitHub `/tags`, `git --sort=version:refname` | ✅ `alpha` < `beta` | ❌ `dev` > `beta`, and a dot segment isn't a pre-release at all | ❌ `nightly` > `beta` |

The `.dev` grammar was the [PEP 440](https://peps.python.org/pep-0440/) spelling and satisfied HACS, but it broke GitHub's tag list: a beta cut mid-afternoon sank below develop builds made hours earlier, because a generic sorter compares `dev` against `beta` alphabetically. `-alpha.` is one grammar that satisfies both.

**How it differs from a beta:** a beta is a deliberate, human-authored cut with real release notes. A dev build is a snapshot of whatever is on `develop`, gated only by the test suite. It carries no curated notes and no "Should I install this?" guidance.

**What the workflow does:**

1. **Compute version** — checks out `develop` and computes the `-alpha.` version. No "did anything change?" gate is needed: the workflow only runs because a push already landed on `develop`.
2. **Test gate** — reuses `tests.yml`. The develop build is only published if the full suite passes.
3. **Tag & publish** — writes the alpha version into `manifest.json`, makes an ephemeral `chore: develop build` commit, tags it, and pushes **only the tag** (never the commit) so `develop` history stays clean. `publish-release.yml` then builds and publishes the pre-release. The tag is pushed with `RELEASE_PAT`, not `GITHUB_TOKEN` — a tag pushed with the default token would not trigger `publish-release.yml`.
4. **Prune** — deletes all but the seven most recent develop builds. It excludes the tag this run just pushed before counting, because the matching *release* is created asynchronously by `publish-release.yml` and almost never exists yet at prune time; counting on it kept seven **previous** builds and let the new one land on top, holding the population at eight.

**What this prune does not touch:** betas and stables. Its selector matches `-alpha.`/`.dev`/`-nightly.` only. Betas are pruned separately — see below.

#### Beta Retention

When a stable ships, `publish-release.yml` deletes every beta cut **for that same version** (release and tag). `v2026.8.0` shipping removes `v2026.8.0-beta.1…N`: those were rehearsals for something users can now install directly.

- Betas on lines that have **not** shipped are kept — they're still the newest build on their line.
- The step only runs for a bare stable tag, so publishing a beta or a develop build never triggers it.
- The match is a literal `${TAG}-beta.` prefix, not a regex. A version string is full of dots that would otherwise match any character, so `v2.3.0` cannot reach `v2.30.0`'s betas.
- It runs after the ZIP is attached, so a failure can't cost you the release.

This was added on 2026-07-29 alongside a one-time cleanup of the 116 already-superseded betas that had accumulated since the project started.

**Why push-triggered, not scheduled:** a push event runs the copy of the workflow that lives on the pushed branch, so `develop-build.yml` runs from `develop` itself. That removes the old dependency on the default branch that `on: schedule` had (schedules fire only from the repo's default branch), so the file no longer has to live on `main`.

### Release Script Workflow

Here's what happens when you run the release script:

```
1. Validate Environment
   ├─ Check required tools (git, gh, jq)
   ├─ Verify gh authentication
   ├─ Ensure working directory is clean
   └─ Validate manifest.json exists

2. Calculate Version
   ├─ Read current version from manifest.json
   ├─ Calculate new version based on VERSION_SPEC
   └─ Validate version format

3. Validate Branch
   ├─ Check current branch
   ├─ Ensure branch matches release type
   │  ├─ Beta: Any branch (usually feature/*)
   │  └─ Production: main branch only
   └─ Skip with --force-branch if needed

4. Get Release Notes
   ├─ Option 1: Open editor (--editor)
   ├─ Option 2: Read from file (--notes FILE)
   └─ Option 3: Auto-generate (--auto-notes)

5. Update Version
   └─ Update manifest.json with jq (preserves formatting)

6. Create Git Commit
   ├─ Stage manifest.json
   └─ Commit: "chore: Bump version to vX.Y.Z"

7. Create Annotated Tag
   ├─ Tag name: vX.Y.Z
   └─ Tag message: Release notes (Co-Authored-By filtered)

8. Push to GitHub
   ├─ Push commit to current branch
   └─ Push tag (triggers GitHub Actions workflow)

9. Wait for Workflow
   ├─ Poll GitHub every 5s
   ├─ Timeout: 60s
   └─ Workflow creates initial release + ZIP asset

10. Edit Release
    ├─ Set title: "Adaptive Cover Pro ⛅ vX.Y.Z"
    ├─ Set detailed notes
    └─ Add --prerelease flag for beta releases

11. Verify ZIP Asset
    ├─ Check adaptive_cover_pro.zip exists
    ├─ Verify size is reasonable (100KB-500KB)
    └─ Display success message with release URL
```

### Examples

#### Example 1: Beta Release (Interactive)

```bash
# On develop (or a feature branch with new feature)
git checkout develop

# Run release script in interactive mode
./scripts/release

# Select "3) Beta" (CalVer menu)
# Opens editor with template
# Edit release notes, save, and close
# Confirms and creates release
```

#### Example 2: Beta Release (Quick)

```bash
# Auto-increment beta, use auto-generated notes
./scripts/release beta --yes --auto-notes
```

#### Example 3: Production Release

```bash
# Ensure on main branch
git checkout main

# Create the monthly stable release with editor (explicit Year.Month.Patch)
./scripts/release 2026.7.0 --editor

# Edit release notes with full changelog
# Confirms and creates production release
```

#### Example 4: Explicit Beta Version

```bash
# Create a specific beta version
./scripts/release 2026.7.0-beta.1 --editor
```

#### Example 5: Release Notes from File

```bash
# Prepare release notes
cat > /tmp/release-notes.md << 'EOF'
# Adaptive Cover Pro v2026.7.0

## What's New
- New diagnostic sensors for troubleshooting
- Improved manual override detection
- Support for open/close-only covers

## Bug Fixes
- Fixed inverse state behavior for open/close-only covers
- Corrected unit display for Last Cover Action sensor
EOF

# Create release with notes from file
./scripts/release 2026.7.0 --notes /tmp/release-notes.md --yes
```

#### Example 6: Dry Run (Safe Testing)

```bash
# Preview what would happen without making changes
./scripts/release beta --dry-run

# Output shows all operations that would be performed
# No actual changes to git or GitHub
```

### Release Checklist

Before creating a release:

- [ ] All changes committed and pushed to feature branch
- [ ] Pre-commit hooks passing
- [ ] Code linted: `./scripts/lint`
- [ ] Manual testing completed with `./scripts/develop`
- [ ] README.md updated with new features/entities
- [ ] CLAUDE.md updated if development process changed
- [ ] Working directory clean: `git status`

For beta releases:
- [ ] On `develop`
- [ ] Version will be `YYYY.M.PATCH-beta.N`

For production releases:
- [ ] On `main` (with `develop` merged in)
- [ ] Beta testing completed successfully
- [ ] Version will be `YYYY.M.PATCH` (no beta suffix)

### Troubleshooting Releases

#### Problem: Working directory not clean

```
✗ Working directory is not clean
ℹ Commit or stash changes before creating a release
```

**Solution:** Commit or stash your changes:
```bash
git add .
git commit -m "your message"
# or
git stash
```

#### Problem: Production release from feature branch

```
✗ Production releases must be created from main branch
ℹ Current branch: feature/my-feature
ℹ Switch to main: git checkout main
```

**Solution:** Either:
1. Switch to main: `git checkout main`
2. Use beta version: `./scripts/release beta`
3. Override (not recommended): `./scripts/release --force-branch`

#### Problem: Tag already exists

```
✗ Tag already exists locally: v2026.7.0
```

**Solution:** Use a different version:
```bash
# Delete local tag if it's a mistake
git tag -d v2026.7.0

# Or use a different version
./scripts/release 2026.7.1
```

#### Problem: GitHub CLI not authenticated

```
✗ GitHub CLI not authenticated
ℹ Run: gh auth login
```

**Solution:** Authenticate with GitHub:
```bash
gh auth login
# Follow the prompts to authenticate
```

#### Problem: ZIP asset not found

```
✗ ZIP asset not found: adaptive_cover_pro.zip
```

**Solution:** Check GitHub Actions workflow:
```bash
# View recent workflow runs
gh run list --workflow=publish-release.yml

# View specific run details
gh run view <run-id>
```

The workflow might have failed. Check the logs and re-run if necessary.

#### Problem: Workflow timeout

```
✗ Workflow did not complete within 60s
```

**Solution:** The workflow is probably still running:
```bash
# Check workflow status
gh run list --workflow=publish-release.yml

# Wait for it to complete, then manually edit the release
gh release edit v2.5.0 --title "Title" --notes "Notes"
```

### Rollback on Failure

The release script automatically rolls back changes if an error occurs:

1. **Deletes the local tag** (if created)
2. **Deletes the remote tag** (if pushed)
3. **Resets the commit** (if manifest.json was committed)

If you need to manually rollback:

```bash
# Delete local tag
git tag -d vX.Y.Z

# Delete remote tag
git push --delete origin vX.Y.Z

# Reset last commit (if needed)
git reset --hard HEAD^

# Force push to remote (if commit was already pushed)
git push --force origin feature/branch-name
```

### CI/CD Mode

For automated releases in CI/CD pipelines:

```bash
# Non-interactive, no prompts, auto-generated notes
./scripts/release beta --yes --auto-notes
```

**Environment variables needed:**
- `GITHUB_TOKEN` - For `gh` authentication
- GitHub Actions automatically provides this


# What's New in v1.2.0

## New Feature: Create Release Workflow

A fully automated **release workflow** for creating releases from a `development` branch. The workflow squash-merges into `main`, creates a GitHub release with tag, and re-creates the development branch — all fully **restart-safe**.

### New Reusable Workflow

- **`create-release.yml`** — Orchestrates the complete release lifecycle as a `workflow_call` reusable workflow

### New Composite Actions

| Action | Description |
|--------|-------------|
| `check-release-tag-exists` | Checks if a git tag or GitHub release already exists |
| `create-github-release` | Creates a GitHub release with auto-generated notes; skips if already exists |
| `delete-branch` | Deletes a branch via API; idempotent (skips if not found) |
| `manage-release-pr` | Finds/creates a PR, checks mergeability, and squash-merges |
| `prepare-temp-branch` | Renames development branch to a temporary release branch |
| `recreate-branch` | Creates a branch from a source reference (branch, tag, or SHA) |

### Simulation Mode

Supports a **simulation mode** to verify merge feasibility without making changes:
- Creates a temporary PR from `development` → `main`, checks mergeability, then closes it
- Reports: ✅ simulation-ok, ❌ simulation-conflict, or ℹ️ no-changes

### New Workflow Template

- **`templates/workflows/git-create-release.yml`** — Ready-to-use wrapper workflow template with team authorization

---

## Restructuring: `examples/` → `templates/`

- Renamed `examples/` directory to `templates/` with improved structure:
  - `templates/workflows/` — Workflow YAML templates
  - `templates/actions/` — Customer exit action templates
- Moved `cx-derive-iflow-exclusions` from `.github/actions/` to `templates/actions/`

---

## Documentation Updates

- Updated all references from `examples/` to `templates/`
- Added `GIT_SUITE_TOKEN` repository-level secret requirement in setup guide
- Updated customer exit template path references

---

## Minor Fixes

- Changed default log level in documentation examples from `DEBUG` to `INFO`
- Updated LogLevel examples to use `INFO`, `ERROR`, `NONE` (removed `DEBUG`)
# What's New in v1.3.0

## GitHub App Authentication

Authentication across all workflows has been migrated from Personal Access Tokens (PAT) to **GitHub App authentication** — a more secure and maintainable approach.

Two separate GitHub Apps are used:

| App | Purpose |
|-----|---------|
| **CICD Reader App** | Reads workflow files and configuration from the `cicd-actions` repository |
| **Consumer Bot App** | Generates short-lived cross-organisation tokens for the consumer repository |

PAT fallbacks have been removed. GitHub App credentials are now required for all workflows.

---

## Security Content: Access Policies Sync

A new workflow syncs **Access Policies** from a development environment to all other configured environments.

### New Reusable Workflow

- **`btp-download-upload-access-policies.yml`** — Downloads access policies from a source environment and uploads them to target environments via a matrix strategy

### Key Capabilities

- Authenticates via GitHub App (Pattern B) for cross-organisation token generation
- Target environments are discovered automatically from the environment configuration
- Supports `PRD` as a deployment target

---

## Dashboard Generator

A new workflow generates a **GitHub Pages-hosted dashboard** giving an at-a-glance view of all integration packages and iFlows across environments.

### New Reusable Workflow

- **`btp-dashboard-generator.yml`** — Discovers configured environments, collects package and iFlow metadata from each, and publishes a static HTML dashboard to GitHub Pages

### Key Capabilities

- Filters packages using the `PACKAGE_REGEX` repository variable
- Validates inputs before spawning matrix jobs — fails fast on misconfiguration
- Requires GitHub Pages to be enabled (Settings → Pages → GitHub Actions source)

---

## iFlow Log Level Control

The deployment pipeline now automatically manages **MPL log levels** around each iFlow deployment.

### How It Works

1. Before deployment, the log level is set to the value configured in `Deployment_INTEGRATION_FLOW.json` (via the `LogLevel` field)
2. After deployment, the log level is reset to `INFO`

### Configuration

| Variable | Scope | Description |
|----------|-------|-------------|
| `BTP_SET_LOG_LEVEL` | Repository / Environment | Set to `false` to disable log level management entirely |

> **Note:** The log level API used is undocumented and subject to change without notice.

---

## Smarter Deployment Decision: `evaluate-deployment`

iFlow parameter update workflows now read `Deployment_INTEGRATION_FLOW.json` to decide whether to trigger a deployment after updating externalized parameters.

- The former `deploy-after-update` input has been replaced by the new **`evaluate-deployment`** step, which respects the `Deploy` flag from the JSON file
- Removes the need for a separate manual input — the deployment decision is driven by the configuration file

---

## Sync CICD Templates Overhaul

The `sync-cicd-templates` workflow that distributes workflow templates to consumer repositories has been significantly improved.

### New Capabilities

| Capability | Description |
|------------|-------------|
| **Scenario filtering** | Only templates that match the consumer's active scenarios are synced — unused templates are not pushed |
| **Auto-cleanup** | Orphaned scenario folders and stale workflow files are automatically removed from the consumer repository |
| **Direct push** | Templates are pushed directly to the consumer's default branch without an intermediate pull request |
| **State-aware dropdowns** | `workflow_dispatch` inputs reflect the current active scenarios |
| **Release manager check** | The triggering user must be a member of the release manager team before any sync is performed |

---

## Job Structure: Merged `initialize` Job

Across all reusable workflows, the separate `authorize` and `read-env-vars` jobs have been merged into a single **`initialize`** job.

- Reduces overall workflow run time by eliminating one sequential job hop
- Simplifies the workflow dependency graph
- All downstream jobs continue to consume the same outputs — no changes required in consumer workflows

---

## Minor Fixes

- Fixed self-sync robustness issues in the sync workflow
- Resolved `Deployment_INTEGRATION_FLOW.json` path resolution in the deploy job
- Fixed `[skip ci]` tag on sync commits to suppress unintended downstream workflow triggers
- Removed project-specific placeholder hints from role filter configuration
- Fixed `ARG_MAX` overflow when assembling large package JSON in `scan-iflow-roles`
- Added `GIT_CICD_REF` validation to the sync workflow with a clear error on missing value


## What’s New

## v1.1.0

The `Deployment_INTEGRATION_FLOW.json` format has been extended with new, optional capabilities.  
✅ **Fully backwards compatible** — existing files continue to work unchanged.

### New Features

- **New top‑level fields per iFlow**
  - `Rank` (default: `"100"`) – controls deployment order (lower deploys first)
  - `LogLevel` (default: `"INFO"`) – default iFlow log level
  - `Runtimes` (default: `"iflmap"`) – runtime environment
  - Missing fields are **auto‑added with defaults on export**

- **Optional `Environments` override block**
  - Allows per‑environment overrides for `Deploy`, `LogLevel`, and `Runtimes`
  - Top‑level values act as defaults
  - Legacy flat keys (e.g. `"DEV": "true"`) remain supported

### Notes

- No mandatory changes required
- `LogLevel` and `Runtimes` are currently logged only (not yet sent to the BTP API)
- API integration will follow in a future release


# Hydron-CLI: Dendron CLI Migration to Bun Runtime

**Goal:** Migrate dendron-cli package to run on Bun runtime with full cross-platform support (Windows/macOS/Linux), eliminating native module dependencies and improving performance.

## Overview

The dendron-cli is Dendron's command-line interface for automation tasks, publishing, and workspace management. Current implementation uses Node.js runtime with native module dependencies (rsync) that complicate cross-platform support.

**Migration approach:** In-place migration of existing dendron-cli package, not creating a separate "hydron-cli". Use feature flags during transition.

## Current Architecture

### Entry Point
- [packages/dendron-cli/src/index.ts](../../packages/dendron-cli/src/index.ts) - Main CLI entry with shebang `#!/usr/bin/env node`
- Uses `@dendronhq/api-server`, `@dendronhq/engine-server`, `@dendronhq/pods-core`

### Key Dependencies
- **yargs** - CLI argument parsing (Bun compatible)
- **execa** - Process execution (Bun compatible via `Bun.spawn()`)
- **rsync** (v0.6.1) - **Native module, needs replacement**
- **fs-extra** - File operations (Bun compatible)
- **clipboardy** - Clipboard access (check compatibility)

### Commands (17 total)
Located in [packages/dendron-cli/src/commands/](../../packages/dendron-cli/src/commands/):
- `dev` - Development server
- `doctor` - Workspace health checks
- `exportPod` - Export notes
- `importPod` - Import notes
- `publish` - Publishing commands
- `workspace` - Workspace management
- Others: `backfill`, `build-site`, `launchEngineServer`, `note`, `vault`, etc.

## Migration Steps

### 1. Update Entry Point & Shebang

**File:** [packages/dendron-cli/src/index.ts](../../packages/dendron-cli/src/index.ts)

```typescript
#!/usr/bin/env bun
// OR with fallback:
#!/usr/bin/env -S bash -c "command -v bun > /dev/null && exec bun \"$0\" \"$@\" || exec node \"$0\" \"$@\""
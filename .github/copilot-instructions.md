# Dendron Codebase Instructions

## Architecture Overview

Dendron is a **Lerna monorepo** implementing a VSCode extension for hierarchical note-taking. The architecture follows a layered dependency model:

**Core Layers (bottom-up):**
- `common-all` - Platform-agnostic types, utilities, constants (no Node.js deps)
- `common-server` - Node.js utilities (file system, git, logging)
- `unified` - Markdown processing (remark/rehype plugins)
- `engine-server` - Core engine logic (note parsing, indexing, querying)
- `plugin-core` - VSCode extension host (UI, commands, providers)

**Supporting Packages:**
- `api-server` - Express server for OAuth and external integrations
- `dendron-cli` - CLI tool for automation and publishing
- `pods-core` - Import/export functionality
- `engine-test-utils` - Test fixtures and utilities
- `common-test-utils` - Shared test helpers
- `dendron-plugin-views` - Webview components (React)

**Critical Dependency Rule:** Packages can only import from their declared dependencies. Check [package.json](package.json#L7-L24) for the dependency graph. The build order in [buildAll.js](bootstrap/scripts/buildAll.js#L15-L31) reflects this hierarchy.

## Development Workflows

### Initial Setup
```bash
yarn setup  # Installs deps, bootstraps lerna, builds all packages, makes CLI executable
```

### Build Commands
- `yarn bootstrap:build` - Full build (slow, ~5-10 min)
- `yarn bootstrap:build:fast` - Builds core packages only
- `make watch` - Parallel watch mode for active development
- `lerna run build --scope @dendronhq/<package>` - Build single package

**Build Order Matters:** Always build dependencies before dependents. See [buildAll.js](bootstrap/scripts/buildAll.js) for the canonical sequence.

### Testing
- Tests live in `engine-test-utils/src/__tests__/` 
- Run via Jest: `yarn test` or use VS Code task `test:watch`
- Test utilities: `EngineTestUtilsV4`, `TestPresetEntry` patterns
- Mock workspaces in `test-workspace/` for integration tests

### Package Publishing
- `yarn build:patch:local` - Build and publish to local Verdaccio registry
- `yarn build:patch:remote` - Publish to npm (requires permissions)
- Lerna handles version bumping with conventional commits

## Code Conventions

### TypeScript Patterns
- **Barrel exports**: All packages use `src/index.ts` to re-export public APIs
- **Interface naming**: `IFoo` for interfaces, `Foo` for classes
- **Type suffixes**: `FooOpts` for options, `FooResp` for responses
- **Error handling**: Wrap errors with `ErrorFactory.wrapIfNeeded()`, return `RespV3<T>` types with `error` field

### Naming Conventions
- Engine types prefixed with `D`: `DEngine`, `DNoteLink`, `DVault`
- Test files: `*.spec.ts` or `*.test.ts`
- Service classes: `FooService` pattern (e.g., `WorkspaceService`)

### Circular Dependencies
The [pre-push hook](hooks/pre-push.js#L34-L48) enforces circular dependency thresholds using Madge. Current thresholds:
- `common-all`: 0
- `engine-server`: 0  
- `plugin-core`: 1
- Keep dependencies acyclic where possible

## Key Architectural Patterns

### Engine Architecture
The engine (`DendronEngineV3` in `engine-server`) maintains in-memory stores:
- `NoteStore` - All notes indexed by ID and filename
- `SchemaStore` - Schema definitions
- `FuseQueryStore` - Full-text search index

Notes are loaded from filesystem vaults and cached in memory. The engine exposes `DEngineClient` interface used by plugin-core.

### VSCode Integration  
`plugin-core` implements VSCode extension via:
- `DendronExtension` class - Main extension singleton
- `EngineAPIService` - Wraps engine with VSCode-specific logic
- Commands in `src/commands/` - VSCode command handlers
- Providers in `src/providers/` - Tree views, completion, etc.

### File Watching
`FileWatcher` in engine-server monitors vault changes with chokidar and syncs to engine stores.

### Testing Strategy
Tests use `runEngineTestV5` pattern with preset configurations:
```typescript
runEngineTestV5(
  testCases([
    { name: "basic", only: true, preSetupHook: async ({ vaults }) => { ... } }
  ])
);
```

## Common Tasks

### Adding a New Package
1. Copy `packages/_pkg-template/`
2. Update `package.json` workspace list
3. Add to build scripts in `buildAll.js`
4. Add TypeScript path in root `tsconfig.json`

### Modifying the Engine
Changes to `engine-server` require rebuilding `plugin-core`:
```bash
cd packages/engine-server && yarn build
cd ../plugin-core && yarn build
```

### Working with Prisma (engine-server)
The engine uses Prisma for note metadata storage:
- Schema: `packages/engine-server/prisma/schema.prisma`
- Generate client: `yarn db-gen` or `cd packages/engine-server && yarn buildPrismaClient`

### Plugin Development
- Run extension: Press F5 in VSCode (launches Extension Host)
- Debug: Set breakpoints in `plugin-core/src/`
- Logs: Output channel "Dendron" in VSCode
- Watch mode: Use `make watch` while developing

## Important Files
- [lerna.json](lerna.json) - Monorepo configuration
- [tsconfig.json](tsconfig.json) - TypeScript path mappings
- [jest.config.js](jest.config.js) - Test configuration
- [bootstrap/scripts/buildAll.js](bootstrap/scripts/buildAll.js) - Build orchestration
- [Makefile](Makefile) - Common dev commands

## Resources
- [Contributing Guide](CONTRIBUTING.md)
- [Development Wiki](https://wiki.dendron.so/notes/7aFrHnTNespaRzhlTwftM.html)
- [Discord #dev Channel](https://link.dendron.so/discord)

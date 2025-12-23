# Plan: Migrate Dendron to Bun with Cross-Platform Support

Converting Dendron to Bun is **highly feasible** with major blockers now resolved. **Bun has native SQLite support (`bun:sqlite`)**, eliminating the sqlite3 native module blocker. **Prisma can be replaced** since it's only a thin wrapper over raw SQL. Remaining work: Lerna replacement, shell script conversion, and rsync replacement.

A phased approach starting with a parallel "hydron-cli" package is not recommended—maintaining dual implementations would double maintenance burden. Instead, migrate incrementally within existing packages using feature flags or separate branches.

## Critical Discoveries

### 1. Bun Native SQLite
**Bun includes built-in SQLite support via `bun:sqlite` module:**
- **No native compilation** - SQLite embedded in Bun runtime
- **3-6x faster** than better-sqlite3 for read queries  
- **Cross-platform** - works on Windows/macOS/Linux without platform-specific binaries
- **Synchronous API** - prepared statements, transactions, WAL mode support
- **Type compatibility** - Uint8Array for BLOB, bigint support

### 2. Prisma is Replaceable
**Current Prisma usage in Dendron is minimal:**
- Only provides typed CRUD wrappers (`findUnique`, `findMany`, `create`, `delete`)
- Complex SQL (FTS5 full-text search, triggers, bulk inserts) already uses raw SQL via `$queryRawUnsafe()`
- Schema definition can be migrated to raw SQL CREATE TABLE statements (already in `createAllTables()`)
- **No ORM features** are actually used - just a thin query interface

**Migration path:** Replace Prisma Client calls with `bun:sqlite` prepared statements - straightforward 1:1 mapping.

### 3. Bun Native File Operations
**Bun provides high-performance file APIs:**
- Built-in `Bun.file()`, `Bun.write()`, `Bun.glob()` 
- Native async file operations faster than Node.js equivalents
- Cross-platform path handling with `Bun.resolveSync()`
- Can replace `rsync` native module with Bun file operations + checksums

## Steps: 

1. **Replace Prisma with bun:sqlite** - Refactor [engine-server/src/drivers/SQLiteMetadataStore.ts](../../packages/engine-server/src/drivers/SQLiteMetadataStore.ts) to use `bun:sqlite` Database API; replace Prisma Client methods (`findUnique`, `create`, etc.) with prepared statements; keep existing raw SQL for FTS5; remove [prisma-shim.js](../../packages/engine-server/src/drivers/prisma-shim.js) and CDN dependency
2. **Replace rsync with Bun file operations** - Refactor rsync usage in [dendron-cli](../../packages/dendron-cli) to use Bun's native file APIs (`Bun.file()`, `Bun.write()`); implement checksumming for incremental sync; ensure cross-platform compatibility for Windows
3. **Replace Lerna with Bun workspaces** - Migrate monorepo management from Lerna to Bun's native workspace support; update [buildAll.js](../../bootstrap/scripts/buildAll.js#L15-L31) to use `bun --filter` commands while preserving the dependency build order; migrate version bumping to Bun-based scripts
4. **Convert shell scripts to cross-platform TypeScript** - Rewrite [buildPatch.sh](../../bootstrap/scripts/buildPatch.sh), [watch.sh](../../watch.sh), and shell/ scripts as TypeScript using Bun's runtime; ensure Windows compatibility without requiring Git Bash; use `Bun.spawn()` for process execution
5. **Migrate package.json scripts to Bun commands** - Replace yarn/npm commands across all 15 packages with Bun equivalents (`bun run`, `bun test`); update [dendron-cli](../../packages/dendron-cli) executable to use `#!/usr/bin/env bun`; ensure backward compatibility for contributors
6. **Migrate test suite to bun test** - Convert Jest tests to Bun's test runner (API compatible); update [engine-test-utils](../../packages/engine-test-utils) test utilities; verify snapshot compatibility; update CI test commands
7. **Update CI/CD for Bun on Windows/macOS/Linux** - Modify GitHub Actions workflows to install Bun via `oven-sh/setup-bun@v2`; run tests on all platforms; validate cross-platform file path handling in [common-server](../../packages/common-server) and [plugin-core](../../packages/plugin-core)

## Further Considerations

- **Timeline & Risk** - With all blockers resolved, estimate **2-3 weeks** for phased rollout: SQLite/Prisma replacement (week 1), build system & scripts (week 1-2), testing & CI (week 2-3). Risk is LOW for SQLite, MEDIUM for build system changes.
- **Incremental rollout** - Deploy changes in phases: (1) SQLite migration with feature flag, (2) dendron-cli with `#!/usr/bin/env bun`, (3) build system switch, (4) full Bun requirement. Allows early validation.
- **VSCode extension constraint** - [plugin-core](../../packages/plugin-core) must remain Node.js compatible as VSCode extension host doesn't run Bun. Solution: Keep plugin-core using Node.js APIs available in both runtimes, only use Bun features in CLI/server packages.
- **Contributor experience** - Document dual runtime support during transition; provide clear migration guide; ensure `bun install` works for new contributors immediately.

## Blockers Status

| Blocker | Status | Solution |
|---------|--------|----------|
| sqlite3 native module | ✅ **RESOLVED** | Use `bun:sqlite` - built-in, faster |
| Prisma ORM | ✅ **RESOLVED** | Replace with `bun:sqlite` prepared statements - simple wrapper |
| rsync native module | ✅ **RESOLVED** | Replace with Bun native file APIs |
| Lerna build orchestration | ⚠️ **SOLVABLE** | Replace with Bun workspaces + custom scripts |
| Shell scripts (34 files) | ⚠️ **SOLVABLE** | Rewrite in TypeScript with Bun runtime |
| VSCode extension host | ⚠️ **CONSTRAINT** | Keep Node.js compatibility in plugin-core |

## Implementation Priority

**Phase 1 (Week 1): Core Runtime Migration**
- Migrate SQLiteMetadataStore to `bun:sqlite`
- Replace rsync with Bun file operations
- Update dendron-cli shebang to `#!/usr/bin/env bun`
- Add Bun installation to CI

**Phase 2 (Week 2): Build System**
- Replace Lerna with Bun workspaces
- Convert critical shell scripts to TypeScript
- Migrate Jest to `bun test`
- Update buildAll.js for Bun

**Phase 3 (Week 3): Validation & Rollout**
- Cross-platform testing on Windows/macOS/Linux
- Documentation updates
- Contributor migration guide
- Feature flag removal

## Resources

- [Bun SQLite Documentation](https://bun.com/docs/runtime/sqlite)
- [Bun File I/O](https://bun.com/docs/api/file-io)
- [Bun Workspaces](https://bun.com/docs/cli/install#workspaces)
- [Bun Test Runner](https://bun.com/docs/cli/test)
- [Bun GitHub Actions Setup](https://github.com/oven-sh/setup-bun)
- [Bun Spawn (Process Execution)](https://bun.com/docs/api/spawn)

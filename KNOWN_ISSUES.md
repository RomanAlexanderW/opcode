# OpCode Known Issues & Technical Debt

This document tracks known issues and technical debt identified during a comprehensive code review on 2026-01-11.

## Fixed in This Release

- **Silent error swallowing** in `api.ts` - Now throws proper errors
- **Generic error messages** in `ClaudeCodeSession.tsx` - Now shows actual error details
- **Missing Windows build support** - Added CI/CD workflow and bundle targets
- **Framer Motion alpha** - Downgraded to stable version
- **Missing scripts** - Fixed broken `build:executables` references
- **Package manager confusion** - Removed npm lock file, standardized on Bun

---

## Remaining Issues (P1 - High Priority)

### 1. Process Orphaning Risk
**Location:** `src-tauri/src/process/registry.rs`
**Issue:** If Tauri app crashes, child processes may become orphans
**Impact:** Claude Code sessions keep running untracked
**Recommended Fix:** Add process cleanup on startup to scan for and kill orphaned processes

### 2. Database Mutex Contention (Resolved)
**Location:** `src-tauri/src/commands/agents.rs`
**Previous Issue:** Multiple `Mutex<Connection>` guards held simultaneously
**Resolution:** Implemented r2d2 connection pooling with:
- Pool of up to 10 connections with 2 kept idle for fast access
- WAL mode enabled for better concurrent read/write performance
- Each command now gets its own pooled connection, eliminating mutex contention
- Connections automatically returned to pool when dropped

### 3. MCP CLI Parsing Brittleness
**Location:** `src-tauri/src/commands/mcp.rs:393`
**Issue:** Parses text output line-by-line from Claude CLI
**Impact:** Any CLI formatting change breaks integration
**Recommended Fix:** Request JSON output format from Claude CLI

### 4. Broad File System Permissions (Intentional)
**Location:** `src-tauri/tauri.conf.json`
**Scope:** `$HOME/**` (entire home directory)
**Status:** This is intentional and required for OpCode's core functionality.

**Rationale:**
OpCode is a GUI wrapper for Claude Code, which needs to access user projects anywhere in their home directory. The file system scope includes:
- Reading project files for context (source code, configs, documentation)
- Writing generated code and modifications to user projects
- Creating and managing checkpoints/snapshots of project state
- Accessing `.claude/` configuration directories

**Security Considerations:**
- This is a power-user developer tool, not a general consumer application
- Users explicitly choose which directories Claude Code can access per session
- The scope matches what the underlying Claude Code CLI already has access to
- All file operations are logged and auditable through the session history

**Alternative Considered:** Restricting to specific directories was considered but rejected because:
- Developers have projects scattered across their home directory
- Requiring explicit permission for each project directory creates poor UX
- The underlying Claude Code CLI already has this access level

### 5. No Test Coverage
**Location:** Entire codebase
**Issue:** No unit tests or integration tests found
**Impact:** Quality risk, regression bugs
**Recommended Fix:** Add tests for critical paths (ClaudeCodeSession, API layer, process management)

---

## Remaining Issues (P2 - Medium Priority)

### 6. State Management Fragmentation
**Location:** `src/stores/sessionStore.ts`, `src/stores/agentStore.ts`
**Issue:** Zustand stores exist but are mostly unused; state is managed locally in components
**Impact:** Maintenance complexity, inconsistent patterns
**Recommended Fix:** Either consolidate on Zustand or remove unused stores

### 7. Complex Message Filtering
**Location:** `src/components/ClaudeCodeSession.tsx:200-261`
**Issue:** Very complex displayable message filtering logic
**Impact:** Hard to maintain and debug
**Recommended Fix:** Backend should flag messages as "displayable" or add metadata

### 8. FloatingPromptInput Too Large
**Location:** `src/components/FloatingPromptInput.tsx` (1,337 lines)
**Issue:** Component handles too many concerns
**Impact:** Technical debt, hard to maintain
**Recommended Fix:** Split into sub-components (PromptTextarea, ModelSelector, FileMentionPicker, etc.)

### 9. Unbounded Checkpoint Storage (Resolved)
**Location:** `src-tauri/src/checkpoint/`
**Previous Issue:** No automatic cleanup of old checkpoints
**Resolution:** Implemented retention policy in checkpoint manager:
- Configurable maximum checkpoints per session (default: 50)
- Auto-cleanup after each checkpoint creation
- Oldest checkpoints removed when limit exceeded
- Retention settings exposed in UI

### 10. Image Crate Version Pin (Resolved)
**Location:** `src-tauri/Cargo.toml`
**Previous Issue:** `image = "=0.25.1"` was pinned due to concerns about Rust edition 2024 requirement
**Resolution:** The image crate (0.25.x) uses edition 2021, not edition 2024. The exact pin was unnecessary and has been relaxed to `image = "0.25"` to allow semver-compatible updates while staying on the 0.25.x line.

**Note:** When image 0.26 releases, evaluate if it requires edition 2024 before updating.

---

## Architecture Recommendations

### Short-term
1. Add process cleanup on startup
2. Implement error boundaries around all API calls
3. Add basic integration tests for critical paths

### Medium-term
1. Consolidate state management (Zustand vs local state)
2. Refactor large components (FloatingPromptInput, ClaudeCodeSession)

### Long-term
1. Implement proper MCP JSON protocol instead of CLI parsing
2. Add comprehensive test coverage
3. Consider multi-model support beyond Claude

---

## Contributing

When addressing these issues, please:
1. Create a separate branch for each issue
2. Include tests for any new code
3. Update this document when issues are resolved

---

*Last updated: 2026-01-11*
*Review conducted by: Claude Code Expert Panel*

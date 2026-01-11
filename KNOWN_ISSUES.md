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

### 2. Database Mutex Contention
**Location:** `src-tauri/src/commands/agents.rs`
**Issue:** Multiple `Mutex<Connection>` guards held simultaneously
**Impact:** Potential deadlocks or contention under high load
**Recommended Fix:** Add connection pooling or use read-only connections for queries

### 3. MCP CLI Parsing Brittleness
**Location:** `src-tauri/src/commands/mcp.rs:393`
**Issue:** Parses text output line-by-line from Claude CLI
**Impact:** Any CLI formatting change breaks integration
**Recommended Fix:** Request JSON output format from Claude CLI

### 4. Broad File System Permissions
**Location:** `src-tauri/tauri.conf.json`
**Issue:** File system scope is `$HOME/**` (entire home directory)
**Impact:** Security concern - potential for data exfiltration
**Note:** May be necessary for Claude Code integration, but should be documented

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

### 9. Unbounded Checkpoint Storage
**Location:** `src-tauri/src/checkpoint/`
**Issue:** No automatic cleanup of old checkpoints
**Impact:** Disk usage grows unbounded
**Recommended Fix:** Implement retention policy (keep last N checkpoints per session)

### 10. Image Crate Version Pin
**Location:** `src-tauri/Cargo.toml`
**Issue:** `image = "=0.25.1"` pinned to avoid Rust edition 2024 requirement
**Impact:** Can't update to newer versions with potential security fixes
**Recommended Fix:** Plan migration to Rust edition 2024

---

## Architecture Recommendations

### Short-term
1. Add process cleanup on startup
2. Implement error boundaries around all API calls
3. Add basic integration tests for critical paths

### Medium-term
1. Consolidate state management (Zustand vs local state)
2. Refactor large components (FloatingPromptInput, ClaudeCodeSession)
3. Add checkpoint retention policy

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

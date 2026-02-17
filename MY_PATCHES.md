# My Windows Patches for Auto-Claude

Local fixes applied on top of upstream `develop` to make Auto-Claude work on Windows with projects outside the Auto-Claude directory.

Based on upstream commit `25acf282` (develop branch).

## Patches

### 1. Reclassify missing files instead of blocking (`coder.py`)

**File:** `apps/backend/agents/coder.py` - `validate_subtask_files()`

**Problem:** When the planner places new files in `files_to_modify` instead of `files_to_create`, the validator fails and blocks execution, causing infinite retry loops.

**Fix:** Non-existent files in `files_to_modify` are automatically moved to `files_to_create` so the coder can proceed. Only truly invalid paths (outside project boundary) cause failure.

### 2. Allow Node.js commands (`base.py`)

**File:** `apps/backend/project/command_registry/base.py` - `BASE_COMMANDS`

**Problem:** `npm`, `npx`, and `node` are not in the allowed command set, so Node.js projects cannot execute build/run commands.

**Fix:** Added `npm`, `npx`, `node` to `BASE_COMMANDS`.

### 3. Backend path resolution fallback (`subprocess-runner.ts`)

**File:** `apps/frontend/src/main/ipc-handlers/github/utils/subprocess-runner.ts` - `getBackendPath()`

**Problem:** When projects live outside the Auto-Claude directory, the backend path resolver cannot find `apps/backend`.

**Fix:** Added fallback paths that walk up from the project directory to find the Auto-Claude backend as a sibling directory.

**Note:** This fix hardcodes `Auto-claude` / `Auto-Claude` directory names. On a new machine, verify the path matches your directory structure or check if upstream's `getEffectiveSourcePath()` already handles this.

## How to apply on a new machine

```bash
# Clone fork
git clone https://github.com/Halvornaldo/Auto-Claude.git
cd Auto-Claude

# Check upstream for latest version
git remote add upstream https://github.com/AndyMik90/Auto-Claude.git
git fetch upstream

# Option A: Cherry-pick the patches commit onto latest upstream
git checkout upstream/develop
git checkout -b my-setup
git cherry-pick my-windows-patches  # cherry-pick the patches commit

# Option B: Apply from the patch file
git checkout upstream/develop
git checkout -b my-setup
git apply auto-claude-patches.patch

# If apply fails due to code changes, manually review each fix:
# - Check if the issue is already fixed upstream
# - If not, re-apply the logic to the new code
```

## Checking if patches are still needed

Before applying, check upstream:

1. **coder.py** - Search for `validate_subtask_files`. If it still returns `success: False` for missing files, the patch is needed.
2. **base.py** - Search `BASE_COMMANDS` for `npm`. If not present, the patch is needed.
3. **subprocess-runner.ts** - Check `getBackendPath()`. If it still only looks in app-relative and cwd-relative paths, the patch is needed. But check if `getEffectiveSourcePath()` already solves this.

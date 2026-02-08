# Fix for Issue #11724: Python Scripts with Import Statements Fail

**Status:** ✅ Implemented

## Problem

When OpenClaw's exec tool runs commands containing Python code with `import` statements, it mistakenly interprets them as ImageMagick commands. This happens because:

1. Multi-line commands with newlines are passed directly to the shell
2. The shell tries to execute each line as a separate command
3. `import` is also an ImageMagick command

Example error:

```
import-im6.q16: unable to open X server
/bin/bash: line 6: from: command not found
```

## Solution Implemented

Auto-detect multi-line scripts and execute them via temp files:

1. **Detection** (`detectScriptContent`): Check for:
   - Shebang (`#!`)
   - Newlines + Python keywords (`import`, `from`, `def`, `class`)

2. **Temp File Creation** (`createTempScriptCommand`):
   - Write script to temp file with executable permissions
   - Detect interpreter from shebang or Python indicators
   - Return command to execute temp file

3. **Cleanup**: Remove temp file after execution (success or failure)

## Files Modified

- `src/agents/bash-tools.exec.ts` - Added script detection and temp file handling
- `src/agents/bash-tools.exec.script-content.test.ts` - New test file

## Changes Summary

### Added Functions

```typescript
function detectScriptContent(command: string): { isScript: boolean; reason?: string };
function createTempScriptCommand(
  content: string,
  interpreter: string,
): { command: string; tempFile: string };
```

### Modified Logic

- After workdir/env setup, detect if command contains script content
- If detected:
  - Auto-detect interpreter (from shebang or Python keywords)
  - Create temp file with script content
  - Execute temp file instead of raw command
  - Clean up temp file in promise handlers

## Testing

Run tests with:

```bash
pnpm test src/agents/bash-tools.exec.script-content.test.ts
```

## Related

- Issue: https://github.com/openclaw/openclaw/issues/11724

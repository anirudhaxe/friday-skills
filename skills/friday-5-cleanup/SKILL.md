---
name: friday-5-cleanup
description: Step 5 of the Friday workflow — the final step. Remove ALL helper comments added by the Friday workflow across the entire codebase. These are any multiline comments whose first line matches 'FRIDAY-WORKFLOW'. Use only when explicitly told to execute Step 5 of the Friday workflow after all implementations are complete.
---

# Friday Step 5: Cleanup — Remove FRIDAY-WORKFLOW Comments

This is the fifth and final step in the Friday workflow. After all TODOs are implemented (Step 4), strip out every comment block added by the Friday workflow, leaving only the production code behind.

## When to use

- User explicitly says "Friday step 5" or "friday-5"
- Following a Friday workflow where Step 4 is already complete

Do **not** use this skill outside the Friday workflow context.

## Workflow

### 1. Find all FRIDAY-WORKFLOW comments

Search the codebase for all remaining FRIDAY-WORKFLOW markers:

```bash
rg "FRIDAY-WORKFLOW" --include "*.{ts,tsx,js,jsx,go,py,rs,java,kt}" -n
```

There may be comment blocks from:
- **Step 1**: `FRIDAY-DATA-STRUCTURE` comments (placed above data structure definitions)
- **Step 2**: `FRIDAY-DEFINITION` comments (placed above function/component signatures)
- **Step 3**: `FRIDAY-TODO` blocks (placed inside function bodies — these should already be removed by Step 4, but check)
- **Step 4**: Any leftover markers that weren't cleaned up during implementation

### 2. Remove each comment block

For each match, remove the **entire multiline comment block** that starts with `FRIDAY-WORKFLOW`. The block will be a `/* ... */` style comment that includes:

```
/*
 * FRIDAY-WORKFLOW
 * FRIDAY-{TYPE}
 * {description}
 */
```

**Remove the entire block** — not just the FRIDAY-WORKFLOW line. Do not leave empty lines where the comment was (one blank line is fine if it improves readability).

### 3. What NOT to remove

- Only remove comment blocks that contain `FRIDAY-WORKFLOW` as their first content line
- Leave all other comments in the codebase untouched
- Leave all production code untouched
- Do not change any logic, formatting, or actual code

### 4. Verify

After removing all comments:

1. Run `rg "FRIDAY-WORKFLOW"` — should return zero results
2. Run `rg "FRIDAY-DATA-STRUCTURE"` — should return zero results
3. Run `rg "FRIDAY-DEFINITION"` — should return zero results
4. Run `rg "FRIDAY-TODO"` — should return zero results
5. Run any available type checker or linter to confirm code still compiles

If any markers remain, remove them and re-verify.

### 5. Commit consideration

The cleanup step produces a clean diff with only the implementation changes — no scaffolding comments visible. If the user wants to commit, suggest a commit message that describes the actual changes, not the workflow steps.

## After completing

Report: "Cleanup complete. All FRIDAY-WORKFLOW comments removed. {N} comment blocks were cleaned across {M} files."

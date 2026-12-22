---
description: Run the full pipeline for a JIRA issue - test cases, E2E code, test execution, and report
argument-hint: <JIRA_KEY>
---

## Name
test-gen:full-workflow

## Synopsis
```
/test-gen:full-workflow <JIRA_KEY>
```

## Description
Runs the stages in order, each through its subagents:

1. `generate-test` → `test-case-generator`
2. `generate-e2e` → `e2e-repo-setup`, `e2e-validator`, `e2e-code-generator` ×N (parallel), `e2e-quality-checker`
3. `run-tests` → `test-executor`
4. `generate-report` → `test-report-generator`

PR submission is intentionally excluded; run `/test-gen:submit-pr` after reviewing the results.

## Implementation

1. Resolve `PLUGIN_ROOT` and `JIRA_KEY`:
   ```bash
   PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-$(f=$(find ~/.claude/plugins "$PWD/plugins" -path '*/test-gen/.claude-plugin/plugin.json' 2>/dev/null | head -1); [ -n "$f" ] && dirname "$(dirname "$f")")}"
   JIRA_KEY=$(echo "$ARGUMENTS" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
   echo "PLUGIN_ROOT=$PLUGIN_ROOT JIRA_KEY=$JIRA_KEY"
   ```

2. For each stage in order (`generate-test`, `generate-e2e`, `run-tests`, `generate-report`):
   - Read `{PLUGIN_ROOT}/commands/{stage}.md` and execute its Implementation with `$ARGUMENTS={JIRA_KEY}` and `REGENERATE=false`.
   - Print `✅ Stage {stage} completed: <one-line result>`.
   - If the stage fails, stop and skip the remaining stages.
   - If `generate-test` reports that test cases already exist, reuse them and continue.
   - A `run-tests` result with product-bug failures counts as completed; continue to `generate-report`.

3. Write `test_artifacts/{COMPONENT}/{JIRA_KEY}/workflow_execution_report.md` with: the stages and their status, the subagents invoked, the generated files, the errors encountered, and the next step (`/test-gen:submit-pr {JIRA_KEY}`).

## Arguments
- **$1** (required): JIRA issue key

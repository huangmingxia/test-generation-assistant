---
description: Generate a test report from existing test artifacts and execution results
argument-hint: <JIRA_KEY>
---

## Name
test-gen:generate-report

## Synopsis
```
/test-gen:generate-report <JIRA_KEY>
```

## Description
Delegates to the `test-report-generator` subagent, which writes `test_artifacts/{component}/{JIRA_KEY}/test_report.md`.

## Implementation

1. Resolve context:
   ```bash
   PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-$(f=$(find ~/.claude/plugins "$PWD/plugins" -path '*/test-gen/.claude-plugin/plugin.json' 2>/dev/null | head -1); [ -n "$f" ] && dirname "$(dirname "$f")")}"
   JIRA_KEY=$(echo "$ARGUMENTS" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
   ARTIFACT_DIR=$(ls -d test_artifacts/*/"$JIRA_KEY" 2>/dev/null | head -1)
   COMPONENT=$(basename "$(dirname "$ARTIFACT_DIR")")
   echo "PLUGIN_ROOT=$PLUGIN_ROOT JIRA_KEY=$JIRA_KEY COMPONENT=$COMPONENT ARTIFACT_DIR=$ARTIFACT_DIR"
   ```
   If `ARTIFACT_DIR` is empty, stop: no artifacts exist for this key.

2. Use the Task tool:
   - subagent_type: `test-report-generator`
   - prompt: `JIRA_KEY COMPONENT PLUGIN_ROOT ARTIFACT_DIR` with values

3. Relay the report path and any "Not Available" artifacts.

## Arguments
- **$1** (required): JIRA issue key

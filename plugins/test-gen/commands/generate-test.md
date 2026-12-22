---
description: Generate E2E/Manual test cases and coverage matrix from a JIRA issue
argument-hint: <JIRA_KEY>
---

## Name
test-gen:generate-test

## Synopsis
```
/test-gen:generate-test <JIRA_KEY>
```

## Description
Delegates to the `test-case-generator` subagent, which reads the JIRA issue, related PRs, and architecture context, then writes requirements, strategy, coverage matrix, and test case files under `test_artifacts/{component}/{JIRA_KEY}/`.

`REGENERATE` defaults to `false`; `/test-gen:regenerate-test` runs this command with `REGENERATE=true`.

## Implementation

1. Resolve context:
   ```bash
   PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-$(f=$(find ~/.claude/plugins "$PWD/plugins" -path '*/test-gen/.claude-plugin/plugin.json' 2>/dev/null | head -1); [ -n "$f" ] && dirname "$(dirname "$f")")}"
   JIRA_KEY=$(echo "$ARGUMENTS" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
   echo "PLUGIN_ROOT=$PLUGIN_ROOT JIRA_KEY=$JIRA_KEY"
   ```
   Stop if either value is empty.

2. Use the Task tool:
   - subagent_type: `test-case-generator`
   - description: `Generate test cases for {JIRA_KEY}`
   - prompt: `JIRA_KEY={JIRA_KEY} PLUGIN_ROOT={PLUGIN_ROOT} REGENERATE={REGENERATE}`

3. Relay the subagent's result: component, generated files, E2E/Manual counts, and platforms.

## Return Value
- **Success**: files under `test_artifacts/{component}/{JIRA_KEY}/`
- **Failure**: the subagent's error

## Arguments
- **$1** (required): JIRA issue key, e.g. `HIVE-2883`

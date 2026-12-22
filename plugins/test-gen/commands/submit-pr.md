---
description: Open a held pull request to openshift-tests-private with the generated E2E tests
argument-hint: <JIRA_KEY>
---

## Name
test-gen:submit-pr

## Synopsis
```
/test-gen:submit-pr <JIRA_KEY>
```

## Description
Delegates to the `pr-submitter` subagent, which commits the generated tests, pushes branch `ai-e2e-{JIRA_KEY}` to the fork, and opens a PR with `/hold`.

## Implementation

1. Resolve context:
   ```bash
   PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-$(f=$(find ~/.claude/plugins "$PWD/plugins" -path '*/test-gen/.claude-plugin/plugin.json' 2>/dev/null | head -1); [ -n "$f" ] && dirname "$(dirname "$f")")}"
   JIRA_KEY=$(echo "$ARGUMENTS" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
   ARTIFACT_DIR=$(ls -d test_artifacts/*/"$JIRA_KEY" 2>/dev/null | head -1)
   COMPONENT=$(basename "$(dirname "$ARTIFACT_DIR")")
   REPO_DIR="$ARTIFACT_DIR/openshift-tests-private"
   test -d "$REPO_DIR/.git" && echo "PLUGIN_ROOT=$PLUGIN_ROOT JIRA_KEY=$JIRA_KEY COMPONENT=$COMPONENT REPO_DIR=$REPO_DIR" || echo MISSING_REPO
   ```
   If `MISSING_REPO`, stop and tell the user to run `/test-gen:generate-e2e {JIRA_KEY}` first.

2. Use the Task tool:
   - subagent_type: `pr-submitter`
   - prompt: `JIRA_KEY COMPONENT PLUGIN_ROOT ARTIFACT_DIR REPO_DIR` with values

3. Return the PR URL.

## Arguments
- **$1** (required): JIRA issue key

---
description: Run generated E2E tests on the KUBECONFIG cluster, auto-fix E2E issues, and update the coverage matrix
argument-hint: <JIRA_KEY>
---

## Name
test-gen:run-tests

## Synopsis
```
/test-gen:run-tests <JIRA_KEY>
```

## Description
Delegates to the `test-executor` subagent, which builds openshift-tests-private, runs every test whose title contains the JIRA key, classifies failures, and updates the artifacts.

## Implementation

1. Resolve context:
   ```bash
   JIRA_KEY=$(echo "$ARGUMENTS" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
   ARTIFACT_DIR=$(ls -d test_artifacts/*/"$JIRA_KEY" 2>/dev/null | head -1)
   COMPONENT=$(basename "$(dirname "$ARTIFACT_DIR")")
   REPO_DIR="$ARTIFACT_DIR/openshift-tests-private"
   test -d "$REPO_DIR/.git" && echo "JIRA_KEY=$JIRA_KEY COMPONENT=$COMPONENT REPO_DIR=$REPO_DIR" || echo MISSING_REPO
   ```
   If `MISSING_REPO`, stop and tell the user to run `/test-gen:generate-e2e {JIRA_KEY}` first.

2. Use the Task tool:
   - subagent_type: `test-executor`
   - description: `Run E2E tests for {JIRA_KEY}`
   - prompt: `JIRA_KEY COMPONENT ARTIFACT_DIR REPO_DIR RESULTS_DIR={ARTIFACT_DIR}/test_execution_results` with values

3. Relay pass/fail counts, product bugs, and report paths.

## Arguments
- **$1** (required): JIRA issue key

## Prerequisites
- `KUBECONFIG` points to a reachable cluster; `oc` is installed

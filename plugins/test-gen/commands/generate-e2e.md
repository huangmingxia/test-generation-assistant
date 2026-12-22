---
description: Generate Ginkgo E2E test code in openshift-tests-private from existing test cases
argument-hint: <JIRA_KEY>
---

## Name
test-gen:generate-e2e

## Synopsis
```
/test-gen:generate-e2e <JIRA_KEY>
```

## Description
Orchestrates four subagents: `e2e-repo-setup` → `e2e-validator` → `e2e-code-generator` (one instance per platform, run in parallel) → `e2e-quality-checker`.

Orchestration runs in the main session because subagents cannot start other subagents.

`REGENERATE` defaults to `false`; `/test-gen:regenerate-e2e` sets it to `true`, which generates code even when existing tests already cover the scenarios.

## Implementation

1. **Resolve context**
   ```bash
   PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-$(f=$(find ~/.claude/plugins "$PWD/plugins" -path '*/test-gen/.claude-plugin/plugin.json' 2>/dev/null | head -1); [ -n "$f" ] && dirname "$(dirname "$f")")}"
   JIRA_KEY=$(echo "$ARGUMENTS" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1)
   ARTIFACT_DIR=$(ls -d test_artifacts/*/"$JIRA_KEY" 2>/dev/null | head -1)
   COMPONENT=$(basename "$(dirname "$ARTIFACT_DIR")")
   TEST_CASE_FILE=$(ls "$ARTIFACT_DIR"/test_cases/"$JIRA_KEY"_e2e_test_case.md "$ARTIFACT_DIR"/test_cases/"$JIRA_KEY"_test_cases.md 2>/dev/null | head -1)
   REPO_DIR="$ARTIFACT_DIR/openshift-tests-private"
   echo "PLUGIN_ROOT=$PLUGIN_ROOT JIRA_KEY=$JIRA_KEY COMPONENT=$COMPONENT ARTIFACT_DIR=$ARTIFACT_DIR TEST_CASE_FILE=$TEST_CASE_FILE"
   ```
   If `TEST_CASE_FILE` is empty, stop and tell the user to run `/test-gen:generate-test {JIRA_KEY}` first.

2. **Repository setup** — Task tool:
   - subagent_type: `e2e-repo-setup`
   - prompt: `JIRA_KEY ARTIFACT_DIR REPO_DIR` with values

3. **Resolve `TEST_DIR`**
   - If `COMPONENT_TEST_PATHS` (JSON, from the environment or `.env`) has `{COMPONENT}`, use it.
   - Otherwise use `test/extended/cluster_operator/{COMPONENT}`.
   - If that directory does not exist in `REPO_DIR`, list `{REPO_DIR}/test/extended/cluster_operator/` and ask the user which directory to use.

4. **Validation** — Task tool:
   - subagent_type: `e2e-validator`
   - prompt: `JIRA_KEY ARTIFACT_DIR REPO_DIR TEST_DIR TEST_CASE_FILE` with values
   - If `REGENERATE=false` and the validator reports no gaps, stop and report the existing coverage.

5. **Platform detection**
   - Read `TEST_CASE_FILE`, take cases with `Type: E2E`, and collect every platform named in them (AWS, Azure, GCP, vSphere, IBMCloud, Nutanix, BareMetal, …).
   - If `REGENERATE=false`, keep only the platforms with gaps from step 4.
   - Print `Detected platforms: [...]`. If the list is empty, stop and ask the user.

6. **Code generation (parallel)** — in a SINGLE message, issue one Task call per platform:
   - subagent_type: `e2e-code-generator`
   - prompt: `JIRA_KEY COMPONENT PLATFORM PLUGIN_ROOT ARTIFACT_DIR REPO_DIR TEST_DIR TEST_CASE_FILE` with values
   - Then collect the changed files: `git -C {REPO_DIR} diff --name-only`

7. **Quality check** — Task tool:
   - subagent_type: `e2e-quality-checker`
   - prompt: `JIRA_KEY COMPONENT ARTIFACT_DIR REPO_DIR TEST_DIR CHANGED_FILES` with values

8. **Summary** — print the platforms, the files and `g.It()` titles added, the compilation status, and the next step (`/test-gen:run-tests {JIRA_KEY}`).

Stop at the first failing step and report which subagent failed and why.

## Return Value
- **Success**: compiled E2E code on branch `ai-e2e-{JIRA_KEY}` in `{ARTIFACT_DIR}/openshift-tests-private`
- **Failure**: the failing step and its error

## Arguments
- **$1** (required): JIRA issue key

## Prerequisites
- `/test-gen:generate-test` has produced `{JIRA_KEY}_e2e_test_case.md` or `{JIRA_KEY}_test_cases.md`
- `GITHUB_FORK_OWNER` is set and `gh` is authenticated

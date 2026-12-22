---
description: Regenerate E2E test code even if existing tests already cover the scenarios
argument-hint: <JIRA_KEY>
---

## Name
test-gen:regenerate-e2e

## Synopsis
```
/test-gen:regenerate-e2e <JIRA_KEY>
```

## Description
Same as `/test-gen:generate-e2e`, but skips the "already covered" short-circuit and generates for every E2E platform. Use it after test cases change. The test case file is still required.

## Implementation
Resolve `PLUGIN_ROOT` as in `generate-e2e`, read `{PLUGIN_ROOT}/commands/generate-e2e.md`, and execute its Implementation with `REGENERATE=true`.

## Arguments
- **$1** (required): JIRA issue key

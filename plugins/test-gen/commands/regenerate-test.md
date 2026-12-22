---
description: Regenerate test cases for a JIRA issue, overwriting existing artifacts
argument-hint: <JIRA_KEY>
---

## Name
test-gen:regenerate-test

## Synopsis
```
/test-gen:regenerate-test <JIRA_KEY>
```

## Description
Same as `/test-gen:generate-test`, but overwrites existing test case artifacts.

## Implementation
Resolve `PLUGIN_ROOT` as in `generate-test`, read `{PLUGIN_ROOT}/commands/generate-test.md`, and execute its Implementation with `REGENERATE=true`.

## Arguments
- **$1** (required): JIRA issue key

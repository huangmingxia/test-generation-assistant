# Test Generation Assistant

A Claude Code plugin that automates OpenShift QE testing for a JIRA issue. It generates test cases, writes Ginkgo E2E code in openshift-tests-private, runs the tests on a live cluster, produces a report, and opens a held PR.

The pipeline is a set of specialized Claude Code subagents orchestrated by slash commands. See [plugins/test-gen/README.md](plugins/test-gen/README.md) for the architecture.

## Install

```bash
# in Claude Code
/plugin marketplace add huangmingxia/test-generation-assistant
/plugin install test-gen@test-generation-assistant
```

For local development from a clone, run `/plugin marketplace add ./` at the repo root instead.

## Prerequisites

- Claude Code
- `gh` authenticated, and a fork of `openshift/openshift-tests-private`
- `oc`, plus a `KUBECONFIG` for test execution
- A jira-mcp-snowflake token ([guide](https://docs.google.com/document/d/1pg6TkwezhIahppp5k0md0Zx0CC-4f_RWQHaH9cTl1Mo/edit?tab=t.0#heading=h.xyjdx8nsdjql))

The plugin registers the `deepwiki` and `jira-mcp-snowflake` MCP servers; only the token is required:

```bash
export JIRA_SNOWFLAKE_TOKEN=...
cp .env.example .env   # set GITHUB_FORK_OWNER, KUBECONFIG
```

## Usage

```
/test-gen:full-workflow HIVE-2883      # test cases → E2E code → run → report
/test-gen:generate-test HIVE-2883
/test-gen:generate-e2e HIVE-2883
/test-gen:run-tests HIVE-2883
/test-gen:generate-report HIVE-2883
/test-gen:submit-pr HIVE-2883
/test-gen:regenerate-test HIVE-2883    # force regeneration
/test-gen:regenerate-e2e HIVE-2883
```

Artifacts are written to `test_artifacts/{component}/{JIRA_KEY}/` in the current directory:

```text
test_artifacts/hive/HIVE-2883/
├── phases/                      # requirements, strategy, validation, quality check
├── test_cases/                  # {KEY}_e2e_test_case.md / _manual_test_case.md, or _test_cases.md
├── test_coverage_matrix.md      # status updated after execution
├── test_execution_results/      # execution log + comprehensive results
├── openshift-tests-private/     # per-issue clone on branch ai-e2e-{KEY}
├── test_report.md
└── workflow_execution_report.md
```

## Cursor / Gemini

`.cursorrules` and `GEMINI.md` tell those tools to run the same commands and agents sequentially in one session.

# test-gen

OpenShift QE test generation built on Claude Code subagents: JIRA issue → test cases → Ginkgo E2E code in openshift-tests-private → execution on a live cluster → report → held PR.

## Layout

```text
plugins/test-gen/
├── .claude-plugin/plugin.json
├── .mcp.json                    # deepwiki + jira-mcp-snowflake
├── agents/                      # subagents, auto-registered on install
│   ├── test-case-generator.md
│   ├── e2e-repo-setup.md
│   ├── e2e-validator.md
│   ├── e2e-code-generator.md
│   ├── e2e-quality-checker.md
│   ├── test-executor.md
│   ├── test-report-generator.md
│   └── pr-submitter.md
├── commands/                    # /test-gen:* entry points and orchestration
└── references/
    ├── rules/                   # test design rules, PR rules, components/{component}.md
    └── templates/               # test case, coverage matrix, report templates
```

## Commands

| Command | Subagents |
|---|---|
| `/test-gen:generate-test <KEY>` | test-case-generator |
| `/test-gen:generate-e2e <KEY>` | e2e-repo-setup → e2e-validator → e2e-code-generator ×platform (parallel) → e2e-quality-checker |
| `/test-gen:run-tests <KEY>` | test-executor |
| `/test-gen:generate-report <KEY>` | test-report-generator |
| `/test-gen:submit-pr <KEY>` | pr-submitter |
| `/test-gen:full-workflow <KEY>` | generate-test → generate-e2e → run-tests → generate-report |
| `/test-gen:regenerate-test`, `/test-gen:regenerate-e2e` | same as above, force regeneration |

## Design

- **Orchestration lives in commands.** Subagents cannot start other subagents, so commands run in the main session and call each subagent through the Task tool (`subagent_type`). The main session keeps only each subagent's summary; JIRA payloads, PR diffs, build logs, and test logs stay inside the subagent's own context.
- **One responsibility per subagent**, each with its own model and tool set. Read-only or mechanical agents get a restricted `tools` list and a smaller model. Agents that need MCP (JIRA, DeepWiki) inherit all tools.
- **Per-platform parallelism.** `e2e-code-generator` runs once per detected platform in parallel, and each instance edits only its own `{platform}.go`.
- **Artifacts are the contract between stages.** Every stage reads and writes `test_artifacts/{component}/{JIRA_KEY}/` in the current working directory, so each command can run on its own and prerequisites are checked by file presence.
- **Bundled resources.** Rules and templates ship with the plugin and are resolved through `PLUGIN_ROOT` (`${CLAUDE_PLUGIN_ROOT}`, or a lookup under `~/.claude/plugins`), so the plugin works from any directory.

## Environment

| Variable | Used by |
|---|---|
| `JIRA_SNOWFLAKE_TOKEN` | `.mcp.json` jira-mcp-snowflake header |
| `GITHUB_FORK_OWNER` | e2e-repo-setup, pr-submitter |
| `BASE_COMMIT_SHA` (optional) | e2e-repo-setup; defaults to `upstream/main` |
| `COMPONENT_TEST_PATHS` (optional) | generate-e2e; JSON map component → test dir |
| `KUBECONFIG` | test-executor |

Variables are read from the environment first, then from `.env` in the current working directory.

## Component rules

Add `references/rules/components/{component}.md` (e.g. `hive.md`) to define E2E vs Manual classification for a component. When this file exists, test cases are split into `{KEY}_e2e_test_case.md` and `{KEY}_manual_test_case.md`; otherwise everything goes to `{KEY}_test_cases.md`.

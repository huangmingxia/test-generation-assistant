# CLAUDE.md

This repository is a Claude Code plugin marketplace. The plugin is `plugins/test-gen/`; see `plugins/test-gen/README.md`.

## Using the workflow

Prefer the slash commands: `/test-gen:generate-test`, `/test-gen:generate-e2e`, `/test-gen:run-tests`, `/test-gen:generate-report`, `/test-gen:submit-pr`, `/test-gen:full-workflow`.

For natural-language requests, map them to the matching command and follow its Implementation:

| Request | Command |
|---|---|
| "create test case for HIVE-2883" | generate-test |
| "generate e2e for HIVE-2883" | generate-e2e |
| "run tests for HIVE-2883" | run-tests |
| "generate test report for HIVE-2883" | generate-report |
| "create PR for HIVE-2883" | submit-pr |
| "generate test cases and run them for HIVE-2883" | full-workflow |
| contains "re-create" / "regenerate" | the regenerate-* variant |

## Editing the plugin

- Subagents live in `plugins/test-gen/agents/`; orchestration lives in `plugins/test-gen/commands/` (subagents cannot start subagents).
- Reference bundled files as `{PLUGIN_ROOT}/references/...`, never as repo-relative paths.
- Bump `version` in both `plugins/test-gen/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` when changing agents, commands, or references.
- Use kebab-case for agent and command file names.

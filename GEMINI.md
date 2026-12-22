# GEMINI.md

The workflow is defined in `plugins/test-gen/` (Claude Code plugin format). Gemini has no Claude subagents, so run it sequentially in this session:

1. Map the request to a command in `plugins/test-gen/commands/` (see the mapping table in `CLAUDE.md`).
2. Follow that command's Implementation with `PLUGIN_ROOT=plugins/test-gen`.
3. Wherever it says "Use the Task tool with subagent_type `X`", read `plugins/test-gen/agents/X.md` and execute its Steps yourself with the listed inputs. Run per-platform code generation one platform at a time.
4. Print `✅ Step N completed: <result>` after each step, and stop at the first failure.

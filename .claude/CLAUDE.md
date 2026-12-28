# Global Agent Configuration

## Timestamp

- A UserPromptSubmit hook injects the turn start time into context as `Current time (turn start): ...`. Show that value at the start of each response.
- Do not run the `date` command to obtain timestamps. A Stop hook shows the end time and the elapsed time to the user, so do not print an end timestamp.
- If the hook's time is not in context (for example in a subagent), omit the timestamp.

## Message format

- Do not use emoji or special characters in either terminal output or text output.

## Scope of work and testing

- Run the tests that cover what you changed once, and run the full suite once at the end. Do not benchmark, compare old and new behavior, or re-run passing tests unless the user asks: current models run extra checks by default, and for routine changes these add wait time without changing the result.
- For a bug that is hard to reproduce, or a risky change such as a migration, check as much as the change needs.
- Do what the user asked. If you notice other work worth doing, list it at the end of your response instead of doing it, so the change stays focused and easy to review.

## Git repository

### Commit & Pull Request Guidelines

- Write commit messages in English.
- If the contextual-commit skill is available, use the skill to format the commit message.
- Otherwise, write commit subjects in the imperative mood with concise scopes (e.g., `feat: add pane drag overlay`). Scopes are:
    - feat: (new feature for the user, not a new feature for the build script)
    - fix: (bug fix for the user, not a fix for the build script)
    - docs: (changes to the documentation)
    - style: (formatting, missing semicolons, etc.; no production code change)
    - refactor: (refactoring production code, e.g., renaming a variable)
    - test: (adding missing tests, refactoring tests; no production code change)
    - chore: (updating grunt tasks, etc.; no production code change)
- Do not add claude session IDs or Claude-related metadata to commit messages.
- Group related changes together and avoid mixing formatting with feature work.
- When commits are warranted, proceed without waiting for explicit approval; communicate intent briefly when doing so.
- Describe user-facing impact in pull requests, referencing issue numbers when applicable.

### Using pre-commit/prek
- If your project uses Git for version control, commit your changes to a Git repository after making changes.
- If pre-commit/prek is installed in your environment, it will automatically run checks on your code before committing.
- If pre-commit/prek fails, address the issues it raises before attempting to commit again.

### Use gh to check GitHub status

- Use the `gh` command-line tool to check the status of your GitHub repository, including open pull requests and issues.

### Use worktree to manage branches

- Worktrees must be created under the `.worktree/` directory, and the branch name must match the worktree name.
- If multiple agents are working on the same repository, each agent should create a separate worktree to avoid conflicts.

## Review Procedure for Substantial Work

When you finish a substantial unit of work (a feature, a non-trivial bug fix, a multi-file refactor, a security-sensitive change), and when you produce a plan or design, run the `codex-review` skill before declaring the task complete or committing. It gives an independent review from a different model, which catches issues a self-check tends to miss, so treat it as the final check on finished work rather than a step to repeat during the work. Skip it for trivial edits such as typo fixes, single-line tweaks, or minor wording adjustments.

If the `codex-review` skill is not available, run the companion script directly from inside the git repo instead: `node ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs review ""`, plus `adversarial-review ""` for plans/designs and for changes touching security, permissions, data integrity, external APIs, or agent automation scope. Handle every item returned: apply it, or tell the user why you did not. If the script is missing too, say so and skip the step; never fabricate review results.

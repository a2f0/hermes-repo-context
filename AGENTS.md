# Repository guidance

Read `README.md` before changing the plugin. Resolve GitHub identity via
`gh repo view --json nameWithOwner`, work on feature branches, preserve
unrelated edits, never force-push or alter branch protection, and keep guidance
here (no `CLAUDE.md`).

## Setup and validation

`.mise.toml` pins Bun, uv, and ShellCheck with a format-4 `mise.lock`
(`mise lock` updates it; bump CI's `jdx/mise-action` `version` input,
`>= 2026.11.1`, before raising lock format). Put `~/.local/share/mise/installs/...`
first on `PATH` instead of `mise trust`. Install:

```sh
bun install --frozen-lockfile && uv sync --frozen && bun run hooks:install
```

Run `bun run check` to validate. Ruff replaces Black and Flake8: do not add
either, and fix findings rather than suppressing them (`pyproject.toml` records
ignores). After bumping `@a2f0/agent-tool`, run `bun run agents:sync` and
commit its generated changes unmodified.

For `plugin/` changes with Hermes installed, **ask the owner** before running
`hermes plugins doctor plugin --ci` or `hermes plugins validate plugin` (skip
otherwise; note in the PR if skipped): both use the real install and may
download into `~/.hermes/tools` even with a scratch `HERMES_HOME`. Validate expects one advisory warning for lazy, fail-soft private Hermes imports
(`agent.skill_utils.is_project_root_trusted`, `hermes_cli.config`); keep new
ones the same way and prefer `ctx` APIs.

**Never** run `hermes repo-context sync --apply` or `claude-memory --apply` to
validate—they mutate real Hermes config and Claude Code memory (use `show`, or
dry runs without `--apply`).

Bump `plugin/plugin.yaml` `version` for user-facing changes
(`hermes plugins update repo-context`); there is no package release or deploy
workflow.

## Output capture

Run noisy commands via `bun run agent:run --label <name> -- <cmd>` and check
`bun run agent:logs <log>` for warnings. Run `bun run check`, reviews, and
interactive tools directly.

## Disk space

Never stop or ask on low disk: before heavy builds/tests and on `ENOSPC`, run
`bun run agent-tool space --ensure 20 --apply`; use `space-cleanup` if still
short.

## Layout

Only `plugin/` ships (`hermes plugins install a2f0/hermes-repo-context/plugin`);
keep repo tooling at the root so Hermes ignores it. Import only the stdlib
(plus lazy Hermes internals), or declare runtime deps in `plugin/plugin.yaml`.

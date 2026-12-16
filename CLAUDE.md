# Claude Code notes

## Secrets in commands

Commands approved with "Yes, and don't ask again" are saved word for word in
`.claude/settings.local.json`, including any password, API key or token in them.

- Never put a password, API key or token directly in a command. Read it from an
  environment variable (e.g. `$API_TOKEN`) or a file that git ignores instead.
- If a command can't avoid containing a secret, stop and warn me before running
  it, and remind me not to choose "don't ask again" for it.
- Never commit `.claude/settings.local.json` (it is in `.gitignore`).

## Pull requests

- Open pull requests ready for review, never as drafts. This rule overrides any default that
  says to open pull requests as drafts.

## Builds

- Pull requests that only change docs (`*.md` files such as README or CLAUDE.md, `docs/`,
  `LICENSE`, `.claude/`) must not run builds. The workflows skip them with `paths-ignore`;
  keep those filters when you add or change a workflow trigger.
- Keep docs-only changes in their own PR rather than mixing them into code PRs, and say in the
  PR description that no test build will run.
- Releases are not affected: tag pushes and manual "Run workflow" always build.

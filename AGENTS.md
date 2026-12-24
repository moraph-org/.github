# .github: rules for agents

Read these before you change anything in this repository. Claude Code and Codex both follow them.

## What this repository is

The public profile and GitHub defaults of the moraph-org organization. GitHub shows `profile/README.md` on
https://github.com/moraph-org to everyone, and uses the files under `.github/` and `SECURITY.md` in every
moraph-org repository that has none of its own. Members also see a members-only profile from
[moraph-org/.github-private](https://github.com/moraph-org/.github-private).

## Rules

- **Everything here is public.** Never add private board links, members-only content (that belongs in
  moraph-org/.github-private), secrets or anyone's personal data.
- **Keep the repository public.** GitHub uses the profile and the defaults only from a public `.github`
  repository. Never change its visibility.
- **A default reaches every repository.** An issue template, the pull request template or `SECURITY.md` changed here
  applies at once to every moraph-org repository without its own. Keep them general.
- **Nothing to build or test.** The repository holds Markdown and issue-form YAML only. There are no packages,
  scripts or checks.
- **Write in plain English.** Follow the `github-markdown-style` skill. When you add, move or remove a file, update
  the repository structure block in `README.md`.

## Checking a change

A change takes effect as soon as it reaches `main`. After it merges, open https://github.com/moraph-org signed out
and check that the profile shows the change, shows nothing members-only and that its links work. For a template,
open the new-issue page of a repository without its own templates and check the chooser.

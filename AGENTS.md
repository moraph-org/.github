# .github: rules for agents

Read these before you change anything in this repository. Claude Code and Codex both follow them.

## What this repository is

The public profile and GitHub defaults of the moraph-org organization. GitHub shows `profile/README.md` on
https://github.com/moraph-org to everyone, and uses the files under `.github/` and `SECURITY.md` in every
moraph-org repository that has none of its own. Members also see a members-only profile from
`moraph-org/.github-private`.

## Rules

- **Everything here is public.** Never add private board links, members-only content (that belongs in
  moraph-org/.github-private), secrets or anyone's personal data.
- **Keep the repository public.** GitHub uses the profile and the defaults only from a public `.github`
  repository. Never change its visibility.
- **A default reaches every repository.** An issue template, the pull request template or `SECURITY.md` changed here
  applies at once to every moraph-org repository without its own. Keep them general.
- **Nothing to build; one check.** The repository holds Markdown and YAML only, with no packages or scripts.
  `.github/workflows/check.yml` runs on every pull request and every Monday. It fails on a broken link (links in hidden
  comments count too), an issue form GitHub would reject, a Markdown template with no name or about, a template type
  that is not one of the organization's issue types, a template label this repository does not have, or an Initiative
  quarter that has ended. When a Monday or manual run fails, it opens an issue labelled `broken-links`, or comments on
  the open one. It applies to this repository only, not to the organization.
- **Link only to public pages.** A link to a private repository is a 404 for the public and fails the check. Write its
  name as code instead.
- **Write in plain English.** Follow the `github-markdown-style` skill. When you add, move or remove a file, update
  the repository structure block in `README.md`.

## Checking a change

Before it merges, the **Links** and **Issue forms** checks on the pull request must pass.

A change takes effect as soon as it reaches `main`. After it merges, open https://github.com/moraph-org signed out
and check that the profile shows the change, shows nothing members-only and that its links work. For a template,
open the new-issue page of a repository without its own templates and check the chooser.

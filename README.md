# Moraph for Good — organization profile and GitHub defaults

Organization profile for Moraph for Good, with default issue templates and pull request template for every [moraph-org](https://github.com/moraph-org) repository without its own.

## Overview

The special `.github` repository of the [moraph-org](https://github.com/moraph-org) organization. GitHub reads it in two ways:

- `profile/README.md` is shown on the organization's page at https://github.com/moraph-org. Edit it to change that page.
- Files under `.github/` and `SECURITY.md` are the **defaults** for every repository in the organization that has no files of its own: issue templates, the pull request template and the security policy.

## Features

- Organization profile (`profile/README.md`).
- Default issue templates, each setting an organization issue type (Initiative > Epic > Feature / Task / Bug):
  - **Bug** (type Bug), **Work item** and **Decision needed** (type Task): Markdown templates.
  - **Feature request** (type Feature), **Epic** and **Initiative**: issue forms (YAML).
- Issue chooser links (`config.yml`): Report a security weakness privately (https://trust.moraph.com/vulnerability-reporting), listed first; Moraph website (https://www.moraph.com); Moraph for Good (moraph.org) (https://moraph.org). Blank issues are allowed.
- Default pull request template (`.github/pull_request_template.md`).
- Organization security policy (`SECURITY.md`), the default for every repository without its own.

## Tech stack

Markdown, Markdown issue templates and GitHub issue-form YAML. No build or runtime. One GitHub Actions workflow checks the links and the issue forms on every pull request and every Monday, and opens an issue labelled `broken-links` when a Monday run fails. Dependabot keeps the actions it uses up to date.

## Repository structure

```
profile/README.md                           the organization profile shown on github.com/moraph-org
.github/ISSUE_TEMPLATE/bug.md               Bug template (type Bug)
.github/ISSUE_TEMPLATE/config.yml           issue chooser: blank issues allowed; contact links
.github/ISSUE_TEMPLATE/decision-needed.md   Decision needed template (type Task)
.github/ISSUE_TEMPLATE/epic.yml             Epic form (type Epic)
.github/ISSUE_TEMPLATE/feature.yml          Feature request form (type Feature)
.github/ISSUE_TEMPLATE/initiative.yml       Initiative form (type Initiative)
.github/ISSUE_TEMPLATE/work-item.md         Work item template (type Task)
.github/workflows/check.yml                 link and issue-template check (this repository only, not a default)
.github/dependabot.yml                      weekly updates of the actions check.yml pins (this repository only)
.github/pull_request_template.md            default pull request template
AGENTS.md                                   rules for agents that change this repository
README.md                                   this file
SECURITY.md                                 organization security policy (the default for every repository)
```

## Getting started

Prerequisites: write access to `moraph-org/.github` and the GitHub CLI (`gh`) or a browser.

```sh
gh repo clone moraph-org/.github
cd .github
# edit profile/README.md or a file under .github/, then open a pull request
```

There is nothing to install or build. No environment variables or secrets.

## Deployment

Changes take effect as soon as they reach `main`: the profile on https://github.com/moraph-org updates at once, and the default templates apply to every repository without its own. This repository must stay **public** for GitHub to use it and show the profile. A repository with its own `.github/ISSUE_TEMPLATE/` folder or pull request template uses those instead.

## Related repositories

- [All moraph-org repositories](https://github.com/orgs/moraph-org/repositories) (the profile describes them).
- `moraph-org/.github-private` (private): the members-only organization profile.

## Security

Please do not report a vulnerability in a public issue. Report it privately:

- Email **hello@moraph.org**, or follow [trust.moraph.com/vulnerability-reporting](https://trust.moraph.com/vulnerability-reporting). Both are the contacts published in [moraph.org/.well-known/security.txt](https://moraph.org/.well-known/security.txt).
- Or, on GitHub, [report a vulnerability privately](https://github.com/moraph-org/.github/security/advisories/new) from the Security tab of this repository. Only you and Moraph's maintainers see the report.

The full policy is [SECURITY.md](SECURITY.md).

## License / ownership

Proprietary — © Moraph LLC. All rights reserved. Moraph for Good is a program of Moraph LLC.

<!-- factory:current-work -->

## Current work

What Moraph Factory's agents are working on in this repository, refreshed automatically (2026-12-25). Each issue holds the detail.

Nothing is in progress right now.

<!-- /factory:current-work -->

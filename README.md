# b1labs/.github

Organisation-wide defaults for the b1labs repositories: the pull request
template and the issue templates. GitHub uses them in every b1labs
repository that has no templates of its own.

## What lives here

| Path | What |
|------|------|
| `.github/pull_request_template.md` | PR body: summary, verification, quality self-check |
| `.github/ISSUE_TEMPLATE/*.yml` | Issue forms: epic, feature, bug, research |

The rules behind them are in the hub (`docs/agents/workflow/` and
`docs/agents/quality/`). Change the rules there first, then these files.

## Branches

GitHub serves these files **from `main` only**. Changes land on `dev` through
a PR and reach the repositories when the owner releases `dev` to `main`.
Until then the templates in use are the ones on `main`.

## Privacy

This repository is public. It holds templates only: no names, email
addresses, usernames, company names, host names or other private data.

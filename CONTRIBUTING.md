# Contributing to Zimple Metrics

Thanks for helping out. This file applies to every repository in the organization unless a repository has its own `CONTRIBUTING.md`.

## Branches and releases

- `staging` is the default branch. Work lands there first and is tested on staging.
- `production` only receives changes through a pull request from `staging`. Direct pushes are blocked.
- A release is created from a commit that reached `production`.

## Pull requests

- Keep a pull request focused on one change.
- Fill in the pull request template and link the related issue.
- At least one maintainer review is required before merging.
- Update the documentation in the `docs` repository when behavior, architecture or the API changes.

## Privacy rules

Zimple Metrics is a privacy-first product. A change must never store IP addresses, write them to logs, add cookies, fingerprint visitors or send visitor data to third parties. If a change touches this area, say so in the pull request.

## Security

Never commit secrets, keys or real customer data. Report vulnerabilities as described in `SECURITY.md`, not in a public issue.

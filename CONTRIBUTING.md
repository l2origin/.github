# Contributing

These rules apply to every repository in the organization that does not have its own `CONTRIBUTING.md`.

## Workflow

1. Create a branch from `main`, named `<type>/<short-description>`, such as `feat/account-recovery`.
2. Open a pull request against `main`. Use a draft while the work is in progress.
3. Merge with **squash** once CI passes. The pull request title becomes the commit message on `main`.

Nobody pushes directly to `main`.

## Pull request titles

Titles follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `<type>(<optional scope>): <description>`.

| Type | Use it for |
| --- | --- |
| `feat` | New behavior |
| `fix` | A bug fix |
| `refactor` | A code change with no change in behavior |
| `perf` | A performance improvement |
| `docs` | Documentation only |
| `test` | Tests only |
| `ci` | Workflows and automation |
| `chore` | Dependencies, tooling and everything else |

Add `!` before the colon when the change breaks something that depends on it, such as an API contract: `feat(accounts)!: require email verification`.

## Secrets

Never commit credentials, keys, tokens or real player data, not even in a private repository. If it happens, rotate the secret first and clean the history afterwards: once pushed, treat it as leaked.

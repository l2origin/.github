# .github

Organization profile and shared defaults for every repository in `l2origin`.

> [!WARNING]
> This repository is **public**, including its history. Never commit credentials, internal hostnames or details about private repositories here.

## What lives here

| Path | What it does | How other repositories get it |
| --- | --- | --- |
| `profile/README.md` | Text shown on the organization's public page | Not applicable |
| `CONTRIBUTING.md`, `SECURITY.md` | Contribution rules and security policy | Inherited automatically |
| `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md` | Issue forms and pull request template | Inherited automatically |
| `.github/workflows/node-ci.yml`, `go-ci.yml` | Reusable CI workflows | Called with `uses:` from a workflow in each repository |
| `.github/workflows/lint.yml` | Checks the workflows in this repository | Runs only here |
| `.github/dependabot.yml` | Updates the actions pinned in this repository | Not inherited: each repository needs its own |
| `workflow-templates/` | Starter workflows that call the reusable ones | Offered under **Actions → New workflow** |

A repository overrides an inherited file by having its own version. For issue forms it is all or nothing: a repository with its own `.github/ISSUE_TEMPLATE/` inherits none of the ones here.

## Adding CI to a repository

Open **Actions → New workflow** in the repository and pick "Node CI" or "Go CI", or copy the file from `workflow-templates/` to `.github/workflows/ci.yml` and replace `$default-branch` with `main`.

| Workflow | Needs | Runs | Inputs |
| --- | --- | --- | --- |
| `node-ci.yml` | `package-lock.json` | `npm ci`, then the `lint`, `typecheck`, `test` and `build` scripts that exist | `node-version` (default `26`) |
| `go-ci.yml` | `go.mod` | `gofmt`, `go mod tidy -diff`, `golangci-lint`, `go test -race`, `go build` | `runs-on` (default `ubuntu-latest`) |

Callers use `@main`, so a change merged here reaches every repository on its next run.

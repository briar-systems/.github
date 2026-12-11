# Contributing

Thanks for your interest in contributing to a Briar Systems project.

## Workflow
- Open or find an issue first. Substantial work should be tracked by an issue before a pull request.
- Branch from `main` using `feat/<n>` or `fix/<n>`. `main` is the only long-lived branch.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org), in the form under [Commits](#commits).
- Open a draft pull request early, link it to its issue with `Closes #<n>`, and mark it ready when the work is complete.
- Pull requests squash merge into `main`, so the pull request title is the conventional commit.
- A dependency pin names a release version, or a commit on the dependency's `main` when no release carries the change yet. Never a branch, and never a commit that lives only on a feature branch.

## Commits
Commits are small, self-contained, and conventional. The issue number is the scope, and nothing else is:

```
fix(#1234): brief description

Longer explanation if needed.
```

The types are `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `ci`, and `perf`. A breaking change marks the type with `!` before the colon:

```
feat(#139)!: brief description
```

A change with no issue uses a type without a scope, and a release commit is `chore(release): <version>`:

```
chore: update dependencies
chore(release): 1.2.0
```

## Issues
Every issue has an issue type, and the type is the conventional commit type its pull request will land as:

| Type | Lands as | For |
|---|---|---|
| `Fix` | `fix` | a defect, crash, or behaviour contradicting the specification |
| `Feature` | `feat` | a new capability or behaviour |
| `Chore` | `chore` (or `ci`, `refactor`) | upkeep, dependency moves, refactoring, tooling, CI |
| `Docs` | `docs` | documentation only |
| `Perf` | `perf` | speed, size, or memory work, including a performance defect |
| `Test` | `test` | tests and test harnesses |
| `Epic` | none | an umbrella tracking native sub-issues |
| `RFC` | none | a design discussion that decides before code |

Where an issue could be read two ways, pick the type its pull request would carry. The issue forms set the type. `gh issue create` cannot set one, so set it afterwards with the issue's node id and the type's id (from `gh api graphql -f query='{organization(login:"briar-systems"){issueTypes(first:20){nodes{id name}}}}'`):

```
gh api graphql -f query='mutation{updateIssueIssueType(input:{issueId:"<issue node id>",issueTypeId:"<type id>"}){clientMutationId}}'
```

Labels carry what the type does not:
- SemVer magnitude: `patch`, `minor`, `major`
- State: `blocked`, `parked`
- `security` for a security-relevant issue, and `removal` for work that takes something out

Every issue also sets the organization's two issue fields in the sidebar, judged from what the issue says and its latest comments. The fields are visible to organization members only, so a maintainer sets them when an outside contributor cannot:
- Priority
  - `Urgent`: wrong output or crashes users hit now, a broken release or broken CI on `main`, or a security hole.
  - `High`: blocks other work (the issues a `blocked` issue waits on, or items in an active epic's current release), or work in hedge or laurel.
  - `Medium`: ordinary backlog the project wants done.
  - `Low`: nice to have or speculative.
- Effort
  - `Low`: one small pull request in one module, roughly hours.
  - `Medium`: a real pull request touching several files or a subsystem, possibly a release chain.
  - `High`: several pull requests, cross-repository work, design work, or an epic. An epic's effort is its whole remaining scope.

`parked` does not decide priority. A parked issue is judged on its merits like any other. The start and target date fields are not used.

## Status
There are no milestones. Work in flight is an open draft pull request. `parked` marks an issue deliberately set aside until something changes, with the condition for picking it back up in a comment. Every other open issue is backlog. `blocked` is a label for a state, and SemVer comes from the magnitude labels.

## Versioning
Repositories strictly follow [semantic versioning](https://semver.org/) (`vMAJOR.MINOR.PATCH`):
- `MAJOR`: breaking changes requiring consumer or API updates
- `MINOR`: backward-compatible new features, capabilities, or performance enhancements
- `PATCH`: backward-compatible fixes, documentation, and internal maintenance

SemVer magnitude is tracked directly on issues and pull requests via conventional commit scopes and issue tags, and a release is a `chore(release): <version>` pull request into `main` whose merge commit is tagged `v<version>`. CD refuses a tag that is not on `main`.

## Before you push
- Keep changes small and self-contained.
- Make sure the build and the tests pass.

Project-specific guidance lives in each repository.

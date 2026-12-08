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
Issues follow an orthogonal, faceted tagging system across five sets:
- SemVer magnitude: `patch`, `minor`, `major`
- Kind of work: `feature`, `fix`, `removal`, `chore`, `performance`
- Where (domain or location): `testing`, `tooling`, `doc` (omitted for core code)
- Severity and state: `critical`, `blocked`, `security`
- Discussion: `discussion` (design proposals, RFCs, and open debates)

Tags mix and match across sets (for example, `patch`, `fix`, `tooling`). When filing an issue, select the applicable tags in the sidebar.

## Status
There are no milestones. Work in flight is an open draft pull request. `parked` marks an issue deliberately set aside until something changes, with the condition for picking it back up in a comment. Every other open issue is backlog. `blocked` is a label for a state, and SemVer comes from labels.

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

# Contributing

## Read first

- [context/authoring.md](./context/authoring.md): adding or changing a convention, for what the canon admits and how a
  rule is written

## Delivery

- **Landing**: pull request, with bypass. Maintainers push to `master` directly, since few people write here and the
  checks run locally in seconds; everyone else opens a pull request.
- **History**: linear and rebased, so each commit is one complete change to the conventions. GitHub does not protect
  `master`.
- **Required checks**: none enforced by GitHub. The `Markdown` job runs on every push and pull request; a maintainer
  runs the same two commands before pushing.

## Commit messages

Conventional Commits with the scope `winter-canon`, or the convention changed, such as `principles`. The type is usually
`docs`; `feat` adds or widens a rule.

## Checks

A change passes the verification methods in [context/verification/matrix.md](./context/verification/matrix.md) before it
lands. Those methods follow winter-canon's
[verifiability matrix](https://github.com/c5xlabs/winter-canon/blob/master/verifiability-matrix.md) convention, which
governs how a repository declares them.

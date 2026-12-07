# Contributing

## Release process
Releases are automated with [release-please](https://github.com/googleapis/release-please) and driven by
[Conventional Commits](https://www.conventionalcommits.org/). Since PRs are squash-merged, the PR title is the commit message:

- `fix:` creates a patch release, `feat:` a minor one, and `feat!:` / `fix!:` a major one.
- Other types (`chore:`, `docs:`, `test:`, ...) do not trigger a release.

After a PR is merged to `master`, a release PR is open (version bump + changelog). Each `master` commit will also cause a `beta` release of this version to be published to NPM. After testing this beta release, maintainers can merge the release PR. This will create a GitHub release and tag, and publish the `latest` version to NPM.

If you want to skip the release process, add `[skip ci]` to the commit message.

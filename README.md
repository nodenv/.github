# nodenv

## Reusable Workflows

This repository houses [reusable workflows][] for the [nodenv organization][].
Unfortunately, GitHub doesn't allow them to live in any other directory, so the
reusable workflows are all in the same location as the workflows _for this
repository. To distinguish them, the workflows for this repository are
prefixed with `.github_` (and they mostly call the reusable workflows
themselves).

We can see which downstream repositories use these reusable workflows in the [dependency graph][].

It also contains [starter workflows][] (templates) that generate the
workflows that _call_ these reusable workflows.

## Release workflow

Releasing happens in two phases, each its own reusable workflow:

1. **[release.yml][]** creates the GitHub release.
   - `workflow_dispatch`: bumps the version with `npm version` (a bump keyword
     or an explicit version) and pushes only the tag.
   - tag push (`v*`): creates the GitHub release, unless it already exists.
2. **[publish.yml][]** publishes the release (on `release: published`). The
   starter workflow runs the test suite on the tagged commit first. Then
   `publish.yml` checks that the tag matches the `package.json` version and
   publishes to each target, skipping any that are already done:
   - **git**: fast-forwards the default branch to the tag
   - **npm**: `npm publish` via [trusted publishing][]
   - **homebrew**: bumps the formula

So a release can start from any of:

- `npm version major|minor|patch|…` locally. Its `postversion` script pushes
  only the tag.
- the Release workflow's **Run workflow** button.
- a release created in the GitHub UI or with `gh release create`, on a commit
  whose `package.json` already has the new version. The tag push that follows
  is a no-op.

The default branch is never pushed directly, so a ruleset requiring status
checks needs no bypass.

Each repository needs:

- the `release.yml` and `publish.yml` [starter workflows][]. Keep the
  `publish.yml` test job named `test`: its checks then have the names the
  default branch's ruleset requires, so the fast-forward is accepted.
- `"postversion": "git push origin \"v$npm_package_version\""` in
  `package.json`
- the `BOT_TOKEN` secret (tag pushes and releases made with `GITHUB_TOKEN`
  don't trigger workflows)
- npm trusted publishing for the package, trusting `publish.yml`:
  `npm trust github @nodenv/<pkg> --repo nodenv/<repo> --file publish.yml --allow-publish`

## Versioning

The reusable workflows attempt to adhere to [SemVer][]
with the release tags. For convenience, each tagged release will also
advance the corresponding "major version" branch. e.g. Tagging a release
like `v2.5.0` will fast-forward the `v2` branch to the latest 2.x tag.
This way consumers of these reusable workflows may "soft-pin" to a major
version and automatically get minor and patch updates.

## Releasing

1. [Draft a new release](../../releases/new)
2. Decide on next tag based on SemVer
3. Generate release notes (button)
4. Publish

Once the tag is created by the release, it will kick off the [release.yml][]
workflow which will bump the vN ref for downstream users to pin to.

[semver]: https://semver.org
[nodenv organization]: https://github.com/nodenv
[reusable workflows]: https://docs.github.com/en/actions/using-workflows/reusing-workflows
[starter workflows]: https://docs.github.com/en/actions/using-workflows/creating-starter-workflows-for-your-organization
[release.yml]: .github/workflows/release.yml
[publish.yml]: .github/workflows/publish.yml
[dependency graph]: https://github.com/nodenv/.github/network/dependents
[trusted publishing]: https://docs.npmjs.com/trusted-publishers

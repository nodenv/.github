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

The reusable [release.yml][] publishes a GitHub release, an npm package (via
[trusted publishing][]), and a Homebrew formula bump. Every release funnels
through two events:

- **tag push** (`v*`): checks the tag matches `package.json`, waits for the
  status checks the default branch's rulesets require (on the tagged commit),
  fast-forwards the default branch to the tag, and creates the GitHub release.
  If the release already exists, it does nothing.
- **release published**: checks the tag matches `package.json`, then
  publishes to npm and bumps the Homebrew formula (each skipped if already
  done).

So a release can start from any of:

- `npm version major|minor|patch|…` locally. Its `postversion` script pushes
  only the tag.
- the Release workflow's **Run workflow** button, with a bump keyword or an
  explicit version. A bot commits the bump and pushes the tag.
- a release created in the GitHub UI or with `gh release create`, on a commit
  whose `package.json` already has the new version. The tag push that follows
  is a no-op.

In none of these is the default branch pushed directly: it is
fast-forwarded once the tagged commit's required checks pass, so a ruleset
requiring status checks needs no bypass.

Each repository needs:

- the [starter workflow][starter workflows] `release.yml` (it must trigger on
  `push: tags`, `release: published`, and `workflow_dispatch` from that one
  file, since npm trusts a single workflow file)
- a Test workflow that runs on tag pushes (the starter `test.yml` does)
- `"postversion": "git push origin \"v$npm_package_version\""` in
  `package.json`
- the `BOT_TOKEN` secret (tag pushes and releases made with `GITHUB_TOKEN`
  don't trigger workflows)
- npm trusted publishing for the package:
  `npm trust github @nodenv/<pkg> --repo nodenv/<repo> --file release.yml --allow-publish`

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
[dependency graph]: https://github.com/nodenv/.github/network/dependents
[trusted publishing]: https://docs.npmjs.com/trusted-publishers

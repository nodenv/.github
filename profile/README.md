# nodenv

Manage your app's Node.js environment: a Node.js version manager for macOS and Linux, in the spirit of [rbenv](https://github.com/rbenv/rbenv).

- **Per-project versions.** A `.node-version` file selects the Node.js version for each project, and nodenv follows along as you move between them.
- **Unobtrusive.** nodenv works through lightweight shims on your `PATH`; it doesn't override `cd` or hook into your prompt.
- **Pluggable.** Nearly everything is customizable with plugins written in Bash.

```sh
brew install nodenv      # includes node-build
nodenv init              # sets up your shell; then open a new terminal
nodenv install 24.24.0
nodenv local 24.24.0     # writes .node-version
```

## Core

- [**nodenv**](https://github.com/nodenv/nodenv): the version manager
- [**node-build**](https://github.com/nodenv/node-build): installs Node.js versions (`nodenv install`)

## Plugins

**Choosing a version**
[nodenv-nvmrc](https://github.com/nodenv/nodenv-nvmrc) (`.nvmrc`) ·
[nodenv-package-json-engine](https://github.com/nodenv/nodenv-package-json-engine) (`package.json` `engines.node`) ·
[nodenv-aliases](https://github.com/nodenv/nodenv-aliases)

**Installing versions**
[node-build-update-defs](https://github.com/nodenv/node-build-update-defs) (new releases before node-build ships them) ·
[node-build-prerelease](https://github.com/nodenv/node-build-prerelease) (release candidates and nightlies) ·
[nodenv-default-packages](https://github.com/nodenv/nodenv-default-packages) ·
[nodenv-npm-migrate](https://github.com/nodenv/nodenv-npm-migrate)

**Everyday use**
[nodenv-update](https://github.com/nodenv/nodenv-update) ·
[nodenv-each](https://github.com/nodenv/nodenv-each) ·
[nodenv-vars](https://github.com/nodenv/nodenv-vars) ·
[nodenv-env](https://github.com/nodenv/nodenv-env) ·
[nodenv-man](https://github.com/nodenv/nodenv-man)

**Integrations**
[jetbrains-npm](https://github.com/nodenv/jetbrains-npm) (IntelliJ/WebStorm) ·
[actions](https://github.com/nodenv/actions) (GitHub Actions) ·
[nodenv-installer](https://github.com/nodenv/nodenv-installer) (installer and `nodenv-doctor`)

Most plugins can be installed with Homebrew (`brew install nodenv/nodenv/<plugin>`), with npm (`npm install -g @nodenv/<plugin>`), or by cloning into `$(nodenv root)/plugins`.

## Contributing

Issues and pull requests are welcome in each project.
See the [contributing guide](https://github.com/nodenv/.github/blob/main/docs/CONTRIBUTING.md),
[security policy](https://github.com/nodenv/.github/blob/main/docs/SECURITY.md) and
[code of conduct](https://github.com/nodenv/.github/blob/main/docs/CODE_OF_CONDUCT.md).

# Contributing to tree-sitter-aspx

A tree-sitter grammar for ASP.NET Web Forms markup, with Rust, Node, Python, and Go bindings.

## Before you start

1. Branch from **`dev`**. `main` is the production branch, updated by release pull requests.
2. Read [ARCHITECTURE.md](ARCHITECTURE.md) for how the grammar, scanner, queries, and bindings fit together.
3. Use Node.js 26 (see `.nvmrc`) and Rust 1.90 or newer for the test suite. The published crate only needs 1.85, but the `tree-sitter` dev-dependency needs 1.90. Go 1.26 or newer (with cgo) and Python 3.11 or newer are needed only when you touch the Go or Python binding or the parser.

## Local setup

The exact CLI version is declared in `package.json` and resolved by `package-lock.json`, and CI uses the same lockfile. When changing the CLI dependency, update its `allowScripts` entry before installing, then regenerate the lockfile.

```sh
npm ci --ignore-scripts
npm rebuild tree-sitter-cli
npx --no-install tree-sitter generate
cargo build
```

`npm ci --ignore-scripts` skips the package's own `node-gyp-build` install script, which needs a C toolchain that grammar and lint work does not.

The generated parser (`src/parser.c`, `src/grammar.json`, and `src/node-types.json`) is committed. Regenerate and commit the diff after any `grammar.js` change. A failed generation leaves the prior parser in place, so confirm that generation succeeded before trusting a subsequent test run.

## Validation before a pull request

```sh
CC=gcc CXX=g++ npx --no-install tree-sitter test
node tools/node-kinds.mjs --check
node tools/fixture-check.mjs
node tools/fixture-leak-grep.mjs
node --test tools/*.test.mjs
npm run lint
npm run format:check
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace
npm test
go test ./bindings/go
```

For the Python binding, in a virtual environment:

```sh
pip install . pytest "tree-sitter~=0.25"
pytest bindings/python/tests
```

- `test/corpus/` holds per-construct tree assertions. `test/highlight/` holds pages whose `<%-- ^ capture --%>` comments assert `queries/highlights.scm` captures, which `tree-sitter test` also runs. `test/fixtures/` holds larger synthetic pages checked for `ERROR`, `MISSING`, and zero-width nodes. The injection query is tested from the Rust binding (`cargo test`).
- `node tools/corpus-check.mjs <directory>` decodes UTF-8 BOM and UTF-16 files and applies the same check to a local Web Forms tree. Do not commit pages copied from a private application; fixtures stay synthetic.
- `npm run lint` and `npm run format:check` cover `grammar.js`, `tools/`, and `bindings/node/`; `npm run lint` also type-checks `tools/` and `bindings/node/` with `tsc` (`tsconfig.json`). `npm run format` applies formatting. The generated parser under `src/` is excluded. `oxlint`, `oxfmt`, and `typescript` are devDependencies, configured by `.oxlintrc.json`, `.oxfmtrc.json`, and `tsconfig.json`.
- CI runs the version, package-contents, and prebuild checks through the shared [tree-sitter-tools](https://github.com/alfpricot/tree-sitter-tools) actions. `tools/package-check.mjs` and `tools/release-policy.mjs` stay in this repository only because a release re-run of a tag cut before that move runs the tag's own `release.yml`, which reads them from `main`. Verify still runs `tools/release-policy.test.mjs`.
- `npm test` needs a full `npm ci`, which builds the native Node addon and needs a C/C++ toolchain. CI also runs the Node binding on Windows when the addon build or the C sources it compiles change, on every push to `main`, and on every manual run.
- CI runs the Go test in the main build job and the Python tests in the `python-binding` and `python-wheels` jobs.

CI also runs a few checks the list above doesn't:

- It compiles `src/scanner.c` with `-Wall -Wextra -Wpedantic -Werror`.
- When a pull request changes the scanner, it fuzzes the parser with `npx --no-install tree-sitter fuzz`. The command exits 0 even when a case fails, so read its summary for `failed fuzzing` when you run it yourself.
- When a path the crate builds from changes, it builds the crate with Rust 1.85, its declared `rust-version`, and runs the Rust tests against tree-sitter 0.26.
- It checks the crate and npm package contents with the shared `package-check` action.

## Pull requests

- Open pull requests against **`dev`**.
- Use a Conventional Commit title (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, and the other types CI accepts).
- Keep each pull request to one change, and link the issue it resolves in the body.
- Regenerate and commit the parser and node-kind snapshot with any grammar change; CI rejects drift in either artifact.
- Add a corpus case or extend a fixture for every newly supported construct.
- Keep node-kind renames for a breaking release: consumers match these names at runtime.
- Keep the full Rust verification suite warning-free, and pass `npm run lint` and `npm run format:check`.

## Copied files

Some files are shared with the other `alfpricot/tree-sitter-*` grammar repositories and differ between them only in the grammar name. Each starts with a header naming the reference copy in [`tree-sitter-snowflake`](https://github.com/alfpricot/tree-sitter-snowflake): `.github/dependabot.yml`, `.oxfmtrc.json`, `.oxlintrc.json`, `.rustfmt.toml`. When you fix one of them, carry the same fix to the reference copy and the other grammar repositories, or say in the pull request why it does not apply there.

The workflows in `.github/workflows/`, the binding scaffolding under `bindings/`, `pyproject.toml`, and `setup.py` follow the same layout in every grammar without being identical, so a fix to a part they share is ported the same way. The release, package-content, version, and CI-plan checks are not copied: Verify and Release run them from the shared actions in [`alfpricot/tree-sitter-tools`](https://github.com/alfpricot/tree-sitter-tools), pinned at `@v1`, so a fix to those goes there.

## Releases

Releases are cut by gala from the Conventional Commit history when `dev` is promoted to `main`; do not bump versions or edit `CHANGELOG.md` by hand. `feat` commits bump the minor version, `fix`, `perf`, `refactor` and `revert` bump the patch version, and a `!` suffix or `BREAKING CHANGE:` footer bumps the major version. The version lives in `Cargo.toml`, `package.json`, `tree-sitter.json`, and `pyproject.toml`, and a release bumps all of them and regenerates the parser in the release commit. Publishing needs this repository setup, which must be in place before the next promotion to `main`:

- Two environments, `release` and `publish`.
- The `RELEASE_DEPLOY_KEY` secret in the `release` environment (not at repository level), with a matching write deploy key that is a bypass actor on the `main` and `dev` rulesets and the `v*` tag ruleset. The `Gala release` workflow runs in that environment and passes the key only to the step that runs gala.
- A trusted publisher on crates.io for `tree-sitter-aspx` and on npm for `tree-sitter-aspx`, each naming this repository, the workflow file `release.yml`, and the environment `publish`. The `Release` workflow exchanges the job's OIDC token for short-lived publish credentials, so the current workflow uses no `CARGO_REGISTRY_TOKEN` or `NPM_TOKEN` secret. Neither secret is set. The `release.yml` of every tag up to v1.0.1 reads both, so add them back before re-running one of those releases. GitHub Packages uses the workflow's own token.
- A pending trusted publisher on PyPI for `tree-sitter-aspx` naming this repository, the workflow `release.yml`, and the environment `publish`. PyPI accepts a pending publisher for a project that does not exist yet. Then set the repository variable `PUBLISH_PYPI` to `true`. Until it is `true`, a release builds the Python wheels and source distribution but publishes nothing to PyPI.
- Go needs no setup: `go get` reads the module from the repository tags.

## Documentation

| Document | Covers |
| --- | --- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components, build, test, and release flow |
| [docs/EMBEDDED_CODE.md](docs/EMBEDDED_CODE.md) | C# and VB.NET node kinds and injection rules |
| [SECURITY.md](SECURITY.md) | Reporting a vulnerability |

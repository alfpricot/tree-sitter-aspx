# tree-sitter-aspx architecture

tree-sitter-aspx is a [tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for ASP.NET Web Forms markup. It turns the bytes of an `.aspx`, `.ascx`, `.master`, `.asax`, `.asmx`, or `.ashx` file into a concrete syntax tree that editors, linters, and analysis tools can query.

The grammar is written once in `grammar.js`. The tree-sitter CLI generates a C parser from it, and that generated parser is committed, so a consumer builds the library without the CLI. Thin bindings for Node, Rust, Python, and Go expose the same compiled parser, and two query files tell a host how to highlight the tree and which ranges hold embedded C#, VB.NET, JavaScript, or CSS.

The grammar owns the markup layer of a page. Tags are parsed structurally, not validated as HTML. The scanner keeps a stack of open elements and implies the end tags HTML lets a page omit. It closes everything still open at the end of the file, and leaves an end tag whose name matches no open element in place without closing anything. Code inside a page is exposed as opaque `c_sharp_code` and `vb_code` ranges, and parsing it is left to a real C# or VB.NET grammar that the host injects. Classic ASP, Razor, and code-behind files (`.aspx.cs`, `.aspx.vb`) are other languages with their own grammars.

## Major components

### [grammar.js](grammar.js)

The grammar definition in the tree-sitter DSL, and the source of truth for the parse tree. Node kind names are the public interface, so renaming one is a breaking change.

### [src/](src)

`parser.c`, `grammar.json`, and `node-types.json` are generated from `grammar.js` and committed; CI regenerates them and fails on any difference. `scanner.c` is hand-written and is the external scanner. It reads code, comment, style, and handler bodies up to their terminator, which tree-sitter's regular expressions cannot express. The terminators are `%>`, `--%>`, `</script>`, `</style>`, a handler line that starts a directive, a server comment, or a server `<script>` element, and the end of the file. The scanner also records the page `Language` value so later code is labeled C# or VB.NET, and keeps the stack of open elements that implied end tags are decided from.

### [queries/](queries)

`highlights.scm` for syntax highlighting and `injections.scm`, which maps code nodes to `c_sharp`, `vb`, JavaScript, or CSS. [docs/EMBEDDED_CODE.md](docs/EMBEDDED_CODE.md) describes the injection rules.

### [bindings/node](bindings/node)

A Node-API addon (`binding.cc`, built through the root `binding.gyp`) that exports `name` and `language`. `index.js` adds `nodeTypeInfo` from `src/node-types.json` and the two query strings, `index.d.ts` types the export, and `binding_test.js` holds its tests.

### [bindings/rust](bindings/rust)

The `tree-sitter-aspx` crate. `build.rs` compiles the committed C sources with the `cc` crate, and `lib.rs` exports `LANGUAGE`, `NODE_TYPES`, `HIGHLIGHTS_QUERY`, and `INJECTIONS_QUERY`. Its only runtime dependency is `tree-sitter-language`.

### [bindings/python](bindings/python)

The `tree-sitter-aspx` Python package, import module `tree_sitter_aspx`. `binding.c` is a C extension (built by the root `setup.py` and `pyproject.toml`, as abi3 wheels for CPython 3.11 and later) that exposes `language()` as a capsule for `tree_sitter.Language`. `__init__.py` adds the `HIGHLIGHTS_QUERY` and `INJECTIONS_QUERY` strings, `__init__.pyi` and `py.typed` type the module, and `tests/test_binding.py` holds its tests.

### [bindings/go](bindings/go)

The Go package at `github.com/alfpricot/tree-sitter-aspx/bindings/go`, in the module declared by the root `go.mod`. `binding.go` compiles the committed C sources through cgo and exports `Language() unsafe.Pointer` for `tree_sitter.NewLanguage`; `binding_test.go` holds its test.

### [test/](test)

`corpus/` holds per-construct tree assertions for `tree-sitter test`. `fixtures/` holds synthetic pages that must parse with no `ERROR`, `MISSING`, or zero-width nodes. `node-kinds.txt` is the committed list of named node kinds.

### [tools/](tools)

Node scripts that CI and contributors run: `node-kinds.mjs` (node-kind snapshot), `fixture-check.mjs` and `corpus-check.mjs` (parse checks, the latter decoding UTF-16 pages through `web-forms-encoding.mjs`), and `fixture-leak-grep.mjs` (rejects connection-string and credential shapes in tracked text files).

`package-check.mjs` (published package contents) and `release-policy.mjs` (which release tags are valid) are the old release scripts. This repository's workflows no longer call them, since they use the shared actions instead, but Verify still runs `release-policy.mjs`'s tests with the other tooling tests. They stay for local checks and for a release re-run of a tag cut before the move to those actions, whose own `release.yml` reads them from `main`. Delete them, and their tests, once no such tag can need a re-run.

## External systems and data flow

The library reads no files and opens no connections at run time. A host hands it UTF-8 bytes; the external scanner and generated parser return a syntax tree; the host runs `highlights.scm` or `injections.scm` over that tree.

The build and release process touches these services:

- **crates.io** receives the Rust crate.
- **PyPI** receives the Python wheels and source distribution once the repository variable `PUBLISH_PYPI` is `true`; until then the release builds them and publishes nothing to PyPI.
- **npm** receives the Node package; **GitHub Packages** receives a copy scoped to the repository owner, because GitHub Packages requires the scope to match the owner.
- **GitHub Releases** receives a WASM build for `web-tree-sitter` consumers, plus `test/node-kinds.txt` as the node-kind stability record.

## Build, test, release, and deploy

**Pull requests and pushes to `dev` and `main`** run the `Verify` workflow (`verify.yml`), which can also be run by hand on any branch. Its final `ci` job rolls everything up into the single `Verify` status that branch rulesets require, and accepts only the skips the `changes` job planned.

The first job, `changes`, runs on every pull request. It scans the working tree and Git history for secrets with Gitleaks, using `--redact` so a finding never prints the secret into the log. It lints the workflow files with actionlint, checks that every YAML file parses, and runs the `tools/` script tests. It also checks that `Cargo.toml`, `package.json`, `tree-sitter.json`, and `pyproject.toml` carry one version, and decides which build jobs the change needs. The version check, the job plan, the package-contents check, and the final roll-up come from the shared composite actions in [alfpricot/tree-sitter-tools](https://github.com/alfpricot/tree-sitter-tools), called at its moving `v1` tag. `tree-sitter-tools.json` tells them that the `consumer-pin` job may be skipped when no path the crate builds from changed.

The build jobs regenerate the parser and fail on drift in the generated files or the node-kind snapshot. They compile the scanner with warnings as errors, lint, type-check, and format-check the JavaScript, and run the corpus and highlight tests. They parse every fixture and reject connection-string and credential shapes in tracked text files. On the Rust and Go side they run `cargo fmt`, `cargo clippy`, `cargo test`, and `go test ./bindings/go` (with the Go version from `go.mod`), then check the crate and npm package contents. Some of the work runs only when a change calls for it:

- The parser is fuzzed when a pull request changes the scanner or `verify.yml`.
- `consumer-pin` builds the crate at its declared `rust-version` (1.85) from a throwaway consumer project and runs the Rust tests against tree-sitter 0.26, when a path the crate builds from changes.
- The Node binding is built and tested on Linux, and on Windows too when the addon build or the C sources it compiles (including the regenerated `src/parser.c`) change, on every push to `main`, and on every manual run.
- `python-binding` builds the source distribution, installs it with `tree-sitter~=0.25` and pytest, and runs `pytest bindings/python/tests` on Python 3.15, plus 3.11 when the wheel job is not running. On a pull request it runs when a path the Python package builds from changes: `bindings/python/`, `pyproject.toml`, `setup.py`, `src/`, `queries/`, `verify.yml`, or the fixture named in `tree-sitter-tools.json`.
- `python-wheels` builds and tests the abi3 wheels with cibuildwheel on 64-bit Linux and Windows. It runs when `pyproject.toml`, `setup.py`, a C file under `bindings/python/`, `verify.yml`, or `release.yml` changes, and on every pull request into `main`.

A pull request that changes only docs, `NOTICE`, `CODEOWNERS`, or the Dependabot config skips the build jobs, as does a title or body edit when the last completed run for the same head passed. A draft pull request skips them too, and the final check fails until it is marked ready.

**Releases** are cut from `main`. `gala-release.yml` runs gala (configured in `.gala.toml`) on each push to `main` and on manual runs from `main`. From the Conventional Commits since the last `v*` tag, gala computes the next version, bumps it in `Cargo.toml`, `package.json`, `tree-sitter.json`, and `pyproject.toml`, and refreshes `package-lock.json`. It regenerates the parser (whose metadata embeds the `tree-sitter.json` version), writes the `CHANGELOG.md` entry, commits and tags it, pushes both, and fast-forwards `dev` onto the release commit. The job runs in the `release` environment. Its checkout keeps no credential, and only the step that runs gala receives the `RELEASE_DEPLOY_KEY` deploy key, which it writes to a temporary file and uses for the pushes. When gala cut a release, the workflow then dispatches `release.yml` for the new tag.

`release.yml` first re-verifies the tagged commit: the tag must be on `main` and match the version in `Cargo.toml`, `package.json`, `tree-sitter.json`, and `pyproject.toml`. It then builds:

- Node prebuilds for 64-bit Linux and Windows with the locked `prebuildify`;
- the WASM grammar;
- the Python wheels (64-bit Linux and Windows, abi3 for CPython 3.11 and later) and a source distribution, in the `python-dist` job, for a tag that has `pyproject.toml` with `[tool.cibuildwheel]`.

It then publishes the crate, the npm package, and the GitHub Packages copy, and creates the GitHub Release. The release checks (tag resolution, package contents, npm versions, prebuilds) also come from tree-sitter-tools. The npm and GitHub Packages archives carry the release version in both `package.json` and `tree-sitter.json` as committed in the release commit.

No registry publish runs unless both prebuilds succeeded, so a version never reaches crates.io alone. The shared `prebuild-check` action also fails a publish job whose tarball lacks either one, because a published version cannot be replaced. The crate, npm, and GitHub Packages publishes wait for the Python build, and while `PUBLISH_PYPI` is `true` they do not run unless it succeeded or the tag has no Python build.

The `publish-pypi` job uploads the wheels and source distribution only when the repository variable `PUBLISH_PYPI` is `true`, with `skip-existing`; the GitHub Release does not wait for it. Go needs no publish step: Go reads the module from the repository tags, and gala refuses a major-version release unless the module path in `go.mod` has the matching `/v<major>` suffix (the `[[goModule]]` entry in `.gala.toml`).

crates.io, npm, and PyPI are published through trusted publishing (OIDC) from jobs in the `publish` environment, so the repository stores no registry token; each registry names `release.yml` and the `publish` environment as the package's trusted publisher, so renaming either means updating every registry. GitHub Packages uses the job's `GITHUB_TOKEN`.

**Maintenance:** `dependabot.yml` updates Cargo, npm, Go module, pip, and GitHub Actions dependencies against `dev` (pip ignores `tree-sitter`, whose floor is raised by hand), and `cache-cleanup.yml` deletes Actions caches left by closed pull requests and deleted branches.

There is no deployment: the repository ships a library and its bindings.

## Where things live

| Path | Holds |
| --- | --- |
| `grammar.js` | Grammar rules |
| `src/` | Generated parser, node type data, and the hand-written external scanner |
| `queries/` | Highlight and injection queries |
| `bindings/node/`, `binding.gyp` | Node-API addon and its tests |
| `bindings/rust/`, `Cargo.toml` | Rust crate |
| `bindings/python/`, `pyproject.toml`, `setup.py` | Python package and its tests |
| `bindings/go/`, `go.mod` | Go package and its test |
| `test/` | Corpus tests, fixtures, node-kind snapshot |
| `tools/` | Fixture, corpus, leak, and node-kind checks, and the old release scripts (`package-check.mjs`, `release-policy.mjs`) |
| `docs/` | Reference documents moved out of the README |
| `.github/workflows/` | Verify, release, and maintenance workflows |
| `.oxlintrc.json`, `.oxfmtrc.json`, `tsconfig.json` | JavaScript lint, format, and type-check configuration |
| `tree-sitter-tools.json` | Settings for the shared CI actions |
| `.gala.toml` | Release tooling configuration |

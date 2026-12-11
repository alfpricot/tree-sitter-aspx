# Security policy

## Reporting a vulnerability

Do not open a public issue. Report it privately through [GitHub's private vulnerability reporting](https://github.com/alfpricot/tree-sitter-aspx/security/advisories/new), and include what you found, how to reproduce it, and the impact you expect.

## Scope

This policy covers the grammar, the external scanner, and the Node, Rust, Python, and Go bindings in this repository, and the packages published from it. Memory-safety bugs, hangs, or runaway memory use on untrusted input are in scope. The `tree-sitter` runtime and the applications that embed this parser have their own projects and policies.

## Supported versions

Only the latest release receives fixes. A fix ships as a new release cut from `main`.

## Practices

- Test fixtures are synthetic. Never commit a page copied from a private application; `tools/fixture-leak-grep.mjs` rejects connection-string and credential shapes in tracked text.
- CI scans the working tree and the Git history for secrets on every pull request.
- Dependencies are updated through Dependabot pull requests, and `package-lock.json` pins the exact npm versions CI uses.

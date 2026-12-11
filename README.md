# tree-sitter-aspx

[![Verify](https://github.com/alfpricot/tree-sitter-aspx/actions/workflows/verify.yml/badge.svg?branch=dev)](https://github.com/alfpricot/tree-sitter-aspx/actions/workflows/verify.yml)
[![npm](https://img.shields.io/npm/v/tree-sitter-aspx)](https://www.npmjs.com/package/tree-sitter-aspx)
[![Crates.io](https://img.shields.io/crates/v/tree-sitter-aspx)](https://crates.io/crates/tree-sitter-aspx)
[![PyPI](https://img.shields.io/pypi/v/tree-sitter-aspx)](https://pypi.org/project/tree-sitter-aspx/)

A [tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for ASP.NET Web Forms markup: `.aspx` pages, `.ascx` user controls, `.master` master pages, `.asax` application files, and `.asmx` and `.ashx` handler files, with Node, Rust, Python, and Go bindings. Classic ASP (`.asp` with VBScript) and Razor (`.cshtml`, `.vbhtml`) are different languages and are out of scope. Code-behind files (`.aspx.cs`, `.aspx.vb`) are ordinary C# or VB.NET that this grammar does not parse.

## Installation

```sh
npm install tree-sitter-aspx   # Node
cargo add tree-sitter-aspx     # Rust
pip install tree-sitter-aspx   # Python, once published to PyPI
go get github.com/alfpricot/tree-sitter-aspx@latest   # Go, from the first release tag that contains go.mod
```

The Python package is published to PyPI from the first release with PyPI publishing enabled; until then, install from a checkout with `pip install .`. Go reads modules straight from the repository tags, so `go get` works from the first release tag that contains `go.mod`, which is the next release.

### Requirements

- **Node:** Node.js 24 or newer. The `tree-sitter` package, version `^0.25.0`, is an optional peer dependency. The binding is a Node-API addon, and the npm package ships prebuilt copies for 64-bit Linux and Windows; on any other platform the install compiles it from source and needs a C/C++ toolchain that `node-gyp` can use.
- **Rust:** 1.85 or newer. The crate depends only on `tree-sitter-language`, so the `tree-sitter` version your own crate uses is the one that parses.
- **Python:** 3.11 or newer. The optional extra `core` installs `tree-sitter~=0.25`. Wheels are built for 64-bit Linux and Windows (abi3, CPython 3.11 and later); elsewhere the install builds the extension from the source distribution and needs a C compiler.
- **Go:** 1.26 or newer and cgo (a C compiler).

## Usage

The grammar parses directives, server comments, HTML comments, code nuggets, `<script>` and `<style>` elements, and tags with attributes. It does not validate HTML. Void tags (`br`, `img`, `meta`, and the other HTML void elements) do not swallow the following markup. A `<` followed by whitespace starts no tag, so `if a < b` is text, as browsers and ASP.NET read it.

End tags that HTML lets a page leave out are implied, as a browser would. An open `li`, `p`, `td`, `tr`, `option`, `dt`, `dd`, or other element with an optional end tag ends at the start tag that closes it (a sibling `li`, a block element after a `p`, and so on), at an ancestor's end tag, or at the end of the file. An end tag that names an element further out closes the elements inside it. An end tag whose name matches no open element closes nothing and stays in the tree as an `end_tag`, as a browser ignores it. The scanner keeps the names of the innermost 64 open elements; deeper than that, end tags pair with start tags by position.

`<script>` and `<style>` bodies are raw text, so `<` inside JavaScript or CSS is not a tag, but a nugget or server comment inside a body is still parsed as one. Nuggets and server comments may also stand in for attributes in a tag, as in `<option <%= selected %>>`. `<![CDATA[ ]]>` sections and `<?xml ?>` declarations parse as `cdata_section` and `processing_instruction` nodes whose nuggets are still parsed. Self-closing `<script ... />` and `<style />` tags are `self_closing_element` nodes.

The C# and VB.NET inside a page are exposed as `c_sharp_code` and `vb_code` nodes, with injection queries for editors. See [docs/EMBEDDED_CODE.md](docs/EMBEDDED_CODE.md).

### Node

The default export exposes `name`, `language`, and `nodeTypeInfo` (the entries from `src/node-types.json`) on every platform, plus the `HIGHLIGHTS_QUERY` and `INJECTIONS_QUERY` strings.

```js
import Parser from 'tree-sitter';
import Aspx from 'tree-sitter-aspx';

const parser = new Parser();
parser.setLanguage(Aspx);
const tree = parser.parse('<%@ Page Language="C#" %>');
console.log(tree.rootNode.toString());
```

### Rust

```rust
let mut parser = tree_sitter::Parser::new();
parser
    .set_language(&tree_sitter_aspx::LANGUAGE.into())
    .expect("Error loading ASPX parser");
```

`LANGUAGE` is a `tree_sitter_language::LanguageFn`. The crate also exports `NODE_TYPES`, `HIGHLIGHTS_QUERY`, `INJECTIONS_QUERY`, and `SYMBOL_NAME`, the exported C symbol name (`tree_sitter_aspx`).

### Python

The module `tree_sitter_aspx` exposes `language()`, a capsule for `tree_sitter.Language`, plus the `HIGHLIGHTS_QUERY` and `INJECTIONS_QUERY` strings.

```python
import tree_sitter_aspx as grammar
from tree_sitter import Language, Parser

parser = Parser(Language(grammar.language()))
tree = parser.parse(b'<%@ Page Language="C#" %>')
```

### Go

The package `bindings/go` exposes `Language() unsafe.Pointer` for `tree_sitter.NewLanguage` from `github.com/tree-sitter/go-tree-sitter`.

```go
import (
	tree_sitter "github.com/tree-sitter/go-tree-sitter"
	tree_sitter_aspx "github.com/alfpricot/tree-sitter-aspx/bindings/go"
)

parser := tree_sitter.NewParser()
defer parser.Close()
parser.SetLanguage(tree_sitter.NewLanguage(tree_sitter_aspx.Language()))
```

## How to contribute

Branch from `dev` and open pull requests against it. [CONTRIBUTING.md](CONTRIBUTING.md) covers building the parser, running the checks CI runs, and the pull request rules; [ARCHITECTURE.md](ARCHITECTURE.md) explains how the pieces fit together.

## License

MIT. See [LICENSE](LICENSE).

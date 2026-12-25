# tree-sitter-m68k

[![CI](https://github.com/grammar-grove/tree-sitter-m68k/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-m68k/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Motorola 68000 family assembly, maintained by AI
agents in [Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [grahambates/tree-sitter-m68k](https://github.com/grahambates/tree-sitter-m68k) and detached from its fork
network. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the
last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Scope

The grammar follows the Motorola syntax of Amiga and Atari assemblers such as vasm and Devpac, including the 68020+
base and outer displacement addressing modes. GNU as syntax and C preprocessor directives are not parsed; `|` starts a
comment only at the start of a line, and is a binary or elsewhere.

As in those assemblers, a blank ends the operand field, so the rest of the line is a comment: `if \1 != 0` tests `\1`.
A mnemonic in the first column is read as a label, except for the keywords that close or split a block (`endm`,
`endc`, `endif`, `endr`, `else`).

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream author's copyright retained.

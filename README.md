# tree-sitter-lpc-rs

An incremental LPC parser for editors targeting lpc-rs. The exported parser
symbol is `tree_sitter_lpc`. The generated C parser and headers are checked in,
so editors can build a pinned revision directly.

## Development

Install Node.js and a C compiler. Run `npm install` and `npm test` to regenerate
the parser and run the syntax corpus. To inspect a file, run
`npx tree-sitter parse /path/to/object.c` from this directory. Commit changes to
`src/` with the grammar and the corresponding tests under `test/corpus/`.

The compiler's `src/lpc_parser.lalrpop` and `src/compiler/lexer/mod.rs` describe
the dialect. Tests cover class definitions and construction, function pointers
and partial application, composition, captures, typed closures, references,
spread arguments, inheritance, ranges, preprocessor directives and recovery
while editing.

The parser works on unexpanded source. Macros that supply part of a statement,
conditional directives crossing statement boundaries and headers intended for
insertion inside expressions can leave error nodes. The compiler remains the
authority for diagnostics. Some legacy LPC constructs are accepted to make
older mudlibs readable during migration.

## Origin

Adapted from Daniel McCarney's MIT-licensed
[cpu/tree-sitter-lpc](https://github.com/cpu/tree-sitter-lpc/tree/df070a6aa2daee24bb1c2762b5caca941cf6f5d7).
The upstream LDMud grammar includes preprocessor rules adapted from
[tree-sitter-c](https://github.com/tree-sitter/tree-sitter-c). References to
`prolang.y` in inherited rules describe the LDMud baseline.

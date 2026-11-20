# Changelog

## 0.3.0 (not released yet)

For Flag 0.6.0.

- flagls is built with Flag 0.6, and it reads what `flagc` says through a pipe, where it went to `flagls-<pid>.out` in the temporary folder. A `flagc` that cannot run is the error `cannot run flagc: No such file or directory` on the file, where it was `flagc stopped with status 127`
- The syntax highlighting knows the words of Flag 0.6: `assert`, `pass`, `parallel`, `reverse`, `switch`, `case`, `with` and `return` are keywords anywhere, `inf` and `nan` are values, `inline` and `noinline` go before a `func` or an `operator`, `shared` and `inherited` before a `context`, `type` before a `$T` takes a type, and `..=` is an operator
- The types are those of Flag 0.6: `bool8` to `bool64`, `wstr`, `listview`, `ring`, `simd`, `atomic` and `never`, without `usize` and `slice`
- An `operator` declares any name, like `operator [](g: Grid, c: Cell)`, `operator next` and `operator hash`
- `sizeof` and `can_assign` are no longer builtins, they are `@sizeof` and `@can_assign`

## 0.2.0

For Flag 0.1.0 or later.

- The extension comes with flagls for Linux x86_64, macOS arm64 and Windows x86_64, and `flag.server` runs another one
- flagls works on Windows
- `flag.memory` shows the warnings of the memory checker, `flagc -memory`, off by default
- When VS Code doesn't find `flagc`, a message says how to install it instead of an error on every file, and `Don't show again` hides it

## 0.1.0

The first release of flag-lsp, for Flag 0.1.0.

- `flagls` for Linux x86_64 and macOS arm64: errors as you type, hover and go to definition
- The VS Code extension, `flag-0.1.0.vsix`: syntax highlighting, and flagls for everything else

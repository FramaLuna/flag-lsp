# Changelog

## 0.3.0

For Flag 0.8.0 or later.

- The syntax highlighting knows Flag 0.8: the types `byte`, `bytesslice`, `bytesview` and `listslice`, and before them `bool8` to `bool64`, `wstr`, `listview`, `ring`, `simd`, `atomic`, `emptyarray`, `emptyfixmap` and `never`, without `usize` and `slice`
- `assert`, `pass`, `parallel`, `reverse`, `switch`, `case`, `with` and `return` are keywords anywhere, `inf` and `nan` are values, `inline` and `noinline` go before a `func` or an `operator`, `shared` and `inherited` before a `context`, `type` before a `$T` takes a type, and `..=` is an operator
- An `operator` declares any name, like `operator [](g: Grid, c: Cell)`, `operator ..`, `operator next` and `operator hash`
- `sizeof` and `can_assign` are no longer builtins, they are `@sizeof` and `@can_assign`
- flagls is built with Flag 0.8 and shows the messages of its `flagc`, which name the kind of bug that the memory checker finds, like `memory leak:`
- flagls reads what `flagc` says through a pipe, where it went to `flagls-<pid>.out` in the temporary folder. A `flagc` that cannot run is the error `cannot run flagc: No such file or directory` on the file, where it was `flagc stopped with status 127`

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

# Nimony 6.0.0 — Changelog

**2026-12-29**

*AI generated content.*

All changes since v0.6.4. See the [release announcement](version_6_0_0.html) for what
"stable" means.


## By the numbers

Counted over nimony and its native backend, tests excluded. The backend, formerly the separate
repository nativenif, now lives in the nimony repository. Its older history and the import
itself are not counted as changes.

| Metric | Value |
| --- | --- |
| Commits since v0.6.4 | 556 |
| Lines of Nim (non-blank), v0.6.4 | 286k |
| Lines of Nim (non-blank), now | 302k |
| Bug reports closed as fixed | **613** |
| Bug reports still open | 938 |

24 people contributed. Of the fixed bug reports, 453 are from nimony-bugs-llms, 136 from
nim-lang/nimony, 20 from nimony-bugs-fuzzers and 4 from nativenif. Of the open ones, 847 are
from nimony-bugs-llms, 42 from nimony-bugs-fuzzers, 41 from nim-lang/nimony and 8 from nativenif.


## Breaking changes

Programs that compiled with 0.6.4 may be rejected now.

Language:

- `openArray[T]` is read-only. The new `MutOpenArray[T]` is the writable view, and `var openArray[T]` means `MutOpenArray[T]`. The `readonlyView` pragma is gone.
- An unused `let`, `var` or `const` local is an error. `{.used.}` or the name `_` exempts it.
- Integer `div` and `mod` by a divisor known to be zero is an error. A divisor the prover cannot decide is checked at run time, and is an error under `staticContracts`.
- Overload resolution no longer depends on the declaration order; some calls that used to compile are ambiguous now.
- User converters do not apply to the elements of a `varargs` parameter.
- A `varargs` parameter without an element type must be the last one.
- Array constructor keys must be compile-time constants.
- A `static` parameter cannot hold a `set`.
- An `importc` or `exportc` local must be `.global`.
- A forward declaration inside a routine is an error.
- Type hooks cannot be `.raises`.
- `delay` rejects a routine that is not `.passive`.
- Writes through a `lent T` result are rejected.
- Generic instantiations have a maximum nesting depth instead of running out of memory.

Library and tools:

- `std/parfor`: `||` is now `||<`, and marked as experimental. `continue`, `return` and `raise` in the body of the parallel loop are rejected.
- `borrowCStringUnsafe` was removed, use `fromCString`.
- `std/syncio`: `bufSize` is respected; `ffUnbuf` was replaced by `bufSize = 0`.
- `fieldPairs` names unnamed tuple fields `Field0`, `Field1`, ... as in Nim 2.
- `nimony.args` and the `.args` files for C compilers and linkers have a new line-based syntax: `define key value`, `mm orc`, `args "-Wall"`. The old syntax is an error.


## Static contracts and the prover

- Many soundness fixes: stores to fields, array elements and containers, `yield`, tuple assignments, `finally`, wrapping conversions and float comparisons no longer leave wrong facts behind.
- Facts are dropped more precisely: a store ends only the facts it can change.
- Length contracts for `shrink`, `setLen`, `grow` and `newSeq`.
- New feature `externalProofs` and module `std/leanspec`: undecided contracts become obligations for an external verifier.


## Borrow checking

- Views stored in objects and tuples, and views returned by calls, keep borrowing.
- A later argument cannot mutate what an earlier one borrows.
- What a loop body leaves borrowed is borrowed at the start of the next iteration.
- A store to a discriminator ends the borrows of its branches.


## Language

- New feature `implicitGenerics`, implied by `v2`: `proc p(x: SomeInteger)` is a generic routine.
- Sum types: the default value is the first branch; `T.Branch(...)` names the constructor's type.
- Concepts: subsumption inside generic bodies; inheritance works when the parent is declared later.
- `.closure` and `.passive` iterators share one implementation; `.passive` iterators can capture variables and call closures.
- Compile-time evaluation covers more: `try` expressions, set operations and comparisons, conversions to `bool` and ranges, fields of constant objects.
- Types that are local to generic routines work.


## Plugins

- Plugins are built with the native backend where the host has one.
- `loadForeignModule` reads a declaration of an imported module.
- Module plugins have access to type information.


## Backends and platforms

- arkham and nifasm, the native backend's code generator and assembler, are part of the nimony repository and are bootstrapped with the compiler.
- `--os:PATH` compiles for a kernel of your own.
- Bare-metal x86-64: a UEFI application target, `{.interrupt.}` handlers, system instructions, AMD SVM instructions.
- `--cpuExtension` and `--cpuPreset` (for example `x86-64-v3`) select CPU features.
- Native code generation: conditional selects, fused multiply-add, jump tables for dense `case` statements, vector spilling, hardware `popcount`/`clz`/`ctz`.
- LLVM backend: fixes for scalar, aggregate and intrinsic lowering.
- `nimony w`: `--hostImports` and `--exportAll`.


## Optimizer (shoggoth)

- Vectorizer: AVX2, integer loops, integer sum reductions, array accesses.
- Most of the gap in tiled matrix multiplication on the native backend was closed.
- Pointer induction variables, better copy propagation, removal of overwritten field stores.
- Many miscompilation fixes, several of them only visible with `-d:release`.


## Memory management and concurrency

- Free pages can be handed back to the OS, for one heap or for all of them.
- `std/threadpool`: `spawn f(args)`; `-d:poolSpareCpus` leaves CPUs free.
- `sleepAsync` parks passive code without blocking its worker.
- Joining a parallel loop no longer burns a core while its chunks wait on I/O.
- `std/parklocks` backs off before parking.


## Standard library

New modules:

- `std/xmltree`, `std/xmlparser`, `std/parsecfg`, `std/marshal`, `std/strscans`, `std/strmisc`, `std/sugar` (so far only `collect`), `std/dynlib`, `std/exitprocs`: ports from Nim 2.
- `std/jsonfmt`: JSON formatting without building a tree.
- `std/leanspec`: specification functions for external verifiers.

Additions:

- `std/result`: `?` returns the error to the caller.
- `strutils`: `parseEnum`, `parseFloat`, `nimIdentNormalize`; `parseutils` has the complete Nim 2.4 API.
- `std/sets`: `OrderedSet`. `std/assertions`: `doAssert`.
- `std/json`: every number type round-trips; faster number parsing and printing.
- `std/base64`: strict URL-safe variants. `std/crypto/hmac`: HMAC-SHA-512.
- `std/posix`: user and group ids, `access`, `flock`, socket options, `poll`.
- File, OS and `dynlib` procs accept a `Path`.
- `std/paths`: `/` on tuples joins several components at once: `/(home, "src", "main.nim")`. Overload `addPath` to use other types in it.
- Smaller tables for float parsing and formatting; faster integer parsing and formatting.


## Tooling

- `nimony check --fullCheck` reports more of the errors that `nimony c` reports.
- `--stdcache:DIR` is used by every sub-build.
- pnak understands `#head`, `?subdir=` and features like Nimble does.
- nifmake runs a node again when its last run failed.


## Bugfixes

613 closed bug reports, most of them found by fuzzers and LLM-driven bug hunts
(planetis-m/nimony-bugs-fuzzers, planetis-m/nimony-bugs-llms). See the
[git log](https://github.com/nim-lang/nimony/compare/v0.6.4...master) for the full list.

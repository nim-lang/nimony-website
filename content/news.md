# News

Release announcements and reports from the Nimony project. Newest first.

----

A prebuilt toolchain is published every day for Linux x86_64/ARM64, macOS ARM64
and Windows x86_64 — see [Download](download.html), browse
[all nightly releases](https://github.com/nim-lang/nimony-website/releases), or
[build from source](install.html).

----

## [Seven things to try in Nimony 6](seven_things.html)

**2027-01-01** · *planetis*

A short tour with code to paste and run: a lexer in a `case` statement, sum types,
compiler plugins, the borrow rule, proven index checks, procs that pause and
continue, and running out of memory without going down.

[→ Read the article](seven_things.html)

----

## [Nimony 6.0.0 — the first stable version](version_6_0_0.html)

**2026-12-29** · *planetis, Andreas Rumpf*

Our first stable version: code that compiles with 6.0.0 keeps compiling with the
releases of the 6 line. The article covers what Nimony is, what it is for, its
type-checked inline assembler, and how over 600 bugs got fixed in a month.

[→ Read the article](version_6_0_0.html) · [Changelog](version_6_0_0-changelog.html)

----

## [Nimony v0.6.4 — the last stop before 6.0.0](version_0_6_4.html)

**2026-11-29** · *Andreas Rumpf*

The last release before 6.0.0 in December. Yes, *6*: Nimony switches to
time-based versioning. This release focussed on accepts-invalid bugs, so the
compiler is as picky as we can get away with. It now rejects racy `||` loops.
422 bug reports were closed as fixed.

[→ Read the article](version_0_6_4.html) · [Changelog](version_0_6_4-changelog.html)

----

## [Nimony v0.6.2 — Nim, one year in](version0_6.html)

**2026-09-08** · *tokyovigilante*

Nimony 0.6.2 is out. Instead of a feature list, this release comes with a guest
report from a user who spent the past year moving a stack of real projects —
a Vulkan scientific visualiser, a web framework, an embedded server — onto the
new compiler. It covers the benefits of `.passive` procs and CPS.



[→ Read the article](version0_6.html)

----

## [Nimony v0.2 — early preview of Nim 3.0's compiler](version0_2.html)

**2025-11-01** · *planetis*

Our first release. Rather than a generic enthusiastic announcement, we asked
planetis for an honest review of where Nimony actually stood: a 250-line
Tic-Tac-Toe game with an AI in a worker thread, a tour of the standard library
modules that had been ported, and a frank list of the rough edges — type
resolution errors, missing templates, and the compiler crash that got fixed the
same day it was reported.


[→ Read the article](version0_2.html)

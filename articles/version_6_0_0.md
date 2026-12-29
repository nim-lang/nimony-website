# Nimony 6.0.0: Speedrunning Nimony's development

**2026-12-29**

## Authors: planetis, Andreas Rumpf

> | Burned a billion tokens, and I'd burn a billion more
> | Forgot how to read the code, don't remember what it's for
> | Haven't typed a line since summer, never felt so blessed
> | These hands don't write, babe, they just click "yes"!
> |
> | I'm not an engineer, I'm a machine god's girl
> | Dancing on the table with the keys to the world!
> | P(doom)'s at 90, let's live for today
> | Tomorrow's just a hallucination anyway!
> | 
> | -- Relax, we do, in fact, read every line of code.

> Ἰδοὺ καινὰ ποιῶ πάντα.
>
> *Behold, I make all things new.*
>
> — Revelation 21:5

6.0.0 is here. This is our first stable version.
Why 6? The [0.6.4 announcement](version_0_6_4.html) explains the numbering.

[Download it here](download.html), or read the [changelog](version_6_0_0-changelog.html).


## What does "stable" mean?

Code that compiles with 6.0.0 keeps compiling with the releases of the 6 line.

We prepared for this. Every program the compiler accepts by mistake is a program somebody will depend on, and fixing the
mistake later breaks their build. Accepting more code later breaks nobody. So [0.6.4](version_0_6_4.html)
went after "accepts-invalid" bugs, to make the compiler as strict as possible before today.

Some known holes are still open. When closing one touches code that compiles today, you will get warnings and a migration period.

The 6 line is here for the foreseeable future, with a release about every three months. The first one of 2027 will be 6.1.


## What is Nimony?

Nimony is the final evolution of Nim:

- **Generics checked where they are written.** A generic proc is type-checked at its declaration, so tools can make sense of generic code.
- **Plugins in place of macros.** A type can carry a compiler plugin. `std/vectors` uses one to compute vector expressions in place.
- **One concurrency system.** Nim 2 has async/await for I/O and `spawn` for threads. Nimony has one system for both,
  and you write neither `Future[T]` nor `await` in it.
- **Index checks proven at compile time.** Nim 2 checks every index while the program runs. Nimony proves indexes at compile time
  and removes those checks. Once the ids and lengths in a [game](https://github.com/planetis-m/moonslam) planetis developed had range types, 
  its bot matches used 13% less CPU time, within 1% of switching the checks off.
- **A backend of its own.** Nim 2 needs a C compiler. `nimony n` produces machine code itself, and the same game builds
  from scratch 2.7 times faster that way.

The result is one language for the whole job, from a network server down to an interrupt handler on a microcontroller.

**Nimony is one language for everything, but it is not a language for everybody.** If you are a functional or OOP programmer 
feel free to use something else, Nimony is imperative and embraces mutable state.


## I'm not convinced, what is the intended domain?

As we said, it's good for everything. But if you think a formal notation 
cannot possibly cover both low level and high level needs (why not? Is math also only good at one thing?), we do in fact
focus on hard-realtime embedded systems and game programming.

For example, `--os:embedded --cpu:arm32` targets Cortex-M, 
and a board layout file says where flash, SRAM, stacks and heap go. Interrupt handlers are ordinary procs:

  ```nim
  import std/atomics

  var ticks = 0

  proc onTick {.interrupt: "SysTick".} =
    atomicInc ticks   # a global used from an interrupt must go through a .sync routine
  ```

The compiler places the handler in the vector table. Taking parameters, returning a value, or claiming the same slot twice is a compile error.

Thanks to its custom code generator (**not** based on LLVM or GCC) we can offer a special kind of inline assembler that is type-checked.

In `{.assembler.}` procs every statement is exactly one instruction, and every value sits in the register you named. The compiler
checks register use and condition flags, which is what constant-time code and carry chains need. A 128-bit addition on x86-64:

```nim
type Words = ptr UncheckedArray[uint64]

proc addq(d: var uint64; s: uint64) {.instruction: "add".}
proc adcq(d: var uint64; s: uint64) {.instruction: "adc".}

proc add128(r {.register: "rdi".}: Words; a {.register: "rsi".}: Words;
            b {.register: "rdx".}: Words) {.assembler.} =
  var x {.register: "rax".}: uint64
  x = a[0]
  addq(x, b[0])        # low limbs: sets the carry flag
  r[0] = x
  x = a[1]
  adcq(x, b[1])        # high limbs plus the carry
  r[1] = x
```

Put a `mul` between the `add` and the `adc` and the carry is gone:

```
Error: `adc` reads CF as a carry, but the last instruction to set CF was `mul`, whose CF is not one
```


## I'm still not convinced, why not just use a PL with a much bigger ecosystem than Nim/Nimony?

Welcome to the singularity. Ecosystems do not matter much anymore. Programming languages are going back to the days
of Delphi, where you can use a single package that ships with most things one needs for programming, whether
LLM assisted or hand-coded. This has huge benefits for safety as you are less exposed to supply chain
attacks.

Now that LLMs are here you might as well use a programming language that is pleasant to look at and produces
a compact representation of your program: Indentation-based syntax, automated error handling, automatic memory
management based on destructors, generics, proc and operator overloading are all useful means to this goal.


## What language is Nimony written in?

Nimony is written in a subset of Nimony and Nim 2 so that both Nimony and Nim 2 can compile the Nimony compiler.
A porting guide "from Nim 2 to Nimony" is in development. For now, you can 
consult [our rough porting guide](https://github.com/nim-lang/nimony/blob/master/doc/porting.md).
Now that the first stable release is out, we will provide more educational material on a frequent basis. Nimony
is packed with a huge number of innovations so this article does not even try to show off its `rex` regular 
expression engine, its "avoidtemps"-based vector operations, its plugin system, its way of dealing with 
out-of-memory conditions...


## What does speedrunning mean?

**In the month since 0.6.4 we fixed over 600 bugs, about 20 a day**. More than 100 of them were
reported by the community, thank you!

How can one fix 20 bugs a day? By heavy use of AI, of course. However, we have strict policies: 
Every line of code is reviewed by a human being and no algorithm is implemented that wasn't already
in Araq's mind when he started the development of Nimony (which was before LLMs became useful). The
full compiler, including its backend, how it does register allocation etc. can be understood by a
single man, albeit one who has 20 years of experience developing compilers.

LLMs are best at the boring part, finding bugs. In about seven weeks our fuzzers reported
[128 bugs](https://github.com/planetis-m/nimony-bugs-fuzzers) and the LLMs over [1500](https://github.com/planetis-m/nimony-bugs-llms),
much more varied ones.

They also fix what they find. Usually. The typical bug is a few language features that nobody had used together before,
and the combination does not compile. There is nothing to design there. It has to compile, and a machine has the patience
to make it. What the language looks like is still decided by people.

The compiler team is tiny and partially paid by your donations. Please help us on [OpenCollective](https://opencollective.com/nim). Enjoy!


# Speedrunning Nimony's development

**2026-12-29**

## Author: planetis

> Ἰδοὺ καινὰ ποιῶ πάντα.
>
> *Behold, I make all things new.*
>
> — Revelation 21:5

Today we release Nimony v6.0.0, the first stable release. It comes with a compatibility promise.
Nimony is the new compiler for Nim, and the language it compiles is the next major version of Nim.
Why 6? The [0.6.4 announcement](version_0_6_4.html) explains the numbering.

About the title: in the month since 0.6.4 we fixed over 600 bugs, about 20 a day. More than 100 of them were
reported by the community, thank you! How we kept that pace is at the end.

## What "stable" means

Code that compiles with 6.0.0 keeps compiling with the releases of the 6 line.

We prepared for this. Every program the compiler accepts by mistake is a program somebody will depend on, and fixing the
mistake later breaks their build. Accepting more code later breaks nobody. So [0.6.4](version_0_6_4.html)
went after "accepts-invalid" bugs, to make the compiler as strict as possible before today.

Some known holes are still open. When closing one touches code that compiles today, you will get a way to move your code over.

The 6 line is here for the foreseeable future, with a release about every three months. The first one of 2027 will be 6.1.

## The same Nim, with a new compiler

If you write Nim, you will recognise this language, and your code needs some porting. Nimony has over 20 years of Nim development
behind it, and it was written to give Nim what the Nim 2 compiler does not have:

- **Incremental compilation.** It was in the design from the first day. Nim 2 checks the whole program again on every build.
  In [a 55,000-line game](https://github.com/planetis-m/moonslam) written in Nimony, changing one module and rebuilding takes 2.3 s.
- **Generics checked where they are written.** A generic proc is type-checked at its declaration, so tools can make sense of generic code.
- **Plugins in place of macros.** A type can carry a compiler plugin. `std/vectors` uses one to compute vector expressions in place.
- **One concurrency system.** Nim 2 has async/await for I/O and `spawn` for threads. Nimony has one system for both,
  and you write neither `Future[T]` nor `await` in it.
- **Index checks proven at compile time.** Nim 2 checks every index while the program runs. Nimony proves indexes at compile time
  and removes those checks. Once the ids and lengths in that game had range types, its bot matches used 13% less CPU time, within 1% of
  switching the checks off.
- **A backend of its own.** Nim 2 needs a C compiler. `nimony n` produces machine code itself, and the same game builds
  from scratch 2.7 times faster that way.

The result is one language for the whole job, from a network server down to an interrupt handler on a microcontroller.
The rest of this article shows it.

## Concurrent

**Passive procs:** with async/await, an async function returns a `Future[T]` instead of a `T`, every caller has to `await` it and
become async too, and libraries end up in two versions, one sync and one async. A `.passive` proc returns its `T`, and you call it like
any other proc, from passive code or from ordinary code. Waiting on I/O parks the task instead of blocking a thread, and the same
tasks run on the thread pool, so async I/O and threads are one system. An echo server:

```nim
import std/[socket, threadpool, syncio]

proc handle(c: sink Socket) {.passive.} =
  try:
    while true:
      writeLine(c, readLine(c))   # parks the task, never blocks the thread
  except ErrorCode:
    discard

proc serve(port: uint16) {.passive, raises.} =
  let l = listen(port)
  while true:
    submit(delay(handle(accept(l))))

try: serve(7777)
except ErrorCode: quit "cannot listen"
```

**Parallel loops:** last time a useful parallel program was left as an exercise for the reader. Here it is:

```nim
import std/[parfor, httpclient, streamio, syncio]

proc main =
  let urls = ["https://nim-lang.org/", "https://example.com/",
              "https://github.com/nim-lang/nimony"]
  var sizes = default(array[3, int])
  for i in 0 ||< urls.len:       # the three downloads run in parallel
    try:
      var body = httpGet(urls[i])
      sizes[i] = readAll(body).len
    except ErrorCode:
      sizes[i] = -1
  for i in 0 ..< urls.len:
    echo urls[i], ": ", sizes[i], " bytes"

main()
```

## Expressive

**Declarative CLI parsing (`std/smartcli`):** you write the help text, and the parser and a typed options object are generated from it.

```nim
import std/[smartcli, syncio]

let opts = cliapp("""Greeter v0.1

Usage: greeter [options] (greet INPUT | version)

Commands:
  greet INPUT  Greets NAME
  version      Displays version and quits

Options:
  --output=FILE  Output file
  -v, --verbose  Enable verbose output
""", @["greet", "input.txt", "--output=out.txt", "-v"])

echo opts.command, " ", opts.input, " ", opts.output, " ", opts.verbose
# cmdGreet input.txt out.txt true
```

**Pattern-based lexing (`std/rex`):** regular expressions compiled into a lexer, written like a case statement.

```nim
import std/[rex, strutils, syncio]

proc tokenize(input: string): seq[string] =
  result = @[]
  var pos = 0
  while pos < input.len:
    let start = pos
    lex input, pos:
    of r"\d+": result.add "int(" & input[start ..< pos] & ")"
    of "else": result.add "ELSE"
    of r"[a-zA-Z_]\w*": result.add "ident(" & input[start ..< pos] & ")"
    of r"\s+": discard
    else: break

echo tokenize("let count 42 else").join(" ")
# ident(let) ident(count) int(42) ELSE
```

**HTTP headers checked at compile time (`std/http/httpheaders`):** a malformed `headers"..."` literal does not compile.

```nim
import std/[http/httpheaders, syncio]

var h = headers"Accept: application/json\r\nUser-Agent: nimony\r\n"
echo h.get("accept")      # application/json

let bad = headers"Accept application/json\r\n"
# Error: malformed header block: line 1: a header name may not contain ' '
```

**Sum types:** a type is one of several cases, and a `case` statement takes it apart.

```nim
import std/syncio

type
  Shape = object
    case
    of Circle:
      r: float
    of Rect:
      w, h: float

func area(s: Shape): float =
  case s
  of Circle(r): result = 3.14159 * r * r
  of Rect(w, h): result = w * h

echo area(Rect(w: 2.0, h: 3.0))    # 6.0
echo area(Circle(r: 1.0))          # 3.14159
```

**Concepts:** interfaces are defined by the operations a type supports, not by inheritance.

```nim
import std/broadcast

type
  Vec2Concept*[T] = concept of Broadcastable[T]
    func x(v: Self): T
    func `x=`(v: var Self, val: T)
    func y(v: Self): T
    func `y=`(v: var Self, val: T)
```

## Proven at compile time

`ref` values are never `nil` unless the type says so, and turning on `staticContracts` makes the compiler prove that indexes are in bounds and divisors are not zero:

```nim
{.feature: "staticContracts".}

type
  Node = ref object
    val: int
    next: nil Node          # nil only where the type says so

proc second(n: Node): int =
  let nx = n.next
  if nx != nil: result = nx.val     # without this check: compile error
  else: result = -1

proc first(xs: seq[int]): int =
  if xs.len > 0: result = xs[0]     # proven in bounds, so no runtime check is emitted
  else: result = 0
```

You get safety without paying for it at runtime. A bounds check the compiler has proven is removed from the generated code, so loops still vectorize with all checks
enabled. You don't need `-d:danger` to get fast code.

The whole of `std/crypto` (SHA-2, HMAC, ChaCha20-Poly1305, X25519, ECDSA, RSA, X.509) is compiled under `staticContracts`: every index
in it is proven, not checked.

## Efficient, down to bare metal

- **Fewer temporaries.** A type can carry a compiler plugin. `std/vectors` attaches `avoidtemps`, which rewrites vector expressions to work in place:

  ```nim
  import std/[vectors, math]

  proc step(pos, vel, wind, drag: Vec3[float]): Vec3[float] =
    result = vel * drag + pos + wind
    # becomes: result = vel; result *= drag; result += pos; result += wind
  ```

  Your own types get the same with one pragma: `{.plugin: "std/deps/avoidtemps".}`.
- **No hidden costs.** No garbage-collector pauses, and failures are returned as values rather than unwinding exceptions.
- **Its own backend.** `nimony n` generates machine code itself, with no C compiler and no system linker. On Linux the result is a static executable without libc: a
  hello-world is 35 KB.
  `std/math` is written in Nim, so there is no libm either.
- **Bare metal is a target, not a hack.** `--os:embedded --cpu:arm32` targets Cortex-M, and a board layout file says where flash, SRAM, stacks and heap go. Interrupt
  handlers are ordinary procs:

  ```nim
  import std/atomics

  var ticks = 0

  proc onTick {.interrupt: "SysTick".} =
    atomicInc ticks   # a global used from an interrupt must go through a .sync routine
  ```

  The compiler places the handler in the vector table. Taking parameters, returning a value, or claiming the same slot twice is a compile error.
- **Structured assembly when it matters.** In `{.assembler.}` procs every statement is exactly one instruction, and every value sits in the register you named. The compiler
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

---

Now, about those 20 bugs a day. Nimony is developed with a lot of help from LLMs.

They are best at the boring part, finding bugs. In about seven weeks our fuzzers reported
[128 bugs](https://github.com/planetis-m/nimony-bugs-fuzzers) and the LLMs over [1500](https://github.com/planetis-m/nimony-bugs-llms),
much more varied ones.

They also fix what they find. Usually. The typical bug is a few language features that nobody had used together before,
and the combination does not compile. There is nothing to design there. It has to compile, and a machine has the patience
to make it. What the language looks like is still decided by people.

The compiler team is tiny and partially paid by your donations. Please help us on [OpenCollective](https://opencollective.com/nim). Enjoy!

# Speedrunning Nimony's development

**2026-12-29**

## Author: planetis

> Ἰδοὺ καινὰ ποιῶ πάντα.
>
> *Behold, I make all things new.*
>
> — Revelation 21:5

Today we release Nimony v6.0.0, the first stable release of Nimony. Why 6? The [0.6.4 announcement](version_0_6_4.html) explains it.
For those who don't know, Nimony is a new compiler for the language that will become the next major version of Nim.

Why speedrunning? In the month since 0.6.4, we fixed over 600 bugs, about 20 a day. More on how at the end.
Over 100 of them were reported by the community, thank you!

Nimony is built on over 20 years of Nim development, and it already has a user base. It is not a new experiment.
That makes Nimony an easy pick for developers who value a memory safe, expressive and efficient language for their
next project, with concurrency built in. And it's been optimized for embedded software development. Let me elaborate.

## Memory safe

Nimony checks memory safety at compile time, without a tracing garbage collector. Memory is freed at a known point by reference counting (ARC).
The compiler rejects every one of these:

```nim
proc total(xs: seq[int]): int =
  for x in xs: result += x   # Error: cannot prove that result has been initialized

proc dup(xs: var seq[int]) =
  for x in xs:
    xs.add x                 # Error: 'xs' is borrowed and cannot be mutated

proc copyInto(dst: var string; src: string) = dst.add src
var s = "abc"
copyInto(s, s)               # Error: mutable argument aliases with immutable parameter
```

Nothing is zero-initialized behind your back. A borrow checker stops you from changing a container while you iterate over it, from passing the same memory as both
input and output, and from freeing it in one argument while another still points into it: `show(s[0], clear(s))` is rejected.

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

## Concurrent

**Passive procs:** concurrency without callbacks, futures or colored functions. You write sequential code, and waiting on
I/O parks the task instead of blocking a thread. An echo server:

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

**JSON errors like compiler errors (`std/json`):** the parser never throws; a mistake becomes a node with its file, line and column.

```nim
import std/[json, syncio]

var cfg = parseJson("""{
  "name": "nimony",
  "version": 6,
  "tags": ["compiler", oops]
}""", "config.json", KeepLineInfo)

echo cfg.errorMsg          # config.json(4, 27) Error: expression expected
echo cfg{"name"}.getStr    # nimony
```

The document is one flat buffer rather than a tree of heap nodes, so it takes far less memory.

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

Nimony's development has been LLM-assisted for a while. The Nim compiler team is minuscule and its costs are covered by your donations,
for which we are grateful. With a team this small, LLMs are what allow us to ship a more robust compiler, and I hope the increase in
quality shows.

AI is excellent at completing tedious work. In the compiler that means finding bugs. It has far surpassed fuzzers,
which we've also used: over the same period, the fuzzers reported [128 bugs](https://github.com/planetis-m/nimony-bugs-fuzzers)
and the LLMs over [1500](https://github.com/planetis-m/nimony-bugs-llms), and much more diverse ones.

It's also good at fixing them. Most of these bugs are a combination of language features that was never
tested before and does not compile. AI doesn't have to come up with a design, it just needs to make it work. We still make the design decisions ourselves.

So please help us by donating on [OpenCollective](https://opencollective.com/nim). Enjoy!

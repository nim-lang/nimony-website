# Seven things to try in Nimony 6

**2027-01-01**

## Author: planetis

Nimony is the new compiler for Nim, and its language takes Nim a step further. This article shows seven of its features.

Nim 2 code needs some porting. The [porting guide](https://github.com/nim-lang/nimony/blob/master/doc/porting.md) covers that, including how to write code
that compiles with both, as Nimony's own source does.

The programs here were compiled and run with the released 6.0.0, so you can paste them and try. The timings are from one machine,
so trust the ratios more than the nanoseconds.


## 1. Write a lexer as a `case` statement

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

echo tokenize("let elsewhere 42 else").join(" ")
```

```
ident(let) ident(elsewhere) int(42) ELSE
```

The longest match wins, so `elsewhere` is an identifier and not the keyword `else` followed by `where`. When two patterns match the same text,
the first one wins, which is why `else` comes before the identifiers. All the patterns become one state machine while your program compiles,
so there is no regex engine in the binary.

`std/rex` also does ordinary matching and searching, in linear time: no input can make it backtrack for minutes. In return, patterns must not be ambiguous. This one is:

```nim
let word = re"\d+|\w+"
```

```
Error: ambiguous regular expression: at the start, the character `0` could belong
to either `\d` or `\w`. Rewrite the pattern so that the next character always decides
```

A digit is also a word character, so `\w+` is all you need here.


## 2. Let the compiler find the missing case

An object can be one of several things, and `case` takes it apart:

```nim
import std/syncio

type
  Card = object
    case
    of Pianos:
      count: int
    of Nap:
      minutes: int
    of Swap:
      a, b: string

proc play(c: Card): string =
  case c
  of Pianos(count): result = $count & " pianos fall from the sky"
  of Nap(minutes): result = "everybody sleeps for " & $minutes & " minutes"
  of Swap(a, b): result = a & " is now " & b & ", and " & b & " is not happy"

for c in [Pianos(count: 3), Nap(minutes: 20), Swap(a: "the king", b: "the jester")]:
  echo play(c)
```

```
3 pianos fall from the sky
everybody sleeps for 20 minutes
the king is now the jester, and the jester is not happy
```

Each card has only its own fields: a `Nap` has no `count`, and you cannot ask it for one. Add a fourth card, or forget a branch, and the compiler names
what is missing at every `case` without an `else`. This is the error without the `Nap` branch:

```
Error: not all cases are covered; missing: {Nap}
```


## 3. Extend the compiler with plugins

`lex` from the first section is not built into the compiler. It is a *plugin*: an ordinary Nim program. The compiler builds it, gives it a piece of your code
as a tree, and gets another tree back. Libraries use this to check things the compiler knows nothing about.
[dokime](https://github.com/planetis-m/dokime) checks SQL against your real database schema. Ask for `nmae` instead of `name` and the program does not build:

```
Error: dokime: no such column: nmae
```

A plugin can also belong to a type and improve the code that uses it. For a `Signal` that holds 1024 floats, you write the formula:

```nim
result = dry * gain + wet + hum
```

With the pragma `{.plugin: "std/deps/avoidtemps".}` on the type, the compiler gets the version without temporary copies:

```nim
result = dry
result *= gain
result += wet
result += hum
```

That took the line from 270 ns to 190 ns. To write a plugin yourself, start with the [small recipes](https://github.com/nim-lang/nimony/blob/master/doc/plugin_recipes.md).


## 4. Catch the write that gets lost

This adds a node to a list and links to it:

```nim
type
  Node = object
    next: int
  List = object
    nodes: seq[Node]

proc newNode(l: var List): int =
  l.nodes.add Node(next: -1)
  result = l.nodes.len - 1

proc append(l: var List; at: int) =
  l.nodes[at].next = l.newNode()
```

There is a trap in `append`. `newNode` grows the seq, and growing can move it to a new place in memory. If the address of `l.nodes[at]` was taken before that,
the link is written to the old place and lost.

Nimony does not compile it:

```
Error: the right-hand side may mutate 'l', which the destination's address was taken from;
assign the right-hand side to a temporary first
```

The fix is what the message says:

```nim
let fresh = l.newNode()
l.nodes[at].next = fresh
```

The rule behind this error: while something is using a location, nothing may change that location or anything that contains it. Here the assignment is using
`l.nodes[at]`, and `newNode` wants to change `l`. The same holds for a `for` loop and the seq it walks over. Other fields stay free:

```nim
for x in c.elements:
  c.name = "new"         # fine, a different field
  c.elements.add x       # Error: 'c' is borrowed and cannot be mutated
```

The manual has [the full rules](language.html#borrow-checking).


## 5. Prove the index, drop the check

Nimony drops a bounds check when it can prove that the index is in range. Most proofs come from code you would write anyway:

```nim
proc addCol(a, b: seq[int32]; r: var seq[int32]) =
  if a.len < r.len or b.len < r.len: return    # proves a[i] and b[i]
  for i in 0 ..< r.len:
    r[i] = a[i] + b[i]
```

A loop without checks can become SIMD. Adding 4096 numbers this way takes 175 ns. Without the `if` line, `a[i]` and `b[i]` are checked on every pass, and it takes 950 ns.

A range type carries the proof with it, so nobody has to test the index again:

```nim
type
  UnitId = range[0..63]
  World = object
    health: array[64, int]

func hurt(w: var World; u: UnitId) =
  dec w.health[u]                 # proven by the type
```

And `requires` hands the job to the caller:

```nim
func at(s: string; i: int): char {.requires: 0 <= i and i < s.len.} =
  s[i]

func first(s: string): char =
  if s.len > 0: at(s, 0)          # proven by the `if`
  else: '\0'
```

Whatever can't be proven keeps its check at run time. Put `{.feature: "staticContracts".}` at the top of a module, and anything unproven becomes a compile error instead.
Call `at(s, 1)` without a guard and you get:

```
Error: cannot prove contract: 0 <= i and i < len(s)
```

Mostly by using range types, 40 bot matches in [Moonslam](https://github.com/planetis-m/moonslam), a game written in Nimony, went from 6.43 s to 5.58 s of CPU time.
With bounds checks turned off, they take 5.53 s.


## 6. Pause a proc and continue it later

A `.passive` proc can stop in the middle and continue later. It still reads like ordinary code, from top to bottom. The standard library uses this for I/O:
while a proc waits for a socket, its thread does something else. So a connection does not need a thread of its own: an echo server written that way served 200 open connections with 14 threads.

You can also decide yourself when such a proc continues. `delay()` gives you "the rest of this code, from here on" as a value, and `suspend()` stops the proc.
Whoever holds the value decides when the story continues.

Here is a ruler who wants to abdicate, and an heir who has heard about it. `wake` and `main` at the end only feed in the events:

```nim
import std/syncio

type
  Ui = object
    onClick, onTick: Continuation    # who is waiting for what
    button: string

proc pause(slot: ptr Continuation) {.passive.} =
  slot[] = delay()                   # how to continue from here
  suspend()

proc ask(ui: ptr Ui; question: string): bool {.passive.} =
  echo "[ ", question, " ]"
  pause addr ui.onClick
  result = ui.button == "yes"

proc abdicate(ui: ptr Ui) {.passive.} =
  if ask(ui, "Put down the crown?") and
      ask(ui, "There is only one. Go on?") and
      not ask(ui, "Would you rather keep it?"):
    echo "The throne is empty."
  else:
    echo "Long live the crown!"

proc heir(ui: ptr Ui) {.passive.} =
  for deed in ["looks up", "tries on a paper crown", "practises waving"]:
    pause addr ui.onTick
    echo "      (the heir ", deed, ")"

proc wake(c: Continuation) =
  var c = c
  while not stopping(c): c = advance(c)

proc main =
  var ui = default(Ui)
  wake(delay abdicate(addr ui))
  wake(delay heir(addr ui))
  for event in ["tick", "yes", "tick", "tick", "yes", "yes"]:
    if event == "tick":
      wake ui.onTick
    else:
      echo "> ", event
      ui.button = event
      wake ui.onClick

main()
```

```
[ Put down the crown? ]
      (the heir looks up)
> yes
[ There is only one. Go on? ]
      (the heir tries on a paper crown)
      (the heir practises waving)
> yes
[ Would you rather keep it? ]
> yes
Long live the crown!
```

Look at `abdicate`. It asks three questions in the middle of an `if`, and it stops at each one until somebody clicks.
Meanwhile the heir goes on practising at their own pace. Neither knows about the other, and everything runs on one thread.

A dialog box is then just a call that returns a `bool`. There is a
[design for `std/ui`](https://github.com/nim-lang/nimony/issues/3213) built on this idea. It is only a design so far, and comments are welcome.


## 7. Survive running out of memory

An allocation can fail. In Nimony you can ask whether it did, and carry on:

```nim
import std/syncio

proc page(size: int): string =
  let body = newString(size)
  if isOom(body): result = "503 too big"
  else: result = "200 ok"

echo page(1_000)
echo page(64_000_000)
echo page(1_000)
```

You don't need to fill up your machine to test it. Two switches give the program a 1 MB heap that refuses what does not fit:

```
$ nimony c -r -d:nimMaxHeap=1 -d:nimHardenOutOfMem page.nim
200 ok
503 too big
200 ok
```

Creating a `ref` can fail too: in a `.raises` proc, it raises `OutOfMemError`. That is a plain enum value, so raising it needs no memory.

You don't have to check every string or seq. `threadOutOfMem()` tells you whether such an allocation has failed in this thread, so a server can do its work first
and check once at the end.

Araq explains why errors work this way in [Nimony: Design principles](https://nim-lang.org/araq/nimony.html).


## Try it

[Download 6.0.0](download.html), unpack it and put `bin/` on your `PATH`. `nimony n -r file.nim` does not even need a C compiler.

If something here does not work for you, please [tell us](https://github.com/nim-lang/nimony/issues).

Each of these features deserves an article of its own. Which one do you want to read first?

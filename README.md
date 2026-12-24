<h1 align="center">
    llvm.art
</h1>

<p align="center">
     <i>LLVM for Arturo</i>
     <br><br>
     <img src="https://img.shields.io/github/license/drkameleon/llvm.art?style=for-the-badge">
    <a href="https://github.com/arturo-lang/arturo" style="text-decoration: none; display: inline-block;"><img src="https://img.shields.io/badge/language-Arturo-6A156B.svg?style=for-the-badge" alt="Language"/></a>
    <a href="https://github.com/drkameleon/llvm.art/actions/workflows/ci.yml" style="text-decoration: none; display: inline-block;"><img src="https://img.shields.io/github/actions/workflow/status/drkameleon/llvm.art/ci.yml?branch=main&label=tests&style=for-the-badge" alt="Tests"/></a>
</p>

---

<!--ts-->

* [What does this package do?](#what-does-this-package-do)
* [How do I use it?](#how-do-i-use-it)
   - [Writing IR](#writing-ir)
   - [Types](#types)
   - [Values](#values)
   - [Instructions](#instructions)
   - [When there's no word for it](#when-theres-no-word-for-it)
   - [Running it](#running-it)
   - [Writing a program, bit by bit](#writing-a-program-bit-by-bit)
   - [Compiled functions](#compiled-functions)
   - [LLVM, as it is](#llvm-as-it-is)
* [Examples](#examples)
* [Testing](#testing)
* [License](#license)

<!--te-->

---

### What does this package do?

Four things, one on top of the other:

- it **compiles plain Arturo functions** - with numbers & blocks of them: the same code, the same results & up to a hundred times faster
- it **writes LLVM IR** - any of it. LLVM itself isn't needed for that: it's just text
- it takes that text & **optimizes it, runs it right away** - as if it was any other Arturo function - or makes object files & executables out of it
- it gives you **LLVM's own C API** - all of it, for any version from 18 on - for whatever else you may need

```arturo
import 'llvm!

p: irProgram "sample"

f: irFunction p "area" :i64 [w :i64 h :i64]
irReturn f irBinary f "mul" irParam f 'w irParam f 'h

sample: program p!
native: sample\run!
print native\area 6 7           ; 42
```

And this is what `irCode p` looks like:

```llvm
define i64 @"area"(i64 %"w", i64 %"h") {
entry:
  %t1 = mul i64 %"w", %"h"
  ret i64 %t1
}
```

### How do I use it?

#### Writing IR

A program has functions, a function has blocks, and instructions go at the end of the last block that was started:

```arturo
f: irFunction p "larger" :i64 [a :i64 b :i64]
[a b]: @[irParam f 'a irParam f 'b]

yes: irLabel f "yes"
no: irLabel f "no"

irBranch f irCompare f "sgt" a b yes no
irAt f yes
irReturn f a
irAt f no
irReturn f b
```

Once it's done, `irCode p` is its text, `irSave p "file.ll"` writes it to a file - and `irBuild p "name" []` makes an executable out of it, with `clang` (along with any other C or IR files, in the block). What it gives back is whatever went wrong: an empty string, if nothing did.

Mistakes - two different types, a block without an end, a wrong argument - are found as soon as you make them.

#### Types

They are the ones you already know from `foreign` & `define`:

| Type | In LLVM |
|---|---|
| `:i8` `:i16` `:i32` `:i64` (& `:u8`...) | `i8` `i16` `i32` `i64` |
| `:f32` `:f64` | `float` `double` |
| `:logical` `:pointer` `:nothing` | `i1` `ptr` `void` |
| `[4 :i32]` | `[4 x i32]` |
| `[x :i32 y :f64]` | `{ i32, double }` |
| `irStruct p "point" [x :i32 y :f64]` | `%"point"` |
| `irVector 4 :f32` | `<4 x float>` |
| `irInteger 128` | `i128` |
| `"x86_fp80"` | whatever you've written |

And names of your own: after a `set irNames "*node" "ptr"`, `"*node"` is just another type.

#### Values

- `irConst 42`, `irConst 1.5`, `irConst true`, `irConst null`
- `irConstAs :u8 65`, `irConstAs [3 :f32] [1 2.5 4]` - or `irConstAs [100 :i32] null`, for all zeros
- `irText p "hello"`, `irGlobal p "counter" :i64 0`, `irFixed p "limit" :i64 100`, `irExternal p "environ" :pointer`
- `irParam f 'name`, `irAddress p "function"`

#### Instructions

| What | Words |
|---|---|
| numbers | `irBinary` `irUnary` `irCompare` `irCast` `irSelect` |
| memory | `irVariable` `irAllocate` `irLoad` `irStore` `irField` `irItem` `irOffset` `irPointing` |
| inside a value | `irExtract` `irInsert` `irShuffle` |
| calls | `irDeclare` `irCall` `irCallPointer` `irVariadic` |
| blocks | `irLabel` `irAt` `irJump` `irBranch` `irSwitch` `irPhi` `irFrom` `irReturn` `irUnreachable` |
| exceptions | `irInvoke` `irLanding` `irResume` |
| threads | `irAtomic` `irExchange` `irFence` |
| debuggers | `irSource` `irPlace` `irWatch` |

The operation goes by the name it has in LLVM - along with its flags, if any: `irBinary f "add nsw" a b`, `irCompare f "slt" a b`, `irCast f "sext" v :i64`.

#### When there's no word for it

Anything else LLVM has, can be written as it is:

```arturo
v: irRaw f :i64 "call i64 asm \"rdtsc\", \"=A\"()"
irLine p "@answer = thread_local global i32 42"
irNote p "!{!\"metadata\"}"       ; => "!0": how to refer to it
f\attributes: "nounwind alwaysinline"
f\linkage: "internal"
```

#### For debuggers

Say where each thing comes from - & a debugger will show *your* code, whatever language that is: with its lines, its functions & its variables.

```arturo
p: irProgram "demo"
irSource p "demo.toy" "/home/me"        ; first: the file (& the folder it's in)

f: irFunction p "double" :i64 [n :i64]
irPlace f 1 1                           ; from here on, we're at line 1, column 1
n: irVariable f :i64
irStore f (irParam f 'n) n
irWatch f "n" n                         ; a variable that should be shown

irPlace f 2 5
irReturn f irBinary f "mul" irLoad f n irConst 2
```

With `irBuild`, the executable is ready for `lldb` or `gdb`. Functions from many files? One more `irSource`, before the ones of each file. And without any, `irPlace` & `irWatch` do nothing: so, a compiler may always call them.

#### Running it

From here on, libLLVM has to be installed (if it's not, the error will tell you how).

A `program` is made from our own IR, from text, or from bitcode - and it's checked right away: if there's something wrong in there, you'll know what & where.

```arturo
demo: program {
    define i64 @square(i64 %n) {
        %r = mul i64 %n, %n
        ret i64 %r
    }
}!

demo\optimize                   ; or: demo\optimizeWith 3
native: demo\run!
print native\square 7           ; 49

demo\write "square.o"           ; or: .ll .bc .s
demo\write.for: "aarch64-linux-gnu" "square-arm.o"
```

| Method | What it does |
|---|---|
| `optimize` `optimizeWith` | make it faster: up to some level (0 to 3), or with LLVM's own passes: `"mem2reg,instcombine"` |
| `run` `runWith` | compile it & get its functions, ready to be called. What it calls itself can be anything in C's library - or functions of ours: `demo\runWith #[ask: callback [n :i64] :i64 function [n][ n * 3 ]]`. From another library? `demo\runWith.from: "sqlite3" #[]` |
| `write` | to a file: IR, bitcode, assembly or an object file - for this machine, or for another one (`.for`) |
| `build` | an executable (with the C compiler that's around, along with any other files: `.with`) |
| `ir` `functions` | what's in there |
| `close` | let go of it |

#### Writing a program, bit by bit

Start with a name, instead of its IR - then, add as many `routine`s as you want. Whatever is in them works like any number: every operation is one more instruction.

```arturo
demo: program 'demo!

f: demo\routine 'fib [n :i64] :i64!
n: f\param 'n!
f\given n\is '< 2 $[] -> f\give n
f\give (f\call 'fib @[n - 1]) + f\call 'fib @[n - 2]

native: demo\run!
print native\fib 30             ; 832040
```

With variables & loops:

```arturo
f: demo\routine 'total [xs :pointer count :i64] :f64!
xs: f\param.to: :f64 'xs!
count: f\param 'count!

i: f\variable :i64 0!
sum: f\variable :f64 0!
f\repeat $[] -> i\is '< count $[] [
    sum\become sum + xs\at i
    i\become i + 1
]
f\give sum
```

| In a routine | |
|---|---|
| `param` `number` `text` | a parameter, a constant, a text |
| `variable` `room` | something that can change (with `become`); room in memory, for many of them |
| `given` `either` `repeat` | if, if/else & while - with what to do, as a function: `$[] -> ...` |
| `call` | another routine, or anything that the program `uses`: `demo\uses 'printf [:string ...] :i32` |
| `give` | return (`null`: nothing) |
| `raw` | any other instruction, as LLVM has it |
| `place` `watch` | for debuggers: where what follows comes from (line & column) & which variables to show - after a `demo\source "demo.toy"` |

| On a value | |
|---|---|
| `+ - * / % //` `neg` | what they always do (the value goes first: `x + 1`, not `1 + x`) |
| `is` | compare: `x\is '< y` |
| `as` | to another type: `x\as :f64` |
| `at` `put` | what's in memory, so many items after a pointer: `xs\at i`, `xs\put i x` |
| `op` | any other operation, by its name in LLVM: `x\op 'xor y` |

Just remember the `!`, for whatever you're going to ask something of: as always in Arturo, when it's made while the code is running.

#### Compiled functions

Plain Arturo, made native:

```arturo
import "llvm/compiled"!

native: compiled [
    fib: function [n :integer][
        if n < 2 -> return n
        (fib n - 1) + fib n - 2
    ]
]!

print native\fib 32             ; 2178309
```

**The same result as always - or an error.** Never something else: e.g. the machine's integers have 64 bits & then start over; here, that's an error (Arturo would go on with a big number).

- **values**: `:integer`, `:floating`, `:logical` & blocks of numbers (below). Parameters need a type; for everything else, it's found out
- **functions** may call themselves & each other - & what's outside, if they know about it (below)
- **code**: `if` `unless` `switch` `(x)? -> a -> b` `c ? -> a -> b` `while` `loop a..b` (`loop 1.. .step: 2 b` & `loop 1..3 []`, too) `loop xs` (& `.with`) `break` `continue` `return`, `x: ...`, `x: <= ...`, `inc 'x`, `'x + 1`, pipes (`n | mul 3 | add 1`)
- **words**: the operators (& their names), `and? or? xor? not? nand? nor? xnor?` (with values or blocks: `and? n > 1 [n < 10]`), `neg inc dec abs zero? positive? negative? even? odd?`, `floor ceil round sqrt exp ln sin cos tan` (& co.), `and or xor not shl shr`, `to :integer` `to :floating`, `pi` `epsilon`

Anything else? You'll know when it's being compiled, not when it's called.

**Blocks** have just one kind of number in them, & their type says which:

```arturo
native: compiled [
    smooth: function [given [:floating] times :integer][
        xs: new given
        loop 1..times 't [
            loop 1..(size xs) - 2 'i ->
                xs\[i]: (xs\[i - 1] + xs\[i] + xs\[i + 1]) // 3
        ]
        xs
    ]
]!

print native\smooth [0.0 0.0 9.0 0.0 0.0] 1     ; 0.0 3.0 4.0 1.3333333333333333 0.0
```

- **making them**: `[1 2 3]` `@[a b]` `@a..b` `[]` `array.of: n x` `new xs` `xs ++ x` `xs ++ ys`
- **looking into them**: `xs\0` `xs\[i]` `get` `first` `last` `size` `empty?` - past the end? It's an error
- **changing them**: `xs\[i]: x` `set` `'xs ++ x` - but not those that were given to us: start with a `new` one
- **all at once**: `loop` `map` `select` `filter` `fold` (& `.seed`) `sum` `product` `max` `min` - `map` & co. take a range, too

What you pass - & what you get - is a copy. So, it makes sense when there's some real work to do: for a plain `sum`, Arturo's own is faster.

**Functions of C** are written as always, with `foreign` - so, the code is still plain Arturo. They take numbers & blocks of them (a copy) & are called directly, at full speed:

```arturo
native: compiled [
    hypot: foreign 'hypot [x :f64 y :f64] :f64
    far: function [x :floating y :floating][ 1 + hypot x y ]
]!

print native\far 3.0 4.0         ; 6.0
```

**Functions of Arturo** can do anything: here, we only have to say what each one takes & what it gives back. If there's an error, it stops everything - & you get it:

```arturo
report: function [done total][ print [done "of" total] ]

native: compiled.with: [report [done :integer total :integer] :nothing] [
    work: function [times :integer][
        result: 0
        loop 1..times 'i [
            result: result + i ^ 2
            if zero? i % 1000 -> report i times
        ]
        result
    ]
]!

print native\work 3000          ; 1000 of 3000, 2000 of 3000, 3000 of 3000 & 9004500500
```

#### LLVM, as it is

Only for those who ask for it:

```arturo
import "llvm/native"!

print [llvm\major llvm\minor]

context: llvm\contextCreate
module_: llvm\moduleCreateWithNameInContext "demo" context
```

Every function in LLVM's C headers is there, under the same name - without the `LLVM`, and in camelCase. And so are its constants: `LLVMIntSLT`, of `LLVMIntPredicate`, is `llvm\intPredicate\slt`.

- an argument LLVM writes to, is a quoted one: `llvm\parseIRInContext context buffer 'module_ 'message`
- a text you have to dispose of, is a `:pointer`: get it with `to :string`, and then `llvm\disposeMessage` it
- a function that's not in the version you have, is an error - but only when you call it

### Examples

- [hello.art](examples/hello.art): an executable, from scratch
- [fib.art](examples/fib.art): the same function, in Arturo & compiled - and how long each one takes
- [brainfuck.art](examples/brainfuck.art): a real compiler, in a page
- [mandelbrot.art](examples/mandelbrot.art): the same code, as it is & compiled
- [primes.art](examples/primes.art): the same, with blocks of numbers
- [language.art](examples/language.art): a small language - from its code to machine code, in a few lines

### Testing

First, `arturo tests/install.art` - and then, any of the others:

```
arturo tests/install.art            # this very folder, as a package
arturo tests/check.art              # IR
arturo tests/instructions.art       # all of LLVM's instructions, checked by LLVM
arturo tests/native.art             # LLVM, as it is
arturo tests/program.art            # programs: optimized, run & written
arturo tests/routine.art            # routines: written bit by bit
arturo tests/compiled.art           # compiled functions: the same results
arturo tests/examples.art
arturo tests/missing.art            # (where there's no LLVM)
```

They all run on every push: on Linux (amd64 & arm64) and macOS (Apple Silicon & Intel), with the latest Arturo release & LLVM 18 or newer - and, on Linux, without any LLVM at all.

`src/native/bindings.art` & `src/native/constants.art` are written by `tools/bindings.art`, from LLVM's own headers.

### License

MIT License

Copyright (c) 2026 Yanis Zafirópulos

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

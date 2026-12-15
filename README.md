![Llama Language Banner](banner.png)

# Llama Language and Compiler
Custom made language and compiler, originally created for Silicon Mac (But support for Intel Macs, Windows, and Linux may come at some point in the future).

This is a small and low level language that compiles straight into native Apple Silicon (ARM64) machine code. It has **NO** garbage collector pauses, or any dependencies apart from MacOS itself.

Bellow is an example snippet of code as a reference:

```llama
! Hello World
name: "user"
message: "Hello, " ++ name ++ "."
@print(message)

! Prints "counting..." three times.
! Note that @print takes in a string / byte buffer in ASCII.
! To print a value, insert "library/utils.lla" and use its `int_to_str` function.
i: 0
while i < 3:
    @print("counting...")
    i + 1
```

Here is a demo program (Conway's Game of Life) created using this:


![Game of Life](examples/game-of-life.gif)


## Features

- Compiles straight to ARM64 assembly and linked with `clang` (no interpreter)
- Typed numerics (`Byte`, `Short`, `Int`, `Long`, `Float`, `Double`) and byte buffers / strings
- Automatic memory management for buffers (references counted, no manual `free` needed)
- Functions with by value and by reference (`_param`) arguments
- Thunks: variables with instructions / calculations on how to build them, only executed when needed
- Double clickable `.app` bundles with a custom icon (`%app_bundle%`, `%icon "..."%`)
- Plugin style drivers (More may be coming in the future)
- Premade drivers for windows, keyboard, mouse, audio, files, timing and command line arguments

## Requirements

- MacOS (Apple Silicon)
- Xcode Command Line Tools: `xcode-select --install` (needs `clang` to assemble and link your programs)

## Installation

1. Download the latest release from the **Releases** page and unzip it.

2. MacOS quarantines downloaded executables so you will need to allow it once:

   ```bash
   xattr -d com.apple.quarantine llama
   ```

3. Check to make sure that it works:

   ```bash
   llama examples/hello.lla -o hello
   ./hello
   ```
   
   (Note: If the compiler `llama` is not executable, try running `chmod +x llama`)

## How to use

make sure your current directory is inside your project folder, with llama, drivers / runtime and libraries.

```bash
llama <input_file> [-o <output>]
```

A program starting with `%app_bundle%` produces a double clickable `.app` with no Terminal window.
You can also give it a custom icon with `%icon "icon.png"%`.

## The Language

```llama
! Variables are typed by their value. The [Type] picks the exact type
count: 10[Int]
ratio: 2.5[Double]
buffer:   0[256]           ! 256 zero bytes
text:  "Hello"             ! string / byte buffer (ASCII)

! Expressions evaluate strictly left to right (there is NO operator priority)
total: count + 5 * 2 ! is the same as `total: (count + 5) * 2`
count + 1                  ! a standalone expression changes its leftmost variable

! Chained conditions must go in parentheses and blocks are indented
(count > 5) && (total < 100):
    @print("big")

! Functions. A leading underscore (`_`) means "pass by reference"
add_to(_target, amount):
    _target + amount

add_to(count, 5[Int])
```

Sample programs are in **[examples/](examples/)**.
Tutorials on the language can be found on my YouTube channel: **[@McFayden09](https://www.youtube.com/@McFayden09)**.

## Contents

```text
llama                  the compiler
runtime.a              runtime support put into every program (memory manager, exit, etc.)
llama.cotsyntax        syntax file for the CotEditor MacOS file and coding editor
README.md              README file
drivers/               @call drivers: built archives (.a) and manifests (.ma).
library/               ready-made Llama scripts you can use (`insert "library/..."`)
examples/              example programs
licenses/              licenses
```

plus your own scripts and project files as you add to it.

## Licensing

Llama uses two licenses so that **everything you build with it is yours**:

| What | License |
|---|---|
| The compiler (`llama`) | Free to use including commercially. It is not open source. See [LICENSE](LICENSE). |
| Runtime, drivers, library, examples, docs | [zlib license](LICENSE-RUNTIME): use, modify and redistribute freely |
| Programs you compile | They are **Yours!** No fee, attribution or restrictions from this project |

The runtime and drivers are linked into your programs, their permissive license means you can sell or distribute those programs without any obligation to this project.

The compiler executable contains components of GraalVM Community Edition and OpenJDK (GPLv2 with the Classpath Exception). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Llama in banner photo credit: https://unsplash.com/photos/a-group-of-llamas-in-a-grassy-field-lSrklHUlyL0

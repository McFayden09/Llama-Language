![Llama Language Banner](banner.png)

# Llama Language and Compiler

**Version 2.2.1**

Custom made language and compiler, now with support for MacOS and Windows. **Zero dependancies and single file executables!** The compiler produces custom bytecode and injects it into a small and lightweight VM for every app which allows it to run independently on any computer with the right operating system.

Support for **macOS (Silicon and Intel)** and **Windows (x86-64)**. The compiler has a copy of the full VM for each platform, allowing you to build applications for other platforms (e.g. On a Mac -> produce Windows exe, vice versa).

Bellow is an example snippet of llama code as a reference:

```llama
! Hello World
name: "user"
message: "Hello, " ++ name ++ "."
@print(message ++ "\n")

! Prints "counting..." three times.
! To print a value, insert "library/utils.lla" and use its `int_to_str` function.
i: 0
while i < 3:
    @print("counting...\n")
    i + 1
```

Here is a demo program (Conway's Game of Life) created using this:


![Game of Life](examples/game-of-life.gif)


## Features (some of them)

- Zero-dependency single-file executables, the compiled programs from Llama Compiler are standalone, so nothing else is needed. Share with your friends freely!
- Typed numerics (`Byte`, `Short`, `Int`, `Long`, `Float`, `Double`) and byte buffers / strings.
- Local and global variable separation to prevent name clashes across many scripts
- Automatic memory management for buffers (references counted, no manual `free` needed).
- Functions with by value and by reference (`_param`) arguments. So you can either pass a variable as a copy, or pass a reference to the original allowing a function to modify it directly. 
- Thunks: variables with instructions / calculations on how to build them, only executed when needed.
- `if`, `else if`, `else` conditional blocks, `true` / `false` literals and fill-initialized buffers (`buf: 23[4]` = four bytes of 23).
- GUI Window input with a key-code table the same on all platforms (`@key`) and terminal input (`@keyboard`).
- Double-clickable `.app` bundles or Windows GUI apps with a custom icon (`--app_mode`, `--icon`).
- Windows, keyboard, mouse, audio, files, timing and command-line-argument drivers built in.
- Cross-platform building with `--platform macos` / `--platform windows` from either compiler, so you can still produce windows exes from a mac, or mac executables from windows. No platform boundaries!

## Requirements

- Either MacOS (both Silicon or Intel, MacOS 11 Big Sur or newer) or Windows (x86_64, but Prism on ARM can translate)

Windows users: download the **Windows package**
MacOS users: download the **MacOS package** (universal executable that can run on both Intel and Silicon)

## Installation

1. Download the latest release from the **Releases** page and unzip it.

2. If you are on MacOS, it can quarantine downloaded executables so you might need to allow it once with this:

```bash
   xattr -d com.apple.quarantine llama
```

Or if you are on Windows, SmartScreen may warn about the unsigned compiler or produced programs the first time so just press "Run anyway".
You may need to add the compiler as an exception on your anti virus software if it blocked it, due to it containing embedded executables (The VMs).

3. Check to make sure that it works:

MacOS:
```bash
   ./llama examples/hello.lla hello
   ./hello
```
Windows:
```text
   llama examples/hello.lla hello
   hello.exe
```

(Note: If the compiler `llama` is not executable on MacOS, try running `chmod +x llama`)

## How to use

```text
Usage: llama [input_file] [output] [options]

  output: single-file program (default is the inputs name)

  options:
    --platform [macos or windows]  target platform (default is this computer)
    --app_mode                     On macOS wraps the program in a .app bundle
                                   and on Windows builds a GUI-subsystem exe
                                   (@print outputs suppressed)
    --icon [path.png]              icon for the app
    --version                      print the compiler version and exit
```

Without `--app_mode` the program keeps the terminal output and GUI
`--app_mode` works on both platforms almost identically.
Note: the input icon must be a square png 256px or smaller, and 8 bit color.

If building a MacOS Application from Windows, note these limitations:
Icon conversion (.icns) needs macOS tools and is skipped with a warning.
The execute bit also cannot be set from Windows, so to make it executable, from a Mac follow these steps:
1. If it is an app (app_mode), run `chmod +x <name.app>/Contents/MacOS/<name>`.
2. If it is not an app, run `chmod +x name`.
  
Examples:

```bash
   ./llama my_game.lla my_game                              ! terminal output and window(s)
   ./llama my_game.lla my_game --app_mode                   ! .app on macOS and no terminal on Windows (GUI only)
   ./llama my_game.lla my_game --app_mode --icon logo.png   ! with an icon
   ./llama my_game.lla my_game.exe --platform windows       ! Windows exe
   ./llama my_game.lla my_game.exe --platform macos         ! MacOS executable
```

But default, platform is set to your current platform unless specified like what is shown above.
On windows just use `llama my_game.lla ...` as is, don't use `./llama` (MacOS).

## The Language

```llama
! Variables are typed by their value. The [Type] allows you to enter the type
count: 10[Int]
ratio: 2.5[Double]
buffer:   0[256]           ! 256 zero bytes
filled:   23[4]            ! 4 bytes, every byte = 23 (v2.2.0)
text:  "Hello"             ! string / byte buffer (ASCII)
flag:    true              ! true / false literals (v2.2.0)

! Expressions are calculated left to right (there is NO operator priority), so use brackets if needed
total: count + 5 * 2 ! is the same as `total: (count + 5) * 2`
count + 1                  ! a standalone expression changes its leftmost variable

! `if` and `else` chain. Chained conditions must go in brackets.
if (count > 5) && (total < 100):
    @print("big\n")
else:
    @print("small\n")

! Functions. A leading underscore (`_`) means "pass by reference"
add_to(_target, amount):
    _target + amount

add_to(count, 5[Int])

! Inside functions, `name: value` modifies the named variable which includes global variables.
! `local name: value` forces a body local variable to be created and at a file root it makes it private to that file (so inserting that script from another file will make those variables hidden)
local my_local: 3[Int]
! This is only available to this file, and no other scripts can interfere or clash with it. 
```

Sample programs are in **[examples/](examples/)**.
Tutorials on the language can be found on my YouTube channel: **[@McFayden09](https://www.youtube.com/@McFayden09)**.

## Contents

```text
llama or llama.exe            the compiler                        
MacOS Only: llama.cotsyntax   syntax file for the CotEditor MacOS file and coding editor

library/                      ready-made Llama scripts and functions you can use (insert "library/...")
examples/                     example programs
README.md                     README file (the one you are currently reading)
LICENSE                       the license / EULA file
drivers.md                    list of all the @ drivers (inputs, outputs, use case)
```

plus your own scripts and project files as you add to it.

## Licensing

Everything is in one license file here: [LICENSE](LICENSE)
Everything you build with Llama is yours! No credit is needed, but I would be grateful if you did include.

| What | License |
|---|---|
| The compiler (`llama`) | Free to use including commercially. It is not open source. |
| Runtime, drivers, VM, library, examples and the documentation | zlib license: use, modify and redistribute freely |
| Programs you compile | Yours! Including the injected VM, runtime and driver code so there is no fee, attribution or restrictions required from this project |

The runtime, drivers and VM are compiled into the programs the compiler outputs so that means their permissive license
allows you to sell or distribute the outputted compiled programs without any restrictions from this project.

The compiler and the virtual machines have no third party code in them so they need nothing installed on the user's machine.

Llama in banner photo credit: https://unsplash.com/photos/a-group-of-llamas-in-a-grassy-field-lSrklHUlyL0
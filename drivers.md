# Llama Drivers

Drivers are built-in operations called with `@name(...)`. They connect a program
to the operating system: printing, windows, input, files, audio, timing and
command-line arguments. Every program and OS has all drivers available, 
but `--app_mode` suppresses console printing, however it does not remove those drivers
so you wont get an error. Driver behavior can vary a bit between Operating Systems, but I've
tried to keep them very similar so you shouldn't have too much of an issue.

**Input / Output types:**
`str` = a string / byte-buffer variable
`int` = an integer

| Driver | Inputs | Outputs | Use case |
|---|---|---|---|
| `@print(s)` | str or single byte | | Write `s`. **no automatic newline** so add `"\n"` yourself. A single Byte (one character) is allowed too. `--app_mode` silences it! |
| `@arg_count(out)` | | int | How many command-line arguments were passed. |
| `@arg(i, out)` | int | str | Read command-line argument `i` (index) into a string. |
| `@play_sound(path)` | str | | Play a `.wav` file. |
| `@stop_sound()` | | | Stop the current sound. |
| `@system_beep()` | | | System beep. |
| `@read_file(path, out)` | str | str | Read a whole file into a string. |
| `@write_file(path, data)` | str, str | | Writes a string to a file (it will override). |
| `@open_dialog(out)` | | str | Native "open file" dialog. Outputs the chosen path (0 if cancelled). |
| `@save_dialog(out)` | | str | Native "save file" dialog. Outputs the chosen path (0 if cancelled). |
| `@key(code, out)` | int | int | GUI window input. writes 1 (true) while the key code is held, else 0 (false). Needs a window (key events come from it) so no window means it always returns 0 (false). Key codes are in the lookup table below. Modifiers are SEPARATE keys so SHIFT+A = shift code held + 'a' (97) held, not capital A (key simply registers button presses on the keyboard, not actual text). |
| `@keyboard(out)` | | int (byte) | Terminal input, the next ASCII character typed into the console (queued so each character is outputted exactly once. 0 means none is in the queue / typed). Typed characters do not automatically echo so you will need to echo them in your code if needed. Window keys use `@key`. No console (double-clicked GUI app) always outputted 0 (false). |
| `@mouse(x, y, btn)` | | int, int, int | Mouse X, Y and held buttons (bitmask byte, check the note below). |
| `@sleep(ms)` | int | | Pause for `ms` milliseconds. |
| `@time_ms(out)` | | int | Milliseconds since the program started. |
| `@title(t)` | str | | Set the window title. |
| `@window(buf, w, h, fmt)` | str, int, int, str | | Create / refresh a window: pixel buffer `buf`, width, height, format (`"bw"` / `"rgb"` / `"rgba"`). |
| `@window_info(w, h, st)` | | int, int, int | Window width, height and state (open / closed). |
| `@window_config(interp, resizable)` | str, str | | Window interpolation (`"nearest"` / `"default"`) and resizability (`"resizable"` / `"fixed"`). |
| `@exit(code)` | int | Exit and close the program with an exit code (exit code 0 is a normal close) |

`@print` + `@keyboard` are for the terminal (output  and typed characters)
`@window` + `@key` + `@mouse` are for GUI windows.

**`@mouse` button bitmask:** `btn` now allows you to check all held buttons at once using a bitmask.
It outputs a single byte where each bit represents a mouse action or button press:
bit 0 = left click,
 bit 1 = right click, 
 bit 2 = middle click,
 bit 3 = scrolling up,
bit 4 = scrolling down,
Example:
```
! is mouse left button held down?
if (btn & 1[Byte]) = 1:
	! ...
```

`@keyboard` characters are outputted in ASCII and Non-ASCII input such as emojis output 0.
keyboard now also queues input characters, so if copy / paste is used, it will just read one at a time and holding down a key does not jam it up
(it just registers that key being pressed once until it is lifted up and pressed again)

## Key code lookup table (`@key`)

This is the same on all Platforms (Windows and macOS):

| Codes | Keys |
|---|---|
| 0 | none / invalid |
| 8, 9, 13, 27, 32 | backspace, tab, enter, escape, space |
| 48-57 | digits `0`-`9` |
| 97-122 | letters `a`-`z` (lowercase, shift does not change the code) |
| 128-131 | up, down, left, right arrows |
| 132-137 | LShift, RShift, LCtrl, RCtrl, LAlt, RAlt |
| 138 | Cmd on macOS and Win key on Windows |
| 139-150 | F1-F12 |
| 151-156 | Home, End, PageUp, PageDown, Insert, Delete (not backspace) |

Other keys not listed are not mapped yet and so `@key` returns 0 for them.
if you want to program uppercase letters: check if shift (132/133) is pressed and check the letter code (97-122), then combine!

Outputs are filled in by the driver (like how a function changes a variable that is passed by reference, so you can pass an integer variable and the driver will override its result into it (e.g. `@arg_count(n)`).
Inputs are passed in a similar way, but are not overrides, only ever read from.
Order matters! Pass in your inputs / outputs in the correct order shown.
To print numbers, `insert "library/utils.lla"` and use its `int_to_str` function to convert INT values into strings. `key_to_char(code, out)` in the same library maps a key code to its base character.
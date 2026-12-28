# Llama Drivers

Drivers are built-in operations called with `@name(...)`. They connect a program
to the operating system: printing, windows, input, files, audio, timing and
command-line arguments. Every program and OS has all drivers available, 
but `--app_mode` suppresses console printing, however it does not remove those drivers
so you wont get an error. Driver behavior can vary a bit between Operating Systems, but I've
tried to keep them very similar so you shouldn't have too much of an issue, however:
On Windows `@keyboard` outputs uppercase characters with Shift held while macOS ignores modifiers.
non-character keys (arrows, F-keys) produce no value on either platform.

**Input / Output types:**
`str` = a string / byte-buffer variable
`int` = an integer

| Driver | Inputs | Outputs | Use case |
|---|---|---|---|
| `@print(s)` | str | | Print a line of text to the terminal or command line window. However `--app_mode` does silent it! |
| `@arg_count(out)` | | int | How many command-line arguments were passed. |
| `@arg(i, out)` | int | str | Read command-line argument `i` (index) into a string. |
| `@play_sound(path)` | str | | Play a `.wav` file. |
| `@stop_sound()` | | | Stop the current sound. |
| `@system_beep()` | | | System beep. |
| `@read_file(path, out)` | str | str | Read a whole file into a string. |
| `@write_file(path, data)` | str, str | | Writes a string to a file (it will override). |
| `@open_dialog(out)` | | str | Native "open file" dialog. Outputs the chosen path (0 if cancelled). |
| `@save_dialog(out)` | | str | Native "save file" dialog. Outputs the chosen path (0 if cancelled). |
| `@keyboard(out)` | | int | ASCII Code of the most recent key press (0 if none). |
| `@mouse(x, y, btn)` | | int, int, int | Mouse X, Y and button press. |
| `@sleep(ms)` | int | | Pause for `ms` milliseconds. |
| `@time_ms(out)` | | int | Milliseconds since the program started. |
| `@title(t)` | str | | Set the window title. |
| `@window(buf, w, h, fmt)` | str, int, int, str | | Create / refresh a window: pixel buffer `buf`, width, height, format (`"bw"` / `"rgb"` / `"rgba"`). |
| `@window_info(w, h, st)` | | int, int, int | Window width, height and state (open / closed). |
| `@window_config(interp, resizable)` | str, str | | Window interpolation (`"nearest"` / `"default"`) and resizability (`"resizable"` / `"fixed"`). |
| `@exit(code)` | int | Exit and close the program with an exit code (exit code 0 is a normal close) |

Outputs are filled in by the driver (like how a function changes a variable that is passed by reference, so you can pass an integer variable and the driver will override its result into it (e.g. `@arg_count(n)`).
Inputs are passed in a similar way, but are not overrides, only ever read from.
Order matters! Pass in your inputs / outputs in the correct order shown.
To print numbers, `insert "library/utils.lla"` and use its `int_to_str` function to convert INT values into strings.
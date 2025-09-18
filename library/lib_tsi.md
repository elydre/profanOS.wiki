# libtsi

The **T**erminal based **s**crollable **i**nterface is a part of `libpf` to
create a simple interface in the terminal.

### Related files

- [profan/libtsi.h](https://github.com/elydre/profanOS/blob/main/include/zlibs/profan/libtsi.h)
- [tsi.c](https://github.com/elydre/profanOS/blob/main/zlibs/libpf/tsi.c)

### Index

- [The interface](#the-interface)
  - [Controls](#controls)
  - [ANSI support](#ansi-support)
  - [Available flags](#available-flags)
- [Functions](#functions)
  - [tsi_start](#tsi_start)
  - [tsi_start_array](#tsi_start_array)
- [Example](#example)

### Compilation

To compile a file with the library with `make disk`, add the following line to
the file:

```
// @LINK: libpf
```

To compile a file with the library in profanOS use `-lpf`:

```
tcc -o file file.c -lpf
```

## The interface

### Controls

After the function call, the terminal will be cleared and the interface will
be displayed. The interface is scrollable and the user can navigate with the
arrow keys or `P`/`M` (page up/page down) keys. The user can exit the interface
by pressing `q` or `ESC`. The terminal will be restored to its previous state.

### ANSI support

The library uses ANSI escape codes to color the interface. Only foreground colors
are supported, see [Example](#example) section for illustration.

| Code       | Description |
|------------|-------------|
| `\033[0m`  | Reset text color |
| `\033[3*m` | Set text dark color (`*` is the color) |
| `\033[9*m` | Set text bright color (`*` is the color) |

### Available flags

The functions described below require flags to specify their behavior. Flags can
also be combined with `|` (bitwise OR).

| Flag                | Description |
|---------------------|-------------|
| `TSI_DEFAULT`       | Default behavior (no flags), same as `0` |
| `TSI_NON_PRINTABLE` | Force non-printable characters to be displayed using the loaded font. By default, they are replaced with a `?` |
| `TSI_NO_AUTO_WRAP`  | Disable automatic line wrapping. By default, lines that are too long are wrapped to the next line |

## Functions

### tsi_start
Open a new TSI [interface](#the-interface) with the given title and string.
The string is the data to be displayed on the interface. Lines are separated
by '\n' and the string must be null-terminated. Function only returns after
the user exits the interface.

```c
int tsi_start (
    const char *title,
    const char *string,
    uint32_t flags
);
```

- `title`: title of the interface.
- `string`: data to be displayed on the interface.
- `flags`: [behavior flags](#available-flags).
- *Returns*: 0 on success, 1 on failure.

### tsi_start_array
Open a new TSI [interface](#the-interface) with the given title and array of
strings. The array must represent the lines of the interface and must be
null-terminated. Each line must be null-terminated or terminated by '\n'.
If a line is greater than the maximum width of the interface, it will be
truncated. Function only returns after the user exits the interface.

```c
int tsi_start_array (
    const char *title,
    const char **lines,
    uint32_t flags
);
```

- `title`: The title of the interface.
- `lines`: The lines of the interface.
- `flags`: behavior flags.
- *Returns*: 0 on success, 1 on failure.

## Example
Rendering a simple interface with some lines and color codes:

![Example output](https://elydre.github.io/img/profan/screen/libtsi.png)

*source code:*
```c
// @LINK: libpf

#include <profan/libtsi.h>
#include <stdio.h>

int main (void) {
    const char *list[] = {
        "The quick brown fox jumps over the lazy dog.",
        "",
        "COLOR DEMO :",
        " \e[30mgray    (30)    \e[90mgray    (90)\e[0m",
        " \e[31mred     (31)    \e[91mred     (91)\e[0m",
        " \e[32mgreen   (32)    \e[92mgreen   (92)\e[0m",
        " \e[33myellow  (33)    \e[93myellow  (93)\e[0m",
        " \e[34mblue    (34)    \e[94mblue    (94)\e[0m",
        " \e[35mpurple  (35)    \e[95mpurple  (95)\e[0m",
        " \e[36mcyan    (36)    \e[96mcyan    (96)\e[0m",
        " \e[37mwhite   (37)    \e[97mwhite   (97)\e[0m",
        "",
        "NON PRINTABLE (default): \015",
        NULL
    };

    tsi_start_array("Example", list, 0);

    return 0;
}
```


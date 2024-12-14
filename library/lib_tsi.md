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

After the function call, the terminal will be cleared and the interface will be
displayed. The interface is scrollable and the user can navigate with the arrow
keys or `P`/`M` (page up/page down) keys. The user can exit the interface by pressing
`q` or `ESC`. The terminal will be restored to its previous state.

### ANSI support

The library uses ANSI escape codes to color the interface. Only foreground colors
are supported:

- `\033[0m` - Reset text color
- `\033[3*m` - Set text color (* is the color)
- `\033[9*m` - Set text bright color (* is the color)

## Functions

### tsi_start
Open a new TSI [interface](#the-interface) with the given title and string.
The string is the data to be displayed on the interface. Lines are separated
by '\n' and the string must be null-terminated. Function only returns after
the user exits the interface.

```c
int tsi_start (
    const char *title,
    const char *string
);
```

- `title`: The title of the interface.
- `string`: The data to be displayed on the interface.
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
    const char **lines
);
```

- `title`: The title of the interface.
- `lines`: The lines of the interface.
- *Returns*: 0 on success, 1 on failure.

## Example

```c
// @LINK SHARED: libtsi

#include <profan/libtsi.h>
#include <stdio.h>

int main (int argc, char **argv) {
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <string>\n", argv[0]);
        return 1;
    }

    tsi_start("Example", argv[1]);

    return 0;
}
```

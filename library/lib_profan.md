# profan Library
Profan is a library with small practical additions to the
standard C library and other internal functions. It can be
used to write userland programs.

### Related files

- [mod/profan.c](https://github.com/elydre/profanOS/blob/main/zlibs/mod/profan.c)
- [libc/extra.c](https://github.com/elydre/profanOS/blob/main/zlibs/libc/extra.c)
- [profan.h](https://github.com/elydre/profanOS/blob/main/include/zlibs/profan.h)

### Index
- [userspace_reporter](#userspace_reporter)
- [assemble_path](#assemble_path)
- [profan_print_memory](#profan_print_memory)
- [profan_kb_load_map](#profan_kb_load_map)
- [profan_kb_get_char](#profan_kb_get_char)
- [profan_wait_pid](#profan_wait_pid)
- [open_input](#open_input)
- [open_input_keyboard](#open_input_keyboard)
  - [open_input_serial](#open_input_serial)
  - [serial_debug](#serial_debug)
- [profan_open](#profan_open)
- [profan_cleanup](#profan_cleanup)
- [run_ifexist](#run_ifexist)

## userspace_reporter
Report a message to the user. This function is used by the
kernel to report errors to the user.
```c
int userspace_reporter (
    char *message
);
```

- `message`: The message to report.
- *Returns*: 0 on success, 1 on failure.

## assemble_path
Assemble a path from two parts, adding a '/' between them
if necessary. The result is a newly allocated string that
must be freed. If new is an absolute path, old is ignored.

```c
char *assemble_path (
    char *old,
    char *new
);
```

- `old`: The first part of the path.
- `new`: The second part of the path.
- *Returns*: The assembled path **(must be freed)**.

## profan_print_memory
Print the memory at the given address to stdout with the
canonical address+hexadecimal+ASCII format.

```c
void profan_print_memory (
    void *addr,
    uint32_t size
);
```

- `addr`: The address to start printing from.
- `size`: The number of bytes to print.

## profan_kb_load_map
Load a keyboard map from the a keymap file. The file should
start with #KEYMAP and then have a list characters corresponding
to the scancodes.

```c
int profan_kb_load_map (
    char *path
);  
```

- `path`: The path to the keymap file.
- *Returns*: 0 on success, 1 on failure.

## profan_kb_get_char
Get the character corresponding to a scancode and shift state from
the current loaded keymap. If the scancode is not found, it will
return 0.

```c
char profan_kb_get_char (
    uint8_t scancode,
    uint8_t shift
);
```

- `scancode`: The scancode of the key.
- `shift`: The shift state of the keyboard.
- *Returns*: The corresponding character.

## profan_wait_pid
Wait for a process to exit and return its exit code.
If the given pid is the current process, it will return
immediately 0.

```c
int profan_wait_pid(
    uint32_t pid
);
```

- `pid`: The pid of the process to wait for.
- *Returns*: The exit code of the process.

## open_input
Call [open_input_keyboard](#open_input_keyboard) if the terminal
is not a serial port, otherwise call [open_input_serial](#open_input_serial).
Returns the input buffer and edits the size pointer to the size of the
buffer. The buffer must be freed after usage. Returns NULL on failure.
```c
char *open_input(
    int *size
);
```

- `size`: A pointer to the size of the buffer.
- *Returns*: The input buffer **(must be freed)**.

#### open_input_keyboard
Wait for a key to be pressed, resolve it to a character
using the current keymap, display it on the given terminal
and append it to the output buffer. Returns a pointer to the
output buffer and edits the size pointer to the size of the
buffer after '\n' is pressed. The buffer must be freed after
usage. Returns NULL on failure.
```c
char *open_input_keyboard (
    int *size,
    char *term_path
);
```

- `size`: A pointer to the size of the buffer.
- `term_path`: The path to the terminal.
- *Returns*: The input buffer **(must be freed)**.

#### open_input_serial
Wait for a character to be received on the given serial port,
display it on the given serial port and append it to the output
buffer. Returns a pointer to the output buffer and edits the
size pointer to the size of the buffer after '\n' is received.
The buffer must be freed after usage. Returns NULL on failure.
```c
char *open_input_serial (
    int *size,
    int serial_port
);
```

- `size`: A pointer to the size of the buffer.
- `serial_port`: The serial port to read from.
- *Returns*: The input buffer **(must be freed)**.

## serial_debug
Exactly like printf, but sends the output to the serial portA.
```c
int serial_debug (
    char *frm,
    ...
);
```

- `frm`: The format string.
- `...`: The arguments to the format string.
- *Returns*: The number of characters printed.

## profan_open
Implement the "fcmtl.h" open function. Mode is ignored.
```c
int profan_open (
    char *path,
    int flags,
    ...
);
```

- `path`: The path to the file.
- `flags`: The flags to open the file with.
- `...`: The mode to open the file with (ingored).
- *Returns*: The file descriptor.

# profan_cleanup
Clean all freeable memory **affter** the program has finished.
Works only if the program has been loaded with `deluge`, for
binary files use `c_mem_free_all()` instead.

```c
void profan_cleanup (
    void
);
```

## run_ifexist
Run a program if it exists. The program will be run in a new
process. If pid_ptr is not NULL, it will be set to the pid of
the new process. Returns -1 on failure and the exit code of the
process on success (0 if the process was not finished).
```c
typedef struct {
    char *path;

    int argc;
    char **argv;
    char **envp;

    uint8_t sleep_mode;
} runtime_args_t;

int run_ifexist_full (
    runtime_args_t args,
    int *pid_ptr
);
```

- `args`: The arguments to run the program with.
  - `path`: The path to the program.
  - `argc`: The number of arguments.
  - `argv`: The list of arguments.
  - `envp`: The list of environment variables.
  - `sleep_mode`: The sleep mode.
- `pid_ptr`: A pointer to the pid of the new process.
- *Returns*: The exit code of the process on success, -1 on failure.

> [!NOTE]  
> `argv` must start with the name of the program but must not
> necessarily end with a NULL pointer but `envp` must end with
> a NULL pointer!

Sleep mode is a flag interpreted like this:
- `0`: The process will be run in the background.
- `1`: The parent process will wait for the child process to finish.
- `2`: The child process will not be started.
- `3`: The program will be run in the current process (like exec).

Supported magical numbers:
| Number             | Name     | Description                 |
| ------------------ | -------- | --------------------------- |
| `0x7F 'E' 'L' 'F'` | ELF file | The program is an ELF file. |
| `'#' '!' '/'`      | Shebang  | standard shebang            |
| `0x55 0x89 0xE5`   | x86      | x86 machine code            |

Elf files will be run with `deluge` dynamical linker.
Machine should have a entry point at `0xB0000000`.

```c
#define run_ifexist(path, argc, argv) \
        run_ifexist_full((runtime_args_t){path, \
        argc, argv, get_environ_ptr(), 1}, NULL)
```

This macro can be used instead of the full function to run a
program in the background and wait for it to finish.

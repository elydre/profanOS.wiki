# profan Library

profan is a library with small practical additions to the
standard C library and other internal functions. It can be
used to write userland programs.

### Related files

- [mod/profan.c](https://github.com/elydre/profanOS/blob/main/zlibs/mod/profan.c)
- [libc/profan.c](https://github.com/elydre/profanOS/blob/main/zlibs/libc/profan.c)
- [profan.h](https://github.com/elydre/profanOS/blob/main/include/zlibs/profan.h)

### Index
- [serial_debug](#serial_debug)
- [profan_fn_name](#profan_fn_name)
- [profan_print_trace](#profan_print_trace)

- [profan_input](#profan_input)
- [profan_nimpl](#profan_nimpl)
- [profan_libc_version](#profan_libc_version)

- [profan_path_join](#profan_path_join)
- [profan_path_sep](#profan_path_sep)
- [profan_path_path](#profan_path_path)
- [profan_path_resolve](#profan_path_resolve)

- [profan_kalloc](#profan_kalloc)

- [userspace_reporter](#userspace_reporter)
- [profan_kb_load_map](#profan_kb_load_map)
- [profan_kb_get_char](#profan_kb_get_char)
  - [profan_input_keyboard](#profan_input_keyboard)
  - [profan_input_serial](#profan_input_serial)
- [run_ifexist](#run_ifexist)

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

## profan_fn_name
Return the name of a function from a pointer to it. The
pointer does not have to be the start of the function.
If `libname` is not NULL, it will be set to the name of
the library the function is in. The returned string and
the library name should **not** be freed.

```c
char *profan_fn_name (
    void *ptr,
    char **libname
);
```

- `ptr`: A pointer to the function.
- `libname`: A pointer to a `char *`
- *Returns*: The name of the function.

## profan_print_trace
Print a backtrace with the names of the functions and the
libraries in stderr. The stack trace is limited to 5 lines.

```c
void profan_print_trace (
    void
);
```

## profan_input
Call [profan_input_keyboard](#profan_input_keyboard) if the terminal
is not a serial port, otherwise call [profan_input_serial](#profan_input_serial).
Returns the input buffer and edits the size pointer to the size of the
buffer. The buffer must be freed after usage. Returns NULL on failure.

```c
char *profan_input (
    int *size
);
```

- `size`: A pointer to the size of the buffer.
- *Returns*: The input buffer **(must be freed)**.

## profan_nimpl
Print a message to stderr that the function is not implemented
and abort the program (the abort can be disabled in config file).

```c
void profan_nimpl (
    char *func
);
```

- `func`: The name of the function.

This macro can be used to call the function with the name of the
current function.

```c
#define PROFAN_FNI profan_nimpl(__FUNCTION__)
```

## profan_libc_version
Return the version of the libc as a string. The returned string
should **not** be freed.

```c
char *profan_libc_version (
    void
);
```

- *Returns*: The version of the libc.

## profan_path_join
Assemble a path from two parts, adding a '/' between them
if necessary. The result is a newly allocated string that
must be freed. If `new` is an absolute path, `old` is ignored.

```c
char *profan_path_join (
    char *old,
    char *new
);
```

- `old`: The first part of the path.
- `new`: The second part of the path.
- *Returns*: The assembled path **(must be freed)**.

## profan_path_sep
Separate a full path into a parent path and a content path.
The parent is the path to the directory containing the content,
and the content is the base name of the file or directory.
This function does not check if the path is valid / exists.
`parent` and `cnt` can be NULL if the value is not needed else
they must be freed after usage.

```c
void profan_path_sep (
    const char *fullpath,
    char **parent,
    char **cnt
);
```

- `fullpath`: The full path to separate.
- `parent`: A `char *` pointer to store the parent path.
- `cnt`: A `char *` pointer to store the content path.

## profan_path_path
Resolve a executable name to a full path from the PATH
environment variable. The function will return NULL if the
executable is not found. If `allow_path` is set to 1, the
function accepts paths (absolute or relative).

```c
char *profan_path_path (
    const char *exec,
    int allow_path
);
```

- `exec`: The executable name.
- `allow_path`: A flag to allow paths.
- *Returns*: The full path to the executable **(must be freed)**.

> [!NOTE]
> The resolution and tolerant on the extensions `ls` can be
> resolved to `/bin/cmd/ls.elf` or `/bin/cmd/ls.sh` if the
> file exists.

## profan_path_resolve
Resolve a path (absolute or relative) to a sector id. The
function will a SID_NULL if the path is invalid or not found.

```c
uint32_t profan_path_resolve (
    const char *path
);
```

- `path`: The path to resolve.
- *Returns*: The sector id of the path.

## profan_kalloc
Use the kernel allocator to allocate or free memory. The
`as_kernel` flag is used to determine if the memory should
be free when the process exits. Check the unix man page for
information about aguments and return values.

```c
void *profan_kmalloc (
    uint32_t size,
    int as_kernel
);

void *profan_kcalloc (
    uint32_t nmemb,
    uint32_t lsize,
    int as_kernel
);

void *profan_krealloc (
    void *mem,
    uint32_t new_size,
    int as_kernel
);

void profan_kfree (
    void *mem
);
```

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


#### profan_input_keyboard
Wait for a key to be pressed, resolve it to a character
using the current keymap, display it on the given terminal
and append it to the output buffer. Returns a pointer to the
output buffer and edits the size pointer to the size of the
buffer after '\n' is pressed. The buffer must be freed after
usage. Returns NULL on failure.

```c
char *profan_input_keyboard (
    int  *size,
    char *term_path
);
```

- `size`: A pointer to the size of the buffer.
- `term_path`: The path to the terminal.
- *Returns*: The input buffer **(must be freed)**.

#### profan_input_serial
Wait for a character to be received on the given serial port,
display it on the given serial port and append it to the output
buffer. Returns a pointer to the output buffer and edits the
size pointer to the size of the buffer after '\n' is received.
The buffer must be freed after usage. Returns NULL on failure.

```c
char *profan_input_serial (
    int *size,
    int  serial_port
);
```

- `size`: A pointer to the size of the buffer.
- `serial_port`: The serial port to read from.
- *Returns*: The input buffer **(must be freed)**.

## run_ifexist
Run a program if it exists. The program will be run in a new
process. If pid_ptr is not NULL, it will be set to the pid of
the new process. Returns -1 on failure and the exit code of the
process on success (0 if the process was not finished).

```c
typedef struct {
    char   *path;
    char   *wd;

    int     argc;
    char  **argv;
    char  **envp;

    uint8_t sleep_mode;
} runtime_args_t;

int run_ifexist_full (
    runtime_args_t args,
    int *pid_ptr
);
```

- `args`: The arguments to run the program with.
  - `path`: The path to the program.
  - `wd`:   The working directory.
  - `argc`: The number of arguments.
  - `argv`: The list of arguments.
  - `envp`: The list of environment variables.
  - `sleep_mode`: The sleep mode.
- `pid_ptr`: A pointer to the pid of the new process.
- *Returns*: The exit code of the process on success, -1 on failure.

> [!NOTE]
> - `wd` can be NULL to let the current `PWD`.
> - `argv` must start with the name of the program but must not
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

If the file format is not recognized, `DEFRUN` environment variable
will be used to run the program. If `DEFRUN` is not set, the program
will be run in the current process.

This macro can be used instead of the full function to run a
program in the background and wait for it to finish.

```c
#define run_ifexist(path, argc, argv)             \
        run_ifexist_full((runtime_args_t)         \
            {path, NULL, argc, argv, environ, 1}, \
        NULL)
```

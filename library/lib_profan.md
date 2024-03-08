# profan Library

## userspace_reporter
```c
int userspace_reporter (
    char *message
);
```

## assemble_path
```c
char *assemble_path (
    char *old,
    char *new
);
```

## profan_print_stacktrace
```c
void profan_print_stacktrace (void);
```

## profan_print_memory
```c
void profan_print_memory (
    void *addr,
    uint32_t size
);
```

## profan_kb_load_map
```c
int profan_kb_load_map (
    char *path
);  
```

## profan_kb_get_char
```c
char profan_kb_get_char (
    uint8_t scancode,
    uint8_t shift
);
```

## profan_wait_pid
```c
int profan_wait_pid(
    uint32_t pid
);
```

## open_input
```c
char *open_input(
    int *size
);
```

#### open_input_keyboard
```c
char *open_input_keyboard (
    int *size,
    char *term_path
);
```

#### open_input_serial
```c
char *open_input_serial (
    int *size,
    int serial_port
);
```

## serial_debug
```c
int serial_debug (
    char *frm,
    ...
);
```

## profan_open
```c
int profan_open (
    char *path,
    int flags,
    ...
);
```

## run_ifexist
```c
int run_ifexist_full (
    runtime_args_t args,
    int *pid_ptr
);
```

```c
#define run_ifexist(path, argc, argv) \
        run_ifexist_full((runtime_args_t){path, (sid_t){0, 0}, \
        argc, argv, 0, 1}, NULL)
```

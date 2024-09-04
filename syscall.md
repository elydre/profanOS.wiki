# System Calls

System calls are the interface between user space and kernel space, these are
some kernel functions that are securely available to all programs.

### Related files

- [profan/syscall.h](https://github.com/elydre/profanOS/blob/main/include/zlibs/profan/syscall.h)
- [kernel/kpart/syscall.c](https://github.com/elydre/profanOS/blob/main/kernel/kpart/syscall.c)

### Index

- [Use System Calls](#use-system-calls)
  - [Usage in Assembly](#usage-in-assembly)
  - [C headers usage](#c-headers-usage)
- [Syscalls List](#syscalls-list)
  - [File System](#file-system)
  - [Kernel Memory Allocation](#kernel-memory-allocation)
  - [Clock and Timer](#clock-and-timer)
  - [Console and Display](#console-and-display)
  - [Serial I/O](#serial-io)
  - [Keyboard and Mouse](#keyboard-and-mouse)
  - [System Management](#system-management)
  - [Process Management](#process-management)
  - [Kernel Modules](#kernel-modules)

## Use System Calls
### Usage in Assembly

To trigger a system call, you need to use the `int 0x80` interrupt. The system
call number is passed in the `eax` register, and the arguments are passed in the
`ebx`, `ecx`, `edx`, `esi`, and `edi` registers.
The return value is stored in the `eax` register.

```asm
mov eax, 0x0 ; syscall number
mov ebx, 0x1 ; arg1

int 0x80     ; trigger syscall

; return value is in eax
```

### C headers usage

A ready-to-use C header is available in the `profan/syscall.h` file to use the
system calls as functions.

```c
#include <profan/syscall.h>
#include <string.h>
#include <stdio.h>

int main(void) {
    char *msg = "Hello, World!\n";
    uint32_t len = strlen(msg);

    // call the syscall
    int ret = syscall_serial_write(SERIAL_PORT_A, msg, len);

    printf("Serial write returned: %d\n", ret);

    return 0;
}
```

By default the header only contains the function prototypes, the functions are
in the libC which dynamically links to each program.
It is possible to declare them locally with the following defines:

```c
// static functions declaration
#define _SYSCALL_CREATE_STATIC
#include <profan/syscall.h>

/* OR */

// global functions declaration
#define _SYSCALL_CREATE_FUNCS
#include <profan/syscall.h>
```

The `#define _SYSCALL_CREATE_STATIC` will create static functions that can be
used in the current file only. The `#define _SYSCALL_CREATE_FUNCS` will create
global functions that can be used in the whole program.

> [!NOTE]
> You can also use `asm volatile` to call the system calls directly in C.

## Syscalls List

The list represents them in the form of a C function prototype but they are all
callable in assembler with their ID...

### File System

File system syscalls are really low-level, you should probably use the
[filesys](lib_filesys) kernel module or a part of libC instead.

#### 0: fs_get_default
Returns a pointer to the default file system structure.
```c
filesys_t *syscall_fs_get_default (void);
```

- *Returns*: Pointer to the structure.

#### 1: fs_read
Reads data from a container. Reading is static, you have to use the offset (not like `read`).

```c
int syscall_fs_read (
    filesys_t *fs,
    uint32_t   sid,
    void      *buf,
    uint32_t   offset,
    uint32_t   size
);
```

- `fs`: File system pointer (`NULL` for default)
- `sid`: Container sector ID
- `buf`: Buffer to store the data
- `offset`: Offset to start reading
- `size`: Number of bytes to read
- *Returns*: `0` on success, `1` on error.

#### 2: fs_write
Writes data to a container. Writing is static, you have to use the offset (not like `write`).

```c
int syscall_fs_write (
    filesys_t *fs,
    uint32_t   sid,
    void      *buf,
    uint32_t   offset,
    uint32_t   size
);
```

- `fs`: File system pointer (`NULL` for default)
- `sid`: Container sector ID
- `buf`: Buffer to write
- `offset`: Offset to start writing
- `size`: Number of bytes to write
- *Returns*: `0` on success, `1` on error.

#### 3: fs_set_size
Sets the size of a container. And cuts the data if the size is smaller.

```c
int syscall_fs_set_size (
    filesys_t *fs,
    uint32_t   sid,
    uint32_t   size
);
```

- `fs`: File system pointer (`NULL` for default)
- `sid`: Container sector ID
- `size`: New size of the container
- *Returns*: `0` on success, `1` on error.

#### 4: fs_get_size
Returns the size of a container.

```c
uint32_t syscall_fs_get_size (
    filesys_t *fs,
    uint32_t   sid
);
```

- `fs`: File system pointer (`NULL` for default)
- `sid`: Container sector ID
- *Returns*: Size of the container

#### 5: fs_delete
Deletes a container and all its data.

```c
int syscall_fs_delete (
    filesys_t *fs,
    uint32_t   sid
);
```

- `fs`: File system pointer (`NULL` for default)
- `sid`: Container sector ID
- *Returns*: `0` on success, `1` on error.

#### 6: fs_init
Initializes a new container.

```c
uint32_t syscall_fs_init (
    filesys_t *fs,
    uint32_t   device_id,
    char      *meta
);
```

- `fs`: File system pointer (`NULL` for default)
- `device_id`: ID of the device to use
- `meta`: Metadata of the container
- *Returns*: Sector ID of the new container

#### 7: fs_meta
Get or set the metadata of a container.

```c
char *syscall_fs_meta(
    filesys_t *fs,
    uint32_t   sid,
    char      *meta
);
```

- `fs`: File system pointer (`NULL` for default)
- `sid`: Container sector ID
- `meta`: Metadata to set (`NULL` to get)
- *Returns*: Metadata of the container (`NULL` on error)

### Kernel Memory Allocation

#### 8: mem_alloc

```c
uint32_t syscall_mem_alloc(uint32_t size, uint32_t align, int type);
```

#### 9: mem_free

```c
int syscall_mem_free(uint32_t addr);
```

#### 10: mem_free_all

```c
int syscall_mem_free_all(int pid);
```

#### 11: mem_get_alloc_size

```c
uint32_t syscall_mem_get_alloc_size(uint32_t addr);
```

#### 12: mem_info

```c
int syscall_mem_info(int mode, int arg);
```

### Clock and Timer

#### 13: timer_get_ms

```c
uint32_t syscall_timer_get_ms(void);
```

#### 14: time_get

```c
int syscall_time_get(tm_t *tm);
```

### Console and Display

#### 15: font_get

```c
uint8_t *syscall_font_get(void);
```

#### 16: kcnprint

```c
int syscall_kcnprint(char *str, int len, char color);
```

#### 17: get_cursor

```c
int syscall_get_cursor(void);
```

#### 18: vesa_info

```c
int syscall_vesa_info(int mode);
```

### Serial I/O

#### 19: serial_read

```c
int syscall_serial_read(int port, char *buf, uint32_t size);
```

#### 20: serial_write

```c
int syscall_serial_write(int port, char *buf, uint32_t size);
```

### Keyboard and Mouse

#### 21: sc_to_char

```c
char syscall_sc_to_char(int scancode, int shift);
```

#### 22: sc_get

```c
int syscall_sc_get(void);
```

#### 23: mouse_call

```c
int syscall_mouse_call(int mode, int arg);
```

### System Management

#### 24: sys_set_reporter

```c
int syscall_sys_set_reporter(void *func);
```

#### 25: sys_power

```c
int syscall_sys_power(int mode);
```

#### 26: sys_kinfo

```c
char *syscall_sys_kinfo(void);
```

#### 27: binary_exec

```c
int syscall_binary_exec(uint32_t addr, int argc, char **argv, char **envp);
```

### Process Management

#### 28: process_auto_schedule

```c
int syscall_process_auto_schedule(int enable);
```

#### 29: process_create

```c
int syscall_process_create(void *func, int copy_page, char *name, int argc, uint32_t *argv);
```

#### 30: process_fork

```c
int syscall_process_fork(void);
```

#### 31: process_sleep

```c
int syscall_process_sleep(uint32_t pid, uint32_t ms);
```

#### 32: process_wakeup

```c
int syscall_process_wakeup(uint32_t pid);
```

#### 33: process_handover

```c
int syscall_process_handover(uint32_t pid);
```

#### 34: process_exit

```c
int syscall_process_exit(uint32_t pid, int retcode, int show_leaks);
```

#### 35: process_pid

```c
uint32_t syscall_process_pid(void);
```

#### 36: process_info

```c
uint32_t syscall_process_info(uint32_t pid, int mode);
```

#### 37: process_list_all

```c
int syscall_process_list_all(uint32_t *buf, int max);
```

### Kernel Modules

#### 38: pok_load

```c
int syscall_pok_load(char *path, uint32_t id);
```

#### 39: pok_unload

```c
int syscall_pok_unload(uint32_t id);
```

### Virtual Memory

#### 40: scuba_generate

```c
void *syscall_scuba_generate(void *virt, uint32_t count);
```

#### 41: scuba_map

```c
int syscall_scuba_map(void *virt, void *phys, int child_copy);
```

#### 42: scuba_unmap

```c
int syscall_scuba_unmap(void *virt);
```

#### 43: scuba_phys

```c
void *syscall_scuba_phys(void *virt);
```

We will see in different ways how to write and compile a small
program that displays "Hi profanOS!" on the screen.

For reasons of simplicity we will note `LINUX$` the host shell
prompt which allows you to compile profanOS and `PROFAN>`
the shell of profanOS ([Olivine](olivine) by default).

## Index

* [Writing and compiling in Linux](#writing-and-compiling-in-linux)
* [Writing in Linux, Compiling in profanOS](#writing-in-linux-compiling-in-profanos)
* [Writing and compiling in profanOS](#writing-and-compiling-in-profanos)

# Writing and compiling in Linux

In this first approach we will use linux to write and compile
the program and we will only execute it in profan.

## Writing the program

All file in directory `zapps/` are compiled when the disk image
is created. So we will create a file `zapps/c/hi.c` and write
the following code with your favorite text editor:

```c
#include <stdio.h>

int main(void) {
    printf("Hi profanOS!\n");
    return 0;
}
```

## Compiling the program

```bash
# Just compile the disk image
LINUX$ make disk

# And run profanOS
LINUX$ make run
```

## Running the program

During disk creation, the program was compiled in `/bin/c/` we
can run it manually or just write its name (See [Olivine](Olivine)).

```bash
# Full path
PROFAN> . /bin/c/hi.elf

# Using the env:PATH
PROFAN> hi
```

# Writing in Linux, Compiling in profanOS

In this second approach we will use linux to write the program
and we will compile it in profanOS using `tcc`.

## Writing the program

All file in directory `sys_dir/user/` are moved to the profanOS
file system when the disk image is created. So we will create a
file `sys_dir/user/hi.c` and write the program in it.

```c
#include <stdio.h>

int main(void) {
    printf("Hi profanOS!\n");
    return 0;
}
```

## Download TinyCC

Heavy profanOS programs are not directly in the main repo,
but you can easily retrieve them.

```bash
# We can use the gui addons manager and scroll
# down to select tcc and download it.
LINUX$ make addons

# -- OR -- cli way
LINUX$ python3 tools/addons.py tcc
```

## Start profanOS

```bash
# Build disk and start profanOS vm
LINUX$ make disk run
```

## Compiling the program in profanOS

In profanOS, using tcc we can easily have an executable!

```bash
# Go to the user directory
PROFAN> cd /user

# Compile the program
PROFAN> tcc hi.c -o hi.elf
```

## Running the program

Using the `.` command we can run the program like any other.

```bash
# Run the program
PROFAN> . hi.elf
```

Tcc also has an option that allows you to compile and execute a C
program in one go:

```bash
# Compile and run the program
PROFAN> tcc -run hi.c
```

# Writing and compiling in profanOS

In this third approach we will write and compile the program
directly in profanOS.

## Download TinyCC and start the VM

```bash
# Select tcc in the gui addons manager
LINUX$ make addons

# Build disk and start profanOS vm
LINUX$ make disk run
```

## Writing the program

In profanOS you can use the `rim` text editor with syntax highlighting
to write or edit code. To save the file press `Ctrl` + `s` and to exit
press `Esc` (it's simpler than in vim 🥲)

```bash
# Go to the user directory
PROFAN> cd /user

# Start the editor
PROFAN> rim hi.c
```

Write the program in the editor:

```c
#include <stdio.h>

int main(void) {
    printf("Hi profanOS!\n");
    return 0;
}
```

## Compiling and running the program

Compile the C program like last time

```bash
# Compile the program
PROFAN> tcc hi.c -o hi.elf
PROFAN> . hi.elf

# -- OR -- compile and run in one go
PROFAN> tcc -run hi.c
```

## Recover your program

If you want to recover your program in linux, you cat it in the
serial console.

```bash
# Cat the program and redirect the
# output to the serial port
PROFAN> cat hi.c > /dev/userial
```

In linux the program will be displayed in the terminal, you can
copy it and paste it into a file.

# Conclusion

You have seen three different ways to write and compile a program
in profanOS. The choice of method depends on your preferences and
the size of the program you want to write.

Interpreters for other languages are also available in the addons
menu such as python, perl or lua 😊

# See also

* [Olivine](olivine)
* [Home Page](Home)

------------------------------------------------------------

<img src="https://elydre.github.io/img/profan/meme/stages.jpg" alt="stages" style="max-height: 600px;">

*profanOS development stages* by [@pf4](https://github.com/elydre) - September 2023

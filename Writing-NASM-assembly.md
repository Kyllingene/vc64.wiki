## Introduction

### If you have never programmed with NASM before, you should check out [their manual](https://www.nasm.us/xdoc/2.15.05/html/) first. If you have never programmed in x86 assembly, before, check out [some tutorials](https://google.com/search?q=x86+assembly).

`vc64` is a simple Rust framework that uses [macroquad](https://crates.io/crates/macroquad) to provide a simple API to use in x86. For convenience, all functions provided take exclusively `u64`'s, and return either a single `u64` or a `bool`.

The only function your assembly must provide is `update`, which will be called each frame. From here, you may read/write memory, perform arithmetic, call provided functions, etc.

The most basic source file that is still valid looks like this:
```asm
section .text
default rel
global update
update:
  push rbp
  mov rbp, rsp

  mov rsp, rbp
  pop rbp
  
```
From there, you can build your program.

## Drawing

Before using any of the provided functions, you must first declare it:
```asm
extern _draw_square
```

Note the underscore. Refer to `src/main.rs` for a full list of available functions.

After this, you can call it by setting the arguments (the following snippet is in the Unix calling convention) and calling the function:
```asm
mov rdi, 10
mov rsi, 20
mov rdx, 30
mov rcx, [BLUE]
call _draw_square
```

Note the usage of `[BLUE]`. All functions which take a color argument use the same color codes. The code for blue is 4 (subject to change), but writing 4 whenever you mean blue would be hard to read and remember. Therefore, it may be of advantage to insert the following snippet (subject to change) at the start of your file:
```asm
section .data
BLACK:    dq 0
WHITE:    dq 1
GRAY:     dq 2
GREEN:    dq 3
BLUE:     dq 4
RED:      dq 5
DARKGRAY: dq 6
```

This snippet simply gives labels to each of the color codes such that you can refer to them easily in the future.

## Checking Keys

When making an interactive program, it is generally useful to be able to check if a given key is pressed. Therefore, 8 keys (subject to change) are provided key codes for you to use. The following snippet enumerates and gives labels to them, and would be placed directly after the similar snippet for colors:
```asm
KeyW:     dq 0
KeyA:     dq 1
KeyS:     dq 2
KeyD:     dq 3
KeyZ:     dq 4
KeyX:     dq 5
KeyC:     dq 6
KeyV:     dq 7
KeySpace: dq 8
```

With these, you could use code such as the following to check whether a given key is down (again, Unix calling convention):
```asm
mov rdi, [KeySpace]
call _key_down
cmp rax, 1
je SpaceIsPressed
jmp SpaceIsNotPressed
```

## DISCLAIMER

These sections are heavy simplifications. Since `vc64` doesn't require you to know about floating points, pointers, or non-other scalar values, this wiki will not explain them. For more information, see [this manual page](https://www.nasm.us/xdoc/2.15.05/html/nasmdo12.html#section-12.3).

## Unix vs. Windows Calling Convention
#### If you are developing only for your platform, you can ignore the other's calling convention.

### Shared

In both the Unix and Windows calling conventions, the callee (the function being called) begins by pushing `rbp`, then moving `rsp` into the now-saved `rbp`. At the end of the function (just before `ret` is called), the callee reverses the operation: it moves `rbp` into `rsp`, then pops the top of the stack into `rbp`.

Additionally, if any arguments are passed to the function via the stack (see your platforms section below), that space must be cleared after calling the function by adding the appropriate offset to `rsp`.

### Unix

To call a function in Linux, MacOS, and other similar platforms, the registers you use to pass arguments are `rdi`, `rsi`, `rdx`, `rcx`, `r8`, and `r9`, in that order (first argument in `rdi`, etc.). The remaining arguments are pushed to the stack in reverse order. An example is if you have a function that took eight arguments,
 - The first would go in `rdi`.
 - The second would go in `rsi`.
 - The third would go in `rdx`.
 - The fourth would go in `rcx`.
 - The fifth would go in `r8`.
 - The sixth would go in `r9`.
 - The remaining arguments would be pushed in this order:
```asm
push <arg 8>
push <arg 7>
```

Then, you could call the function. Afterwards, you would have to increment `esp` to "delete" the arguments passed on the stack:
```asm
call _my_big_function
add esp, 16 ; 8 bytes per argument
```

After the function call, the result would be stored in `rax`.

### Windows

The calling convention for Windows is similar, but only uses `rcx`, `rdx`, `r8`, and `r9` (in that order). Any more arguments must be pushed onto the stack as with Unix.

Windows also requires that, if you push any values onto the stack, you must allocate at least enough space for 4 arguments, for backwards-compatibility reasons. An example of a function with 6 arguments:
 - The first four arguments would go in `rcx`, `rdx`, `r8`, and `r9`.
 - The last two arguments would be pushed as before. You would also call `sub rsp, 16` to add the extra space required.

After calling, you would call `add rsp, 32` to de-allocate both the two arguments pushed to the stack, and the two "ghost" arguments you had to allocate space for.
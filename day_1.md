# Day 1: Introduction to the RISC-V ISA and the GNU Compiler Toolchain

This report documents Day 1 of the RISC-V workshop: the fundamentals of the RISC-V instruction set architecture (ISA), the GNU cross-compilation toolchain, and a set of hands-on labs that compile, disassemble, run and debug a C program on a RISC-V target.

| Field | Details |
|---|---|
| **Session ID** | RV Day 1 |
| **Title** | Introduction to RISC-V ISA and GNU compiler toolchain |
| **Sub-session** | RV-D1SK1: Introduction to RISC-V basic keywords |
| **Lecture** | RV_D1SK1_L1: Introduction |

---

## Table of Contents

1. [Objectives](#1-objectives)
2. [Environment and Tools](#2-environment-and-tools)
3. [Theory](#3-theory)
4. [Lab 1: Sum of 1 to N on the Host PC](#4-lab-1-sum-of-1-to-n-on-the-host-pc)
5. [Lab 2: Cross-Compiling for RISC-V and Running on Spike](#5-lab-2-cross-compiling-for-risc-v-and-running-on-spike)
6. [Lab 3: Disassembly and Compiler Optimization Levels](#6-lab-3-disassembly-and-compiler-optimization-levels)
7. [Lab 4: Debugging with Spike](#7-lab-4-debugging-with-spike)
8. [Lab 5: Signed and Unsigned Integer Limits](#8-lab-5-signed-and-unsigned-integer-limits)
9. [Troubleshooting Notes](#9-troubleshooting-notes)
10. [Command Reference](#10-command-reference)
11. [Key Takeaways](#11-key-takeaways)

---

## 1. Objectives

- Understand what an ISA is and why RISC-V is significant.
- Learn the basic RISC-V terminology: registers, opcodes, immediates, extensions and pseudo-instructions.
- Understand the stages that turn C source code into a running program.
- Use the GNU RISC-V cross-compiler, `objdump` and the Spike ISA simulator.
- Observe how compiler optimization levels change the generated machine code.
- Inspect register values while a program executes.
- Understand the value ranges of signed and unsigned integer types.

---

## 2. Environment and Tools

| Item | Details |
|---|---|
| Host system | Ubuntu Linux virtual machine (VirtualBox) |
| Native compiler | `gcc` (builds programs for the host PC) |
| Cross compiler | `riscv64-unknown-elf-gcc` (builds programs for RISC-V) |
| Disassembler | `riscv64-unknown-elf-objdump` |
| Simulator | `spike` (RISC-V ISA simulator) with `pk` (proxy kernel) |
| Editors | `vim`, `leafpad` |

---

## 3. Theory

### 3.1 What Is an ISA?

An **Instruction Set Architecture (ISA)** is the contract between software and hardware. It specifies:

- the instructions a processor can execute,
- the registers visible to the programmer,
- how memory is addressed and accessed,
- how exceptions and interrupts are handled.

Any processor that implements the same ISA can run the same compiled program, regardless of how the chip is built internally. The ISA is therefore the boundary between what software can rely on and what hardware designers are free to change.

### 3.2 Why RISC-V?

RISC-V (pronounced "risk-five") is an **open and royalty-free** ISA that originated at the University of California, Berkeley. Compared with proprietary ISAs, its main advantages are:

| Advantage | Description |
|---|---|
| Openness | Anyone can design, build and sell a RISC-V processor without license fees. |
| Simplicity | A small base set of instructions that is easy to implement and verify. |
| Modularity | Optional extensions let designers add only what an application needs. |
| Extensibility | Reserved opcode space allows custom instructions. |
| Growing ecosystem | Compilers, simulators, operating systems and open-source cores are widely available. |

### 3.3 Base ISAs and Extensions

The ISA name states the register width and the extensions it includes.

| Name | Meaning |
|---|---|
| `RV32I` | 32-bit base integer ISA |
| `RV64I` | 64-bit base integer ISA |
| `M` | Integer multiplication and division |
| `A` | Atomic instructions |
| `F` / `D` | Single / double precision floating point |
| `C` | Compressed 16-bit instructions |

For example, `rv32im` is a 32-bit core with the base integer ISA plus multiply and divide, while `rv64i` is a plain 64-bit integer core. This naming is used directly in the compiler flag `-march`.

### 3.4 Registers and Instruction Formats

RISC-V is a **load/store architecture**: only load and store instructions access memory, and all other instructions operate on registers.

- There are **32 general-purpose integer registers**, `x0` to `x31`.
- `x0` is hard-wired to zero. Reads return 0 and writes are ignored.
- The **program counter (PC)** holds the address of the current instruction.
- Base instructions are a fixed 32 bits wide, which keeps decoding simple.

The base ISA groups instructions into a few formats:

| Format | Used for | Examples |
|---|---|---|
| R-type | Register-to-register operations | `add`, `sub` |
| I-type | Operations with an immediate, and loads | `addi`, `lw` |
| S-type | Stores | `sw` |
| B-type | Conditional branches | `beq`, `blt` |
| U-type | Upper immediates (large constants) | `lui`, `auipc` |
| J-type | Jumps | `jal` |

### 3.5 Basic Keywords

| Keyword | Meaning |
|---|---|
| Instruction | A single machine operation such as add, load or branch |
| Register | Small, fast storage inside the CPU |
| Opcode | The field of an instruction that selects the operation |
| Immediate | A constant value encoded inside an instruction |
| Assembly | Human-readable text form of machine instructions |
| Machine code | The binary encoding the processor executes |
| Pseudo-instruction | An assembler shortcut that expands into real instructions (for example `li`, `mv`, `ret`) |
| ELF | The executable file format produced by the linker |
| Extension | An optional feature set added to the base ISA |

### 3.6 From C Source to a Running Program

```
 C source ──► Preprocessor ──► Compiler ──► Assembler ──► Linker ──► Executable (ELF)
 (.c)         (#include,       (C to        (assembly     (combine     (runs on hardware
              #define)         assembly)     to object)    objects      or a simulator)
                                                           + libs)
```

1. **Preprocessing** expands `#include` and `#define` directives.
2. **Compilation** translates C into assembly for the target ISA.
3. **Assembly** converts assembly into object code.
4. **Linking** combines object files and libraries and assigns final addresses.
5. **Execution** happens on real hardware or on a simulator such as Spike.

### 3.7 The GNU RISC-V Toolchain

Because the program is built on an x86 PC but runs on a RISC-V target, this is **cross-compilation**.

| Tool | Purpose |
|---|---|
| `riscv64-unknown-elf-gcc` | Compiler driver (preprocess, compile, assemble, link) |
| `riscv64-unknown-elf-objdump` | Disassembles binaries to inspect instructions |
| `spike` | Functional simulator of a RISC-V processor |
| `pk` | Proxy kernel that provides basic system calls such as `printf` for programs running on Spike |

Compiler flags used in this work:

| Flag | Purpose |
|---|---|
| `-march=rv64i` | Selects the target ISA and extensions |
| `-mabi=lp64` | Selects the data model and calling convention (explained in Day 2) |
| `-O1`, `-Ofast` | Selects the optimization level |
| `-o <name>` | Names the output file |

---

## 4. Lab 1: Sum of 1 to N on the Host PC

> **Aim:** Write a C program that sums the numbers from 1 to N and verify it on the host PC before moving to RISC-V.

### 4.1 Program

`sum1ton.c` uses a `for` loop to accumulate the sum in the variable `sum`. The first version used `n = 5`.

```c
for (i = 1; i <= n; ++i) {
    sum += i;
}
```

<p align="center">
  <img width="800" alt="sum1ton.c source code" src="https://github.com/user-attachments/assets/89bf3426-4eed-41d9-9559-afe074b412e0" /><br>
  <em>Figure 4.1: Source code of sum1ton.c</em>
</p>

### 4.2 Compile and Run

The program was compiled with the native `gcc` and executed with `./a.out`. For `n = 5` the output is **15**.

```bash
gcc sum1ton.c
./a.out
```

<p align="center">
  <img width="800" alt="Output for n = 5" src="https://github.com/user-attachments/assets/323ee664-7dad-4186-b235-5acf5f85e28c" /><br>
  <em>Figure 4.2: Native compilation and output for n = 5</em>
</p>

### 4.3 Changing N to 100

The value of `n` was changed to 100 and a newline was added to the `printf` format string. The output is **5050**.

<p align="center">
  <img width="800" alt="Output for n = 100" src="https://github.com/user-attachments/assets/6f9d552e-e270-4480-9a99-d90569c3fe05" /><br>
  <em>Figure 4.3: Output for n = 100</em>
</p>

### 4.4 Verification

The result can be checked with the closed-form formula for the sum of the first N natural numbers:

```
sum = N x (N + 1) / 2

N = 5   ->  5 x 6 / 2     = 15
N = 100 -> 100 x 101 / 2  = 5050
```

Both values match the program output, so the C program is correct.

> **Observation:** With `printf("...%d")` and no newline, the shell prompt appears on the same line as the output. Adding `\n` to the format string fixes this (see [Troubleshooting Notes](#9-troubleshooting-notes)).

<p align="center">
  <img width="800" alt="Output without newline" src="https://github.com/user-attachments/assets/77603874-6241-4561-9dcc-a32587f63876" /><br>
  <em>Figure 4.4: Prompt appearing on the same line when no newline is used</em>
</p>

---

## 5. Lab 2: Cross-Compiling for RISC-V and Running on Spike

> **Aim:** Build the same program for a 64-bit RISC-V target and run it on the Spike simulator.

### 5.1 Commands

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
spike pk sum1ton.o
```

| Part | Description |
|---|---|
| `riscv64-unknown-elf-gcc` | The cross compiler |
| `-march=rv64i`, `-mabi=lp64` | Select a 64-bit integer-only target |
| `spike pk sum1ton.o` | Runs the executable under the proxy kernel |
| `bbl loader` | Boot message printed first by the proxy kernel |

### 5.2 Result

The first compile attempt failed with *No such file or directory* because of a wrong file name (`sum1ton1.c`). After checking the file with `ls -ltr` and correcting the name, the program was compiled with `-Ofast` and run on Spike. The output is **5050**, identical to the result on the host PC.

<p align="center">
  <img width="800" alt="Spike output" src="https://github.com/user-attachments/assets/59ba2c1e-da57-4f4b-a30f-83ed7db1b0c6" /><br>
  <em>Figure 5.1: Cross-compilation and execution on Spike</em>
</p>

> **Inference:** The same C source produces the same result on both architectures. Only the generated machine code differs.

---

## 6. Lab 3: Disassembly and Compiler Optimization Levels

> **Aim:** Inspect the machine code produced by the compiler and compare optimization levels.

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

### 6.1 Whole-File View

The disassembly contains much more than `main`. The linker adds startup code and library routines (for example `__moddi3` and `__clzdi2`), so `main` has to be located by searching for `<main>`.

<p align="center">
  <img width="800" alt="Full disassembly" src="https://github.com/user-attachments/assets/f2dd3b86-3213-4b7f-9503-8e9f9edfe927" /><br>
  <em>Figure 6.1: Disassembly of the complete executable</em>
</p>

### 6.2 Optimization Level `-O1`

At `-O1`, `main` is about **15 instructions** long. The compiler has already computed the final sum at compile time (`lui a2,0x1` followed by `addi a2,a2,954`, which is 4096 + 954 = 5050). However, an empty countdown loop remains (`li a5,100`, then `addiw a5,a5,-1` and `bnez a5`) that still runs 100 times without doing useful work.

<p align="center">
  <img width="800" alt="main at -O1" src="https://github.com/user-attachments/assets/1ffbabcc-7d53-492d-b672-3c68dca351ef" /><br>
  <em>Figure 6.2: Disassembly of main at -O1</em>
</p>

### 6.3 Optimization Level `-Ofast`

At `-Ofast`, `main` shrinks to about **12 instructions**. The result 5050 is still loaded as a constant, and the empty loop is removed completely.

<p align="center">
  <img width="800" alt="main at -Ofast" src="https://github.com/user-attachments/assets/743cc6f2-a619-4ac1-a2a2-27d72ad7602a" /><br>
  <em>Figure 6.3: Disassembly of main at -Ofast</em>
</p>

### 6.4 Comparison

| Aspect | `-O1` | `-Ofast` |
|---|---|---|
| Instructions in `main` | about 15 | about 12 |
| Sum computed at compile time | Yes | Yes |
| Leftover empty countdown loop | Yes | No |

### 6.5 Reading the `-Ofast` Code

| Instruction | Purpose |
|---|---|
| `lui a2,0x1` / `addi a2,a2,954` | Build the constant 5050 in `a2` (third `printf` argument) |
| `lui a0,0x21` / `addi a0,a0,384` | Build the address of the format string in `a0` |
| `addi sp,sp,-16` | Allocate 16 bytes on the stack |
| `li a1,100` | Load `n = 100` as the second `printf` argument |
| `sd ra,8(sp)` | Save the return address before calling another function |
| `jal ra,<printf>` | Call `printf` |
| `ld ra,8(sp)` | Restore the return address |
| `li a0,0` | Set the return value of `main` to 0 |
| `addi sp,sp,16` | Free the stack space |
| `ret` | Return to the caller |

> **Inference:** A higher optimization level reduces instruction count, which reduces execution time and code size. The generated code is also harder to map back to the C source line by line.

---

## 7. Lab 4: Debugging with Spike

> **Aim:** Execute the program one instruction at a time and observe register values.

### 7.1 Commands

```bash
spike -d pk sum1ton.o
```

| Spike command | Action |
|---|---|
| `until pc 0 100b0` | Run until core 0 reaches the address `0x100b0` (start of `main`) |
| `reg 0 a2` | Print register `a2` of core 0 |
| `Enter` | Execute the next instruction |
| `q` | Quit the debugger |

<p align="center">
  <img width="800" alt="Spike debug session" src="https://github.com/user-attachments/assets/7dff6e51-d95a-47af-a646-00a6e65098c1" /><br>
  <em>Figure 7.1: Starting a Spike debug session</em>
</p>

### 7.2 Observations

| Step | Instruction executed | Register change |
|---|---|---|
| Before `main` | none | `a2 = 0x0` |
| `lui a2,0x1` | load upper immediate | `a2 = 0x1000` |
| `lui a0,0x21` | load upper immediate | `a0 = 0x21000` |
| `addi sp,sp,-16` | allocate stack frame | `sp: 0x3ffffffb50 -> 0x3ffffffb40` |

The stack pointer decreases by 16 (`0x10`) bytes, which confirms that **the stack grows toward lower addresses**.

<p align="center">
  <img width="800" alt="Register values during stepping" src="https://github.com/user-attachments/assets/d24bb047-d9b1-402c-be8c-01d724ad9e6a" /><br>
  <em>Figure 7.2: Register values while stepping through main</em>
</p>

---

## 8. Lab 5: Signed and Unsigned Integer Limits

> **Aim:** Find the largest and smallest values that integer types can represent.

### 8.1 Theory

For an integer type with `n` bits:

| Representation | Range |
|---|---|
| Unsigned | 0 to 2^n - 1 |
| Signed (two's complement) | -2^(n-1) to 2^(n-1) - 1 |

| Type width | Unsigned maximum | Signed range |
|---|---|---|
| 32-bit | 4294967295 | -2147483648 to 2147483647 |
| 64-bit | 18446744073709551615 | -9223372036854775808 to 9223372036854775807 |

### 8.2 Unsigned Program

`unsignedHighest.c` computes a power of two with `pow()` and stores the result in an `unsigned long long`. The output is printed with `%llu`.

<p align="center">
  <img width="800" alt="unsignedHighest.c" src="https://github.com/user-attachments/assets/91bf127a-4072-40a4-95f8-79cd9e968f47" /><br>
  <em>Figure 8.1: unsignedHighest.c and its output</em>
</p>

With an exponent larger than 64 the printed value is **18446744073709551615**, the largest 64-bit unsigned value (2^64 - 1). With `pow(2,10) - 1` the output is **1023**.

### 8.3 Signed Program

`signedhighest.c` stores the result in a signed `long long` and prints it with `%lld`. Multiplying `pow(2,10)` by -1 gives **-1024**.

<p align="center">
  <img width="800" alt="signedhighest.c" src="PASTE_ORIGINAL_op10_IMAGE_URL_HERE" /><br>
  <em>Figure 8.2: signedhighest.c and its output</em>
</p>

### 8.4 Results

The signed experiment finished with the 32-bit signed limits: highest **2147483647** and lowest **-2147483648**.

<p align="center">
  <img width="800" alt="32-bit signed limits" src="https://github.com/user-attachments/assets/6ca5c6be-818f-4045-a2ea-0b49cedbb47f" /><br>
  <em>Figure 8.3: 32-bit signed limits</em>
</p>

### 8.5 Note on the Method

`pow()` returns a `double`. Converting a value that is outside the range of the target integer type is undefined behavior in C, so the saturated result seen for very large exponents is specific to this platform. For a portable result, use the constants in `<limits.h>` (for example `ULLONG_MAX`, `INT_MAX`, `INT_MIN`).

---

## 9. Troubleshooting Notes

| Problem | Cause | Fix |
|---|---|---|
| `No such file or directory` when compiling | Wrong file name typed | Check with `ls -ltr` and correct the name |
| Output and prompt on the same line | No newline in `printf` | Add `\n` at the end of the format string |
| Literal `/n` printed in the output | Slash typed instead of backslash | Use `\n` |
| `couldn't open ELF program` | The file was not built, or a wrong name was given | Rebuild and confirm the file exists with `ls` |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Another package process is running | Wait for it to finish, then retry `sudo apt install` |
| `Failed to load module "canberra-gtk-module"` | Missing GTK sound module | Harmless warning; the editor still works |

---

## 10. Command Reference

```bash
# Native build and run
gcc sum1ton.c
./a.out

# Cross-compile for RISC-V
riscv64-unknown-elf-gcc -O1    -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c

# Run on the simulator
spike pk sum1ton.o

# Disassemble
riscv64-unknown-elf-objdump -d sum1ton.o | less

# Debug on the simulator
spike -d pk sum1ton.o
(spike) until pc 0 100b0
(spike) reg 0 a2
(spike) q
```

---

## 11. Key Takeaways

- An ISA is the hardware/software contract, and RISC-V is an open, modular and royalty-free ISA.
- Registers `x0` to `x31` hold data, and `x0` is always zero.
- The GNU toolchain cross-compiles C into RISC-V machine code, `objdump` shows the generated assembly, and Spike executes and debugs it.
- Optimization levels change the instruction count significantly for the same C code.
- The stack grows downward, and a function allocates space by subtracting from `sp`.
- Integer ranges depend on the bit width and on whether the type is signed or unsigned.

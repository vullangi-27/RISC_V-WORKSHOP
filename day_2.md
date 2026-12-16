# Day 2: Introduction to the ABI and the Basic Verification Flow

This report documents Day 2 of the RISC-V workshop. It covers the Application Binary Interface (ABI), a lab in which a C program calls a function written in RISC-V assembly, and the basic flow used to verify a RISC-V core in simulation with the PicoRV32 processor.

| Field | Details |
|---|---|
| **Session ID** | RV Day 2 |
| **Title** | Introduction to ABI and basic verification flow |
| **Sub-session** | RV-D2SK1: Application Binary Interface (ABI) |
| **Lecture** | RV_D2SK1_L1: Introduction to Application Binary Interface |

---

## Table of Contents

1. [Objectives](#1-objectives)
2. [Theory: Application Binary Interface](#2-theory-application-binary-interface)
3. [Lab 1: Calling an Assembly Function from C](#3-lab-1-calling-an-assembly-function-from-c)
4. [Theory: Basic Verification Flow](#4-theory-basic-verification-flow)
5. [Lab 2: Building the Firmware Image](#5-lab-2-building-the-firmware-image)
6. [Lab 3: Examining the Hex Files](#6-lab-3-examining-the-hex-files)
7. [Lab 4: Testbench and Processor Core](#7-lab-4-testbench-and-processor-core)
8. [Lab 5: Running the Simulation](#8-lab-5-running-the-simulation)
9. [Troubleshooting Notes](#9-troubleshooting-notes)
10. [Command Reference](#10-command-reference)
11. [Key Takeaways](#11-key-takeaways)

---

## 1. Objectives

- Understand what an ABI is and how it differs from an ISA and an API.
- Learn the RISC-V register conventions and the calling convention.
- Write an assembly function and call it from a C program.
- Read compiler-generated assembly and identify argument passing, return values and stack usage.
- Understand each step of the flow that converts C and assembly into a memory image for a processor core.
- Understand the structure of a Verilog testbench and the configurable parameters of the PicoRV32 core.

---

## 2. Theory: Application Binary Interface

### 2.1 What Is an ABI?

The **Application Binary Interface (ABI)** is the set of rules that allows separately compiled pieces of code to work together at the binary level. While the ISA defines what the hardware can do, the ABI defines how software uses it. It specifies:

- the size and alignment of data types,
- which registers carry function arguments and return values,
- which registers a function must preserve and which it may overwrite,
- how the stack is organized,
- how system calls are made.

### 2.2 ISA, ABI and API

| Term | Level | Describes |
|---|---|---|
| ISA | Hardware and software boundary | The instructions and registers the processor provides |
| ABI | Binary boundary | How compiled code uses registers, memory and the stack so that modules link and call each other correctly |
| API | Source-code boundary | The functions and types a library exposes to programmers |

Because of the ABI, a function written in assembly can be called from compiled C code, and code built by different compilers can be linked together.

### 2.3 Data Model: `ilp32` and `lp64`

The `-mabi` option must match the `-march` option.

| ABI | Used with | `int` | `long` | Pointer |
|---|---|---|---|---|
| `ilp32` | `rv32*` | 32 bit | 32 bit | 32 bit |
| `lp64` | `rv64*` | 32 bit | 64 bit | 64 bit |

### 2.4 Register Conventions

| Register | ABI name | Role | Preserved across calls |
|---|---|---|---|
| `x0` | `zero` | Constant zero | n/a |
| `x1` | `ra` | Return address | No (caller saves) |
| `x2` | `sp` | Stack pointer | Yes |
| `x3` | `gp` | Global pointer | n/a |
| `x4` | `tp` | Thread pointer | n/a |
| `x5` to `x7`, `x28` to `x31` | `t0` to `t6` | Temporaries | No |
| `x8`, `x9`, `x18` to `x27` | `s0` to `s11` | Saved registers | Yes |
| `x10`, `x11` | `a0`, `a1` | Arguments and return values | No |
| `x12` to `x17` | `a2` to `a7` | Arguments | No |

### 2.5 Calling Convention

- The first eight integer arguments are passed in `a0` to `a7`. Further arguments go on the stack.
- The return value is placed in `a0` (and `a1` for a second value).
- The caller calls a function with `jal ra, <function>`, which stores the return address in `ra`.
- The callee returns with `ret`, which is a pseudo-instruction for `jalr x0, 0(ra)`.
- A function that calls other functions must save `ra` on the stack first, because the nested call overwrites it.
- The stack grows toward lower addresses and the stack pointer is kept 16-byte aligned.
- A function that does not call any other function (a leaf function) and uses only temporaries and argument registers needs no stack frame.

### 2.6 Pseudo-Instructions Used in This Lab

| Pseudo-instruction | Real instruction |
|---|---|
| `li a1,10` | `addi a1, x0, 10` |
| `mv a2,a0` | `addi a2, a0, 0` |
| `ret` | `jalr x0, 0(ra)` |
| `j label` | `jal x0, label` |

---

## 3. Lab 1: Calling an Assembly Function from C

> **Aim:** Write a function in RISC-V assembly, call it from C, and verify the register usage dictated by the ABI.

### 3.1 The C Program

`1to9_custom.c` declares an external function `load(int x, int y)` and calls it from `main` with the arguments `0x0` and `count + 1`, where `count = 9`. The returned value is printed.

```c
extern int load(int x, int y);

int main() {
    int result = 0;
    int count = 9;
    result = load(0x0, count + 1);
    printf("Sum of number from 1 to %d is %d\n", count, result);
}
```

### 3.2 The Assembly Function

`load.S` implements the summation loop.

```asm
.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero     # sum = 0
    add  a2, a0, a1       # limit = a0 + a1 (= 10)
    add  a3, a0, zero     # counter = a0 (= 0)

loop:
    add  a4, a3, a4       # sum = sum + counter
    addi a3, a3, 1        # counter = counter + 1
    blt  a3, a2, loop     # repeat while counter < limit
    add  a0, a4, zero     # return value in a0
    ret
```

<p align="center">
  <img width="800" alt="load.S and 1to9_custom.c" src="https://github.com/user-attachments/assets/0f24296a-385b-4df4-99ef-c8d65e9f1bb0" /><br>
  <em>Figure 3.1: The C program and the assembly function</em>
</p>

| Directive | Meaning |
|---|---|
| `.section .text` | Place the following code in the code section |
| `.global load` | Make the symbol `load` visible to the linker so C can call it |
| `.type load, @function` | Mark `load` as a function symbol |

### 3.3 Execution Trace

For the call `load(0, 10)` the registers evolve as follows:

| Iteration | `a3` (counter) before | `a4` (sum) after | `a3` after |
|---|---|---|---|
| 1 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 |
| 3 | 2 | 3 | 3 |
| 4 | 3 | 6 | 4 |
| 5 | 4 | 10 | 5 |
| 6 | 5 | 15 | 6 |
| 7 | 6 | 21 | 7 |
| 8 | 7 | 28 | 8 |
| 9 | 8 | 36 | 9 |
| 10 | 9 | 45 | 10 |

After the tenth iteration `a3 = 10`, so `blt a3,a2,loop` is no longer taken. The final value `a4 = 45` is copied to `a0` and returned. Starting the counter at 0 does not change the result, so the printed message "sum from 1 to 9" is correct: **45**.

### 3.4 ABI in the Generated Code

The disassembly of the compiled program shows how `main` follows the calling convention.

<p align="center">
  <img width="800" alt="Disassembly of main" src="https://github.com/user-attachments/assets/9631325a-8322-4ed5-bdbc-65ed624e6ce0" /><br>
  <em>Figure 3.2: Disassembly of main showing the ABI in use</em>
</p>

| Instruction | ABI role |
|---|---|
| `addi sp,sp,-16` | Allocate a 16-byte stack frame |
| `li a1,10` | Second argument (`count + 1`) |
| `li a0,0` | First argument (`0x0`) |
| `sd ra,8(sp)` | Save the return address, because `main` calls other functions |
| `jal ra,<load>` | Call `load`; `ra` receives the return address |
| `mv a2,a0` | Move the returned value into `a2`, the third `printf` argument |
| `li a1,9` | Second `printf` argument (`count`) |
| `lui a0,0x21` / `addi a0,a0,416` | First `printf` argument: address of the format string |
| `jal ra,<printf>` | Call `printf` |
| `ld ra,8(sp)` | Restore the return address |
| `li a0,0` | Return value of `main` |
| `addi sp,sp,16` / `ret` | Release the stack frame and return |

> **Inference:** `main` is a non-leaf function, so it saves and restores `ra` and uses a stack frame. `load` is a leaf function that uses only `a0` to `a4`, so it needs no stack frame at all.

---

## 4. Theory: Basic Verification Flow

**Verification** checks that a hardware design behaves as intended. In this flow, a program is compiled for the target ISA, loaded into a simulated memory and executed by a Verilog model of a processor core (PicoRV32). The result is compared with the expected behavior.

### 4.1 Flow Overview

```
 1to9_custom.c   load.S   syscalls.c            start.S
        |           |          |                   |
        +-----------+----------+                   |
                    |  compile + link              |  assemble + link
                    |  (riscv.ld)                  |  (start.ld)
                    v                              v
              firmware.elf                     start.elf
                    |                              |
                    +--------- objcopy -O verilog -+
                                   |
                               firmware.hex  (byte per entry)
                                   |  hex8tohex32.py
                                   v
                              firmware32.hex (word per line)
                                   |
        testbench.v + picorv32.v --+--> iverilog --> testbench.vvp --> vvp
```

### 4.2 Files Involved

| File | Purpose |
|---|---|
| `1to9_custom.c`, `load.S` | The application: C main program and assembly function |
| `syscalls.c` | Minimal system-call support so that the firmware can run without an operating system |
| `start.S` / `start.ld` | Start-up code that runs first after reset, and its linker script |
| `riscv.ld` | Linker script that defines where the program is placed in memory |
| `hex8tohex32.py` | Converts a byte-wise hex file to a 32-bit word hex file |
| `testbench.v` | Verilog module that provides clock, reset and memory to the core |
| `picorv32.v` | Verilog model of the PicoRV32 RISC-V core |

---

## 5. Lab 2: Building the Firmware Image

> **Aim:** Run the build script that creates the firmware image and compiles the simulation.

### 5.1 Script `rv32im.sh`

<p align="center">
  <img width="800" alt="rv32im.sh" src="https://github.com/user-attachments/assets/83fa2ba0-8a92-4b7a-8aec-33dcd2619ba1" /><br>
  <em>Figure 5.1: Build script rv32im.sh</em>
</p>

The script targets a 32-bit core with multiply and divide (`-march=rv32im`, `-mabi=ilp32`) and performs the following steps:

| Step | Command (abbreviated) | Purpose |
|---|---|---|
| 1 | `riscv64-unknown-elf-gcc -c ... -o 1to9_custom.o 1to9_custom.c` | Compile the C program to an object file |
| 2 | `... -o load.o load.S` | Assemble the assembly function |
| 3 | `... -o syscalls.o syscalls.c` | Compile the system-call stubs |
| 4 | `... -Wl,--gc-sections -o firmware.elf ... -T riscv.ld -lstdc++` | Link all objects into `firmware.elf` using the linker script |
| 5 | `... -nostdlib -o start.elf start.S -T start.ld` | Build the start-up code without the standard library |
| 6 | `riscv64-unknown-elf-objcopy -O verilog start.elf start.tmp` and the same for `firmware.elf` | Convert ELF files to Verilog hex text |
| 7 | `cat start.tmp firmware.tmp > firmware.hex` | Join start-up code and firmware |
| 8 | `python3 hex8tohex32.py firmware.hex > firmware32.hex` | Convert to one 32-bit word per line |
| 9 | `rm -f start.tmp firmware.tmp` | Remove temporary files |
| 10 | `iverilog -o testbench.vvp testbench.v picorv32.v` | Compile the Verilog sources into a simulation model |
| 11 | `chmod -x testbench.vvp` and `vvp -N testbench.vvp` | Run the simulation |

Key options:

| Option | Meaning |
|---|---|
| `-c` | Compile or assemble only, do not link |
| `-T <file>` | Use the given linker script |
| `-Wl,--gc-sections` | Pass `--gc-sections` to the linker so unused sections are discarded |
| `-nostdlib` | Do not link the standard start-up files or libraries |
| `objcopy -O verilog` | Output the binary image in a format that `$readmemh` can read |

---

## 6. Lab 3: Examining the Hex Files

### 6.1 `firmware.hex`

Each line holds 16 bytes. A line beginning with `@` sets the address at which the following bytes are loaded. Two regions are present: one at `@00000000` (the start-up code) and one at `@00010000` (the program).

<p align="center">
  <img width="800" alt="firmware.hex" src="https://github.com/user-attachments/assets/3239ed68-8a19-4661-acc0-42d8a38f3fd4" /><br>
  <em>Figure 6.1: Contents of firmware.hex</em>
</p>

Bytes are stored in **little-endian** order. For example, the first bytes `93 00 00 00` form the 32-bit word `0x00000093`.

### 6.2 `firmware32.hex`

After `hex8tohex32.py`, each line is one 32-bit instruction word. The second region now starts at `@00004000`, because addresses are counted in words: `0x10000 / 4 = 0x4000`.

<p align="center">
  <img width="800" alt="firmware32.hex" src="https://github.com/user-attachments/assets/45ccbde3-a363-4ebd-9ecb-296cde77e1b5" /><br>
  <em>Figure 6.2: Contents of firmware32.hex</em>
</p>

### 6.3 Decoding the Start-Up Code

Decoding the first words of `firmware32.hex` shows what the start-up code does after reset:

| Word | Instruction | Effect |
|---|---|---|
| `00000093` | `addi x1, x0, 0` | Clear `x1` |
| `00000113` | `addi x2, x0, 0` | Clear `x2` |
| `00000193` ... `00000f93` | `addi xN, x0, 0` | Clear `x3` to `x31` |
| `00400137` | `lui x2, 0x400` | Set `sp = 0x400000` (4 MB, the top of memory) |
| `ff010113` | `addi sp, sp, -16` | Reserve 16 bytes of stack |
| `00012023` to `00012623` | `sw x0, 0..12(sp)` | Zero the reserved stack words |
| `7690f06f` | `jal x0, <main program>` | Jump to the program at `0x10000` |

The start-up code therefore initializes all registers to zero, places the stack pointer at the end of the 4 MB memory, and then transfers control to the application.

---

## 7. Lab 4: Testbench and Processor Core

### 7.1 Testbench `testbench.v`

<p align="center">
  <img width="800" alt="testbench.v" src="https://github.com/user-attachments/assets/5fca8e6e-9ce9-4c60-ab66-857ead4814b3" /><br>
  <em>Figure 7.1: Verilog testbench testbench.v</em>
</p>

| Element | Description |
|---|---|
| `` `timescale 1 ns / 1 ps `` | Time unit of 1 ns with 1 ps precision |
| `always #5 clk = ~clk;` | Toggles the clock every 5 ns, giving a 10 ns period (100 MHz) |
| `repeat (100) @(posedge clk); resetn <= 1;` | Holds reset low for 100 clock cycles, then releases it |
| `picorv32 #(.COMPRESSED_ISA(1)) uut (...)` | Instantiates the core under test and overrides one parameter |
| `mem_valid`, `mem_instr`, `mem_ready` | Handshake signals of the core's memory interface |
| `mem_addr`, `mem_wdata`, `mem_wstrb`, `mem_rdata` | Address, write data, byte-write strobes and read data |
| `trap` | Asserted by the core when it stops on a trap condition |
| `localparam MEM_SIZE = 4*1024*1024` | 4 MB of simulated memory |
| `$readmemh("firmware.hex", memory)` | Loads the firmware image into the memory array |

The testbench acts as the "system" around the core: it supplies the clock and reset, answers the core's memory requests from the loaded image, and observes the results.

### 7.2 Processor Core `picorv32.v`

<p align="center">
  <img width="800" alt="picorv32.v" src="https://github.com/user-attachments/assets/373e53f9-b5fb-4758-bf2c-eff9504aa9d3" /><br>
  <em>Figure 7.2: PicoRV32 core module parameters</em>
</p>

PicoRV32 is a small, configurable 32-bit RISC-V core. Its features are enabled or disabled through module parameters:

| Parameter | Value in this copy | Meaning |
|---|---|---|
| `ENABLE_COUNTERS` | 1 | Cycle and instruction counters |
| `ENABLE_REGS_16_31` | 1 | Use all 32 registers (0 would give a 16-register core) |
| `COMPRESSED_ISA` | 0 (testbench sets 1) | Support for 16-bit compressed instructions |
| `ENABLE_MUL` / `ENABLE_DIV` | 0 / 0 | Hardware multiply and divide |
| `ENABLE_IRQ` | 0 | Interrupt support |
| `BARREL_SHIFTER` | 0 | Single-cycle shifts when enabled |
| `CATCH_MISALIGN` / `CATCH_ILLINSN` | 1 / 1 | Trap on misaligned access or illegal instruction |
| `PROGADDR_RESET` | `32'h 0000_0000` | Address of the first instruction after reset |

`PROGADDR_RESET = 0` matches the start-up code placed at `@00000000` in the hex file, which is why execution begins in the start-up code.

> **Note:** `ENABLE_MUL` and `ENABLE_DIV` are 0 in the core defaults, and the testbench overrides only `COMPRESSED_ISA`. If a program built with `-march=rv32im` executes multiply or divide instructions and the simulation stops with a trap, set these parameters to 1 in the testbench instance.

---

## 8. Lab 5: Running the Simulation

The build script ends with `vvp -N testbench.vvp`, which runs the compiled simulation without interactive prompts. During the run:

1. The clock starts and `resetn` is held low for 100 cycles.
2. After reset, the core fetches its first instruction from address 0.
3. The start-up code clears the registers, sets the stack pointer and jumps to the program.
4. The program calls `load`, computes the sum and prints the result.
5. The core halts and the simulation ends.

The expected printed result is **Sum of number from 1 to 9 is 45**, which matches the manual trace in [section 3.3](#33-execution-trace).

---

## 9. Troubleshooting Notes

| Problem | Likely cause | Fix |
|---|---|---|
| `riscv64-unknown-elf-gcc: command not found` | Toolchain not on `PATH` | Add the toolchain `bin` directory to `PATH` |
| Link error: undefined reference to `load` | `load.o` missing from the link command | Include `load.o` in the link step |
| `iverilog: command not found` | Icarus Verilog not installed | Install `iverilog` |
| Simulation prints nothing | `firmware.hex` is missing or not in the run directory | Rebuild and run from the `labs` directory |
| Core traps early | Unsupported instruction (for example multiply or divide with the feature disabled) | Enable `ENABLE_MUL` / `ENABLE_DIV`, or build with a matching `-march` |
| Text editors show `[dos]` for `firmware.hex` | File has Windows line endings | Harmless for `$readmemh`; convert with `dos2unix` if needed |

---

## 10. Command Reference

```bash
# Compile and assemble the application
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.S

# Run the complete flow
chmod +x rv32im.sh
./rv32im.sh

# Inspect the hex files
vim firmware.hex
vim firmware32.hex
```

---

## 11. Key Takeaways

- The ABI defines how compiled code uses registers and the stack, so C and assembly can call each other.
- Arguments are passed in `a0` to `a7`, results come back in `a0`, and `ra` holds the return address.
- Non-leaf functions save `ra` on the stack, while leaf functions can run without a stack frame.
- The verification flow turns C and assembly into an ELF file, then a hex image, then loads it into a simulated memory that the PicoRV32 core executes.
- Reading the machine code in the hex image shows how the start-up code initializes registers and the stack before the program begins.
- Core features such as multiply, divide and compressed instructions are controlled by parameters, and the firmware build options must match them.

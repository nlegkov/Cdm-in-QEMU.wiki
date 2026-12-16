**CdM-16 in QEMU. Software requirements**

*Vladimir Lysakov, Nikita Legkov, Ruslan Bogomolov*

**FR** — Functional Requirements  
**QR** — Quality Requirements

## 1. Purpose

The emulator shall reduce the time it takes to run programs for the CdM-16 teaching processor. Its primary user is a student who builds a program, runs it on a computer and checks the result. A command line and a program image are sufficient to run the emulator.

The student selects the cdm16 machine, supplies a file containing machine code and connects a serial port (UART) if the program needs one. For interactive programs, the student enters data in a terminal and reads the result in the same window.

## 2. Processor and memory

**FR-01. Startup.** QEMU shall provide a separate `cdm16-softmmu` build target. The `qemu-system-cdm16` executable shall load a raw binary image starting at address 0x0000. On reset, the first two bytes set the program counter (PC) and the next two set the processor status word (PS). Each word starts with its low byte. For example, the bytes 00 01 08 00 set PC to 0x0100 and PS to 0x0008.

**FR-02. Instruction execution.** The emulator shall implement the base CdM-16 instruction set, including arithmetic, logic, shifts, data transfers, stack operations, function calls and conditional branches. Once the decoder identifies an instruction and its operands, the translator emits Tiny Code Generator (TCG) operations that QEMU converts into machine code for the host processor.

**FR-03. Memory.** By default, instructions and data shall share 64 KiB of memory. With `harvard=on`, the machine shall provide two independent 64 KiB banks. If address 0x0200 in instruction memory holds 0x5678 and the program writes 0x1234 to the same address in data memory, LCW must return 0x5678 and LDW must return 0x1234.

**FR-04. Interrupts and exceptions.** The processor shall latch the vector number when an external interrupt request arrives and enter the handler when interrupts are enabled. It shall save PC and PS on the stack on entry. A misaligned stack pointer (SP), a misaligned PC and an invalid instruction use vectors 1, 2 and 3 respectively. A failure during handler entry triggers a double fault (vector 4).

## 3. Serial port

**FR-05. UART configuration.** The machine shall run with either no UART or one `cdm_uart` device. The flags register defaults to 0xF000 and the data register to 0xF001. The user can change these addresses with `uart-flags-addr` and `uart-data-addr`. QEMU shall reject equal addresses or addresses outside the 16-bit range at startup and report the error.

**FR-06. Reading and writing.** The program polls the flags register. Bit 0 shall indicate an open connection and bit 1 shall indicate unread data. Reading the data register removes the oldest byte from the queue. An empty queue returns zero. With the connection open, a write to the data register sends one byte to the terminal.

**Check.** Send the bytes 00 80 FF. Once all three bytes are queued, the flags must read 0x03. After the program reads the zero byte, the flags must still read 0x03. After the last byte, they must read 0x01. The byte order and flag transitions must match the Logisim UART.

## 4. Project demonstration

The student runs `fact_uart.bin` in QEMU with the UART connected to a terminal. The program, written in CdM-16 assembly, reads a decimal number, computes its factorial and sends the result through the UART. After each reply it prompts for another number.

**Check.** Enter 5, 0 and 10 in sequence, pressing Enter after each number. The terminal must display “5! = 120”, “0! = 1” and “10! = 3628800”. The last case checks a result that exceeds the capacity of a single 16-bit word. Press q to end the session.

Example launch command. Replace `<build-dir>` with the build directory. The image path is relative to the current directory.

```bash
<build-dir>/qemu-system-cdm16 -M cdm16 \
  -display none -monitor none -serial none \
  -chardev stdio,id=uart -device cdm_uart,chardev=uart \
  -device loader,file=cocas/fact_uart.bin,addr=0,force-raw=on
```

## 5. Emulator verification

**QR-01. Correctness.** In shared memory mode, the tests shall compare R0–R7, PC, SP, PS and the SHA-256 digest of all RAM with a reference trace from `cocoemu-server` at reset and after every instruction up to and including HALT. A mismatch shall identify the program and the step at which it occurred.

**QR-02. Coverage.** The `llvm-cov` report shall show 100% line, function, branch and region coverage for `target/cdm16`, `hw/cdm16` and `hw/char/cdm_uart.c`.

## 6. Performance

**QR-03. Execution time.** For each of the three benchmarks, QEMU shall produce the same result as the CdM-16 reference emulator in less time. Both runs use the same host and input data. The timed interval excludes keyboard input and UART output.

The first program computes F(1000) by repeated addition using multiword arithmetic. The second computes F(35) recursively. The third computes 1000! using multiword arithmetic.

### 6.1. Comparison with the reference emulator

The number in parentheses is the maximum number of CdM-16 instructions per QEMU translation block. The baseline is the Java reference emulator (`cocoemu-server`). We assembled the programs with `cocas`.

Table 1. Program execution time in seconds

| Emulator | F(1000) | F(35) | 1000! |
| :--- | ---: | ---: | ---: |
| QEMU (64) | 0.184377 | 1.915678 | 0.207997 |
| QEMU (32) | 0.182713 | 1.902587 | 0.207264 |
| QEMU (16) | 0.183894 | 1.884397 | 0.207644 |
| QEMU (8) | 0.183624 | 1.882878 | 0.208106 |
| QEMU (4) | 0.308648 | 2.147164 | 0.351255 |
| Reference | 8.162852 | 38.408173 | 8.561462 |
| Mean speedup | 40.85× | 19.78× | 37.84× |

### 6.2. Calculating speedup

For each configuration, divide the reference time by the QEMU time. For example, with a limit of 32 instructions, the speedup for 1000! is 8.561462 / 0.207264 ≈ 41.31. The last row gives the mean of five ratios for each program. The mean across all 15 ratios is 32.82×.

### 6.3. Comparison with Logisim

The `fact_uart.circ` circuit uses the CdM-16 Java component from `logisim-cdm-emulator-0.2.3.jar`. Logisim simulates the clock and the signals between the processor and memory. This circuit does not simulate the individual logic gates inside the processor.

For each input, we assembled `fact.asm` and loaded the same binary image into both environments. We disconnected the UART in a copy of the circuit and ran Logisim 2.7.1 without a graphical interface or a clock rate limit. QEMU used shared memory for code and data.

In Logisim, we timed execution from the first clock tick until the CPU signaled `HALT`. In QEMU, we timed the interval from sending `cont` to receiving the `SHUTDOWN` event. This interval includes QMP communication overhead. Both measurements exclude application startup and image loading.

Table 2. Median execution time in milliseconds

| Input | Logisim, ms | QEMU, ms | Speedup |
| :--- | ---: | ---: | ---: |
| 10! | 243.0621 | 0.4554 | ≈ 534× |
| 50! | 1695.3432 | 0.7160 | ≈ 2368× |

We discarded the first three runs in each environment and took the median of the next seven. Speedup is the Logisim median divided by the QEMU median. We verified each factorial and compared all 65,536 bytes of memory after every run. All results matched.

## 7. Acceptance criteria

Acceptance requires passing FR-01 through FR-06 and QR-01 through QR-03, running the demonstration in Section 4 and providing build and launch instructions. Each repeat of the benchmarks shall record the emulator revisions, host specifications, block size limit and timing boundaries. Set the argument in `fib1.asm` to 35 before assembling the recursive benchmark.

The LLVM disassembler and DWARF stack frame information support future LLDB integration. Debugging in LLDB is outside the acceptance criteria for this release.

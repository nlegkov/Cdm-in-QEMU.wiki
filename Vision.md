**Emulating CdM-16 in QEMU**

*Vladimir Lysakov, Nikita Legkov, Ruslan Bogomolov*

## Project goal

CdM-16 is a 16-bit teaching architecture. Students explore the processor circuit in Logisim and write programs in assembly. A circuit simulator lets them follow signals through the hardware as it executes an instruction. For a long program, simulating each circuit element takes considerable time.

The delay adds up when a student is debugging an algorithm. Computing a large factorial, for example, requires multiword arithmetic. Each time the student changes how the program handles a carry, they have to run it again and wait for every multiplication to finish.

Our goal is to run CdM-16 programs faster while preserving the processor behavior students learn in their coursework.

## How it works

We added CdM-16 support to QEMU, an open-source emulator. QEMU reads instructions in blocks and uses its Tiny Code Generator (TCG) to translate them into machine code for the host computer. When a loop returns to a block that QEMU has already translated, the emulator can reuse that code.

Students assemble a CdM-16 program, load it into QEMU and interact with it in a terminal. For the project demonstration, we will run a program that accepts a number over a serial port (UART) and sends back its factorial. A student who enters 10 will see “10! = 3628800” and can immediately enter another number.

## Results

We compared QEMU with the Java reference emulator for CdM-16 (`cocoemu-server`). Two programs computed Fibonacci numbers and a third computed a factorial. We ran each program in QEMU with five different limits on the number of instructions per block. The mean speedup across the 15 comparisons was 32.82×.

The main result is a working CdM-16 emulator with memory and a UART. We also implemented a disassembler in LLVM and refined the way DWARF describes stack frames. We plan to use this work to support debugging CdM-16 programs in LLDB.

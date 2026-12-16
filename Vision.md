**Emulating CdM-16 in QEMU**

*Vladimir Lysakov, Nikita Legkov, Ruslan Bogomolov*

## Project goal

CdM-16 is a 16-bit teaching architecture. In Logisim, students can follow the signals between the processor, memory and UART. Our circuit uses a Java component for the CdM-16 processor. Logisim propagates signals between components on each clock tick, while Java code models the processor’s internal logic.

The delay adds up when a student is debugging an algorithm. Computing a large factorial, for example, requires multiword arithmetic. Each time the student changes how the program handles a carry, they have to run it again and wait for every multiplication to finish.

Our goal is to run CdM-16 programs faster while preserving the processor behavior students learn in their coursework.

## How it works

We added CdM-16 support to QEMU, an open-source emulator. QEMU reads instructions in blocks and uses its Tiny Code Generator (TCG) to translate them into machine code for the host computer. When a loop returns to a block that QEMU has already translated, the emulator can reuse that code.

Students assemble a CdM-16 program, load it into QEMU and interact with it in a terminal. For the project demonstration, we will run a program that accepts a number over a serial port (UART) and sends back its factorial. A student who enters 10 will see “10! = 3628800” and can immediately enter another number.

## Results

QEMU ran the same CdM-16 program about 534 times faster than Logisim for 10! and 2,368 times faster for 50!. In a separate series of 15 comparisons against the reference emulator `cocoemu-server`, QEMU achieved a mean speedup of 32.82×.

The main result is a working CdM-16 emulator with memory and a UART. We also implemented a disassembler in LLVM and refined the way DWARF describes stack frames. We plan to use this work to support debugging CdM-16 programs in LLDB.

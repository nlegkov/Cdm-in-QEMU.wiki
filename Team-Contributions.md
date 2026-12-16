[Download the task log in Russian (Excel)](https://raw.githubusercontent.com/wiki/nlegkov/Cdm-in-QEMU/CdM-16-tasks-RU.xlsx)

| Team member | Main areas of work |
| --- | --- |
| [Vladimir Lysakov](#vladimir-lysakov) | CPU and machine models, instruction translation, interrupts and the Logisim bridge |
| [Nikita Legkov](#nikita-legkov) | LLVM disassembly, DWARF, stack frames, relocations and performance measurements |
| [Ruslan Bogomolov](#ruslan-bogomolov) | Instruction execution, UART, automated tests, CI and documentation |

Work dates are estimates for September–December 2026. Dates next to links refer to commits, pull requests or wiki revisions. The team recorded the Java bridge work by source file.

## Vladimir Lysakov

| Work dates | Area | Contribution | Sources |
| --- | --- | --- | --- |
| 4 Oct–5 Oct | QEMU | Configured the `cdm16-softmmu` target in Kconfig and Meson. | 7 Oct [a7f1868855](https://github.com/nlegkov/Cdm-in-QEMU/commit/a7f186885534496eb10772c5d3916e6b28b796eb) |
| 5 Oct–7 Oct | QEMU | Defined the base CPU types and added the CPU class to the build. | 7 Oct [a7f1868855](https://github.com/nlegkov/Cdm-in-QEMU/commit/a7f186885534496eb10772c5d3916e6b28b796eb)<br>7 Oct [300eddd2eb](https://github.com/nlegkov/Cdm-in-QEMU/commit/300eddd2eb1ac6adf27620754aac362368c268cf) |
| 6 Oct | QEMU | Removed inherited mirror restrictions and CI settings from the project branch. | 7 Oct [a7f1868855](https://github.com/nlegkov/Cdm-in-QEMU/commit/a7f186885534496eb10772c5d3916e6b28b796eb) |
| 8 Oct | QEMU | Registered the CPU type and defined the CdM-16 registers and flags. | 8 Oct [6b9b270b65](https://github.com/nlegkov/Cdm-in-QEMU/commit/6b9b270b654a441ae2d418fd8e84aa6563ec1b67) |
| 8 Oct | QEMU | Implemented CPU initialization and diagnostic dumps of processor state. | 8 Oct [1696af825b](https://github.com/nlegkov/Cdm-in-QEMU/commit/1696af825bc30c726a87f0845ac9f5ae7059530c) |
| 13 Oct–14 Oct | QEMU | Created the machine model, configured memory and added the machine to the build. | 14 Oct [6fbb320690](https://github.com/nlegkov/Cdm-in-QEMU/commit/6fbb320690a0f3787d5030e0634641ebea9c2d37) |
| 14 Oct–21 Oct | QEMU | Connected translation block generation to the CPU model. | 14 Oct [6fbb320690](https://github.com/nlegkov/Cdm-in-QEMU/commit/6fbb320690a0f3787d5030e0634641ebea9c2d37)<br>21 Oct [441802f81d](https://github.com/nlegkov/Cdm-in-QEMU/commit/441802f81da91fa4577ff7ec2938342dca273eaa) |
| 14 Oct | QEMU | Opened the first pull request and integrated the initial CPU and machine through PR #2. | 14 Oct [PR #2](https://github.com/nlegkov/Cdm-in-QEMU/pull/2)<br>14 Oct [PR #1](https://github.com/nlegkov/Cdm-in-QEMU/pull/1) |
| 20 Oct–21 Oct | QEMU | Implemented the instruction decoder and CPU helper functions. | 21 Oct [441802f81d](https://github.com/nlegkov/Cdm-in-QEMU/commit/441802f81da91fa4577ff7ec2938342dca273eaa) |
| 20 Oct–23 Oct | QEMU | Added TCG translation for group `011` and merged the decoder. | 21 Oct [441802f81d](https://github.com/nlegkov/Cdm-in-QEMU/commit/441802f81da91fa4577ff7ec2938342dca273eaa)<br>23 Oct [PR #3](https://github.com/nlegkov/Cdm-in-QEMU/pull/3) |
| 26 Oct–27 Oct | QEMU | Implemented and merged instruction group `001`. | 27 Oct [d249e9404f](https://github.com/nlegkov/Cdm-in-QEMU/commit/d249e9404f5fa9ecc041491b5a78415b88975112)<br>27 Oct [PR #4](https://github.com/nlegkov/Cdm-in-QEMU/pull/4) |
| 26 Oct–28 Oct | QEMU | Moved branch generation into a separate module and connected it to the translator. | 27 Oct [d249e9404f](https://github.com/nlegkov/Cdm-in-QEMU/commit/d249e9404f5fa9ecc041491b5a78415b88975112)<br>28 Oct [fdf8750852](https://github.com/nlegkov/Cdm-in-QEMU/commit/fdf8750852e9785ffc3a6f6503d5dd0ff6b68099) |
| 27 Oct | QEMU | Adapted the translator interface and group `011` handlers to work with group `001`. | 27 Oct [d249e9404f](https://github.com/nlegkov/Cdm-in-QEMU/commit/d249e9404f5fa9ecc041491b5a78415b88975112) |
| 28 Oct | QEMU | Fixed opcode decoding and merged the group `01000` handler. | 28 Oct [fdf8750852](https://github.com/nlegkov/Cdm-in-QEMU/commit/fdf8750852e9785ffc3a6f6503d5dd0ff6b68099)<br>28 Oct [PR #5](https://github.com/nlegkov/Cdm-in-QEMU/pull/5) |
| 29 Oct | QEMU | Implemented decoding and TCG translation for group `01010`. | 29 Oct [d67752004b](https://github.com/nlegkov/Cdm-in-QEMU/commit/d67752004b9496329e8e3b70a977e7f4567f74d2) |
| 29 Oct | QEMU | Separated instruction and data memory and updated memory accesses in groups `001` and `011`. | 29 Oct [d67752004b](https://github.com/nlegkov/Cdm-in-QEMU/commit/d67752004b9496329e8e3b70a977e7f4567f74d2)<br>29 Oct [PR #6](https://github.com/nlegkov/Cdm-in-QEMU/pull/6) |
| 3 Nov–4 Nov | QEMU | Implemented group `00000` and extended group `100` translation to handle exceptions. | 5 Nov [81f0a8db86](https://github.com/nlegkov/Cdm-in-QEMU/commit/81f0a8db86afc2625c0c2060e9636e8ad1f0936d) |
| 3 Nov–4 Nov | QEMU | Added CPU exception state and calls from TCG to exception handlers. | 5 Nov [81f0a8db86](https://github.com/nlegkov/Cdm-in-QEMU/commit/81f0a8db86afc2625c0c2060e9636e8ad1f0936d) |
| 5 Nov | QEMU | Updated the exception branch from master and merged it back. | 5 Nov [c9f4dee7ed](https://github.com/nlegkov/Cdm-in-QEMU/commit/c9f4dee7ed0a740ff2ad9c5af85fbb34c49f4476)<br>5 Nov [PR #12](https://github.com/nlegkov/Cdm-in-QEMU/pull/12) |
| 6 Nov | QEMU | Implemented condition decoding and group `100` branches. | 6 Nov [2e438e2e5d](https://github.com/nlegkov/Cdm-in-QEMU/commit/2e438e2e5db8dbb7b23beb7b09ab149c78eca5e3) |
| 6 Nov | QEMU | Adapted the `01000` and `01001` handlers to the branch logic and merged the changes. | 6 Nov [2e438e2e5d](https://github.com/nlegkov/Cdm-in-QEMU/commit/2e438e2e5db8dbb7b23beb7b09ab149c78eca5e3)<br>6 Nov [PR #13](https://github.com/nlegkov/Cdm-in-QEMU/pull/13) |
| 7 Nov | QEMU | Moved flag calculations into `trans-flags.c` and used them for shifts. | 8 Nov [f7886a58a2](https://github.com/nlegkov/Cdm-in-QEMU/commit/f7886a58a2290a5de203f46cae14ac12b701155d) |
| 8 Nov | QEMU | Switched arithmetic and logic instructions to the shared flag calculations. | 8 Nov [f7886a58a2](https://github.com/nlegkov/Cdm-in-QEMU/commit/f7886a58a2290a5de203f46cae14ac12b701155d)<br>8 Nov [PR #14](https://github.com/nlegkov/Cdm-in-QEMU/pull/14) |
| 10 Nov | QEMU | Corrected instruction block translation. | 10 Nov [2f41b3676b](https://github.com/nlegkov/Cdm-in-QEMU/commit/2f41b3676b0580b8aded4f9a090bdaca66e987e1) |
| 17 Nov | QEMU | Updated header includes and handling of odd PC values on the UART branch. | 17 Nov [0268bd7823](https://github.com/nlegkov/Cdm-in-QEMU/commit/0268bd7823ab62326edaea6d05da86ed2cabc5ae) |
| 23 Nov | QEMU | Added GPIO inputs for the IRQ vector and validated its range. | 25 Nov [849a570ef8](https://github.com/nlegkov/Cdm-in-QEMU/commit/849a570ef8e5241cedb53efa5e12fff1b29b7795) |
| 24 Nov | QEMU | Latched the IRQ vector until the request was released and passed it to the handler. | 25 Nov [849a570ef8](https://github.com/nlegkov/Cdm-in-QEMU/commit/849a570ef8e5241cedb53efa5e12fff1b29b7795) |
| 24 Nov–25 Nov | QEMU | Moved instruction translators to `target/cdm16/trans` and updated Meson. | 25 Nov [e487e1daf4](https://github.com/nlegkov/Cdm-in-QEMU/commit/e487e1daf4452a18a87a32930f69930ae46527e7) |
| 1 Dec–2 Dec | Java bridge | Registered Bridge in Logisim and configured address, data and interrupt pins. | `BridgeLibrary.java`<br>`Bridge.java` |
| 3 Dec–4 Dec | Java bridge | Implemented a local TCP server on a separate thread with a configurable port. | `Bridge.java` |
| 5 Dec | Java bridge | Queued IRQ events and used ACCEPT to prevent duplicate requests. | `Bridge.java` |
| 6 Dec–7 Dec | Java bridge | Sent EVENT messages and removed events from the queue after matching ACKs. | `Bridge.java` |
| 8 Dec–11 Dec | Java bridge | Received ACK and WRITE messages on a background thread and validated their format and values. | `Bridge.java` |
| 9 Dec–10 Dec | Java bridge | Queued WRITE commands and coordinated transfers with INPUT_CHECK and INPUT_ACCEPT. | `Bridge.java` |
| 12 Dec–13 Dec | Java bridge | Added controls for the Logisim bridge, a RUN indicator and client reconnection. | `Bridge.java` |

## Nikita Legkov

| Work dates | Area | Contribution | Sources |
| --- | --- | --- | --- |
| By 30 Sep | QEMU | Forked QEMU for the CdM-16 port. | [Repository](https://github.com/nlegkov/Cdm-in-QEMU) |
| 30 Sep | QEMU | Defined the goals and scope of the emulator in the project vision. | 30 Sep [3d53f3709f](https://github.com/nlegkov/Cdm-in-QEMU/commit/3d53f3709f927b2a91b391476422994869d0e6fb) |
| 30 Sep | QEMU | Described how QEMU decodes CdM-16 instructions and translates them through TCG. | 30 Sep [3d53f3709f](https://github.com/nlegkov/Cdm-in-QEMU/commit/3d53f3709f927b2a91b391476422994869d0e6fb) |
| 30 Sep | QEMU | Defined the build and program execution checks for accepting the emulator. | 30 Sep [3d53f3709f](https://github.com/nlegkov/Cdm-in-QEMU/commit/3d53f3709f927b2a91b391476422994869d0e6fb) |
| 30 Sep | QEMU | Clarified the intended audience and removed repeated material from the vision. | 30 Sep [4a09df8521](https://github.com/nlegkov/Cdm-in-QEMU/commit/4a09df8521429a17c07934818dee72fd6823cb66) |
| 19 Nov | LLVM | Implemented the initial CdM-16 disassembler and integrated it into the LLVM build. | 23 Nov [eb5641873f](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/eb5641873fa36763d89d1925faae1d447660e58e) |
| 19 Nov | LLVM | Added basic disassembly tests. | 23 Nov [eb5641873f](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/eb5641873fa36763d89d1925faae1d447660e58e) |
| 19 Nov | LLVM | Extended TableGen instruction formats and decoded signed operands and stack offsets. | 23 Nov [7dc4083909](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/7dc40839091f2ceb5dbd1b30011cc98d239075db) |
| 20 Nov | LLVM | Added regression tests for basic instructions, branches and immediate operands. | 23 Nov [7dc4083909](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/7dc40839091f2ceb5dbd1b30011cc98d239075db) |
| 20 Nov | LLVM | Preserved the operand format when decoding negative instruction variants. | 23 Nov [f4707b5ab8](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/f4707b5ab885d111566c2e3c09aa89b700f02b8b) |
| 20 Nov | LLVM | Decoded imm6 operands for ALU instructions and LDI, and imm9 operands for PUSH and JSR. | 23 Nov [f4707b5ab8](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/f4707b5ab885d111566c2e3c09aa89b700f02b8b) |
| 21 Nov | LLVM | Decoded byte offsets and converted SP- and FP-relative word offsets to bytes. | 23 Nov [f4707b5ab8](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/f4707b5ab885d111566c2e3c09aa89b700f02b8b) |
| 21 Nov | LLVM | Connected LLVM MC register and offset decoders to TableGen operand definitions. | 23 Nov [124f1507ee](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/124f1507ee3202fafceadc7f778ba59e5002b584) |
| 21 Nov–22 Nov | LLVM | Tested assembler and disassembler interoperability and branch relaxation. | 23 Nov [124f1507ee](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/124f1507ee3202fafceadc7f778ba59e5002b584) |
| 22 Nov | LLVM | Added tests for truncated instruction streams and mixed instruction lengths. | 23 Nov [124f1507ee](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/124f1507ee3202fafceadc7f778ba59e5002b584) |
| 22 Nov | LLVM | Updated the CI build for the CdM target. | 23 Nov [124f1507ee](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/124f1507ee3202fafceadc7f778ba59e5002b584) |
| 22 Nov–23 Nov | LLVM | Refined tests for absolute branches and call disassembly. | 23 Nov [15e4564fb7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/15e4564fb76accf0d273cff528bff08d015337d4) |
| 23 Nov | LLVM | Checked byte and word offsets relative to the frame and stack pointers. | 23 Nov [15e4564fb7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/15e4564fb76accf0d273cff528bff08d015337d4) |
| 23 Nov | LLVM | Updated disassembly tests for imm6, imm9 and imm16 operands. | 23 Nov [15e4564fb7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/15e4564fb76accf0d273cff528bff08d015337d4) |
| 23 Nov | LLVM | Refined tests for shifts and NOP decoding. | 23 Nov [15e4564fb7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/15e4564fb76accf0d273cff528bff08d015337d4) |
| 1 Dec | LLVM | Added CdM debug information to Clang and a basic DWARF 4 test. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 1 Dec | LLVM | Checked DWARF output for inline functions, interrupt handlers and split values. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 2 Dec | LLVM | Generated call frame information (CFI) for function prologues and epilogues. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 2 Dec | LLVM | Described interrupt handler frames in CFI. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 2 Dec | LLVM | Defined initial frame and return address rules and tracked stack pointer changes. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 2 Dec | QEMU | Helped compare assembly examples against Logisim reference results. | [Tests](https://github.com/nlegkov/Cdm-in-QEMU/commit/557f77604214ee2dd343d577c8b8849ea8161275) |
| 3 Dec | LLVM | Restored CFI rules for registers and enabled CFI generation without exception handling. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 3 Dec | LLVM | Separated the CdM pointer size from the DWARF address size. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 3 Dec | LLVM | Implemented CdM relocations in LLVM MC, ELF object files and LLD. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 4 Dec | LLVM | Added tests for valid and invalid ELF relocations. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 4 Dec | LLVM | Tested CFI and DWARF generation in the code generator. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 5 Dec | LLVM | Updated the CI workflow for LLVM changes. | 5 Dec [2c5849b2e7](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/2c5849b2e78651de3ad536bc60c14f8a50714f80) |
| 5 Dec | LLVM | Strengthened DWARF and CFI checks and cleaned up the code. | 5 Dec [e038c86ae5](https://github.com/nlegkov/cdm16-llvm-neo-lldb/commit/e038c86ae579ab26d5fc828460a2514e4b9341a2) |
| 16 Dec | QEMU | Compared QEMU and Logisim execution times for 10! and 50! using the median of seven runs. | [SRS, § 6.3](https://github.com/nlegkov/Cdm-in-QEMU/wiki/SRS/81f9d0930c8993ba29703cec9dc4d0cc09075183) |
| 16 Dec | QEMU | Verified the factorial results and compared all 65,536 bytes of memory after each run. | [SRS, § 6.3](https://github.com/nlegkov/Cdm-in-QEMU/wiki/SRS/81f9d0930c8993ba29703cec9dc4d0cc09075183) |

## Ruslan Bogomolov

| Work dates | Area | Contribution | Sources |
| --- | --- | --- | --- |
| 1 Nov–2 Nov | QEMU | Added A.10 decoding and implemented AND, OR, XOR and BIC with flag updates. | 2 Nov [1dc0ac99ad](https://github.com/nlegkov/Cdm-in-QEMU/commit/1dc0ac99ad2ed4706b6e1e690a8b87586c05fadf) |
| 1 Nov–2 Nov | QEMU | Implemented ADD, ADDC, SUB and SUBC and merged the three-operand instructions. | 2 Nov [1dc0ac99ad](https://github.com/nlegkov/Cdm-in-QEMU/commit/1dc0ac99ad2ed4706b6e1e690a8b87586c05fadf)<br>2 Nov [PR #7](https://github.com/nlegkov/Cdm-in-QEMU/pull/7) |
| 3 Nov | QEMU | Implemented two-register addressing and byte and word loads and stores. | 3 Nov [f1bcf9cc13](https://github.com/nlegkov/Cdm-in-QEMU/commit/f1bcf9cc1353ccc8d90ebaab1a9203b498cec3da) |
| 3 Nov | QEMU | Added reads from instruction memory and merged group A.7. | 3 Nov [f1bcf9cc13](https://github.com/nlegkov/Cdm-in-QEMU/commit/f1bcf9cc1353ccc8d90ebaab1a9203b498cec3da)<br>3 Nov [PR #8](https://github.com/nlegkov/Cdm-in-QEMU/pull/8) |
| 4 Nov | QEMU | Implemented NEG, NOT, SXT and SCL and connected group A.12 to the decoder. | 5 Nov [430663ae65](https://github.com/nlegkov/Cdm-in-QEMU/commit/430663ae65741a61e43c272e80eaca09b768889a) |
| 4 Nov–5 Nov | QEMU | Implemented BIT and CMP with flag updates and added A.14 decoding. | 5 Nov [aeec0f0e52](https://github.com/nlegkov/Cdm-in-QEMU/commit/aeec0f0e52e1134b567ed38b60fc11b31b4eb35e) |
| 5 Nov | QEMU | Implemented SHL, SHR and SHRA, including decoding and flag updates. | 5 Nov [ff6e6dc2d2](https://github.com/nlegkov/Cdm-in-QEMU/commit/ff6e6dc2d2b902840c90f2e979be7e74006e88d0) |
| 5 Nov | QEMU | Added rotations with and without carry and merged group A.8. | 5 Nov [ff6e6dc2d2](https://github.com/nlegkov/Cdm-in-QEMU/commit/ff6e6dc2d2b902840c90f2e979be7e74006e88d0)<br>5 Nov [PR #11](https://github.com/nlegkov/Cdm-in-QEMU/pull/11) |
| 5 Nov | QEMU | Merged groups A.12 and A.14 in separate pull requests. | 5 Nov [PR #10](https://github.com/nlegkov/Cdm-in-QEMU/pull/10)<br>5 Nov [PR #9](https://github.com/nlegkov/Cdm-in-QEMU/pull/9) |
| 10 Nov–27 Nov | QEMU | Excluded Zed settings and local coverage reports from version control. | 10 Nov [4d5282f818](https://github.com/nlegkov/Cdm-in-QEMU/commit/4d5282f8180a7a734ef03f0425ef95c0b89d34ac)<br>27 Nov [c2442d3496](https://github.com/nlegkov/Cdm-in-QEMU/commit/c2442d3496e6a4746fa12056e08c15d6a710e585) |
| 15 Nov | QEMU | Implemented UART registers, byte transfers and buffering. | 16 Nov [f91806f838](https://github.com/nlegkov/Cdm-in-QEMU/commit/f91806f8386480171e57886533f326bd163cb9fc) |
| 15 Nov–17 Nov | QEMU | Connected the UART to the machine and build, including reset and state saving. | 16 Nov [f91806f838](https://github.com/nlegkov/Cdm-in-QEMU/commit/f91806f8386480171e57886533f326bd163cb9fc)<br>17 Nov [9ad1e1aa2d](https://github.com/nlegkov/Cdm-in-QEMU/commit/9ad1e1aa2d7e40acad6976d3ab3c7104269131c6) |
| 16 Nov | QEMU | Added a qtest and a dedicated CdM-16 CI workflow. | 16 Nov [f91806f838](https://github.com/nlegkov/Cdm-in-QEMU/commit/f91806f8386480171e57886533f326bd163cb9fc) |
| 25 Nov | QEMU | Changed the UART address in the CdM-16 machine model. | 25 Nov [d9d535b589](https://github.com/nlegkov/Cdm-in-QEMU/commit/d9d535b58903cbdb348e6b4568be348f18ba087e) |
| 25 Nov | QEMU | Added CdM-16 test coverage reports to CI. | 25 Nov [d9d535b589](https://github.com/nlegkov/Cdm-in-QEMU/commit/d9d535b58903cbdb348e6b4568be348f18ba087e) |
| 25 Nov | QEMU | Opened and merged PR #15 with Vladimir Lysakov’s external interrupt fix. | 25 Nov [PR #15](https://github.com/nlegkov/Cdm-in-QEMU/pull/15) |
| 26 Nov | QEMU | Synchronized the project branch with upstream QEMU and resolved CPU code conflicts. | 27 Nov [3e498312e4](https://github.com/nlegkov/Cdm-in-QEMU/commit/3e498312e4a8f835f9916c6d288e0e485ca860bc)<br>27 Nov [99a6cee0c8](https://github.com/nlegkov/Cdm-in-QEMU/commit/99a6cee0c83e921f962792070e3b8d38815d4390) |
| 27 Nov | QEMU | Merged the upstream QEMU updates into master. | 27 Nov [PR #16](https://github.com/nlegkov/Cdm-in-QEMU/pull/16) |
| 30 Nov | QEMU | Cleaned up the machine and CPU models and simplified the decoder. | 1 Dec [1d047bd30e](https://github.com/nlegkov/Cdm-in-QEMU/commit/1d047bd30e1ee7157c8d4014cc04ed54298f2b2e) |
| 1 Dec | QEMU | Reformatted the translators and headers and merged the refactoring. | 1 Dec [1d047bd30e](https://github.com/nlegkov/Cdm-in-QEMU/commit/1d047bd30e1ee7157c8d4014cc04ed54298f2b2e)<br>1 Dec [PR #17](https://github.com/nlegkov/Cdm-in-QEMU/pull/17) |
| 2 Dec | QEMU | Set up CPU tests in Meson, documented reference traces and added examples. | 2 Dec [557f776042](https://github.com/nlegkov/Cdm-in-QEMU/commit/557f77604214ee2dd343d577c8b8849ea8161275) |
| 2 Dec | QEMU | Added tests for arithmetic, flags, branches and control flow. | 2 Dec [557f776042](https://github.com/nlegkov/Cdm-in-QEMU/commit/557f77604214ee2dd343d577c8b8849ea8161275) |
| 2 Dec | QEMU | Tested memory, stack, frame pointer and register operations. | 2 Dec [557f776042](https://github.com/nlegkov/Cdm-in-QEMU/commit/557f77604214ee2dd343d577c8b8849ea8161275) |
| 3 Dec | QEMU | Tested instruction encodings, branches, alignment faults and double faults. | 6 Dec [227374a620](https://github.com/nlegkov/Cdm-in-QEMU/commit/227374a620cfac01f2eb3786d714458d769186e9) |
| 4 Dec | QEMU | Tested separate memory banks, debugger writes to PC and IRQs during single stepping. | 6 Dec [227374a620](https://github.com/nlegkov/Cdm-in-QEMU/commit/227374a620cfac01f2eb3786d714458d769186e9) |
| 5 Dec | QEMU | Connected CPU, decoder and translator unit tests and their stubs to Meson. | 6 Dec [227374a620](https://github.com/nlegkov/Cdm-in-QEMU/commit/227374a620cfac01f2eb3786d714458d769186e9) |
| 6 Dec–7 Dec | QEMU | Removed redundant translation logic and replaced repeated decoder code with tables. | 6 Dec [227374a620](https://github.com/nlegkov/Cdm-in-QEMU/commit/227374a620cfac01f2eb3786d714458d769186e9)<br>8 Dec [1e202c9f0e](https://github.com/nlegkov/Cdm-in-QEMU/commit/1e202c9f0e95ffbfaeaf607cc6f8ad15269f3fe2) |
| 7 Dec–8 Dec | QEMU | Used a flag lookup table for branches and merged the decoder changes with the CPU tests. | 8 Dec [1e202c9f0e](https://github.com/nlegkov/Cdm-in-QEMU/commit/1e202c9f0e95ffbfaeaf607cc6f8ad15269f3fe2)<br>8 Dec [PR #18](https://github.com/nlegkov/Cdm-in-QEMU/pull/18) |
| 13 Dec | QEMU | Made the UART an optional device and prevented duplicate attachment. | 13 Dec [c4a14d8c70](https://github.com/nlegkov/Cdm-in-QEMU/commit/c4a14d8c701482889acb34cc4527de7f454a6d0e) |
| 13 Dec | QEMU | Separated byte and word accesses to UART registers and handled unaligned words. | 13 Dec [c4a14d8c70](https://github.com/nlegkov/Cdm-in-QEMU/commit/c4a14d8c701482889acb34cc4527de7f454a6d0e) |
| 13 Dec | QEMU | Tested CPU reset with and without a UART, device flags and receive queue capacity. | 13 Dec [c4a14d8c70](https://github.com/nlegkov/Cdm-in-QEMU/commit/c4a14d8c701482889acb34cc4527de7f454a6d0e) |
| 13 Dec | QEMU | Added Meson tests for deferred output, disconnection and UART state transfer. | 13 Dec [c4a14d8c70](https://github.com/nlegkov/Cdm-in-QEMU/commit/c4a14d8c701482889acb34cc4527de7f454a6d0e) |
| 15 Dec | Wiki | Updated the vision and published the SRS with the UART factorial demonstration. | 15 Dec [Vision](https://github.com/nlegkov/Cdm-in-QEMU/wiki/Vision/03ab50dcf6535a8b1072ab7dd9174bb2dc9ca853)<br>15 Dec [SRS](https://github.com/nlegkov/Cdm-in-QEMU/wiki/SRS/03ab50dcf6535a8b1072ab7dd9174bb2dc9ca853) |
| 16 Dec | Wiki | Published the Logisim benchmark method and results and updated the wiki navigation. | 16 Dec [SRS](https://github.com/nlegkov/Cdm-in-QEMU/wiki/SRS/81f9d0930c8993ba29703cec9dc4d0cc09075183)<br>16 Dec [Home](https://github.com/nlegkov/Cdm-in-QEMU/wiki/Home/9040f159cff32138cb3a5c3abc53331accaf843f) |
| 16 Dec | QEMU | Merged the UART device and tests from `uart-logisim` into master. | 16 Dec [5880adb452](https://github.com/nlegkov/Cdm-in-QEMU/commit/5880adb452b98442b09b3dddaf970a6bd9633bb5) |

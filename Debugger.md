# The debugger

The DEBUG tab shows the registers and flags, a disassembly from the program counter (or any address you type), and memory as hex and ASCII.

- **Breakpoints:** click a line of code to set or clear one. The machine pauses when it gets there.
- **Controls:**
  - PAUSE stops the CPU anywhere, and CONTINUE lets it go on;
  - STEP runs one instruction;
  - OVER runs a CALL or RST through to the instruction after it.

The disassembler ([`js/disz80.js`](https://github.com/cstroie/digital-rerun/blob/main/js/disz80.js)) knows every Z80 opcode, the undocumented ones included, in Zilog mnemonics. While the machine runs, the panel follows it four times a second.

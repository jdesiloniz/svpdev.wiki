# Condition flags

This document attempts to cover all condition flags used by the DSP, including those not used by Virtua Racing (and thus not currently emulated).

_Note: Even though the goal is to cover all information about them (including what's currently understood) in order to serve as a programming guide, I'll first focus on what unknowns I can verify by testing on real hardware.

## Setting and resetting flags

The `MOD F` instruction allows the DSP to set or reset the state flags in the ST register. The [SSP16ASM assembler](https://github.com/jdesiloniz/svpdev/tree/master/tools/ssp16asm) currently support a few of them, but more flags (and therefore instruction variations) actually exist.

What follows are some test of the instruction and unmapped opcodes that I used and what effect did they have on the ST register (every instruction was executed after manually setting ST to `0x0000`):

_(Note: this still requires lots of additional testing, please take the following with a heavy grain of salt)_

| Instruction              | ST after | Set bits |
| -------------------------|----------|----------|
| mod f, setie             | 0x0400   | A        |
| mod f, resie             | 0x0000   | -        |
| mod f, setop             | 0x0500   | A, 8     |
| mod f, resop             | 0x0000   | -        |
| mod f, setl              | 0x1400   | C, A     |
| mod f, resl              | 0x0000   | -        |
| mod f, set               | 0x1500   | C, A, 8  |
| mod f, res               | 0x0000   | -        |
| dw 0x9400                | 0x0400   | A        |
| dw 0x9401                | 0x0000   | -        |
| dw 0x9406                | 0x0400   | A        |
| dw 0x9407                | 0x1000   | C        |
| dw 0x940A                | 0x0000   | -        |
| dw 0x940B                | 0x1500   | C, A, 8  |
| dw 0x940C                | 0x0000   | -        |
| dw 0x940D                | 0x0500   | A, 8     |

Also I noticed that bit 7 was activating or deactivating during different executions of the same instructions. I'm not sure if there's a pattern for this. Notaz's docs assure that the flag for that bit is `IE`, so it could be that an interrupt was being handled (the [internal boot ROM](Internal-ROM) within the SVP chip manually sets the interrupt flag after handling one, could that be the case?).
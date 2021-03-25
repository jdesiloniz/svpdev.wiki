This document attempts to cover all condition flags used by the DSP, including those not used by Virtua Racing (and thus not currently emulated).

_Note: Even though the goal is to cover all information about them (including what's currently understood) in order to serve as a programming guide, I'll first focus on what unknowns I can verify by testing on real hardware.

## Condition flags

The ST register contains multiple bits that toggle after some operations are run. Some of these were very well known (the "zero" and "negative" flags - used frequently in Virtua Racing) but others weren't. This section will try to cover them all. Here's what the ST register looks like (according to the current documentation available):

| F  | E  | D  | C  | B    | A    | 9  | 8  | 7  | 6   | 5   | 4  | 3  | 2   | 1   | 0   |
|----|----|----|----|------|------|----|----|----|-----|-----|----|----|-----|-----|-----|
| N  | OV | Z  | L  | USR1 | USR0 | ?  | OP | ?  | ST6 | ST5 | ?  | ?  | RPL | RPL | RPL |

- **N**: Negative. Active when an operation causes the accumulator become negative (i.e.: `0x0000 - 0x0001`).
- **OV**: Overflow. When an operation causes the accumulator to cross the threshold of two's integer sign. (i.e.: `0x7FFF + 0x0001` / `0x8000 + 0x0001`).
- **Z**: Zero. When an operation causes the accumulator to become zero.
- **L**: Integer overflow. When an operation causes the accumulator to overflow beyond the 16-bit integer limit. (i.e.: `0xFFFF + 0x0001`).
- **USR1 and USR0**: User Inputs. Wired to an external pin in the DSP, the SVP can send signals to the DSP through these bits. I've seen USR0 being activated on its own, still not sure in which situations. Never saw USR1 go active yet.
- ST9: unknown.
- **OP**: Overflow protection. When toggled by the developer, operations that overflow beyond two's integer sign won't have effect (i.e.: `0x7FFF + 0x0001 = 0x7FFF`). It seems that even when toggled, **OV** flag will become active after the operation finishes.
- **ST6 and ST5**: User outputs. Allow the developer to send signals to the circuitry external to the DSP. In this case these are extensively used by the memory adapter logic outside the DSP, accessible through the [external registers](External-registers-behaviour).
- ST4 and ST3: Unknown. Confirmed that these bits don't affect to RPL (they don't have extra features for RPL like CD2450).
- **RPL**: Pointer Register Loop. When toggled they allow to modify the behavior of rX registers when accessed using modulo-increment/modulo-decrement address modes. When equal to 0, modulo-increment/decrement will add or substract one from the pointer address. When different than 0, a power of two will be used (i.e.: 011 will add or substract 8 to the pointer after the memory address).

*Note*: CD2450 has a carry flag that allows to keep track of 32-bit operations that overflow from the lower word of the accumulator (EXT7) to the higher word (A). This doesn't seem to be the case in this one, which kind of makes sense: the lower word is external to the DSP, as opposed as CD2450 where it's internal and accessible like any other internal register.

## Setting and resetting state flags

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

## Use in conditional branching

Some of these conditional flags can be used for conditional branching. Virtua Racing only uses `Z` and `N` so these are the only flags emulated for the entire branching instructions. These instructions include 5 bits in its opcode to define these conditions. i.e.:

`BRA cond, addr`:

| F | E | D | C | B | A | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 | 1 | 0 | C | C | C | C | C | 0 | 0 | 0 | 0 |

The following values for C[4:0] have been verified:

| C[4:0] | Condition | Notes    									   |
| -------|-----------|-------------------------------------------------|
| 00000  | always    |          									   |
| 00010  | ?         | Unknown what condition flag is this related to. |
| 00100  | usr0=0    | Unverified (see note below) 					   |
| 00110  | usr1=0    | Unverified (see note below) 					   |
| 01000  | l=0       |    											   |
| 01010  | z=0       |    											   |
| 01100  | ov=0      |    											   |
| 01110  | n=0       |    											   |
| 10000  | never     |          									   |
| 10010  | ?         | Unknown what condition flag is this related to. |
| 10100  | usr0=0    | Unverified (see note below) 					   |
| 10110  | usr1=0    | Unverified (see note below) 					   |
| 11000  | l=0       |    											   |
| 11010  | z=0       |    											   |
| 11100  | ov=0      |    											   |
| 11110  | n=0       |    											   |

*Note: the ones marked for usr0/1 haven't been verified as they depend on signals that are triggered by the SVP on its own. I've assumed these are the ones here as the rest seemed to follow the same order as the flags in the ST register (as they do in CD2450)*

*Note 2: the last bit in all of these is zero. I've included the bit as it seems weird that they somehow left the condition flag in the middle of a nibble. But CD2450 only uses 4 bits for its conditional branching and I think I'll assume that's the case here too.*
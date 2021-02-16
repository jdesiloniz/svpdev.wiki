# SVP Internal ROM

The SVP chip has an internal ROM containing around 2KB of SSP1601 code (and some static data), as well as some interrupt vectors. A small part of the code contained here is run at bootup, matching the **RESET interrupt vector**.

## Accessing the internal ROM data

This internal ROM data can be accessed from the SVP _code_ (on real hardware, this behavior isn't emulated as of now) by reading from addresses 0xFC00 to 0xFFFF (that usually should be mapped to the final part of the ROM containing SVP code) in the **internal PRAM view**. i.e.:

```
ldi a, 0xFC08   # initial address for boot-up code
ld x, (a)       # reading first word and store it in register X
```

Reads from the **external memory space** in that area should yield the actual contents in the ROM chip from the cartridge (Note: _I still need to verify this myself_).

## Interrupt vectors

The SSP1601 can handle four interrupt vectors. Each one is mapped to the following addresses (which are read by the DSP at addresses 0xFFF8, 0xFFFA, 0xFFFC and 0xFFFE):

| Interrupt     | Description         | Vector  |
| ------------- |:-------------------:| -------:|
| RESET         | executed at startup | 0xFC08  |
| INT0          | User Interrupt 0    | 0x03FA  |
| INT1          | User Interrupt 1    | 0x03FC  |
| INT2          | User Interrupt 2    | 0x03FE  |

Notice that the latter three are stored in IRAM (Instruction RAM) space. The opcodes for these are written to IRAM during the boot-up process that starts at 0xFC08.

## Disassembly

_Note: I've dumped the contents of this Boot ROM and I'm working on a complete disassembly. So consider this section incomplete until I mark it as finished._

The Internal ROM contains multiple sections. They can be described as follows:

### Interrupt handling and boot-up process

The first part of the internal ROM handles interruptions and the boot-up process (started by the RESET interrupt vector). Interesting points:

- All user interrupts end up pointing to an interrupt handling routine at address 0xFC04. This routine reestablishes interrupt handling and basically seems to do nothing. This matches previous understanding that Virtua Racing doesn't use interrupts. But keeping these in IRAM gives option to others to handle interrupts in any way they want.

- There's a security mechanism similar to TMSS, which I think is mainly intended to disallow unlicensed games to be run on the SVP. As previously suspected, this checks the _notes_ field in the ROM header and checks for the "SV" string (as in **SEGA Virtua**) among other small checks. Failing to fulfill this and the SVP enters an infinite loop at address 0xFC00. Another small check is performed but seems to be less strict and seems intended to allow for multiple valid values in the ROM header.

- Another question that was raised in the past is how the SVP knows where the game code starts. In Virtua Racing the entry point address can be found following the "SV" security string in the ROM header. This is actually checked by the Internal ROM and this is the code that's responsible for this. This means that the entry point is arbitrary (even though it doesn't make much sense to use other values, **0x0400** allows for the longest chunk of ROM space accessible by the **internal PRAM view** (as 0x0000-0x03FF are mapped to **IRAM**).

- Multiple external registers seem to be initialized here, others aren't. The (supposed) initialization process varies from one external register to another. 

- Also external register EXT5 is used during this part of the code, while totally unused (and undocumented so far) in Virtua Racing. If you know what EXT5 please let me know!

- There are two words, right after what I call the **infinite loop of death** (at 0xFC02) that doesn't seem like meaningful code, and so far I haven't found any reference to them in what I've disassembled so far.

The whole process happens as follows:

```
infinite_loop_FC00:
            ldi pc, 0xFC00              # infinite loop

loc_FC02:   # Not sure if the following two are even real instructions... haven't found a reference call to these anywhere yet:
            ld -, x                     
            dw 95EF                     # don't know how to translate this instruction, seems close in format to `mod f, ...`

loc_FC04:                               # This is the interrupt handler for INT0, INT1 and INT2 
                                        # - referenced in IRAM 0x3FA, 0x3FC and 0x3FE after bootup
                                        # Which seems to not be doing that much, interrupts seem totally ignored.
            dw 0000                     # NOP
            dw 0000                     # NOP
            mod f, setie                # activate interruptions
            ret                         # return from interrupt

loc_FC08:                               # Reset interrupt startup
            ldi st, 0000                # Clean ST
            
            # External register initialization
            # It's interesting how they all seem to be accessed in different ways,
            # also how not all of them are initialized at all
            # (EXT6 is used right away after this with no initialization whatsoever)

            ld -, ext5                  # Initializing the mysterious EXT5?
            ld a, ext0                  # Initializing EXT0/XST_State?
            ld ext0, a
            ldi ext0, 0000
            
            ld -, ext7                  # The lower word of the accumulator register is external to the DSP
            ld -, ext7                  # I guess these dummy reads are required to initialize it?
            ldi a, 0000
            ldi ext7, 0000

            # Writing interrupt vector handlers for INT0, INT1, and INT2.
            # They just put a "bra always, 0xFC04" in 0x3FA, 0x3FC and 0x3FE.
            # These addresses are referenced in the interrupt vectors for these
            # interrupts in IROM at addresses 0xFFFD, 0xFFFE and 0xFFFF.

            ldi ext6, 83FA
            ldi ext6, 081C              # Programming PM to access 1C83FA with autoincrement - IRAM
            ld ext4, -                  # PM4 active for writes
            ldi x, 0860                 # bra always,...
            ldi y, FC04                 # ... 0xFC04
            ld ext4, x
            ld ext4, y                  # Write for 0x3FA
            ld ext4, x
            ld ext4, y                  # Write for 0x3FC
            ld ext4, x
            ld ext4, y                  # Write for 0x3FE
            
            # Security: similar to TMSS a simple mechanism seems to be place to avoid the release of unlicensed
            # games for the SVP (perhaps thinking about a passthrough cartridge?)

            ldi ext6, 00E4
            ldi ext6, 0800                  # Accessing ROM header (address 00E4 with autoincrement)
            ld -, ext4                      # PM4 active for reads
            ld a, ext4
            cmpi a, 5356                    # comparison with "SV" - as in "SEGA Virtua"? - offset 1C8 in header: "SV" in the notes field
            bra z=0, @infinite_loop_FC00    # What are you trying? to sell your own SVP games? HA!

            ld a, ext4                      # Let's keep reading the header
            ld x, a
            andi a, 03FF                    # mask 10 LSB
            bra z=1, @loc_FC38              # is this discriminating among different possible bootup sequences/chip versions?

            eori a, 0001
            bra z=0, @infinite_loop_FC00    # Another check

loc_FC38: 
            ld a, x                     # They kept the value of the word after "SV" in the header area in X.
            andi a, 1C00                # mask bits 11, 12, 13
            ori a, E000                 
            ld ext0, a                  # value E000 seems to end up written in XST_state register, weird 
                                        # - didn't know you could write into it - is this part of its initialization?
            ld a, ext4                  # read next word from the header - but it doesn't get used after this?
  
            # Initial values for the registers before jumping to the main code in the software:
            ldi a, 0000
            ld x, a
            ld y, a
            ld st, a
            ld r0, a
            ld r1, a
            ld r2, a
            ld r4, a
            ld r5, a
            ldi r6, FC

            # Software entry point:
            # Next word from the header in the ROM is the entry point address (0x0400 in Virtua Racing). We just jump to it.
            ld pc, ext4
```


### Functions library

A collection of small routines that can be called from other parts of the code. These include pre-defined data fills to/from IRAM and common mathematical operations.

_Note: to be disassembled soon._

### Static data

A sine table can be found at address 0xFEE1.

### Interrupt vectors

* **RESET**: at 0xFFFC
* **INT0**: at 0xFFFD
* **INT1**: at 0xFFFE
* **INT2**: at 0xFFFF
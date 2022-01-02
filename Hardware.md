Different bits and pieces about the Virtua Racing cart/SVP chip hardware information.

## SVP chip pinout

This information is based on following the different traces in the chip from a "clean" board (a cart with all components removed).

| SVP Pin | Description         | I/O    | Connected to | Target pin    |
|---------|---------------------|--------|--------------|---------------|
| 1       | ROM addr 20         | Input  | Cart port    | B8            |
| 2       | ROM addr 13         | Input  | Cart port    | A8            |
| 3       | ROM addr 21         | Input  | Cart port    | B9            |
| 4       | ROM addr 5          | Input  | Cart port    | A9            |
| 5       | ROM addr 22         | Input  | Cart port    | B10           |
| 6       | ROM addr 14         | Input  | Cart port    | A10           |
| 7       | ROM addr 23         | Input  | Cart port    | B11           |
| 8       | ROM addr 4          | Input  | Cart port    | A11           |
| 9       | ROM addr 15         | Input  | Cart port    | A12           |
| 10      | ROM addr 3          | Input  | Cart port    | A13           |
| 11      | MD HSync/MHS        | Input  | Cart port    | B14           |
| 12      | ROM addr 16         | Input  | Cart port    | A14           |
| 13      | 5V                  | Input  | PCB Plane    | Pin 151 / C8  |
| 14      | GND                 | Input  | PCB Plane    |               |
| 15      | GND                 | Input  | PCB Plane    |               |
| 16      | ROM addr 2          | Input  | Cart port    | A15           |
| 17      | ROM CAS0            | Input  | Cart port    | B16           |
| 18      | ROM addr 17         | Input  | Cart port    | A16           |
| 19      | ROM CE0             | Input  | Cart port    | B17           |
| 20      | ROM addr 1          | Input  | Cart port    | A17           |
| 21      | ROM AS latch        | Input  | IC5/AND      | through IC5/6 |
| 22      | M68K CLK inverted   | Input  | IC4/NOT      | through IC4/6 |
| 23      | GND                 | Input  | PCB Plane    | C7 / Cart A18 |
| 24      | 5V                  | Input  | PCB Plane    | C7 / Cart A31 |
| 25      | 5V                  | Input  | PCB Plane    | C7 / Cart A31 |
| 26      | ROM data 7          | I/O    | Cart port    | A19           |
| 27      | ROM data 0          | I/O    | Cart port    | A20           |
| 28      | ROM DTAK            | Output | Cart port    | B20           |
| 29      | ROM data 8          | I/O    | Cart port    | A21           |
| 30      | ROM data 6          | I/O    | Cart port    | A22           |
| 31      | ROM data 15         | I/O    | Cart port    | B22           |
| 32      | ROM data 1          | I/O    | Cart port    | A23           |
| 33      | ROM data 14         | I/O    | Cart port    | B23           |
| 34      | ROM data 9          | I/O    | Cart port    | A24           |
| 35      | ROM data 13         | I/O    | Cart port    | B24           |
| 36      | ROM data 5          | I/O    | Cart port    | A25           |
| 37      | ROM data 12         | I/O    | Cart port    | B25           |
| 38      | ROM data 2          | I/O    | Cart port    | A26           |
| 39      | ROM ASEL latch      | Input  | IC5/AND      | through IC5/8 |
| 40      | ROM data 10         | I/O    | Cart port    | A27           |
| 41      | VRES                | Input  | Cart port    | B27           |

(...to be completed)

# Other ICs in the board:

## IC4/HCT04 

Inverter gate array (https://pdf1.alldatasheet.com/datasheet-pdf/view/46178/SLS/HCT04.html)

| IC Pin  | Description         | I/O    | Connected to | Target pin    |
|---------|---------------------|--------|--------------|---------------|
| 1       | A1 / M68K CLK       | Input  | Cart port    | CART B19      |
| 2       | Y1 / #M68K CLK      | Output | IC4          | 3             |
| 3       | A2 / #M68K CLK      | Input  | IC4          |               |
| 4       | Y2 / M68K CLK       | Output | IC4          | 5             |
| 5       | A3 / M68K CLK       | Input  | IC4          |               |
| 6       | Y3 / #M68K CLK      | Output | SVP          | 22            |
| 7       | GND                 | Input  | PCB plane    |               |
| 8       | Y4                  | Output |              |               |
| 9       | A4 / GND            | Input  |              |               |
| 10      | Y5                  | Output |              |               |
| 11      | A5 / GND            | Input  |              |               |
| 12      | Y6                  | Output |              |               |
| 13      | A6 / GND            | Input  |              |               |
| 14      | VCC                 | Input  | PCB Plane    |               |

Half of the IC is used to delay the M68K clock signal coming from the cart (going through 3 inversions and capacitor C19 (possibly to filter the clock signal too?), finally reaching SVP pin 22 (inverted). The outputs in the other half of the IC are unused.

## IC5/HCT08

AND gate array (https://pdf1.alldatasheet.com/datasheet-pdf/view/27977/TI/HCT08.html)

| IC Pin  | Description         | I/O    | Connected to | Target pin    |
|---------|---------------------|--------|--------------|---------------|
| 1       | 1A / 5V             | Input  | PCB Plane    |               |
| 2       | 1B / ROM AS         | Input  | Cart port    | B18           |
| 3       | 1Y                  | Output | R4           |               |
| 4       | 2A                  | Input  | R4           |               |
| 5       | 2B / ROM AS         | Input  | Cart port    | B18           |
| 6       | 2Y                  | Output | SVP          | 21            |
| 7       | GND                 | Input  | PCB plane    |               |
| 8       | 3Y                  | Output | SVP          | 39            |
| 9       | 3A / ROM ASEL       | Input  | Cart port    | B26           |
| 10      | 3B                  | Input  | R5           |               |
| 11      | 4Y                  | Output | R5           |               |
| 12      | 4A / ROM ASEL       | Input  | Cart port    | B26           |
| 13      | 4B / VCC            | Input  | PCB Plane    |               |
| 14      | VCC                 | Input  | PCB Plane    |               |

This IC seems to be basically latching on AS and ASEL signals from the cartridge port, relaying them to SVP pins 21 (for AS) and 39 (for ASEL). In both cases signals are successfully AND'ed with an input of 5V twice (through a net of R4/C3 or R5/C4 for each of the signals).

Different bits and pieces about the Virtua Racing cart/SVP chip hardware information.

## SVP chip pinout

This information is based on following the different traces in the chip from a "clean" board (a cart with all components removed).

### Side A (bottom)

| SVP Pin | Description         | I/O    | Connected to | Target pin    |
|---------|---------------------|--------|--------------|---------------|
| 1       | CART addr 20        | Input  | Cart port    | B8            |
| 2       | CART addr 13        | Input  | Cart port    | A8            |
| 3       | CART addr 21        | Input  | Cart port    | B9            |
| 4       | CART addr 5         | Input  | Cart port    | A9            |
| 5       | CART addr 22        | Input  | Cart port    | B10           |
| 6       | CART addr 14        | Input  | Cart port    | A10           |
| 7       | CART addr 23        | Input  | Cart port    | B11           |
| 8       | CART addr 4         | Input  | Cart port    | A11           |
| 9       | CART addr 15        | Input  | Cart port    | A12           |
| 10      | CART addr 3         | Input  | Cart port    | A13           |
| 11      | MD HSync/MHS        | Input  | Cart port    | B14           |
| 12      | CART addr 16        | Input  | Cart port    | A14           |
| 13      | 5V                  | Input  | PCB Plane    | Pin 151 / C8  |
| 14      | GND                 | Input  | PCB Plane    |               |
| 15      | GND                 | Input  | PCB Plane    |               |
| 16      | CART addr 2         | Input  | Cart port    | A15           |
| 17      | CART CAS0           | Input  | Cart port    | B16           |
| 18      | CART addr 17        | Input  | Cart port    | A16           |
| 19      | CART CE0            | Input  | Cart port    | B17           |
| 20      | CART addr 1         | Input  | Cart port    | A17           |
| 21      | CART AS latch       | Input  | IC5/AND      | through IC5/6 |
| 22      | M68K CLK inverted   | Input  | IC4/NOT      | through IC4/6 |
| 23      | GND                 | Input  | PCB Plane    | C7 / Cart A18 |
| 24      | 5V                  | Input  | PCB Plane    | C7 / Cart A31 |
| 25      | 5V                  | Input  | PCB Plane    | C7 / Cart A31 |
| 26      | CART data 7         | I/O    | Cart port    | A19           |
| 27      | CART data 0         | I/O    | Cart port    | A20           |
| 28      | CART DTAK           | Output | Cart port    | B20           |
| 29      | CART data 8         | I/O    | Cart port    | A21           |
| 30      | CART data 6         | I/O    | Cart port    | A22           |
| 31      | CART data 15        | I/O    | Cart port    | B22           |
| 32      | CART data 1         | I/O    | Cart port    | A23           |
| 33      | CART data 14        | I/O    | Cart port    | B23           |
| 34      | CART data 9         | I/O    | Cart port    | A24           |
| 35      | CART data 13        | I/O    | Cart port    | B24           |
| 36      | CART data 5         | I/O    | Cart port    | A25           |
| 37      | CART data 12        | I/O    | Cart port    | B25           |
| 38      | CART data 2         | I/O    | Cart port    | A26           |
| 39      | CART ASEL latch     | Input  | IC5/AND      | through IC5/8 |
| 40      | CART data 10        | I/O    | Cart port    | A27           |

### Side B (right)

| SVP Pin | Description         | I/O    | Connected to | Target pin    |
|---------|---------------------|--------|--------------|---------------|
| 41      | VRES                | Input  | Cart port    | B27           |
| 42      | CART LWR            | Input  | Cart port    | B28           |
| 43      | CART data 4         | Input  | Cart port    | A28           |
| 44      | CART MWR            | Input  | Cart port    | B29           |
| 45      | 5V                  | Input  | C4           |               |
| 46      | GND                 | Input  | C4           |               |
| 47      | CART M3             | Output | Cart port    | B30           |
| 48      | ROM addr 18         | Output | IC2 / ROM    | 2             |
| 49      | ROM addr 19         | Output | IC2 / ROM    | 43            |
| 50      | ROM addr 17         | Output | IC2 / ROM    | 3             |
| 51      | ROM addr 8          | Output | IC2 / ROM    | 42            |
| 52      | ROM addr 7          | Output | IC2 / ROM    | 4             |
| 53      | ROM addr 9          | Output | IC2 / ROM    | 41            |
| 54      | ROM addr 6          | Output | IC2 / ROM    | 5             |
| 55      | ROM addr 10         | Output | IC2 / ROM    | 40            |
| 56      | ROM addr 5          | Output | IC2 / ROM    | 6             |
| 57      | GND                 | Input  | PCB Plane    |               |
| 58      | GND                 | Input  | PCB Plane    |               |
| 59      | ROM addr 11         | Output | IC2 / ROM    | 39            |
| 60      | ROM addr 4          | Output | IC2 / ROM    | 7             |
| 61      | ROM addr 12         | Output | IC2 / ROM    | 38            |
| 62      | ROM addr 3          | Output | IC2 / ROM    | 8             |
| 63      | ROM addr 13         | Output | IC2 / ROM    | 37            |
| 64      | ROM addr 2          | Output | IC2 / ROM    | 9             |
| 65      | ROM addr 14         | Output | IC2 / ROM    | 36            |
| 66      | ROM addr 1          | Output | IC2 / ROM    | 10            |
| 67      | ROM addr 15         | Output | IC2 / ROM    | 35            |
| 68      | GND                 | Input  | PCB Plane    |               |
| 69      | ROM addr 0          | Output | IC2 / ROM    | 11            |
| 70      | ROM addr 16         | Output | IC2 / ROM    | 34            |
| 71      | ROM #CE             | Output | IC2 / ROM    | 12            |
| 72      | Not connected       | N/A    |              |               |
| 73      | ROM #OE             | Output | IC2 / ROM    | 14            |
| 74      | Not connected       | N/A    |              |               |
| 75      | Not connected       | N/A    |              |               |
| 76      | ROM data 15         | Input  | IC2 / ROM    | 31            |
| 77      | ROM data 0          | Input  | IC2 / ROM    | 15            |
| 78      | ROM data 7          | Input  | IC2 / ROM    | 30            |
| 79      | ROM data 9          | Input  | IC2 / ROM    | 16            |
| 80      | GND                 | Input  | PCB Plane    |               |

Fun detail: apparently the SVP chip has the ability to put the catridge in Master System mode through pin 47.

### Side C (up)

| SVP Pin | Description         | I/O    | Connected to | Target pin    |
|---------|---------------------|--------|--------------|---------------|
| 81      | 5V                  | Input  | C11          |               |
| 82      | ROM data 14         | Input  | IC2 / ROM    | 29            |
| 83      | ROM data 1          | Input  | IC2 / ROM    | 17            |
| 84      | ROM data 6          | Input  | IC2 / ROM    | 28            |
| 85      | ROM data 9          | Input  | IC2 / ROM    | 18            |
| 86      | ROM data 13         | Input  | IC2 / ROM    | 27            |
| 87      | ROM data 2          | Input  | IC2 / ROM    | 19            |
| 88      | ROM data 5          | Input  | IC2 / ROM    | 26            |
| 89      | ROM data 10         | Input  | IC2 / ROM    | 20            |
| 90      | ROM data 12         | Input  | IC2 / ROM    | 25            |
| 91      | ROM data 3          | Input  | IC2 / ROM    | 21            |
| 92      | ROM data 3          | Input  | IC2 / ROM    | 21            |
| 93      | 5V                  | Input  | PCB plane    |               |
| 94      | 5V                  | Input  | PCB plane    |               |
| 95      | GND                 | Input  | PCB plane    |               |
| 96      | GND                 | Input  | PCB plane    |               |
| 97      | ROM data 4          | Input  | IC2 / ROM    | 24            |
| 98      | ROM data 11         | Input  | IC2 / ROM    | 22            |
| 99      | Not connected       | N/A    |              |               |
| 100     | GND                 | Input  | PCB plane    |               |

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
| 2       | 1B / CART AS        | Input  | Cart port    | B18           |
| 3       | 1Y                  | Output | R4           |               |
| 4       | 2A                  | Input  | R4           |               |
| 5       | 2B / CART AS        | Input  | Cart port    | B18           |
| 6       | 2Y                  | Output | SVP          | 21            |
| 7       | GND                 | Input  | PCB plane    |               |
| 8       | 3Y                  | Output | SVP          | 39            |
| 9       | 3A / CART ASEL      | Input  | Cart port    | B26           |
| 10      | 3B                  | Input  | R5           |               |
| 11      | 4Y                  | Output | R5           |               |
| 12      | 4A / CART ASEL      | Input  | Cart port    | B26           |
| 13      | 4B / VCC            | Input  | PCB Plane    |               |
| 14      | VCC                 | Input  | PCB Plane    |               |

This IC seems to be basically latching on AS and ASEL signals from the cartridge port, relaying them to SVP pins 21 (for AS) and 39 (for ASEL). In both cases signals are successfully AND'ed with an input of 5V twice (through a net of R4/C3 or R5/C4 for each of the signals).

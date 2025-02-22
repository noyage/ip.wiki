## Decimal numbers (Base 10)

Called Base 10 because you can have 10 values in each column: 0 - 9.

Take a decimal number like 347.

Broken down this number is really: 300 + 40 + 7 = 347

The right most column can be thought of as 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 7 * 10<sup>0</sup> = 7

The middle column as

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4 * 10<sup>1</sup> = 40

The left most column as

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3 * 10<sup>2</sup> = 300

## Binary Numbers (Base 2)

Binary numbers only have 2 digits: 0 or 1

A (4) digit binary number is represented in the same way as a decimal number:

|  2<sup>3</sup>  |  2<sup>2</sup>  |  2<sup>1</sup>  |  2<sup>0</sup>  |

You can calculate to decimal value of the binary number **`1011`** as follow:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 * 2<sup>0</sup> = 1

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 * 2<sup>1</sup> = 2

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0 * 2<sup>2</sup> = 0

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 * 2<sup>3</sup> = 8

8 + 0 + 2 + 1 = 11

## Hexadecimal
* A more concise way to represent binary digits
* Base 16 uses 16 values before starting a new column
```
  +---------+--------+------+
  | Decimal | Binary |  Hex |
  +---------+--------+------+
  |    0    |  0000  |   0  |
  |    1    |  0001  |   1  |
  |    2    |  0010  |   2  |
  |    3    |  0011  |   3  |
  |    4    |  0100  |   4  |
  |    5    |  0101  |   5  |
  |    6    |  0110  |   6  |
  |    7    |  0111  |   7  |
  |    8    |  1000  |   8  |
  |    9    |  1001  |   9  |
  |   10    |  1010  |   A  |
  |   11    |  1011  |   B  |
  |   12    |  1100  |   C  |
  |   13    |  1101  |   D  |
  |   14    |  1110  |   E  |
  |   15    |  1111  |   F  |
  +---------+--------+------+
```

* prefix of `0x` indicates hex (instead of `9A` you typically see `0x9A`)
* 8 bits
  * Min/Max in binary: 00000000 - 11111111
  * Min/Max in decimal: 0-255 (2<sup>8</sup> = 256 but starts at zero)
  * Min/Max in hexadecimal: 00-FF

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0000 0000 = 0x00
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1111 1111 = 0xFF

### IP address example
* IP addrress is 32 bits (typically written as (4) 8-bit values
```
    Decimal : 192.168.1.58
    Binary  : 11000000.10101000.00000001.111010
    Hex     : C0.A8.01.3A
```


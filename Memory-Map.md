The memory map of the B4 is very simple. Due to the Program Counter being 8-Bit, it's only possible to address up to 256 Bytes.

In addition to this, jumping to specific address' is only partially possible, due to the quirks of A-Mode (near) and B-Mode (far) jumps.
(See the instruction set page for more info)

# Memory Map
The B4 memory map consists of 16 Sectors, the first 15 of which can only be read from (0x0-0xE).

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | A   | B   | C   | D   | E   | F   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R   | R   | R   | R   | R   | R   | R   | R   | R   | R   | R   | R   | R   | R   | R   | RW  | 

## Sector F
The last sector (0xF) is both readable and writable, and is thus also the part of memory that is addressed when loading or storing data via register B, where B provides the lower address nybble of the to-be-modified RAM address.

# What is a Sector?
A sector, in the context of this processor, is simply one contiguous 16 Byte block of memory.
The B4 has 16 Sectors. 

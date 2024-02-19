The Instruction set of the B4 is as follows.

| #   | Instruction | Mode A                 | Mode B             |
| --- | ----------- | ---------------------- | ------------------ |
| 0   | LDI         | Load imm into A        | Load imm into B    |
| 1   | PT          | Put B into A           | Put A into B       |
| 2   | ADD         | A = A+imm              | A = A+B            |
| 3   | NAND        | A = A **nand** imm     | A = A **nand** B   |
| 4   | LD/ST       | Load from \[B\] into A | Store A at \[B\]   |
| 5   | CMP         | c = 1 (? A==B)         | c = 1 (? A!=B)     |
| 6   | JPC         | PCL = imm (? C==1)     | PCH = imm (? C==1) |
| 7   | JPZ         | PCL = imm (? A==0)     | PCH = imm (? A==0) |

# Structure
Each instruction and it's immediate data (imm) is contained within a single byte.

On the binary level, the instructions and their data as stored as follows.
| 7-6-5-4 | 3 | 2-1-0 |
|---------|---|-------|
|  Imm.   |A/B| Inst. |

When Bit 3 is low, the Instruction is in A-Mode. Consequently, if Bit 3 is high, the Instruction is in B-Mode.

For example, LDI 15,B would be represented as 0xF8, while LDI 15,A would be 0xF0.

# Instructions in which the immediate is ignored
As of now, there's a few instructions that don't utilize the immediate value under certain conditions.
| Inst  | Mode | Reason                                                                                                                                                                                            |
| ----- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PT    | A/B  | No need to utilize immediate for this operation                                                                                                                                                         |
| ADD   | B    | B is already used in the addition, so there's no way to integrate the immediate value.                                                                                                            |
| NAND  | B    | See reason for ADD in Mode B.                                                                                                                                                                     |
| LD/ST | A/B  | The immediate value is ignored, as using it would be impossible because the immediate value is never cached anywhere. Thus, by moving the address elsewhere, the immediate would become inaccessible. |
| CMP   | A/B  | The immediate is not utilized.                                                                                                                                                                    |

As of now, the processor ignores the immediate value for these instructions, however, this might change with a future iteration. For example, if an upgraded 8-Bit Version were made, one of these instructions could be used to go from the 4-Bit Compatible Mode into the 8-Bit native mode.

# Behavior of PC when jumping
Important to note is how the Program Counter works in Mode A and B.

## Mode A (near)
If Mode A is used, only the lower nybble of PC is modified. This modification only works within the current Sector, meaning that short jumps between 16-Byte blocks isn't possible.

## Mode B (far)
If Mode B is utilized, only the upper nybble of PC is modified. This modification changes the upper nybble of PC to whatever the provided immediate value is, while also clearing the lower nybble of PC, resulting in the next instruction being read from the start of the Sector.
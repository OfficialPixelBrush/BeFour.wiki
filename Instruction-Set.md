The Instruction set of the B4 is as follows.

| #   | Instruction | Mode A                   | Mode B                   |
| --- | ----------- | ------------------------ | ------------------------ |
| 0   | LDI         | Load imm into A          | Load imm into B          |
| 1   | LD          | Load from \[imm\] into A | Load from \[imm\] into B |
| 2   | ADD         | A = A+imm                | A = A+B                  |
| 3   | NAND        | A = A **nand** imm       | A = A **nand** B         |
| 4   | CMP         | C = Condition            | c = !Condition           |
| 5   | ST          | Store A at \[imm\]       | Store B at \[imm\]       |
| 6   | JPC         | PCL = imm (1 ? C)        | PCH = imm (1 ? C)        |
| 7   | JPZ         | PCL = imm (A ? Z)        | PCH = imm (A ? Z)        |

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
| Inst      | Mode | Reason                                                                                 |
| --------- | ---- | -------------------------------------------------------------------------------------- |
| ADD, NAND | B    | B is already used in the operation, so there's no way to integrate the immediate value |

As of now, the processor ignores the immediate value for these instructions, however, this might change with a future iteration. For example, if an upgraded 8-Bit Version were made, one of these instructions could be used to go from the 4-Bit Compatible Mode into the 8-Bit native mode.

# Explanation of each Instruction
## LDI
(**L**oa**D** **I**mmediate)

This instruction loads an immediate into the specified Register, be it A or B. 
The immediate is taken from the upper nybble of whichever location is specified.

## LD
(**L**oa**D**)

This instruction loads data from the pointed-at memory location into the specified Register, be it A or B.

## ADD and NAND
Independent of the Mode, if the result of the ADD Instruction is greater than 15 (0xF), it will enable the conditional flag.

### Mode A
In mode A, the arithmetic operations utilize the immediate value provided with the instruction.

### Mode B
In mode B, the arithmetic operations utilize the value of Register B, and ignore the value provided with the instruction

## CMP
(**C**o**MP**are)

This instruction is used to set or reset the conditional flag, based on several conditions.
The compare mode is provided by the immediate value.

| #   | CMP Mode | Mode A                        | Mode B                        |
| --- | -------- | ----------------------------- | ----------------------------- |
| 0   | Set      | Sets Condition Flag           | Reset Condition Flag          |
| 1   | Zero     | Sets Condition Flag if A == 0 | Sets Condition Flag if A != 0 |
| 2   | Equal    | Sets if A == B                | Set if Carry Flag is A != B   |
| 3   | Sign     | Sets if highest bit of A == 1 | Set if highest bit of A != 1  |
| 4   | Device 0 | Sets if Dev0 == 1             | Sets if Dev0 != 1             | 
| 5   | Device 1 | Sets if Dev1 == 1             | Sets if Dev1 != 1             | 
| 6   | Device 2 | Sets if Dev2 == 1             | Sets if Dev2 != 1             | 
| 7   | Device 3 | Sets if Dev3 == 1             | Sets if Dev3 != 1             | 

The values above Flag #3 are reserved for miscellaneous purposes, such as being notified of an incoming signal from an external device. As such, these signals are labelled Device 0-3.
The highest bit of the immediate is ignored.

## ST
(**ST**ore)

This instruction is used to store the contents of either the A or B Register in the upper nybble of the specified memory location, provided by the immediate value.
It also always stores B into the lower Nybble, allowing for Instructions to be written into RAM when using Mode A.
For example, loading 2 into B, and 5 into A, then storing A.
This would be executed as an Add Immediate Instruction, where the immediate is 5.

## JP
(**J**um**P**)

This instruction is used to jump to a memory location unconditionally. The address to be jumped to is taken from the immediate.

## JPC
(**J**um**P** **C**onditionally)

This instruction is used to jump to a memory location conditionally. The address to be jumped to is taken from the immediate

# Behavior of PC when jumping
Important to note is how the Program Counter works in Mode A and B.

## Mode A (near)
If Mode A is used, only the lower nybble of PC is modified. This modification only works within the current Sector, meaning that short jumps between 16-Byte blocks isn't possible.

## Mode B (far)
If Mode B is utilized, only the upper nybble of PC is modified. This modification changes the upper nybble of PC to whatever the provided immediate value is, while also clearing the lower nybble of PC, resulting in the next instruction being read from the start of the Sector.

# Retired Instructions or Functions
Some Instructions, while developing this processor, have been replaced or retired through it's development. Be it for the sake of hardware simplicity, adding functionality to the architecture or simply for becoming redundant.

## PT
The PT Instruction was used to put the contents of either A or B into the other Register. It was retired and replaced by the dedicated LD Instruction on the 20. Feb, 2024.

## LDST
The LDST Instruction was used to Load and Store Data in/out of A, while using B as a pointer. Additionally, the immediate was originally not used for either, as it was never cached, however the immediate is now cached alongside the Instruction nybble. The instruction was retired and replaced by the dedicated LD and ST Instructions on the 20. Feb, 2024.

## Utilizing B as a Pointer
The feature to utilize B as a Pointer was one of the first design decisions of this Project, but after the removal of the PT instruction, it became very clear that without some way to load a non-immediate value to B, more complex operations would be very difficult to do. This feature was retired and replaced with immediate loading and storing of B on the 22. Feb, 2024.

## Dedicated Zero and Carry Jump
The feature to jump conditionally with only the Zero or Carry Flag, while first seeming useful, turned out to be a nightmare to work with. This feature was retired and replaced with the simpler conditional and unconditional jump, alongside the more advanced Compare Instruction on the 22. Feb, 2024.
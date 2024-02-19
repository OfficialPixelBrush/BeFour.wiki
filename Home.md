Welcome to the BeFour wiki!

| #   | Instruction | Func for A             | Func for B        | ImpA | ImpB |
| --- | ----------- | ---------------------- | ----------------- | ---- | ---- |
| 0   | LDI         | Load imm into A        | Load imm into B   | o    | o    |
| 1   | PT          | Put B into A           | Put A into B      | o    | o    |
| 2   | ADD         | A = A+imm              | A = A+B           | o    | o    |
| 3   | NAND        | A = A **nand** imm     | A = A **nand** B  | o    | o    |
| 4   | LD/ST       | Load from \[B\] into A | Store A at \[B\]  | x    | x    |
| 5   | CMP         | c = 1 ? A=B            | c = 1 ? A!=B      | x    | x    |
| 6   | JPC         | PCL = imm (1 ? C)      | PCH = imm (1 ? C) | x    | x    |
| 7   | JPZ         | PCL = imm (A ? Z)      | PCH = imm (A ? Z) | x    | x    |
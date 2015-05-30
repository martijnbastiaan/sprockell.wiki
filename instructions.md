# Local instructions

| Instruction | a1       | a2      | a3  | a4  | Description                                    |
|-------------|----------|---------|-----|-----|------------------------------------------------|
| Const       | Int      | Reg     |     |     | Store value `a1` at `a2`                       |
| UnaryOp     | Operator | Reg     | Reg |     | Store result of operator on `a2` in `a3`       |
| BinaryOp    | Operator | Reg     | Reg | Reg | Store result of operator on `a2`, `a3` in `a4` |
| Load        | MemAddr  | Reg     |     |     | Load from address `a1`, store at `a2`          |
| Store       | Reg      | MemAddr |     |     | Store `a1` at `a2`                             |
| Branch      | Target   | Reg     |     |     | Jump to `a2` if value at `a1` is not zero      |
| Jump        | Target   |         |     |     | Jump to `a1`                                   |
| Push        | Reg      |         |     |     | Push `a1` to top of the stack                  |
| Pop         | Reg      |         |     |     | Pop from stack and store result at `a1`        |
| Nop         |          |         |     |     | Do absolutely nothing.                         |
| EndProg     |          |         |     |     | Terminate program                              |

# System instructions
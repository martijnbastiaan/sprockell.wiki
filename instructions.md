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
| Instruction | a1      | a2      | Description                                                          |
|-------------|---------|---------|----------------------------------------------------------------------|
| Read        | MemAddr |         | Send request to shared memory to fetch `a1`                          |
| Write       | Reg     | MemAddr | Write `a1` to shared memory `a2`                                     |
| Receive     | Reg     |         | Block and wait for a message to arrive (from system / shared memory) |
| Start       | Reg     | Reg     | Start Sprockell `a1` at instruction `a2`                             |
| Stop        | Reg     |         | Stop Sprockell `a1`                                                  |
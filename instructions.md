# Quick examples
```haskell
Const 5 RegA
CalcUnary Neg RegA RegB
Branch (Rel 1) regA
```

# Local instructions

| Instruction | a1       | a2      | a3  | a4  | Description                                    |
|-------------|----------|---------|-----|-----|------------------------------------------------|
| Const       | Int      | Reg     |     |     | Store value `a1` at `a2`                       |
| CalcUnary   | UnOp     | Reg     | Reg |     | Store result of operator on `a2` in `a3`       |
| CalcBinary  | BinOp    | Reg     | Reg | Reg | Store result of operator on `a2`, `a3` in `a4` |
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

# Types
| Type     | Resolves to | Description                                                                                        |
|----------|-------------|----------------------------------------------------------------------------------------------------|
| Reg      | *Register*  | [Architecture#Registers](https://github.com/martijnbastiaan/sprockell/wiki/architecture#registers) |
| MemAddr  | Addr Int    | Local or shared memory address `Int`                                                               |
|          | Deref Reg   | Local or shared memory address stored at `Reg`                                                     |
| Target   | Abs Int     | Instruction `Int`                                                                                  |
|          | Rel Int     | Current program counter *plus* `Int`                                                               |
|          | Ind Reg     | Instruction number stored at `Reg`                                                                 |
| UnOp  | Id          | Identity                                                                                           |
|          | Incr        | Increment with one                                                                                 |
|          | Decr        | Decrement with one                                                                                 |
|          | Neg         | Negate                                                                                             |
|          | Not         | If value is zero, then 1 else 0                                                                    |
| BinOp | Add         | Add                                                                                                |
|          | Sub         | Subtract                                                                                           |
|          | Mul         | Multiply                                                                                           |
|          | Div         | Divide                                                                                             |
|          | Mod         | Modulo                                                                                             |
|          | Equal       | Equals                                                                                             |
|          | NEq         | Not equals                                                                                         |
|          | Gt          | Greater than                                                                                       |
|          | Lt          | Lesser than                                                                                        |
|          | And         | Bitwise AND                                                                                        |
|          | Or          | Bitwise OR                                                                                         |
|          | Xor         | Bitwise XOR                                                                                        |
|          | LShift      | Left shift                                                                                         |
|          | RShift      | Right shift                                                                                        |
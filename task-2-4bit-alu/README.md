## Task 2: Gate-Level 4-Bit ALU

Designed in Logisim-evolution v5.1.0 with `ALU_4bit` set as the main circuit. Built hierarchically from `Half_Adder` → `Full_Adder` → `Adder_4bit` (`Adder_A`), combined with gate-level opcode decoding, a gate-level 4-to-1 multiplexer, and a Zero flag (`Z`).

### Schematic
![4-bit Gate-Level ALU Schematic](schematic.png)

### Interface & Opcode Mapping

- **Inputs:** `A[3:0]`, `B[3:0]`, `Op[2:0]`
- **Outputs:** `Result[3:0]`, `Z` (`1` when `Result == 0000`, `0` otherwise)

| `Op[2:0]` | Operation | Expression | Active Decoder Term |
| :-: | :--- | :--- | :--- |
| `000` | ADD | `A + B` | $\overline{Op_2 + Op_1}$ (with $Op_0 = 0$) |
| `001` | SUB | `A + ~B + 1` (two's complement) | $\overline{Op_2 + Op_1}$ (with $Op_0 = 1$) |
| `010` | AND | `A & B` | $\overline{Op_2} \cdot Op_1 \cdot \overline{Op_0}$ |
| `011` | OR | `A \| B` | $\overline{Op_2} \cdot Op_1 \cdot Op_0$ |
| `100` | XOR | `A ^ B` | $Op_2 \cdot \overline{Op_1} \cdot \overline{Op_0}$ |
| `101`–`111` | Unused | `0000` | All select lines `0` |

### Architecture Notes

- **Shared adder/subtractor:** `Op[0]` is replicated across 4 bits and XORed with `B`, while also driving `Adder_A`'s `Cin`. Setting `Op[0] = 1` computes `A + ~B + 1 = A - B` without needing a second adder.
- **Gate-level 4-to-1 MUX:** Rather than using a built-in multiplexer block, each 1-bit decoder enable is replicated to 4 bits via a tied splitter, ANDed with its corresponding 4-bit candidate result (`Adder_A.S`, `A & B`, `A | B`, `A ^ B`), and combined through a 4-input, 4-bit `OR` gate.
- **Zero flag (`Z`):** `Result[3:0]` is split into four individual bits and fed into a 4-input `NOR` gate ($Z = \overline{R_3 + R_2 + R_1 + R_0}$).
- **Status flags scope:** `Adder_A`'s `Cout` is intentionally left unconnected; this design implements `Z` only (no separate `C`, `N`, or `V` output pins).

### Test Table

| # | `Op` | Operation | `A` | `B` | `Result` | `Z` | Notes |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | `000` | ADD | `0101` (5) | `0011` (3) | `1000` (8) | `0` | Shown in `schematic.png` |
| 2 | `000` | ADD | `1111` (15) | `0001` (1) | `0000` (0) | `1` | Unsigned wrap (`16` truncated to 4 bits); internal `Cout` ignored |
| 3 | `000` | ADD | `0110` (+6) | `0011` (+3) | `1001` (-7) | `0` | Signed two's-complement overflow |
| 4 | `001` | SUB | `0111` (7) | `0011` (3) | `0100` (4) | `0` | Positive difference |
| 5 | `001` | SUB | `0101` (5) | `0101` (5) | `0000` (0) | `1` | Equal operands assert `Z = 1` |
| 6 | `001` | SUB | `0011` (3) | `0101` (5) | `1110` (-2) | `0` | Negative result in 4-bit two's complement |
| 7 | `010` | AND | `1010` | `0110` | `0010` | `0` | Bitwise AND |
| 8 | `011` | OR | `1010` | `0110` | `1110` | `0` | Bitwise OR |
| 9 | `100` | XOR | `1010` | `0110` | `1100` | `0` | Bitwise XOR |
| 10 | `101` | Unused | `1111` | `1010` | `0000` | `1` | Defaults to `0000` |
| 11 | `110` | Unused | `1111` | `1010` | `0000` | `1` | Defaults to `0000` |
| 12 | `111` | Unused | `1111` | `1010` | `0000` | `1` | Defaults to `0000` |
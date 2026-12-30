### Logic Explanation

The circuit adds two 4-bit binary numbers (`A[3:0]`, `B[3:0]`) plus an incoming carry (`Cin`) to produce a 4-bit sum (`S[3:0]`) and a final carry-out (`Cout`). It is built bottom-up in three levels:

#### 1. Half Adder (`Half_Adder`)
Adds two single bits (`A`, `B`) with no carry-in:
- $S = A \oplus B$
- $C_{\text{out}} = A \cdot B$

| `A` | `B` | `S` | `Cout` |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

#### 2. Full Adder (`Full_Adder`)
Adds three single bits (`A`, `B`, `Cin`) by cascading two `Half_Adder` blocks and combining their carries with an OR gate: *(adjust if wired directly from primitive gates)*
- Stage 1: $S_1 = A \oplus B$, $\; C_1 = A \cdot B$
- Stage 2: $S = S_1 \oplus C_{\text{in}}$, $\; C_2 = S_1 \cdot C_{\text{in}}$
- Final carry: $C_{\text{out}} = C_1 + C_2$

In combined Boolean form:
- $S = A \oplus B \oplus C_{\text{in}}$
- $C_{\text{out}} = (A \cdot B) + \big(C_{\text{in}} \cdot (A \oplus B)\big)$

#### 3. 4-Bit Ripple-Carry Adder (`Adder_4bit`)
Four `Full_Adder` instances (`FA0`–`FA3`) are cascaded from LSB to MSB using splitters on `A`, `B`, and `S`:
- For bit $i \in \{0, 1, 2, 3\}$: `FAi` computes $S_i$ and $C_{i+1}$ from $A_i$, $B_i$, and $C_i$.
- `Cin` feeds $C_0$ of `FA0`, each stage's `Cout` feeds the next stage's `Cin` ($C_1 \rightarrow C_2 \rightarrow C_3$), and `FA3`'s `Cout` drives the output pin `Cout` ($C_4$).
- **Trade-off:** Because each stage waits for the carry from the previous stage, propagation delay grows linearly with bit width ($O(n)$). That delay is negligible at 4 bits, though wider adders typically replace ripple-carry with carry-lookahead logic.

#### 4. Overflow Behavior
- **Unsigned overflow (range `0`–`15`):** Occurs when the true sum exceeds `15`, signaled by `Cout = 1` (Test 5: `1111 + 1111 + 1 = 31`, giving `S = 1111` and `Cout = 1`).
- **Signed two's-complement overflow (range `-8` to `+7`):** Occurs when $V = C_3 \oplus C_4 = 1$, meaning the result wraps across the sign boundary even if `Cout = 0` (Test 4: `+5 + (+3) + 1 = +9`, wrapping to `1001` = `-7` with $C_3 = 1, C_4 = 0$). Note that this Task 1 circuit exposes `S[3:0]` and `Cout` ($C_4$) without a separate `V` output pin.
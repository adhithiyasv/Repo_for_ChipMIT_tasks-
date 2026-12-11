# Half Adder

Implementation of a 1-bit **Half Adder** in Logisim using basic logic gates (`XOR` and `AND`).

## Overview

A Half Adder is a **combinational logic circuit**—it has no memory, meaning its outputs depend strictly on its current inputs. Adders form the foundation of arithmetic inside a CPU's data path.

When adding two 1-bit binary numbers (`A` and `B`), the result can be `0`, `1`, or `2`:
- `0 + 0 = 0`
- `0 + 1 = 1`
- `1 + 0 = 1`
- `1 + 1 = 2` (`10` in binary)

Because `2` cannot fit in a single binary column, the circuit works just like grade-school column addition: it writes `0` in the current column (**Sum**) and carries `1` to the next column (**Carry**). This requires two outputs: `Sum (S)` and `Carry (C)`.

## Circuit Architecture

The circuit takes **2 inputs** (`A`, `B`) and produces **2 outputs** (`S`, `C`) using two basic gates:

1. **Sum (`S`) — `XOR` Gate**
   - Outputs `1` when **either** `A` or `B` is `1`, but **not both**.
   - Expression: `S = A ⊕ B`

2. **Carry (`C`) — `AND` Gate**
   - Outputs `1` only when **both** `A` and `B` are `1` (the overflow case).
   - Expression: `C = A · B`

## Boolean Expressions

```text
Sum   (S) = A ⊕ B = A'·B + A·B'
Carry (C) = A · B
```

## Truth Table

| A | B | Sum (S) | Carry (C) | Decimal Value |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 2 (`10` in binary) |

## Why Is It Called a "Half" Adder?

A Half Adder can only add two single bits—it has **no Carry-in (`Cin`) input**.

Consider adding two 4-bit numbers like `1011 + 0001` (`11 + 1 = 12`):
- **Bit 0 (LSB):** `1 + 1 = 0` with a carry of `1` → a Half Adder handles this fine.
- **Bit 1:** Now we need to add `A` (`1`), `B` (`0`), **and** the incoming carry (`1`) from Bit 0. In general, a column could even require `1 + 1 + 1 = 3` (`Sum = 1`, `Carry = 1`).

Because a Half Adder cannot accept an incoming carry from a previous bit stage, it cannot be chained directly to perform multi-bit binary addition. Instead, **two Half Adders + one `OR` gate** are combined to build a **Full Adder**, which can then be chained together into an *n*-bit adder.

## Simulation & Verification

- **Tool:** Logisim (`logisim.app`)
- **Verification:** Verified using **Project → Analyze Circuit → Table**, confirming the simulated `Sum` and `Carry` outputs match all 4 rows of the truth table.

<!-- Add your circuit screenshot to this folder and update the filename below -->
<!-- ![Half Adder in Logisim](./half_adder.png) -->

## Studied From

- [Combinational Devices 1: Half Adder and Full Adder — Down to the Wires (YouTube)](http://www.youtube.com/watch?v=dNDo4wAJBio)

# Full Adder

Implementation of a 1-bit **Full Adder** in Logisim using basic logic gates (`XOR`, `AND`, and `OR`), built by combining two Half Adders with an `OR` gate.

## Overview

A Full Adder is a **combinational logic circuit**—it has no memory, meaning its outputs depend strictly on its current inputs. Unlike a Half Adder, it adds **three** 1-bit binary numbers: two operand bits (`A` and `B`) plus an incoming carry bit (`C-IN`) from a previous stage.

When adding three 1-bit binary numbers (`A`, `B`, and `C-IN`), the result can be `0`, `1`, `2`, or `3`:

- `0 + 0 + 0 = 0` (`00` in binary)
- Any single `1` = `1` (`01` in binary)
- Any two `1`s = `2` (`10` in binary)
- `1 + 1 + 1 = 3` (`11` in binary)

Just like column addition by hand, the least significant bit stays in the current column as **Sum (`SUM`)**, and the most significant bit propagates to the next column as **Carry-out (`C-OUT`)**.

## Circuit Architecture

The circuit takes **3 inputs** (`A`, `B`, `C-IN`) and produces **2 outputs** (`SUM`, `C-OUT`) using **5 basic gates** (`2 XOR`, `2 AND`, `1 OR`), laid out top-to-bottom as follows:

1. **Upper `XOR` Gate (Half Adder 1 — Partial Sum)**
   - **Inputs:** `A` and `B`
   - Computes the intermediate sum `A ⊕ B`, which feeds into both the lower `XOR` gate and the upper `AND` gate.

2. **Lower `XOR` Gate (Half Adder 2 — Final `SUM`)**
   - **Inputs:** `A ⊕ B` and `C-IN`
   - Outputs `1` when an **odd** number of inputs (`1` or `3`) are `1`.
   - Expression: `SUM = (A ⊕ B) ⊕ C-IN`

3. **Upper `AND` Gate (Half Adder 2 — Propagated Carry)**
   - **Inputs:** `C-IN` and `A ⊕ B`
   - Outputs `1` when `C-IN` is `1` and exactly one of `A` or `B` is `1`.
   - Expression: `C2 = (A ⊕ B) · C-IN`

4. **Lower `AND` Gate (Half Adder 1 — Generated Carry)**
   - **Inputs:** `A` and `B`
   - Outputs `1` when both `A` and `B` are `1`.
   - Expression: `C1 = A · B`

5. **`OR` Gate (Final `C-OUT`)**
   - **Inputs:** Outputs from the upper and lower `AND` gates (`C2` and `C1`)
   - Outputs `1` whenever **at least two** of the three inputs (`A`, `B`, `C-IN`) are `1`.
   - Expression: `C-OUT = ((A ⊕ B) · C-IN) + (A · B)`

## Boolean Expressions

    SUM   = (A ⊕ B) ⊕ C-IN = A ⊕ B ⊕ C-IN
    C-OUT = ((A ⊕ B) · C-IN) + (A · B)
          = (A · B) + (B · C-IN) + (A · C-IN)

## Truth Table

| A | B | CIN | SUM | COUT | Decimal Value |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 | 0 | 0 (`00` in binary) |
| 0 | 0 | 1 | 1 | 0 | 1 (`01` in binary) |
| 0 | 1 | 0 | 1 | 0 | 1 (`01` in binary) |
| 0 | 1 | 1 | 0 | 1 | 2 (`10` in binary) |
| 1 | 0 | 0 | 1 | 0 | 1 (`01` in binary) |
| 1 | 0 | 1 | 0 | 1 | 2 (`10` in binary) |
| 1 | 1 | 0 | 0 | 1 | 2 (`10` in binary) |
| 1 | 1 | 1 | 1 | 1 | 3 (`11` in binary) |

## Why Is It Called a "Full" Adder?

Because a Full Adder accepts a **Carry-in (`C-IN`)** and produces a **Carry-out (`C-OUT`)**, it can handle every bit position in multi-bit binary addition—not just the least significant bit.

Revisiting the 4-bit addition `1011 + 0001` (`11 + 1 = 12`) using four chained Full Adders (a **4-bit Ripple-Carry Adder**):

- **Bit 0 (LSB):** `A = 1`, `B = 1`, `C-IN = 0` → `SUM = 0`, `C-OUT = 1`
- **Bit 1:** `A = 1`, `B = 0`, `C-IN = 1` → `SUM = 0`, `C-OUT = 1`
- **Bit 2:** `A = 0`, `B = 0`, `C-IN = 1` → `SUM = 1`, `C-OUT = 0`
- **Bit 3 (MSB):** `A = 1`, `B = 0`, `C-IN = 0` → `SUM = 1`, `C-OUT = 0`

Reading the `SUM` bits from MSB to LSB gives **`1100`** (`12` in decimal). By connecting each stage's `C-OUT` to the next stage's `C-IN`, *n* Full Adders chain together directly to build an *n*-bit adder.

## Simulation & Verification

- **Tool:** Logisim (`logisim.app`)
- **Verification:** Verified using **Project → Analyze Circuit → Table**, confirming the simulated `SUM` and `COUT` outputs match all 8 rows of the truth table (Logisim displays `C-IN` and `C-OUT` as `CIN` and `COUT` in the Combinational Analysis table).



## Studied From

- [Combinational Devices 1: Half Adder and Full Adder — Down to the Wires (YouTube)](http://www.youtube.com/watch?v=dNDo4wAJBio)

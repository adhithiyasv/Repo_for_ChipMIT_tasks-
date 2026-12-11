# XOR Gate Using Only NAND Gates

Implementation of a 2-input XOR gate (`Y = A ⊕ B`) built exclusively with **4 two-input NAND gates** in Logisim.

## Overview

A standard XOR expression (`A·B' + A'·B`) naively requires 5 NAND gates (two as inverters, two for the AND terms, and one for the final OR). By sharing a single `(A · B)'` gate across both branches, this design reduces the gate count to **4 NAND gates**—the theoretical minimum for a 2-input NAND-only XOR.

## Circuit Architecture

The circuit is structured in three stages:

1. **Stage 1 — Shared Input Gate (`NAND 1`)**
   - **Inputs:** `A`, `B`
   - **Output:** `X = (A · B)'`
   - Splits and feeds into both Stage 2 gates, eliminating the need for separate inverters.

2. **Stage 2 — Isolation Gates (`NAND 2` & `NAND 3`)**
   - `NAND 2` takes `A` and `X` → outputs `P = (A · (A · B)')'`
   - `NAND 3` takes `B` and `X` → outputs `Q = (B · (A · B)')'`

3. **Stage 3 — Output Gate (`NAND 4`)**
   - **Inputs:** `P`, `Q`
   - **Output:** `Y = (P · Q)'`

## Boolean Derivation

```text
Y = ( (A · (A · B)')' · (B · (A · B)')' )'

Applying De Morgan's Law ((M' · N')' = M + N):
Y = (A · (A · B)') + (B · (A · B)')

Applying De Morgan's Law again ((A · B)' = A' + B'):
Y = A(A' + B') + B(A' + B')

Expanding and dropping A·A' = 0 and B·B' = 0:
Y = A·B' + A'·B
Y = A ⊕ B
```

## Truth Table

| A | B | Y (A ⊕ B) |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## Simulation & Verification

- **Tool:** Logisim (`logisim.app`)
- **Verification:** Verified using **Project → Analyze Circuit → Table**, confirming the simulated output matches the XOR truth table across all 4 input combinations.


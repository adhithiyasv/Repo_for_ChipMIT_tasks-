# 4:1 Multiplexer (MUX) in Logisim

A gate-level implementation of a **4:1 Multiplexer** designed and verified in Logisim using basic logic gates (`NOT`, `AND`, and `OR`).

## Overview

A 4:1 multiplexer selects one of four 1-bit data inputs (`D0`, `D1`, `D2`, `D3`) and routes it to a single output line (`Y`) based on the 2-bit binary value applied to the select lines (`S1`, `S0`).

## Pin Configuration

| Pin | Direction | Description |
| :--- | :--- | :--- |
| `D0` – `D3` | Input | 1-bit data input lines |
| `S1` | Input | Select line (MSB) |
| `S0` | Input | Select line (LSB) |
| `Y` | Output | Selected 1-bit output |

## Boolean Expression

```text
Y = (D0 · ~S1 · ~S0) + (D1 · ~S1 · S0) + (D2 · S1 · ~S0) + (D3 · S1 · S0)
```

Exact expression verified in Logisim's **Combinational Analysis** (`Project → Analyze Circuit → Expression`):

```text
D0 ~S1 ~S0 + D1 ~S1 S0 + D2 S1 ~S0 + D3 S1 S0
```

## Function Table

Because the circuit has 6 total inputs (64 truth-table combinations), its behavior is compactly represented by the select inputs:

| `S1` | `S0` | Output (`Y`) | Active Product Term |
| :---: | :---: | :---: | :--- |
| `0` | `0` | `D0` | `D0 · ~S1 · ~S0` |
| `0` | `1` | `D1` | `D1 · ~S1 · S0` |
| `1` | `0` | `D2` | `D2 · S1 · ~S0` |
| `1` | `1` | `D3` | `D3 · S1 · S0` |

## Circuit Architecture

### Components Used
* **2 × NOT Gates** — generate the complemented select lines (`~S1` and `~S0`)
* **4 × 3-Input AND Gates** — decode each 2-bit select state and gate its corresponding data line (`D0`–`D3`)
* **1 × 4-Input OR Gate** — combines all four AND gate outputs into the final output `Y`

### How It Works
1. The select inputs (`S1`, `S0`) and their inverted outputs (`~S1`, `~S0`) are routed as four vertical control rails.
2. Each 3-input AND gate receives one data line (`D0`–`D3`) along with its unique pair of select rails:
   * **AND 1:** `D0`, `~S1`, `~S0`
   * **AND 2:** `D1`, `~S1`, `S0`
   * **AND 3:** `D2`, `S1`, `~S0`
   * **AND 4:** `D3`, `S1`, `S0`
3. For any combination of `S1` and `S0`, exactly **one** AND gate is enabled and passes its data input through while the other three remain `0`.
4. The 4-input OR gate forwards the active AND gate's signal directly to `Y`.

## Verification

* **Combinational Analysis:** Verified via `Project → Analyze Circuit` that Logisim derives `D0 ~S1 ~S0 + D1 ~S1 S0 + D2 S1 ~S0 + D3 S1 S0` for output `Y`.
* **Interactive Simulation:** Confirmed using the Poke Tool that toggling each select state (`00`, `01`, `10`, `11`) routes only the corresponding data input (`D0`–`D3`) to `Y`.


# Crypto co-processor: NEBULA run results

Design `crypto_soc`: AES-128/256, SHA-256, ChaCha20, BLAKE2s behind a UART host controller.
5 asynchronous master clocks, each with a divided companion clock (10 domains).
Library sky130 HD, typical corner `tt_025C_1v80`. Pre-layout numbers include a 10% timing margin.

## Setup timing per domain (pre-layout, WNS ns / TNS ns / violations)

| Domain | Baseline | Final |
|---|---|---|
| CLK_AES | 0.000 / 0.000 / 0 | 0.000 / 0.000 / 0 |
| CLK_AES_C | −0.287 / −8.139 / 62 | 0.000 / 0.000 / 0 |
| CLK_BLK | 0.000 / 0.000 / 0 | 0.000 / 0.000 / 0 |
| CLK_BLK_C | −11.113 / −2368.922 / 443 | 0.000 / 0.000 / 0 |
| CLK_CHA | 0.000 / 0.000 / 0 | 0.000 / 0.000 / 0 |
| CLK_CHA_C | −4.813 / −591.643 / 216 | 0.000 / 0.000 / 0 |
| CLK_HOST | −0.141 / −8.916 / 181 | 0.000 / 0.000 / 0 |
| CLK_SHA | 0.000 / 0.000 / 0 | 0.000 / 0.000 / 0 |
| CLK_SHA_C | −6.042 / −130.739 / 51 | 0.000 / 0.000 / 0 |
| CLK_UART | 0.000 / 0.000 / 0 | 0.000 / 0.000 / 0 |
| **Total** | **−11.113 / −3108.360 / 953** | **0.000 / 0.000 / 0** |

## Area and power

| | Baseline | Final |
|---|---|---|
| Cell area | 584,253 µm² | 600,636 µm² (+2.80 %, budget 3 %) |
| Power, 20 µs workload | 61.569 mW | 61.625 mW (+0.09 %, budget 5 %) |

## Iterations

| # | Module | Technique | Result |
|---|---|---|---|
| 1 | `blake2s_G` | Parallel-prefix (Kogge-Stone) adder | Accepted: CLK_BLK_C closed (−11.113 → 0) |
| 2 | `sha256_core` | Parallel-prefix adders | Accepted (−6.042 → −4.931) |
| 3 | `sha256_core` | Balanced carry-save tree | Rejected: slower |
| 4 | `chacha_qr` | Parallel-prefix adder | Accepted: CLK_CHA_C closed |
| 5 | `aes_key_mem` | Balanced XOR tree | Accepted (−0.287 → −0.254) |
| 6 | `aes_key_mem` | Priority if-else → case | Accepted: CLK_AES_C closed |
| 7 | `sha256_w_mem` | Parallel-prefix adder | Accepted (−4.931 → −1.554) |
| 8 | `sha256_core` | Arrival-time operand regrouping | Rejected: slower |
| 9 | `soc_host_ctrl` | Look-ahead registered FSM outputs | Accepted: CLK_HOST closed |
| 10 | `sha256_core` | Algebraic ch/maj rewrite | Accepted (−1.554 → −0.945) |
| 11 | `sha256_w_mem` | Priority-chain merge | Rejected: no change after synthesis |
| 12 | `sha256_w_mem` | 4-operand carry-save compression | Accepted (−0.945 → −0.036) |
| 13–14 | `sha256_core` | Further compression attempts | Both rejected at the STA gate; remainder 0.036 ns (margin only) |
| 15 | 2 modules on CLK_SHA_C | Scoped gate sizing, **user-authorized**, no RTL change | CLK_SHA_C closed |

Every accepted RTL change was formally proven equivalent to the original and passed simulation.

## After place and route (OpenROAD, global-route parasitics; not sign-off)

| | Initial RTL | Final RTL |
|---|---|---|
| Setup WNS / TNS / violations | −4.637 / −692.0 / 1,191 | **0.000 / 0.0 / 0** |
| Hold violations | 0 | 0 |
| Cell area incl. clock tree and repair buffers | 677,059 µm² | 675,056 µm² |

Same flow and SDC for both. The pre-layout margin is not applied after layout.

# NEBULA — agentic RTL timing closure

**Team PathForge · Astera Labs Nebula Challenge @ IIT Bombay · 🏆 1st place**

NEBULA is an LLM-agent pipeline that fixes setup-timing violations **by rewriting RTL only**,
with no synthesis tricks and no manual gate edits. An agent proposes a change, and the change
is kept only if it passes every gate:

1. **Static timing (STA):** the targeted paths must actually get faster.
2. **Simulation:** the design still passes its testbench.
3. **Formal equivalence:** the new RTL is *proven* to behave the same as the original
   (sequential equivalence, including deliberate pipeline-latency changes).
4. **Power and area budgets:** total area and power stay inside fixed limits.

Every attempt, accepted or rejected, is recorded with its measured numbers.

## How it works (high level)

```
 synthesize + STA ─► rank violations ─► map each failing path back to RTL lines
        ▲                                         │
        │                                         ▼
 record result ◄─ power/area check ◄─ formal proof ◄─ simulation ◄─ STA gate ◄─ agent rewrites RTL
```

Twelve stages per iteration. Failing gate-level paths are traced back to the exact RTL lines
and operators that cause them, related paths are grouped so one fix serves many, and candidate
techniques are ranked before the agent writes any code. A ledger carries what worked and what
failed into the next iteration.

*The implementation is proprietary and not part of this repository.*

## Results

### Crypto co-processor (main benchmark)
AES-128/256, SHA-256, ChaCha20 and BLAKE2s engines behind a UART host; 10 clock domains;
sky130 HD, typical corner.

| | Before | After NEBULA |
|---|---|---|
| Setup violations (with 10% pre-layout margin) | 953 | **0** |
| Worst negative slack (WNS) | −11.113 ns | **0.000 ns** |
| Total negative slack (TNS) | −3108.36 ns | **0.000 ns** |
| Domains closed | 5 of 10 | **10 of 10** (9 by RTL changes alone) |
| Area | 584,253 µm² | +2.80 % |
| Power (20 µs workload) | 61.569 mW | 61.625 mW (+0.09 %) |
| Violations after place & route | 1,191 | **0** |

15 iterations: 10 accepted, 5 rejected at the STA gate. The last 0.036 ns on one domain was
closed by user-authorized, scoped gate sizing; everything else was RTL. Details:
[results/crypto_soc.md](results/crypto_soc.md).

### NEBULA vs a plain LLM (sensor-hub benchmark)
Same model, same RTL, rules, tools and iteration cap; the plain-LLM arm got no pipeline.

| | NEBULA | Plain LLM |
|---|---|---|
| Domains closed | **5 of 5** | 4 of 5 |
| Failing endpoints left | **0** | 163 |
| Power change | **+1.72 %** | +4.87 % |
| Extra latency | **+2 cycles** | +7 cycles |
| Area change | +1.30 % | **+0.44 %** |

n = 1 run per arm. Details: [results/vs_plain_llm.md](results/vs_plain_llm.md).

## Tools

Yosys · OpenSTA · OpenROAD · Icarus Verilog · SkyWater sky130 HD · Claude Code

## Credits

Third-party RTL in the crypto benchmark: Secworks Sweden AB (AES, SHA-256, ChaCha20, UART) and
Assured AB (BLAKE2s), BSD 2-clause, by Joachim Strömbergson. The SoC integration (host
controller, engine wrappers, async FIFOs, clock dividers, reset synchronizers) was written by
the team.

---
© 2026 Team PathForge. All rights reserved. This repository is a showcase; no licence to reuse
its contents is granted.

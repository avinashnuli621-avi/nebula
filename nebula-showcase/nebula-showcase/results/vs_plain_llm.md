# NEBULA vs a plain LLM

Sensor-hub benchmark (`top`, 5 asynchronous clock domains), sky130 HD, typical corner.

Both arms used the same model, the same original RTL, SDC, testbench, tools, acceptance rules
and budgets, and a cap of 8 iterations. The plain-LLM arm got the same rules and acceptance gate
in its prompt but none of NEBULA's pipeline. All final numbers were re-measured independently on
each arm's final RTL with the same scripts (synthesis + OpenSTA, pins-only simulation, 20 µs
power workload).

| Metric | Baseline | NEBULA | Plain LLM |
|---|---|---|---|
| Domains closed (setup) | 1 of 5 | **5 of 5** | 4 of 5 (async-FIFO path open) |
| Setup WNS / TNS | −7.967 / −336.052 ns | **0.000 / 0.000** | −0.252 / −36.980 ns |
| Failing setup endpoints | 250 | **0** | 163 |
| Area | 671,137 µm² | 679,883 (+1.30 %) | **674,069 (+0.44 %)** |
| Power (20 µs) | 89.316 mW | **90.851 (+1.72 %)** | 93.666 (+4.87 %, budget 5 %) |
| Extra latency on the FIR output | — | **+2 cycles** | +7 cycles |
| Iterations used / accepted / rejected | — | 8 / 8 / 0 | 8 / 6 / 2 |
| Accepted changes formally proven | — | 8 / 8 | 6 / 6 |
| Simulation (re-run) | — | PASS | PASS |
| Output tokens | — | ~0.46 M (upper bound) | **0.085 M** |

## Caveats

- One run per arm, one design, typical corner only.
- The plain-LLM prompt carried the same rules and acceptance gate, so it is a strong baseline.
- NEBULA used roughly 5× the tokens.


# W5 Sweep Table — Accuracy Investigation

## Background

<img width="1920" height="1080" alt="20260611_09h26m27s_grim" src="https://github.com/user-attachments/assets/a24a9a28-f1b8-4bcf-8876-0d552889a5c1" />
<img width="461" height="226" alt="terminal block mappings" src="https://github.com/user-attachments/assets/a380b487-f306-49fa-bdcb-0b92054e6d44" />
<img width="86" height="255" alt="triac in circuit" src="https://github.com/user-attachments/assets/0269b4fb-ae7c-42a0-aeed-697521d738fd" />
<img width="652" height="194" alt="triac power regulation" src="https://github.com/user-attachments/assets/0fc1e141-91a6-4a6a-934b-4bcbe95895cc" />
The W5 is a power regulator implemented using triacs, hence the power regulation is non-linear with the input signal current. Unfortunately, it is impossible to find the documentation online which maps the signal current to the output power, hence it was necessary to design a methodology to map the relationship between the PLC output current (controlled by setting a constant from 0 to 4000) and the output power to control the heater

The 71-point sweep table (K500–K4000, step K50) used by `watts_to_k()`/`k_to_watts()` was measured once and is assumed static. A set of independent (V, A) measurements taken later while the TCU was running showed a systematic discrepancy from the table at several points, prompting an investigation into whether the table needs to be re-measured with denser sampling.

## Measurements

Eleven (V, A) pairs were recorded during a live test run. Matching each to the nearest table entry by wattage:

| Measured W | Nearest table K | Table W | Error | Error % |
|---|---|---|---|---|
| 102.68 | K650 | 102.680 | 0.00 | 0.00% |
| 208.16 | K900 | 209.760 | −1.60 | −0.76% |
| 310.82 | K1050 | 295.792 | +15.03 | **+5.08%** |
| 420.45 | K1200 | 399.960 | +20.49 | **+5.12%** |
| 1024.20 | K1850 | 1017.456 | +6.74 | +0.66% |
| 1330.00 | K2150 | 1309.308 | +20.69 | **+1.58%** |
| 1529.09 | K2400 | 1527.186 | +1.90 | +0.12% |
| 1638.35 | K2550 | 1637.250 | +1.10 | +0.07% |
| 1826.24 | K2900 | 1828.814 | −2.57 | −0.14% |
| 1929.91 | K3250 | 1925.937 | +3.98 | +0.21% |
| 1990.56 | K3700 | 1959.492 | +31.07 | +1.59% (saturation region — expected) |

Most points match within ~0.7%, which is consistent with normal interpolation error between K50 steps. A few points — notably the 310.82W and 420.45W measurements — show a **systematic +5% positive bias**, well outside normal interpolation noise.

## Conclusion

A +5% offset that's roughly consistent in sign and magnitude across multiple points, rather than randomly scattered, indicates a **systematic shift in operating conditions between the original sweep and the test run** — not a sampling-density problem. Likely causes, in rough order of probability:

1. **Mains voltage difference** between the day the sweep was run and the day of the test (power output scales with V², so even a small mains voltage difference produces a magnified wattage difference)
2. **Heater element resistance drift** with temperature/age
3. **W5 BIAS pot (VR1) position** shifting slightly since the sweep

## Recommendation

**Do not** re-run the sweep with denser sampling (e.g. starting from K525, same K50 step). Denser sampling only reduces *interpolation* error between points, which was already small (~0.7%) outside the problem region. A systematic offset of this size and sign-consistency will persist regardless of sample density — you'd just get more points with the same ~5% bias baked in.

**Correct fix:** re-run the full 71-point sweep under conditions matching the actual test as closely as possible — TCU running, heater at thermal equilibrium, similar time-of-day for consistent mains voltage — then replace `_K_TABLE` in `test_logic.py` with the new values. This addresses the actual cause (drifted operating conditions) rather than working around it with more samples.

This has not yet been done as of the last update to this page — it remains an open action item before the linearity test results can be trusted to the <1% level.

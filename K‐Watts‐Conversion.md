# K ↔ Watts Conversion

This page documents how the app converts between a target heater power (watts) and the PLC's K constant — the one piece of the old Stepped Heat Load Test page that's still load-bearing today, since both the AMAT0 Stress Test and the 2kW Sequence Test depend on it.

## Implementation

`watts_to_k()` / `k_to_watts()` live in `test_logic.py` and use **piecewise-linear interpolation over a 71-point empirical sweep table** (K500–K4000, step K50). This was deliberately chosen over a 3-parameter phase-angle model after the model was found to have systematic bias up to −7.6W (~13% relative error) in the K500–800 range — exactly where low-watt test stages land. Piecewise-linear is exact at every measured point and has much smaller error in that critical low range, even though its overall RMSE across the full curve is technically worse than the model's. See [W5 Sweep Table Accuracy](W5‐Sweep‐Table‐Accuracy) for the full investigation.

Roughly, K500 ≈ 58W (W5 minimum firing threshold) up to K3700+ ≈ 1959W (saturation — the W5/heater combination's practical maximum regardless of further K increase).

If you ever see "no current" or wildly wrong output at a specific target wattage, check `watts_to_k(target)` against the table first — it's more likely a stale/incorrect K table than a hardware fault.

## Current users

- **2kW Sequence Test** (`gui/sequence_test_tab.py`): converts each user-defined stage's watts directly to K via `watts_to_k()`, sent as a single instant jump (no ramping) through `main_window._cmd_set_k`.
- **`gui/heater_tab.py`**: manual watts entry on the Heater tab goes through the same conversion via `heater.set_watts()`.

The AMAT0 Stress Test does not use this conversion at all — its heat source is a separate 2kW heater used to pre-heat the AMAT0 tank externally, not the TCU's own W5/PLC-controlled heater.

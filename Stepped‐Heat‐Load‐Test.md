# Stepped Heat Load Test — Architecture

This page documents how the stepped heat load test works end to end: settings, K↔watts conversion, pass conditions, and the steady-state timing model.

## Settings (Settings → Post-Repair Test)

All stepped test parameters are user-configurable in the Post-Repair Test tab — there is no separate "Response Test" tab; that was merged in to keep all test configuration in one place.

| Setting | Key | Default | Notes |
|---|---|---|---|
| Temp setpoint | `temp_setpoint` | 22.0°C | Pass condition |
| Temp tolerance | `temp_tolerance` | 0.5°C | ± around setpoint |
| Flow setpoint | `flow_setpoint` | 50.0 L/min | Pass condition |
| Flow tolerance | `flow_tolerance` | 0.5 L/min | ± around setpoint |
| Start watts | `stepped_start_watts` | 0 W | First step target |
| Stop watts | `stepped_max_watts` | 2000 W | Last step target (heater rated 2kW) |
| Step size | `stepped_step_size_w` | 100 W | Increment per step |
| Time per step | `stepped_step_duration_s` | 300 s | Dwell time before averaging |
| RMSE threshold | `stepped_rmse_threshold_w` | 20.0 W | Linearity pass/fail bound |

Step count is always computed dynamically as `(stop − start) / step_size + 1` — there is no hardcoded step count anywhere in the UI. Changing any of the above in Settings immediately changes what `build_step_table()` produces on the next test run.

## Pass Conditions (checked every second, abort immediately on violation)

1. Inlet temp = setpoint ± tolerance
2. Flow rate = setpoint ± tolerance
3. BS status word = `0x400400` (normal TCU running state)

Any violation calls `_end_test('FAIL', reason)` and sets K=0 immediately. There is no grace period — the old `flow_fail_grace` / low-flow-counter mechanism was removed when the BS-word check was added, since BS already captures TCU fault states more precisely than a flow-only check.

At the end of the test, two additional pass/fail checks apply to the fitted result:
- **Linearity**: RMSE of the net-cooling-vs-watts fit must be below the RMSE threshold.
- **Capacity**: extrapolated net cooling % at the 28,604W design target must be < 100%.

## K ↔ Watts Conversion

`watts_to_k()` / `k_to_watts()` in `test_logic.py` use **piecewise-linear interpolation over the 71-point empirical sweep table** (K500–K4000, step K50). This was deliberately chosen over a 3-parameter phase-angle model after the model was found to have systematic bias up to −7.6W (~13% relative error) in the K500–800 range — exactly where the low-watt test steps land. Piecewise-linear is exact at every measured point and has much smaller error in that critical low range, even though its overall RMSE across the full curve is technically worse than the model's.

If you ever see "no current" or wildly wrong output at a specific target wattage, check `watts_to_k(target)` against the table first — it's more likely a stale/incorrect K table than a hardware fault.

## Steady-State Timing

The 5-minute (or whatever `stepped_step_duration_s` is set to) dwell window does **not** start when the test sends the new K value — it starts when the **PLC confirms receipt**. This matters because MEWTOCOL commands can require many retries under marginal signal conditions (see [MEWTOCOL Debugging](MEWTOCOL‐Debugging)), and counting dwell time during the retry period would mean averaging over a period where the heater was still at the *previous* step's output level.

Flow:
1. `test_tab` emits `sig_set_k(k)`, sets `_k_pending = True`
2. `main_window._cmd_set_k` calls `heater.set_k(k)` — may retry up to `PLC_MAX_RETRIES` times
3. On success, `main_window` emits `test_tab.sig_k_confirmed(k)`
4. `test_tab._on_k_confirmed` sets `_k_pending = False`, resets `_step_start = time.time()` and clears `_step_samples`
5. The per-second tick (`_tick`) is paused entirely while `_k_pending` is `True` — no step-elapsed time accrues during retries

## Logging

A CSV row is written **every second**, regardless of `_k_pending` state, with columns:
```
timestamp, step, target_watts, k_constant, inlet_temp, flow_rate, cooling_pct, step_elapsed_s, k_pending
```

The `k_pending` column lets you distinguish, in post-processing, which rows fall inside the retry-confirmation window versus the steady-state window. Only rows with `k_pending=0` are included in `compute_step_avg()` for the per-step average used in the linearity fit.

## Net Cooling Signal

The raw cooling % signal includes the TCU's baseline load (pump motor heat, etc.) even at K=0. `fit_and_extrapolate()` subtracts the K=0 step's cooling % from every other step before fitting, and excludes the K=0 step itself from the fit (net cooling is 0 by definition there). The returned dict includes `baseline_pct` so the raw offset is visible if needed. All extrapolation and pass/fail logic operates on **net** cooling, not raw.

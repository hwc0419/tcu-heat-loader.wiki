# Step Response Test

> **Status: not currently usable.** This feature has no settings UI and will fail immediately with "Invalid step settings in config" if you try to start it from the current build. See Outstanding Work below before relying on it.

## What it is for

`gui/response_test_tab.py` is a separate top-level tab (`tab_response`) from the [Stepped Heat Load Test](Stepped‐Heat‐Load‐Test). Where the stepped test asks "is the TCU's steady-state cooling capacity linear with heat load, and does it have enough headroom for the production target?", the step response test asks a different question: **how fast does the TCU react when the heat load changes, and does it ever overshoot the temperature setpoint while settling?**

For each stage, it:
1. Commands a new heater watts setpoint
2. Watches the water (inlet) temperature for the start of a thermal response (a rise/fall that's statistically distinguishable from baseline noise — "transient detected")
3. Watches for the temperature to settle into a steady-state window (N consecutive seconds within a tolerance band)
4. Records the transient phase statistics (mean/std/max/min) and the steady-state phase statistics separately
5. Holds at steady state for the remainder of a 30-minute dwell, checking the setpoint stays within tolerance throughout (this is the per-stage pass/fail)
6. Moves to the next stage and repeats

This is conceptually similar to a control-systems step response test — it characterises the TCU's transient dynamics (response time, overshoot, settling behaviour) stage by stage, rather than just its final steady-state value.

## Output

- A live graph of water/element/inlet temperature vs time, with a vertical line marking each stage change
- A summary graph of response time (t_steady − t_cmd) vs heat load watts across all stages
- A CSV (`logs/step_response_<timestamp>.csv`) with one row per stage: stage watts, t_cmd, t_thermal, t_steady, transient and steady-state statistics, PZEM mean V/A/W, and pass/fail
- An SVG per stage in `logs/reports/stage_<watts>W.svg` summarising that stage's transient

## How it's supposed to be used (intended workflow)

1. Configure the step range in Settings (start watts, end watts, step size) — **this UI does not currently exist**, see below
2. Start the TCU and bring it to steady state at the normal setpoint, with flow established, exactly as for the stepped heat load test
3. Press Start on the Step Response tab
4. The test runs autonomously through each stage; if the requested end watts exceeds the heater soft limit, an admin password prompt appears before the test can proceed (the same `heater_soft_limit_w` / `access_password_hash` mechanism used elsewhere in the app)
5. The test can be aborted at any time, which sets heater watts to 0 and saves whatever data was collected up to that point
6. If the TCU reports an abnormal BS status during the test, `on_tcu_abnormal()` is called automatically (wired from `main_window`) — heater is forced off and the test aborts with a warning dialog

## Outstanding Work

This feature was scaffolded with a full UI, graph, CSV export, and SVG export, but the settings layer behind it was never finished. In order of how blocking each item is:

1. **No settings exist for the step range.** `_on_start()` calls `settings.get('heater_step_start_w')`, `heater_step_end_w`, and `heater_step_size_w` — none of these keys exist in `settings_manager.py`'s defaults dict. `settings.get()` on a missing key returns `None`, which fails the `isinstance(v, int)` check immediately, so the test cannot start at all in the current build. These three settings, plus a settings tab UI to edit them, need to be added — following the same pattern used for the stepped heat load test's settings in Settings → Post-repair Test.

2. **Transient/steady-state detection settings also don't exist.** `thermal_response_min_samples`, `steady_state_window_sec`, and `steady_state_tolerance` are read by `_check_thermal_response()` / `_check_steady_state()` but have no defaults and no UI. Even once (1) is fixed, the test would still fail or behave unpredictably here.

3. **`retranslate()` references `self._grp_graph` and `self._grp_summary`, which are never assigned anywhere in the class** (`_build_graph()` and `_build_summary_graph()` use a local `panel` variable, not `self._grp_*`). This will raise `AttributeError` the first time the UI language is switched while this tab exists. Either assign these attributes in the build methods, or remove the two lines from `retranslate()` if title retranslation isn't actually needed for these panels.

4. **No decision has been made on whether this feature is still wanted.** Given the stepped heat load test now covers the main qualification need (linearity + capacity against the 28,604W design target), it's worth confirming with the supervisor whether step response characterisation is still a requirement before investing time in (1)–(3), or whether this tab should be removed entirely to reduce the codebase's surface area.

Until (1) is resolved, this tab is present in the UI but completely non-functional — clicking Start always shows the "Invalid step settings in config" error dialog.

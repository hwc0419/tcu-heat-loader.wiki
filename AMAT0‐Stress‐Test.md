# AMAT0 Stress Test

Supervisor-directed replacement for the old stepped heat load test. Since sustained heat load on the TCU can no longer be guaranteed in the test rig, this test instead applies a single hot-water **burst** from a pre-heated AMAT0 tank and checks that the resulting temp/flow decay matches the statistical envelope of every TCU previously tested — pass or fail, all of them, since the reference dataset grows continuously and is never frozen.

This explicitly does **not** validate the original 22±0.5°C @ 50±1 L/min sustained-load design target. That's a deliberate scope reduction, not an oversight.

## Procedure

1. AMAT0 tank connected to a separate 2kW heater, heated to roughly 80°C (loosely controlled — manual timing, accepted as natural run-to-run variability, not tightened).
2. Heater disconnected, AMAT0 connected to the TCU.
3. Operator presses **Start** on the AMAT0 Stress Test tab. This sends the TCU start command and begins per-second logging in the same action.
4. Every second: temp and flow are recorded, along with three running markers (see below).
5. Logging continues until the stopping condition is met (see Stopping Rule), then the run is evaluated against the dataset and saved.

## Transient Detection (`settle_detection.find_settle_point`)

Three markers are computed from the temp series every second, scanning from `t=0`:

- **`transient_start_time`** — the first `t` where temp is out of tolerance (±`stress_test_tolerance`, default 0.1°C around the setpoint). There's normally a short delay after Start before the AMAT0 burst actually reaches the TCU, during which temp can still read in-tolerance, so this marks when the real disturbance begins, not necessarily `t=0`.
- **`test_end_time`** — the first `t` where temp has been continuously in-tolerance for `stress_test_settle_duration_s` (default 300s) consecutive seconds. This **keeps updating** as the series grows: if temp wobbles back out of tolerance after an initial settle, the clean-run counter resets, and `test_end_time` only advances again once a fresh 300-second clean run completes. It is not frozen at the first time it's ever achieved.
- **`transient_end_time`** — scanning backward from `test_end_time`, the first `t` where temp was out of tolerance. In the common case (no wobble) this equals `transient_start_time`. If a wobble occurs after the initial settle but before the clean window completes, this captures it — `transient_end_time` will be later than `transient_start_time`.

These two are deliberately separate metrics, even though they're correlated and a unit failing one will usually fail the other: `transient_start_time` captures "how long until it first calmed down," `transient_end_time` captures "did it wobble again right before the clean window."

## Stopping Rule (`should_stop_logging`)

A run must log for at least as long as the **dataset's historical maximum** `test_end_time`, not just its own:

```
required = own test_end_time, if no dataset history exists yet
         = dataset's max(test_end_time), otherwise
stop when: test_end_time is not None AND test_end_time >= required AND elapsed_s >= required + tail_s
```

A fast-settling unit doesn't stop early just because it personally settled fast — it keeps logging (while still being checked for a possible late wobble) until enough additional clean time accumulates to reach the dataset's historical floor. This guarantees the per-timestep statistical comparison (below) always has a full window of data available, regardless of how fast or slow this particular unit settles.

**Known bootstrap limitation, accepted as-is:** for the very first run ever (empty dataset, no historical max to wait for), the run stops as soon as its *own* settle+tail is satisfied. A late wobble after that point would never be caught for that specific run. This is inherent to having no history yet, not a bug, and is not planned to be fixed.

## Statistical Comparison (`compute_dataset_stats`, `evaluate_run`)

Comparison is separate from the stopping rule and uses a different anchor: every run's temp/flow series is truncated to `min(test_end_time)` across the whole dataset (the **fastest**-settling run on record, not the slowest) — so the common comparison window is `t=0` to that minimum. Per-timestep mean and standard deviation are computed across the dataset at each `t` in that window, and the run under test gets a z-score at every timestep. `|z| > stress_test_z_threshold` (default 2.576, i.e. ~1% two-tailed) at any timestep fails that timestep; failing timesteps are drawn as red dashed vertical lines on the graph. `transient_start_time` and `transient_end_time` each also get a single scalar z-score the same way.

`min(test_end_time)` can only decrease as faster-settling units are added to the dataset over time — this causes the comparison window to drift narrower, which was an explicitly accepted tradeoff rather than re-anchoring to a fixed reference set.

With fewer than 2 prior runs in the dataset, standard deviation is undefined/zero everywhere, so `evaluate_run` returns `passed=None` rather than attempting a z-score test — early versions of this logic divided by a near-zero epsilon in that case, which produced false fails with z-scores in the billions; this is fixed.

## Dataset Policy

Every tested TCU — pass, fail, or recorded-with-no-verdict (n<2) — is added to the dataset after being evaluated against the stats as they stood *before* that run. There is no frozen "30 golden reference units" set; the population grows forever and statistics are recomputed after every run. A unit that times out without ever settling (hits `stress_test_max_duration_s`, a 2.5-hour hard ceiling) is treated as aborted, not added to the dataset, since it has no `test_end_time` to record.

This means a genuinely bad unit that's tested and fails will still pull the population mean/std (and possibly `min(test_end_time)`, if it happens to settle unusually fast despite failing for another reason) slightly toward itself — accepted as a tradeoff of the "everyone counts" policy.

## Persistence

One JSON file per run under `reference_data/`, named by run ID (timestamp with microsecond resolution, to avoid same-second collisions during fast/automated testing). Dataset-wide stats cached in `reference_data/_dataset_stats.json`, recomputed and re-saved after every run; this file is explicitly excluded when loading "all runs" so it doesn't get misread as a run itself.

## CSV Logging

One row per second: `elapsed_s, temp, flow_rate, in_tolerance, transient_start_time, test_end_time, transient_end_time` — all as live, running values at that second, not just the final scalars, so the full transient history is visible in the log even for an aborted or in-progress run.

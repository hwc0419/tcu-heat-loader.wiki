# AMAT0 Test

## Test Procedure

This test validates that a repaired Haake ASM TCU can support the Photo Tool heat load by measuring the temperature and flow rate over time for the TCU under test and referencing it against a dataset of known-good TCUs. The test passes if the TCU's temp/flow rate profile matches the reference dataset and the transient response time is statistically similar.

### Before Testing

1. On the M4422-22 415V mains switch, turn both PCW valves open and the TCU switch on.
2. Ensure all water pipes are connected and the water circuit is closed:
   **AMAT out → 2kW heater in → 2kW heater out → TCU in → TCU out → AMAT in**
3. Point the Fluke62 Max IR gun at the AMAT0 heater tank — ensure the IR gun is on at all times.
4. Set the AMAT0 setpoint temp to 80°C, wait for the IR gun to show 45°C (takes ~20 minutes).

### During Testing

1. On the touchscreen, go to **TCU++ app → AMAT0 Transient Test**, enter the TCU Serial No. then press **Start**.
2. While the test is running, watch both the temp and flow rate graphs. The shape of both graphs should match the reference. Reference graphs are at:
   ```
   /home/hwc0419/projects/tcu-heat-loader/tcu_app/pictures/
   ```
3. The test will end automatically and conclude Pass or Fail.

### After Testing

1. Export the temp and flow rate graphs — choose a folder to save them to (default: `/home/hwc0419/projects/tcu-heat-loader/tcu_app/`).
2. Shutdown the RPi, turn off the power supply to the display and RPi, remove the SD card.
3. Bring the SD card to Office Level 2, find the RPi there and insert the SD card.
4. Turn on the RPi, connect phone hotspot to the RPi, open the web browser and log in to your Cloud Drive (OneDrive or Google Drive).
5. Upload the graphs and raw data file from the RPi to your Cloud Drive.

---

## Background

Supervisor-directed replacement for the old stepped heat load test, renamed from "AMAT0 Stress Test" to "AMAT0 Test" alongside a substantial methodology redesign. Since sustained heat load on the TCU can no longer be guaranteed in the test rig, this test instead applies a single hot-water **burst** from a pre-heated AMAT0 tank and checks that the resulting temp/flow decay falls within the range observed across a growing set of known-good reference runs.

This explicitly does **not** validate the original 22±0.5°C @ 50±1 L/min sustained-load design target. That's a deliberate scope reduction, not an oversight.

In-app, this is now two sub-tabs: **Main** (the gated, scored pass/fail test) and **Reference** (builds and manages the comparison dataset).

## Transient Detection (`settle_detection.find_settle_point`)

Unchanged in spirit from the original design, but with a real bug fixed this session. Three markers are computed from the temp series every second, scanning from `t=0`:

- **`transient_start_time`** — the first `t` where temp is out of tolerance (±`stress_test_tolerance`, default 0.1°C around the setpoint).
- **`test_end_time`** — the first `t` where temp has been continuously in-tolerance for `stress_test_settle_duration_s` (default 300s) consecutive seconds. This locks in place once achieved and only moves again if a *later* wobble resets the clean-run counter and a fresh 300-second streak is re-achieved.
- **`transient_end_time`** — scanning backward from `test_end_time`, the first `t` where temp was out of tolerance.

**Bug fixed this session:** `test_end_time` previously recomputed every single second once the in-tolerance streak first passed the threshold (`consecutive_in_tol >= settle_s`), instead of locking on first achievement (`consecutive_in_tol == settle_s`). This made it climb indefinitely for the rest of any long clean run instead of staying fixed — which silently broke the Endurance check on any run with a substantial steady-state period, since `(duration - test_end_time)` kept shrinking toward zero the longer a unit stayed clean. Fixed and verified against both the long-clean-run and post-wobble-recovery cases.

## Pass Condition — Four Independent Checks, All Must Pass

The original design used per-timestep z-scores against a fitted statistical distribution. **Replaced this session** with a much simpler range-based design, after reviewing real test data (four genuine TCU runs) showed very little run-to-run variation in shape or duration among known-good units — fitting a distribution was solving a harder problem than the data actually presents.

1. **Time-matching:** this run's `transient_duration` (`transient_end_time − transient_start_time`) must fall within `[min, max]` of the pass-dataset's transient durations.
2. **Temp-shape matching:** this run's temp curve, compared individually against **every** pass-dataset run, must produce an MSE that falls within `[min, max]` of the pass-dataset's own internal pairwise-MSE range — checked per reference run, not combined or averaged.
3. **Flow-shape matching:** identical to #2, independently, for flow.
4. **Endurance:** `(stress_test_duration_s − test_end_time) > stress_test_min_endurance_s` — however much of the fixed test window remained *after* the unit first settled must exceed a minimum (default 600s).

### Alignment (a real bug found and fixed this session)

Shape comparisons need two runs' transient windows to line up by *time-since-disturbance-began*, not by raw array index — two genuinely identical-shaped runs can have their AMAT0 burst arrive a few seconds apart in absolute time purely from burst-arrival timing, not because anything about the unit differs. The first implementation aligned by `max(transient_start_time)`/`min(transient_end_time)` (shared absolute window), which is wrong: it compares whatever each run's *array index* happens to be at that shared window, not the same *relative* point in each run's own transient. Fixed to slice each series starting at its own `transient_start_time` first, **then** truncate both relative-aligned slices to the shorter of the two transient durations. Verified with a synthetic case (two runs with identical underlying shape, one offset 5 seconds later) — the buggy version produced a large nonzero MSE for two genuinely identical curves; the fixed version correctly produces ~0.

## Dataset Gating and Filing

The pass-only dataset needs a real population before range-based comparisons are meaningful — a 2-point dataset produces a single-point range that almost nothing can ever fall within (verified directly: even a run compared against itself can fail this way with so little data).

- **`stress_test_min_seed_runs`** (default 30, adjustable in Settings): the Main sub-tab's Start button is disabled until the pass dataset reaches this size.
- **Reference sub-tab:** a simplified test flow for building the dataset — optional serial, no verdict shown (the point is building the comparison set, not evaluating against one), every completed run auto-files into `pass/` unconditionally. Also has a dataset management table (run ID, serial, transient duration, verdict, source) with per-row delete, CSV import, and graph view of any selected run.
- **Filing:** fully automatic based on the computed verdict — pass/fail decisions are no longer a manual operator step (an earlier design in this project required manual confirmation before filing; that was explicitly reversed).
- **No more duration buckets:** an earlier version of this redesign split the dataset by `duration_s` (so only same-duration runs were compared), but with the realistic dataset size (a handful to low hundreds of runs, not thousands) this fragmented the small real dataset into single-point ranges. Removed — one flat pass-only dataset, since relative-position alignment already makes runs of different lengths comparable.

## Seed Data

The pass dataset was seeded this session with four genuine runs from a known-good TCU. Three were existing app-format CSV logs; the fourth was a manually-merged multi-column spreadsheet export (not a genuine single-run log) and was excluded — its temp/flow columns were extracted and the transient times re-derived from the raw data instead.

## Persistence

`reference_data/pass/<run_id>.json` and `reference_data/fail/<run_id>.json` — one file per run, fields: `run_id`, `duration_s` (recorded for reference/display only, no longer used to select comparison candidates), `tcu_serial`, `imported` (true for CSV-imported reference runs), `temp_series`, `flow_series`, `transient_start_time`, `test_end_time`, `transient_end_time`.

## CSV Logging

One row per second, same schema as before: `elapsed_s, temp, flow_rate, in_tolerance, transient_start_time, test_end_time, transient_end_time`.

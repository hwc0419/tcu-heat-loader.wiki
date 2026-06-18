# 2kW Heat Load Sequence Test

Replaces the old fixed-step linearity/capacity test. The TCU's own 2kW heater can switch instantly between any two watt values via the W5/PLC (no ramping needed, confirmed by direct hardware test) — so rather than a fixed 0→2000W staircase, the operator defines an arbitrary sequence of loads, and each stage's settle time is checked against a growing reference dataset binned by watts.

This test uses the TCU's own water loop and heater throughout — it does not involve the AMAT0 tank at all. See [AMAT0 Stress Test](AMAT0-Stress-Test) for that test.

## Procedure

1. Operator enters a sequence of watt values, e.g. `1000,1234,2000,1000` (comma-separated, 1–`seq_test_max_stages` values, each 0–2000W) — or generates one randomly (see below).
2. TCU starts at K=0 (heater off). The app waits for an initial settle: temp continuously within tolerance for `seq_test_settle_duration_s` (default 300s), using the same shared settle-point logic as the AMAT0 test (`settle_detection.find_settle_point`).
3. For each value in the sequence, in order: the heater switches instantly to that load via `watts_to_k()` (see [K↔Watts Conversion](K-Watts-Conversion)) → wait for settle again → record `(commanded_watts, settle_duration_seconds)`.
4. After the last user-defined stage, an automatic trailing **0W stage** is always appended, with its own settle-wait — this is not optional and not shown in the sequence the operator types in.
5. Each completed stage's settle duration is evaluated against the dataset (see below) immediately after that stage finishes, against the dataset's state *before* this stage's data was added.

## K Confirmation and Stage Timing

Same round-trip as the rest of the app's PLC-driven heater control: the tab emits `sig_set_k(k)`, `main_window._cmd_set_k` calls `heater.set_k(k)` on a background thread (see Threading note below), and only once the PLC confirms does `main_window` emit `sig_k_confirmed(k)` back. The stage's settle-timing clock starts from that confirmation, not from when the command was sent — so any PLC retry period is excluded from the recorded settle duration, the same principle the old stepped test used for its steady-state window.

**Threading note:** `_cmd_set_k` runs the PLC call off the Qt GUI thread (`MainWindow._run_async`), since PLC retries can take up to ~110 seconds in the worst case and previously blocked the entire UI for that whole window — see the main_window threading fix. This does not change the sequence test's own logic at all, only fixes responsiveness while it's waiting.

## Dataset: Per-Watts-Bin Settle Time Statistics

Unlike the AMAT0 test (which compares whole time-series shapes), sequences vary in length and content from run to run, so there's no shared wall-clock axis to align different runs on. Instead, the dataset unit is a single `(commanded_watts, settle_duration_s)` record per stage, flattened across every stage of every run ever performed — including the very first stage and the automatic trailing 0W stage.

Records are grouped into fixed 10W-wide bins (`watts_to_bin()` — e.g. 1247W falls in the 1240–1250W bin) before computing mean/std settle duration per bin. A new stage's settle duration gets a z-score against its bin's stats as they stood before this stage was added; `|z| > seq_test_z_threshold` (default 2.576) fails that stage. With fewer than 2 prior samples in a bin, `evaluate_stage` returns `passed=None` rather than attempting a z-score test — same n<2 guard as the AMAT0 test, for the same reason (a single prior sample gives std=0, which would otherwise produce a near-infinite z-score and a false fail).

## Random Sequence Generator

Fills the sequence editor with a random length (uniform between `seq_test_random_len_min` and `seq_test_random_len_max`, default 10–100, hard-capped at `seq_test_max_stages`=100 regardless of the configured max) of random watt values (uniform between `seq_test_random_min_w` and `seq_test_random_max_w`, default 1000–2000W). All four ranges are configurable in Settings → Heat Load Test.

## Run History

Every sequence ever run (the literal watt values used, plus a timestamp) is saved to `seq_test_history` in settings and shown in a recallable list on the tab — separate from the statistical dataset above, purely a convenience for reloading a past sequence into the editor. **Ctrl+F** focuses the search box, which live-filters the list by substring match as you type; clearing the search restores the full list. Double-clicking an entry loads that sequence back into the editor.

## Persistence

One JSON file per stage under `sequence_test_data/`, named by `<run_id>_stage<N>` (run ID includes microsecond resolution to avoid same-second collisions). Bin statistics cached in `sequence_test_data/_bin_stats.json`, recomputed after every stage, excluded when loading "all stages" so it isn't misread as a stage record itself.

## CSV Logging

One row per second: `elapsed_s, stage_idx, commanded_watts, temp, in_tolerance, settle_time_since_stage`.

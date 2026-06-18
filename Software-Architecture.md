# Software Architecture

## Module Responsibilities

### Core Modules

**`tcu.py` — class `TCU`**

RS232 communication with the Haake ASM TCU. All commands from the Haake manual pages 24–25. Handles connection, send/receive, and parsing of all response formats. Setpoint is range-clamped (17–27°C) in software before sending.

Key methods: `connect()`, `get_inlet_temp()`, `get_flow_rate()`, `get_setpoint()`, `get_heating_pct()`, `get_status_bytes()`, `start()`, `stop()`, `set_setpoint()`, `fill()`.

**`heater.py` — class `Heater`**

Converts a target watts (or precomputed K constant) into a PLC DT100 write via `plc_comms.PlcComms`. The heater is controlled by the PLC over MEWTOCOL — there is no Modbus link to the heater itself. `watts_to_k()`/`k_to_watts()` are re-exported from `test_logic.py` (single source of truth, piecewise-linear interpolation over the 71-point W5 sweep table — see [K↔Watts Conversion](K-Watts-Conversion)).

Key methods: `connect()`, `set_watts(watts)`, `set_k(k)` (bypasses watts→K conversion, used by the 2kW sequence test which precomputes K per stage), `emergency_off()`.

**`settle_detection.py`**

Shared settle-point primitive used by both the AMAT0 Stress Test and the 2kW Sequence Test. `find_settle_point(temp_series, setpoint, tolerance, settle_s)` returns the first out-of-tolerance time, the most recent settle-point (continuously updated — a later wobble pushes it forward again, it isn't frozen at the first time it's reached), and the last out-of-tolerance time before that settle-point. `should_stop_for_settle(...)` is the generic stopping-condition check both tests build their own stopping rule on top of. See [AMAT0 Stress Test](AMAT0-Stress-Test) and [2kW Sequence Test](2kW-Sequence-Test) for how each test uses it.

**`stress_test_logic.py` / `sequence_test_logic.py`**

Dataset persistence, statistics, and z-score evaluation for the two current tests. Each maintains its own dataset directory (`reference_data/` and `sequence_test_data/` respectively) and its own `_*_stats.json` cache file, recomputed after every run/stage. Both require at least 2 prior samples before attempting a z-score test (returning `passed=None` otherwise) to avoid a near-zero-std epsilon denominator producing false fails on a near-empty dataset.

**`plc_comms.py` — class `PlcComms`**

MEWTOCOL-COM client for the Panasonic FP0-C14CRS over RS232 (level-shifted to TTL for the RPi UART). Handles BCC calculation (XOR of all characters from `%` inclusive), little-endian byte swap for DT register values, and retry logic (`PLC_MAX_RETRIES`, `PLC_RETRY_DELAY`) to compensate for marginal RS232 signal levels — see the MEWTOCOL Debugging wiki page for the signal integrity root cause.

Key methods: `connect()`, `disconnect()`, `is_connected()`, `set_k(k)` (writes DT100, returns `bool`), `read_dt(addr)` (returns int or `None`).

**`pzem004t.py` — class `PZEM004T`**

PZEM-004T v3.0 energy meter via GPIO UART (`/dev/ttyAMA0` on RPi). Reads voltage, current, and true active power in a single 5-register Modbus transaction. Registers use integer scaling (÷10, ÷1000) — NOT IEEE 754 floats. Handles phase-angle SCR load correctly.

Key method: `get_all()` — returns `(voltage, current, power)` tuple.

**`daq_thread.py` — class `DAQThread`, dataclass `Sample`**

The only thread that touches serial ports. Polls TCU and PZEM at a configurable interval (default 1Hz). Pushes `Sample` objects to:
- `ui_queue` (maxsize=1) — GUI always gets the latest, never lags behind
- `log_queue` (unbounded) — logger gets every sample, no drops
- `IPCWriter` — web server gets latest for phone dashboard

Poll interval is live-adjustable via `set_interval()` without restarting the thread.

**`logger_thread.py` — class `LoggerThread`**

Consumes `Sample` objects from `log_queue`, writes CSV rows. Completely decoupled from DAQ — slow SD card writes never block 1Hz sampling. Sessions opened with `start_session(serial, mode)`, closed with `end_session(result)`.

CSV columns: Timestamp, Elapsed (min), Setpoint (C), Inlet Temp TCU (C), Flow (L/min), Voltage (V), Current (A), Power (W), Heating (%), Cooling (%), Alarms, Mode, Status.

**`test_logic.py`**

Stateless logic functions — no Qt imports, no hardware references. Contains:
- `parse_alarms(b1, b2, b3)` — BS byte parsing per Haake manual page 33–34
- `decode_status(b1, b2, b3, ...)` / `is_abnormal(...)` — used by `daq_thread.py` to flag abnormal TCU conditions in every `Sample`
- `watts_to_k(watts)` / `k_to_watts(k)` — piecewise-linear interpolation over the 71-point W5 sweep table (`_K_TABLE`). See [K↔Watts Conversion](K-Watts-Conversion) for the full rationale and current users.

The old stepped-test-specific functions (`build_step_table`, `compute_step_avg`, `fit_and_extrapolate`, `check_pass_fail`) were removed when `gui/test_tab.py` was deleted — they had no other callers.

**`ipc.py`**

IPC abstraction factory. `IPCWriter()` and `IPCReader()` return the correct implementation for the current platform:
- Windows → `_JSONWriter` / `_JSONReader` — atomic write to `.tcu_ipc.json`
- Linux → `_SocketWriter` / `_SocketReader` — Unix domain socket `/tmp/tcu_ipc.sock`

Unix socket is used on RPi to avoid SD card wear from continuous JSON file writes.

**`settings_manager.py`**

Singleton `settings` object. Loads from `settings.json` on startup, saves on any change. Supports `register_callback(fn)` for hot reload — GUI components register callbacks and update live when settings change. All user-configurable parameters live here.

**`config.py`**

Hard constants that are never user-configurable (protocol constants, hardware limits). Also re-exports live settings values by name for use in imports that need constants at module load time. Platform detection (`WINDOWS`, `LINUX`) lives here.

**`translations.py`**

`tr(key)` function returns the string for the current language (EN or ZH). All UI strings are keyed. Language switching hot-reloads all tabs via `retranslate()`.

**`audit_logger.py`**

Logs all operator actions (TCU commands, setting changes, emergency stops) with timestamp, source (Desktop/Web), username, action, and value. Written to a separate audit CSV in `logs/`.

---

## GUI Modules

**`gui/main_window.py` — class `MainWindow`**

Top-level `QMainWindow`. Owns all hardware objects (`TCU`, `Heater`, `PZEM004T`), all threads (`DAQThread`, `LoggerThread`), and all tabs. The `_on_sample()` slot receives `Sample` objects from the DAQ thread (via Qt signal) and distributes to all tabs.

**Every TCU/heater/PLC command runs off the GUI thread** via `_run_async(work_fn, on_done)`: `work_fn` runs on a background thread, and `on_done(result)` is marshalled back onto the GUI thread via a `cmd_done` signal once it completes. This applies to `_cmd_set_k`, `_cmd_set_heater_watts`, `_cmd_start/_stop/_clear_alarm/_close_valve/_set_setpoint/_precond`, the e-stop handler, and the per-sample auto-off-on-abnormal check — previously these ran synchronously and could block the entire UI for up to ~110s during PLC retries (`PLC_MAX_RETRIES=100` × `PLC_TIMEOUT=1.0s`), which is exactly the cause of the "whole app sluggish, resolves when TCU is disconnected" symptom reported in practice (disconnected means the connection check fails instantly instead of retrying through full timeouts). `AFV`/fill already had its own dedicated background thread before this fix and was unaffected.

`_cmd_set_k` specifically: calls `heater.set_k(k)` on a background thread, and once it returns `True`, emits `seq_test_tab.sig_k_confirmed(k)` back on the GUI thread — this confirmation round-trip is what lets the 2kW sequence test start its per-stage settle timing only once the PLC has actually applied the new K value, not when the command was merely sent.

The e-stop handler and the per-sample auto-off-on-abnormal check both update GUI state and notify the test tabs **immediately**, before the hardware round-trip starts, rather than waiting for it — under the old synchronous model these notifications could themselves be delayed by the very call they were reacting to. The auto-off check also has an in-flight guard so a sustained abnormal condition (which re-fires every second via `_on_sample`) doesn't spawn an overlapping `emergency_off()` attempt while one is already running.

Emergency stop button always visible, bottom-right corner.

**`gui/monitor_tab.py`**

Live TCU readings and dual-axis graph (temperature left, power right). Toggle between temp+power view and flow rate view. Popup dialog and export button. TCU control buttons (Start, Stop, Fill, Precond, Clear Alarm, Close Valve, Set Setpoint). Command log panel showing raw RS232 traffic.

**`gui/sequence_test_tab.py`**

2kW heat load sequence test — see [2kW Sequence Test](2kW-Sequence-Test) for the full procedure. Replaces the old `gui/test_tab.py`. Includes the sequence editor, a random sequence generator, and a searchable run history (Ctrl+F).

**`gui/stress_test_tab.py`**

AMAT0 burst-and-decay stress test — see [AMAT0 Stress Test](AMAT0-Stress-Test) for the full procedure. Replaces the old `gui/response_test_tab.py` (which was non-functional — see git history if you need the old page, it's no longer linked from here).

**`gui/settings_tab.py`**

4 sub-tabs: Serial (TCU port, PZEM port, PLC port, baud rates — lives under Advanced, password-gated, since it was moved there from a now-removed standalone Serial tab), Post-repair test (pass conditions — temp/flow setpoint+tolerance, poll interval — **and** the two current tests' parameters: "Heat Load Test" group for the 2kW sequence test's settle/tail durations, z-threshold, and random-sequence ranges; "AMAT0 Stress Test" group for its tolerance, settle/tail durations, and z-threshold — all three groups live in this one tab), Heater (PLC port/baud only; this is a thin pass-through since the heater itself has no separate comms link, the PLC does the talking), Display (theme, language).

There used to be a separate "Response Test" sub-tab in Settings duplicating the stepped test parameters — it was merged into Post-repair test so all test configuration lives in one place. **This is unrelated to `gui/stress_test_tab.py`** (a separate top-level tab, not a settings sub-tab) — see [AMAT0 Stress Test](AMAT0-Stress-Test) for that feature.

**`gui/docs_tab.py`**

Built-in documentation — 6 sub-tabs: TCU specs, RS232 commands, BS status bytes, test procedure, PZEM wiring, alarm guide. Renders from static content — no network access needed.

**`gui/osk.py`**

On-screen keyboard for RPi touchscreen. `OskLineEdit` triggers a full keyboard on focus. `OskSpinBox` and `OskDoubleSpinBox` trigger a numpad. Intercepts touch events to prevent the keyboard appearing behind the input.

**`gui/graph_utils.py`**

Shared helpers: `make_graph_panel()` creates a labelled plot widget with header row. `export_graph()` saves the current graph as PNG or SVG to `reports/`.

**`gui/styles.py`**

Light and dark themes. `get_app_style(scale, theme)` returns the full Qt stylesheet. Dynamic font and widget size scaling based on screen resolution.

---

## Data Flow

```
TCU RS232 ──┐
PZEM Modbus ┼──► DAQThread._read() ──► Sample ──► ui_queue ──► MainWindow._on_sample()
PLC MEWTOCOL┘        (via plc_comms.read_dt for diagnostics)  └──► log_queue ──► LoggerThread
                                                               └──► IPCWriter ──► web_server.py ──► phone

seq_test_tab.sig_set_k(k) ──► MainWindow._cmd_set_k ──► [background thread]
                                                              heater.set_k(k) ──► plc_comms.set_k(k)
                                                                      │ (success)
                                                                      ▼
                                          MainWindow emits seq_test_tab.sig_k_confirmed(k)
                                          (marshalled back to GUI thread via cmd_done signal)
                                                                      │
                                                                      ▼
                              seq_test_tab._on_k_confirmed resets this stage's settle window
```

---

## Adding a New Setting

1. Add default to `settings_manager.py` defaults dict
2. Add constant reference in `config.py` if needed at import time
3. Add UI widget in appropriate `settings_tab.py` sub-tab
4. Call `settings.get('key')` at the point of use — never cache the value

---

## Adding a New RS232 Command

1. Add method to `tcu.py` following existing pattern (send, parse, return typed value or None)
2. Call from `daq_thread.py` `_read()` if it should be polled every sample
3. Add field to `Sample` dataclass in `daq_thread.py`
4. Add to `_sample_to_dict()` for IPC/web server
5. Add CSV column in `logger_thread.py` HEADERS and `_write()` row

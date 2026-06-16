# Software Architecture

## Module Responsibilities

### Core Modules

**`tcu.py` — class `TCU`**

RS232 communication with the Haake ASM TCU. All commands from the Haake manual pages 24–25. Handles connection, send/receive, and parsing of all response formats. Setpoint is range-clamped (17–27°C) in software before sending.

Key methods: `connect()`, `get_inlet_temp()`, `get_flow_rate()`, `get_setpoint()`, `get_heating_pct()`, `get_status_bytes()`, `start()`, `stop()`, `set_setpoint()`, `fill()`.

**`heater.py` — class `Heater`**

Converts a target watts (or precomputed K constant) into a PLC DT100 write via `plc_comms.PlcComms`. The heater is controlled by the PLC over MEWTOCOL — there is no Modbus link to the heater itself. `watts_to_k()`/`k_to_watts()` are re-exported from `test_logic.py` (single source of truth, piecewise-linear interpolation over the 71-point W5 sweep table).

Key methods: `connect()`, `set_watts(watts)`, `set_k(k)` (bypasses watts→K conversion, used by the stepped test which precomputes K per step), `emergency_off()`.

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
- `check_pass_fail(inlet_temp, flow_rate, b1, b2, b3, elapsed_min)` — checked every second during the stepped test. Returns `(passed, msg)` where `passed=None` means continue, `passed=False` means abort immediately. Three hard conditions, no grace period: inlet temp = setpoint±tolerance, flow = setpoint±tolerance, BS = `0x400400`.
- `watts_to_k(watts)` / `k_to_watts(k)` — piecewise-linear interpolation over the 71-point W5 sweep table (`_K_TABLE`). A 3-parameter empirical phase-angle model was evaluated and rejected — see W5 Sweep Table Accuracy page — because it has ~13% systematic bias in the K500–800 range used by low-watt test steps.
- `build_step_table()` — builds the stepped test's `(index, target_watts, k)` list from `stepped_start_watts`, `stepped_max_watts`, `stepped_step_size_w` settings. Fixed bound `MAX_STEPS=540`.
- `compute_step_avg(samples, setpoint)` — averages cooling % over a step's steady-state window, excluding samples where inlet temp deviates from setpoint by more than `STEPPED_TEST_SETPOINT_TOL`.
- `fit_and_extrapolate(results)` — linear fit of **net** cooling % (raw minus K=0 baseline) vs model watts, extrapolated to `STEPPED_TEST_TARGET_WATTS` (28,604W). Returns slope, intercept, R², RMSE, `baseline_pct`, `extrap_pct`, `passed`.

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

Top-level `QMainWindow`. Owns all hardware objects (`TCU`, `Heater`, `PZEM004T`), all threads (`DAQThread`, `LoggerThread`), and all tabs. The `_on_sample()` slot receives `Sample` objects from the DAQ thread (via Qt signal) and distributes to all tabs. Connects `test_tab.sig_set_k` to `_cmd_set_k`, which calls `heater.set_k(k)` and emits `test_tab.sig_k_confirmed(k)` back on success — this confirmation round-trip is what lets the stepped test start its steady-state timing window only once the PLC has actually applied the new K value, not when the command was merely sent. Emergency stop button always visible, bottom-right corner.

**`gui/monitor_tab.py`**

Live TCU readings and dual-axis graph (temperature left, power right). Toggle between temp+power view and flow rate view. Popup dialog and export button. TCU control buttons (Start, Stop, Fill, Precond, Clear Alarm, Close Valve, Set Setpoint). Command log panel showing raw RS232 traffic.

**`gui/test_tab.py`**

Stepped heat load linearity + capacity test. Each step holds a target K constant for `stepped_step_duration_s`; the steady-state averaging window for that step begins only after `sig_k_confirmed` fires (see `main_window.py` above), not from when the step started — this excludes any MEWTOCOL retry period from the average. A CSV row is written every second regardless of confirmation state (columns: timestamp, step, target_watts, k_constant, inlet_temp, flow_rate, cooling_pct, step_elapsed_s, k_pending), so the retry period is visible in the log even though it's excluded from the average. Net cooling (raw minus the K=0 baseline step) is what's plotted and fitted. Safety check (`check_pass_fail`) runs every second; any violation ends the test immediately with K set to 0.

**`gui/settings_tab.py`**

4 sub-tabs: Serial (TCU port, PZEM port, PLC port, baud rates), Post-repair test (pass conditions — temp/flow setpoint+tolerance, poll interval — **and** stepped test parameters — start/stop watts, step size, time per step, RMSE threshold — both groups live in this one tab), Heater (PLC port/baud only; this is a thin pass-through since the heater itself has no separate comms link, the PLC does the talking), Display (theme, language).

There used to be a separate "Response Test" sub-tab in Settings duplicating the stepped test parameters — it was merged into Post-repair test so all test configuration lives in one place. **This is unrelated to `gui/response_test_tab.py`** (a separate top-level tab, not a settings sub-tab) — see [Step Response Test](Step‐Response‐Test) for that feature, which is currently non-functional and needs settings UI work before it can be used.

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

test_tab.sig_set_k(k) ──► MainWindow._cmd_set_k ──► heater.set_k(k) ──► plc_comms.set_k(k)
                                                            │ (success)
                                                            ▼
                                          MainWindow emits test_tab.sig_k_confirmed(k)
                                                            │
                                                            ▼
                                  test_tab._on_k_confirmed resets steady-state window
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

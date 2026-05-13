# Software Architecture

## Module Responsibilities

### Core Modules

**`tcu.py` — class `TCU`**

RS232 communication with the Haake ASM TCU. All commands from the Haake manual pages 24–25. Handles connection, send/receive, and parsing of all response formats. Setpoint is range-clamped (17–27°C) in software before sending.

Key methods: `connect()`, `get_inlet_temp()`, `get_flow_rate()`, `get_setpoint()`, `get_heating_pct()`, `get_status_bytes()`, `start()`, `stop()`, `set_setpoint()`, `fill()`.

**`heater.py` — class `Heater`**

Modbus RTU interface to the thyristor heater controller. Uses `minimalmodbus` with a threading lock for safe concurrent access. All register addresses are configurable via `settings_manager` (pending vendor confirmation of register map). Retries up to 3 times on Modbus failure.

Key methods: `connect()`, `set_watts()`, `read_actual_watts()`, `emergency_off()`.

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
- `check_pass_fail(inlet_temp, flow, alarms, elapsed_min, low_flow_count)` — returns `(passed, msg, new_count)`. Flow fail has 5-sample grace period (`FLOW_FAIL_GRACE_SAMPLES = 5`).
- `decode_status(...)` — human-readable BS decode for command log
- `is_abnormal(...)` — True if TCU state requires heater auto-off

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

Top-level `QMainWindow`. Owns all hardware objects (`TCU`, `Heater`, `PZEM004T`), all threads (`DAQThread`, `LoggerThread`), and all tabs. The `_on_sample()` slot receives `Sample` objects from the DAQ thread (via Qt signal) and distributes to all tabs. Manages test state (`_test_active`, `_test_start_t`, `_low_flow_count`). Emergency stop button always visible, bottom-right corner.

**`gui/monitor_tab.py`**

Live TCU readings and dual-axis graph (temperature left, power right). Toggle between temp+power view and flow rate view. Popup dialog and export button. TCU control buttons (Start, Stop, Fill, Precond, Clear Alarm, Close Valve, Set Setpoint). Command log panel showing raw RS232 traffic.

**`gui/test_tab.py`**

180-min heat load pass/fail test. Graph gated on test active — no pre-test data leaks into the plot. All deques and curves cleared on test start. Dual-axis graph + flow rate toggle + popup + export. Two-column readings layout with heating/cooling %. Pass/fail driven by `check_pass_fail()` in `test_logic.py`.

**`gui/heater_tab.py`**

Heater control via Modbus setpoint slider (0–100%). Live 3-line graph (setpoint, actual, temperature). Modbus transaction log. Auto-off when TCU is abnormal.

**`gui/response_test_tab.py`**

Step response test. Configurable stages from start watts to end watts in fixed step sizes with dwell time per stage. Settling time detection using configurable window, tolerance, and sigma threshold. CSV and SVG export.

**`gui/settings_tab.py`**

5 sub-tabs: Serial (TCU port, PZEM port, heater port, baud rates), Post-repair test (duration, setpoint, tolerance, flow threshold), Heater (Modbus params, register addresses), Response test (step params, settling detection params), Display (theme, language, poll interval).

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
Heater MB ──┘                                  └──► log_queue ──► LoggerThread
                                               └──► IPCWriter ──► web_server.py ──► phone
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

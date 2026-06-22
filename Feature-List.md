# Feature List

What's actually built and working in TCU++ today, and what's still planned or outstanding. Mirrors the in-app Documentation → FEATURE LIST and About This App sub-tabs, reorganised here into "done" vs "not done yet."

## Already Implemented

### Monitor
- Live readings (inlet temperature, flow rate, setpoint), updated every second
- Rolling temp/flow graph, updated every second, with a toggle between the two signals
- Direct TCU command access: START, STOP, PRECOND, FILL, Clear Alarm, Close Valve, Set Setpoint
- Command log (every RS232 command + reply) — tap to pop out, Export to `.txt`
- Alarm history — tap to pop out, Export to `.txt`

### AMAT0 Test (Main + Reference sub-tabs)
- Gated Start — locked until the reference dataset has enough runs to score against meaningfully (`stress_test_min_seed_runs`, default 30)
- TCU serial number entry, tied to each test result
- Fixed-duration logging (`stress_test_duration_s`, operator-configurable)
- Dual-axis live graph (temperature + flow rate)
- Transient start/end markers, drawn on every run
- Four-condition pass/fail: time-matching, temp-shape matching, flow-shape matching, endurance — all range-based against the pass-only reference dataset
- Fully automatic filing into pass/fail — no manual confirmation step
- Run history dropdown (last 100 runs)
- 5-point statistical summary of the reference dataset
- Reference sub-tab: simplified always-passes test flow for building the dataset, dataset table with delete, CSV import, and graph view of any selected run

### 2kW Pulse Test
- User-defined load sequence editor
- Random sequence generator (ranges configurable in Settings)
- Per-stage settle-time scoring, binned by watts
- Automatic trailing 0W stage
- Searchable run history (Ctrl+F)

### Heater
- Manual watts entry, outside any formal test
- Live setpoint/actual power readout
- Modbus response log

### Settings
- Serial port configuration (TCU/PZEM/PLC ports and baud rates), under password-gated Advanced
- Post-repair test parameters for both the AMAT0 and 2kW Pulse tests
- Theme (light/dark) and language (English/Chinese)
- Post-repair test and Advanced sub-tabs scroll instead of clipping on shorter screens

### Documentation
- About This App — per-tab one-liner, feature list, and use cases, nested by top-level tab
- System Overview — architecture diagram and outstanding project items
- TCU specs, RS232 command reference, BS status byte reference, test procedure
- TCU Haake Manual — in-app page-by-page viewer over the scanned manual
- Wiring — every RPi connection (TCU/FTDI DT5011, PLC/MAX3232, RTC, Touchscreen, PZEM, cp2102 status)
- PLC — model, MEWTOCOL interface, FP0-A21 I/O expansion specs
- Alarm guide

## To Do

- **PZEM-004T power meter** — non-functional (CT resistor overheated), needs a replacement power meter installed.
- **SD card approval** — pending sign-off from Ronald.
- **TCU↔PLC serial link reliability** — high failure rate; the MEWTOCOL signal integrity issue is diagnosed (see [MEWTOCOL Debugging](MEWTOCOL‐Debugging)) but the planned fix (a self-powered USB-RS232 adapter in place of the current setup) hasn't been installed yet.
- **15.6" touchscreen mounting** — still needs to be physically mounted on the control panel.
- **Inline PT100 temperature sensor** — still needs to be installed near the TCU inlet pipe.

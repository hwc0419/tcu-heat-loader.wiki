# Audit Logger - Keylogger

The audit logger (`audit_logger.py`) records every safety-critical button press and control command issued in the TCU++ app — from both the desktop touchscreen and the web dashboard. The log is the authoritative record of who did what and when during a test session.

---

## What it records

Every entry in the log has five fields:

| Field | Description |
|---|---|
| `timestamp` | Date and time of the action, to the second (`YYYY-MM-DD HH:MM:SS`) |
| `source` | `Desktop` for touchscreen actions, `Web:<username>` for web dashboard actions |
| `user` | `desktop` for touchscreen, or the web login username |
| `action` | Human-readable name of the action (see table below) |
| `value` | Associated value, where applicable (e.g. `22.00°C`, `1400W`) |

### Actions currently logged

| Action | Value | Triggered by |
|---|---|---|
| `EMERGENCY STOP` | *(empty)* | E-stop button (desktop or web) |
| `TCU START` | *(empty)* | TCU Start command |
| `TCU STOP` | *(empty)* | TCU Stop command |
| `TCU CLEAR ALARM` | *(empty)* | Clear Alarm button |
| `TCU CLOSE VALVE` | *(empty)* | Close Valve button |
| `TCU SET SETPOINT` | e.g. `22.00°C` | Temperature setpoint change |
| `TCU PRECOND` | *(empty)* | Precondition command |
| `TCU FILL` | *(empty)* | Fill command |
| `HEATER SETPOINT` | e.g. `1400W` | Heater wattage change |
| `SETTING CHANGED: <key>` | new value | Any change in the Settings tab |

---

## Where the logs are stored

The app runs from `/home/hwc0419/projects/tcu-heat-loader/tcu_app/` (set by the systemd service file). The audit logs are written to a hidden subfolder inside that directory:

```
/home/hwc0419/projects/tcu-heat-loader/tcu_app/.keylogger/audit_YYYYMMDD.csv
```

One file per calendar day. The folder is hidden at the OS level (leading `.`) and is gitignored — it never appears in the repository.

### Viewing logs on the RPi

```bash
# List all daily log files
ls /home/hwc0419/projects/tcu-heat-loader/tcu_app/.keylogger/

# Read today's log
cat /home/hwc0419/projects/tcu-heat-loader/tcu_app/.keylogger/audit_$(date +%Y%m%d).csv

# Or from within the tcu_app directory
cd /home/hwc0419/projects/tcu-heat-loader/tcu_app
ls .keylogger/
cat .keylogger/audit_20260622.csv
```

---

## Storage limits and circular buffer

Each daily log file is capped at **1 MB**. When a new entry would push the file over 1 MB, the oldest row is deleted to make room. This means:

- Logs are self-managing — they never fill the SD card.
- Very high-volume sessions (many commands per minute) will lose the oldest entries first.
- At normal workshop usage rates (a few dozen commands per test session), a day's log fits well within the 1 MB cap without any entries being dropped.

---

## Use cases

### Post-incident review

If a test produces an unexpected result — a sudden stop, an alarm, a setpoint that was wrong — the audit log shows exactly what commands were issued, in what order, and from which source (touchscreen or web), with second-level timestamps. This is faster than asking the technician to reconstruct the sequence from memory.

### Remote accountability

When the web dashboard is used to issue commands (see [TCU++ Website](TCU++-Website)), actions are logged under the web user's login name, not as `desktop`. This means a supervisor can audit which technician issued which command during a remote session, even if they were not physically present.

### Tracking heater setpoint changes

The heater setpoint is the most frequently adjusted value during commissioning and calibration. Every change is logged with the new wattage value, so it is possible to reconstruct the full sequence of power steps applied to the heater during a session without relying on the CSV sensor log alone.

### Settings changes

Any change made in the Settings tab is logged with the setting key and its new value. This is useful for tracking configuration drift — for example, if the temperature tolerance was changed between sessions, the audit log will show when and to what value.

---

## Privacy and transparency

The audit logger records operator actions only — it does not record keystrokes, mouse movements, or any data beyond the specific actions listed above. The `.keylogger` folder name is an internal technical label that reflects the function (logging key control presses); it does not imply general keystroke capture.

Users of the desktop app are not shown a notification that logging is active. Web users are implicitly informed by the login requirement — authenticated sessions are traceable by design.

---

## Reading a log file

```
timestamp,source,user,action,value
2026-06-22 09:14:03,Desktop,desktop,TCU START,
2026-06-22 09:14:45,Desktop,desktop,TCU SET SETPOINT,22.00°C
2026-06-22 09:31:12,Web:john,john,HEATER SETPOINT,1400W
2026-06-22 09:31:58,Web:john,john,TCU STOP,
2026-06-22 09:32:04,Desktop,desktop,EMERGENCY STOP,
```

Reading left to right: at 09:14 the desktop operator started the TCU and set the setpoint to 22°C. At 09:31, web user `john` raised the heater to 1400W and then stopped the TCU remotely. At 09:32, someone at the touchscreen hit Emergency Stop.


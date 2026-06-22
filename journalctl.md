# journalctl

`journalctl` is the log viewer for **systemd**, the Linux service manager running on the RPi. Both TCU++ services (`tcu-app` and `tcu-web`) route all their output directly into the system journal, making `journalctl` the single place to look when diagnosing crashes, connection failures, or unexpected behaviour.

---

## Why journalctl instead of log files

Neither `tcu-app` nor `tcu-web` writes its own log file. Both service files contain:

```ini
StandardOutput=journal
StandardError=journal
```

This means every `print()` statement — from hardware connection events, PLC MEWTOCOL commands, TCU RS232 errors, PZEM readings, IPC events, and web server lock activity — is captured by systemd and stored in the journal automatically. There is nothing to configure and no log files to rotate manually.

---

## Setup — enabling persistent logs

By default on Raspberry Pi OS, the journal is stored in memory only and lost on reboot. To make it persist across reboots:

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
```

Verify persistence is enabled:

```bash
journalctl --disk-usage
# Should show a non-zero size stored on disk
```

Logs are now kept across reboots under `/var/log/journal/`.

---

## Essential commands

### Follow live output (most common use)

```bash
# Live output from both services simultaneously
journalctl -u tcu-app -u tcu-web -f

# Live output from desktop app only
journalctl -u tcu-app -f

# Live output from web server only
journalctl -u tcu-web -f
```

The `-f` flag follows in real time — equivalent to `tail -f`. Press `Ctrl+C` to stop.

### View recent logs

```bash
# Last 100 lines from both services
journalctl -u tcu-app -u tcu-web -n 100

# Last 50 lines from desktop app
journalctl -u tcu-app -n 50

# Since the last boot
journalctl -u tcu-app -b

# Since a specific time
journalctl -u tcu-app --since "2026-06-22 09:00:00"
journalctl -u tcu-app --since "1 hour ago"
```

### Check service status and last few lines

```bash
systemctl status tcu-app
systemctl status tcu-web
```

This shows whether the service is running, its PID, and the last few log lines — useful for a quick health check without opening the full journal.

### Filter by priority (errors only)

```bash
# Show only errors and critical messages
journalctl -u tcu-app -p err

# Show warnings and above
journalctl -u tcu-app -p warning
```

---

## What each service logs

### tcu-app (desktop application)

| Source | Example log line |
|---|---|
| TCU RS232 connection | `TCU: connected on /dev/ttyUSB0 at 2400 baud` |
| TCU RS232 failure | `TCU: connection failed — [Errno 2] No such file or directory` |
| TCU RS232 error | `TCU: RS232 error on 'S': timed out` |
| PLC MEWTOCOL command | `PLC: write cmd: b'%01#WD DT100 0FA0\r'` |
| PLC MEWTOCOL response | `PLC: set_k succeeded after 1 retries` |
| PLC retry / failure | `PLC: set_k attempt 2 bad response: ...` |
| PLC not connected | `PLC: plc_port not configured` |
| Heater validation | `Heater.set_watts: 2500W out of range [0, 2000]` |
| PZEM connection | `PZEM-004T connected on /dev/ttyAMA0 (slave 0x01) at 9600 baud` |
| PZEM failure | `PZEM-004T connection failed: ...` |
| IPC error | `IPC write error: [Errno 32] Broken pipe` |
| Settings error | `Settings: could not load settings.json: ...` |
| Graph export | `Graph exported: /home/hwc0419/amat0_test_20260622_091403.png` |
| Audit logger error | `AuditLogger: write error — ...` |

### tcu-web (Flask web server)

| Source | Example log line |
|---|---|
| Server startup | `TCU++ Web Server` / `Access: http://tcuplusplus.local:5000` |
| Operator lock timeout | `Lock: john timed out — releasing` |
| Lock promotion | `Lock: promoted alice from queue` |
| TCU command via web | *(logged by Flask request handling)* |
| Push notification error | `Push error: ...` |
| VAPID keys missing | `VAPID keys not found — run generate_vapid.py first` |
| Command write error | `Command write error: ...` |
| Alarm watcher error | `AlarmWatcher error: ...` |

---

## Does journalctl log PLC commands?

**Yes.** Every MEWTOCOL transaction goes through `plc_comms.py`, which prints each command sent, each response received, every retry attempt, and every failure. Since `tcu-app` routes stdout to the journal, the full PLC communication trace appears in:

```bash
journalctl -u tcu-app -f | grep PLC
```

Example output during a heater setpoint change:

```
Jun 22 09:31:12 tcuplusplus python3[1234]: PLC: write cmd: b'%01#WD DT100 0FA0\r'
Jun 22 09:31:12 tcuplusplus python3[1234]: PLC: set_k succeeded after 0 retries
```

And if the PLC is unreachable:

```
Jun 22 09:31:12 tcuplusplus python3[1234]: PLC: plc_port not configured
```

Or if a write fails and retries:

```
Jun 22 09:31:12 tcuplusplus python3[1234]: PLC: set_k attempt 1 bad response: b''
Jun 22 09:31:13 tcuplusplus python3[1234]: PLC: set_k attempt 2 bad response: b''
Jun 22 09:31:14 tcuplusplus python3[1234]: PLC: set_k exceeded PLC_MAX_RETRIES = 3
```

---

## Useful grep filters

```bash
# All PLC MEWTOCOL activity
journalctl -u tcu-app | grep PLC

# All TCU RS232 activity
journalctl -u tcu-app | grep TCU

# PZEM energy meter events
journalctl -u tcu-app | grep PZEM

# Crashes and Python tracebacks
journalctl -u tcu-app | grep -A 10 "Traceback"

# Service restarts (Restart=always means crashes auto-restart)
journalctl -u tcu-app | grep "Started\|Stopped\|Restarting"

# Web operator lock events
journalctl -u tcu-web | grep Lock
```

---

## Managing log size

The journal self-manages by default. To set an explicit size cap:

```bash
# Edit /etc/systemd/journald.conf
sudo nano /etc/systemd/journald.conf

# Add or update:
SystemMaxUse=200M

# Apply
sudo systemctl restart systemd-journald
```

To manually vacuum old logs:

```bash
# Keep only the last 7 days
journalctl --vacuum-time=7d

# Keep only up to 100MB
journalctl --vacuum-size=100M
```

---

## Restarting services manually

If a service crashes and does not auto-recover, or you need to apply a code change:

```bash
# Restart desktop app
sudo systemctl restart tcu-app

# Restart web server
sudo systemctl restart tcu-web

# Restart both
sudo systemctl restart tcu-app tcu-web

# Stop a service (it will not auto-restart once stopped manually)
sudo systemctl stop tcu-app

# Re-enable auto-start after a manual stop
sudo systemctl start tcu-app
```

After restarting, confirm it came up cleanly:

```bash
journalctl -u tcu-app -n 20
```

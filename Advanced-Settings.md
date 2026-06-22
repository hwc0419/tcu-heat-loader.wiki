# Advanced Settings

The **Advanced** subtab is the last tab inside Settings. It is password-protected and contains settings that affect hardware configuration and safety limits — things that should not be changed accidentally during a test session.

The tab locks itself every time you navigate away from it, so the password must be re-entered each visit.

---

## Default password

```
admin123
```

This is the factory default stored in `settings.json` as a SHA-256 hash. **Change it immediately after first use** using the Change Admin Password section inside the tab (minimum 6 characters).

The password hash is stored locally at:

```
/home/hwc0419/projects/tcu-heat-loader/tcu_app/settings.json
```

If the password is lost, it can be reset by editing `settings.json` directly and replacing the `access_password_hash` value with the SHA-256 hash of a new password:

```bash
python3 -c "import hashlib; print(hashlib.sha256('yournewpassword'.encode()).hexdigest())"
# Copy the output and paste it as the value of access_password_hash in settings.json
```

---

## What the Advanced tab controls

### RPi4 Inactivity Timeout

How long (in minutes) the RPi touchscreen is allowed to be idle before the screen dims or locks. Range: 1–60 minutes.

### Serial Ports

Port and baud rate for the two hardware devices:

| Setting | Default | Notes |
|---|---|---|
| TCU port | `/dev/ttu` | RS232 via FTDI DT5011 adapter |
| TCU baud | `2400` | Haake ASM fixed — do not change |
| PZEM port | `/dev/ttyAMA0` | GPIO UART — requires `dtoverlay=disable-bt` |
| PZEM baud | `9600` | PZEM-004T v3.0 default |

A restart of the app is required for port changes to take effect (shown as a note inside the tab).

### Heater Soft Limit

The maximum wattage the heater control slider is allowed to reach without re-entering the admin password. Default: **2000 W** (W5 saturation point). This prevents accidental over-driving of the heater during normal operation — a technician adjusting the setpoint cannot exceed this limit without knowing the admin password.

### Change Admin Password

Enter a new password (minimum 6 characters) and confirm it. The new hash is saved immediately to `settings.json`. The tab does not need to be restarted.

### Web User Management

Add and remove web dashboard users directly from the touchscreen without editing `users.json` by hand. Each user needs:

- A username (work ID recommended)
- A password
- A role: `Technician` (full control) or `Supervisor` (read-only)

Users added here appear immediately in the web dashboard login. Deleted users are removed from `users.json` and lose access on their next login attempt.

---

## Security notes

- The tab re-locks on every navigation away — there is no persistent "stay unlocked" mode.
- The password is hashed with SHA-256 before storage; the plaintext is never written to disk.
- All changes made inside the Advanced tab (serial ports, soft limit, inactivity timeout) are logged by the audit logger under `SETTING CHANGED: <key>` — see [Audit Logger / Keylogger](Audit-Logger-‐-Keylogger).

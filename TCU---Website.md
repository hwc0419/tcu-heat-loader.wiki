# TCU++ Website

<img width="1920" height="1080" alt="20260622_14h37m47s_grim" src="https://github.com/user-attachments/assets/7c7868a2-e957-40d5-9969-6e3d1928fe6c" />

The TCU++ web dashboard is a browser-based interface that mirrors the desktop app's monitoring and control capabilities over the workshop WiFi network. It runs as a Flask server (`web_server.py`) on the Raspberry Pi alongside the main desktop app, and is accessible from any phone, tablet, or laptop on the same network — no installation required.

---

## What it is

The web dashboard is a **Progressive Web App (PWA)**. On Android and iOS you can add it to your home screen and it behaves like a native app — full screen, no browser chrome, push notifications supported.

Access it at:

```
http://tcuplusplus.local:5000
```

This works from any device on the workshop WiFi. No VPN, no port forwarding — it only works while physically on the same network segment as the RPi.

---

## Use cases

### Monitor a running test without being at the machine

The most common use. Once a heat load test is started from the touchscreen, a technician can walk away and monitor temperature, flow rate, elapsed time, and pass/fail status from their phone anywhere in the workshop (or the break room, or the office next door).

A push notification is sent when the test ends — pass or fail — so there is no need to keep the browser tab open or periodically check back.

### Supervisor oversight

Supervisors have a read-only `supervisor` role. They can see everything — live readings, test status, audit log — without being able to accidentally press Start, Stop, or Emergency Stop. This is useful for a supervisor checking in on a test being run by a technician, from their own device, without needing to be physically present.

### Remote control by a trusted technician

The `technician` role has full control: Start/Stop test, Emergency Stop, TCU commands (Start/Stop/Clear Alarm/Close Valve/Set Setpoint/Precondition/Fill), and heater setpoint. Only one web technician can hold the operator lock at a time. The lock releases automatically after 5 minutes of inactivity, so a technician who walks away does not permanently block others.

The physical touchscreen always overrides web operators — pressing any control on the desktop app immediately takes precedence regardless of who holds the web lock.

### Parallel monitoring during AMAT0 tests

During an AMAT0 test run (which requires physically connecting the tank to the TCU's water circuit and then walking away), the technician can watch the temperature-decay curve from outside the workshop, reducing the number of times they need to re-enter the area.

---

## Roles and access control

| Role | Can do |
|---|---|
| `technician` | Full control — all TCU commands, heater setpoint, Start/Stop, Emergency Stop |
| `supervisor` | Read-only — live readings, test status, audit log |

Users are stored in `tcu_app/users.json` (SHA-256 hashed passwords, gitignored). To add a user:

```python
import hashlib, json

with open('tcu_app/users.json') as f:
    users = json.load(f)

users['newuser'] = {
    'password': hashlib.sha256('password'.encode()).hexdigest(),
    'role': 'technician',   # or 'supervisor'
    'name': 'New User'
}

with open('tcu_app/users.json', 'w') as f:
    json.dump(users, f, indent=2)
```

---

## Operator lock

To prevent two web users from issuing conflicting commands simultaneously, only one `technician` web session holds the operator lock at any time. The lock is:

- **Claimed** when a technician logs in and the lock is free.
- **Released** after 5 minutes of inactivity from the lock holder.
- **Released** immediately when the lock holder clicks Release Control.
- **Always overridden** by the physical touchscreen — desktop app actions take effect regardless of who holds the web lock.

Other technicians who log in while the lock is held can see who holds it, and are queued in FIFO order for when it becomes free.

---

## First-time setup

```bash
# Generate VAPID keys for push notifications (run once only)
python3 generate_vapid.py

# Set up mDNS so the hostname resolves on the network
sudo apt install avahi-daemon
sudo hostnamectl set-hostname tcuplusplus
sudo reboot
```

To run the web server:

```bash
# In a second terminal alongside the desktop app
python3 web_server.py
```

Or let systemd manage it:

```bash
sudo cp tcu-web.service /etc/systemd/system/
sudo systemctl enable tcu-web
sudo systemctl start tcu-web
```

The service has `Restart=always` — it will restart automatically after a crash.

---

## What the web dashboard does NOT do

- It does not work outside the workshop WiFi (no internet routing).
- It does not replace the touchscreen for safety-critical situations — Emergency Stop on the web still sends a command over the network, which is slower and less reliable than pressing the hardware E-stop or the touchscreen button.
- It does not log in as a shared account — each user has their own credentials so the audit trail (see [Audit Logger / Keylogger](Audit-Logger-‐-Keylogger)) accurately records who did what.

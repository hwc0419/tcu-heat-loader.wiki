# Web Dashboard Setup

Browser-based PWA for monitoring and controlling the TCU++ heat load jig. Accessible from any phone or laptop on the same workshop WiFi — no app installation needed.

## Access URL

```
http://tcuplusplus.local:5000
```

---

## First-time Setup (run once on RPi)

### 1. Install dependencies

```bash
cd tcu_app
pip3 install flask pywebpush cryptography --break-system-packages
```

### 2. Generate VAPID keys (required for push notifications)

```bash
python3 generate_vapid.py
```

This creates `vapid_keys.json` in `tcu_app/`. Keep this file secure — do not commit to git (already gitignored).

### 3. Set up mDNS hostname

Required for `tcuplusplus.local` to resolve on the workshop network.

```bash
sudo apt install avahi-daemon
sudo hostnamectl set-hostname tcuplusplus
sudo reboot
```

### 4. Grant notification permission on operator phones

When an operator first visits the dashboard, the browser will ask for notification permission. They must tap **Allow** to receive alarm push notifications.

---

## Starting the Web Server

The web server runs as a **separate process** from the PyQt5 desktop app. Both must be running for the web dashboard to show live data.

**Terminal 1 — PyQt5 desktop app:**
```bash
cd tcu_app
python3 main.py
```

**Terminal 2 — Web server:**
```bash
cd tcu_app
python3 web_server.py
```

The web server reads live data from the desktop app via IPC — Unix domain socket on RPi (`/tmp/tcu_ipc.sock`), JSON file on Windows (`.tcu_ipc.json`).

### Auto-start on Boot

Both services are configured as systemd units with `Restart=always`:

```bash
sudo systemctl enable tcu-app tcu-web
sudo systemctl start  tcu-app tcu-web
```

Check status:
```bash
sudo systemctl status tcu-app
sudo systemctl status tcu-web
```

---

## Managing Users

Users are stored in `tcu_app/users.json` (SHA-256 hashed passwords, gitignored).

To add or update a user:

```python
import hashlib, json

with open('tcu_app/users.json') as f:
    users = json.load(f)

users['newuser'] = {
    'password': hashlib.sha256('yourpassword'.encode()).hexdigest(),
    'role': 'technician',   # or 'supervisor'
    'name': 'New User'
}

with open('tcu_app/users.json', 'w') as f:
    json.dump(users, f, indent=2)
```

**Roles:**
- `technician` — full control (monitor, TCU commands, start/stop test)
- `supervisor` — view only (no commands)

**Default credentials (change before deploying):**

| Username | Password | Role |
|----------|----------|------|
| howard | changeme123 | technician |
| supervisor | supervisor123 | supervisor |

---

## Operator Lock System

- Only **one technician** can control the TCU at a time
- The **physical RPi touchscreen always has priority** over web operators
- Lock automatically releases after **5 minutes of inactivity**
- Waiting operators are queued **FIFO by login time**
- When control transfers, the new operator receives a **push notification** and green toast on screen

---

## Add to Home Screen (PWA)

Operators can install TCU++ as a home screen app:

- **Android (Chrome):** Menu → Add to Home Screen
- **iOS (Safari):** Share → Add to Home Screen

Opens in full-screen mode like a native app.

---

## File Reference

```
tcu_app/
├── web_server.py       Flask backend — serves API and static files
├── ipc.py              IPC abstraction (Unix socket / JSON file)
├── users.json          User credentials (gitignored)
├── vapid_keys.json     Push notification keys (gitignored — generate once)
├── generate_vapid.py   Run once to create vapid_keys.json
└── .tcu_cmd.json       Command queue (runtime, gitignored)

web/
├── index.html          Login page
├── dashboard.html      Main dashboard (monitor + test tabs)
├── app.js              Frontend logic — polling, lock, charts, toasts
├── style.css           Styling
├── manifest.json       PWA manifest
└── sw.js               Service worker (push notifications, offline cache)
```

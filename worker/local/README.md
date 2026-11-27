# Graph Call on this PC (office link, no cloud)

Runs the same app as the Cloudflare Worker, but entirely on this computer:

- **Public link (phones on mobile data):** https://desktop-bu8f10s.tail339620.ts.net
- **Office Wi-Fi:** http://<office-Wi-Fi-IP>:4200 (auto-detected; check `/api/status`)
- **By hostname:** http://DESKTOP-BU8F10S:4200
- **On this PC:** http://127.0.0.1:4200

HRMS click-to-call QRs are generated with the **public link**, so they open on any network —
office Wi-Fi or mobile data. No Cloudflare and no app on the phone.

Nothing to install on this PC beyond the Node.js that is already there and Node's built-in SQLite.

## What runs

| Piece | What it does |
|---|---|
| `server.mjs` | Serves the app and runs the real Worker code (`../src/index.js`) on Node |
| `data/call-app.sqlite` | The database (users, contacts, every call attempt) |
| `run.ps1` | Keeps Node running; if it crashes it starts again after 10 seconds |
| `watchdog.ps1` | Checks `/healthz` every 20 s; after 3 failures it restarts the service |
| `install.ps1` | Puts hidden launchers in the Startup folder so both start at logon |
| `logs/` | `call-app.log`, `call-app-error.log`, `watchdog.log` |

Startup folder launchers:

| Launcher | Purpose |
|---|---|
| `Graph Call.vbs` | Starts the office server (port 4200) |
| `Graph Call Watchdog.vbs` | Restarts the server if it dies |
| `Graph Call Funnel.vbs` | Re-applies Tailscale Funnel so mobile-data QRs keep working |
| `HRMS.vbs` | Starts the HRMS portal (port 3001) |

## Install / start

```powershell
powershell -ExecutionPolicy Bypass -File worker\local\install.ps1
```

It starts the service immediately and again at every Windows logon.

## Stop / remove

```powershell
powershell -ExecutionPolicy Bypass -File worker\local\install.ps1 -Uninstall
```

Temporary stop: `powershell -File worker\local\watchdog.ps1 stop` (the watchdog keeps running but
the stop flag ends `run.ps1`; remove `worker\local\call-app.stop` and start again to resume).

## Mobile data access - ACTIVE SETUP (Tailscale Funnel)

Phone does **not** need Tailscale installed. Funnel publishes the office server at a stable
public HTTPS URL with no warning/interstitial page, so scanning a QR just opens the call page.

Current state:

- Funnel enabled in the Tailscale admin console for this PC (one-time toggle).
- Proxy: `https://desktop-bu8f10s.tail339620.ts.net` → `http://127.0.0.1:4200`.
- `worker/local/public-base-url.txt` contains that URL (one line). The server reads it
  **on every request**, so changes take effect without a restart. Env var `PUBLIC_BASE_URL`
  also works and takes precedence.
- `Graph Call Funnel.vbs` re-applies `tailscale funnel --bg 4200` at each logon; the Tailscale
  Windows service is Automatic, so it also survives reboots.

Commands:

```powershell
# status
& "C:\Program Files\Tailscale\tailscale.exe" funnel status

# start (or re-apply after a reboot)
& "C:\Program Files\Tailscale\tailscale.exe" funnel --bg 4200

# stop public access (keep office Wi-Fi only)
& "C:\Program Files\Tailscale\tailscale.exe" funnel --https=443 off
```

### Reverting to office Wi-Fi only

1. Empty or delete `worker/local/public-base-url.txt` — the app immediately goes back to
   auto-detecting the current office LAN IP.
2. Disable Funnel with the command above (and delete `Graph Call Funnel.vbs` from Startup if
   you do not want it re-applied at logon).

Phones must then be on office Wi-Fi to scan.

### Why not ngrok

Free ngrok shows a "Visit Site" warning page before the target. QR scanners open that warning
instead of the call page, so it is not usable for this flow without a paid plan with a reserved
domain. Tailscale Funnel has no interstitial and is already working.

## Check it is alive

```powershell
Invoke-RestMethod http://127.0.0.1:4200/healthz
Invoke-RestMethod https://desktop-bu8f10s.tail339620.ts.net/healthz
```

Expected: `ok : True` for both.

## Backup

The whole database is one file. Copy it while the service is stopped, or use SQLite's online backup:

```powershell
stop:  powershell -File worker\local\watchdog.ps1 stop
copy:  Copy-Item worker\local\data\call-app.sqlite "D:\backups\call-app-$(Get-Date -f yyyyMMdd).sqlite"
start: powershell -ExecutionPolicy Bypass -File worker\local\install.ps1
```

## Good to know

- **The PC must stay on and you must be signed in to Windows**, exactly like the LOTS CRM.
  Tailscale also has to be running for mobile-data scans (its service is Automatic).
- The office Wi-Fi IP is DHCP (172.16.0.166 today, previously .177 and .238). Bookmarks using
  the office IP can go stale; the public HTTPS link does not. HRMS sync uses
  `http://127.0.0.1:4200`, so it is unaffected by IP changes.
- The **Cloudflare copy is a separate database.** The two do not sync automatically. This office
  copy is the one HRMS talks to (`VITE_CALL_APP_URL=http://127.0.0.1:4200` in the HRMS `.env`).
- When a QR is generated in HRMS, the call app returns the public URL, so the QR works on
  mobile data. If someone else edits the HRMS `.env` back to a stale IP or Cloudflare, the
  fallback in `CandidateNurturing.jsx` forces loopback again.
- Login is the same account as before (`admin@example.com` / `Admin@1234` until you change it).

# Cowrie Honeypot Threat Monitor

A small FastAPI dashboard that reads Cowrie's JSON audit log, stores selected events in SQLite, and presents attack activity in a browser. It includes a live event feed, approximate source-IP map, login and command summaries, and per-IP investigation.

> **What this repository is:** the dashboard and its setup documentation. It does not contain Cowrie itself, provision a VPS, configure a firewall, or automatically install a web server or TLS certificate.

## What it does

- Tails Cowrie's newline-delimited JSON log and imports selected SSH events into SQLite.
- Looks up approximate source-IP geolocation and caches the result locally.
- Serves an API and a static Leaflet dashboard using FastAPI.
- Shows login attempts, source IPs, commands, SSH client fingerprints, recent logins, a live feed, and IP investigations.

## Architecture

```text
Internet scanners
       |
       v
Cowrie SSH/Telnet honeypot (separate installation; non-root account)
       |  var/log/cowrie/cowrie.json
       v
app.py background worker ---> SQLite database
       |                           |
       +---- FastAPI JSON API <----+
                    |
            browser dashboard
```

The app defaults to `/home/cowrie/cowrie/var/log/cowrie/cowrie.json` and `/opt/dash/dash.db`. Override these with `COWRIE_LOG` and `DASH_DB` when your paths differ. The dashboard process needs read access to the Cowrie log and write access to the directory containing the database.

## Requirements

- A Linux host or VM for an internet-facing deployment. The commands below target Ubuntu/Debian; adapt package commands for other distributions.
- Python 3.11 or newer for current Cowrie releases. Confirm the Cowrie release you install against [Cowrie's installation guide](https://docs.cowrie.org/en/stable/INSTALL.html).
- Git, Python venv support, and a dedicated non-root account for Cowrie.
- A network design that keeps the real host and management services isolated from the honeypot.

## End-to-end setup

This is a reproducible example, not a record of every value used on the author's original VM. The repository does not include the cloud-provider, region, VM size, firewall rules, Cowrie config, or TLS configuration. Replace example hostnames, addresses, usernames, and paths with your own.

### 1. Plan the host and network

Use a dedicated VM for the honeypot. Keep administration on a separate management path (for example, SSH restricted to your own IP or a VPN). Do not expose the dashboard, SQLite file, Cowrie control interface, or the VM's ordinary SSH service to the public internet. Cowrie should be the only intentionally exposed service.

Before provisioning, decide:

1. The cloud/virtualization provider, region, and VM size.
2. A static public IP or DNS name, if needed.
3. Which public honeypot ports to expose (typically TCP 22 and optionally TCP 23 for SSH/Telnet collection).
4. A separate management rule restricted to your trusted source IP.
5. Where the dashboard will be reachable from. Prefer a VPN, SSH tunnel, or reverse proxy with TLS and authentication; the app itself does not provide authentication.

Create the VM with a supported Ubuntu LTS image, current security updates, and a non-root administrator. In the provider firewall/security group and the host firewall, allow only the required honeypot ports and restricted management access. Do not allow public access to dashboard port 8000.

### 2. Update the operating system and install base packages

Connect through your restricted management path, then run:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git python3 python3-venv python3-pip
```

Reboot if the package manager requests it, then reconnect. The app is not a firewall or host-hardening tool; maintain OS updates and cloud firewall rules yourself.

### 3. Create a dedicated Cowrie account and install Cowrie

Cowrie should not run as root. The upstream project changes over time, so follow its official [installation guide](https://docs.cowrie.org/en/stable/INSTALL.html) for the current supported installation method. A pip-based installation on Ubuntu is typically:

```bash
sudo adduser --disabled-password --gecos "" cowrie
sudo su - cowrie
mkdir -p ~/my-honeypot
cd ~/my-honeypot
python3 -m venv cowrie-env
source cowrie-env/bin/activate
python -m pip install --upgrade pip
python -m pip install cowrie
cowrie init
```

This creates Cowrie's state directory, including `etc/` and `var/`. Configure `etc/cowrie.cfg` using upstream documentation. Start Cowrie and confirm its status/log output using the commands supported by the installed release:

```bash
cowrie start
cowrie status
```

The state directory and log path used here must match the dashboard's `COWRIE_LOG`. For example, if you keep the sample paths, Cowrie's JSON log should be at `/home/cowrie/cowrie/var/log/cowrie/cowrie.json`; if using the example `~/my-honeypot` state directory, it will usually be `/home/cowrie/my-honeypot/var/log/cowrie/cowrie.json`. Set the environment variable to the actual path rather than moving logs just to match a default.

If you intend Cowrie to receive traffic on privileged port 22 while running unprivileged, use Cowrie's documented redirection/bind approach (often a firewall redirect from port 22 to an unprivileged port such as 2222). Do not grant broad root privileges to Cowrie. The exact port and forwarding method depend on your VM and firewall.

### 4. Install the dashboard

In a second shell with administrative access, create a dedicated dashboard account and application directory. This example uses `/opt/dash` to match the app's default database location:

```bash
sudo useradd --system --create-home --home-dir /opt/dash --shell /usr/sbin/nologin dash
sudo install -d -o dash -g dash /opt/dash/app
```

Clone this repository to your workstation, review it, then copy its tracked files to `/opt/dash/app` (or clone it on the VM through your approved process). For example, from a local checkout:

```bash
sudo cp app.py index.html requirements.txt /opt/dash/app/
sudo chown -R root:root /opt/dash/app
```

Create a virtual environment and install the app dependencies:

```bash
sudo python3 -m venv /opt/dash/venv
sudo /opt/dash/venv/bin/python -m pip install --upgrade pip
sudo /opt/dash/venv/bin/pip install -r /opt/dash/app/requirements.txt
```

Allow the dashboard account to read Cowrie's JSON log. A simple group-based option is to add `dash` to Cowrie's log-reading group and ensure the log directory/files have group read/traverse permissions. Avoid world-readable permissions. Then verify access:

```bash
sudo -u dash test -r /actual/path/to/cowrie.json && echo "Cowrie log is readable"
```

Choose a database directory writable only by `dash`; `/opt/dash` is already owned by `dash` in this example. The database contains attacker-supplied usernames, passwords, commands, IPs, and session identifiers.

### 5. Configure and run the dashboard

For a first local check, substitute the real Cowrie log path:

```bash
sudo -u dash env \
  COWRIE_LOG=/actual/path/to/cowrie.json \
  DASH_DB=/opt/dash/dash.db \
  /opt/dash/venv/bin/uvicorn app:app --app-dir /opt/dash/app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000` on the VM or reach it through an SSH tunnel from your workstation:

```bash
ssh -L 8000:127.0.0.1:8000 your-admin-user@your-vm
```

Then visit `http://127.0.0.1:8000` on your workstation. Stop the foreground server with Ctrl+C after confirming it loads. Do not bind to `0.0.0.0` or open port 8000 publicly unless you have deliberately put an authenticated, TLS-protected access layer in front of it.

### 6. Run it as a service (optional)

After the foreground check works, create `/etc/systemd/system/cowrie-dashboard.service`, editing `COWRIE_LOG` to the actual Cowrie JSON log location:

```ini
[Unit]
Description=Cowrie Honeypot Dashboard
After=network.target

[Service]
Type=simple
User=dash
Group=dash
WorkingDirectory=/opt/dash/app
Environment=COWRIE_LOG=/actual/path/to/cowrie.json
Environment=DASH_DB=/opt/dash/dash.db
ExecStart=/opt/dash/venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=read-only
ReadWritePaths=/opt/dash

[Install]
WantedBy=multi-user.target
```

The `dash` account must have read access to the Cowrie log for this service to work. Enable and inspect it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cowrie-dashboard
sudo systemctl status cowrie-dashboard
sudo journalctl -u cowrie-dashboard -f
```

The service listens only on loopback. For remote browser access, use an SSH tunnel or configure a reverse proxy with TLS and authentication, then keep the dashboard port closed in both cloud and host firewalls. Reverse proxy setup is intentionally not prescribed here because the repo has no existing proxy, domain, or identity configuration.

### 7. Confirm ingestion and use the dashboard

Generate a test connection from a machine you control to the honeypot's exposed SSH port. Use only systems you own or have permission to test. Check that Cowrie wrote a JSON event, then check the dashboard service log. The background worker scans for new complete JSON lines every five seconds and imports only these event IDs:

- `cowrie.session.connect`
- `cowrie.login.success`
- `cowrie.login.failed`
- `cowrie.command.input`
- `cowrie.client.kex`

The dashboard's summary refreshes every 15 seconds; the live feed polls every five seconds. Geolocation is approximate and may fail for private, reserved, or unresolvable addresses. The app contacts the external ip-api service for uncached IPs. Treat this as a disclosure of observed IPs to a third party and review that provider's current terms/privacy practices before enabling it.

### 8. Maintain, back up, and troubleshoot

- **Dashboard says unavailable:** inspect `sudo journalctl -u cowrie-dashboard -n 100 --no-pager`; check the service environment, Python dependencies, and file permissions.
- **No events appear:** confirm Cowrie is running, JSON output is enabled, `COWRIE_LOG` points to the active file, and `dash` can read it. This app only imports the event IDs listed above.
- **Database errors:** verify `dash` can write to the parent directory of `DASH_DB` and that disk space is available.
- **No map markers/countries:** geolocation requires outbound network access and public IPs. Unlocated events still appear in tables and summaries.
- **Log rotation:** the worker detects when the log shrinks and starts reading from the beginning. Keep an eye on disk use and retain/rotate Cowrie data according to your needs.
- **Updates:** review upstream Cowrie release notes before upgrading Cowrie. For this dashboard, back up `dash.db`, update the checked-out app code, reinstall requirements in the virtual environment, and restart the service.
- **Backup:** preserve the dashboard database and any Cowrie configuration/log data you need, with restricted access. Do not publish real captured credentials, host keys, logs, IPs, or secrets in GitHub.

## Configuration reference

| Variable | Default | Purpose |
|---|---|---|
| `COWRIE_LOG` | `/home/cowrie/cowrie/var/log/cowrie/cowrie.json` | Cowrie JSON event log to ingest |
| `DASH_DB` | `/opt/dash/dash.db` | SQLite database file for imported events and geolocation cache |

The SQLite database is created automatically on first app startup. The frontend loads Leaflet and map tiles from public CDNs/services, so the browser needs outbound access to those hosts for maps to render. The API itself does not implement login or access control.

## Development

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
COWRIE_LOG=/path/to/cowrie.json DASH_DB=./dash.db \
  uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Keep real Cowrie logs and databases out of the repository. The project has no automated test suite at this time.

## Repository layout

```text
app.py          FastAPI routes, log ingestion, SQLite storage, geolocation
index.html      Browser dashboard and client-side visualizations
requirements.txt  Python runtime dependencies
README.md       Project overview and end-to-end setup
```

## Credits and licenses

This dashboard is separate from [Cowrie](https://github.com/cowrie/cowrie), an open-source SSH/Telnet honeypot. See Cowrie's own repository and documentation for its licensing, installation, and configuration. This repository is distributed under the MIT License in `LICENSE`.

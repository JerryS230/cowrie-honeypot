# Cowrie Honeypot Threat Monitor

A Cowrie SSH honeypot and FastAPI dashboard deployment for a small Azure VM. Cowrie records SSH activity, a Python worker ingests selected JSON events into SQLite, and a browser dashboard presents the events and approximate source-IP locations.

This repository contains the dashboard application and deployment guide. Cowrie is installed separately from its official package. Azure, the Ubuntu host, Nginx, TLS, and Cowrie configuration are set up by following this guide.

## Intended architecture

```text
Internet scanners
    |
    | TCP 2223 (intentionally exposed Cowrie SSH decoy)
    v
Azure VM: Ubuntu 24.04
    ├── Cowrie (dedicated unprivileged account; JSON event log)
    ├── FastAPI dashboard (127.0.0.1:8000)
    ├── SQLite database (local disk)
    └── Nginx (HTTPS reverse proxy; dashboard access restricted)
             |
             └── Browser

Administrator: SSH TCP 2222, restricted to the administrator's public IP
```

The sample plan uses an Azure for Students subscription, resource group `Cowrie-Honeypot_group`, VM `Cowrie-Honeypot`, Mexico Central, Ubuntu Server 24.04 LTS x64 Gen2, Standard_B2ats_v2 (2 vCPU / 1 GiB), availability zone 1, Trusted Launch, and SSH-key authentication as `azureuser`. These are the values from the project notes, not guaranteed current Azure availability or pricing. Check the subscription, regional SKU availability, quota, and charges before creating the VM.

## Important security choices

- The honeypot port is meant to be exposed. It is not a real shell or a safe place for secrets.
- Keep Azure administration on TCP 2222 and allow it only from your current public IP in the NSG and host firewall. Do not leave an unrestricted port 22 rule behind.
- Cowrie runs as a dedicated non-root `cowrie` user. The dashboard runs as a separate `dash` user.
- FastAPI listens only on loopback. Nginx is the only public dashboard entry point. Use HTTPS, authentication, and preferably an NSG source-IP restriction or VPN for the dashboard.
- Cowrie logs and the dashboard database contain source IPs, usernames, attempted passwords, commands, and session data. Restrict file and dashboard access; do not commit real logs or databases.
- The app sends uncached public IP addresses to the external ip-api geolocation service. Geolocation is approximate, and the provider sees those IPs.

## 1. Create the Azure VM

In the Azure portal, create the VM with the sample values above. Choose **SSH public key** authentication, create/use an Ed25519 key pair, and set **Public inbound ports: None** during creation. Record the VM's public IP and your SSH private-key location. Set up billing alerts appropriate for the subscription.

Create or attach a Network Security Group (NSG). Add these inbound rules, using unique priorities (lower numbers are evaluated first):

| Priority | Name | Source | Protocol | Destination port | Action |
|---:|---|---|---|---:|---|
| 300 | `Allow-Admin-SSH-2222` | Your public IP `/32` | TCP | 2222 | Allow |
| 310 | `Allow-Cowrie-SSH-2223` | Any | TCP | 2223 | Allow |
| 320 | `Allow-Dashboard-HTTPS` | Your public IP `/32` (recommended) | TCP | 443 | Allow |
| 330 | `Allow-Dashboard-HTTP` | Any (needed for certificate issuance and renewal) | TCP | 80 | Allow |

Port 80 is used by Let's Encrypt HTTP validation and renewal. Leave it open for certificate renewal, or use a DNS validation method before closing it. If the dashboard must be reachable from changing networks, prefer a VPN over allowing 443 from Any. Never expose TCP 8000. Do not add a broad TCP 22 allow rule. Azure NSG rules support source IP/CIDR filtering; use the administrator's current public address with `/32`. [Azure NSG rule documentation](https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

## 2. Connect, update Ubuntu, and move administration to port 2222

Initially connect using the Azure-provided method and the SSH port that is currently enabled for the VM. Do not close the existing route until the new connection has been tested.

```bash
ssh -i /path/to/Cowrie-Honeypot_key.pem azureuser@VM_PUBLIC_IP
sudo apt update
sudo apt upgrade -y
sudo apt install -y git python3 python3-venv python3-pip build-essential \
  libssl-dev libffi-dev libpython3-dev nginx apache2-utils certbot \
  python3-certbot-nginx ufw acl
```

Edit `/etc/ssh/sshd_config`. Set these directives (ensure there is not another active `Port 22` line):

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Check the config and reload SSH:

```bash
sudo sshd -t
sudo systemctl restart ssh
```

Open a **second terminal** and verify key-based access on port 2222 before ending the first session:

```bash
ssh -i /path/to/Cowrie-Honeypot_key.pem -p 2222 azureuser@VM_PUBLIC_IP
```

After successful login, remove the temporary/default NSG rule for TCP 22. Do not proceed if the port-2222 test fails. Restricting source IP in both the NSG and UFW provides two layers of protection.

Configure UFW after substituting your actual public IP:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from YOUR_PUBLIC_IP to any port 2222 proto tcp
sudo ufw allow 2223/tcp
sudo ufw allow 80/tcp
sudo ufw allow from YOUR_PUBLIC_IP to any port 443 proto tcp
sudo ufw enable
sudo ufw status numbered
```

If you later choose to make the dashboard public, update the NSG and UFW 443 source restrictions deliberately and retain strong dashboard authentication. Never open the application port 8000.

## 3. Install and configure Cowrie

Cowrie's current pip workflow supports Cowrie 3.0.0+ and writes its state under the directory where `cowrie init` is run. It logs JSON events to `var/log/cowrie/cowrie.json`. Follow the official [Cowrie installation guide](https://docs.cowrie.org/en/stable/INSTALL.html) if package requirements or commands have changed.

Create the Cowrie user and state directory:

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

Cowrie defaults to TCP 2222, so explicitly configure its decoy listener as TCP 2223. Edit `~/my-honeypot/etc/cowrie.cfg` and add or update:

```ini
[ssh]
listen_endpoints = tcp:2223:interface=0.0.0.0
```

Do not change the real SSH daemon to use Cowrie's port. Cowrie and OpenSSH have separate ports: Cowrie listens on 2223; OpenSSH administration listens on 2222. Cowrie documents `listen_endpoints` for changing its listener. [Cowrie port configuration](https://docs.cowrie.org/en/stable/INSTALL.html#step-7-listening-on-port-22-optional)

Start Cowrie in the foreground for the first check:

```bash
cd ~/my-honeypot
source cowrie-env/bin/activate
cowrie start -n
```

In another admin terminal, verify the listener and logs:

```bash
sudo ss -lntp | grep ':2223'
sudo tail -n 30 /home/cowrie/my-honeypot/var/log/cowrie/cowrie.log
sudo tail -n 5 /home/cowrie/my-honeypot/var/log/cowrie/cowrie.json
```

Test from a machine you control:

```bash
ssh -p 2223 root@VM_PUBLIC_IP
```

The simulated login may fail or accept a Cowrie-configured fake credential; either way the attempt should create JSON log entries. Do not enter a real password. Stop the foreground process with Ctrl+C after confirming it works.

Return to the administrator shell before installing the system service:

```bash
exit
```

Create a systemd service so Cowrie starts after reboot. As the admin user, create `/etc/systemd/system/cowrie.service`:

```ini
[Unit]
Description=Cowrie SSH Honeypot
After=network.target

[Service]
Type=simple
User=cowrie
Group=cowrie
WorkingDirectory=/home/cowrie/my-honeypot
Environment=PATH=/home/cowrie/my-honeypot/cowrie-env/bin:/usr/bin
ExecStart=/home/cowrie/my-honeypot/cowrie-env/bin/cowrie start -n
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```

Enable and verify it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cowrie
sudo systemctl status cowrie --no-pager
sudo journalctl -u cowrie -n 50 --no-pager
```

## 4. Install the dashboard application

The FastAPI app reads Cowrie's JSON log directly on the same VM. Its default log path is `/home/cowrie/my-honeypot/var/log/cowrie/cowrie.json`; `COWRIE_LOG` can override it if you chose another state directory.

Create a low-privilege dashboard account and clone this repository on the VM:

```bash
sudo useradd --system --create-home --home-dir /opt/dash --shell /usr/sbin/nologin dash
sudo install -d -o root -g root /opt/dash/app
sudo git clone https://github.com/JerryS230/cowrie-honeypot.git /opt/dash/app
sudo chown -R root:root /opt/dash/app
sudo python3 -m venv /opt/dash/venv
sudo /opt/dash/venv/bin/python -m pip install --upgrade pip
sudo /opt/dash/venv/bin/pip install -r /opt/dash/app/requirements.txt
```

Grant `dash` read access to Cowrie's log through Cowrie's group without making the log world-readable. Ubuntu's Cowrie home directory must also be traversable by that group; use ACLs for the parent path, log directory, and file:

```bash
sudo usermod -aG cowrie dash
sudo setfacl -m u:dash:--x /home/cowrie
sudo setfacl -m u:dash:--x /home/cowrie/my-honeypot
sudo setfacl -m u:dash:--x /home/cowrie/my-honeypot/var
sudo setfacl -m u:dash:--x /home/cowrie/my-honeypot/var/log
sudo setfacl -m u:dash:--x /home/cowrie/my-honeypot/var/log/cowrie
sudo setfacl -m u:dash:r /home/cowrie/my-honeypot/var/log/cowrie/cowrie.json
sudo setfacl -m d:u:dash:r-x /home/cowrie/my-honeypot/var/log/cowrie
sudo -u dash test -r /home/cowrie/my-honeypot/var/log/cowrie/cowrie.json \
  && echo "Dashboard can read Cowrie JSON log"
```

The database defaults to `/opt/dash/dash.db`; the `dash` account owns `/opt/dash`, so it can create and update the database. The dashboard database duplicates sensitive log fields. Limit access and include it only in protected backups.

## 5. Run and verify FastAPI locally

Start the app in the foreground before making it a service:

```bash
sudo -u dash env \
  COWRIE_LOG=/home/cowrie/my-honeypot/var/log/cowrie/cowrie.json \
  DASH_DB=/opt/dash/dash.db \
  /opt/dash/venv/bin/uvicorn app:app --app-dir /opt/dash/app \
  --host 127.0.0.1 --port 8000
```

In a second VM shell, confirm the API responds:

```bash
curl -fsS http://127.0.0.1:8000/api/summary
```

For browser testing without Nginx, make an SSH tunnel from your workstation:

```bash
ssh -i /path/to/Cowrie-Honeypot_key.pem -p 2222 \
  -L 8000:127.0.0.1:8000 azureuser@VM_PUBLIC_IP
```

Visit `http://127.0.0.1:8000`. Stop the foreground FastAPI process with Ctrl+C when verified.

Create `/etc/systemd/system/cowrie-dashboard.service`:

```ini
[Unit]
Description=Cowrie Threat Monitor Dashboard
After=network.target cowrie.service

[Service]
Type=simple
User=dash
Group=dash
WorkingDirectory=/opt/dash/app
Environment=COWRIE_LOG=/home/cowrie/my-honeypot/var/log/cowrie/cowrie.json
Environment=DASH_DB=/opt/dash/dash.db
ExecStart=/opt/dash/venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/opt/dash

[Install]
WantedBy=multi-user.target
```

Start and inspect it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cowrie-dashboard
sudo systemctl status cowrie-dashboard --no-pager
sudo journalctl -u cowrie-dashboard -n 50 --no-pager
```

## 6. Put Nginx and HTTPS in front of the dashboard

The app has no built-in authentication. Do not make it reachable from the public internet directly. This example puts Nginx in front, uses HTTP Basic Authentication, and obtains a TLS certificate. You need a DNS name (for example, `honeypot.example.com`) pointing to the VM public IP. If you do not have a domain, use the SSH tunnel above or a VPN and skip public Nginx/TLS setup.

Create a dashboard login. Choose a unique, strong password:

```bash
sudo htpasswd -c /etc/nginx/.cowrie-dashboard.htpasswd dashboardadmin
sudo chown root:www-data /etc/nginx/.cowrie-dashboard.htpasswd
sudo chmod 640 /etc/nginx/.cowrie-dashboard.htpasswd
```

Create `/etc/nginx/sites-available/cowrie-dashboard` and replace the sample hostname:

```nginx
server {
    listen 80;
    server_name honeypot.example.com;

    location / {
        auth_basic "Cowrie Dashboard";
        auth_basic_user_file /etc/nginx/.cowrie-dashboard.htpasswd;
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the site and request the certificate:

```bash
sudo ln -s /etc/nginx/sites-available/cowrie-dashboard /etc/nginx/sites-enabled/cowrie-dashboard
sudo nginx -t
sudo systemctl reload nginx
sudo certbot --nginx -d honeypot.example.com
```

Certbot will configure HTTPS and certificate renewal. Confirm `https://honeypot.example.com` prompts for authentication and loads the dashboard. Keep an NSG/UFW source-IP limit on 443 if feasible. Basic authentication is an additional access barrier, not a reason to expose dashboard data broadly. The frontend loads Leaflet and map tiles from public services, so the browser needs outbound access to those hosts.

## 7. What the dashboard records and displays

On startup, the app creates its SQLite tables and starts a worker that checks the Cowrie JSON file every five seconds. It imports these Cowrie event types:

- `cowrie.session.connect`
- `cowrie.login.success`
- `cowrie.login.failed`
- `cowrie.command.input`
- `cowrie.client.kex`

The dashboard summary refreshes every 15 seconds and the live feed polls every five seconds. Features include login totals, unique source IPs, command counts, hourly activity, attempted usernames and passwords, countries, SSH fingerprints, recent login attempts, a map, and per-IP event investigation. Geolocation can be delayed or unavailable for private/reserved IPs or when the external service is unreachable.

Generate a test connection only from a machine you own or are authorized to use. Then confirm the event in `cowrie.json`, the API response, and the dashboard. Never test using a real password.

## 8. Configuration and operations

| Setting | Default | This deployment |
|---|---|---|
| `COWRIE_LOG` | `/home/cowrie/my-honeypot/var/log/cowrie/cowrie.json` | `/home/cowrie/my-honeypot/var/log/cowrie/cowrie.json` |
| `DASH_DB` | `/opt/dash/dash.db` | `/opt/dash/dash.db` |
| Cowrie listener | Upstream default TCP 2222 | TCP 2223 |
| Admin SSH | Azure image default may be TCP 22 | TCP 2222, key-only and source-IP restricted |
| FastAPI | Not exposed by itself | `127.0.0.1:8000`, Nginx proxy only |

Useful commands:

```bash
sudo systemctl status cowrie cowrie-dashboard nginx --no-pager
sudo journalctl -u cowrie -u cowrie-dashboard -n 100 --no-pager
sudo tail -f /home/cowrie/my-honeypot/var/log/cowrie/cowrie.json
sudo nginx -t
sudo ufw status numbered
```

Troubleshooting:

- **Cowrie is not reachable:** check `sudo ss -lntp`, Cowrie's log, `[ssh] listen_endpoints`, NSG TCP 2223, and UFW TCP 2223.
- **Cannot administer the VM:** use Azure Serial Console/Run Command for recovery. Keep the original SSH session open until port 2222 is verified. Confirm both SSH daemon and NSG/UFW rules before removing the old access rule.
- **Dashboard has no events:** verify `COWRIE_LOG`, Cowrie JSON log output, ACL traversal/read permissions, and `sudo -u dash test -r /home/cowrie/my-honeypot/var/log/cowrie/cowrie.json`.
- **Dashboard/API fails:** inspect `journalctl -u cowrie-dashboard`; verify dependencies and that the database parent directory is writable by `dash`.
- **Map is empty:** geolocation needs outbound internet access; private/reserved IPs will not produce useful public locations.
- **Nginx returns 502:** verify the dashboard service is active and listening on `127.0.0.1:8000`; then inspect `sudo tail -n 100 /var/log/nginx/error.log`.
- **Log rotates:** the app detects a shortened file and begins from offset zero. Monitor disk use and check that Cowrie and dashboard service permissions still work after rotation.

Back up `dash.db` and any Cowrie configuration/logs you need with restrictive permissions. Before updating Cowrie, review its release notes and installation guide; before updating this app, back up the database, pull reviewed code, reinstall `requirements.txt`, and restart `cowrie-dashboard`. Never store captured data, private keys, or credentials in this Git repository.

## Development

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
COWRIE_LOG=/path/to/cowrie.json DASH_DB=./dash.db \
  uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

The project does not currently include an automated test suite.

## Repository layout

```text
app.py           FastAPI routes, Cowrie log ingestion, SQLite, geolocation
index.html       Browser dashboard and client-side visualizations
requirements.txt Python runtime dependencies
README.md        Project overview and Azure deployment guide
LICENSE          MIT License for this repository
```

## Credits and license

Cowrie is a separate open-source SSH/Telnet honeypot maintained at [cowrie/cowrie](https://github.com/cowrie/cowrie). This dashboard repository is distributed under the MIT License in `LICENSE`.

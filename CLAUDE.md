# Create GCP VM — Node.js + PM2 + Nginx

This folder documents the standard workflow for creating a Google Cloud Compute Engine VM pre-provisioned with Node.js (via NVM), PM2, and Nginx. Use this as the authoritative guide whenever the user asks to "create a VM", "spin up a GCP instance", or similar.

## Standard Workflow (GCP Console)

1. **Login** → https://console.cloud.google.com
2. **Select project** (top-left project picker) — default: `My First Project`
3. Navigate: **Compute Engine → VM instances → Create Instance**

### Section 1 — Machine configuration
- **Name**: `instance-YYYYMMDD-HHMMSS` (auto-generated — keep default)
- **Region**: `us-central1 (Iowa)`
- **Zone**: `Any` (Google picks)
- **Series**: `E2` (Low cost, day-to-day computing)
- **Machine type**: `e2-medium` (2 vCPU, 1 core, 4 GB memory) — **Preset**
- **Provisioning model**: `Standard`

### Section 2 — OS and storage
Click **Change** on boot disk:
- **Operating system**: `Ubuntu`
- **Version**: `Ubuntu 25.10 Minimal` (x86/64, amd64)
- **Boot disk type**: `Balanced persistent disk`
- **Size (GB)**: `40`
- Click **Select**

### Section 3 — Data protection
- **Snapshot schedules**: `default-schedule-1` (daily, 4–5 AM, US storage)

### Section 4 — Networking
- **Firewall**:
  - ✅ Allow HTTP traffic
  - ✅ Allow HTTPS traffic
- **Network tags** (auto-populated): `http-server`, `https-server`
- Leave everything else default

### Section 5 — Observability
- ✅ **Install Ops Agent for Monitoring and Logging**
- (Warning about service account IAM roles can be ignored for dev; fix IAM if telemetry is required)

### Section 6 — Security
- **Service account**: `Compute Engine default service account`
- **Access scopes**: `Allow default access`
- **Shielded VM**: keep defaults (vTPM + Integrity Monitoring on, Secure Boot off)

### Section 7 — Advanced
- **Automation → Startup script**: paste the script from the [Startup script](#startup-script) section below
- Leave Metadata, Data encryption, Sole-tenancy at defaults

### Final step
- Click **Create** (bottom of page)
- Wait ~1–2 minutes for provisioning
- Startup script runs on first boot; verify via Serial console output or SSH: `node -v && npm -v && pm2 -v`

## Estimated cost
- `~$25.46/month` (~$0.03/hour) for e2-medium + 10 GB disk baseline. 40 GB disk adds ~$3/month.

## Post-creation checklist
- [ ] SSH into VM (browser SSH from console works out of the box)
- [ ] Confirm `node`, `npm`, `pm2` available on PATH
- [ ] Confirm `nginx` is running: `systemctl status nginx`
- [ ] Deploy app: `git clone <repo> && cd <repo> && npm install && pm2 start <entry>`
- [ ] Configure Nginx reverse proxy in `/etc/nginx/sites-available/`
- [ ] Open any extra firewall ports via VPC firewall rules if app listens outside 80/443

## Startup script

Paste this into **Advanced → Automation → Startup script** before clicking **Create**. It installs NVM, Node.js 23.6.0, PM2, and Nginx, and links binaries globally so `node`/`pm2` work in any shell.

```bash
#!/bin/bash
set -e

echo "🚀 Starting Node.js + PM2 + Nginx setup ..."

# ===== SYSTEM SETUP =====
sudo apt update -y
sudo apt upgrade -y
sudo apt install -y curl git nginx

# Enable & start nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx --no-pager || true

# ===== DETECT USER =====
USERNAME=$(ls /home | head -n 1)
USER_HOME="/home/$USERNAME"
NVM_DIR="$USER_HOME/.nvm"

echo "👤 Detected user: $USERNAME"

# ===== INSTALL NVM, NODE, PM2 =====
sudo -u $USERNAME bash <<EOF
set -e

export NVM_DIR="$NVM_DIR"
mkdir -p "\$NVM_DIR"
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

[ -s "\$NVM_DIR/nvm.sh" ] && \. "\$NVM_DIR/nvm.sh"

nvm install 23.6.0
nvm alias default 23.6.0
nvm use 23.6.0
npm install -g pm2@latest

if ! grep -q "NVM_DIR" "\$HOME/.bashrc"; then
  echo '' >> "\$HOME/.bashrc"
  echo 'export NVM_DIR="\$HOME/.nvm"' >> "\$HOME/.bashrc"
  echo '[ -s "\$NVM_DIR/nvm.sh" ] && \. "\$NVM_DIR/nvm.sh"' >> "\$HOME/.bashrc"
fi

echo 'source ~/.bashrc' >> "\$HOME/.bash_profile"
source ~/.bashrc

EOF

# ===== LINK NODE & PM2 GLOBALLY =====
NODE_PATH="$USER_HOME/.nvm/versions/node/v23.6.0/bin"
if [ -d "$NODE_PATH" ]; then
  sudo ln -sf "$NODE_PATH/node" /usr/bin/node
  sudo ln -sf "$NODE_PATH/npm" /usr/bin/npm
  sudo ln -sf "$NODE_PATH/npx" /usr/bin/npx
  sudo ln -sf "$NODE_PATH/pm2" /usr/bin/pm2
fi

# ===== VERIFY =====
echo "✅ Verification:"
sudo -u $USERNAME bash -c "source ~/.bashrc && node -v && npm -v && pm2 -v"

echo "🎉 Setup completed successfully for user $USERNAME!"
```

## Files in this folder
- [CLAUDE.md](CLAUDE.md) — this guide (includes the startup script inline)

## Info still needed from user
To make this skill fully automated (e.g., generate `gcloud` CLI commands instead of manual console clicks), please provide:
1. **GCP Project ID** (not just display name) — run `gcloud projects list` or check project selector
2. **Preferred app port** (e.g., 3000, 8080) — for Nginx reverse proxy template
3. **Git repo URL** of the Node app to deploy (optional — can be done post-create)
4. **Domain name** (if you want HTTPS via Let's Encrypt / Certbot in the startup script)
5. **SSH public key** (if you want to pre-authorize a local key instead of relying on GCP auto-generated keys)
6. Whether future VMs should be **identical** or **parameterized** (different names/regions/sizes per request)

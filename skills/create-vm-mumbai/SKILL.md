---
name: create-vm-mumbai
description: Use this skill when the user wants to quickly create a preset GCP Compute Engine VM in Mumbai (asia-south1-c) for hosting Node.js/PM2/Nginx apps. Triggers on phrases like "create a VM", "make me a quick VM", "spin up a node VM", "create Mumbai VM". Only asks the user for a VM name — every other setting (region, zone, machine type, OS, disk, snapshots, firewall, startup script) is hardcoded to the user's preferred defaults.
---

# Create GCP VM — Mumbai Preset (Node.js + PM2 + Nginx)

A **one-question** skill that creates a pre-configured GCP Compute Engine VM in **Mumbai (asia-south1-c)** for hosting Node.js web apps. Designed for speed — the only decision the user makes is the VM name.

## Preset values (hardcoded — do NOT ask the user)

| Setting | Value |
|---|---|
| **Region** | `asia-south1 (Mumbai)` |
| **Zone** | `asia-south1-c` |
| **Machine type** | `e2-small` (2 vCPU, 2 GB RAM, ~$13/mo) |
| **Operating system** | `Ubuntu 25.10 Minimal` |
| **Boot disk type** | `Balanced persistent disk` |
| **Boot disk size** | `20 GB` |
| **Snapshot schedule** | `default-schedule-1` (daily, 4–5 AM) |
| **Firewall** | HTTP + HTTPS (tags: `http-server`, `https-server`) |
| **Ops Agent** | Enabled (Monitoring + Logging) |
| **Service account** | Compute Engine default |
| **Provisioning** | Standard |
| **Shielded VM** | vTPM + Integrity Monitoring (default) |
| **Node.js** | `23.6.0` via NVM |
| **Process manager** | PM2 (latest) |
| **Web server** | Nginx |

## How to run this skill

### Step 0 — Pre-flight check (run before asking anything)

Before asking the user for the VM name, verify they have what's needed. Tell them in plain language:

> **Before we start, make sure you have:**
> 1. A **Google Cloud account** with billing enabled → https://console.cloud.google.com
> 2. A **GCP Project** selected (top bar of the console)
> 3. The **Compute Engine API** enabled (GCP will auto-prompt the first time you open Compute Engine)
> 4. (Optional) If you picked **gcloud CLI mode**: `gcloud` installed and authenticated:
>    ```bash
>    gcloud --version            # confirm gcloud is installed
>    gcloud auth login           # opens browser to sign in
>    gcloud config set project <YOUR_PROJECT_ID>
>    ```
>
> Ready to continue? [Yes / I need help with setup]

Only proceed to Step 1 once the user confirms they're ready. If they need help with setup, walk them through the specific blocker (e.g., link to GCP free tier signup, `gcloud` install instructions, etc.).

### Step 1 — Ask for the VM name (the only question)

Use the `AskUserQuestion` tool with this single question:

- **Question**: "What should the VM be named?"
- **Default**: `node-app-vm` (user can accept or type their own)
- **Rules**: lowercase letters, digits, hyphens only; must start with a letter; max 63 characters

Do not ask anything else. Every other setting is fixed.

### Step 2 — Confirm and output

Once the VM name is collected, produce a single response with:

1. A short confirmation line: `Creating "{name}" in asia-south1-c with Ubuntu 25.10 Minimal + Node 23.6.0 + PM2 + Nginx. Monthly cost ~$15.`
2. The **GCP Console click-through** steps (below), with `{name}` substituted.
3. The **startup script** (below) — ready to paste, no parameters to substitute.

### Console click-through (present this to the user)

1. **Login** → https://console.cloud.google.com and select your project
2. **Compute Engine → VM instances → Create Instance**
3. **Machine configuration**
   - Name: `{name}`
   - Region: **asia-south1 (Mumbai)**
   - Zone: **asia-south1-c**
   - Series: **E2** → Machine type: **e2-small** (Preset)
   - Provisioning: **Standard**
4. **OS and storage** → click **Change**
   - OS: **Ubuntu** / Version: **Ubuntu 25.10 Minimal**
   - Boot disk type: **Balanced persistent disk**
   - Size: **20 GB** → click **Select**
5. **Data protection**
   - Select **Snapshot schedules** → `default-schedule-1`
6. **Networking**
   - ✅ Allow HTTP traffic
   - ✅ Allow HTTPS traffic
7. **Observability**
   - ✅ Install Ops Agent for Monitoring and Logging
8. **Security** — leave all defaults
9. **Advanced → Automation → Startup script** — paste the script from the **Startup Script** section below
10. Click **Create** (bottom of page). Wait 1–2 minutes for provisioning.

### Startup script (paste verbatim — no substitutions needed)

```bash
#!/bin/bash
set -e

echo "🚀 Starting Node.js + PM2 + Nginx setup ..."

# ===== SYSTEM SETUP =====
sudo apt update -y
sudo apt upgrade -y
sudo apt install -y curl git nginx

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

### Step 3 — Post-create checklist

After showing the output, remind the user to:

- [ ] Wait 1–2 minutes for the VM to finish booting
- [ ] Click the **SSH** button next to `{name}` in the VM list
- [ ] Check startup script progress: `sudo journalctl -u google-startup-scripts.service -f`
- [ ] Verify Node/PM2: `node -v && npm -v && pm2 -v`
- [ ] Verify Nginx: `systemctl status nginx`
- [ ] Deploy your app: `git clone <repo> && cd <dir> && npm install && pm2 start <entry> && pm2 save`

## Estimated cost
**~$15/month** (~$0.02/hour) — e2-small + 20 GB balanced disk + snapshots. Stop or delete the VM when not in use.

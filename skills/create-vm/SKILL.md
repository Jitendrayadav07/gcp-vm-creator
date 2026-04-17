---
name: create-vm
description: Use this skill when the user wants to create a Google Cloud Compute Engine VM — especially for hosting Node.js/PM2/Nginx web apps. Triggers on phrases like "create a VM", "spin up a GCP instance", "make me a compute engine VM", "deploy a node app on GCP", or "create VM like this I need". The skill gathers requirements interactively (project, region, machine type, app details), then produces either step-by-step GCP Console instructions OR a ready-to-run `gcloud` command, plus a customized startup script.
---

# Create GCP VM (Node.js + PM2 + Nginx)

This skill creates a production-ready Google Cloud Compute Engine VM pre-provisioned with **Node.js (via NVM), PM2, and Nginx**. It works in two modes: **Console** (click-through guide) or **gcloud CLI** (one-shot command).

## End-user experience

The user types something like "create a VM" or "I need a GCP VM for my node app". You (Claude) then **interactively prompt them for every required input** using the `AskUserQuestion` tool — one question at a time, with defaults pre-selected so they can breeze through by just hitting Enter on defaults. At the end, summarize and confirm, then produce the output.

The user should never have to know GCP terminology upfront — your questions teach them as they go.

## How to run this skill

When invoked, follow these steps **in order**. Do not skip step 0 or step 1.

### Step 0 — Pre-flight check

Before asking any questions, verify the user has what's needed:

> **Before we start, make sure you have:**
> 1. A **Google Cloud account** with billing enabled → https://console.cloud.google.com
> 2. A **GCP Project** selected
> 3. The **Compute Engine API** enabled (auto-prompted on first use)
> 4. (Optional, `gcloud` mode only) `gcloud` CLI installed + authenticated:
>    ```bash
>    gcloud --version
>    gcloud auth login
>    gcloud config set project <YOUR_PROJECT_ID>
>    ```
>
> Ready to continue? [Yes / I need help with setup]

Only proceed once the user confirms.

### Step 1 — Gather requirements interactively

**You must ask the user for every input below, one question at a time, using the `AskUserQuestion` tool.** Do not assume values. Show the default in the question options so the user can accept it with one click or override it. Only proceed to Step 2 after all answers are collected.

Ask in this exact order:

1. **Mode** — "How do you want to create the VM?"
   - `Console (click-through guide)` — I'll walk you through the GCP Console
   - `gcloud CLI command` — I'll generate a one-shot command you paste into your terminal

2. **GCP Project ID** — "What's your GCP Project ID?" *(skip if Mode = Console; they select it in the UI)*
   - Free text input

3. **VM name** — "What should the VM be named?"
   - Default: `instance-<today's date>-<HHMMSS>` (e.g., `instance-20260417-143022`)
   - Rules: lowercase letters, digits, hyphens; must start with a letter

4. **Region** — "Which region?"
   - `us-central1 (Iowa)` ← default
   - `us-east1 (South Carolina)`
   - `us-west1 (Oregon)`
   - `europe-west1 (Belgium)`
   - `asia-south1 (Mumbai)`
   - `Other (specify)`

5. **Zone** — "Which zone in {region}?"
   - `Any (let Google pick)` ← default for Console mode
   - `{region}-a`, `{region}-b`, `{region}-c` — list the actual zones for the chosen region
   - For `gcloud` mode, `Any` is not allowed — default to `{region}-a`

6. **Machine type** — "Which machine type?"
   - `e2-medium (2 vCPU, 4 GB, ~$25/mo)` ← default
   - `e2-small (2 vCPU, 2 GB, ~$13/mo)`
   - `e2-standard-2 (2 vCPU, 8 GB, ~$50/mo)`
   - `e2-standard-4 (4 vCPU, 16 GB, ~$100/mo)`
   - `Custom (specify)`

7. **Operating system** — "Which OS image?"
   - `Ubuntu 25.10 Minimal` ← default
   - `Ubuntu 24.04 LTS`
   - `Debian 12 (bookworm)`
   - `Other (specify)`

8. **Boot disk size** — "How large should the boot disk be (GB)?"
   - `40 GB` ← default
   - `20 GB`, `100 GB`, `Custom (specify)`

9. **Node.js version** — "Which Node.js version?"
   - `23.6.0` ← default
   - `22 LTS`, `20 LTS`, `Other (specify)`

10. **Git repo URL** *(optional)* — "Do you want the startup script to clone your app?"
    - `No, I'll deploy manually later` ← default
    - `Yes (provide URL)` → then ask for the URL as free text

11. **Domain name** *(optional)* — "Do you have a domain to point at this VM?"
    - `No, use IP only` ← default
    - `Yes (provide domain)` → then ask for the domain as free text

12. **Snapshot schedule** — "Enable daily snapshots?"
    - `Yes, default-schedule-1 (daily 4–5 AM)` ← default
    - `No backups`

13. **Firewall** — "Allow public web traffic?"
    - `HTTP + HTTPS (80, 443)` ← default
    - `HTTP only`, `HTTPS only`, `None`

14. **Ops Agent** — "Install Google Cloud Ops Agent (monitoring + logging)?"
    - `Yes` ← default
    - `No`

After the final answer, **summarize all collected values back to the user and ask for final confirmation** before generating output. Example:

> Here's what I'll create:
> - **Name**: my-api-vm
> - **Project**: my-gcp-project-123
> - **Region/Zone**: us-central1 / us-central1-a
> - **Machine**: e2-medium
> - **OS**: Ubuntu 25.10 Minimal, 40 GB disk
> - **Node**: 23.6.0 on port 3000
> - **Repo**: https://github.com/user/api.git
> - **Domain**: api.example.com
>
> Proceed? [Yes / Change something]

### Step 2 — Generate output based on mode

#### Mode A — `console` (manual click-through)

Produce a numbered checklist matching the GCP Console UI exactly:

1. **Login** → https://console.cloud.google.com, select project **{project}**
2. **Compute Engine → VM instances → Create Instance**
3. **Machine configuration**
   - Name: `{name}`
   - Region: `{region}` / Zone: `{zone}`
   - Series: **E2** → Machine type: **{machine_type}** (Preset)
   - Provisioning: **Standard**
4. **OS and storage** → click **Change**
   - OS: **Ubuntu** / Version: **Ubuntu 25.10 Minimal**
   - Boot disk type: **Balanced persistent disk**
   - Size: **{disk_size} GB** → click **Select**
5. **Data protection**
   - Select **Snapshot schedules** → `{snapshot_schedule}`
6. **Networking**
   - ✅ Allow HTTP traffic
   - ✅ Allow HTTPS traffic
7. **Observability**
   - ✅ Install Ops Agent for Monitoring and Logging
8. **Security** — leave all defaults (Compute Engine default service account, Allow default access, vTPM + Integrity Monitoring on)
9. **Advanced → Automation → Startup script** — paste the script from the **Startup Script** section below (with user's parameters substituted)
10. Click **Create** (bottom of page). Wait ~1–2 minutes.

#### Mode B — `gcloud` (CLI command)

Produce a copy-paste block:

```bash
gcloud compute instances create {name} \
  --project={project_id} \
  --zone={zone} \
  --machine-type={machine_type} \
  --image-family=ubuntu-minimal-2510-amd64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size={disk_size}GB \
  --boot-disk-type=pd-balanced \
  --tags=http-server,https-server \
  --metadata-from-file=startup-script=startup.sh
```

Then instruct the user to save the generated startup script (next step) as `startup.sh` before running.

### Step 3 — Generate the startup script

Take the template below and substitute `{node_version}`, `{app_port}`, `{repo_url}`, `{domain}`. Omit the repo-clone and Nginx-vhost blocks if those parameters are empty.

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

nvm install {node_version}
nvm alias default {node_version}
nvm use {node_version}
npm install -g pm2@latest

if ! grep -q "NVM_DIR" "\$HOME/.bashrc"; then
  echo '' >> "\$HOME/.bashrc"
  echo 'export NVM_DIR="\$HOME/.nvm"' >> "\$HOME/.bashrc"
  echo '[ -s "\$NVM_DIR/nvm.sh" ] && \. "\$NVM_DIR/nvm.sh"' >> "\$HOME/.bashrc"
fi
echo 'source ~/.bashrc' >> "\$HOME/.bash_profile"
EOF

# ===== LINK NODE & PM2 GLOBALLY =====
NODE_PATH="$USER_HOME/.nvm/versions/node/v{node_version}/bin"
if [ -d "$NODE_PATH" ]; then
  sudo ln -sf "$NODE_PATH/node" /usr/bin/node
  sudo ln -sf "$NODE_PATH/npm" /usr/bin/npm
  sudo ln -sf "$NODE_PATH/npx" /usr/bin/npx
  sudo ln -sf "$NODE_PATH/pm2" /usr/bin/pm2
fi

# ===== OPTIONAL: CLONE & START APP =====
# (only include if {repo_url} provided)
sudo -u $USERNAME bash <<EOF
cd \$HOME
git clone {repo_url} app
cd app
npm install
pm2 start npm --name app -- start
pm2 save
pm2 startup systemd -u $USERNAME --hp \$HOME
EOF

# ===== OPTIONAL: NGINX REVERSE PROXY =====
# (only include if {app_port} provided)
cat <<NGINX | sudo tee /etc/nginx/sites-available/app > /dev/null
server {
    listen 80;
    server_name {domain_or_underscore};
    location / {
        proxy_pass http://127.0.0.1:{app_port};
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host \$host;
        proxy_cache_bypass \$http_upgrade;
    }
}
NGINX
sudo ln -sf /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx

# ===== VERIFY =====
echo "✅ Verification:"
sudo -u $USERNAME bash -c "source ~/.bashrc && node -v && npm -v && pm2 -v"
echo "🎉 Setup completed successfully for user $USERNAME!"
```

If `{domain}` is empty, substitute `server_name _;` (catch-all).

### Step 4 — Post-create checklist

After generating the output, remind the user to:

- [ ] Wait 1–2 minutes for the VM to finish provisioning
- [ ] SSH in via the GCP Console (browser SSH button) or `gcloud compute ssh {name} --zone={zone}`
- [ ] Check startup script logs: `sudo journalctl -u google-startup-scripts.service -f`
- [ ] Verify `node -v && pm2 -v && systemctl status nginx`
- [ ] Open extra ports in VPC firewall if app needs non-80/443 external access

## Notes

- **Cost estimate**: ~$25/month for e2-medium + 40 GB disk. Remind the user to **stop** or **delete** the VM when not in use.
- **Zones**: if `any` is selected in console mode, Google picks; in gcloud mode, always pass an explicit zone (e.g., `us-central1-a`).
- **Node version**: bump carefully — NVM install path `versions/node/v{X}/bin` must match exactly for the global symlinks to work.
- **Security**: default Shielded VM settings (vTPM + Integrity Monitoring) are fine. Only enable Secure Boot if the user asks — some kernel modules break under it.

# Claude Code Skills — GCP VM Creator

Two Claude Code skills that let you create Google Cloud Compute Engine VMs pre-configured with **Node.js (via NVM) + PM2 + Nginx** — just by asking Claude.

| Skill | What it does | Time to create a VM |
|---|---|---|
| [`create-vm`](./skills/create-vm/SKILL.md) | Full interactive wizard — asks 15 questions (region, machine type, app details, etc.) | ~2 min of Q&A |
| [`create-vm-mumbai`](./skills/create-vm-mumbai/SKILL.md) | One-question preset — Mumbai `asia-south1-c`, `e2-small`, 20 GB, Ubuntu 25.10, ~$15/mo | ~5 sec |

## What it creates

Every VM comes with:
- **Ubuntu 25.10 Minimal** boot disk (Balanced persistent)
- **Node.js** (via NVM) + `node`/`npm`/`npx` symlinked globally
- **PM2** (latest) for process management
- **Nginx** installed, enabled, and running
- **Firewall**: HTTP (80) + HTTPS (443) open
- **Daily snapshots** (default-schedule-1)
- **Ops Agent** for monitoring + logging

## Requirements (end-user side)

Before running the skill, the end-user needs:
1. A **Google Cloud account** with billing enabled → [console.cloud.google.com](https://console.cloud.google.com)
2. A **GCP Project** selected
3. **Compute Engine API** enabled (auto-prompted on first use)
4. (Optional — `gcloud` mode only) `gcloud` CLI installed + `gcloud auth login`

**The skill does NOT store or transmit any credentials.** All auth happens through the user's own `console.cloud.google.com` session or their local `gcloud` CLI.

## Install

### Option A — via skills.sh CLI (recommended)

```bash
npx skills add Jitendrayadav07/gcp-vm-creator
```

### Option B — manual install from GitHub

```bash
git clone https://github.com/Jitendrayadav07/gcp-vm-creator ~/.claude/skills/claude-vm-skills
```

### Option C — per-project install

```bash
mkdir -p .claude/skills
cp -r /path/to/claude-vm-skills .claude/skills/
```

## Usage

Just ask Claude in plain language:

- **"Create a VM"** → triggers the full interactive skill
- **"Make me a quick Mumbai VM called api-server"** → triggers the preset skill
- **"Spin up a GCP node instance for my app on port 8080"** → interactive, pre-fills port

Claude asks the questions, you answer, and it produces either GCP Console click-through steps **or** a ready-to-paste `gcloud` command + customized startup script.

## Publish your own fork to skills.sh

1. Fork or clone this repo to your GitHub account
2. Ensure each skill lives in its own folder with a valid `SKILL.md` (frontmatter must include `name` and `description`)
3. Push to a public GitHub repo
4. Submit to [skills.sh](https://skills.sh) — the platform auto-indexes repos installed via `npx skills add <owner>/<repo>`

See [agentskills.io](https://agentskills.io) for the full Agent Skills Specification.

## Repo structure (recommended for skills.sh)

For multiple skills in one repo, use:

```
claude-vm-skills/
├── README.md
└── skills/
    ├── create-vm/
    │   └── SKILL.md         ← full interactive skill
    └── create-vm-mumbai/
        └── SKILL.md         ← Mumbai preset
```

The `skills/` folder is one of the conventional locations the `skills` CLI scans.

## Cost estimates

| Preset | Monthly cost (~) |
|---|---|
| `create-vm` defaults (e2-medium, 40 GB) | $28 |
| `create-vm-mumbai` (e2-small, 20 GB) | $15 |

**Stop or delete your VM when not in use** — GCP bills by the second while running.

## License

MIT — use, fork, and distribute freely.

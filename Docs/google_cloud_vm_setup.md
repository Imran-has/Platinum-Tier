# Google Cloud VM Setup Guide - Platinum Tier Agent

## Step 1: Google Cloud Account Setup

1. **Google Cloud Console jao:** https://console.cloud.google.com
2. **Free tier activate karo** (agar naya account hai - $300 free credit milta hai)
3. **Billing enable karo** (credit card lagega but free tier mein charge nahi hoga)

---

## Step 2: VM Instance Create Karo

### Console se (Easy way):

1. **Navigation Menu** > **Compute Engine** > **VM Instances**
2. **Create Instance** click karo

### Settings:

| Setting | Value |
|---------|-------|
| Name | `platinum-tier-agent` |
| Region | `asia-south1 (Mumbai)` ya `us-central1` |
| Zone | Auto select |
| Machine type | `e2-small` (2 vCPU, 2GB RAM) - ~$13/month |
| Boot disk | Ubuntu 22.04 LTS, 20GB SSD |
| Firewall | Allow HTTP/HTTPS (optional) |

### Ya CLI se (Advanced):

```bash
# Google Cloud SDK install karo pehle (local PC pe)
# https://cloud.google.com/sdk/docs/install

# Login karo
gcloud auth login

# Project set karo
gcloud config set project YOUR_PROJECT_ID

# VM create karo
gcloud compute instances create platinum-tier-agent \
    --zone=asia-south1-a \
    --machine-type=e2-small \
    --image-family=ubuntu-2204-lts \
    --image-project=ubuntu-os-cloud \
    --boot-disk-size=20GB \
    --boot-disk-type=pd-ssd
```

---

## Step 3: VM pe SSH Karo

### Option A: Browser se
1. VM Instances page pe jao
2. `SSH` button click karo (browser mein terminal khulega)

### Option B: Local terminal se
```bash
gcloud compute ssh platinum-tier-agent --zone=asia-south1-a
```

---

## Step 4: VM Environment Setup

SSH karne ke baad yeh commands run karo:

```bash
# System update
sudo apt update && sudo apt upgrade -y

# Essential tools
sudo apt install -y curl git python3 python3-pip nodejs npm

# Node.js latest version (for Claude Code)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installations
node --version
npm --version
python3 --version
```

---

## Step 5: Claude Code / Anthropic Setup

### Option A: Claude Code CLI
```bash
# Claude Code install
npm install -g @anthropic-ai/claude-code

# API key set karo
export ANTHROPIC_API_KEY="your-api-key-here"

# Permanent banane ke liye
echo 'export ANTHROPIC_API_KEY="your-api-key-here"' >> ~/.bashrc
source ~/.bashrc
```

### Option B: Python Anthropic SDK
```bash
# Anthropic SDK install
pip install anthropic

# API key set karo (same as above)
export ANTHROPIC_API_KEY="your-api-key-here"
echo 'export ANTHROPIC_API_KEY="your-api-key-here"' >> ~/.bashrc
```

---

## Step 6: Vault Directory Structure Create Karo

```bash
# Main directory
mkdir -p ~/Platinum-Tier

# Sub-folders
mkdir -p ~/Platinum-Tier/Needs_Action/{Email,Social,Accounting}
mkdir -p ~/Platinum-Tier/In_Progress/{Cloud,Human}
mkdir -p ~/Platinum-Tier/Pending_Approval/{Drafts,Decisions}
mkdir -p ~/Platinum-Tier/Done
mkdir -p ~/Platinum-Tier/Updates
mkdir -p ~/Platinum-Tier/Docs

# Verify
tree ~/Platinum-Tier
```

---

## Step 7: Agent Script Create Karo

```bash
# Agent script create karo
nano ~/Platinum-Tier/agent.py
```

Paste this code:

```python
#!/usr/bin/env python3
"""
Platinum Tier Cloud Agent
Monitors /Needs_Action/ and processes tasks
"""

import os
import time
import json
from datetime import datetime
from pathlib import Path
import anthropic

# Configuration
VAULT_PATH = Path.home() / "Platinum-Tier"
NEEDS_ACTION = VAULT_PATH / "Needs_Action"
IN_PROGRESS = VAULT_PATH / "In_Progress" / "Cloud"
PENDING_APPROVAL = VAULT_PATH / "Pending_Approval" / "Drafts"
UPDATES = VAULT_PATH / "Updates"
CHECK_INTERVAL = 60  # seconds

# Initialize Anthropic client
client = anthropic.Anthropic()

def log_update(message):
    """Log status update"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    log_file = UPDATES / "agent_log.md"

    with open(log_file, "a") as f:
        f.write(f"- [{timestamp}] {message}\n")

    print(f"[{timestamp}] {message}")

def scan_needs_action():
    """Scan all Needs_Action subfolders for new tasks"""
    tasks = []

    for domain in ["Email", "Social", "Accounting"]:
        domain_path = NEEDS_ACTION / domain
        if domain_path.exists():
            for file in domain_path.iterdir():
                if file.is_file() and not file.name.startswith("."):
                    tasks.append({
                        "domain": domain,
                        "file": file,
                        "name": file.name
                    })

    return tasks

def process_task(task):
    """Process a single task using Claude"""
    log_update(f"Processing: {task['domain']}/{task['name']}")

    # Read task content
    with open(task["file"], "r") as f:
        content = f.read()

    # Move to In_Progress
    in_progress_file = IN_PROGRESS / task["name"]
    task["file"].rename(in_progress_file)

    # Process with Claude
    try:
        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=2048,
            messages=[{
                "role": "user",
                "content": f"""You are a professional assistant. Process this {task['domain']} task:

{content}

Provide a professional response/draft. Be concise and actionable."""
            }]
        )

        result = response.content[0].text

        # Save draft for approval
        draft_file = PENDING_APPROVAL / f"DRAFT_{task['name']}"
        with open(draft_file, "w") as f:
            f.write(f"# Draft Response\n\n")
            f.write(f"**Original Task:** {task['name']}\n")
            f.write(f"**Domain:** {task['domain']}\n")
            f.write(f"**Generated:** {datetime.now().isoformat()}\n\n")
            f.write("---\n\n")
            f.write(result)

        # Remove from In_Progress
        in_progress_file.unlink()

        log_update(f"✓ Draft created: DRAFT_{task['name']}")

    except Exception as e:
        log_update(f"✗ Error processing {task['name']}: {str(e)}")
        # Move back to Needs_Action on error
        in_progress_file.rename(task["file"])

def main():
    """Main agent loop"""
    log_update("=" * 50)
    log_update("Platinum Tier Cloud Agent STARTED")
    log_update("=" * 50)

    while True:
        try:
            # Scan for new tasks
            tasks = scan_needs_action()

            if tasks:
                log_update(f"Found {len(tasks)} new task(s)")
                for task in tasks:
                    process_task(task)

            # Wait before next scan
            time.sleep(CHECK_INTERVAL)

        except KeyboardInterrupt:
            log_update("Agent stopped by user")
            break
        except Exception as e:
            log_update(f"Error in main loop: {str(e)}")
            time.sleep(CHECK_INTERVAL)

if __name__ == "__main__":
    main()
```

Save karo: `Ctrl+X`, then `Y`, then `Enter`

Make it executable:
```bash
chmod +x ~/Platinum-Tier/agent.py
```

---

## Step 8: Systemd Service Create Karo (Auto-Start)

```bash
# Service file create karo
sudo nano /etc/systemd/system/platinum-agent.service
```

Paste this:

```ini
[Unit]
Description=Platinum Tier Cloud Agent
After=network.target

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/home/YOUR_USERNAME/Platinum-Tier
Environment="ANTHROPIC_API_KEY=your-api-key-here"
ExecStart=/usr/bin/python3 /home/YOUR_USERNAME/Platinum-Tier/agent.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Important:** `YOUR_USERNAME` replace karo apne username se:
```bash
# Username check karo
whoami
```

Save karo aur enable karo:
```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable service (auto-start on boot)
sudo systemctl enable platinum-agent

# Start service now
sudo systemctl start platinum-agent

# Check status
sudo systemctl status platinum-agent
```

### Service Commands:
```bash
# Status check
sudo systemctl status platinum-agent

# Logs dekho
sudo journalctl -u platinum-agent -f

# Restart
sudo systemctl restart platinum-agent

# Stop
sudo systemctl stop platinum-agent
```

---

## Step 9: Test Karo

```bash
# Test task create karo
echo "Reply to this email: Hi, I need a quote for your services." > ~/Platinum-Tier/Needs_Action/Email/test_email.txt

# Watch the logs
sudo journalctl -u platinum-agent -f

# Check draft folder after 1 minute
ls ~/Platinum-Tier/Pending_Approval/Drafts/
```

---

## Cost Summary

| Resource | Monthly Cost |
|----------|-------------|
| e2-small VM (24/7) | ~$13.50 |
| 20GB SSD | ~$1.70 |
| Network (minimal) | ~$1-2 |
| **Total** | **~$15-17/month** |

### Cost Bachane ke Tips:
1. **e2-micro** use karo ($6/month) - kam power but works
2. **Spot/Preemptible VM** - 60-90% discount (but can restart anytime)
3. **Schedule VM** - Sirf office hours mein chalo (Cloud Scheduler use karo)

---

## Quick Commands Reference

```bash
# SSH into VM
gcloud compute ssh platinum-tier-agent --zone=asia-south1-a

# Check agent status
sudo systemctl status platinum-agent

# View live logs
sudo journalctl -u platinum-agent -f

# Restart agent
sudo systemctl restart platinum-agent

# Check disk usage
df -h

# Check memory
free -h
```

---

## Troubleshooting

### Agent not starting?
```bash
# Check logs for errors
sudo journalctl -u platinum-agent -n 50

# Test script manually
python3 ~/Platinum-Tier/agent.py
```

### API key issues?
```bash
# Verify API key is set
echo $ANTHROPIC_API_KEY

# Or check in service
sudo systemctl show platinum-agent | grep Environment
```

### Permission issues?
```bash
# Fix ownership
sudo chown -R $USER:$USER ~/Platinum-Tier
```

---

*Setup complete! Agent ab 24/7 chalega aur reboot ke baad bhi auto-start hoga.*

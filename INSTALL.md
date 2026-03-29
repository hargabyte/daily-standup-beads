# Installation Guide

Install `daily-standup-beads` for OpenClaw.

---

## Prerequisites

Before installing this skill, ensure you have:

### 1. OpenClaw Installed

```bash
# Check OpenClaw version
claw --version

# Should show v2026.2.26 or later
```

**If not installed:**
```bash
# macOS
brew install openclaw

# Linux
curl -fsSL https://get.openclaw.com | bash

# Windows
winget install OpenClaw.OpenClaw
```

### 2. Beads CLI Installed

```bash
# Check Beads installation
beads --version

# Should show v1.0.0 or later
```

**If not installed:**
```bash
# Quick install (macOS/Linux)
curl -sSL https://raw.githubusercontent.com/simon/beads-mattermost/main/install.sh | bash

# Manual install
git clone https://github.com/simon/beads-mattermost.git ~/.beads
cd ~/.beads
npm install
npm link
```

### 3. Beads Workspace Configured

```bash
# Check Beads workspace
beads workspace list

# Should show at least one workspace (e.g., "default")
```

**If no workspace:**
```bash
# Create default workspace
beads workspace init default

# Or specify path
beads workspace init --path ~/my-workspace
```

---

## Installation Methods

### Method 1: ClawHub (Recommended)

**Quickest installation, automatic updates.**

```bash
claw skill install daily-standup-beads
```

**Verify installation:**
```bash
claw skill list | grep daily-standup-beads
```

**Update to latest version:**
```bash
claw skill update daily-standup-beads
```

---

### Method 2: Manual Install

**For development or offline installation.**

```bash
# Clone the skill
git clone https://github.com/simon/daily-standup-beads.git ~/.openclaw/skills/daily-standup-beads

# Verify installation
claw skill list | grep daily-standup-beads

# Should show: daily-standup-beads (1.0.0)
```

**Manual updates:**
```bash
cd ~/.openclaw/skills/daily-standup-beads
git pull origin main
```

---

## Verification

After installation, verify everything works:

### 1. Check Skill Installation

```bash
claw skill list | grep daily-standup-beads
```

**Expected output:**
```
daily-standup-beads (1.0.0)
  - /standup
  - /standup summary
  - /standup stats
  - /standup configure
```

### 2. Check Beads Integration

```bash
# Start a test standup
/standup

# Should respond: "Good morning! Let's do your daily standup."
```

### 3. Check Task Creation

```bash
# Complete a test standup
/standup

# Answer: "Fixed a bug"
# Answer: "Starting a new feature"
# Answer: "No blockers"

# Check Beads for created tasks
beads list --tag standup
```

**Expected output:**
```
ID   Title                   Status  Epic   Priority  Tags
1    Fixed a bug             open     Today  P2        standup, auto-generated
2    Starting a new feature   open     Today  P2        standup, auto-generated
```

---

## Configuration

After installation, configure the skill for your team:

### 1. Set Team Channel

```bash
/standup configure channel #engineering-standups
```

**Options:**
- `#standups` (default)
- `#engineering-standups`
- `#daily-sync`
- Or any other channel

### 2. Set Reminder Time

```bash
/standup configure time 9:00
```

**Options:**
- `9:00` (default, 9:00 AM)
- `10:00` (10:00 AM)
- `14:00` (2:00 PM)
- Or any 24-hour format time

### 3. Set Beads Workspace

```bash
/standup configure workspace default
```

**Options:**
- `default` (default Beads workspace)
- `engineering` (custom workspace)
- `prod` (production workspace)
- Or any workspace name from `beads workspace list`

---

## Troubleshooting

### Skill Not Found

**Error:** `Command not found: /standup`

**Solution:** Check skill installation
```bash
claw skill list | grep daily-standup-beads

# If empty, re-install
claw skill install daily-standup-beads
```

---

### Beads Not Found

**Error:** `Beads CLI not found`

**Solution:** Install Beads
```bash
curl -sSL https://raw.githubusercontent.com/simon/beads-mattermost/main/install.sh | bash
```

---

### Tasks Not Created

**Error:** Standup completes but no Beads tasks created

**Solution:** Check workspace configuration
```bash
# Verify workspace exists
beads workspace list

# Configure workspace
/standup configure workspace default

# Test task creation
/standup --workspace default
```

---

### Channel Not Found

**Error:** `Channel #standups not found`

**Solution:** Configure valid channel
```bash
# List available channels
/claw channel list

# Configure correct channel
/standup configure channel #your-actual-channel
```

---

### Permission Denied

**Error:** `Permission denied: ~/.openclaw/skills/daily-standup-beads`

**Solution:** Fix permissions
```bash
# macOS/Linux
chmod -R 755 ~/.openclaw/skills/daily-standup-beads

# Or reinstall with correct permissions
sudo claw skill install daily-standup-beads
```

---

## Uninstallation

Remove the skill from OpenClaw:

```bash
claw skill uninstall daily-standup-beads
```

**Remove data:**
```bash
# Remove standup history (optional)
rm -rf ~/.openclaw/data/daily-standup-beads
```

---

## Upgrading

Update to the latest version:

### Method 1: ClawHub (Automatic)

```bash
claw skill update daily-standup-beads
```

### Method 2: Manual (Git)

```bash
cd ~/.openclaw/skills/daily-standup-beads
git pull origin main
```

### Check Version After Upgrade

```bash
claw skill list | grep daily-standup-beads
```

---

## Next Steps

After installation:

1. **Configure the skill**: Set channel, time, workspace
2. **Run your first standup**: `/standup`
3. **Invite your team**: Share the skill with team members
4. **Monitor team summaries**: Check #standups channel daily

---

## Support

- **Issues**: https://github.com/simon/daily-standup-beads/issues
- **Discussions**: https://github.com/simon/daily-standup-beads/discussions
- **Mattermost Community**: https://community.mattermost.com

---

**Installation Guide** — Last updated: March 20, 2026
